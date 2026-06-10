# Documentation — Exercises

## Exercise 1

### Question

A PR adds a new endpoint to a NestJS controller:

```typescript
// user.controller.ts
@Get(':id')
async getUser(@Param('id') id: string): Promise<User> {
  const user = await this.userService.findById(id);
  if (!user) throw new NotFoundException();
  return user;
}
```

No OpenAPI annotation is added to the controller method.

### Answer

- **Reject**: public API endpoint lacks documentation for its parameter, return type, and null case.
- Add a `@ApiOperation`, `@ApiParam`, and `@ApiResponse` (including `404`) on the controller method.
- If `findByExternalId` is part of a public SDK or shared interface, add JSDoc describing the parameter contract and null-return semantics.

### Revised Code

```typescript
// user.controller.ts
@Get(':id')
@ApiOperation({ summary: 'Retrieve a user by internal ID' })
@ApiParam({ name: 'id', description: 'Internal user ID' })
@ApiResponse({ status: 200, description: 'User found', type: User })
@ApiResponse({ status: 404, description: 'User not found' })
async getUser(@Param('id') id: string): Promise<User> {
  const user = await this.userService.findById(id);
  if (!user) throw new NotFoundException();
  return user;
}
```

## Exercise 2

### Question

A PR description reads:

> "Refactored the mapping logic and updated some tests."

The PR touches 14 files across two packages and changes how service-ai-mappings fans out requests to downstream agents.

### Answer

- **Reject**: the description explains *what* was done but not *why*, and gives no context for the scope of change.
- It must describe the motivation (e.g., performance, correctness, architectural alignment) and reference any relevant ticket or RFC.
- A test plan or manual verification step is required for a change of this size.

### Revised Code

```markdown
## Summary

- Refactored the mapping logic in `service-ai-mappings` to a composer fan-out architecture so each downstream agent receives requests in parallel, reducing end-to-end latency (CSAI-5678, see RFC-42).
- Updated unit and integration tests to cover the new fan-out paths and error aggregation behaviour.

## Motivation

The previous sequential dispatch caused cascading timeouts under load. The fan-out approach aligns with the platform's agent orchestration RFC and unblocks further parallelism work.

## Test plan

- [ ] Run `pnpm test --filter service-ai-mappings` — all tests green.
- [ ] Deploy to staging and confirm fan-out traces appear in Datadog APM.
- [ ] Verify no regression in `service-query-engine` integration tests.
```

## Exercise 3

### Question

A deprecated helper is updated but carries no deprecation notice:

```typescript
export function buildLegacyPayload(input: LegacyInput): Payload {
  // still used by service-events-collector
  return transform(input);
}
```

A newer `buildPayload` function exists in the same module.

### Answer

- **Reject**: the legacy function must be annotated with `@deprecated` and include a migration path.
- Add a JSDoc `@deprecated Use {@link buildPayload} instead.` comment.
- Optionally add a lint rule or note indicating when removal is planned and which ticket tracks it.

### Revised Code

```typescript
/**
 * @deprecated Use {@link buildPayload} instead.
 * Tracked for removal in CSAI-1234 once service-events-collector is migrated.
 */
export function buildLegacyPayload(input: LegacyInput): Payload {
  // still used by service-events-collector
  return transform(input);
}
```

## Exercise 4

### Question

A new environment variable `AI_COMPOSER_TIMEOUT_MS` is introduced in a service. It is read in code but not mentioned in the service's README or `.env.example`.

```typescript
const timeout = parseInt(process.env.AI_COMPOSER_TIMEOUT_MS ?? '5000', 10);
```

### Answer

- **Reject**: new environment variables must be documented with their purpose, type, default value, and valid range.
- Add the variable to `.env.example` with a comment explaining its role.
- Update the service README (or runbook) under the configuration section.

### Revised Code

```typescript
// .env.example

# Timeout in milliseconds for requests sent to the AI composer service.
# Type: integer (ms). Default: 5000. Valid range: 1000–30000.
AI_COMPOSER_TIMEOUT_MS=5000
```

## Exercise 5

### Question

A PR adds a non-obvious retry loop:

```typescript
for (let attempt = 0; attempt < 3; attempt++) {
  try {
    return await callDownstream(payload);
  } catch (e) {
    if (attempt === 2) throw e;
    await sleep(200 * 2 ** attempt);
  }
}
```

No inline comment explains why 3 attempts or exponential back-off is used here.

### Answer

- **Reject**: the retry count, back-off formula, and the reason retries are needed at all are non-obvious and must be explained inline.
- Add a comment referencing the downstream SLA or the known transient-failure behaviour that motivated this.
- If this mirrors a platform-wide retry policy, link to that policy document.

### Revised Code

```typescript
// The downstream service returns transient 503s under load (see CSAI-4890).
// 3 attempts with exponential back-off (200 ms, 400 ms) match the platform
// retry policy: https://wiki.example.com/platform/retry-policy
for (let attempt = 0; attempt < 3; attempt++) {
  try {
    return await callDownstream(payload);
  } catch (e) {
    if (attempt === 2) throw e;
    await sleep(200 * 2 ** attempt);
  }
}
```

## Exercise 6

### Question

A TODO is left in the codebase:

```typescript
// TODO: remove once migration is complete
const value = feature.legacyField ?? feature.newField;
```

No ticket number or assignee is referenced.

### Answer

- **Reject**: unlinked TODOs become invisible technical debt.
- The comment must reference a tracking ticket, e.g., `// TODO(CSAI-1234): remove once migration is complete`.
- Without a ticket, there is no guarantee the work will ever be scheduled.

### Revised Code

```typescript
// TODO(CSAI-1234): remove once migration is complete
const value = feature.legacyField ?? feature.newField;
```

## Exercise 7

### Question

An OpenAPI spec file (`openapi.yaml`) is not updated despite a PR changing a request body schema — adding an optional `priority` field to an existing endpoint.

### Answer

- **Reject**: generated/committed API specs must stay in sync with implementation changes.
- The `priority` field must be added to the relevant request body schema in `openapi.yaml`.
- If spec generation is automated, re-run the generator and commit the output; if manual, update it in the same PR.

### Revised Code

```yaml
CreateTaskRequest:
  type: object
  properties:
    priority:
      type: string
      enum:
        - low
        - normal
        - high
      description: Optional scheduling priority. Defaults to 'normal'.
      nullable: true
```

## Exercise 8

### Question

A PR description includes:

> "Fixes CSAI-4210."

The change modifies the deployment order of two dependent services. There are no rollback steps described.

### Answer

- **Reject**: operational changes affecting deployment order require a runbook update and rollback instructions in the PR description.
- The PR should describe the correct deployment sequence and what to do if the new order causes a failure in production.
- Linking a ticket is good but insufficient for non-trivial operational changes.

### Revised Code

```markdown
## Summary

Fixes CSAI-4210. Changes deployment order so `service-ai-mappings` is deployed before `service-query-engine` to satisfy the new dependency on its `/health` endpoint.

## Deployment sequence

1. Deploy `service-ai-mappings` and confirm it is healthy.
2. Deploy `service-query-engine`.

## Rollback

If step 2 fails: redeploy the previous `service-query-engine` image; `service-ai-mappings` is backward-compatible and does not need to be rolled back.
If step 1 fails: redeploy the previous `service-ai-mappings` image; no further action needed.
```

## Exercise 9

### Question

A new public interface is added to a shared package:

```typescript
export interface AgentContext {
  sessionId: string;
  locale: string;
  featureFlags: Record<string, boolean>;
}
```

No documentation describes what `featureFlags` values are valid, or what happens if `locale` is unsupported.

### Answer

- **Reject**: interface fields with non-obvious constraints need inline documentation.
- Add JSDoc on `featureFlags` clarifying the key format and source (e.g., which flags-constants enum to use).
- Document the expected format and fallback behaviour for `locale` (e.g., BCP-47 tag, defaults to `'en'`).

### Revised Code

```typescript
export interface AgentContext {
  sessionId: string;
  /**
   * BCP-47 language tag (e.g. `'en'`, `'fr-FR'`).
   * Falls back to `'en'` if the tag is unsupported by the downstream agent.
   */
  locale: string;
  /**
   * Map of feature-flag keys to their resolved boolean values.
   * Keys must come from the `FlagName` enum in `@cs/flags-constants`.
   * An absent key is treated as `false`.
   */
  featureFlags: Record<string, boolean>;
}
```

## Exercise 10

### Question

A PR updates the rollback procedure for a service but the change is only reflected in the PR description — the corresponding runbook file (`docs/runbooks/service-ai-mappings.md`) is not touched.

### Answer

- **Reject**: operational procedures must live in the versioned runbook file, not only in a PR description that will be lost over time.
- Update the runbook in the same PR so the canonical source of truth remains accurate.
- The PR description may summarise the change, but the runbook is the authoritative reference for on-call engineers.

### Revised Code

```markdown
<!-- docs/runbooks/service-ai-mappings.md — Rollback section -->

## Rollback procedure

1. Identify the last known-good image tag from the deployment history in Argo CD.
2. Run `kubectl set image deployment/service-ai-mappings app=<previous-tag> -n production`.
3. Confirm pods are healthy: `kubectl rollout status deployment/service-ai-mappings -n production`.
4. Notify the on-call channel and open a follow-up ticket if the rollback was caused by a regression.
```
