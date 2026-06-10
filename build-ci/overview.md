# Build & CI

## Dependencies
- Are new dependencies justified — is there an existing package that already covers the need?
- Are added packages free of known CVEs and actively maintained?
- Are versions pinned (or bounded) to prevent unexpected breaking upgrades?
- Are dev-only dependencies correctly placed in `devDependencies` / test scope?

## Bundle & Artifact Size
- Does adding a dependency significantly increase build artifact or bundle size?
- Are large assets (images, fonts, fixtures) committed to the repo or stored in a proper artifact store?

## CI Pipeline
- Are new CI steps reasonably fast and not blocking the critical path unnecessarily?
- Are CI environment variables and secrets handled securely (not echoed, not in logs)?
- Are CI config changes tested — does the pipeline actually pass?
- Are flaky tests introduced that could cause intermittent failures?

## Build Correctness
- Does the build succeed cleanly with no new warnings treated as errors?
- Are generated files (clients, types, mocks) regenerated as part of CI, not manually committed out of sync?
- Is the Docker/container image minimal — no debug tools, secrets, or unnecessary files baked in?
