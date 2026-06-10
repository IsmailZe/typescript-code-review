# Performance

## Database & Queries
- Are N+1 query patterns introduced (loading relations in a loop)?
- Are new query patterns covered by appropriate indexes?
- Are large result sets paginated or streamed — no unbounded `SELECT *`?
- Are transactions scoped as narrowly as possible?

## Computation
- Is expensive work done repeatedly that could be computed once?
- Are heavy computations triggered on every request that could be cached or pre-computed?
- Are sort/filter operations pushed to the DB rather than done in memory on large sets?

## Hot Paths
- Are synchronous blocking calls (I/O, sleep, heavy CPU) in request-handling paths?
- Are large object allocations or deep copies inside tight loops?
- Is regex compilation happening per-call instead of once at module load?

## Caching
- Is the cache key correct and specific enough to avoid false hits?
- Is cache invalidation correct — no stale reads after writes?
- Is cache TTL appropriate for the data's change frequency?
- Are cache stampedes (thundering herd) possible on cold start?

## Resource Leaks
- Are DB connections, file handles, and sockets closed in all code paths (including error paths)?
- Are event listeners or subscriptions removed when no longer needed?
- Are large buffers or streams held in memory longer than necessary?

## Scalability
- Does the change introduce per-instance state that will break under horizontal scaling?
- Are background jobs or polling intervals reasonable under production load?
