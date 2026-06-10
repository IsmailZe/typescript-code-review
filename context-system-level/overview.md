# Context & System-Level

## Change Placement
- Is this the right service/layer/module for this change, or is it a workaround placed in the wrong location?
- Does the change respect existing ownership boundaries (team, domain, service)?

## Downstream Impact
- Does the change affect consumers of a shared API, event schema, or data model?
- Are downstream teams notified of changes that affect their contracts?
- Are backward-incompatible changes versioned or rolled out with a deprecation window?

## Shared State
- Does the change mutate shared state (cache, DB table, queue) consumed by other services?
- Are concurrent writers to shared state safe — no lost updates, no phantom reads?

## Deployment Safety
- Can the change be deployed independently, or does it require coordinated deployment with another service?
- Is a feature flag or dark launch used for risky changes?
- Is rollback safe — can the previous version run against the new DB schema / config?

## Operational Readiness
- Are monitoring, alerting, and on-call runbooks updated before the change goes live?
- Is the change safe to deploy during peak traffic, or does it require a maintenance window?
- Are there any one-time migration steps that must be run manually, and are they documented?
