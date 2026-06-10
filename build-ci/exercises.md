# Build & CI — Exercises

## Exercise 1

### Question

A PR adds the following to `package.json` to parse query strings:

```json
{
  "dependencies": {
    "qs": "^6.11.0"
  }
}
```

The service already depends on `express` (^4.18.0), which bundles `qs` internally and also exposes `req.query`.

### Answer

- **Reject** — `express` already provides query-string parsing via `req.query`; a separate `qs` dependency is redundant.
- Remove the addition and use `req.query` directly, or import from `express`'s own `qs` instance if lower-level access is needed.
- If a standalone parser is genuinely required, justify why `express`'s built-in behavior is insufficient.

### Revised Code

```typescript
// Use req.query directly — no extra dependency needed
import { Request, Response } from 'express';

function handler(req: Request, res: Response) {
  const { page, limit } = req.query;
  res.json({ page, limit });
}
```

---

## Exercise 2

### Question

A PR adds `lodash` to `dependencies` without pinning a minor version:

```json
{
  "dependencies": {
    "lodash": "*"
  }
}
```

### Answer

- **Reject** — `"*"` allows any version including majors with breaking changes.
- Use a bounded caret range (`"^4.17.21"`) to accept compatible minor/patch updates, or an exact pin (`"4.17.21"`) for strict reproducibility. A caret range is not a pin — it still allows newer compatible releases.
- Using a wildcard in a published package or deployed service is never appropriate; it removes reproducibility guarantees.

### Revised Code

```json
{
  "dependencies": {
    "lodash": "^4.17.21"
  }
}
```

---

## Exercise 3

### Question

A PR introduces `node-serialize` to handle server-side object serialization:

```json
{
  "dependencies": {
    "node-serialize": "0.0.4"
  }
}
```

### Answer

- **Reject** — `node-serialize` 0.0.4 has a known remote code execution CVE (CVE-2017-5941) and the package is unmaintained.
- Run `npm audit` or check Snyk before merging any new dependency; this one must be replaced.
- Use `JSON.stringify`/`JSON.parse` for plain data, or a maintained alternative for structured serialization.

### Revised Code

```json
{
  "dependencies": {}
}
```

```typescript
// Use the built-in JSON API for plain data serialization
const serialized = JSON.stringify(payload);
const deserialized = JSON.parse(serialized);
```

---

## Exercise 4

### Question

A PR moves a testing utility to `dependencies` instead of `devDependencies`:

```json
{
  "dependencies": {
    "jest-mock-extended": "^3.0.5"
  }
}
```

### Answer

- **Reject** — test-only packages must live in `devDependencies` so they are excluded from production installs and bundle analysis.
- Move `jest-mock-extended` to `devDependencies`.
- Including test utilities in `dependencies` bloats the production artifact and may expose unused code paths.

### Revised Code

```json
{
  "dependencies": {},
  "devDependencies": {
    "jest-mock-extended": "^3.0.5"
  }
}
```

---

## Exercise 5

### Question

A PR adds a step to a GitHub Actions workflow that inlines a secret into a shell command:

```yaml
- name: Publish package
  run: npm publish --token ${{ secrets.NPM_TOKEN }}
```

### Answer

- **Reject** — passing secrets via inline shell arguments exposes the token as a command-line argument visible to any process that can read `/proc/<pid>/cmdline` on the runner. It can also leak through debug output or third-party action logs that do not mask secrets. GitHub Actions masks registered secret values in its own log output, but this is not a reliable protection against process-level inspection.
- Use the official environment variable mechanism: set `NODE_AUTH_TOKEN` as an env var, then call `npm publish` with no inline secret.
- Prefer the `npm/publish` action or set `env: NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}` under the step to keep the token out of the command string.

### Revised Code

```yaml
- name: Publish package
  run: npm publish
  env:
    NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

---

## Exercise 6

### Question

A new CI job runs a full database seed plus 500 integration tests before the lint job:

```yaml
jobs:
  test-integration:
    runs-on: ubuntu-latest
    steps: [...]   # seeds DB, runs 500 tests — takes ~18 min

  lint:
    needs: test-integration
    runs-on: ubuntu-latest
    steps: [...]   # runs eslint — takes ~1 min
```

### Answer

- **Reject** — `lint` depends on `test-integration`, so a lint failure is only surfaced after 18 minutes.
- Fast feedback jobs (lint, type-check, unit tests) must not be blocked behind slow integration jobs.
- Remove the `needs` dependency so `lint` runs in parallel; reserve sequential ordering only when there is a genuine data dependency between jobs.

### Revised Code

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]   # runs eslint — takes ~1 min

  test-integration:
    runs-on: ubuntu-latest
    steps: [...]   # seeds DB, runs 500 tests — takes ~18 min
```

---

## Exercise 7

### Question

A PR ships a freshly generated API client by committing the output directly:

```
packages/service-foo-client/src/generated/  ← 47 files changed, committed manually
```

The CI pipeline has no step that regenerates this client.

### Answer

- **Reject** — manually committed generated files drift out of sync as the source spec evolves.
- Add a CI step that regenerates the client from the spec and fails if the working tree is dirty (`git diff --exit-code`).
- Remove the hand-committed output; the generated directory should only exist as CI/build output, not as a persisted artifact in source control.

### Revised Code

```yaml
- name: Regenerate API client
  run: npm run generate:client

- name: Verify no uncommitted changes
  run: git diff --exit-code
```

---

## Exercise 8

### Question

A Dockerfile for a Node.js service ends with:

```dockerfile
FROM node:20
WORKDIR /app
COPY . .
RUN npm ci
RUN apt-get install -y curl jq
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

### Answer

- **Reject** — installing `curl` and `jq` bakes debug/diagnostic tools into the production image, increasing attack surface and image size.
- Use a multi-stage build: build in a full image, copy only the production `dist/` and `node_modules` into a minimal final stage (`node:20-slim` or distroless).
- Never install tools in the production stage that are only needed during development or debugging.

### Revised Code

```dockerfile
# Build stage
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage  
FROM node:20-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

---

## Exercise 9

### Question

A PR adds a large set of PNG fixture images used by visual regression tests directly to the repository:

```
tests/fixtures/screenshots/baseline/  ← 38 PNG files, total 42 MB
```

### Answer

- **Reject** — committing large binary assets to the repository bloats clone size for every developer and inflates CI checkout time indefinitely.
- Store large fixtures in a dedicated artifact store (S3, GCS, GitHub Releases, or an LFS-backed store) and download them during the CI step that needs them.
- The repository should contain only a manifest or reference pointer, not the binaries themselves.

### Revised Code

```yaml
# .gitignore — exclude the binaries
tests/fixtures/screenshots/baseline/

# CI step — download fixtures before running visual regression tests
- name: Download visual regression fixtures
  run: aws s3 sync s3://my-bucket/fixtures/screenshots/baseline tests/fixtures/screenshots/baseline
```

---

## Exercise 10

### Question

A PR adds a new unit test file. On first run the test passes, but the test uses `setTimeout` with a hardcoded 500 ms delay to wait for an async event:

```ts
it('emits the event', async () => {
  emitter.start();
  await new Promise(resolve => setTimeout(resolve, 500));
  expect(listener).toHaveBeenCalled();
});
```

### Answer

- **Reject** — timing-based waits are a primary cause of flaky tests; a 500 ms delay is environment-dependent and will intermittently fail on slow CI runners.
- Replace the `setTimeout` with a proper async assertion utility: use `waitFor` from `@testing-library/...` if available, or restructure the test to directly `await` a promise that resolves when the event fires rather than waiting a fixed duration.
- Flaky tests erode confidence in CI and block unrelated PRs; they must be fixed before merge, not tracked as known issues.

### Revised Code

```typescript
it('emits the event', async () => {
  const eventFired = new Promise<void>(resolve => {
    listener.mockImplementation(() => resolve());
  });
  emitter.start();
  await eventFired;
  expect(listener).toHaveBeenCalled();
});
```
