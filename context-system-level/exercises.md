# Context & System-Level — Exercises

## Exercise 1

### Question

A backend engineer adds a helper that normalises user locale strings (e.g. `"en_US"` → `"en-US"`) inside `service-query-engine` because that service first encountered the raw value. Three other services (`service-user-profile`, `service-notifications`, `service-analytics`) receive the same raw locale from the same upstream event and each duplicates the fix independently over the next sprint.

Is the placement of this change correct?

### Answer

- **Wrong placement.** Normalisation logic that is shared across services belongs in a shared utility package or at the point of ingestion (e.g. the producer or a common library), not in a consumer service.
- Placing it in `service-query-engine` signals incorrect ownership; that service owns query routing, not locale data.
- The duplication risk is already realised — three other services had to copy the logic.
- The fix should live in the shared domain library or be applied once at the event-producer level so all consumers receive a clean value.

### Revised Code

```typescript
// packages/shared-utils/src/locale.ts
export function normaliseLocale(raw: string): string {
  // Replace underscore separator with hyphen (e.g. "en_US" → "en-US")
  return raw.replaceAll('_', '-');
}
```

```typescript
// Each service imports from the shared package instead of re-implementing
import { normaliseLocale } from '@app/shared-utils/locale';

const locale = normaliseLocale(event.locale); // single source of truth
```

## Exercise 2

### Question

A team renames a field in a Kafka event schema: `user_id` → `userId` (snake_case to camelCase). The PR updates the producer and the one consumer the author knows about. No deprecation window is introduced; the old field name is dropped immediately.

Identify the downstream-impact concerns.

### Answer

- **Breaking contract.** Dropping the old field name without a deprecation window breaks any consumer that has not been updated simultaneously.
- The author should audit all consumers of this topic before merging; unknown consumers will start throwing deserialization errors silently.
- A safe rollout: publish both field names for a deprecation window, notify downstream teams, then drop the old name in a follow-up PR after all consumers are migrated.
- A schema registry with compatibility enforcement (e.g. Avro + BACKWARD compatibility) would have caught this automatically.

### Revised Code

```typescript
// Phase 1 — producer publishes BOTH fields during deprecation window
interface UserEvent {
  user_id: string;  // deprecated, kept for backward compatibility
  userId: string;   // new canonical field
}

function buildUserEvent(id: string): UserEvent {
  return { user_id: id, userId: id }; // dual-write
}

// Phase 2 — once all consumers are migrated, drop user_id from the interface
// and remove the dual-write above in a follow-up PR
```

## Exercise 3

### Question

A service introduces a new REST endpoint `GET /v1/recommendations`. The PR has no versioning strategy — there is no `/v2` path, no `Deprecated` header on any existing endpoint, and no API changelog entry.

A second team already consumes `/v1/recommendations` from a different service under the same API gateway prefix.

What are the risks?

### Answer

- **Namespace collision.** Two services exposing the same path under the same gateway prefix will cause routing ambiguity or silent shadowing.
- Even without a collision, introducing a new public endpoint without a versioning strategy makes future breaking changes harder to manage.
- Downstream teams consuming a similarly-named endpoint may assume they are the same contract.
- The PR needs: a unique, unambiguous path; an API changelog entry; and confirmation that the gateway routing rules do not conflict with existing registrations.

### Revised Code

```typescript
// Use a service-scoped prefix to avoid gateway namespace collisions
// Before (ambiguous): GET /v1/recommendations
// After (unambiguous): GET /v1/query-engine/recommendations

@Controller('v1/query-engine/recommendations')
export class RecommendationsController {
  @Get()
  getRecommendations() { /* ... */ }
}

// gateway routing config — register with explicit service prefix
// routes:
//   - path: /v1/query-engine/recommendations
//     service: service-query-engine
```

## Exercise 4

### Question

A PR updates a Redis cache key format from `session:{userId}` to `session:v2:{userId}` to store additional fields. The old key format is never read or deleted after the deploy. The cache has a TTL of 24 hours.

What shared-state issues should a reviewer raise?

### Answer

- **Key proliferation.** Old `session:{userId}` keys will persist in Redis for up to 24 hours after deploy, consuming memory alongside the new keys.
- If a rollback is needed within that window, the rolled-back service will read stale `session:{userId}` keys that may now be missing fields the old code expects.
- A migration plan is needed: either a one-time cleanup job, or reading both key formats during a transition window before fully switching.
- Reviewers should also check whether any other service reads `session:{userId}` directly and will miss the data after the rename.

### Revised Code

```typescript
// Transition-window read: try new key, fall back to old key, then migrate on read
async function getSession(userId: string): Promise<Session | null> {
  const newKey = `session:v2:${userId}`;
  const oldKey = `session:${userId}`;

  let data = await redis.get(newKey);
  if (!data) {
    data = await redis.get(oldKey);
    if (data) {
      // Migrate on read: write to new key, delete old key
      await redis.set(newKey, data, 'EX', SESSION_TTL_SECONDS);
      await redis.del(oldKey);
    }
  }
  return data ? JSON.parse(data) : null;
}
```

## Exercise 5

### Question

Two microservices both write to the same `orders` DB table. A PR in `service-order-intake` adds an `UPDATE orders SET status = 'processing'` without a `WHERE status = 'pending'` guard. `service-order-processor` reads rows with `status = 'pending'` to decide what to process next.

What concurrent-writer hazard exists?

### Answer

- **Lost-update / phantom hazard.** Without the status guard, `service-order-intake` can overwrite rows that `service-order-processor` has already moved past `'pending'`, causing orders to be reprocessed or stuck.
- The fix is a conditional update: `UPDATE orders SET status = 'processing' WHERE id = ? AND status = 'pending'` and checking the affected-row count.
- The broader concern is that two services writing to the same table without optimistic locking or a clear ownership contract is a design smell that should be flagged for a domain ownership discussion.

### Revised Code

```sql
-- Before (missing guard — overwrites any status)
UPDATE orders SET status = 'processing' WHERE id = ?;

-- After (conditional update — only advances rows that are still pending)
UPDATE orders SET status = 'processing' WHERE id = ? AND status = 'pending';
-- Check affected rows in application code; 0 rows means another writer already moved it
```

```typescript
// Application-side check
const result = await db.query(
  `UPDATE orders SET status = 'processing' WHERE id = ? AND status = 'pending'`,
  [orderId],
);
if (result.affectedRows === 0) {
  // Order already processed or doesn't exist — skip safely
  return;
}
```

## Exercise 6

### Question

`service-recommendations` adds a new required column `model_version VARCHAR(32) NOT NULL` to the `recommendations` table. The PR deploys the migration and the application change together in a single release. The previous version of the service is still running in some pods during the rolling deploy.

Is this deployment-safe?

### Answer

- **Not safe for a rolling deploy.** Old pods do not write `model_version`; the `NOT NULL` constraint will cause insert failures on any pod still running the previous code during the rollout.
- The column must be added as `NOT NULL DEFAULT 'unknown'` (or nullable first, then backfilled, then constrained) so old and new code can coexist during the transition window.
- This is a classic expand/contract (parallel-change) pattern: add the column as nullable (or with a default) so old and new code can coexist, backfill existing rows, then add the `NOT NULL` constraint (or drop the old column) in a later deploy once all service instances have migrated.
- App rollback is only safe while the column is still nullable or has a default — rolling back to old code at that stage will continue to work because inserts without the new column succeed. Adding the `NOT NULL` constraint before retiring the old code path makes rollback unsafe: old pods will fail to insert rows that omit the column.

### Revised Code

```sql
-- Phase 1 deploy: add column with a default so old pods keep inserting safely
ALTER TABLE recommendations
  ADD COLUMN model_version VARCHAR(32) NOT NULL DEFAULT 'unknown';

-- Phase 2 deploy (after all pods run new code): backfill real values in batches
-- to avoid sustained lock pressure on large tables
DO $$
DECLARE
  last_id BIGINT := 0;
  batch_ids BIGINT[];
BEGIN
  LOOP
    SELECT ARRAY(
      SELECT id FROM recommendations
      WHERE id > last_id AND model_version = 'unknown'
      ORDER BY id ASC LIMIT 1000
    ) INTO batch_ids;

    EXIT WHEN array_length(batch_ids, 1) IS NULL;

    UPDATE recommendations SET model_version = 'v1'
      WHERE id = ANY(batch_ids);

    last_id := batch_ids[array_length(batch_ids, 1)];
    PERFORM pg_sleep(0.1); -- short pause between batches to reduce lock pressure
  END LOOP;
END $$;

-- Phase 3 (optional): tighten the default or rename sentinel value via a second migration
-- Only safe once rollback to phase-1 code is no longer needed
```

## Exercise 7

### Question

A high-risk feature that rewrites the search ranking algorithm is shipped directly to production without a feature flag. The PR description says "we can rollback the deploy if there's a problem."

What deployment-safety concerns should the reviewer raise?

### Answer

- **No dark-launch or gradual rollout.** A full traffic cut-over for a ranking rewrite risks immediate user-visible degradation with no mitigation short of a full rollback deploy.
- Feature flags allow percentage rollout, A/B comparison, and instant kill-switch without a code deploy — all absent here.
- A rollback deploy takes minutes; a feature flag toggle is near-instant.
- The reviewer should block the PR until a flag is added, or at minimum require a documented rollout plan with a canary traffic phase.

### Revised Code

```typescript
// Wrap the new ranking algorithm behind a feature flag
import { FeatureFlagService } from '@app/feature-flags';

@Injectable()
export class SearchRankingService {
  constructor(private readonly flags: FeatureFlagService) {}

  async rank(query: string, userId: string): Promise<Result[]> {
    if (await this.flags.isEnabled('search-ranking-v2', { userId })) {
      return this.rankV2(query); // new algorithm — gradual rollout via flag %
    }
    return this.rankV1(query);  // existing algorithm — safe fallback
  }
}
```

## Exercise 8

### Question

A PR ships a DB schema migration that drops a column used by a foreign-key constraint in a second service's read model. The second service is deployed by a different team on a separate release cycle. The PR author says: "They can update their service after we deploy."

What coordination concern exists?

### Answer

- **Uncoordinated breaking dependency.** The second service will throw runtime errors as soon as the column is dropped, regardless of whether it has been updated.
- This requires either a coordinated simultaneous deploy (risky across team boundaries) or a deprecation window: keep the column until the consuming service has migrated, then drop it in a follow-up.
- The downstream team must be notified and their migration must be merged and deployed before the column drop.
- The reviewer should request evidence of cross-team sign-off before approving.

### Revised Code

```sql
-- Phase 1: keep the column, add a default so the consuming service's read model
-- still resolves the FK while its migration is being prepared
-- (no schema change needed in this phase — the column stays)

-- Phase 2: consuming service migrates its read model to stop referencing the column
-- (deploy and verify by the owning team)

-- Phase 3: drop the column only after cross-team sign-off is confirmed
ALTER TABLE some_table DROP COLUMN deprecated_column;
```

```
Coordination checklist (to be completed before merge):
- [ ] Downstream team (service-X) notified via #team-channel / Jira ticket
- [ ] service-X migration PR merged and deployed to production
- [ ] Column drop PR approved by service-X tech lead
```

## Exercise 9

### Question

A PR introduces a new background job that runs a heavy aggregation query against the `events` table every 5 minutes. The table receives ~50 k inserts/minute during peak hours. There is no feature flag, no monitoring dashboard, and no runbook entry. The PR is targeted for a deploy during business hours.

What operational-readiness issues are present?

### Answer

- **No monitoring.** There is no dashboard or alert to detect if the job causes lock contention, query timeouts, or replication lag during peak load.
- **No runbook.** On-call engineers have no guidance on how to disable or tune the job if it causes incidents.
- **Risky deploy window.** A heavy table-scan job should be validated off-peak or behind a feature flag before being exposed to full production traffic.
- The PR needs: a query execution plan review, a job-level feature flag for emergency disable, an alert on job duration/error rate, and a runbook section before it can be safely merged.

### Revised Code

```typescript
@Injectable()
export class EventAggregationJob {
  constructor(
    private readonly flags: FeatureFlagService,
    private readonly metrics: MetricsService,
  ) {}

  @Cron('*/5 * * * *') // every 5 minutes
  async run(): Promise<void> {
    // Emergency kill-switch: toggle off instantly without a redeploy
    if (!(await this.flags.isEnabled('event-aggregation-job'))) {
      return;
    }

    const timer = this.metrics.startTimer('event_aggregation_job_duration');
    try {
      await this.aggregate();
      this.metrics.increment('event_aggregation_job_success');
    } catch (err) {
      this.metrics.increment('event_aggregation_job_error');
      throw err;
    } finally {
      timer.end(); // alert fires if p99 > threshold
    }
  }
}
```

```
# runbook/event-aggregation-job.md (excerpt)
## Emergency disable
Toggle feature flag `event-aggregation-job` to OFF in the feature-flag dashboard.
## Signs of trouble
- Alert: `event_aggregation_job_duration` p99 > 30 s → likely lock contention
- Alert: `event_aggregation_job_error` rate > 0 → check CloudWatch logs
```

## Exercise 10

### Question

A data migration script backfills a new `normalised_email` column for all 12 million rows in the `users` table. The PR description says the script will be run manually by the deploying engineer. There is no mention of estimated duration, row-lock strategy, or rollback procedure.

What should the reviewer flag?

### Answer

- **Undocumented one-time migration.** Without estimated duration and lock strategy, the deploying engineer cannot assess blast radius or plan a maintenance window.
- A full-table update at once acquires row-level locks on every affected row for the entire transaction duration (PostgreSQL and MySQL InnoDB both use row-level locking for `UPDATE`, not a table lock), which causes severe lock contention and replication lag across all 12 million rows; the script must be batched (e.g. 1 000 rows at a time with a short sleep between batches).
- There is no rollback procedure: if the script fails mid-way, partially backfilled data may cause inconsistent application behaviour.
- The PR must include: estimated runtime, batching strategy, idempotency (safe to re-run), and a rollback plan (e.g. set column back to NULL and re-run).
- Deployment steps for manual migration scripts must be checked into the repo (e.g. `docs/migrations/`) and referenced in the deploy runbook, not left to tribal knowledge.

### Revised Code

```typescript
// scripts/backfill-normalised-email.ts
// Idempotent, batched backfill — safe to re-run after a partial failure

const BATCH_SIZE = 1_000;
const SLEEP_MS = 100;

async function run(db: Db): Promise<void> {
  let lastId = 0;

  while (true) {
    const rows = await db.query<{ id: number; email: string }>(
      // Only touch rows not yet backfilled (idempotent)
      `SELECT id, email FROM users
         WHERE id > $1 AND normalised_email IS NULL
         ORDER BY id ASC LIMIT $2`,
      [lastId, BATCH_SIZE],
    );

    if (rows.length === 0) break;

    await db.query(
      `UPDATE users SET normalised_email = LOWER(TRIM(email))
         WHERE id = ANY($1::int[])`,
      [rows.map(r => r.id)],
    );

    lastId = rows[rows.length - 1].id;
    console.log(`Backfilled up to id=${lastId}`);

    await sleep(SLEEP_MS); // yield between batches to reduce lock pressure
  }
}

// Rollback: UPDATE users SET normalised_email = NULL; (re-run script to retry)
```
