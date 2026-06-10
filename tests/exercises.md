# Tests — Exercises

## Exercise 1

### Question

A PR adds a new `applyDiscount(price: number, pct: number): number` function but the only test is:

```ts
it('applies discount', () => {
  const result = applyDiscount(100, 10);
  expect(result).toBeDefined();
});
```

What is wrong with this test?

### Answer

Verdict: reject — coverage exists in name only.

- `toBeDefined()` asserts `value !== undefined`, so it fails only when the function returns `undefined`. It passes for any other defined value — including `0`, `NaN`, `false`, `null`, or an unexpected object — making it a near-useless assertion for numeric results.
- The assertion must verify the exact expected value: `expect(result).toBe(90)`.
- Edge cases (0% discount, 100% discount, negative price) are not exercised at all.

### Revised Code

```typescript
it('applies a 10% discount', () => {
  expect(applyDiscount(100, 10)).toBe(90);
});

it('applies a 0% discount (no change)', () => {
  expect(applyDiscount(100, 0)).toBe(100);
});

it('applies a 100% discount (free)', () => {
  expect(applyDiscount(100, 100)).toBe(0);
});

it('applies a discount to a negative price', () => {
  expect(applyDiscount(-50, 10)).toBe(-45);
});
```

---

## Exercise 2

### Question

A PR deletes the `legacyFormat` branch from a transformer function but leaves the following test unchanged:

```ts
it('formats legacy output correctly', () => {
  expect(transform({ legacy: true })).toMatchSnapshot();
});
```

Is this a problem?

### Answer

Verdict: reject — dead test must be removed or updated.

- Keeping a test for deleted behavior gives false confidence and pollutes the suite.
- If `legacy: true` now follows the normal path, the test name is misleading and the snapshot no longer validates the removed branch.
- The snapshot should be deleted and a new test (or none) written to reflect the current contract.

### Revised Code

```typescript
// Remove the stale snapshot test entirely.
// If the normal-path behaviour still needs coverage, add an explicit assertion:
it('transforms input using the default path', () => {
  expect(transform({ legacy: false })).toEqual({ formatted: 'default' });
});
```

---

## Exercise 3

### Question

```ts
let counter: Counter;

it('increments once', () => {
  counter = new Counter();
  counter.increment();
  expect(counter.value).toBe(1);
});

it('increments twice', () => {
  counter.increment();
  expect(counter.value).toBe(2);
});
```

Identify the isolation problem.

### Answer

Verdict: reject — tests share mutable state and are order-dependent.

- The second test relies on the `counter` instance created in the first test; run in isolation it would throw or give wrong results.
- Each test must create its own instance, either inline or via `beforeEach`.
- Order-dependent tests are fragile and make failures hard to diagnose.

### Revised Code

```typescript
let counter: Counter;

beforeEach(() => {
  counter = new Counter();
});

it('increments once', () => {
  counter.increment();
  expect(counter.value).toBe(1);
});

it('increments twice', () => {
  counter.increment();
  counter.increment();
  expect(counter.value).toBe(2);
});
```

---

## Exercise 4

### Question

A service calls an external payment gateway. The test mocks the gateway like this:

```ts
jest.mock('./paymentGateway', () => ({
  charge: jest.fn().mockResolvedValue({ status: 'ok' }),
}));
```

The real gateway returns `{ status: 'success' }` on success and throws on network failure. Is this mock acceptable?

### Answer

Verdict: reject — mock diverges from the real dependency's contract.

- The mock returns `{ status: 'ok' }` but the real API returns `{ status: 'success' }` — any code branching on that string will be tested incorrectly.
- The mock never simulates a thrown error, so network-failure paths are untested.
- Fix: align the mock response to the real shape and add a test case where `charge` rejects.

### Revised Code

```typescript
jest.mock('./paymentGateway', () => ({
  charge: jest.fn().mockResolvedValue({ status: 'success' }),
}));

it('handles a successful charge', async () => {
  const result = await paymentService.pay(100);
  expect(result.status).toBe('success');
});

it('propagates a network failure', async () => {
  (paymentGateway.charge as jest.Mock).mockRejectedValueOnce(new Error('Network error'));
  await expect(paymentService.pay(100)).rejects.toThrow('Network error');
});
```

---

## Exercise 5

### Question

A utility function that calls `Date.now()` is tested as follows:

```ts
it('returns expired when token is old', () => {
  const token = createToken({ issuedAt: Date.now() - 10_000 });
  expect(isExpired(token, 5_000)).toBe(true);
});
```

What is the isolation concern?

### Answer

Verdict: flag — the clock is not controlled.

- `Date.now()` returns the real wall-clock time, making the test timing-sensitive and potentially flaky.
- The clock should be replaced with a fake: `jest.useFakeTimers()` / `jest.setSystemTime(fixedDate)`.
- Reset fake timers in `afterEach` to avoid leaking state into other tests.

### Revised Code

```typescript
const FIXED_NOW = new Date('2024-01-01T00:00:00.000Z');

beforeEach(() => {
  jest.useFakeTimers();
  jest.setSystemTime(FIXED_NOW);
});

afterEach(() => {
  jest.useRealTimers();
});

it('returns expired when token is old', () => {
  const token = createToken({ issuedAt: FIXED_NOW.getTime() - 10_000 });
  expect(isExpired(token, 5_000)).toBe(true);
});
```

---

## Exercise 6

### Question

A PR adds validation logic for email addresses. The only test is:

```ts
it('validates email', () => {
  expect(isValidEmail('user@example.com')).toBe(true);
});
```

What coverage gaps exist?

### Answer

Verdict: reject — only the happy path is tested.

- Missing negative cases: malformed emails (no `@`, no domain, leading dot, etc.) should return `false`.
- Missing boundary inputs: empty string, `null`/`undefined`, whitespace-only.
- Without these, a broken regex that accepts everything would still pass the test.

### Revised Code

```typescript
it('accepts a valid email', () => {
  expect(isValidEmail('user@example.com')).toBe(true);
});

it.each([
  ['missing @', 'userexample.com'],
  ['missing domain', 'user@'],
  ['leading dot', '.user@example.com'],
  ['empty string', ''],
  ['whitespace only', '   '],
])('rejects %s', (_description, input) => {
  expect(isValidEmail(input)).toBe(false);
});

it('rejects null', () => {
  expect(isValidEmail(null as unknown as string)).toBe(false);
});
```

---

## Exercise 7

### Question

```ts
it('creates user successfully', async () => {
  const user = await userService.create({
    id: '550e8400-e29b-41d4-a716-446655440000',
    name: 'Alice',
    email: 'alice@example.com',
    role: 'admin',
    createdAt: new Date('2024-01-01'),
    tenantId: 'tenant-abc',
    preferences: { theme: 'dark', locale: 'en' },
  });
  expect(user.id).toBeDefined();
});
```

What readability and correctness issues do you see?

### Answer

Verdict: flag — setup is excessive and assertion is weak.

- Most fields (`preferences`, `createdAt`, `tenantId`) are likely irrelevant to the creation check; only required fields should be provided.
- `expect(user.id).toBeDefined()` does not verify the returned id matches the input or that the user was actually persisted.
- Extract repeated fixture data into a factory or constant rather than inlining a full object.

### Revised Code

```typescript
function buildUserInput(overrides: Partial<CreateUserInput> = {}): CreateUserInput {
  return { name: 'Alice', email: 'alice@example.com', role: 'admin', ...overrides };
}

it('creates user successfully', async () => {
  const input = buildUserInput();
  const user = await userService.create(input);
  expect(user.id).toMatch(/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/);
  expect(user.email).toBe(input.email);
});
```

---

## Exercise 8

### Question

Three test files each begin with a 30-line block that builds the same `AppModule` test harness with identical `beforeEach` setup. A PR adds a fourth file with the same block copy-pasted.

Is this acceptable?

### Answer

Verdict: reject — duplicated setup is a maintainability hazard.

- When the harness needs to change (e.g., a new required provider), all four files must be updated — and the update will inevitably be missed in some.
- Extract the shared setup into a helper (e.g., `createTestingModule()`) and import it.
- Copy-paste in tests is the same technical debt as copy-paste in production code.

### Revised Code

```typescript
// test-helpers/createTestingModule.ts
export async function createTestingModule(overrides: ModuleMetadata = {}) {
  return Test.createTestingModule({
    imports: [AppModule],
    ...overrides,
  }).compile();
}

// In each test file — one import instead of 30 lines
beforeEach(async () => {
  app = await createTestingModule();
});
```

---

## Exercise 9

### Question

A PR mocks the internal `PricingEngine` class inside a unit test for `OrderService`:

```ts
jest.mock('./pricingEngine');
(PricingEngine as jest.Mock).mockImplementation(() => ({
  calculate: () => 42,
}));
```

`PricingEngine` contains pure business logic with no I/O. Is this the right approach?

### Answer

Verdict: flag — mocking business logic hides real behaviour.

- Mocks should be reserved for I/O boundaries (network, DB, clock); pure logic should be exercised directly.
- Mocking `PricingEngine` means a bug in its `calculate` method will never be caught by `OrderService` tests.
- Use the real `PricingEngine` instance; if setup is costly, that signals a design problem worth addressing.

### Revised Code

```typescript
// Do NOT mock PricingEngine — instantiate it directly.
it('calculates the total with discount applied', () => {
  const pricingEngine = new PricingEngine();
  const orderService = new OrderService(pricingEngine);
  const total = orderService.getTotal({ price: 100, discountPct: 10 });
  expect(total).toBe(90);
});
```

---

## Exercise 10

### Question

```ts
it('x', async () => {
  const r = await svc.process(d);
  expect(r.ok).toBe(true);
});
```

List every readability problem in this test.

### Answer

Verdict: reject — test is unreadable and unmaintainable.

- The test name `'x'` communicates nothing about the scenario or expected outcome; use a plain-language description like `'returns ok when input is valid'`.
- Variables `r`, `d`, and `svc` are cryptic; rename to `result`, `input`/`validData`, and `service`.
- There is no visible setup for `d` — the lack of inline or `beforeEach` setup makes the test hard to read in isolation (readability concern). Whether it also creates an isolation risk depends on mutability: if `d` is a read-only constant, there is no ordering problem; if it is mutable shared state, that is the isolation issue from Exercise 3. The primary flag here is the cryptic name and invisible setup, not an assumed isolation risk.
- `r.ok` is a very narrow assertion; depending on the contract, more fields or the absence of errors may need to be verified.

### Revised Code

```typescript
it('returns ok when input is valid', async () => {
  const validData = { userId: 'u1', payload: 'hello' };
  const result = await service.process(validData);
  expect(result.ok).toBe(true);
  expect(result.errors).toBeUndefined();
});
```
