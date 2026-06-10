# Maintainability

## Duplication
- Is logic copy-pasted that should be extracted into a shared function or module?
- Are similar patterns repeated across files that could be unified without over-abstracting?

## Configuration
- Are environment-specific values (URLs, thresholds, timeouts) in config, not hardcoded?
- Are defaults sensible and documented?
- Are config keys validated at startup, not silently ignored?

## Feature Flags
- Is the flag name descriptive and consistent with the existing naming convention?
- Is the flag's scope minimal — disabling only what is necessary?
- Is there a plan and owner for removing the flag once the rollout is complete?
- Are both flag states (on and off) tested?

## Schema & Migration Safety
- Are DB migrations backward compatible (no immediate column drops or NOT NULL without defaults)?
- Is the migration reversible, or is a rollback plan documented?
- Are large table migrations (index creation, column type changes) run with a non-locking strategy?

## Operational Burden
- Does the change introduce a new recurring manual task (e.g., periodic cleanup) without automating it?
- Are new external dependencies (queues, caches, third-party APIs) accounted for in runbooks?
- Does the change make the service harder or easier to deploy and restart?
