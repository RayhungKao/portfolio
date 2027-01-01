---
title: "End-to-end walkthrough: an e-commerce checkout under three simultaneous failures"
date: 2027-01-01
summary: "Trace one e-commerce checkout across six microservices while a 10x flash-sale spike, a Payment provider timeout, and an Order node crash hit at the same time—and see how the entire series fits together."
series: microservices
order: 505
part: Operating, migrating and walkthrough
draft: false
---

**What you'll learn:** how six microservices collaborate on a real e-commerce checkout, how rate limiting, singleflight caching, deadline propagation, circuit breakers, idempotency keys, Transactional Outbox, Saga compensation, and OpenTelemetry (OTel) traces interact when three failures strike simultaneously, and how each defense is verified automatically.

Individual distributed-systems patterns look clean on a whiteboard. Production is harder because failures rarely arrive one at a time. This capstone walkthrough traces one `POST /v1/checkout` request across six microservices during a flash sale while three real-world stress events collide: a 10× traffic spike, a stalling third-party payment provider, and an Order node crash mid-commit.

## The six-service reference architecture

Every request enters through an [API Gateway](/blog/api-gateway-bff-and-service-mesh) that authenticates the caller, mints a World Wide Web Consortium (W3C) `traceparent` header, and enforces [Mutual Transport Layer Security (mTLS)](/blog/east-west-zero-trust-mtls-and-identity) on every internal hop.

![Microservices reference architecture](diagram:microservices-reference-architecture)

| Service | Primary store / transport | Role in `POST /v1/checkout` |
| --- | --- | --- |
| **API Gateway** | Redis rate-limit counters; HTTP/gRPC edge | Authenticates JWT, enforces rate limits, sheds low-priority load, sets request deadline |
| **Catalog** | PostgreSQL + Redis cache | Serves SKU price and metadata with singleflight protection |
| **Order** | PostgreSQL + Transactional Outbox | Persists order state atomically and coordinates the checkout Saga |
| **Inventory** | PostgreSQL (pessimistic/optimistic stock ledger) | Reserves stock for an order and releases it on compensation |
| **Payment** | PostgreSQL + external PSP API | Authorizes card charges with idempotency keys behind a bulkhead and circuit breaker |
| **Notification** | Kafka consumer + email/push provider | Sends asynchronous confirmation or failure alerts without blocking checkout |

## Stress event 1: a 10× flash-sale traffic spike

At 10:00:00 UTC, a promotional push notification sends 10× normal traffic to a single flash-sale Stock Keeping Unit (`SKU-FLASH-1`). Two cascading failures threaten to melt the system immediately:

1. **Cache stampede on `Catalog`:** The Redis entry for `SKU-FLASH-1` expires, and 5,000 concurrent requests miss the cache at the exact same millisecond, hammering `Catalog`'s PostgreSQL primary (see [Distributed caching, stampedes, and hot keys](/blog/distributed-caching-stampedes-and-hot-keys)).
2. **Queue saturation at `API Gateway`:** Browsing traffic (product recommendations, review feeds) competes for the same worker pools as high-value checkouts.

Two layered defenses absorb the spike cleanly:
- **Priority load shedding and rate limiting at the edge:** `API Gateway` applies per-client token-bucket limits and sheds low-priority read endpoints (`GET /v1/recommendations`) with `503 Service Unavailable` + `Retry-After` as soon as backend concurrency crosses 80%, reserving capacity for `POST /v1/checkout` (see [Circuit breakers, bulkheads, and load shedding](/blog/circuit-breakers-bulkheads-and-load-shedding)).
- **Singleflight coalescing in `Catalog`:** In-process singleflight merges all 5,000 concurrent cache misses for `SKU-FLASH-1` into one database query, repopulates Redis with a jittered Time to Live (TTL), and returns the shared result to every waiter.

```ts
// BAD: every cache miss hits Postgres independently; 5,000 misses saturate the DB pool
export async function getSku(sku: string): Promise<Sku> {
  const cached = await redis.get(`sku:${sku}`)
  if (cached) return JSON.parse(cached)
  const fresh = await db.query('SELECT * FROM skus WHERE sku = $1', [sku])
  await redis.set(`sku:${sku}`, JSON.stringify(fresh), 'EX', 60)
  return fresh
}

// FIXED: in-flight deduplication (singleflight) + jittered TTL prevents thundering herds
const inFlight = new Map<string, Promise<Sku>>()

export async function getSkuSafe(sku: string): Promise<Sku> {
  const cached = await redis.get(`sku:${sku}`)
  if (cached) return JSON.parse(cached)

  let pending = inFlight.get(sku)
  if (!pending) {
    pending = db.query('SELECT * FROM skus WHERE sku = $1', [sku]).then(async (fresh) => {
      const ttl = 60 + Math.floor(Math.random() * 15) // jittered TTL avoids synchronized expiry
      await redis.set(`sku:${sku}`, JSON.stringify(fresh), 'EX', ttl)
      return fresh
    }).finally(() => inFlight.delete(sku))
    inFlight.set(sku, pending)
  }
  return pending
}
```

## Stress event 2: a Payment provider timeout

At 10:00:12 UTC, while traffic is still at 10×, the external Payment Service Provider (PSP) degrades: response times jump from 120 ms to 8 seconds. Without guardrails, `Order` retries every stalled payment three times, turning 10× load into 40× load and double-charging customers whose original attempt actually succeeded on the PSP side.

Four mechanisms work together to contain the blast radius:
- **Deadline propagation:** `API Gateway` stamps an end-to-end deadline of `2,500 ms` onto the request context. By the time `Order` calls `Payment`, `Catalog` and `Inventory` have spent 400 ms, so `Payment` receives a remaining timeout budget of `2,100 ms`—never a hardcoded 30-second socket timeout.
- **Idempotency key:** `Order` passes `Idempotency-Key: chk_<order_id>` to `Payment` and onward to the PSP, guaranteeing that even if a network timeout hides a successful charge, a safe retry returns the original authorization instead of billing twice (see [Transactional outbox, CDC, and idempotency](/blog/transactional-outbox-cdc-and-idempotency)).
- **Retry budget with jitter:** `Payment` allows at most one retry with decorrelated jitter, capped by a service-wide **10% retry budget** so retries never trigger a [retry storm](/blog/timeouts-retries-jitter-and-retry-storms).
- **Bulkhead and circuit breaker:** Calls to the PSP run inside an isolated concurrency bulkhead. Once timeouts exceed 50% over a 20-call sliding window, the circuit breaker trips open and fails fast in 2 ms, keeping `Order` healthy for non-card payment methods or graceful "try again shortly" responses.

```ts
// BAD: fixed 30s timeout, blind 3x retries, and no idempotency key (causes storms & double charges)
for (let i = 0; i < 3; i++) {
  const res = await fetch(`${pspUrl}/charge`, { method: 'POST', body: JSON.stringify(payload) })
  if (res.ok) return res.json()
}

// FIXED: deadline-propagated, idempotent charge guarded by a circuit breaker and retry budget
export async function authorizeCharge(orderId: string, amountCents: number, deadlineMs: number) {
  const remainingMs = deadlineMs - Date.now()
  if (remainingMs < 300) throw new DeadlineExceededError('insufficient_budget_for_payment')

  return paymentBreaker.execute(async () => {
    const controller = new AbortController()
    const timer = setTimeout(() => controller.abort(), Math.min(remainingMs, 1800))
    try {
      return await fetch(`${pspUrl}/charge`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Idempotency-Key': `chk_${orderId}`,
        },
        body: JSON.stringify({ orderId, amountCents }),
        signal: controller.signal,
      })
    } finally {
      clearTimeout(timer)
    }
  })
}
```

## Stress event 3: an Order node crashes mid-commit

At 10:00:19 UTC, one `Order` Kubernetes node loses power right as it commits `order_id=ord_901` and prepares to publish `order.created` to Apache Kafka. Simultaneously, `Inventory` had already reserved 2 units for `ord_900`, whose payment just failed when the PSP circuit breaker tripped.

Three mechanisms guarantee consistency and full visibility across the crash:
1. **Transactional Outbox + Change Data Capture (CDC):** `Order` never calls `kafka.send()` directly from the HTTP handler. Instead, it writes both the `orders` row and an `outbox` row (carrying the event payload and the W3C `traceparent` header) inside a single PostgreSQL `COMMIT`. If the node dies before `COMMIT`, nothing happened and the client safely retries with its idempotency key; if it dies after `COMMIT`, Debezium reads the PostgreSQL write-ahead log and delivers `order.created` to Kafka with at-least-once guarantees.
2. **Saga compensation:** For `ord_900`, `Payment` emits `payment.failed` via its own outbox. The checkout [Saga](/blog/saga-pattern-and-compensating-actions) consumes that event and publishes `inventory.release` with the unique `reservation_id`. `Inventory` idempotently returns the 2 units to available stock so flash-sale inventory does not leak, and `Notification` emails the customer that their card was not charged.
3. **End-to-end OpenTelemetry trace correlation:** When the [SLO burn-rate alert](/blog/distributed-observability-otel-and-tracing) fires on `Payment` timeouts, the on-call engineer clicks one Prometheus exemplar and opens the complete OTel trace waterfall for `ord_900`: `API Gateway` → `Catalog` (singleflight hit, 4 ms) → `Order` (DB + outbox commit, 18 ms) → `Inventory` (reserve, 22 ms) → `Payment` (circuit open, 2 ms) → Kafka → `Inventory` (compensate release, 15 ms) → `Notification` (sent, 31 ms). Every structured JSON log line across all six pods carries the exact same `trace_id`.

> [!WARNING] Never dual-write to Postgres and Kafka in the request handler
> Calling `await db.commit()` followed by `await kafka.send()` creates an unrecoverable split window: a pod crash or broker hiccup between those two lines leaves a committed order that never ships and never triggers compensation. Always persist the outbox row inside the same database transaction.

## Verifying the full checkout resilience in CI

Every defense in this walkthrough maps to an automated verification gate before production:

| Stress scenario | Automated verification | Where it runs |
| --- | --- | --- |
| 10× flash-sale spike | Component test asserting singleflight issues 1 DB query for 100 concurrent misses + load-shedding priority unit tests | Per-service CI (`Catalog`, `API Gateway`) |
| Payment provider timeout | Testcontainers + Toxiproxy injecting 3 s PSP latency, verifying deadline cutoff, circuit breaker open state, and idempotency key header | `Order` & `Payment` CI ([Testing microservices](/blog/testing-microservices-contracts-and-containers)) |
| Order node crash & Saga rollback | Testcontainers killing relay between DB commit and Kafka publish, verifying outbox replay, idempotent `inventory.release`, and unbroken OTel `trace_id` | `Order` & `Inventory` CI + quarterly [Game Days](/blog/multi-region-failover-and-chaos-drills) |

> [!PRINCIPLE] Core principle
> Resilient microservices are not built from one silver-bullet tool; they emerge when edge load shedding, singleflight caching, deadline-aware circuit breakers, idempotency keys, Transactional Outbox, Saga compensation, and end-to-end OTel tracing reinforce each other under simultaneous failure.
