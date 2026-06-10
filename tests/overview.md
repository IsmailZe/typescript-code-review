# Tests

## Coverage
- Is new behavior covered by at least one test?
- Are edge cases and error paths tested, not just the happy path?
- Are deleted or changed behaviors reflected by updated or removed tests?

## Test Correctness
- Does the test actually fail if the code under test is broken?
- Are assertions specific enough to catch regressions, not just `expect(result).toBeDefined()`?
- Are tests free of logic that mirrors the implementation (testing the *contract*, not the *code*)?

## Isolation
- Do tests share mutable state across cases (order-dependent tests)?
- Are external services (DB, network, clock) controlled — seeded, mocked, or substituted consistently?
- Does a single test failure cascade into unrelated test failures?

## Real vs Mocked Dependencies
- Are mocks used only for I/O boundaries (network, disk, clock), not for business logic?
- Does the mock accurately represent the real dependency's behavior and failure modes?
- Where prod/mock divergence is a risk, are integration tests covering the boundary?

## Readability & Maintainability
- Is the test name a plain-language description of the scenario and expected outcome?
- Is setup minimal — only what the test actually needs?
- Are magic values extracted into named constants or fixtures?
- Is shared setup in `beforeEach`/fixtures, not copy-pasted across tests?
