# PR-001 — Add user data export endpoint

**Description:** Adds a new `GET /users/:id/export` endpoint that generates a CSV of a user's activity data and emails it to them.

---

## Files changed

### `src/users/users.controller.ts`

```typescript
@Get(':id/export')
async exportUserData(@Param('id') id: string, @Request() req: any) {
  const user = await this.usersService.findOne(id);
  if (user.id !== req.user.id) {
    throw new ForbiddenException();
  }
  return this.usersService.exportData(id);
}
```

---

### `src/users/users.service.ts`

```typescript
async exportData(userId: string): Promise<string> {
  const activities = await this.db.query(
    `SELECT * FROM activities WHERE user_id = '${userId}' ORDER BY created_at DESC`
  );

  let csv = 'date,action,metadata\n';
  for (const row of activities) {
    csv += `${row.created_at},${row.action},${JSON.stringify(row.metadata)}\n`;
  }

  await this.mailerService.send({
    to: activities[0].user_email,
    subject: 'Your data export',
    body: csv,
  });

  console.log(`Export done for user ${userId}, email: ${activities[0].user_email}`);
  return csv;
}
```

---

### `src/users/users.module.ts`

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([UserEntity, ActivityEntity])],
  controllers: [UsersController],
  providers: [UsersService, MailerService],
})
export class UsersModule {}
```

---

### `package.json` (diff)

```diff
+  "csv-writer": "latest",
+  "node-mailer": "latest",
```

---

### No tests added.

---

## Review

<details>
<summary>Show answer</summary>

### Security

- **SQL injection** (`users.service.ts`): `userId` is interpolated directly into the query string. Use a parameterized query: `this.db.query('SELECT * FROM activities WHERE user_id = $1 ORDER BY created_at DESC', [userId])`.
- **Object-level authorization gap** (`users.controller.ts`): The check `user.id !== req.user.id` only prevents one user from exporting another's data, but `req.user` comes from `@Request() req: any` — untyped. If the JWT guard is not applied to this route, `req.user` is `undefined` and the check throws instead of blocking. Confirm `@UseGuards(JwtAuthGuard)` is on the controller or this route.
- **PII in logs** (`users.service.ts`): `console.log(... email: ${activities[0].user_email})` logs a user's email address. Remove the email from the log line.

### Correctness

- **Crash on empty result** (`users.service.ts`): `activities[0].user_email` throws if `activities` is empty (user has no activity). Guard with `if (!activities.length)` before accessing index 0 and return early or throw a meaningful exception.
- **CSV injection**: values like `row.action` or `JSON.stringify(row.metadata)` may contain commas or newlines, breaking the CSV structure and potentially enabling formula injection in spreadsheet tools. Wrap each field in double quotes and escape internal double quotes.

### Performance

- **Unbounded query**: `SELECT * FROM activities` with no `LIMIT` will return the entire history for active users. Add pagination or a date-range cap, and stream/chunk the result rather than building the full CSV string in memory.
- **Denormalization smell**: `user_email` appears to be stored on every `activities` row rather than on the `users` table. This wastes storage and causes update anomalies if a user's email changes — every historical row would hold a stale value. The email should be fetched once from the `users` table via a JOIN, not read from `activities[0].user_email`.

### Observability

- **`console.log` instead of logger**: NestJS services should use the injected `Logger` service, not `console.log`, so log output is structured and respects the configured log level.
- **No error handling**: if `mailerService.send` throws, the error propagates unhandled. Wrap in try/catch, log the failure, and decide whether to still return the CSV or surface the error to the caller.

### Build & Dependencies

- **Unpinned dependencies**: `"csv-writer": "latest"` and `"node-mailer": "latest"` are unpinned. Pin to exact or bounded versions. Also note: the standard Node.js mailer package is `nodemailer`, not `node-mailer` — verify the package name is correct.

### Tests

- No tests were added for the new endpoint or the export logic. At minimum: a unit test for `exportData` covering the empty-activities edge case, and an integration test for the authorization check.

### Revised Code

```typescript
// users.controller.ts

// Fix: apply JwtAuthGuard so req.user is always populated; type req properly
@UseGuards(JwtAuthGuard)
@Get(':id/export')
async exportUserData(@Param('id') id: string, @Request() req: AuthenticatedRequest) {
  const user = await this.usersService.findOne(id);
  if (user.id !== req.user.id) {
    throw new ForbiddenException();
  }
  return this.usersService.exportData(id);
}
```

```typescript
// users.service.ts
import { Injectable, Logger, NotFoundException, InternalServerErrorException } from '@nestjs/common';

@Injectable()
export class UsersService {
  private readonly logger = new Logger(UsersService.name);

  async exportData(userId: string): Promise<string> {
    // Fix: parameterized query (SQL injection) + LIMIT (unbounded query)
    // Note: $1 is PostgreSQL syntax; MySQL/SQLite use ? instead
    const activities = await this.db.query(
      'SELECT a.*, u.email AS user_email FROM activities a JOIN users u ON u.id = a.user_id WHERE a.user_id = $1 ORDER BY a.created_at DESC LIMIT 10000',
      [userId]
    );

    // Fix: guard against empty result (crash on empty)
    if (!activities.length) {
      throw new NotFoundException(`No activity data found for user ${userId}`);
    }

    // Fix: email is now sourced from the `users` table via a JOIN rather than a
    // denormalized column — the JOIN occurs once per query
    const userEmail = activities[0].user_email;

    // Fix: CSV injection — wrap each field in double-quotes and escape internal quotes
    const escapeCsv = (value: string): string =>
      `"${String(value ?? '').replace(/"/g, '""')}"`;

    let csv = 'date,action,metadata\n';
    for (const row of activities) {
      csv += `${escapeCsv(row.created_at)},${escapeCsv(row.action)},${escapeCsv(JSON.stringify(row.metadata))}\n`;
    }

    // Fix: error handling around mailer; PII removed from log
    try {
      await this.mailerService.send({
        to: userEmail,
        subject: 'Your data export',
        body: csv,
      });
    } catch (err) {
      // Fix: use injected Logger instead of console.log; no PII in message
      this.logger.error(`Failed to send export email for user ${userId}`, err);
      throw new InternalServerErrorException('Export email could not be sent');
    }

    // Fix: structured logger, no PII (email omitted)
    this.logger.log(`Export completed for user ${userId}`);
    return csv;
  }
}
```

```diff
// package.json

- "csv-writer": "latest",
- "node-mailer": "latest",
+ "csv-writer": "1.6.0",
+ "nodemailer": "6.9.14",
```

</details>
