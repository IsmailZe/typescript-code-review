# PR-006 — Add audit log table

**Description:** Introduces an `audit_logs` PostgreSQL table via a TypeORM migration and entity, a NestJS `AuditService` that writes an audit event on every user action, and wires it into the users controller.

---

## Files changed

### `src/database/migrations/1717500000000-CreateAuditLogs.ts`

```typescript
import { MigrationInterface, QueryRunner } from 'typeorm';

export class CreateAuditLogs1717500000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      ALTER TABLE users ADD COLUMN last_audit_at TIMESTAMP;

      CREATE TABLE audit_logs (
        id          SERIAL PRIMARY KEY,
        user_id     UUID NOT NULL,
        action      VARCHAR(255) NOT NULL,
        payload     JSONB,
        created_at  TIMESTAMP NOT NULL DEFAULT NOW()
      );

      CREATE INDEX idx_audit_logs_user_id ON audit_logs (user_id);
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`DROP TABLE audit_logs;`);
  }
}
```

---

### `src/audit/audit-log.entity.ts`

```typescript
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm';

@Entity('audit_logs')
export class AuditLogEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'uuid' })
  userId: string;

  @Column({ length: 255 })
  action: string;

  @Column({ type: 'jsonb', nullable: true })
  payload: Record<string, unknown>;

  @CreateDateColumn()
  createdAt: Date;
}
```

---

### `src/audit/audit.service.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { AuditLogEntity } from './audit-log.entity';

@Injectable()
export class AuditService {
  constructor(
    @InjectRepository(AuditLogEntity)
    private readonly auditRepo: Repository<AuditLogEntity>,
  ) {}

  async log(userId: string, action: string, payload?: Record<string, unknown>): Promise<void> {
    const entry = this.auditRepo.create({ userId, action, payload });
    await this.auditRepo.save(entry);

    await this.auditRepo.query(
      `UPDATE users SET last_audit_at = NOW() WHERE id = '${userId}'`,
    );

    console.log(`[audit] user=${userId} action=${action}`);
  }
}
```

---

### `src/users/users.controller.ts`

```typescript
import { Controller, Post, Body, Param, UseGuards, Request } from '@nestjs/common';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';
import { UsersService } from './users.service';
import { AuditService } from '../audit/audit.service';

@Controller('users')
@UseGuards(JwtAuthGuard)
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
    private readonly auditService: AuditService,
  ) {}

  @Post(':id/profile')
  async updateProfile(
    @Param('id') id: string,
    @Body() dto: UpdateProfileDto,
    @Request() req: any,
  ) {
    const updated = await this.usersService.updateProfile(id, dto);

    await this.auditService.log(id, 'profile.updated', dto as Record<string, unknown>);

    return updated;
  }

  @Post(':id/password')
  async changePassword(
    @Param('id') id: string,
    @Body() dto: ChangePasswordDto,
    @Request() req: any,
  ) {
    const result = await this.usersService.changePassword(id, dto);

    await this.auditService.log(id, 'password.changed', dto as Record<string, unknown>);

    return result;
  }
}
```

---

### No tests added.

---

## Review

<details>
<summary>Show answer</summary>

### Maintainability — Migration Safety

- **`down()` does not reverse the `ALTER TABLE`** (`CreateAuditLogs1717500000000.ts`): The `down` migration drops `audit_logs` but never removes the `last_audit_at` column added to `users`. Rolling back leaves the schema in an inconsistent state. Add `ALTER TABLE users DROP COLUMN last_audit_at;` to `down`.
- **Two DDL statements in one `query()` call** (`CreateAuditLogs1717500000000.ts`): Bundling the `ALTER TABLE`, `CREATE TABLE`, and `CREATE INDEX` into a single string makes it impossible for TypeORM to run them as separate statements with proper error isolation. Split into three `queryRunner.query()` calls so a failure on any one statement is clearly attributed and individually retryable.
- **`ALTER TABLE users` takes an `ACCESS EXCLUSIVE` lock** (`CreateAuditLogs1717500000000.ts`): Adding a nullable column with no DEFAULT (as this migration already does) is a metadata-only, effectively instant operation in PostgreSQL 11+. The `ACCESS EXCLUSIVE` lock is held for milliseconds, not for the duration of a table scan. The lock concern applies when adding a `NOT NULL` column with a non-null DEFAULT on older PostgreSQL versions, which triggers a full table rewrite. This is not a problem with this specific statement, but watch out for future migrations that add `NOT NULL` columns with defaults — those require a concurrent back-fill strategy (add nullable, back-fill in batches, then set `NOT NULL`).

### Performance

- **Synchronous audit write on every request** (`users.controller.ts` / `audit.service.ts`): `await this.auditService.log(...)` is called inline in the request handler, adding a database round-trip to every `POST /profile` and `POST /password` call. Audit writes are non-critical and should be fire-and-forget (emit an event / push to a queue) so they do not inflate response latency.
- **No batching** (`audit.service.ts`): High-traffic endpoints calling `auditRepo.save()` one row at a time will generate one `INSERT` per request. Audit events should be buffered and flushed in batches (e.g., via a dedicated queue consumer or a debounced bulk-insert). Additionally, `save()` is unnecessary overhead for append-only audit rows — it loads the entity into the identity map and sets up change-tracking. Prefer `this.auditRepo.insert({ userId, action, payload })` which issues a direct INSERT and is faster for write-only operations.
- **Extra `UPDATE users` on every audit event** (`audit.service.ts`): The `last_audit_at` back-fill update is a second write to the `users` table on every audit call, doubling the write pressure and acquiring a row lock on `users`. If `last_audit_at` is actually needed, compute it at query time with a `MAX(created_at)` join on `audit_logs` rather than maintaining a denormalized column.

### Design & Architecture

- **Controller calling `AuditService` directly** (`users.controller.ts`): Audit logging is a cross-cutting concern and belongs in an interceptor (e.g., a `NestJS` `Interceptor`) or as a domain event emitted by `UsersService`, not scattered across controller action handlers. Embedding it in the controller couples every future endpoint author to remember to call `auditService.log`, and means the controller has two responsibilities.
- **Raw SQL with string interpolation in a service** (`audit.service.ts`): `UPDATE users SET last_audit_at = NOW() WHERE id = '${userId}'` interpolates `userId` directly — SQL injection risk. Use a parameterized query: `this.auditRepo.query('UPDATE users SET last_audit_at = NOW() WHERE id = $1', [userId])` — `Repository.query()` accepts a parameters array as the second argument and supports the `$1` placeholder syntax, no `QueryRunner` injection needed. Or better, use the TypeORM repository API (`usersRepo.update(userId, { lastAuditAt: new Date() })`).

### Correctness

- **Sensitive data written to audit payload** (`users.controller.ts`): `dto as Record<string, unknown>` is passed verbatim as the audit payload for both `updateProfile` and `changePassword`. The `ChangePasswordDto` will contain the raw (or hashed) password. Passwords must never be persisted to an audit log. Strip or omit sensitive fields before passing to `auditService.log`.

### Observability

- **`console.log` instead of structured logger** (`audit.service.ts`): NestJS services should inject and use `Logger` (or a Pino/Winston adapter) rather than `console.log`, so logs are structured, level-aware, and carry context like request IDs. Replace with `this.logger.log({ userId, action }, 'audit event recorded')`.
- **No error handling around audit write** (`audit.service.ts` / `users.controller.ts`): If `auditRepo.save()` throws (e.g., DB unavailable), the exception propagates up and causes the entire `updateProfile` or `changePassword` request to fail. Audit logging failure should not abort the primary operation — wrap in try/catch, log the error, and let the request succeed.

### Tests

- No tests were added. At minimum: a unit test for `AuditService.log` covering the SQL-injection-safe path and error-swallowing behavior; a unit test for the controller verifying that a DB failure in the audit service does not break the primary response; and an integration test confirming audit rows are inserted correctly.

### Revised Code

```typescript
// 1717500000000-CreateAuditLogs.ts

public async up(queryRunner: QueryRunner): Promise<void> {
  await queryRunner.query(`
    ALTER TABLE users ADD COLUMN last_audit_at TIMESTAMP;
  `);
  await queryRunner.query(`
    CREATE TABLE audit_logs (
      id          SERIAL PRIMARY KEY,
      user_id     UUID NOT NULL,
      action      VARCHAR(255) NOT NULL,
      payload     JSONB,
      created_at  TIMESTAMP NOT NULL DEFAULT NOW()
    );
  `);
  await queryRunner.query(`
    CREATE INDEX idx_audit_logs_user_id ON audit_logs (user_id);
  `);
}

public async down(queryRunner: QueryRunner): Promise<void> {
  await queryRunner.query(`DROP TABLE audit_logs;`);
  await queryRunner.query(`ALTER TABLE users DROP COLUMN last_audit_at;`);
}
```

```typescript
// audit.service.ts

import { Injectable, Logger } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { AuditLogEntity } from './audit-log.entity';

@Injectable()
export class AuditService {
  private readonly logger = new Logger(AuditService.name);

  constructor(
    @InjectRepository(AuditLogEntity)
    private readonly auditRepo: Repository<AuditLogEntity>,
  ) {}

  async log(userId: string, action: string, payload?: Record<string, unknown>): Promise<void> {
    try {
      await this.auditRepo.insert({ userId, action, payload });
      this.logger.log({ userId, action }, 'audit event recorded');
    } catch (err) {
      this.logger.error({ userId, action, err }, 'audit write failed — primary operation unaffected');
    }
  }
}
```

```typescript
// users.controller.ts

@Post(':id/profile')
async updateProfile(
  @Param('id') id: string,
  @Body() dto: UpdateProfileDto,
  @Request() req: any,
) {
  const updated = await this.usersService.updateProfile(id, dto);
  // Explicit allowlist — add/remove fields here whenever UpdateProfileDto changes.
  // Never pass the full DTO blindly in case a sensitive field is added in future.
  const { displayName, bio, avatarUrl } = dto;
  this.auditService
    .log(id, 'profile.updated', { displayName, bio, avatarUrl })
    .catch(err => this.logger.error('Audit log failed', err.stack));
  return updated;
}

@Post(':id/password')
async changePassword(
  @Param('id') id: string,
  @Body() dto: ChangePasswordDto,
  @Request() req: any,
) {
  const result = await this.usersService.changePassword(id, dto);
  // Omit sensitive fields — never log raw passwords.
  const { currentPassword: _c, newPassword: _n, ...safePayload } = dto as any;
  this.auditService
    .log(id, 'password.changed', safePayload)
    .catch(err => this.logger.error('Audit log failed', err.stack));
  return result;
}
```

</details>
