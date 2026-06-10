# Observability

## Logging
- Are log levels appropriate — `ERROR` for actionable failures, `WARN` for degraded-but-continuing, `INFO` for significant state transitions, `DEBUG` for internals?
- Are log messages human-readable and uniquely searchable (avoid generic "something went wrong")?
- Do logs include enough context (request ID, entity ID, operation) to trace the event without reading the code?
- Is PII, credentials, or sensitive payload data absent from logs?
- Is log volume reasonable — no per-item logging in large loops?

## Metrics
- Are new operations tracked with counters or histograms where alerting or dashboards are relevant?
- Are metric labels (dimensions) low-cardinality — no user IDs or unbounded strings as labels?
- Are existing metrics impacted by the change (e.g., a renamed operation breaks a dashboard)?

## Tracing
- Are new service calls, DB queries, and async jobs wrapped in trace spans?
- Do span names and attributes give enough context to diagnose latency from a trace alone?

## Error Reporting
- Are unexpected errors reported to the error tracking system (not just logged)?
- Are errors enriched with context (user, operation, inputs) before reporting?
- Are expected / handled errors excluded from error tracking to avoid noise?

## Alerting Considerations
- Does the change affect any existing SLO or alert condition?
- Are new critical paths covered by an alert or on-call runbook?
