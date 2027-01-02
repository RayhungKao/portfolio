---
title: "Distributed caching, stampedes, and hot keys"
date: 2027-01-01
summary: "How cache-aside, write-through, and write-behind behave under load, why expiring keys trigger thundering-herd stampedes, how to isolate hot keys with L1 caches and sharding, and how to preserve read-your-own-writes consistency."
series: microservices
order: 304
part: Distributed data and coordination
draft: false
---

**What you'll learn:** how cache-aside, write-through, and write-behind compare in failure modes, how to stop cache stampedes with singleflight coalescing, Time-To-Live (TTL) jitter, and probabilistic early expiration, how to survive hot keys with Level-1 (L1) in-process caches and key sharding, how to handle cache invalidation safely, and how to verify caching behavior in Continuous Integration (CI).

Adding Redis in front of PostgreSQL feels like free performance—until a popular key expires during peak traffic, 2,000 requests miss the cache in the same 50 milliseconds, and your database CPU jumps from 18% to 100%. Distributed caching is not merely a speed layer; it is a second copy of your state with its own failure modes, latency spikes, and consistency anomalies.

## Cache-aside vs. write-through vs. write-behind

Before tuning keys, pick the write strategy that matches your durability and consistency requirements:

| Strategy | Read path | Write path | Strengths | Failure & consistency risks |
| --- | --- | --- | --- | --- |
| Cache-aside (lazy loading) | Read cache; on miss, query DB and populate cache | Update DB, then delete (invalidate) cache key | Simple; only caches data actually requested; resilient to cache outages | Cold-start latency; stampedes on expiry; race between concurrent miss and write |
| Write-through | Read cache (almost always warm) | Write to cache and DB synchronously before returning | Consistent cache after writes; fewer read misses | Higher write latency; caches cold data that may never be read |
| Write-behind (write-back) | Read cache | Write to cache immediately; flush to DB asynchronously in batches | Very low write latency; absorbs write bursts (counters, telemetry) | Data loss if cache node crashes before flush; complex ordering and retry logic |

For most Software-as-a-Service (SaaS) microservices—profiles, entitlements, product catalogs, configuration—**cache-aside** with explicit invalidation on write is the safest default. Reserve write-behind for high-volume counters or ephemeral analytics where losing a few seconds of writes on a node crash is acceptable.

## Stopping cache stampedes (thundering herd)

A **cache stampede** (also called a **thundering herd**) happens when a heavily accessed key expires—or gets evicted—and hundreds of concurrent requests simultaneously observe a cache miss and hit the origin database with identical expensive queries.

```ts
// BAD: Naive cache-aside — 500 concurrent misses hammer PostgreSQL at once
export async function getPricingBad(planId: string) {
  const key = `plan:${planId}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const row = await db.query('SELECT * FROM plans WHERE id = $1', [planId]);
  // Fixed 300s TTL also causes correlated expiry waves after a bulk warm-up
  await redis.set(key, JSON.stringify(row.rows[0]), 'EX', 300);
  return row.rows[0];
}
```

Three complementary defenses eliminate stampedes without sacrificing freshness:

1. **In-process request coalescing (singleflight).** When 100 requests for `plan:pro` miss Redis inside the same service replica, only **one** goroutine or promise queries the database while the other 99 await that same in-flight promise.
2. **Time-To-Live (TTL) jitter.** Never assign identical fixed TTLs (like `300` seconds) to keys populated together during a deploy or cache warm-up. Add random jitter—for example, `300 + random(0..60)` seconds—so expirations spread smoothly over time instead of colliding in a synchronized wave.
3. **Probabilistic early expiration (XFetch) or stale-while-revalidate.** Store a soft logical expiry timestamp inside the cached payload while giving Redis a longer hard TTL. As the key approaches its soft expiry, a small fraction of readers asynchronously refreshes the key in the background while immediately serving the slightly stale value—so traffic never stalls on a cold miss.

```ts
// FIXED: Singleflight coalescing + TTL jitter + negative caching for missing IDs
const inflight = new Map<string, Promise<Plan | null>>();

export async function getPricing(planId: string): Promise<Plan | null> {
  const key = `plan:${planId}`;
  const cached = await redis.get(key);
  if (cached !== null) return cached === '__NULL__' ? null : JSON.parse(cached);

  const existing = inflight.get(key);
  if (existing) return existing;

  const loader = (async () => {
    try {
      const { rows } = await db.query('SELECT * FROM plans WHERE id = $1', [planId]);
      const plan = rows[0] ?? null;
      const baseTtl = plan ? 300 : 30; // Short negative cache prevents DB probes for fake IDs
      const jitter = Math.floor(Math.random() * Math.max(5, Math.floor(baseTtl * 0.2)));
      await redis.set(key, plan ? JSON.stringify(plan) : '__NULL__', 'EX', baseTtl + jitter);
      return plan;
    } finally {
      inflight.delete(key);
    }
  })();

  inflight.set(key, loader);
  return loader;
}
```

Notice the short negative cache (`'__NULL__'` for 30 seconds): without it, a bot scraping non-existent IDs bypasses the cache on every single request (a cache penetration attack) and pounds PostgreSQL directly.

## Surviving hot keys

Even with zero cache misses, a single **hot key**—such as a viral flash-sale product, a global feature-flag bundle, or a celebrity profile—can saturate one Redis shard. Because Redis Cluster hashes keys into 16,384 hash slots and assigns each slot to a single primary shard, all 200,000 Requests Per Second (RPS) for `config:global` land on one Central Processing Unit (CPU) core and one network interface.

Two architectural patterns break the single-shard bottleneck:

- **Level-1 (L1) in-process cache in front of Redis (L2).** Keep a bounded, short-TTL in-memory Least Recently Used (LRU) cache (for example, 5–15 seconds, capped at 10,000 entries) inside each application replica. Hot keys are served straight from local RAM in microseconds, cutting Redis RPS by 95%+. Pair L1 with a Redis Pub/Sub invalidation channel if stale reads beyond a few seconds are unacceptable.
- **Hot-key sharding (key salting).** When a key is too hot even for L1 warm-ups—or needs stronger freshness than L1 allows—replicate the value across `N` salted keys (`product:42#0` through `product:42#7`). Readers pick a random shard `0..N-1` on every lookup, spreading read traffic across `N` Redis cluster nodes, while writers update or invalidate all `N` copies.

> [!WARNING] Never let a cache outage cascade into a database outage
> If Redis becomes unreachable, naively falling straight through to PostgreSQL for 100% of traffic will knock over the database within seconds. Combine cache fallbacks with [circuit breakers and load shedding](/blog/circuit-breakers-bulkheads-and-load-shedding) so the origin only accepts the concurrency it can actually survive.

## Cache invalidation and read-your-own-writes

When a user updates their profile, should you **update** the cache or **delete** the cache key? Almost always **delete (invalidate) after the database commit**.

Updating the cache directly invites a classic race: Request A writes `v1` to PostgreSQL, Request B writes `v2` to PostgreSQL and sets `v2` in Redis, and then a slightly delayed Request A overwrites Redis with stale `v1` until TTL expiry. Deleting the key after the database commits avoids that write-write inversion.

Still, a subtle read-write race remains: Reader R misses the cache and reads stale `v1` from a replica, Writer W commits `v2` and deletes the key, and Reader R finally writes stale `v1` into Redis. Three practical guardrails contain this:

1. **Always set a bounded TTL** (for example, 5–15 minutes) as a safety net so no stale entry lives forever.
2. **Versioned cache keys for immutable snapshots.** Include the entity's monotonic `version` in the key (`plan:pro:v14`) when the caller already knows the current version, eliminating in-place mutation races entirely.
3. **Read-your-own-writes bypass.** After a user mutates their own resource, return a short-lived cookie or header token (or route their reads to the primary for 2–5 seconds) so the author immediately sees their own change—a pattern we also use with [CQRS projections](/blog/database-per-service-cqrs-and-composition).

## Verifying in CI

Caching bugs rarely fail functional unit tests; they appear under concurrency and expiration boundaries. Verify them automatically in CI:

1. **Singleflight concurrency test.** Launch 50 parallel calls to `getPricing('pro')` against a cold Redis container in CI and assert that the underlying database query spy is invoked exactly once.
2. **TTL jitter distribution test.** Populate 100 keys in a test harness and assert that their Redis `TTL` values span a range rather than sharing an identical integer—and that non-existent IDs receive a short negative-cache TTL.
3. **Redis outage degradation test.** Stop or block the test Redis container and assert that the service degrades within its configured timeout (for example, under 50 ms) without throwing unhandled connection errors or hanging the request loop.

> [!PRINCIPLE] Core principle
> Treat a distributed cache as a volatile accelerator, never as a source of truth. Combine singleflight coalescing, TTL jitter, and L1 caches to protect your origin database from stampedes and hot keys, and prefer post-commit invalidation with bounded TTLs over blind cache updates.
