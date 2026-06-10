# PR-002 — Add password reset flow

**Description:** Implements a password reset flow: a user requests a reset by email, receives a token link, and submits a new password to redeem it.

---

## Files changed

### `src/auth/auth.controller.ts`

```typescript
@Post('password-reset/request')
async requestReset(@Body() dto: RequestResetDto) {
  await this.authService.sendResetToken(dto.email);
  return { message: 'If that email exists, a reset link was sent.' };
}

@Post('password-reset/redeem')
async redeemReset(@Body() dto: RedeemResetDto) {
  const user = await this.authService.redeemToken(dto.token);
  await this.authService.updatePassword(user.id, dto.newPassword);
  return { message: 'Password updated.' };
}
```

---

### `src/auth/auth.service.ts`

```typescript
async sendResetToken(email: string): Promise<void> {
  const user = await this.userRepository.findOne({ where: { email } });
  if (!user) return;

  const token = Math.random().toString(36).slice(2);
  const expiresAt = new Date(Date.now() + 3600_000);

  await this.resetTokenRepository.save({ userId: user.id, token, expiresAt });

  const link = `https://app.example.com/reset?token=${token}`;
  await this.mailerService.send({
    to: email,
    subject: 'Password reset',
    body: `Reset your password: ${link}`,
  });

  this.logger.log(`Reset token issued for user ${user.id}, email: ${email}`);
}

async redeemToken(token: string): Promise<UserEntity> {
  const record = await this.resetTokenRepository.findOne({ where: { token } });
  if (!record || record.expiresAt < new Date()) {
    throw new BadRequestException('Invalid or expired token');
  }
  await this.resetTokenRepository.delete({ token });
  return this.userRepository.findOne({ where: { id: record.userId } });
}

async updatePassword(userId: string, newPassword: string): Promise<void> {
  const hashed = await bcrypt.hash(newPassword, 8);
  await this.userRepository.update(userId, { password: hashed });
}
```

---

### `src/auth/dto/redeem-reset.dto.ts`

```typescript
export class RedeemResetDto {
  token: string;
  newPassword: string;
}
```

---

### `src/auth/entities/reset-token.entity.ts`

```typescript
@Entity('reset_tokens')
export class ResetTokenEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  userId: string;

  @Column()
  token: string;

  @Column()
  expiresAt: Date;

  @CreateDateColumn()
  createdAt: Date;
}
```

---

## Review

<details>
<summary>Show answer</summary>

### Security

- **Weak token generation** (`auth.service.ts`): `Math.random()` is not cryptographically secure. Replace with `crypto.randomBytes(32).toString('hex')` to generate an unguessable token.
- **Token stored in plaintext** (`auth.service.ts` / `reset-token.entity.ts`): The raw token is persisted to the database. If the table is leaked, all active tokens are compromised. Store a SHA-256 hash of the token in the DB and compare hashes on redemption — the plaintext is only ever sent in the email link.
- **PII in logs** (`auth.service.ts`): `this.logger.log(... email: ${email})` logs the user's email address on every reset request. Remove the email from the log line; the `userId` alone is sufficient for tracing.
- **No password strength validation** (`redeem-reset.dto.ts`): `newPassword` has no constraints. Add `class-validator` decorators (`@IsString()`, `@MinLength(8)`, etc.) so the controller rejects weak passwords before they reach the service.
- **Timing oracle on missing user** (`auth.service.ts`): Early-returning silently when `user` is `null` is correct for the response, but `sendResetToken` returns almost immediately in that case while a real user triggers async DB writes and email dispatch. A timing difference can confirm whether an email is registered. A fixed `sleep()` does not solve this — the real-user path has variable latency (DB writes, mailer RTT) that swamps any fixed delay, so it provides no meaningful constant-time guarantee. The correct remedy is to do the work unconditionally regardless of whether the email exists (e.g. silently enqueue a no-op email for unknown addresses), so the response time is indistinguishable to an attacker.

### Correctness

- **Null-dereference on deleted user** (`auth.service.ts`): `redeemToken` ends by returning `this.userRepository.findOne({ where: { id: record.userId } })`, which returns `UserEntity | null` in TypeORM v0.3+. If the user was deleted after the token was issued, this returns `null`. The caller (`redeemReset` in the controller) immediately accesses `user.id` with no null check, causing an unhandled `TypeError`. Fix: check the returned user is non-null before proceeding, or use `findOneOrFail`.
- **Race condition on token redemption** (`auth.service.ts`): `redeemToken` reads the record, checks expiry, and deletes it in three non-atomic steps. Two concurrent requests with the same token can both pass the expiry check before either delete completes. Use a single `DELETE … RETURNING` or a DB-level unique constraint with an optimistic-lock update so only one redemption wins.
- **Missing transaction across service calls** (`auth.controller.ts`): `redeemReset` calls `redeemToken` and then `updatePassword` as two separate service calls. If `redeemToken` succeeds but the process crashes before `updatePassword`, the token is consumed but the password is unchanged with no way for the user to retry. Combine both operations in a single service method wrapped in a transaction.
- **Missing `@Column({ unique: true })` on token** (`reset-token.entity.ts`): Without a unique constraint, a hash collision (however unlikely) or a bug could produce duplicate tokens, making `findOne` return an arbitrary record.

### Performance

- **No index on `token` column** (`reset-token.entity.ts`): `redeemToken` queries `reset_tokens` by the raw `token` value on every redemption. Without an index this is a full table scan. Add `@Index()` (or `@Column({ unique: true })`) on the `token` column.
- **Low bcrypt cost factor** (`auth.service.ts`): `bcrypt.hash(newPassword, 8)` uses a cost of 8, which is below the current recommended minimum of 10–12. Increase to at least 10.

### Observability

- **No log on successful redemption** (`auth.service.ts`): A password change is a high-value security event. Log it (without PII) at `warn` or `info` level with the `userId` and timestamp so it appears in the audit trail.
- **Error from `mailerService.send` swallowed** (`auth.service.ts`): If the mailer throws, `sendResetToken` will propagate an unhandled exception to the caller. Wrap in try/catch, log the failure, and decide whether to surface it — but at minimum it must be observable.

### Design & Architecture

- **Two controller actions, one missing transaction** (`auth.controller.ts` / `auth.service.ts`): The controller orchestrates two service calls (`redeemToken` + `updatePassword`) that must be atomic. Business logic that requires a transaction should live entirely inside the service layer, not be split across controller calls.
- **No expiry cleanup** (`reset-token.entity.ts`): Expired tokens accumulate in the table indefinitely. Add a scheduled job (e.g. `@Cron`) or a DB-level TTL strategy to purge rows where `expiresAt < NOW()`.

### Tests

- No tests were added. At minimum: a unit test for `sendResetToken` covering the missing-user path, a unit test for `redeemToken` covering the expired-token and already-consumed paths, and an integration test verifying that a redeemed token cannot be used a second time (replay protection).

### Revised Code

```typescript
// redeem-reset.dto.ts
import { IsString, MinLength, MaxLength } from 'class-validator';

export class RedeemResetDto {
  @IsString()
  token: string;

  @IsString()
  @MinLength(8)
  @MaxLength(128)
  newPassword: string;
}
```

```typescript
// reset-token.entity.ts
import { Column, CreateDateColumn, Entity, Index, PrimaryGeneratedColumn } from 'typeorm';

@Entity('reset_tokens')
export class ResetTokenEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  userId: string;

  @Index()
  @Column({ unique: true })
  tokenHash: string; // SHA-256 hex digest of the raw token; plaintext is only sent in the email link

  @Column()
  expiresAt: Date;

  @CreateDateColumn()
  createdAt: Date;
}
```

```typescript
// auth.service.ts
import * as crypto from 'crypto';

async sendResetToken(email: string): Promise<void> {
  const user = await this.userRepository.findOne({ where: { email } });

  // Always perform the same async operations regardless of whether the user
  // exists so that response timing does not reveal whether an email is registered.
  // For unknown addresses the send is a no-op (empty body); errors are swallowed
  // so the caller sees identical latency on both paths.
  if (!user) {
    await this.mailerService.send({ to: email, subject: 'Password reset', body: '' }).catch(() => {});
    return;
  }

  const rawToken = crypto.randomBytes(32).toString('hex');
  const tokenHash = crypto.createHash('sha256').update(rawToken).digest('hex');
  const expiresAt = new Date(Date.now() + 3600_000);

  await this.resetTokenRepository.save({ userId: user.id, tokenHash, expiresAt });

  const link = `https://app.example.com/reset?token=${rawToken}`;
  try {
    await this.mailerService.send({
      to: email,
      subject: 'Password reset',
      body: `Reset your password: ${link}`,
    });
  } catch (err) {
    this.logger.error(`Failed to send reset email for userId=${user.id}`, err);
    throw err; // or handle gracefully depending on product requirements
  }

  // Log the security event without PII — userId is sufficient for tracing.
  this.logger.log(`Reset token issued for userId=${user.id}`);
}

// Combine redeemToken + updatePassword into one transactional method so the
// controller makes a single call and atomicity is enforced at the service layer.
async redeemTokenAndUpdatePassword(rawToken: string, newPassword: string): Promise<void> {
  const tokenHash = crypto.createHash('sha256').update(rawToken).digest('hex');

  await this.dataSource.transaction(async (manager) => {
    // Atomic: delete the matching, non-expired row and return it in one statement.
    // If no row is deleted the token is invalid, expired, or already consumed.
    const result = await manager
      .createQueryBuilder()
      .delete()
      .from(ResetTokenEntity)
      .where('tokenHash = :tokenHash AND expiresAt > NOW()', { tokenHash })
      .returning('*') // NOTE: .returning() in TypeORM's DeleteQueryBuilder is PostgreSQL-specific.
                      // On other databases use a findOne + delete sequence instead.
      .execute();

    if (!result.affected || result.affected === 0) {
      throw new BadRequestException('Invalid or expired token');
    }

    const record = result.raw[0];
    const user = await manager.findOne(UserEntity, { where: { id: record.userId } });
    if (!user) {
      throw new BadRequestException('Invalid or expired token');
    }

    const hashed = await bcrypt.hash(newPassword, 12); // cost factor >= 10
    await manager.update(UserEntity, user.id, { password: hashed });

    this.logger.warn(`Password updated for userId=${user.id}`);
  });
}

// Nightly cleanup: remove expired tokens so the table does not grow unboundedly.
// Import { Cron, CronExpression } from '@nestjs/schedule' and enable ScheduleModule.
@Cron(CronExpression.EVERY_DAY_AT_MIDNIGHT)
async purgeExpiredTokens(): Promise<void> {
  const result = await this.resetTokenRepository
    .createQueryBuilder()
    .delete()
    .from(ResetTokenEntity)
    .where('expiresAt < NOW()')
    .execute();
  this.logger.log(`Purged ${result.affected ?? 0} expired reset token(s).`);
}
```

```typescript
// auth.controller.ts
@Post('password-reset/request')
async requestReset(@Body() dto: RequestResetDto) {
  await this.authService.sendResetToken(dto.email);
  return { message: 'If that email exists, a reset link was sent.' };
}

@Post('password-reset/redeem')
async redeemReset(@Body() dto: RedeemResetDto) {
  // Single service call — token redemption and password update are atomic.
  await this.authService.redeemTokenAndUpdatePassword(dto.token, dto.newPassword);
  return { message: 'Password updated.' };
}
```

</details>
