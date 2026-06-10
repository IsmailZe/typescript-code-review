# PR-005 — Introduce feature flag for new checkout flow

**Description:** Adds a `NEW_CHECKOUT_FLOW` feature flag to gate a redesigned checkout service, including a new flag constant, service-level branching, and a module config update.

---

## Files changed

### `libs/flags-constants/src/flags.constants.ts`

```typescript
export const FLAGS = {
  // ... existing flags ...
  NEW_CHECKOUT: 'new-checkout-flow',
  NEW_CHECKOUT_FLOW: 'new_checkout_flow',
} as const;
```

---

### `src/checkout/checkout.service.ts`

```typescript
import { Injectable, Logger } from '@nestjs/common';
import { FeatureFlagsService } from '@app/feature-flags';
import { FLAGS } from '@app/flags-constants';
import { LegacyCheckoutService } from './legacy-checkout.service';
import { NewCheckoutService } from './new-checkout.service';

@Injectable()
export class CheckoutService {
  constructor(
    private readonly featureFlags: FeatureFlagsService,
    private readonly legacyCheckout: LegacyCheckoutService,
    private readonly newCheckout: NewCheckoutService,
  ) {}

  async processOrder(userId: string, cart: Cart): Promise<OrderResult> {
    const useNewFlow = await this.featureFlags.isEnabled(FLAGS.NEW_CHECKOUT_FLOW);

    if (useNewFlow) {
      Logger.log(`Using new checkout flow for user ${userId}`);
      return this.newCheckout.process(userId, cart);
    }

    return this.legacyCheckout.process(userId, cart);
  }

  async getCheckoutSummary(userId: string, cart: Cart): Promise<CheckoutSummary> {
    const useNewFlow = await this.featureFlags.isEnabled(FLAGS.NEW_CHECKOUT);

    return useNewFlow
      ? this.newCheckout.getSummary(userId, cart)
      : this.legacyCheckout.getSummary(userId, cart);
  }
}
```

---

### `src/checkout/checkout.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { FeatureFlagsModule } from '@app/feature-flags';
import { CheckoutService } from './checkout.service';
import { LegacyCheckoutService } from './legacy-checkout.service';
import { NewCheckoutService } from './new-checkout.service';
import { CheckoutController } from './checkout.controller';

@Module({
  imports: [FeatureFlagsModule],
  controllers: [CheckoutController],
  providers: [
    CheckoutService,
    LegacyCheckoutService,
    NewCheckoutService,
  ],
  exports: [CheckoutService],
})
export class CheckoutModule {}
```

---

### `src/checkout/checkout.service.spec.ts`

```typescript
describe('CheckoutService', () => {
  let service: CheckoutService;
  let featureFlags: jest.Mocked<FeatureFlagsService>;
  let legacyCheckout: jest.Mocked<LegacyCheckoutService>;
  let newCheckout: jest.Mocked<NewCheckoutService>;

  beforeEach(async () => {
    featureFlags = { isEnabled: jest.fn().mockResolvedValue(true) } as any;
    legacyCheckout = { process: jest.fn(), getSummary: jest.fn() } as any;
    newCheckout = { process: jest.fn(), getSummary: jest.fn() } as any;

    service = new CheckoutService(featureFlags, legacyCheckout, newCheckout);
  });

  it('should call newCheckout.process when flag is enabled', async () => {
    newCheckout.process.mockResolvedValue({ orderId: '123' } as any);
    await service.processOrder('user-1', {} as Cart);
    expect(newCheckout.process).toHaveBeenCalledWith('user-1', {});
  });
});
```

---

## Review

<details>
<summary>Show answer</summary>

### Maintainability

- **Duplicate flag keys** (`flags.constants.ts`): Both `NEW_CHECKOUT` and `NEW_CHECKOUT_FLOW` are defined, pointing to different string values (`'new-checkout-flow'` vs `'new_checkout_flow'`). `processOrder` and `getCheckoutSummary` use a different key each, so they resolve against two separate flags. Pick one canonical key and remove the other before this ships.
- **Inconsistent flag key format** (`flags.constants.ts`): Existing flags presumably follow one naming convention; this PR introduces both kebab-case and snake_case strings in the same object. Standardize on whichever convention the flag evaluation backend expects.
- **No removal plan**: There is no TODO comment, JIRA ticket reference, or expiry note on either constant or the branch sites. Feature flags that gate permanent migrations become permanent dead code. At minimum add a `// TODO(CS-XXXX): remove once rollout is 100%` comment on the flag constant and both call sites.

### Design & Architecture

- **Flag evaluated twice per request path** (`checkout.service.ts`): `processOrder` and `getCheckoutSummary` each call `featureFlags.isEnabled` independently with *different* keys (see duplicate-key issue above). If both methods are called in the same request they can return inconsistent results mid-flight. Evaluate the flag once at the call-site boundary (e.g., controller or a request-scoped wrapper) and pass the result down, or ensure both methods resolve the same single key.
- **Both implementations always instantiated** (`checkout.module.ts`): `LegacyCheckoutService` and `NewCheckoutService` are both registered as providers regardless of the flag value. If either service has heavy startup side-effects (DB connections, HTTP clients), the flag provides no resource isolation. Consider lazy injection or conditional provider registration if startup cost matters.

### Correctness

- **Flag key mismatch between methods** (`checkout.service.ts`): `processOrder` reads `FLAGS.NEW_CHECKOUT_FLOW` while `getCheckoutSummary` reads `FLAGS.NEW_CHECKOUT`. These resolve to different flag names on the evaluation backend. A rollout targeting `new_checkout_flow` will enable `processOrder`'s new path but leave `getCheckoutSummary` on the legacy path, producing a split-brain checkout state for the same request.

### Observability

- **Static `Logger.log` instead of injected logger** (`checkout.service.ts`): `Logger.log(message)` (static form) does not include a class-name context prefix, making log lines harder to attribute. If a custom structured logger is wired via `app.useLogger()`, static calls may bypass it. Use the instance form `private readonly logger = new Logger(CheckoutService.name)` to ensure correct context and structured-logger integration.
- **No logging on the legacy path or flag evaluation errors** (`checkout.service.ts`): Only the new-flow branch logs. If the flag evaluation call throws (network timeout, SDK error), the exception propagates silently with no context. Wrap in try/catch, log the error, and decide on a safe default (fail-open to legacy or fail-closed).

### Tests

- **Flag-disabled path has no test coverage** (`checkout.service.spec.ts`): The only test case mocks `isEnabled` as `true`. There is no test for `isEnabled` returning `false`, meaning the legacy code path is entirely untested. Add a second `describe` block or parameterized test that verifies `legacyCheckout.process` is called when the flag is off.
- **`getCheckoutSummary` is completely untested** (`checkout.service.spec.ts`): No test exists for this method in either flag state. Given it uses a different flag key (the duplicate-key bug), this gap hides the mismatch at test time.
- **Flag evaluation failure is not tested**: There is no test asserting the service's behavior when `featureFlags.isEnabled` rejects. Whatever fallback behavior is chosen should be covered.

### Revised Code

```typescript
// flags.constants.ts
export const FLAGS = {
  // ... existing flags ...
  // TODO(CS-XXXX): remove once new checkout rollout is 100%
  NEW_CHECKOUT_FLOW: 'new_checkout_flow',
} as const;
```

```typescript
// checkout.service.ts
@Injectable()
export class CheckoutService {
  private readonly logger = new Logger(CheckoutService.name);

  constructor(
    private readonly featureFlags: FeatureFlagsService,
    private readonly legacyCheckout: LegacyCheckoutService,
    private readonly newCheckout: NewCheckoutService,
  ) {}

  async processOrder(userId: string, cart: Cart): Promise<OrderResult> {
    // TODO(CS-XXXX): remove flag branch once rollout is 100%
    const useNewFlow = await this.resolveNewCheckoutFlag();

    if (useNewFlow) {
      this.logger.log(`Using new checkout flow for user ${userId}`);
      return this.newCheckout.process(userId, cart);
    }

    this.logger.log(`Using legacy checkout flow for user ${userId}`);
    return this.legacyCheckout.process(userId, cart);
  }

  async getCheckoutSummary(userId: string, cart: Cart): Promise<CheckoutSummary> {
    // TODO(CS-XXXX): remove flag branch once rollout is 100%
    const useNewFlow = await this.resolveNewCheckoutFlag();

    return useNewFlow
      ? this.newCheckout.getSummary(userId, cart)
      : this.legacyCheckout.getSummary(userId, cart);
  }

  private async resolveNewCheckoutFlag(): Promise<boolean> {
    try {
      return await this.featureFlags.isEnabled(FLAGS.NEW_CHECKOUT_FLOW);
    } catch (err) {
      this.logger.error('Failed to evaluate NEW_CHECKOUT_FLOW flag, falling back to legacy', (err as Error)?.stack);
      return false;
    }
  }
}
```

```typescript
// checkout.service.spec.ts
describe('CheckoutService', () => {
  let service: CheckoutService;
  let featureFlags: jest.Mocked<FeatureFlagsService>;
  let legacyCheckout: jest.Mocked<LegacyCheckoutService>;
  let newCheckout: jest.Mocked<NewCheckoutService>;

  beforeEach(async () => {
    featureFlags = { isEnabled: jest.fn() } as any;
    legacyCheckout = { process: jest.fn(), getSummary: jest.fn() } as any;
    newCheckout = { process: jest.fn(), getSummary: jest.fn() } as any;

    service = new CheckoutService(featureFlags, legacyCheckout, newCheckout);
  });

  describe('processOrder', () => {
    it('should call newCheckout.process when flag is enabled', async () => {
      featureFlags.isEnabled.mockResolvedValue(true);
      newCheckout.process.mockResolvedValue({ orderId: '123' } as any);
      await service.processOrder('user-1', {} as Cart);
      expect(newCheckout.process).toHaveBeenCalledWith('user-1', {});
      expect(legacyCheckout.process).not.toHaveBeenCalled();
    });

    it('should call legacyCheckout.process when flag is disabled', async () => {
      featureFlags.isEnabled.mockResolvedValue(false);
      legacyCheckout.process.mockResolvedValue({ orderId: '456' } as any);
      await service.processOrder('user-1', {} as Cart);
      expect(legacyCheckout.process).toHaveBeenCalledWith('user-1', {});
      expect(newCheckout.process).not.toHaveBeenCalled();
    });

    it('should fall back to legacy when flag evaluation throws', async () => {
      featureFlags.isEnabled.mockRejectedValue(new Error('SDK timeout'));
      legacyCheckout.process.mockResolvedValue({ orderId: '789' } as any);
      await service.processOrder('user-1', {} as Cart);
      expect(legacyCheckout.process).toHaveBeenCalledWith('user-1', {});
    });
  });

  describe('getCheckoutSummary', () => {
    it('should call newCheckout.getSummary when flag is enabled', async () => {
      featureFlags.isEnabled.mockResolvedValue(true);
      newCheckout.getSummary.mockResolvedValue({ total: 100 } as any);
      await service.getCheckoutSummary('user-1', {} as Cart);
      expect(newCheckout.getSummary).toHaveBeenCalledWith('user-1', {});
      expect(legacyCheckout.getSummary).not.toHaveBeenCalled();
    });

    it('should call legacyCheckout.getSummary when flag is disabled', async () => {
      featureFlags.isEnabled.mockResolvedValue(false);
      legacyCheckout.getSummary.mockResolvedValue({ total: 100 } as any);
      await service.getCheckoutSummary('user-1', {} as Cart);
      expect(legacyCheckout.getSummary).toHaveBeenCalledWith('user-1', {});
      expect(newCheckout.getSummary).not.toHaveBeenCalled();
    });

    it('should fall back to legacy when flag evaluation throws', async () => {
      featureFlags.isEnabled.mockRejectedValue(new Error('SDK timeout'));
      legacyCheckout.getSummary.mockResolvedValue({ total: 100 } as any);
      await service.getCheckoutSummary('user-1', {} as Cart);
      expect(legacyCheckout.getSummary).toHaveBeenCalledWith('user-1', {});
    });
  });
});
```

```typescript
// checkout.module.ts
// NOTE(nice-to-have, deferred): Both LegacyCheckoutService and NewCheckoutService are still
// instantiated at startup regardless of the flag value. If either carries heavy side-effects
// (DB pool, HTTP client) this wastes resources and the flag provides no startup isolation.
// A full fix would use conditional provider registration so only the active implementation
// is constructed. This is left as a follow-up once the rollout is confirmed stable, to keep
// the scope of this PR small and the diff reviewable.
//
// Example of conditional registration when that follow-up lands:
//
//   {
//     provide: CHECKOUT_IMPL,
//     useFactory: async (flags: FeatureFlagsService, legacy: LegacyCheckoutService, next: NewCheckoutService) => {
//       const useNew = await flags.isEnabled(FLAGS.NEW_CHECKOUT_FLOW).catch(() => false);
//       return useNew ? next : legacy;
//     },
//     inject: [FeatureFlagsService, LegacyCheckoutService, NewCheckoutService],
//   },
@Module({
  imports: [FeatureFlagsModule],
  controllers: [CheckoutController],
  providers: [
    CheckoutService,
    LegacyCheckoutService,
    NewCheckoutService,
  ],
  exports: [CheckoutService],
})
export class CheckoutModule {}
```

</details>
