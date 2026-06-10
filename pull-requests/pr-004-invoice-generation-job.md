# PR-004 — Add monthly invoice generation cron job

**Description:** Introduces a scheduled cron job that runs on the first of each month, generates a PDF invoice for every active subscription, and persists the result to the database. Adds an `InvoiceEntity`, a migration, and the generation logic.

---

## Files changed

### `src/billing/invoice.entity.ts`

```typescript
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm';

@Entity('invoices')
export class InvoiceEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  subscriptionId: string;

  @Column()
  billingPeriod: string; // e.g. "2026-05"

  @Column({ type: 'bytea', nullable: true })
  pdfData: Buffer;

  @Column({ default: 'pending' })
  status: string;

  @CreateDateColumn()
  createdAt: Date;
}
```

---

### `src/billing/invoice.service.ts`

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { InvoiceEntity } from './invoice.entity';
import { SubscriptionEntity } from '../subscriptions/subscription.entity';
import { PdfService } from '../pdf/pdf.service';

@Injectable()
export class InvoiceService {
  private readonly logger = new Logger(InvoiceService.name);

  constructor(
    @InjectRepository(InvoiceEntity)
    private readonly invoiceRepo: Repository<InvoiceEntity>,
    @InjectRepository(SubscriptionEntity)
    private readonly subscriptionRepo: Repository<SubscriptionEntity>,
    private readonly pdfService: PdfService,
  ) {}

  async generateMonthlyInvoices(billingPeriod: string): Promise<void> {
    const subscriptions = await this.subscriptionRepo.find({
      where: { status: 'active' },
    });

    this.logger.log(`Generating invoices for ${subscriptions.length} subscriptions`);

    for (const sub of subscriptions) {
      const invoice = await this.pdfService.generate({
        subscriptionId: sub.id,
        customerId: sub.customerId,
        amount: sub.monthlyAmount,
        period: billingPeriod,
      });

      const entity = this.invoiceRepo.create({
        subscriptionId: sub.id,
        billingPeriod,
        pdfData: invoice,
        status: 'generated',
      });

      await this.invoiceRepo.save(entity);
    }

    this.logger.log(`Done generating invoices for period ${billingPeriod}`);
  }
}
```

---

### `src/billing/invoice.scheduler.ts`

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';
import { InvoiceService } from './invoice.service';

@Injectable()
export class InvoiceScheduler {
  private readonly logger = new Logger(InvoiceScheduler.name);

  constructor(private readonly invoiceService: InvoiceService) {}

  @Cron('0 2 1 * *') // 02:00 on the 1st of each month
  async handleMonthlyInvoiceGeneration(): Promise<void> {
    this.logger.log('Starting monthly invoice generation job');

    const now = new Date();
    const billingPeriod = `${now.getFullYear()}-${String(now.getMonth()).padStart(2, '0')}`;

    await this.invoiceService.generateMonthlyInvoices(billingPeriod);

    this.logger.log('Monthly invoice generation job completed');
  }
}
```

---

### `src/migrations/1717200000000-CreateInvoicesTable.ts`

```typescript
import { MigrationInterface, QueryRunner, Table } from 'typeorm';

export class CreateInvoicesTable1717200000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.createTable(
      new Table({
        name: 'invoices',
        columns: [
          { name: 'id', type: 'uuid', isPrimary: true, generationStrategy: 'uuid' },
          { name: 'subscription_id', type: 'uuid' },
          { name: 'billing_period', type: 'varchar' },
          { name: 'pdf_data', type: 'bytea', isNullable: true },
          { name: 'status', type: 'varchar', default: "'pending'" },
          { name: 'created_at', type: 'timestamp', default: 'now()' },
        ],
      }),
    );
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.dropTable('invoices');
  }
}
```

---

### No tests added.

---

## Review

<details>
<summary>Show answer</summary>

### Correctness

- **Wrong billing period month** (`invoice.scheduler.ts`): `now.getMonth()` returns 0-indexed months (June = 5). For a job running on 2026-06-01, the billing period produced is `"2026-05"` — which represents May in a 1-indexed system, not June. Fix: use `now.getMonth() + 1` and decide explicitly whether to bill the current or previous period.

- **No idempotency guard** (`invoice.service.ts`): `generateMonthlyInvoices` performs no check for an existing invoice before inserting. If the job runs twice (restart, retry, duplicate trigger), every active subscription receives a duplicate invoice and duplicate PDF. Add a unique constraint on `(subscription_id, billing_period)` in the migration and a pre-check or upsert in the service.

- **Silent no-op on empty `subscriptions`** (`invoice.service.ts`): An empty array does not crash — the `for` loop simply has zero iterations and the method returns normally. However, if `findAll()` returns an empty array due to a misconfigured query or a deployment issue, the job completes silently with no invoices generated and no alert. Add a guard after the `find` call: if `subscriptions.length === 0`, log a warning (or throw, depending on the desired severity) so that a zero-subscription result is immediately visible rather than a silent black hole.

### Performance

- **N+1 queries** (`invoice.service.ts`): `subscriptionRepo.find({ where: { status: 'active' } })` loads every active subscription into memory at once with no pagination. For large datasets this will exhaust memory and connection pool time. Implement cursor-based pagination or use a `QueryRunner` with `LIMIT`/`OFFSET` batches. Additionally, `pdfService.generate` and `invoiceRepo.save` are called sequentially inside the loop — for thousands of subscriptions this is extremely slow. `Promise.allSettled` alone launches all promises simultaneously and provides no concurrency control; instead, process subscriptions in fixed-size chunks (e.g. loop over batches of N and call `Promise.allSettled` per chunk) or use a concurrency-limiting library such as `p-limit`.

- **Unbounded `bytea` column in entity** (`invoice.entity.ts`): Storing the raw PDF as `bytea` directly on the invoices row means every query that touches `InvoiceEntity` (even a simple count or status check) may hydrate the full binary blob unless projections are applied everywhere. Store PDFs in object storage (S3/GCS) and keep only a reference URL in the row.

### Context & System-Level

- **No distributed locking** (`invoice.scheduler.ts`): `@Cron` fires on every pod independently. In a multi-replica deployment (typical in Kubernetes), all replicas will execute `handleMonthlyInvoiceGeneration` simultaneously, producing duplicate invoices and redundant PDF generation load. Use a distributed lock (e.g., Redis `SET NX PX`, or `pg_try_advisory_lock`) or a leader-election mechanism before entering the job body.

- **No deployment-safe rollout consideration** (`invoice.scheduler.ts` / migration): The migration adds the `invoices` table but there is no column-level unique constraint on `(subscription_id, billing_period)`. Deploying the new code before or after the migration runs (in a rolling deploy) can leave a window where duplicates are inserted with no DB-level protection.

### Observability

- **No error handling or per-subscription observability** (`invoice.service.ts`): A single `pdfService.generate` or `invoiceRepo.save` failure inside the loop throws and aborts the entire batch — all remaining subscriptions are silently skipped. Wrap each iteration in a `try/catch`, log the error with the `subscriptionId`, increment a failure counter, and continue. Emit a structured metric (failed count, success count) at the end so alerting can fire on partial failures.

- **Job duration not tracked** (`invoice.scheduler.ts`): The scheduler logs start and end but does not record elapsed time or outcome metrics. Add `Date.now()` timing and log the duration so slow runs are detectable.

### Maintainability

- **`billingPeriod` is an untyped `string`** (`invoice.entity.ts`, `invoice.service.ts`): The format `"YYYY-MM"` is a convention enforced nowhere. A caller passing `"2026-6"`, `"June 2026"`, or an ISO timestamp would produce inconsistent records that break idempotency checks and invoice lookups. Use a branded type, a `Date`, or a validated DTO with an explicit format check.

- **`status` column is an untyped `string`** (`invoice.entity.ts`): Values like `'pending'`, `'generated'`, and any future states are stringly typed. Define a TypeScript `enum` and a corresponding Postgres `CHECK` constraint or enum type.

### Migration

- **`id` column missing `isGenerated: true`** (`1717200000000-CreateInvoicesTable.ts`): The migration defines `generationStrategy: 'uuid'` on the `id` column, but in TypeORM's `TableColumnOptions` `generationStrategy` alone does not configure auto-generation — `isGenerated: true` is also required. Without it, TypeORM will not instruct the database to auto-populate the column. Additionally, a `default` expression should be set explicitly for PostgreSQL (e.g. `default: 'uuid_generate_v4()'`, or `gen_random_uuid()` for PostgreSQL 13+) so that the column also auto-generates when rows are inserted outside of TypeORM (e.g. via raw SQL in other migrations or seed scripts).

### Tests

- No tests were added. The job touches billing-critical data and should have: a unit test for the off-by-one month calculation, a unit test for the idempotency path (duplicate run produces no second row), and an integration test verifying the distributed-lock path prevents concurrent execution.

### Revised Code

```typescript
// invoice.entity.ts
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn, ValueTransformer } from 'typeorm';

// Fix: use an enum for status instead of a plain string
export enum InvoiceStatus {
  Pending = 'pending',
  Generated = 'generated',
}

// Fix: use a branded/validated type for billingPeriod instead of a bare string.
// A lightweight value object enforces the YYYY-MM format at construction time.
export class BillingPeriod {
  private constructor(readonly value: string) {}

  static of(year: number, month: number): BillingPeriod {
    // month must be 1-indexed (1–12)
    if (month < 1 || month > 12) throw new Error(`Invalid month: ${month}`);
    return new BillingPeriod(`${year}-${String(month).padStart(2, '0')}`);
  }

  static fromString(raw: string): BillingPeriod {
    if (!/^\d{4}-\d{2}$/.test(raw)) throw new Error(`Invalid BillingPeriod string: ${raw}`);
    return new BillingPeriod(raw);
  }

  toString(): string {
    return this.value;
  }
}

// Fix: ValueTransformer bridges the BillingPeriod value object to the varchar column,
// letting TypeScript see BillingPeriod while the DB stores a plain "YYYY-MM" string.
const billingPeriodTransformer: ValueTransformer = {
  to(value: BillingPeriod): string {
    return value.toString();
  },
  from(raw: string): BillingPeriod {
    return BillingPeriod.fromString(raw);
  },
};

@Entity('invoices')
export class InvoiceEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  subscriptionId: string;

  // Fix: typed as BillingPeriod at the TypeScript level; the transformer serialises
  // to/from the varchar "YYYY-MM" column so callers never handle raw strings.
  @Column({ transformer: billingPeriodTransformer })
  billingPeriod: BillingPeriod;

  // Fix: store only a reference URL instead of the raw binary blob.
  // The PDF itself lives in object storage (S3/GCS).
  @Column({ nullable: true })
  pdfUrl: string | null;

  // Fix: use the InvoiceStatus enum; add a DB-level CHECK constraint.
  @Column({ type: 'varchar', default: InvoiceStatus.Pending })
  status: InvoiceStatus;

  @CreateDateColumn()
  createdAt: Date;
}
```

```typescript
// invoice.service.ts

import pLimit from 'p-limit';

const BATCH_CONCURRENCY = 10; // tune to match DB pool size / PDF service capacity

@Injectable()
export class InvoiceService {
  private readonly logger = new Logger(InvoiceService.name);

  async generateMonthlyInvoices(billingPeriod: BillingPeriod): Promise<void> {
    const period = billingPeriod.toString();
    let successCount = 0;
    let failureCount = 0;

    // Fix: paginate — do not load all active subscriptions into memory at once.
    const PAGE_SIZE = 200;
    let page = 0;
    // Fix: create the limiter once outside the loop so the concurrency budget is
    // shared across all pages rather than reset to BATCH_CONCURRENCY on every iteration.
    const limit = pLimit(BATCH_CONCURRENCY);

    while (true) {
      const subscriptions = await this.subscriptionRepo.find({
        where: { status: 'active' },
        skip: page * PAGE_SIZE,
        take: PAGE_SIZE,
      });

      // Fix: warn loudly when the first page returns nothing; avoid silent no-op.
      if (page === 0 && subscriptions.length === 0) {
        this.logger.warn('No active subscriptions found — no invoices generated');
        break;
      }

      if (subscriptions.length === 0) break;

      // Fix: concurrency-limited processing instead of fully sequential or fully parallel.
      await Promise.allSettled(
        subscriptions.map((sub) =>
          limit(async () => {
            // Fix: per-subscription try/catch so one failure does not abort the batch.
            try {
              // Fix: idempotency check — skip if an invoice already exists for this period.
              const existing = await this.invoiceRepo.findOne({
                where: { subscriptionId: sub.id, billingPeriod: period },
              });
              if (existing) {
                this.logger.warn(
                  `Invoice already exists for subscription ${sub.id} period ${period} — skipping`,
                );
                return;
              }

              const pdfUrl = await this.pdfService.generateAndUpload({
                subscriptionId: sub.id,
                customerId: sub.customerId,
                amount: sub.monthlyAmount,
                period,
              });

              const entity = this.invoiceRepo.create({
                subscriptionId: sub.id,
                billingPeriod: period,
                pdfUrl,
                status: InvoiceStatus.Generated,
              });
              await this.invoiceRepo.save(entity);
              successCount++;
            } catch (err) {
              failureCount++;
              this.logger.error(
                `Failed to generate invoice for subscription ${sub.id}: ${(err as Error).message}`,
                (err as Error).stack,
              );
            }
          }),
        ),
      );

      page++;
    }

    // Fix: emit structured outcome metrics for alerting on partial failures.
    this.logger.log(
      `Invoice generation for ${period} complete — success: ${successCount}, failures: ${failureCount}`,
    );
    if (failureCount > 0) {
      // Emit a counter metric here (e.g. via StatsD / Prometheus client).
    }
  }
}
```

```typescript
// invoice.scheduler.ts

@Injectable()
export class InvoiceScheduler {
  private readonly logger = new Logger(InvoiceScheduler.name);

  constructor(
    private readonly invoiceService: InvoiceService,
    private readonly lockService: DistributedLockService, // e.g. Redis SET NX PX wrapper
  ) {}

  @Cron('0 2 1 * *')
  async handleMonthlyInvoiceGeneration(): Promise<void> {
    // Fix: acquire a distributed lock so only one replica executes the job.
    const acquired = await this.lockService.tryAcquire('invoice-generation-monthly', 3600_000);
    if (!acquired) {
      this.logger.log('Distributed lock not acquired — skipping (another replica is running)');
      return;
    }

    const startMs = Date.now();
    this.logger.log('Starting monthly invoice generation job');

    try {
      const now = new Date();
      // Fix: getMonth() is 0-indexed; add 1 so June → month 6 (current period).
      // Decide intentionally whether to bill the current month or the previous one.
      const billingPeriod = BillingPeriod.of(now.getFullYear(), now.getMonth() + 1);

      await this.invoiceService.generateMonthlyInvoices(billingPeriod);
    } finally {
      await this.lockService.release('invoice-generation-monthly');
      // Fix: log elapsed duration so slow runs are immediately visible.
      this.logger.log(`Monthly invoice generation job completed in ${Date.now() - startMs}ms`);
    }
  }
}
```

```typescript
// 1717200000000-CreateInvoicesTable.ts

public async up(queryRunner: QueryRunner): Promise<void> {
  await queryRunner.createTable(
    new Table({
      name: 'invoices',
      columns: [
        {
          name: 'id',
          type: 'uuid',
          isPrimary: true,
          // Fix: isGenerated must be true for TypeORM to wire up auto-generation;
          // also set an explicit default so raw-SQL inserts outside TypeORM still work.
          isGenerated: true,
          generationStrategy: 'uuid',
          default: 'gen_random_uuid()',
        },
        { name: 'subscription_id', type: 'uuid' },
        { name: 'billing_period', type: 'varchar(7)' }, // "YYYY-MM"
        // Fix: store only the PDF URL; remove the unbounded bytea column.
        { name: 'pdf_url', type: 'varchar', isNullable: true },
        {
          name: 'status',
          type: 'varchar',
          default: "'pending'",
          // Fix: DB-level constraint mirrors the InvoiceStatus enum.
        },
        { name: 'created_at', type: 'timestamp', default: 'now()' },
      ],
      // Fix: unique constraint enforces idempotency at the DB level.
      uniques: [
        { name: 'UQ_invoices_subscription_billing_period', columnNames: ['subscription_id', 'billing_period'] },
      ],
      // Fix: CHECK constraint enforces valid status values.
      checks: [
        { name: 'CHK_invoices_status', expression: `status IN ('pending', 'generated')` },
      ],
    }),
  );
}
```

</details>
