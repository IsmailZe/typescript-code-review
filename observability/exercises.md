# Observability — Exercises

## Exercise 1

### Question

```typescript
try {
  await this.paymentService.charge(order.id, order.amount);
} catch (err) {
  this.logger.error('error');
  throw err;
}
```

### Answer

**Reject** — log message is not actionable or searchable.

- `'error'` is generic; a query in Datadog/Kibana will return noise from every service.
- Missing context: no `order.id`, no `err.message`, no operation name.
- Prefer: `this.logger.error('payment.charge failed', { orderId: order.id, error: err.message })`.

### Revised Code

```typescript
try {
  await this.paymentService.charge(order.id, order.amount);
} catch (err) {
  this.logger.error('payment.charge failed', { orderId: order.id, error: err.message });
  throw err;
}
```

---

## Exercise 2

### Question

```typescript
for (const item of items) {
  this.logger.info(`Processing item ${item.id}`, { item });
  await this.processItem(item);
}
```

`items` can contain tens of thousands of records in production.

### Answer

**Reject** — per-item `INFO` logging in a large loop produces excessive log volume.

- High log volume inflates ingestion costs and can trigger rate-limiting or log loss.
- Log a summary before and after the loop instead: count processed, count failed.
- Retain per-item logging only at `DEBUG` level if needed for local troubleshooting.

### Revised Code

```typescript
this.logger.info('Starting item processing', { total: items.length });
let failed = 0;
for (const item of items) {
  this.logger.debug(`Processing item ${item.id}`, { item });
  try {
    await this.processItem(item);
  } catch (err) {
    failed++;
    this.logger.debug('item.process failed', { itemId: item.id, error: err.message });
  }
}
this.logger.info('Item processing finished', { total: items.length, failed });
```

---

## Exercise 3

### Question

```typescript
this.logger.warn('User authentication failed', {
  userId: user.id,
  email: user.email,
  ipAddress: request.ip,
});
```

### Answer

**Reject** — all three fields are PII and must not appear in logs.

- Under GDPR, IP addresses are explicitly personal data (Recital 30), and a `userId` that maps to an individual is personal data regardless of whether it looks like an opaque ID.
- In a security-sensitive context such as a failed authentication attempt, logging `email`, `userId`, and `ipAddress` together is especially risky: the log entry links a real identity to a failure event.
- Omit all three fields, or replace them with truly non-identifying internal references that cannot be reverse-mapped to an individual without additional data.

### Revised Code

```typescript
this.logger.warn('User authentication failed', {
  attemptCount: authContext.attemptCount,
  authMethod: authContext.method,
});
```

---

## Exercise 4

### Question

```typescript
async function importRecords(records: Record[]): Promise<void> {
  let failed = 0;
  for (const record of records) {
    try {
      await this.repository.save(record);
    } catch {
      failed++;
    }
  }
  this.logger.info(`Import finished`, { total: records.length, failed });
}
```

### Answer

**Approve with comment** — the summary log is appropriate, but failed records produce zero observable signal.

- The `catch` block is entirely silent: no log is emitted per failed record at any level, so there is no way to identify which records failed or why.
- Add a `WARN` or `ERROR` log inside the `catch` block that captures the record ID and the error message so individual failures can be investigated without re-running the job.
- Consider also reporting to the error tracker if `failed > 0` and the operation is business-critical.

### Revised Code

```typescript
async function importRecords(records: Record[]): Promise<void> {
  let failed = 0;
  for (const record of records) {
    try {
      await this.repository.save(record);
    } catch (err) {
      failed++;
      this.logger.warn('import.record failed', { recordId: record.id, error: err.message });
    }
  }
  this.logger.info('Import finished', { total: records.length, failed });
  if (failed > 0) {
    Sentry.captureException(new Error('Import completed with failures'), {
      extra: { total: records.length, failed },
    });
  }
}
```

---

## Exercise 5

### Question

A new endpoint `POST /v2/exports` is added. The PR introduces no new metrics. The existing `http_requests_total` counter already tracks all routes via middleware.

### Answer

**Approve with comment — pending confirmation that route labels are low-cardinality.**

- If the middleware captures raw URL paths, a route like `/v2/exports/:id` will produce one time series per export ID, causing a cardinality explosion; the label must be the parameterised template (e.g., `/v2/exports/:id`) and not the resolved path (e.g., `/v2/exports/123`).
- If this cannot be confirmed from the PR alone, request that the author verify the middleware's route-label strategy before merging.
- If the export job has a meaningful duration, adding a histogram (e.g., `export_duration_seconds`) would enable latency alerting — worth a suggestion.

### Revised Code

```typescript
// Middleware must use the parameterised route template, not the resolved path.
// Example using Express / NestJS route label extraction:
app.use((req, res, next) => {
  res.on('finish', () => {
    // req.route?.path is Express-only; it is not available on Fastify.
    // For Fastify apps, extract the route template from the NestJS ExecutionContext instead.
    const route = req.route?.path ?? 'unknown'; // e.g. '/v2/exports/:id', not '/v2/exports/123'
    httpRequestsTotal.inc({ method: req.method, route, status: String(res.statusCode) });
  });
  next();
});
```

---

## Exercise 6

### Question

```typescript
this.metricsService.increment('query.executed', {
  userId: ctx.userId,
  queryId: query.id,
});
```

### Answer

**Reject** — `userId` and `queryId` are unbounded, high-cardinality label values.

- Each unique combination creates a new time series; at scale this causes metric cardinality explosions (e.g., in Prometheus/Datadog).
- Remove or replace high-cardinality labels with bucketed/categorical values (e.g., `queryType`, `tenantTier`).
- Labels should remain low-cardinality: status codes, operation names, boolean flags.

### Revised Code

```typescript
this.metricsService.increment('query.executed', {
  queryType: query.type,       // e.g. 'segmentation' | 'funnel' — bounded set
  tenantTier: ctx.tenantTier,  // e.g. 'free' | 'pro' | 'enterprise' — bounded set
});
```

---

## Exercise 7

### Question

A PR renames the internal operation from `"segment.query"` to `"segment.fetch"` across the service. No metric or alert config is updated.

### Answer

**Reject** — renaming an operation label silently breaks existing dashboards and alerts.

- Any dashboard panel or alert rule filtering on `operation="segment.query"` will start returning zero results.
- The PR must update (or at least document) the impact on dashboards, alerts, and runbooks that reference the old label value.
- If the old label needs to co-exist during a transition, emit both temporarily under a feature flag.

### Revised Code

```typescript
// During transition: emit both label values so existing dashboards/alerts keep working.
const operationName = featureFlags.isEnabled('use-segment-fetch-label')
  ? 'segment.fetch'
  : 'segment.query';

this.metricsService.increment('segment.operations', { operation: operationName });
```

---

## Exercise 8

### Question

```typescript
async function syncSegments(tenantId: string): Promise<void> {
  const segments = await this.segmentRepo.findAll(tenantId);
  await this.externalApi.push(segments);
}
```

This function is called as an async background job. No trace spans are created.

### Answer

**Reject** — background jobs must create explicit trace spans; they are not covered by HTTP middleware instrumentation.

- Without a span, any latency spike in `findAll` or `externalApi.push` is invisible in distributed traces.
- Wrap the body in a span named descriptively (e.g., `segment.sync`) and attach `tenantId` as a span attribute.
- Child spans for DB and HTTP calls are created automatically only when those client libraries have OTel instrumentation plugins registered; custom or internal clients will not produce child spans regardless of the global tracing configuration and require explicit span creation.

### Revised Code

```typescript
async function syncSegments(tenantId: string): Promise<void> {
  await tracer.startActiveSpan('segment.sync', async (span) => {
    span.setAttribute('tenantId', tenantId);
    try {
      const segments = await this.segmentRepo.findAll(tenantId);
      await this.externalApi.push(segments);
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: SpanStatusCode.ERROR });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

---

## Exercise 9

### Question

```typescript
try {
  result = await this.thirdPartyClient.fetchData(id);
} catch (err) {
  if (err instanceof NotFoundError) {
    return null;
  }
  this.logger.error('fetchData failed', { id, error: err.message });
  throw err;
}
```

The team uses Sentry for error tracking. No `Sentry.captureException` call is present.

### Answer

**Reject** — unexpected errors are logged but not reported to Sentry.

- Logging alone is insufficient for error tracking: alerts, grouping, stack traces, and context enrichment are only available through the error tracker.
- Add `Sentry.captureException(err, { extra: { id } })` in the non-`NotFoundError` branch.
- The `NotFoundError` branch is correctly excluded — expected/handled errors should not go to Sentry.

### Revised Code

```typescript
try {
  result = await this.thirdPartyClient.fetchData(id);
} catch (err) {
  if (err instanceof NotFoundError) {
    return null;
  }
  this.logger.error('fetchData failed', { id, error: err.message });
  Sentry.captureException(err, { extra: { id } });
  throw err;
}
```

---

## Exercise 10

### Question

A PR introduces a new checkout flow that, if it fails entirely, means no revenue can be processed. The PR has no changes to alert configurations or SLO definitions, and there is no mention of runbooks in the PR description.

### Answer

**Reject** — a new critical revenue path must have alerting and on-call coverage before it goes to production.

- An SLO or alert on error rate / success rate for the checkout operation should be created or linked.
- A runbook entry (even minimal) must exist so on-call engineers know how to respond when the alert fires.
- At minimum, the PR description should acknowledge the gap and link a follow-up ticket; shipping without this is a reliability risk.

### Revised Code

```typescript
// In the checkout service — add an error-rate metric and wire it to an SLO alert.

// 1. Emit a counter with an outcome label on every checkout attempt.
try {
  await this.checkoutService.process(order);
  this.metricsService.increment('checkout.attempt', { outcome: 'success' });
} catch (err) {
  this.metricsService.increment('checkout.attempt', { outcome: 'failure' });
  throw err;
}

// 2. In your alerting config (e.g. Datadog monitor / Prometheus rule), define a burn-rate
//    alert on the error ratio of 'checkout.attempt{outcome=failure}'.

// 3. Add a runbook entry referenced from the alert, e.g.:
//    runbook: https://wiki.internal/runbooks/checkout-failure
```
