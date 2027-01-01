---
title: "Circuit breakers, bulkheads, and load shedding"
date: 2027-01-01
summary: "How circuit breakers, resource bulkheads, adaptive concurrency limits, and priority-based load shedding isolate failures and keep a service responsive when dependencies degrade or traffic spikes."
series: microservices
order: 402
part: Resilience under traffic and failure
draft: false
---

**What you'll learn:** how the Closed, Open, and Half-Open circuit breaker states enable fail-fast fallbacks, how bulkheads isolate pools against noisy neighbors, how Little's Law and adaptive concurrency algorithms replace guesswork static limits, and how priority-based load shedding and backpressure keep core traffic alive under overload.

Timeouts and retry budgets bound how long a single call can linger, as covered in [Timeouts, retries, jitter, and retry storms](/blog/timeouts-retries-jitter-and-retry-storms). Even with a crisp 300 ms timeout, however, sending 2,000 requests per second to a dead dependency still wastes 600 concurrent worker slots waiting for guaranteed failures. Worse, one degraded downstream endpoint can drain a shared connection pool and take down unrelated, healthy features running in the same process.

To prevent local degradation from turning into a fleet-wide collapse, resilient services combine client-side failure isolation (circuit breakers and bulkheads) with server-side admission control (adaptive concurrency limits, load shedding, and backpressure).

![Microservices resilience pipeline](diagram:microservices-resilience-flow)

## Circuit breakers and fail-fast fallbacks

A **circuit breaker** wraps outbound calls to a dependency and monitors recent failure rates or slow-call percentages over a sliding window. Instead of waiting for every request to time out when a dependency is broken, the breaker trips and fails immediately in microseconds—giving the struggling peer breathing room to recover.

| State | Traffic behavior | Transition condition |
| --- | --- | --- |
| Closed | All requests pass through normally while failures and slow calls are recorded. | Trips to **Open** when error rate or slow-call rate exceeds threshold (for example, ≥50% over at least 20 calls in 10 seconds). |
| Open | Requests fail fast locally with a breaker error or return a fallback; no network calls are made. | Moves to **Half-Open** after a cooldown window (for example, 15–30 seconds). |
| Half-Open | Allows a small probe quota (for example, 3–5 concurrent requests) through to test recovery. | Returns to **Closed** if probes succeed; trips back to **Open** on the first probe failure. |

Compare a service that blindly hammers a failing recommendation engine with one that trips fast and serves a degraded fallback:

```ts
// Bad: every storefront page load waits 300 ms for a dead recommendations service.
async function getProductPageBad(productId: string) {
  const [product, recs] = await Promise.all([
    catalogClient.getProduct(productId),
    recsClient.getRecommendations(productId), // Fails after 300 ms, breaking the whole page
  ])
  return { product, recommendations: recs }
}

// Fixed: circuit breaker wraps the optional dependency and degrades gracefully.
async function getProductPage(productId: string) {
  const product = await catalogClient.getProduct(productId)
  let recommendations: Recommendation[] = []

  if (recsBreaker.allowRequest()) {
    try {
      recommendations = await recsClient.getRecommendations(productId)
      recsBreaker.recordSuccess()
    } catch (err) {
      if (isDependencyFailure(err)) recsBreaker.recordFailure()
      recommendations = await fallbackCache.getPopularItems(product.category)
    }
  } else {
    // Open state: fail fast in microseconds and serve cached fallback.
    recommendations = await fallbackCache.getPopularItems(product.category)
  }

  return { product, recommendations }
}
```

> [!WARNING] Never trip a circuit breaker on client 4xx errors
> Count only transport failures, timeouts, and `5xx` server errors as dependency failures. If a caller sends malformed input that triggers `400 Bad Request` or `404 Not Found` and your breaker counts those as failures, a single buggy client can open the circuit for every healthy user on the platform.

Fallbacks also need operational discipline. If a fallback reads from a shared cache, make sure the cache itself is protected against stampedes (see [Distributed caching, stampedes, and hot keys](/blog/distributed-caching-stampedes-and-hot-keys)). If a dependency is strictly required—such as fraud validation before capturing funds—failing fast with a clear error is far safer than returning a fabricated success.

## Bulkheads stop noisy-neighbor collapse

A ship's hull is divided into watertight compartments called **bulkheads** so a puncture in one section does not sink the entire vessel. In microservices, a bulkhead partitions finite resources—thread pools, Hypertext Transfer Protocol (HTTP) connection pools, database connections, or worker queues—so that one slow dependency or heavy tenant cannot starve the rest of the service.

Consider a storefront Backend for Frontend (BFF) service with a single shared pool of 100 outbound HTTP sockets. The checkout API takes 40 ms, while an analytics export endpoint suddenly stalls to 5 seconds. Within half a second, slow analytics calls occupy all 100 sockets. Even though the checkout service is completely healthy, checkout requests queue behind analytics and time out.

Isolating pools by criticality and dependency fixes the blast radius:

- **Per-dependency connection and semaphore bulkheads:** Give `checkout` its own pool of 60 sockets and `recommendations` a strict cap of 15 concurrent in-flight requests (`maxInFlight = 15`). When recommendations stall, the 16th request is rejected immediately while checkout keeps all 60 sockets free.
- **Per-tenant or workload bulkheads:** Separate interactive user traffic from background batch imports into distinct worker deployments or queues so a single enterprise customer running a massive CSV upload cannot degrade latency for other tenants.

## Adaptive concurrency limits

Static concurrency limits (`maxConcurrent = 100`) are notoriously brittle. Set the limit too high and the server swaps memory or thrashes Central Processing Unit (CPU) queues before rejecting a single request. Set it too low and you reject healthy traffic after scaling up to larger instances.

**Little's Law** explains why concurrency and latency are locked together:

$$L = \lambda \times W$$

Here, $L$ is the average number of concurrent in-flight requests, $\lambda$ is the arrival throughput (requests per second), and $W$ is the average response time. Once a service hits saturation, throughput $\lambda$ flattens while latency $W$ climbs—which means in-flight concurrency $L$ skyrockets unless the server caps it.

**Adaptive concurrency limits** dynamically adjust the concurrency ceiling by watching observed latency rather than relying on a fixed number:

- **Additive Increase Multiplicative Decrease (AIMD):** Inspired by Transmission Control Protocol (TCP) congestion control, AIMD increases the concurrency limit slowly (for example, `+1` per window) when latency stays below a target threshold and no requests are dropped, and cuts the limit sharply (for example, `× 0.9` or `× 0.8`) as soon as latency exceeds the threshold or timeouts occur.
- **Vegas / Gradient algorithms:** Track the ratio between baseline no-load Round-Trip Time (RTT) (`minRTT`) and current RTT. As soon as queuing delay causes current RTT to drift above `minRTT`, the limit shrinks proactively—before timeouts even start firing.

## Priority-based load shedding and backpressure

When incoming demand exceeds a service's adaptive concurrency limit, the server faces a choice: accept everything into an unbounded queue until Out-Of-Memory (OOM) kills the container, or shed excess load immediately.

Healthy services apply **backpressure** by bounding every internal queue and rejecting overflow at the edge with `503 Service Unavailable` (or `429 Too Many Requests` for per-tenant quotas) plus a `Retry-After` header:

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 2
X-Load-Shed-Reason: concurrency-limit-exceeded
Content-Type: application/json

{"error":"service_overloaded","retry_after_seconds":2}
```

Not all traffic is equally valuable during an incident. **Priority-based load shedding** assigns each request a priority class at the API gateway or service ingress (for example, `P0` for checkout and authentication, `P1` for product browsing, `P2` for analytics and background sync). When concurrency reaches 70% of the limit, the service sheds `P2`; at 85%, it sheds `P1`; `P0` keeps running smoothly until the true hardware ceiling is hit.

Combined with **Last-In, First-Out (LIFO)** queuing (controlled delay / CoDel) for short bounded queues, the server serves fresh requests whose callers are still waiting rather than old requests whose clients already timed out.

## Operational trade-offs

| Mechanism | Primary protection | Main trade-off / failure mode |
| --- | --- | --- |
| Circuit breaker | Stops hammering a broken dependency | Misconfigured thresholds can flap Open/Closed or trip on `4xx` client bugs. |
| Bulkhead isolation | Contains noisy neighbors and slow peers | Static pool partitioning reduces peak utilization when one pool sits idle. |
| Adaptive concurrency (AIMD / Vegas) | Self-tunes saturation limits across hardware changes | Sensitive to sudden garbage-collection pauses or legitimate heavy-query mixes that skew `minRTT`. |
| Priority load shedding | Preserves revenue-critical paths under extreme spikes | Requires accurate priority classification; if every team marks its endpoint `P0`, shedding fails. |

Once a service can protect itself under load, the next challenge is routing traffic only to healthy instances and draining them cleanly during restarts, covered in [Service discovery, load balancing, and probes](/blog/service-discovery-load-balancing-and-probes).

## Verifying resilience controls in CI

Fault-isolation logic is easy to wire incorrectly and invisible during happy-path integration tests. Validate every guard in Continuous Integration (CI):

1. **Circuit breaker state-machine tests:** Drive a stub dependency through 20 consecutive `503` responses, assert the breaker transitions `Closed → Open`, verify the next call returns the fallback without touching the network, advance a fake clock past the cooldown, and verify `Half-Open` probes close the breaker on success and reopen it on failure. Also assert that 50 consecutive `400` responses keep the breaker `Closed`.
2. **Bulkhead isolation test:** Hold all slots in the `recommendations` bulkhead open with a blocking stub, then fire concurrent requests to `checkout` and assert checkout maintains its latency Service Level Objective (SLO) with zero rejections.
3. **Load-shedding and priority tests:** Configure a low concurrency cap (for example, `maxInFlight = 4`) in an integration test, saturate the service with slow `P2` requests, and assert that `P2` receives `503` with a `Retry-After` header while `P0` requests still succeed.

> [!PRINCIPLE] Core principle
> Survival under overload requires saying no fast. Circuit breakers stop calling broken dependencies, bulkheads keep one slow path from draining shared pools, and adaptive priority load shedding sacrifices low-value work so critical traffic stays fast.
