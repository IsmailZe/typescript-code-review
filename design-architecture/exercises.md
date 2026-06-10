# Design & Architecture — Exercises

## Exercise 1

### Question

A PR adds the following code inside a `UserDomainModule`:

```typescript
// src/user-domain/services/user.service.ts
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { UserEntity } from '../entities/user.entity';
import { S3Client } from '@aws-sdk/client-s3';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(UserEntity)
    private readonly userRepo: Repository<UserEntity>,
    private readonly s3: S3Client,
  ) {}

  async exportUserData(userId: string): Promise<string> {
    const user = await this.userRepo.findOneOrFail({ where: { id: userId } });
    const key = `exports/${userId}.json`;
    await this.s3.send(new PutObjectCommand({ Bucket: 'my-bucket', Key: key, Body: JSON.stringify(user) }));
    return key;
  }
}
```

Is this placement appropriate?

### Answer

**Verdict: Reject — wrong layer for infrastructure concerns.**

- `UserService` lives in the domain layer but directly imports and uses `S3Client`, an infrastructure dependency. Domain modules must not depend on infrastructure.
- S3 access should be in an infrastructure service (e.g., `StorageService`) behind an abstraction, with the domain depending only on that interface.
- This also violates Dependency Inversion: the domain depends on a concretion (`S3Client`) rather than an abstraction.

### Revised Code

```typescript
// src/storage/storage.service.interface.ts
export const STORAGE_SERVICE = Symbol('STORAGE_SERVICE');

export interface IStorageService {
  upload(key: string, body: string): Promise<void>;
}

// src/storage/s3-storage.service.ts  (infrastructure layer)
@Injectable()
export class S3StorageService implements IStorageService {
  constructor(private readonly s3: S3Client) {}

  async upload(key: string, body: string): Promise<void> {
    await this.s3.send(new PutObjectCommand({ Bucket: 'my-bucket', Key: key, Body: body }));
  }
}

// src/user-domain/services/user.service.ts  (domain layer — no S3 import)
@Injectable()
export class UserService {
  constructor(
    @InjectRepository(UserEntity)
    private readonly userRepo: Repository<UserEntity>,
    @Inject(STORAGE_SERVICE)
    private readonly storage: IStorageService,
  ) {}

  async exportUserData(userId: string): Promise<string> {
    const user = await this.userRepo.findOneOrFail({ where: { id: userId } });
    const key = `exports/${userId}.json`;
    await this.storage.upload(key, JSON.stringify(user));
    return key;
  }
}
```

---

## Exercise 2

### Question

A new `ReportingService` is introduced with the following responsibilities:
- Fetches raw data from the database
- Applies business-rule filters
- Formats the result as CSV
- Sends the CSV by email

All four steps are implemented as private methods in a single class.

Is there a design concern here?

### Answer

**Verdict: Reject — Single Responsibility violation.**

- The class has four distinct reasons to change: data access, business rules, serialization format, and delivery mechanism.
- Each responsibility should live in its own focused class (e.g., `ReportRepository`, `ReportFilter`, `CsvFormatter`, `EmailDispatcher`).
- Bundling them makes the class hard to test in isolation and prevents reuse of individual steps.

### Revised Code

```typescript
// Each class has one reason to change.

@Injectable()
export class ReportRepository {
  async fetchRawData(): Promise<RawReport[]> { /* ... */ }
}

@Injectable()
export class ReportFilter {
  apply(data: RawReport[]): RawReport[] { /* business-rule filtering */ }
}

@Injectable()
export class CsvFormatter {
  format(data: RawReport[]): string { /* serialise to CSV */ }
}

@Injectable()
export class EmailDispatcher {
  async send(to: string, csv: string): Promise<void> { /* send email */ }
}

// Thin orchestrator — delegates, does not implement any step itself.
@Injectable()
export class ReportingService {
  constructor(
    private readonly repo: ReportRepository,
    private readonly filter: ReportFilter,
    private readonly formatter: CsvFormatter,
    private readonly dispatcher: EmailDispatcher,
  ) {}

  async sendReport(to: string): Promise<void> {
    const raw = await this.repo.fetchRawData();
    const filtered = this.filter.apply(raw);
    const csv = this.formatter.format(filtered);
    await this.dispatcher.send(to, csv);
  }
}
```

---

## Exercise 3

### Question

```typescript
interface NotificationSender {
  sendEmail(to: string, subject: string, body: string): Promise<void>;
  sendSms(to: string, message: string): Promise<void>;
  sendPush(deviceToken: string, payload: PushPayload): Promise<void>;
}

@Injectable()
export class OrderService {
  constructor(private readonly sender: NotificationSender) {}

  async confirmOrder(order: Order): Promise<void> {
    await this.sender.sendEmail(order.userEmail, 'Confirmed', `Order ${order.id} confirmed`);
  }
}
```

What is wrong with this interface from an Interface Segregation standpoint?

### Answer

**Verdict: Reject — interface is too wide for this caller.**

- `OrderService` only uses `sendEmail`; it is forced to depend on `sendSms` and `sendPush` methods it never calls.
- The interface should be split: e.g., `EmailSender`, `SmsSender`, `PushSender`, or a narrower `OrderNotifier` interface exposing only `notifyOrderConfirmed`.
- This also simplifies mocking in tests — the test double only needs to implement the one relevant method.

### Revised Code

```typescript
// Narrow interface — only what OrderService actually needs.
interface OrderNotifier {
  notifyOrderConfirmed(order: Order): Promise<void>;
}

@Injectable()
export class OrderService {
  constructor(private readonly notifier: OrderNotifier) {}

  async confirmOrder(order: Order): Promise<void> {
    await this.notifier.notifyOrderConfirmed(order);
  }
}

// Concrete implementation (infrastructure layer) satisfies the narrow interface.
@Injectable()
export class EmailOrderNotifier implements OrderNotifier {
  async notifyOrderConfirmed(order: Order): Promise<void> {
    // sends the confirmation email
  }
}
```

---

## Exercise 4

### Question

A PR introduces a generic `CrudRepository<T>` abstraction with full create/read/update/delete/list/search/paginate/bulk-update/bulk-delete operations. Currently only `UserRepository` uses it; the PR description says it is "ready for future entities."

Should this abstraction be merged?

### Answer

**Verdict: Reject — speculative abstraction with no second use case.**

- An abstraction is justified by at least two concrete use cases; here only one exists.
- Premature generalization adds complexity (wide interface, harder to adapt) before requirements are clear.
- Merge a focused `UserRepository` interface today; extract the generic base only once a second entity actually needs it.

### Revised Code

```typescript
// Merge only what the single known use case requires.
export interface IUserRepository {
  findById(id: string): Promise<UserEntity | null>;
  save(user: UserEntity): Promise<UserEntity>;
  delete(id: string): Promise<void>;
}

@Injectable()
export class UserRepository implements IUserRepository {
  constructor(
    @InjectRepository(UserEntity)
    private readonly repo: Repository<UserEntity>,
  ) {}

  findById(id: string): Promise<UserEntity | null> {
    return this.repo.findOne({ where: { id } });
  }

  save(user: UserEntity): Promise<UserEntity> {
    return this.repo.save(user);
  }

  delete(id: string): Promise<void> {
    return this.repo.delete(id).then(() => undefined);
  }
}

// CrudRepository<T> is deferred until a second entity genuinely needs the same operations.
```

---

## Exercise 5

### Question

A PR renames a response field in a public REST endpoint:

```diff
- { "userId": "abc123" }
+ { "user_id": "abc123" }
```

The PR description says "align with naming convention." There is no migration note and no client change.

What should the reviewer flag?

### Answer

**Verdict: Reject — unannounced breaking API contract change.**

- Renaming a response field is a breaking change for all existing consumers; it must be flagged explicitly in the PR description.
- The PR needs a migration plan: either keep `userId` as a deprecated alias alongside `user_id`, or coordinate a versioned release with all consumers updated simultaneously.
- No external consumer update is referenced, so the change is unsafe to merge as-is.

### Revised Code

```typescript
// Safe transition: expose both fields during the deprecation window.
export class UserResponseDto {
  /** @deprecated use user_id */
  userId: string;

  user_id: string;

  constructor(id: string) {
    this.user_id = id;
    this.userId = id; // deprecated alias kept for backward compatibility
  }
}

// In the controller / serialiser:
// plainToInstance ensures ClassSerializerInterceptor sees a real class instance,
// not a plain object literal — so @Exclude / @Expose decorators on the DTO are honoured.
function toUserResponse(user: UserEntity): UserResponseDto {
  return plainToInstance(UserResponseDto, new UserResponseDto(user.id));
}

// Once all consumers are confirmed migrated, remove userId in a follow-up PR.
```

---

## Exercise 6

### Question

```typescript
// module dependency graph introduced by the PR:
// FeatureModule → CoreModule → FeatureModule
```

A PR adds `FeatureModule` to the imports of `CoreModule` so that a utility from `FeatureModule` can be reused in a core service. No circular-dependency guard is in place.

What is the concern?

### Answer

**Verdict: Reject — cyclic dependency between modules.**

- Dependencies must be unidirectional and acyclic; a cycle between `CoreModule` and `FeatureModule` causes initialization order issues and tight coupling.
- The correct fix is to extract the shared utility into a third module (e.g., `SharedUtilsModule`) that both can import, keeping the dependency graph a DAG.
- NestJS throws a circular dependency error at startup when a circular module graph is detected, so the code would crash immediately — this is not merely a coupling concern. `forwardRef` applies to circular *provider* injection within a module, not circular module graphs, so it does not resolve this; the reject verdict stands.

### Revised Code

```typescript
// Before (cyclic): CoreModule ↔ FeatureModule — crashes at startup.

// Fix: extract the shared utility into a third module that both can import.

// src/shared-utils/shared-utils.module.ts
@Module({
  providers: [SharedUtilityService],
  exports: [SharedUtilityService],
})
export class SharedUtilsModule {}

// src/core/core.module.ts
@Module({
  imports: [SharedUtilsModule], // depends on shared, not on FeatureModule
  exports: [CoreService],
})
export class CoreModule {}

// src/feature/feature.module.ts
@Module({
  imports: [CoreModule, SharedUtilsModule], // acyclic DAG
})
export class FeatureModule {}
```

---

## Exercise 7

### Question

```typescript
export class PaymentProcessor {
  process(payment: Payment): void {
    if (payment.type === 'stripe') {
      // 40 lines of Stripe-specific logic
    } else if (payment.type === 'paypal') {
      // 40 lines of PayPal-specific logic
    } else if (payment.type === 'crypto') {
      // 40 lines of crypto logic
    }
  }
}
```

A PR adds a fourth `else if` branch for a new provider. Is there a design issue?

### Answer

**Verdict: Flag — Open/Closed violation, escalating with each provider added.**

- The class is not closed for modification; adding every new provider requires editing `PaymentProcessor`.
- The correct pattern is a strategy/provider map: each provider implements a `PaymentHandler` interface; `PaymentProcessor` dispatches via a registry without knowing about concrete handlers.
- The reviewer should request the refactor before the fourth branch lands, as each addition increases the blast radius of future changes.

### Revised Code

```typescript
// Strategy interface — closed for modification once defined.
interface PaymentHandler {
  process(payment: Payment): void;
}

// Injection token — the only shared contract between PaymentProcessor and its module.
export const PAYMENT_HANDLERS = Symbol('PAYMENT_HANDLERS');

@Injectable()
export class StripeHandler implements PaymentHandler {
  process(payment: Payment): void { /* Stripe-specific logic */ }
}

@Injectable()
export class PayPalHandler implements PaymentHandler {
  process(payment: Payment): void { /* PayPal-specific logic */ }
}

@Injectable()
export class CryptoHandler implements PaymentHandler {
  process(payment: Payment): void { /* crypto logic */ }
}

// PaymentProcessor depends only on the token — it never lists concrete handlers.
// Adding a new provider = new class + one map entry in the module; this file never changes.
@Injectable()
export class PaymentProcessor {
  constructor(
    @Inject(PAYMENT_HANDLERS)
    private readonly handlers: Map<string, PaymentHandler>,
  ) {}

  process(payment: Payment): void {
    const handler = this.handlers.get(payment.type);
    if (!handler) throw new Error(`Unknown payment type: ${payment.type}`);
    handler.process(payment);
  }
}

// Module wires the map; PaymentProcessor is untouched when a fourth provider arrives.
@Module({
  providers: [
    StripeHandler,
    PayPalHandler,
    CryptoHandler,
    {
      provide: PAYMENT_HANDLERS,
      useFactory: (
        stripe: StripeHandler,
        paypal: PayPalHandler,
        crypto: CryptoHandler,
      ): Map<string, PaymentHandler> =>
        new Map([
          ['stripe', stripe],
          ['paypal', paypal],
          ['crypto', crypto],
        ]),
      inject: [StripeHandler, PayPalHandler, CryptoHandler],
    },
    PaymentProcessor,
  ],
})
export class PaymentModule {}
```

---

## Exercise 8

### Question

A PR adds `axios` as a direct dependency to a NestJS service that already has `@nestjs/axios` (which wraps `axios`) available in the monorepo. The package is unpinned (`"axios": "^1.0.0"`).

What should the reviewer flag?

### Answer

**Verdict: Reject — unjustified duplicate dependency, unpinned version.**

- Direct `axios` use alongside `@nestjs/axios` can be justified — `HttpService` returns Observables, and teams that prefer `async/await` may reasonably reach for raw `axios` instead. However, that choice must be explicitly justified in the PR; without justification it looks like a redundant addition that risks a duplicate bundle entry.
- The primary flag is the unpinned `"axios": "latest"`: dependencies in a monorepo must be pinned to an exact version (or managed via a root lockfile strategy) to prevent version drift across packages.
- If the team does want raw `axios`, the version must be pinned and the rationale for bypassing `HttpService` should be documented in the PR description.

### Revised Code

```typescript
// Option A (preferred): use the already-available HttpService from @nestjs/axios.
@Injectable()
export class MyService {
  constructor(private readonly http: HttpService) {}

  async fetchData(url: string): Promise<SomeDto> {
    const response = await firstValueFrom(this.http.get<SomeDto>(url));
    return response.data;
  }
}

// Option B: if raw axios is genuinely needed (e.g. non-Observable API required),
// remove the duplicate dep and pin it exactly in package.json:
// "axios": "1.7.2"   ← exact version, no caret
// PR description must explain why HttpService is insufficient.
```

---

## Exercise 9

### Question

```typescript
export abstract class BaseHandler<TInput, TOutput> {
  abstract handle(input: TInput): Promise<TOutput>;
}

export class CreateOrderHandler extends BaseHandler<CreateOrderDto, Order> {
  async handle(input: CreateOrderDto): Promise<Order> { /* ... */ }
}

export class CancelOrderHandler extends BaseHandler<string, void> {
  // PR changes signature to:
  async handle(input: string, reason?: string): Promise<void> { /* ... */ }
}
```

The reviewer notices `CancelOrderHandler.handle` now accepts a second parameter not present in the base class. What principle is at risk?

### Answer

**Verdict: Flag — potential Liskov Substitution violation.**

- TypeScript explicitly allows optional extra parameters on method overrides — this compiles cleanly with no type error, so the compiler will not surface this problem.
- The actual LSP risk is behavioral: callers holding a `BaseHandler<string, void>` reference will never supply `reason`. If `reason` is functionally required for correct cancellation, the handler silently misbehaves at runtime whenever it is used through the abstract type.
- The reviewer must catch this by reasoning about behavior, not types. If `reason` is essential, the fix is to include it in a dedicated input DTO (`CancelOrderInput`) and update the generic type parameter so that callers are forced to supply it.

### Revised Code

```typescript
// Encode all required inputs in the generic type parameter so the
// base-class contract is fully honoured and callers cannot omit reason.

export interface CancelOrderInput {
  orderId: string;
  reason: string;
}

export class CancelOrderHandler extends BaseHandler<CancelOrderInput, void> {
  async handle(input: CancelOrderInput): Promise<void> {
    // input.orderId and input.reason are always present —
    // callers holding a BaseHandler<CancelOrderInput, void> reference
    // are forced to supply both fields.
  }
}
```

---

## Exercise 10

### Question

A `DashboardModule` imports 14 other modules directly to aggregate data for a single screen. A PR adds a 15th import. The PR itself is a one-liner.

Should the reviewer approve based on the small diff size?

### Answer

**Verdict: Flag — high fan-in signals a structural problem beyond this PR.**

- Diff size is not a proxy for architectural impact; adding the 15th import compounds an existing over-coupling problem.
- A module with 15 direct dependencies is difficult to change, test, and reason about; any dependency's interface change forces a review of `DashboardModule`.
- The reviewer should request that the aggregation be extracted into a dedicated facade or query service that `DashboardModule` depends on as a single point of contact.

### Revised Code

```typescript
// DashboardFacade aggregates the many dependencies behind one seam.
// DashboardModule now has a single import instead of 15.

@Injectable()
export class DashboardFacade {
  constructor(
    private readonly orders: OrderService,
    private readonly inventory: InventoryService,
    private readonly analytics: AnalyticsService,
    // ... remaining domain services
  ) {}

  async getDashboardData(userId: string): Promise<DashboardDto> {
    const [orders, inventory, analytics] = await Promise.all([
      this.orders.getSummary(userId),
      this.inventory.getStatus(),
      this.analytics.getMetrics(userId),
    ]);
    return { orders, inventory, analytics };
  }
}

@Module({
  imports: [DashboardFacadeModule], // one import instead of 15
})
export class DashboardModule {}
```
