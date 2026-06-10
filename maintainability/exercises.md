# Maintainability — Exercises

## Exercise 1

### Question

A reviewer notices these two nearly identical functions in different service files:

```typescript
// user.service.ts
async getUserById(id: string): Promise<User> {
  const user = await this.userRepo.findOne({ where: { id } });
  if (!user) throw new NotFoundException(`User ${id} not found`);
  return user;
}

// order.service.ts
async getUserById(id: string): Promise<User> {
  const user = await this.userRepo.findOne({ where: { id } });
  if (!user) throw new NotFoundException(`User ${id} not found`);
  return user;
}
```

`OrderService` injects `UserRepository` directly to implement this. Should this be flagged?

### Answer

**Verdict: Flag — extract to a single owner.**

- `OrderService` should depend on `UserService`, not own a duplicate fetch-and-throw pattern.
- Any future change to the not-found message or error type must be made in two places.
- Extracting to `UserService` (or a shared helper) removes the duplication without over-abstracting.

### Revised Code

```typescript
// order.service.ts — inject UserService instead of UserRepository
@Injectable()
export class OrderService {
  constructor(private readonly userService: UserService) {}

  async someOrderMethod(userId: string): Promise<void> {
    const user = await this.userService.getUserById(userId); // single owner
    // ...
  }
}
```

---

## Exercise 2

### Question

```typescript
// search.service.ts
async search(query: string): Promise<Result[]> {
  const response = await this.httpService.axiosRef.get(
    'https://internal-search.prod.company.com/api/v2/search',
    { params: { q: query }, timeout: 5000 },
  );
  return response.data;
}
```

Is there a maintainability concern here?

### Answer

**Verdict: Flag — hardcoded URL and timeout.**

- The production URL is hardcoded; switching environments (staging, local) requires a code change.
- The 5000 ms timeout is a magic number with no explanation or config key.
- Both should live in a validated config module (e.g., `ConfigService`) with documented defaults.

### Revised Code

```typescript
// config/search.config.ts
export const searchConfig = registerAs('search', () => ({
  baseUrl: process.env.SEARCH_BASE_URL,       // injected per environment
  timeoutMs: parseInt(process.env.SEARCH_TIMEOUT_MS ?? '5000', 10),
}));

// search.module.ts — add Joi validation
ConfigModule.forRoot({
  validationSchema: Joi.object({
    SEARCH_BASE_URL: Joi.string().uri().required(),
    SEARCH_TIMEOUT_MS: Joi.number().integer().min(0).default(5000),
  }),
});

// search.service.ts
async search(query: string): Promise<Result[]> {
  const { baseUrl, timeoutMs } = this.configService.get('search');
  const response = await this.httpService.axiosRef.get(
    `${baseUrl}/api/v2/search`,
    { params: { q: query }, timeout: timeoutMs },
  );
  return response.data;
}
```

---

## Exercise 3

### Question

A new config key `CACHE_TTL_SECONDS` is added to the app. The module reads it as:

```typescript
const ttl = this.configService.get<number>('CACHE_TTL_SECONDS');
```

No schema validation is added to the `validationSchema` or `Joi` config schema. What is the risk?

### Answer

**Verdict: Flag — config key is not validated at startup.**

- If the variable is missing or mistyped, `ttl` will be `undefined` at runtime with no early error.
- This can cause silent failures (e.g., `NaN` TTL) that are hard to diagnose in production.
- The key should be added to the Joi schema with a type, default, and `required()` / `.default()` declaration.

### Revised Code

```typescript
// app.module.ts — wire the schema so validation is enforced at startup
@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      validationSchema: Joi.object({
        CACHE_TTL_SECONDS: Joi.number().integer().min(0).default(60),
      }),
    }),
    // ...other imports
  ],
})
export class AppModule {}

// cache.service.ts — usage: typed and guaranteed non-undefined after startup check
const ttl = this.configService.get<number>('CACHE_TTL_SECONDS');
```

---

## Exercise 4

### Question

A PR adds the following migration to remove a deprecated column and change a column type:

```typescript
// migration 1718100000000-CleanUpOrderTable.ts
export class CleanUpOrderTable1718100000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`ALTER TABLE "order" DROP COLUMN "legacy_notes"`);
    await queryRunner.query(`ALTER TABLE "order" ALTER COLUMN "amount" TYPE BIGINT USING amount::bigint`);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    // TODO
  }
}
```

The `down` method is left as a stub. Is there a concern here?

### Answer

**Verdict: Flag — migration is not reversible and has no rollback plan.**

- Dropping a column and changing a column type are both destructive, non-reversible operations. Once applied, data in `legacy_notes` is permanently lost and the original `amount` type cannot be recovered without a backup.
- The `down` method is a stub (`// TODO`), meaning an automated rollback via the migration tool will silently do nothing.
- A reviewable migration must either:
  - Implement a genuine `down` that restores the previous state (e.g., re-adds the column, reverts the type cast), or
  - Explicitly document why reversal is impossible and provide a manual rollback procedure (e.g., restore from a point-in-time snapshot), with a linked runbook.
- For irreversible changes, the PR description should acknowledge the risk and confirm that a database backup was taken immediately before the migration ran.

### Revised Code

```typescript
// migration 1718100000000-CleanUpOrderTable.ts
export class CleanUpOrderTable1718100000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`ALTER TABLE "order" DROP COLUMN "legacy_notes"`);
    await queryRunner.query(
      `ALTER TABLE "order" ALTER COLUMN "amount" TYPE BIGINT USING amount::bigint`,
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    // WARNING: casting BIGINT back to INTEGER with `USING amount::integer` will
    // silently truncate or error for any stored value exceeding 2^31 - 1 (2 147 483 647).
    // This is exactly the scenario the up() migration was designed to support.
    // A safe rollback is NOT possible through SQL alone — restore from a database
    // backup taken immediately before the up() migration was applied.
    //
    // This down() is intentionally a no-op. Do not run it in production.
    // To roll back, use a point-in-time restore from your backup strategy.

    // Re-adding the dropped column shell (data is unrecoverable without a backup)
    await queryRunner.query(
      `ALTER TABLE "order" ADD COLUMN IF NOT EXISTS "legacy_notes" TEXT`,
    );
  }
}
```

---

## Exercise 5

### Question

A feature flag `enable_async_invoice_processing` is introduced. The PR gates the entire `InvoiceModule` behind it — every endpoint, every consumer, and every scheduled job — all return early when the flag is off.

### Answer

**Verdict: Flag — scope is too broad.**

- A flag should disable only the changed behavior, not an entire module.
- Gating unrelated functionality increases the risk of unexpected side-effects when the flag is toggled.
- Split into narrower flags or restructure so only the new async path is gated.

### Revised Code

```typescript
// Before: entire module gated
@Injectable()
export class InvoiceService {
  async createInvoice(dto: CreateInvoiceDto): Promise<Invoice> {
    if (!this.featureFlags.isEnabled('enable_async_invoice_processing')) {
      return; // too broad — blocks unrelated sync paths too
    }
    // ...
  }
}

// After: only the new async dispatch is gated
@Injectable()
export class InvoiceService {
  async createInvoice(dto: CreateInvoiceDto): Promise<Invoice> {
    const invoice = await this.invoiceRepo.save(dto);

    if (this.featureFlags.isEnabled('enable_async_invoice_processing')) {
      await this.invoiceQueue.add(invoice); // only new behavior is gated
    }

    return invoice;
  }
}
```

---

## Exercise 6

### Question

A feature flag `use_redis_cache` is merged. There is no JIRA ticket linked, no owner named in the PR, and no mention of when or under what condition the flag will be removed.

### Answer

**Verdict: Flag — missing removal plan and owner.**

- Without a ticket or owner, flags accumulate indefinitely and become invisible tech debt.
- The PR description (or a code comment near the flag read) should reference a ticket and state the removal condition (e.g., "remove after 100% rollout in prod for 2 weeks").
- Both flag states (on and off) should also be covered by tests.

### Revised Code

```typescript
// Near the flag read — document owner and removal condition
// TODO: remove flag + dead code path after 100% rollout in prod for 2 weeks
// Removal ticket: https://jira.company.com/browse/PLAT-4321  Owner: @team-backend
const useRedis = this.featureFlags.isEnabled('use_redis_cache');
```

---

## Exercise 7

### Question

A migration drops a column that is still read by the current application version:

```typescript
// migration 1718000000000-RemoveUserLegacyPhone.ts
await queryRunner.query(`ALTER TABLE "user" DROP COLUMN "legacy_phone"`);
```

The deploy strategy is: migrate first, then deploy the new app version.

### Answer

**Verdict: Flag — migration is not backward compatible.**

- Dropping the column before the old app is replaced will cause runtime errors for any in-flight request that reads `legacy_phone`.
- The safe sequence is: deploy app that no longer reads the column → then drop the column in a follow-up migration.
- Alternatively, the migration must be deferred until all old instances are gone.

### Revised Code

```typescript
// Step 1 — migration shipped with the current app version (column still read)
// No change needed; do NOT drop yet.

// Step 2 — PR that removes all reads/writes of legacy_phone from application code
// (deploy this version first)

// Step 3 — follow-up migration, after old instances are gone
await queryRunner.query(`ALTER TABLE "user" DROP COLUMN "legacy_phone"`);
```

---

## Exercise 8

### Question

A migration adds a `NOT NULL` column to a table with millions of rows and no default:

```typescript
await queryRunner.query(`ALTER TABLE "event" ADD COLUMN "tenant_id" UUID NOT NULL`);
```

### Answer

**Verdict: Flag — unsafe migration on a large table.**

- `ADD COLUMN … NOT NULL` without any default fails immediately on PostgreSQL if the table has existing rows, because there is no value to populate the new column with.
- With a constant default (e.g., `ADD COLUMN "tenant_id" UUID NOT NULL DEFAULT gen_random_uuid()`), **PostgreSQL 11+** stores the default as metadata and avoids a full table rewrite, so there is no significant lock escalation.
- On older PostgreSQL versions, even a constant default triggers a table rewrite and can lock the table for minutes on large tables.
- The safest general approach: add the column as `NULLABLE` first, backfill values in batches, then add the `NOT NULL` constraint in a separate migration step.
- Before dropping a column, the application must retire both reads and writes to it — not just reads — otherwise in-flight writes will produce errors the moment the column is gone.

### Revised Code

```sql
-- Migration 1: add as nullable
ALTER TABLE "event" ADD COLUMN "tenant_id" UUID;

-- Migration 2: backfill in batches (run outside the migration tool if table is large)
UPDATE "event" SET "tenant_id" = '<default-tenant-uuid>' WHERE "tenant_id" IS NULL;

-- Migration 3a: add a NOT VALID check constraint — no full table scan, no write block
--   (AccessExclusiveLock is held only for the brief metadata update)
ALTER TABLE "event" ADD CONSTRAINT event_tenant_id_not_null
  CHECK (tenant_id IS NOT NULL) NOT VALID;

-- Migration 3b: validate the constraint — takes ShareUpdateExclusiveLock only,
--   which does NOT block concurrent reads or writes
ALTER TABLE "event" VALIDATE CONSTRAINT event_tenant_id_not_null;

-- Note: ALTER COLUMN ... SET NOT NULL (without NOT VALID) still acquires an
-- AccessExclusiveLock with a full table scan on PostgreSQL < 17 and should be
-- avoided on large tables. The two-step approach above is safe on all versions.
```

---

## Exercise 9

### Question

A PR adds an index to a large production table:

```typescript
await queryRunner.query(`CREATE INDEX idx_order_created_at ON "order" (created_at)`);
```

No additional options are specified. Is this safe to run in production?

### Answer

**Verdict: Flag — missing `CONCURRENTLY`.**

- A standard `CREATE INDEX` takes an `AccessExclusiveLock`, blocking all reads and writes for the duration.
- On a large table this can cause minutes of downtime.
- The migration should use `CREATE INDEX CONCURRENTLY`, which builds the index without holding a table lock.
- `CREATE INDEX CONCURRENTLY` cannot run inside a transaction. TypeORM wraps every migration in a transaction by default, so simply omitting a `queryRunner.startTransaction()` call is not sufficient. The migration class must opt out explicitly by setting `transaction = false` on the class:

  ```typescript
  export class AddOrderCreatedAtIndex1718200000000 implements MigrationInterface {
    transaction = false;

    public async up(queryRunner: QueryRunner): Promise<void> {
      await queryRunner.query(
        `CREATE INDEX CONCURRENTLY idx_order_created_at ON "order" (created_at)`,
      );
    }
    // ...
  }
  ```

### Revised Code

```typescript
// migration 1718200000000-AddOrderCreatedAtIndex.ts
export class AddOrderCreatedAtIndex1718200000000 implements MigrationInterface {
  transaction = false; // required: CONCURRENTLY cannot run inside a transaction

  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(
      `CREATE INDEX CONCURRENTLY idx_order_created_at ON "order" (created_at)`,
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(
      `DROP INDEX CONCURRENTLY IF EXISTS idx_order_created_at`,
    );
  }
}
```

---

## Exercise 10

### Question

A PR introduces a nightly cleanup job to delete soft-deleted records older than 90 days. The job is implemented as a manual SQL script in the `scripts/` folder with a note in the PR: "run monthly via SSH."

### Answer

**Verdict: Flag — manual recurring task without automation.**

- A manual script that must be remembered and executed over SSH is an operational burden that will eventually be forgotten or skipped.
- The cleanup should be automated: a `@Cron` NestJS scheduler, a Kubernetes CronJob, or a similar mechanism.
- If automation is genuinely out of scope for this PR, a follow-up ticket must be created, linked, and the runbook updated — otherwise the burden is invisible to the on-call team.

### Revised Code

```typescript
// cleanup.service.ts
//
// IMPORTANT — distributed-lock requirement:
// The @Cron decorator fires on EVERY running replica simultaneously. Without a
// distributed lock, each replica will execute the DELETE concurrently, causing
// redundant work and potential race conditions.
//
// Choose one of two safe approaches:
//
//   Option A (recommended for multi-replica NestJS services): acquire a Redis
//   distributed lock (SET NX + TTL) before executing the deletion. Only the
//   replica that wins the lock performs the work; others skip silently.
//
//   Option B: remove this @Cron entirely and deploy the job as a dedicated
//   Kubernetes CronJob (a single-pod batch workload). This guarantees exactly
//   one execution per schedule without any in-process locking.
//
// The implementation below uses Option A with a Redis SET NX lock.

import { Injectable, Logger } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';
import { InjectRepository } from '@nestjs/typeorm';
import { LessThan, Repository } from 'typeorm';
import { Redis } from 'ioredis';
import { InjectRedis } from '@nestjs-modules/ioredis';
import { SoftDeletedRecord } from './soft-deleted-record.entity';

const CLEANUP_LOCK_KEY = 'lock:cleanup:purge-soft-deleted';
const CLEANUP_LOCK_TTL_MS = 60_000; // 60 s — enough for the job to complete

@Injectable()
export class CleanupService {
  private readonly logger = new Logger(CleanupService.name);

  constructor(
    @InjectRepository(SoftDeletedRecord)
    private readonly repo: Repository<SoftDeletedRecord>,
    @InjectRedis()
    private readonly redis: Redis,
  ) {}

  @Cron(CronExpression.EVERY_DAY_AT_MIDNIGHT)
  async purgeOldSoftDeletedRecords(): Promise<void> {
    // Acquire distributed lock — only one replica proceeds
    const acquired = await this.redis.set(
      CLEANUP_LOCK_KEY,
      '1',
      'PX',
      CLEANUP_LOCK_TTL_MS,
      'NX',
    );
    if (!acquired) {
      this.logger.debug('Cleanup lock already held by another replica — skipping');
      return;
    }

    try {
      const cutoff = new Date();
      cutoff.setDate(cutoff.getDate() - 90);

      const { affected } = await this.repo.delete({
        deletedAt: LessThan(cutoff),
      });
      this.logger.log(`Purged ${affected} soft-deleted records older than 90 days`);
    } finally {
      await this.redis.del(CLEANUP_LOCK_KEY);
    }
  }
}
```
