# Performance — Exercises

## Exercise 1

### Question

```typescript
@Injectable()
export class OrderService {
  async getOrdersWithItems(userId: string): Promise<Order[]> {
    const orders = await this.orderRepo.find({ where: { userId } });
    for (const order of orders) {
      order.items = await this.itemRepo.find({ where: { orderId: order.id } });
    }
    return orders;
  }
}
```

### Answer

**Verdict: reject — classic N+1 pattern.**

- `itemRepo.find` is called once per order, producing N+1 queries total.
- Fix: use a single query with a `JOIN` or load via `relations: ['items']` in the initial `find`, or use a `WHERE orderId IN (...)` batch fetch.
- Under production load with hundreds of orders this becomes a thundering series of round-trips to the DB.

### Revised Code

```typescript
@Injectable()
export class OrderService {
  async getOrdersWithItems(userId: string): Promise<Order[]> {
    return this.orderRepo.find({
      where: { userId },
      relations: ['items'],
    });
  }
}
```

---

## Exercise 2

### Question

A new endpoint is added that queries an `events` table by `tenantId` and `createdAt` range:

```typescript
await this.eventRepo.find({
  where: {
    tenantId,
    createdAt: Between(from, to),
  },
  order: { createdAt: 'DESC' },
});
```

No migration is included in the PR.

### Answer

**Verdict: reject — missing composite index.**

- Filtering on `(tenantId, createdAt)` without an index causes a full table scan; the `events` table is typically high-volume.
- A migration adding `CREATE INDEX idx_events_tenant_created ON events (tenant_id, created_at DESC)` is required.
- The `ORDER BY createdAt DESC` can be served from the index directly, avoiding a filesort.

### Revised Code

```typescript
// Migration file: 1700000000000-AddEventsCompositeIndex.ts
export class AddEventsCompositeIndex1700000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(
      `CREATE INDEX idx_events_tenant_created ON events (tenant_id, created_at DESC)`,
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`DROP INDEX idx_events_tenant_created`);
  }
}
```

---

## Exercise 3

### Question

```typescript
@Get('/export')
async exportAllUsers(): Promise<UserDto[]> {
  const users = await this.userRepo.find();
  return users.map(toUserDto);
}
```

### Answer

**Verdict: reject — unbounded result set.**

- `find()` with no `take`/`skip` or streaming will load the entire `users` table into memory in a single query.
- Fix: paginate (accept `page`/`limit` query params) or stream rows and pipe them to the response.
- A single call on a large tenant could exhaust Node.js heap and block the event loop.

### Revised Code

```typescript
@Get('/export')
async exportAllUsers(
  @Query('page', new DefaultValuePipe(0), ParseIntPipe) page: number,
  @Query('limit', new DefaultValuePipe(100), ParseIntPipe) limit: number,
): Promise<UserDto[]> {
  const users = await this.userRepo.find({
    take: Math.min(limit, 1000),
    skip: page * limit,
  });
  return users.map(toUserDto);
}
```

---

## Exercise 4

### Question

```typescript
async processReport(data: ReportData): Promise<void> {
  await this.db.transaction(async (manager) => {
    const lock = await manager.query('SELECT pg_advisory_xact_lock(1)');
    const report = await manager.save(Report, data);
    await this.emailService.sendReportReadyEmail(report);  // external HTTP call
    await manager.save(AuditLog, { reportId: report.id });
  });
}
```

### Answer

**Verdict: reject — transaction scope too wide.**

- The external HTTP call `sendReportReadyEmail` is inside the transaction, holding a DB connection (and an advisory lock) for the duration of a network round-trip.
- This blocks other transactions waiting on the same lock and exhausts the connection pool under concurrency.
- Fix: save the report and audit log inside the transaction, then send the email after the transaction commits.

### Revised Code

```typescript
async processReport(data: ReportData): Promise<void> {
  const report = await this.db.transaction(async (manager) => {
    const lock = await manager.query('SELECT pg_advisory_xact_lock(1)');
    const saved = await manager.save(Report, data);
    await manager.save(AuditLog, { reportId: saved.id });
    return saved;
  });

  // Email is sent after the transaction has committed, releasing the lock and connection.
  await this.emailService.sendReportReadyEmail(report);
}
```

---

## Exercise 5

### Question

```typescript
function parseConfig(raw: string): Config {
  const keyValuePairs = raw.match(/(\w+)=("[^"]*"|\S+)/g) ?? [];
  // ... process pairs
}
```

This function is called on every incoming HTTP request to parse a header value.

### Answer

**Verdict: reject — regex object allocated per call on a hot path.**

- In V8, a regex literal inside a function body allocates a new RegExp object on every invocation. The pattern is not recompiled from scratch each time, but the repeated object allocation adds GC pressure on hot paths.
- Additionally, if the regex used the `g` flag, re-entry would reset `lastIndex` in unexpected ways.
- Fix: hoist the regex to module scope as a `const` so the object is created once at parse time and reused on every call.

### Revised Code

```typescript
// Hoisted to module scope — allocated once at parse time.
// No `g` flag: a single match() call is all we need, and omitting `g` avoids
// the latent `lastIndex` hazard that the global flag would introduce when the
// same RegExp object is reused across calls.
const KEY_VALUE_RE = /(\w+)=("[^"]*"|\S+)/;

function parseConfig(raw: string): Config {
  const keyValuePairs = raw.match(KEY_VALUE_RE) ?? [];
  // ... process pairs
}
```

---

## Exercise 6

### Question

```typescript
const CACHE_KEY = 'feature-flags';

async getFlags(): Promise<Flags> {
  const cached = await this.redis.get(CACHE_KEY);
  if (cached) return JSON.parse(cached);

  const flags = await this.flagsService.fetchAll();
  await this.redis.set(CACHE_KEY, JSON.stringify(flags));
  return flags;
}
```

This runs in a high-concurrency service. The cache key never includes a tenant or environment identifier.

### Answer

**Verdict: two issues — cache key too broad and stampede risk.**

- A single `feature-flags` key means all tenants/environments share the same cached value, causing false hits if flags differ per tenant.
- On a cold cache, many concurrent requests will all miss simultaneously and each fire `fetchAll`, overwhelming the upstream (thundering herd).
- Fix: scope the key (e.g., `feature-flags:${tenantId}:${env}`) and use a mutex/lock pattern (e.g., `SET NX` with a short TTL) to allow only one request to populate the cache.

### Revised Code

```typescript
async getFlags(tenantId: string, env: string): Promise<Flags> {
  const cacheKey = `feature-flags:${tenantId}:${env}`;
  const lockKey = `${cacheKey}:lock`;

  const cached = await this.redis.get(cacheKey);
  if (cached) return JSON.parse(cached);

  // Only one request populates the cache; others retry iteratively (no
  // recursive call stack growth under sustained contention).
  const MAX_RETRIES = 10;
  for (let i = 0; i < MAX_RETRIES; i++) {
    const acquired = await this.redis.set(lockKey, '1', 'NX', 'PX', 5_000);
    if (acquired) {
      try {
        const flags = await this.flagsService.fetchAll({ tenantId, env });
        await this.redis.set(cacheKey, JSON.stringify(flags), 'EX', 60);
        return flags;
      } finally {
        await this.redis.del(lockKey);
      }
    }

    // Lock held by another request — wait briefly before retrying.
    await new Promise((r) => setTimeout(r, 100));

    // Re-check the cache: the lock holder may have already populated it.
    const warmed = await this.redis.get(cacheKey);
    if (warmed) return JSON.parse(warmed);
  }

  // Lock still not available after all retries — fall back to a direct DB read.
  return this.flagsService.fetchAll({ tenantId, env });
}
```

---

## Exercise 7

### Question

```typescript
@Injectable()
export class MetricsService {
  private readonly counters: Map<string, number> = new Map();

  increment(key: string): void {
    this.counters.set(key, (this.counters.get(key) ?? 0) + 1);
  }

  getAll(): Record<string, number> {
    return Object.fromEntries(this.counters);
  }
}
```

This service is registered as a singleton and used across all request handlers.

### Answer

**Verdict: reject — per-instance state breaks horizontal scaling.**

- In-memory counters live only in the process that owns them; other instances accumulate separate counts.
- Any aggregated view (dashboards, alerts) will see only a fraction of traffic per pod.
- Fix: push counter increments to a shared store (Redis `INCR`, StatsD, or a metrics backend) rather than local memory.

### Revised Code

```typescript
@Injectable()
export class MetricsService {
  constructor(private readonly redis: Redis) {}

  async increment(key: string): Promise<void> {
    await this.redis.incr(`metrics:${key}`);
  }

  async getAll(keys: string[]): Promise<Record<string, number>> {
    const values = await this.redis.mget(keys.map((k) => `metrics:${k}`));
    return Object.fromEntries(keys.map((k, i) => [k, Number(values[i] ?? 0)]));
  }
}
```

---

## Exercise 8

### Question

```typescript
async function readAndProcess(filePath: string): Promise<void> {
  const fd = await fs.open(filePath, 'r');
  const content = await fd.readFile({ encoding: 'utf8' });
  await processContent(content);
  // function returns here; fd is never closed on success or error
}
```

### Answer

**Verdict: reject — file descriptor leak on all code paths.**

- `fd.close()` is never called; over time this exhausts the process file descriptor limit.
- If `processContent` throws, the fd is leaked on the error path as well.
- Fix: wrap in a `try/finally` block (or use `fs.readFile` directly if random-access is not needed) to guarantee `fd.close()` is always called.

### Revised Code

```typescript
async function readAndProcess(filePath: string): Promise<void> {
  const fd = await fs.open(filePath, 'r');
  try {
    const content = await fd.readFile({ encoding: 'utf8' });
    await processContent(content);
  } finally {
    await fd.close();
  }
}
```

---

## Exercise 9

### Question

```typescript
@Injectable()
export class SyncService implements OnModuleInit {
  onModuleInit(): void {
    setInterval(async () => {
      await this.syncAllTenants();
    }, 5_000); // every 5 seconds
  }
}
```

`syncAllTenants` issues one DB query per tenant. The platform runs 50 pods in production.

### Answer

**Verdict: reject — polling interval unreasonable under production load.**

- 50 pods each polling every 5 s means 10 syncs/second hitting the DB, multiplied by the number of tenants per query.
- If `syncAllTenants` takes longer than 5 s, intervals overlap and queue up.
- Fix: increase the interval significantly, use a distributed lock (Redis `SET NX`) so only one pod runs the job, or replace polling with an event-driven trigger (Kafka/SQS).

### Revised Code

```typescript
import { randomUUID } from 'crypto';

// Lua script: delete the key only when its value matches the caller's token,
// preventing a pod from releasing a lock it no longer owns.
const RELEASE_LOCK_SCRIPT = `
  if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
  else
    return 0
  end
`;

@Injectable()
export class SyncService implements OnModuleInit {
  private static readonly LOCK_KEY = 'sync:leader-lock';
  // TTL is a safe multiple of the expected max runtime so a slow run does not
  // let the lock expire and allow a second pod to take over concurrently.
  private static readonly LOCK_TTL_MS = 5 * 60_000;
  private static readonly INTERVAL_MS = 60_000; // one pod, once per minute

  onModuleInit(): void {
    setInterval(() => this.trySync(), SyncService.INTERVAL_MS);
  }

  private async trySync(): Promise<void> {
    // A unique token ensures only this pod can release the lock it acquired.
    const token = randomUUID();
    const acquired = await this.redis.set(
      SyncService.LOCK_KEY,
      token,
      'NX',
      'PX',
      SyncService.LOCK_TTL_MS,
    );
    if (!acquired) return; // another pod is handling this interval

    try {
      await this.syncAllTenants();
    } finally {
      // Compare-and-delete: safe even if the TTL expired and another pod took over.
      await this.redis.eval(RELEASE_LOCK_SCRIPT, 1, SyncService.LOCK_KEY, token);
    }
  }
}
```

---

## Exercise 10

### Question

```typescript
@Injectable()
export class ReportBuilder {
  build(rows: Row[]): Summary {
    const sorted = rows
      .filter(r => r.status === 'active')
      .sort((a, b) => b.score - a.score)
      .slice(0, 100);
    return aggregate(sorted);
  }
}
```

`rows` comes from `SELECT * FROM report_rows WHERE report_id = $1` and can return tens of thousands of records.

### Answer

**Verdict: reject — filter, sort, and truncation should be pushed to the DB.**

- Loading tens of thousands of rows into Node.js memory to then discard most of them is wasteful in both memory and network bandwidth.
- Fix: rewrite the query as `SELECT ... WHERE status = 'active' ORDER BY score DESC LIMIT 100`, letting the DB use an index and return only the needed rows.
- This also moves CPU cost (sorting) to the DB, which is optimised for it, and reduces GC pressure in the application process.

### Revised Code

```typescript
@Injectable()
export class ReportBuilder {
  async build(reportId: string): Promise<Summary> {
    const sorted = await this.rowRepo.find({
      where: { reportId, status: 'active' },
      order: { score: 'DESC' },
      take: 100,
    });
    return aggregate(sorted);
  }
}
```
