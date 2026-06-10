# Correctness & Functionality

## Logic
- Does the code do what the PR description claims?
- Are there off-by-one errors, wrong comparators (`>` vs `>=`), or inverted conditions?
- Are boolean expressions correct — watch for operator precedence bugs (`a || b && c`)?

## Null / Undefined / Empty
- Are null/undefined/empty values handled at every consumer site?
- Are optional fields accessed defensively?
- Does the code distinguish between "not present" and "present but empty"?

## Edge Cases & Boundaries
- Zero, one, and max-value inputs handled?
- Empty collections, empty strings, whitespace-only inputs?
- Inputs at type limits (integer overflow, date boundaries)?

## Error Paths
- Are errors propagated, not swallowed silently?
- Are error messages actionable and free of sensitive data?
- Are retried operations safe to retry (idempotent)?
- Is there a fallback or circuit-breaker where failure is expected to be transient?

## Concurrency & Thread Safety
- Are shared mutable state accesses properly synchronized?
- Are there TOCTOU (time-of-check/time-of-use) races?
- Are async operations awaited correctly — no floating promises or fire-and-forget where errors matter?
- Are locks held for the minimum scope needed?

## Idempotency
- Are operations that may be retried safe to execute multiple times?
- Do mutations check pre-conditions before applying (e.g., insert-or-update vs blind insert)?
