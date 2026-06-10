# Code Review — Interview Cheat Sheet

---

## Design & Architecture
- Does the change belong in this layer? Scope must match the PR description (domain ≠ infrastructure)
- Does the change respect existing team/domain ownership boundaries?
- **SOLID**:
  - Single Responsibility: one reason to change per class/module
  - Open/Closed: extend via new classes/strategies, never edit existing logic
  - Liskov Substitution: subtypes must be fully substitutable for their base type
  - Interface Segregation: expose only what callers need — no fat interfaces
  - Dependency Inversion: depend on abstractions; dependencies must be unidirectional and acyclic
- No speculative abstractions — wait for at least two real use cases
- No leaky abstractions — callers should never need to know implementation details
- Abstraction level must fit: neither too generic nor too narrow
- New public APIs expose only what is immediately needed — no pre-emptive fields
- Cyclic module dependencies crash NestJS at startup — `forwardRef` doesn't fix module cycles
- Breaking API changes need versioning or a deprecation window; maintain backward compatibility or document a migration plan
- High fan-in/fan-out makes components hard to change; flag it
- Third-party dependencies need justification: size, license, maintenance status

---

## Correctness
- Does the code actually do what the PR description claims?
- Off-by-one: `<` vs `<=`, `getMonth()` is 0-indexed (always `+1`)
- Null/undefined at every consumer — distinguish "missing" from "empty"; optional fields accessed defensively
- Boundary inputs: zero, one, max-value, integer overflow, date boundaries, empty collections, whitespace-only strings
- Boolean operator precedence: `a || b && c` evaluates `b && c` first — use parentheses
- Error paths: never swallow silently; error messages must be actionable, never leak sensitive data
- Retried operations must be idempotent — pre-condition check before mutating (no blind inserts)
- Race conditions: check-then-act is not atomic — use DB constraints or atomic SQL; includes TOCTOU races in file system and in-memory state too
- Fallback or circuit-breaker for transiently failing dependencies
- Async: no floating promises, always await; lock scope should be minimal
- TypeORM `findOne` returns `null` in v0.3+ — always null-check the result

---

## Security
- **Input validation**: allowlist at system boundaries, never denylist
- **External data validation**: every payload crossing a system boundary must be validated
  - NestJS HTTP: DTO + `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })`
  - Kafka: `@Payload() dto: MyDto` — never `@Payload() payload: any`
  - External API responses: validate shape before passing to business logic
- **SQL injection**: parameterized queries — `$1` (PG) or `?` (MySQL), never string interpolation
- **Auth**: check object-level (IDOR/BOLA) AND function-level (BFLA) — route guard ≠ data guard
- **Privilege escalation**: user-supplied role/permission fields must be rejected server-side
- **XSS**: escape user content before HTML rendering (`he.escape()`)
- **Command injection**: `execFile` with array args, never `exec` with user strings
- **SSTI**: never pass user input as template source to `nunjucks.renderString()`
- **Path traversal**: sanitize file paths — `path.resolve` + prefix check
- **Log injection**: strip newlines/control chars from user data before logging
- **Insecure deserialization**: validate payloads against strict schema; never hydrate classes from raw JSON
- **Cryptography**: no homebrew crypto; avoid MD5/SHA-1/DES/RC4; use CSPRNG for keys/IVs
- **Secrets**: `ConfigService.getOrThrow`, never hardcoded or logged
- **Passwords**: bcrypt/argon2 cost ≥ 10, `bcrypt.compare` for constant-time comparison
- **Login DTO**: no `@MinLength` on password — locks out existing users
- **Responses**: strip internal fields the caller shouldn't see; encrypt sensitive data at rest where required
- **Dependencies**: CVE-free, actively maintained, version-pinned (transitive too) — `"latest"` is never acceptable; remove orphaned imports when dropping a dep

---

## Performance
- **N+1**: use `relations: ['x']` or a JOIN — never query inside a loop
- **Unbounded queries**: always add `take`/`skip` or `LIMIT`; stream large result sets rather than loading all into memory
- **Indexes**: new query patterns should be backed by appropriate indexes
- **In-memory vs DB**: push sort/filter/slice to the DB — don't load large sets to process in memory
- **Expensive computation**: memoize or pre-compute work that is repeated across calls
- **Resource leaks**: close DB connections, file handles, and sockets in all paths including error paths; remove event listeners when done; don't hold large buffers longer than needed
- **Hot paths**: no blocking I/O, no large allocations or deep copies inside tight loops
- **Regex**: hoist to module scope — V8 allocates a new object per call, not recompiles
- **Caching**:
  - Stampede: use a **separate lock key** (`SET lock:x 1 NX PX ttl`) — `SET NX` on the value key doesn't prevent multiple DB reads
  - Invalidate on write — forgetting `redis.del` is the most common cache bug
  - Cache key must be specific enough — overly broad keys cause false hits
  - TTL must match the data's actual change frequency
  - Wrap all Redis calls in try/catch — degrade to DB, never 500
- **DB transactions**: keep narrow — no network calls inside
- **Scalability**: per-instance in-memory state breaks horizontal scaling — use Redis; background polling intervals must be reasonable under production load
- **`Promise.all`** for independent async work; avoid sequential `await` in loops
- **`@Cron`** fires on every pod — always wrap with a distributed lock

---

## Complexity & Readability
- Functions doing more than one thing need splitting — ~30 lines is a signal; each class/module one named responsibility
- Logic spread across too many files makes a single flow hard to trace — co-locate related logic
- Flatten deep nesting with early returns or extracted predicate functions; long boolean chains → named variables
- Happy path should be obvious, not buried in conditionals
- Names reveal intent (*what* it is/does, not *how*) — no abbreviations, no `flag`/`data`/`tmp`; functions named for their effect or return value, not their implementation (`getUser` not `runDbFetch`)
- Booleans named as predicates: `isEnabled`, `hasAccess` — not `status`, `value`
- Comments explain *why*, never *what* (code does that); no open-ended TODOs without a ticket
- New code must match the style and idioms of surrounding code — similar problems solved similarly across the codebase
- Delete unused code, dead imports, commented-out blocks, and obsolete flags promptly; deprecated paths fully removed, not just flag-guarded indefinitely

---

## Tests
- Every new behaviour must have at least one covering test
- `toBeDefined()` is useless for typed results — passes for `0`, `false`, `null`, wrong objects
- Tests must fail when code is broken — verify the contract, not the implementation
- Test name = plain-language description of scenario + expected outcome
- Setup minimal: only what the test needs; shared setup in `beforeEach`, not copy-pasted
- Magic values extracted into named constants or fixtures
- Shared mutable state across tests = order-dependent failures — use `beforeEach`; one test failure must not cascade into unrelated failures
- Mock only I/O boundaries (DB, network, clock) — mocking business logic hides real bugs
- Mocks must accurately represent the real dependency's behavior and failure modes — prod/mock divergence causes false-green builds; use integration tests for boundary coverage
- Edge cases and error paths tested, not only the happy path
- Deleted or changed behaviors reflected by updated or removed tests
- `jest.useFakeTimers()` + `jest.setSystemTime()` for time-dependent logic
- Kafka with `autoCommit: false`: `commitOffsets` must be called even on early returns (deduplication path)

---

## Observability
- **Log levels**: `ERROR` = actionable failure, `WARN` = degraded-but-continuing, `INFO` = significant state transition, `DEBUG` = internals
- Log messages must be uniquely searchable — avoid "something went wrong"; include request ID, entity ID, operation
- Never log PII (email, name, IP) — IP address is personal data under GDPR Recital 30
- No per-item logging inside large loops — log a summary at the end
- **Metrics**: low-cardinality labels only — no user IDs, resolved URLs; use `req.route?.path` (parameterised template) as route label
- New operations should emit counters/histograms where alerting or dashboards are relevant
- Renaming an operation silently breaks existing dashboards — check metric continuity
- **Tracing**: wrap new service calls, DB queries, and async jobs in trace spans; span names/attributes must be sufficient to diagnose latency from the trace alone; child spans auto-created only if OTel plugins are registered for those libs
- **Error reporting**: log AND report to error tracker — logging alone is not alertable; enrich with context (user, operation, inputs); exclude expected/handled errors to avoid noise
- Changes affecting existing SLOs or alert conditions must be flagged; new critical paths need a dedicated on-call runbook entry
- NestJS: use `new Logger(ClassName.name)` — static `Logger.log()` loses context prefix

---

## Maintainability
- **Duplication**: extract copy-pasted logic into a shared function — three identical blocks is the signal; unify repeated patterns without over-abstracting
- **Feature flags**: capability names (`use_new_checkout_flow`), not implementation labels (`checkout_v2`); minimal scope; both on/off states tested; always have a removal plan + owner
- **Config**: `registerAs` namespace + Joi schema in `ConfigModule.forRoot` for startup validation; no hardcoded env-specific values; defaults documented
- **Migration safety** (PostgreSQL):
  - `ADD COLUMN NOT NULL` without default → fails on non-empty table (instant with a default on PG 11+)
  - `SET NOT NULL` → full table scan lock on PG < 17 → use `ADD CONSTRAINT NOT VALID` + `VALIDATE CONSTRAINT`
  - `CREATE INDEX` → use `CONCURRENTLY`, requires `transaction = false` on the migration class
  - Expand/contract: add nullable → backfill → constrain → (later) drop old column
  - Large batched `UPDATE`: use keyset pagination + `pg_sleep` between chunks to avoid sustained lock pressure
- **`down()` migrations**: reverse order; warn if cast is unsafe (e.g. BIGINT→INTEGER); document if true rollback requires a backup; migration is reversible or rollback plan is documented
- **Operational burden**: new recurring manual tasks must be automated; new external dependencies documented in runbooks; flag whether the change makes the service harder or easier to deploy and restart

---

## Documentation
- Public APIs: document parameters, return values, and error cases
- Deprecated APIs: add `@deprecated` notice and migration path
- Generated artifacts (OpenAPI, GraphQL schema, SDK types): regenerate and commit in the same PR
- New env vars and config keys: document purpose, type, and default value
- Runbooks: update for deployment steps, rollback, and manual trigger procedures; verify env setup instructions are still accurate
- PR description: explain *why*, not *what*; link to tickets/RFCs; include a test plan for non-trivial changes
- Inline comments: non-obvious decisions and all TODOs must reference a ticket

---

## Build & CI
- New dependencies: justify the addition — prefer an existing package first
- All packages: CVE-free, actively maintained, version-pinned (`^x.y.z` or exact — never `*` or `latest`)
- Dev-only packages belong in `devDependencies`, never in production scope
- New dep additions: check bundle/artifact size impact
- Large binary assets (images, fixtures) belong in an artifact store, not committed to the repo
- CI secrets must never appear in shell command arguments or be echoed into logs
- New CI steps must not unnecessarily block the critical path; CI config changes must be tested (pipeline actually passes)
- Flaky tests introduced will cause intermittent CI failures — no hardcoded timeouts in tests
- Generated files (clients, types, mocks): regenerated by CI (`generate` step + `git diff --exit-code`), never committed out of sync
- Docker images: multi-stage builds; production stage uses `npm ci --omit=dev`; no debug tools or secrets baked in

---

## Context & System-Level
- Is this change in the right service/layer, and does it respect team/domain ownership?
- Backward-incompatible changes (schema, event, API) require versioning or a deprecation window
- Downstream consumers must be notified; coordinated deploys planned across teams
- Shared state under concurrent writes: use atomic SQL — never read-modify-write; no phantom reads
- Risky or high-impact changes should ship behind a feature flag or dark launch
- Deployment safety: can you roll back without breaking the schema?
- Large `UPDATE` on PG: row-level locks on every row for the full transaction — batch with keyset pagination + `pg_sleep`
- Monitoring, alerting, and runbooks must be updated before the change goes live; peak-traffic deploys may need a maintenance window
- One-time manual migration steps must be documented, batched, and idempotent

---

## Agentic AI
- Always define a **termination condition** — `while(true)` without a turn cap will run forever
- **Pattern justification**: choose the right pattern (single-agent, sequential, parallel, hierarchical) for the task's complexity and latency needs
- **Agent scope**: each agent should have a single, clearly scoped responsibility
- **Prompt injection**: user content goes in the `user` turn, never the `system` prompt; sanitize inputs; test prompts against adversarial inputs; structural separation reduces but doesn't eliminate risk
- **Prompt leakage**: agent A's system prompt must not be visible to agent B
- **Prompt ambiguity**: system prompts must be unambiguous — no conflicting or undefined critical behavior
- **Least-privilege tools**: split broad tools into narrow ones; side-effecting tools (writes, sends, deletes) separated from read-only tools; validate and sanitize tool outputs before passing back to the model
- **BOLA in agents**: the LLM can be instructed to supply an arbitrary ID — always enforce ownership server-side, ignore `toolUse.input.accountId`
- **Human-in-the-loop**: high-stakes or irreversible actions gated on explicit human approval; checkpoints at right granularity with enough context to decide
- Tool errors: use `Promise.allSettled` + map rejections to error objects returned to the model — one sub-agent failure must not crash or block the whole task
- Output validation: always check `response.content?.[0]?.type === 'text'` before accessing `.text`; define a fallback for malformed output
- Deterministic paths (routing, filtering) separated from LLM calls to make failures diagnosable
- **Cost/latency**: lightweight models for leaf workers, heavy models only where reasoning depth is needed; parallel fan-out for independent sub-tasks; eliminate redundant LLM calls (re-summarizing same context)
- **State**: scope memory to the session; validate memory entries before injection — guard against stale or poisoned memory; shared state between concurrent agents must be safe under parallel execution

---

## Quick Red Flags in Any PR

| Smell | Risk |
|---|---|
| String interpolation in a query | SQL injection |
| `console.log` with user data | PII leak / log injection |
| `"latest"` or `"*"` in package.json | Unpinned dep / CVE |
| `autoCommit: true` + retry logic | Messages skipped or duplicated |
| `@Cron` with no distributed lock | Multi-pod duplicate execution |
| `save()` on append-only rows | Unnecessary SELECT overhead |
| No `LIMIT` on a query | OOM on large tables |
| `toBeDefined()` on a typed result | Test that never fails |
| `Math.random()` for tokens | Predictable, not cryptographically safe |
| `process.env.X` inline | Bypasses startup validation |
| `while(true)` in an agent loop | Infinite run without termination |
| User input in system prompt | Prompt injection |
| `req.url` as a metric label | High-cardinality metrics explosion |
| No `down()` in a migration | Unrollbackable schema change |
| Hardcoded `setTimeout` in a test | Flaky CI |
