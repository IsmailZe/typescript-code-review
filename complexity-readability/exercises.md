# Complexity & Readability — Exercises

## Exercise 1

### Question

```typescript
@Injectable()
export class ReportService {
  async generate(userId: string, options: ReportOptions): Promise<Report> {
    const user = await this.userRepo.findById(userId);
    if (!user) throw new NotFoundException('User not found');
    const subs = await this.subRepo.findByUser(userId);
    let total = 0;
    let active = 0;
    let expired = 0;
    for (const s of subs) {
      total++;
      if (s.status === 'active') {
        active++;
      } else if (s.status === 'expired') {
        expired++;
      }
    }
    const plan = await this.planRepo.findById(user.planId);
    const features = plan ? plan.features : [];
    const usageRecords = await this.usageRepo.findByUser(userId, options.from, options.to);
    let usageTotal = 0;
    for (const r of usageRecords) {
      usageTotal += r.value;
    }
    const limit = plan ? plan.limit : 0;
    const exceeded = usageTotal > limit;
    return { user, subs: { total, active, expired }, features, usage: usageTotal, exceeded };
  }
}
```

### Answer

**Verdict: request changes — function does too much.**

- The method fetches users, aggregates subscriptions, loads plan details, and computes usage — four distinct responsibilities in one function.
- Subscription aggregation and usage calculation are each self-contained concerns; extract them into private helpers (e.g. `aggregateSubscriptions`, `computeUsage`).
- The function has multiple distinct concerns (user lookup, subscription aggregation, plan loading, usage calculation) and will grow further; splitting it now keeps each piece independently testable.

### Revised Code

```typescript
@Injectable()
export class ReportService {
  async generate(userId: string, options: ReportOptions): Promise<Report> {
    const user = await this.userRepo.findById(userId);
    if (!user) throw new NotFoundException('User not found');

    const subs = await this.subRepo.findByUser(userId);
    const subSummary = this.aggregateSubscriptions(subs);

    const plan = await this.planRepo.findById(user.planId);
    const features = plan?.features ?? [];

    const usageRecords = await this.usageRepo.findByUser(userId, options.from, options.to);
    const { usageTotal, exceeded } = this.computeUsage(usageRecords, plan?.limit ?? 0);

    return { user, subs: subSummary, features, usage: usageTotal, exceeded };
  }

  private aggregateSubscriptions(subs: Subscription[]): { total: number; active: number; expired: number } {
    return subs.reduce(
      (acc, s) => {
        acc.total++;
        if (s.status === 'active') acc.active++;
        else if (s.status === 'expired') acc.expired++;
        return acc;
      },
      { total: 0, active: 0, expired: 0 },
    );
  }

  private computeUsage(records: UsageRecord[], limit: number): { usageTotal: number; exceeded: boolean } {
    const usageTotal = records.reduce((sum, r) => sum + r.value, 0);
    return { usageTotal, exceeded: usageTotal > limit };
  }
}
```

---

## Exercise 2

### Question

```typescript
async function processOrder(order: Order): Promise<void> {
  if (order.status === 'pending') {
    if (order.items.length > 0) {
      if (order.customer.isVerified) {
        if (order.paymentMethod !== null) {
          await this.chargeService.charge(order);
          order.status = 'charged';
          await this.orderRepo.save(order);
        }
      }
    }
  }
}
```

### Answer

**Verdict: request changes — deeply nested conditions hide the happy path.**

- Four levels of nesting make it hard to see what the function actually does at a glance.
- Replace with early-return guards: `if (order.status !== 'pending') return;`, `if (!order.items.length) return;`, etc.
- The happy path (charge + save) should be the last, unindented statement in the function.

### Revised Code

```typescript
async function processOrder(order: Order): Promise<void> {
  if (order.status !== 'pending') return;
  if (!order.items.length) return;
  if (!order.customer.isVerified) return;
  if (order.paymentMethod === null) return;

  await this.chargeService.charge(order);
  order.status = 'charged';
  await this.orderRepo.save(order);
}
```

---

## Exercise 3

### Question

```typescript
const x = await this.repo.find(id);
const flag = x && x.sub && x.sub.exp > Date.now();
if (!flag) {
  throw new ForbiddenException();
}
```

### Answer

**Verdict: request changes — poor naming obscures intent.**

- `x` and `flag` reveal nothing about what is being checked.
- Rename `x` to `subscription` and `flag` to `isSubscriptionActive`.
- Booleans should be named as predicates (`isActive`, `hasValidSubscription`), not generic states (`flag`).
- `exp` is a property on the nested object returned from the repo (`x.sub.exp`), not a locally declared variable, so it cannot be renamed in isolation. Fixing it requires introducing an intermediate variable (e.g. `const expiresAt = subscription.sub.exp`) or changing the data model — a broader refactor that should be tracked separately.

### Revised Code

```typescript
const subscription = await this.repo.find(id);
const isSubscriptionActive = subscription && subscription.sub && subscription.sub.exp > Date.now();
if (!isSubscriptionActive) throw new ForbiddenException();
```

---

## Exercise 4

### Question

```typescript
// Loop through users and send email
for (const user of users) {
  await this.mailer.send(user.email, template);
}
```

### Answer

**Verdict: approve — but drop the comment.**

- The comment restates exactly what the code says; it adds no information.
- Comments should explain *why* something is done (e.g. a non-obvious business rule), not *what* the code does.
- Delete the comment; the loop is self-evident.

### Revised Code

```typescript
for (const user of users) {
  await this.mailer.send(user.email, template);
}
```

---

## Exercise 5

### Question

```typescript
class UserRepository {
  // TODO: clean this up
  async runDbFetch(id: string): Promise<User | null> {
    return this.db.query(`SELECT * FROM users WHERE id = $1`, [id]);
  }
}
```

### Answer

**Verdict: request changes — two issues.**

- The function name `runDbFetch` describes implementation, not intent. Rename to `findUserById` or `getUser`.
- The TODO comment is open-ended with no ticket reference. Either fix it now, delete it, or replace it with `// TODO(CS-1234): refactor query builder usage`.

### Revised Code

```typescript
class UserRepository {
  // TODO(CS-1234): refactor query builder usage
  async findUserById(id: string): Promise<User | null> {
    return this.db.query(`SELECT * FROM users WHERE id = $1`, [id]);
  }
}
```

---

## Exercise 6

### Question

A PR removes a deprecated code path that was previously guarded by the feature flag `ENABLE_LEGACY_CHECKOUT`. The flag is deleted from the flag constants file, but the following remains in the codebase:

```typescript
// packages/service-checkout/src/checkout.service.ts
if (this.featureFlags.isEnabled(FeatureFlag.ENABLE_LEGACY_CHECKOUT)) {
  return this.legacyCheckout(order);
}
return this.newCheckout(order);
```

### Answer

**Verdict: request changes — dead code not fully removed.**

- Deleting the flag constant without removing the call site leaves a reference to a non-existent flag; this will cause a compile-time TypeScript error.
- The entire `if` branch and `legacyCheckout` method are now unreachable and should be deleted.
- Deprecated paths must be cleaned up completely, not just have their flag removed.

### Revised Code

```typescript
// packages/service-checkout/src/checkout.service.ts
return this.newCheckout(order);
```

---

## Exercise 7

### Question

```typescript
import { Logger } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as _ from 'lodash';

@Injectable()
export class NotificationService {
  private readonly logger = new Logger(NotificationService.name);

  constructor(private readonly mailer: MailerService) {}

  async notify(userId: string): Promise<void> {
    const user = await this.mailer.getUser(userId);
    this.logger.log(`Notifying ${user.email}`);
    await this.mailer.send(user.email);
  }
}
```

### Answer

**Verdict: request changes — unused imports.**

- `ConfigService` and `lodash` are imported but never used; remove them.
- Unused imports are dead code: they add noise, inflate bundle size, and create misleading dependency signals.

### Revised Code

```typescript
import { Injectable, Logger } from '@nestjs/common';

@Injectable()
export class NotificationService {
  private readonly logger = new Logger(NotificationService.name);

  constructor(private readonly mailer: MailerService) {}

  async notify(userId: string): Promise<void> {
    const user = await this.mailer.getUser(userId);
    this.logger.log(`Notifying ${user.email}`);
    await this.mailer.send(user.email);
  }
}
```

---

## Exercise 8

### Question

Two services in the same module handle "not found" cases differently:

```typescript
// user.service.ts
const user = await this.repo.findOne({ where: { id } });
if (!user) return null;

// account.service.ts
const account = await this.repo.findOne({ where: { id } });
if (!account) throw new NotFoundException(`Account ${id} not found`);
```

A new `subscription.service.ts` is added that also returns `null` on not-found.

### Answer

**Verdict: request changes — inconsistency warrants a decision.**

- The codebase already has two conflicting patterns; the new service should not silently extend the inconsistency.
- Flag in review: ask the author to align with the team convention (preferably throwing `NotFoundException` at the service boundary so callers do not need null checks).
- If no convention exists, propose one and apply it consistently across all three services in this PR.

### Revised Code

```typescript
// user.service.ts
const user = await this.repo.findOne({ where: { id } });
if (!user) throw new NotFoundException(`User ${id} not found`);

// account.service.ts
const account = await this.repo.findOne({ where: { id } });
if (!account) throw new NotFoundException(`Account ${id} not found`);

// subscription.service.ts
const subscription = await this.repo.findOne({ where: { id } });
if (!subscription) throw new NotFoundException(`Subscription ${id} not found`);
```

---

## Exercise 9

### Question

```typescript
async function isEligible(
  user: User,
  plan: Plan,
  accountAge: number,
  featureEnabled: boolean,
  region: string,
): Promise<boolean> {
  return (
    user.isActive &&
    !user.isBanned &&
    plan.tier === 'premium' &&
    accountAge >= 30 &&
    featureEnabled &&
    region !== 'restricted'
  );
}
```

### Answer

**Verdict: request changes — long boolean chain needs decomposition.**

- Six conditions in a single expression are hard to read and hard to test in isolation.
- Extract named sub-predicates: `const isUserStanding = user.isActive && !user.isBanned;`, `const isPlanEligible = plan.tier === 'premium';`, `const isRegionAllowed = region !== 'restricted';`, then combine.
- Named variables document what each group of conditions means, making future changes safer.

### Revised Code

```typescript
async function isEligible(
  user: User,
  plan: Plan,
  accountAge: number,
  featureEnabled: boolean,
  region: string,
): Promise<boolean> {
  const isUserStanding = user.isActive && !user.isBanned;
  const isPlanEligible = plan.tier === 'premium';
  const isAccountMature = accountAge >= 30;
  const isRegionAllowed = region !== 'restricted';

  return isUserStanding && isPlanEligible && isAccountMature && featureEnabled && isRegionAllowed;
}
```

---

## Exercise 10

### Question

```typescript
// Previously used for A/B test — kept for reference
// async function legacyScoreUser(user: User): Promise<number> {
//   const base = user.activity * 0.4;
//   const bonus = user.referrals * 10;
//   return base + bonus;
// }

async function scoreUser(user: User): Promise<number> {
  return user.activity * 0.6 + user.referrals * 10;
}
```

### Answer

**Verdict: request changes — commented-out code must be deleted.**

- Commented-out blocks are dead code; they clutter the file and confuse readers about what is active.
- If the old implementation needs to be preserved for reference, that is what git history is for.
- Delete the commented block entirely.

### Revised Code

```typescript
async function scoreUser(user: User): Promise<number> {
  return user.activity * 0.6 + user.referrals * 10;
}
```
