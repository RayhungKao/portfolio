---
title: "Timeouts, retries, jitter, and retry storms"
date: 2027-01-01
summary: "How unbounded waits and naive retries turn a minor slowdown into a cascading outage, and how layered timeouts, deadline propagation, full jitter, and retry budgets keep a microservice graph stable."
series: microservices
order: 401
part: Resilience under traffic and failure
draft: false
---

**What you'll learn:** how connect, read, and total timeouts differ, why end-to-end deadline propagation stops wasted work, how exponential backoff with full jitter breaks synchronized retry waves, why retries multiply exponentially across service hops, and how retry budgets and idempotency rules prevent retry storms.

A slow dependency is often worse than a crashed one. When a downstream service returns `503 Service Unavailable` in 2 ms, the caller frees its socket immediately. When it stalls for 45 seconds under garbage-collection pressure or a locked table, every caller pins sockets, buffers, and worker threads while waiting. Add naive automatic retries, and a 10-second hiccup becomes a self-inflicted denial-of-service attack.

Resilience starts on the client side of every hop, governed by two controls: how long the caller waits, and how aggressively it retries.

![Microservices resilience pipeline](diagram:microservices-resilience-flow)

## Three timeouts, not one

Many Hypertext Transfer Protocol (HTTP) and Remote Procedure Call (RPC) clients default to no timeout, or expose one vague `timeout` knob covering only a single phase. Production clients separate three budgets:

| Timeout | What it bounds | What happens when missing |
| --- | --- | --- |
| Connect timeout | Transmission Control Protocol (TCP) handshake and Transport Layer Security (TLS) negotiation | Black-holed IPs hang for the OS SYN retransmit window (often 60–127 s). |
| Read (idle) timeout | Max gap between consecutive bytes or headers from the peer | A server that stalls mid-body pins the worker indefinitely. |
| Total (attempt) timeout | End-to-end wall-clock budget for the attempt, including redirects and streaming | A peer trickling 1 byte/second bypasses read timeout and holds the slot forever. |

Compare a fragile call with one that bounds the attempt and respects a caller-supplied cancellation signal:

```ts
// Bad: no timeout, no cancellation, and a blind retry loop.
async function fetchInventoryBad(sku: string): Promise<Response> {
  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      const res = await fetch(`https://inventory.internal/v1/items/${sku}`)
      if (res.ok) return res
    } catch {
      // Immediate retry slams a struggling service.
    }
  }
  throw new Error('inventory lookup failed')
}

// Fixed: per-attempt total timeout composed with an incoming deadline.
async function fetchInventory(sku: string, requestSignal: AbortSignal): Promise<Response> {
  const signal = AbortSignal.any([requestSignal, AbortSignal.timeout(400)])
  const res = await fetch(`https://inventory.internal/v1/items/${sku}`, {
    method: 'GET',
    signal,
  })
  if (!res.ok) throw new Error(`inventory returned HTTP ${res.status}`)
  return res
}
```

In Node.js `fetch` (Undici), set `connectTimeout`, `headersTimeout`, and `bodyTimeout` on a shared `Agent` dispatcher, and combine `AbortSignal.timeout` with the incoming request's `AbortSignal` so an attempt never outlives its parent.

## End-to-end deadline propagation

Per-hop timeouts protect individual links, not the whole call graph. If an API gateway has a 1,000 ms Service Level Objective (SLO), Service A spends 600 ms calling Service B, and Service B calls Service C with a hardcoded 800 ms timeout, Service C can finish in 500 ms after the gateway has already returned a timeout to the user—wasting Central Processing Unit (CPU) and database locks on zombie work.

**Deadline propagation** passes the remaining budget across every hop:

- **gRPC** carries this natively via the `grpc-timeout` header (for example, `400m`). Each hop parses the remaining budget into context and forwards a reduced deadline downstream.
- **HTTP** services propagate a remaining-budget header or `X-Request-Deadline` and compute `remainingMs = Math.min(localCapMs, deadlineEpochMs - Date.now())` before calling downstream.

If `remainingMs` falls below a viable floor (say, 20 ms), fail immediately with `504 Gateway Timeout` or gRPC `DEADLINE_EXCEEDED`.

> [!WARNING] Avoid clock-skew bugs in HTTP deadlines
> Absolute timestamps assume synchronized clocks: 200 ms of host drift makes a 300 ms deadline look expired on arrival. Prefer transmitting **remaining duration** (like `grpc-timeout`) and subtracting local processing time per hop, or tightly bound Network Time Protocol (NTP) skew. See [Distributed locks, fencing, and clocks](/blog/distributed-locks-fencing-and-clocks) for why wall clocks cannot be trusted across nodes.

## Exponential backoff with full jitter

When a peer restarts or drops packets, hundreds of clients fail in the same 100 ms window. Fixed delays—or deterministic exponential backoff (`100 ms`, `200 ms`, `400 ms`)—wake every client together in synchronized **thundering herd** waves that knock the recovering service back down.

Adding randomness (**jitter**) spreads retries smoothly. The standard default is **full jitter**: sleep a uniform random duration between `0` and the capped exponential ceiling.

```ts
// Exponential backoff with full jitter: delay in [0, min(capMs, baseMs * 2^attempt)]
function fullJitterDelayMs(attempt: number, baseMs = 50, capMs = 2_000): number {
  const ceiling = Math.min(capMs, baseMs * 2 ** attempt)
  return Math.floor(Math.random() * ceiling)
}
```

Always check the remaining deadline before sleeping; never sleep 800 ms when only 250 ms remain.

## Retry amplification and the 3^N storm

Retrying at every layer of a call chain multiplies load exponentially. If every service makes 1 initial attempt plus 2 retries (3 total), a degraded leaf returning `503` triggers a multiplicative explosion:

| Call depth | Service chain | Max requests hitting the leaf per user request |
| --- | --- | --- |
| Depth 1 | Edge → Checkout | 3 |
| Depth 2 | Edge → Checkout → Pricing | 9 |
| Depth 3 | Edge → Checkout → Pricing → Inventory | 27 |
| Depth 4 | Edge → Checkout → Pricing → Inventory → Database proxy | 81 |

At depth 4, 500 user checkouts/sec become **40,500 requests/sec** at the overloaded leaf—an 81x **retry storm**. Even after the root cause clears, the retry backlog can hold the system in **metastable failure** until traffic is shed manually.

Two rules stop retry amplification:

1. **Retry at one layer only.** Retry either at the leaf's direct caller or at the top-level client—never at every intermediate hop. After exhausting local retries, attach an overload marker (such as Envoy's `x-envoy-overloaded`) so upstream hops do not amplify it further.
2. **Enforce a retry budget.** Cap retries as a fraction of total outgoing traffic (typically **10%–20%** over a sliding 10-second window, plus a small minimum like 10 retries/sec for low-volume services). Healthy blips recover; genuine outages empty the budget and halt amplification.

## Only retry idempotent operations

Blind retries also corrupt state. If `POST /v1/payments/charge` times out, the caller cannot tell whether the request dropped before arrival or succeeded before the response was lost.

- **Safe by default:** `GET`, `HEAD`, `OPTIONS`, and strictly idempotent `PUT`/`DELETE`.
- **Safe only with an idempotency key:** state-creating `POST` calls (charging cards, creating orders) where the server stores `Idempotency-Key` and replays the original result. See [Transactional outbox, CDC, and idempotency](/blog/transactional-outbox-cdc-and-idempotency).
- **Never retry:** `400`, `401`, `403`, `404`, or `422`. Retry only transport errors, timeouts, `429 Too Many Requests` (honoring `Retry-After`), and `502`/`503`/`504`.

## Operational trade-offs

| Choice | What you gain | What you pay |
| --- | --- | --- |
| Tight per-attempt timeouts (200–500 ms) | Fast failure detection and bounded worker saturation | Higher false-timeout rate during legitimate P99 spikes |
| Full jitter over deterministic backoff | Lowest peak contention during recovery waves | Slightly wider variance in individual request latency |
| Retry budgets (10–20% cap) | Hard upper bound on retry amplification under outage | Some transient failures go unretried during partial degradation |
| Single-layer retries | Eliminates `3^N` multiplicative storms | Requires explicit team ownership of which hop retries |

When timeouts and retry budgets are not enough, fail fast locally with circuit breakers, bulkheads, and load shedding—covered in [Circuit breakers, bulkheads, and load shedding](/blog/circuit-breakers-bulkheads-and-load-shedding).

## Verifying timeouts and retries in CI

Catch timeout and retry regressions in Continuous Integration (CI) before production packet loss exposes them:

1. **Lint against unbounded clients:** Forbid raw `fetch`, `axios`, or `http.Client{}` calls lacking explicit connect, read, and total timeouts.
2. **Test deadline exhaustion:** Run a local stub server that sleeps past the timeout, assert the client aborts within budget, and verify zero leaked sockets.
3. **Assert retry classification and budgets:** Verify `400` is never retried, `503` backs off with jitter inside the remaining deadline, and 100 consecutive `503`s stop retrying once the 10–20% budget empties.
4. **Verify idempotency-key reuse:** Assert every retry of a mutating `POST` reuses the exact same `Idempotency-Key` rather than minting a new Universally Unique Identifier (UUID).

> [!PRINCIPLE] Core principle
> Every network call needs an explicit time budget, and every retry needs randomness, a strict cap, and idempotency. Without deadline propagation and retry budgets, automated retries turn brief slowdowns into self-inflicted outages.
