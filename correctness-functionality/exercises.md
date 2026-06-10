# Correctness & Functionality — Exercises

## Exercise 1

### Question

A developer adds pagination to a list endpoint. The helper computes the offset:

```typescript
function getOffset(page: number, pageSize: number): number {
  return page * pageSize;
}

// Called as:
const items = await repo.find({ skip: getOffset(page, pageSize), take: pageSize });
// page comes from query param, first page is page=1
```

Is there a bug? If so, what is it?

### Answer

- **Bug: off-by-one on page numbering.** If callers pass `page=1` for the first page, `getOffset(1, 20)` skips the first 20 records, returning the second page instead.
- Fix: either use zero-based page numbers in the API contract, or subtract 1 before multiplying: `(page - 1) * pageSize`.
- The PR description should document which convention is used so consumers of the API are not surprised.

### Revised Code

```typescript
function getOffset(page: number, pageSize: number): number {
  return (page - 1) * pageSize; // page=1 → skip 0, page=2 → skip pageSize
}

// Called as before; page=1 now correctly returns the first page
const items = await repo.find({ skip: getOffset(page, pageSize), take: pageSize });
```

---

## Exercise 2

### Question

A guard checks whether a user has an active subscription:

```typescript
if (user.subscription.expiresAt > new Date()) {
  throw new ForbiddenException('Subscription expired');
}
```

What correctness issues are present?

### Answer

- **Inverted condition.** `expiresAt > new Date()` is `true` when the subscription is still active, so the guard throws for valid users and lets expired ones through.
- **Null-safety.** `user.subscription` may be `null`/`undefined` (user has no subscription at all), causing a runtime crash before the condition is even evaluated.
- Fix: `if (!user.subscription || user.subscription.expiresAt <= new Date())`.

### Revised Code

```typescript
if (!user.subscription || user.subscription.expiresAt <= new Date()) {
  throw new ForbiddenException('Subscription expired');
}
```

---

## Exercise 3

### Question

A service merges two optional config objects:

```typescript
function mergeConfig(base: Config, override?: Partial<Config>): Config {
  return { ...base, ...override };
}
```

A reviewer notices the function is called with user-supplied input that may contain `{ retryLimit: undefined }`. Is this safe?

### Answer

- **Bug: spreading `undefined` values overwrites defined ones.** If `override` contains `{ retryLimit: undefined }`, the spread replaces `base.retryLimit` with `undefined`, silently disabling the default.
- The code does not distinguish between "field not present" and "field explicitly set to undefined".
- Fix: strip `undefined` entries before merging, or use a deep-merge utility that skips `undefined` values.

### Revised Code

```typescript
function mergeConfig(base: Config, override?: Partial<Config>): Config {
  // Remove keys whose value is explicitly undefined before merging
  const safeOverride = override
    ? Object.fromEntries(
        Object.entries(override).filter(([, v]) => v !== undefined),
      )
    : {};
  return { ...base, ...safeOverride };
}
```

---

## Exercise 4

### Question

A NestJS exception filter catches all errors and logs them:

```typescript
@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    try {
      this.logger.error('Unhandled exception', exception);
    } catch (_) {
      // ignore logger failure
    }
    response.status(500).json({ message: 'Internal server error' });
  }
}
```

What error-path issues are present?

### Answer

- **Silent swallow.** The inner `catch (_)` discards logger errors entirely. If the logger is broken, the failure is invisible and the on-call engineer has no signal.
- **Loss of exception detail.** `exception` passed to `logger.error` may be an `Error` object; many loggers need `exception.stack` or `{ err: exception }` explicitly to emit a stack trace.
- Fix: at minimum re-emit to `console.error` in the catch, and pass `{ err: exception }` to the structured logger.

### Revised Code

```typescript
@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    try {
      this.logger.error('Unhandled exception', { err: exception });
    } catch (loggerErr) {
      // Logger itself failed — fall back to stderr so the failure is visible
      console.error('Logger failure:', loggerErr);
      console.error('Original exception:', exception);
    }
    response.status(500).json({ message: 'Internal server error' });
  }
}
```

---

## Exercise 5

### Question

A Kafka consumer handler upserts a record, then publishes a downstream event:

```typescript
async handle(event: UserCreatedEvent): Promise<void> {
  await this.userRepo.upsert(event.userId, event.data);
  await this.eventBus.publish(new UserIndexEvent(event.userId));
}
```

The consumer has `autoCommit: true`. What concurrency/idempotency concern exists?

### Answer

- **Not idempotent end-to-end.** If the service crashes after `upsert` but before `publish`, and the offset has not yet been committed, the message is redelivered. On replay, `upsert` succeeds again (safe), but `publish` fires a second time, potentially causing duplicate downstream effects.
- **autoCommit introduces two opposite failure modes.** With `autoCommit: true`, the Kafka client commits offsets on a timer independently of handler completion. (1) If the offset is committed *before* or *during* a crash, the message is **skipped** on restart — the handler never finished processing it. (2) If the crash happens *before* the periodic commit fires, the message is **replayed** on restart — leading to the duplicate-publish problem described above. Both directions of failure are possible depending on where in the commit interval the crash occurs.
- Fix: disable `autoCommit`, commit the offset only after both operations succeed, and make `publish` idempotent (e.g., include a deterministic event ID derived from `event.userId` + message offset).

### Revised Code

```typescript
// IMPORTANT: autoCommit must be disabled in the microservice bootstrap options:
//   app.connectMicroservice({
//     transport: Transport.KAFKA,
//     options: { run: { autoCommit: false }, ... },
//   });
async handle(event: UserCreatedEvent, context: KafkaContext): Promise<void> {
  await this.userRepo.upsert(event.userId, event.data);

  // Deterministic event ID prevents duplicate downstream effects on replay
  const eventId = `${event.userId}-${context.getMessage().offset}`;
  await this.eventBus.publish(new UserIndexEvent(event.userId, eventId));

  // Commit only after both operations succeed
  const topic = context.getTopic();
  const partition = context.getPartition();
  const { offset } = context.getMessage();
  await context.getConsumer().commitOffsets([
    { topic, partition, offset: String(Number(offset) + 1) },
  ]);
}
```

---

## Exercise 6

### Question

A utility counts how many items in an array satisfy a predicate:

```typescript
function countWhere<T>(items: T[], predicate: (item: T) => boolean): number {
  let count = 0;
  for (let i = 0; i <= items.length; i++) {
    if (predicate(items[i])) count++;
  }
  return count;
}
```

What is wrong?

### Answer

- **Off-by-one: loop bound is `<= items.length`.** On the last iteration `i === items.length`, `items[i]` is `undefined`. If the predicate does not guard against `undefined`, it may throw or silently return `true`, producing an inflated count.
- Fix: change the loop condition to `i < items.length`.

### Revised Code

```typescript
function countWhere<T>(items: T[], predicate: (item: T) => boolean): number {
  let count = 0;
  for (let i = 0; i < items.length; i++) { // was <=, now <
    if (predicate(items[i])) count++;
  }
  return count;
}
```

---

## Exercise 7

### Question

A service method fetches a record, checks ownership, then deletes it:

```typescript
async deleteDocument(docId: string, requesterId: string): Promise<void> {
  const doc = await this.docRepo.findById(docId);
  if (doc.ownerId !== requesterId) throw new ForbiddenException();
  await this.docRepo.delete(docId);
}
```

What TOCTOU and null-handling problems exist?

### Answer

- **TOCTOU race.** Between the `findById` read and the `delete` write, another request could transfer ownership or delete the document. The ownership check is stale by the time the delete executes.
- **Null dereference.** If `docId` does not exist, `findById` returns `null`/`undefined` and `doc.ownerId` throws. The 404 case is unhandled.
- Fix: perform an atomic conditional delete (e.g., `DELETE … WHERE id = $1 AND owner_id = $2`) and check affected row count to distinguish "not found" from "forbidden".

### Revised Code

```typescript
async deleteDocument(docId: string, requesterId: string): Promise<void> {
  // Atomic conditional delete — no separate read, no race window
  // delete({ id, ownerId }) maps to: DELETE … WHERE id = $1 AND owner_id = $2
  const result: DeleteResult = await this.docRepo.delete({ id: docId, ownerId: requesterId });

  if (result.affected === 0) {
    // Distinguish "not found" from "forbidden" with a second read
    // existsBy is available in TypeORM 0.3.12+; for older versions use:
    //   const exists = (await this.docRepo.count({ where: { id: docId } })) > 0;
    const exists = await this.docRepo.existsBy({ id: docId });
    if (!exists) throw new NotFoundException();
    throw new ForbiddenException();
  }
}
```

---

## Exercise 8

### Question

A background job retries a payment charge on failure:

```typescript
async chargeWithRetry(orderId: string, amount: number): Promise<void> {
  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      await this.paymentGateway.charge(orderId, amount);
      return;
    } catch (err) {
      if (attempt === 2) throw err;
    }
  }
}
```

What is the correctness concern?

### Answer

- **Retrying a non-idempotent operation.** If the first `charge` call reaches the payment gateway and succeeds but the response times out, retrying sends a second charge for the same order, double-billing the customer.
- Fix: pass an idempotency key (e.g., `orderId` + attempt-independent token) to the gateway so duplicate requests are deduplicated on the provider side.
- Additionally, only network/timeout errors should trigger a retry; a `4xx` response (e.g., invalid card) should fail immediately.

### Revised Code

```typescript
async chargeWithRetry(orderId: string, amount: number): Promise<void> {
  // Single idempotency key shared across all attempts — provider deduplicates
  const idempotencyKey = `charge-${orderId}`;

  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      await this.paymentGateway.charge(orderId, amount, { idempotencyKey });
      return;
    } catch (err) {
      // Do not retry on client errors (invalid card, insufficient funds, etc.)
      if (err instanceof PaymentClientError) throw err;
      if (attempt === 2) throw err;
    }
  }
}
```

---

## Exercise 9

### Question

A NestJS service caches an expensive computation using a shared map:

```typescript
@Injectable()
export class ReportService {
  private cache = new Map<string, Report>();

  async getReport(id: string): Promise<Report> {
    if (!this.cache.has(id)) {
      const report = await this.reportBuilder.build(id);
      this.cache.set(id, report);
    }
    return this.cache.get(id)!;
  }
}
```

What concurrency issue is present?

### Answer

- **Check-then-act race (floating promise gap).** If two requests for the same `id` arrive concurrently, both find `cache.has(id) === false` before either sets the value. Both call `reportBuilder.build(id)` in parallel, wasting work and potentially causing inconsistent cache state.
- Fix: store the in-flight Promise in the cache, not the resolved value: `if (!this.cache.has(id)) this.cache.set(id, this.reportBuilder.build(id)); return this.cache.get(id)!;` — concurrent callers then await the same Promise. Note: the type declaration must also change from `Map<string, Report>` to `Map<string, Promise<Report>>` for this fix to compile in TypeScript; keeping the original type annotation will cause a type error when assigning a `Promise<Report>` into the map.

### Revised Code

```typescript
@Injectable()
export class ReportService {
  // Store the Promise, not the resolved value, to coalesce concurrent callers
  private cache = new Map<string, Promise<Report>>();

  async getReport(id: string): Promise<Report> {
    if (!this.cache.has(id)) {
      this.cache.set(id, this.reportBuilder.build(id));
    }
    return this.cache.get(id)!;
  }
}
```

---

## Exercise 10

### Question

A migration script backfills a `status` column for existing rows:

```typescript
async function backfill(db: Knex): Promise<void> {
  const rows = await db('orders').whereNull('status').select('id');
  for (const row of rows) {
    await db('orders').where({ id: row.id }).update({ status: 'pending' });
  }
}
```

The migration is deployed and then must be rolled back and re-run. What idempotency issue arises, and are there any edge-case concerns?

### Answer

- **Safely re-runnable for already-processed rows.** The `whereNull('status')` filter skips rows that already have a status set, so re-running after a rollback will not overwrite previously backfilled rows. The re-run logic itself is correct. The real concerns are the two below.
- **Edge case — empty string vs NULL.** If `status` was previously set to `''` (empty string) rather than `NULL`, the `whereNull` filter misses it, leaving those rows un-backfilled silently.
- **Scale concern.** Fetching all row IDs into memory and updating one-by-one is unsafe on large tables. A single `UPDATE orders SET status = 'pending' WHERE status IS NULL` is atomic, faster, and avoids the N+1 pattern.
- Fix: replace the loop with a single bulk UPDATE and add a check for empty-string values if the schema permits them.

### Revised Code

```typescript
async function backfill(db: Knex): Promise<void> {
  // Single atomic bulk UPDATE — no N+1, no memory pressure, safely re-runnable
  await db('orders')
    .whereNull('status')
    .orWhere('status', '')   // also catch empty-string sentinel values
    .update({ status: 'pending' });
}
```
