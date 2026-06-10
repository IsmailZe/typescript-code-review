# Documentation

## API & Interface Docs
- Are new or changed public APIs documented (parameters, return values, error cases)?
- Are deprecated APIs marked with a deprecation notice and migration path?
- Are generated docs (OpenAPI, GraphQL schema, SDK types) regenerated and committed?

## Runbooks & READMEs
- Are operational procedures (deployment steps, rollback, manual triggers) updated?
- Are environment setup instructions still accurate after the change?
- Are new environment variables or config keys documented with their purpose and expected values?

## PR Description
- Does the PR description explain *why* the change is made, not just *what* changed?
- Are linked tickets, RFCs, or design docs included?
- Is the test plan or verification steps described for non-trivial changes?

## Inline Comments
- Are non-obvious decisions explained inline (algorithm choice, workaround for a known bug, external constraint)?
- Are all TODOs linked to a ticket so they are trackable?
