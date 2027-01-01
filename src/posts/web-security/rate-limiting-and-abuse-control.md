---
title: "Rate limiting and abuse control: protecting compute without locking out users"
date: 2026-12-31
summary: Where to enforce rate limits along the request path, fixed window vs sliding window vs token bucket trade-offs, atomic Redis counters, preventing retry storms, CAP fail-open vs fail-closed decisions, and CI verification tests.
series: web-security
order: 303
part: Identity, access and APIs
draft: false
---

**What you'll learn:** how unrestricted endpoints turn into availability outages and surprise cloud bills, how to stack edge and application rate limits, the four keying dimensions that stop abuse without punishing innocent users, token bucket vs sliding window algorithms with atomic Redis code, how to prevent retry storms, and how the CAP theorem guides fail-open vs fail-closed decisions when Redis goes down.

**Unrestricted Resource Consumption** is `#4` on the **OWASP API Security Top 10 (API4:2023)** and Threat #3 on the [SaaS threat map](/blog/where-attacks-happen). Its target is **your compute, third-party quotas, and availability**. Every expensive or abusable endpoint — sending sign-in emails, checking passwords, exporting large PDFs, calling **LLM (Large Language Model)** APIs, or fetching external URLs — needs an explicit rate limit.

Without layered limits, three everyday attacks hit immediately:

- **Credential stuffing & OTP brute-force:** bots try thousands of leaked email/password pairs or 6-digit **OTP (One-Time Password)** codes against `/auth/login` and `/auth/verify`.
- **Distributed email/SMS bombing:** a botnet rotating across 500 IPs calls `POST /auth/magic-link` for the same victim's email address, draining your transactional email quota and getting your domain flagged as spam.
- **Compute & bill exhaustion:** a buggy customer script or malicious loop triggers `POST /v1/projects/:id/export` 100 times per second, saturating worker CPUs and starving every other tenant.

## Two layers: edge vs application

Rate limiting belongs at two distinct points along the request path (see [Edge security](/blog/edge-security-layer)):

| Layer | Where it runs | Best for | Limitation |
| --- | --- | --- | --- |
| **Edge rate limit** | **CDN (Content Delivery Network)** / **WAF (Web Application Firewall)** / API Gateway | Dropping raw IP floods, `/auth/*` bursts, and scrapers before packets ever reach your origin | Sees IP and path only; cannot inspect authenticated `tenant_id` or JSON body email targets |
| **Application rate limit** | API server + Redis | Per-`tenant_id`, per-`key_id`, and per-email quotas; cost-weighted limits on heavy jobs | Request already hit your origin and paid **TLS (Transport Layer Security)** + parsing overhead |

Stack both. The edge absorbs cheap volume floods at the network perimeter; the application enforces business-aware fairness once identity and payload are known. Never trust a client-supplied `X-Forwarded-For` header directly — read the real client IP only from a trusted edge header (such as `CF-Connecting-IP`) verified behind an origin gate.

## Key your limits on what is actually being abused

A single global IP limit either fails to stop distributed bots or blocks an entire 200-person office sharing one corporate **NAT (Network Address Translation)** IP. Partition limits across four independent keys:

1. **Per IP** on unauthenticated routes (`/auth/login`, `/auth/magic-link`, public previews).
2. **Per target identifier (email/phone)** on outbound messages (for example, 5 sign-in emails per address per hour) so 500 bot IPs still cannot bomb one victim's inbox.
3. **Per `tenant_id` and per `key_id`** on authenticated API writes and background jobs, so one runaway integration is throttled without freezing the tenant's interactive web UI.
4. **Hard global daily cap** on metered third-party dependencies (email, SMS, LLM tokens) with automated alerts at 70–80% of budget to cap worst-case financial damage.

## Algorithms: fixed window vs sliding window vs token bucket

Choosing the right algorithm matters under bursty traffic:

- **Fixed window** (for example, `100 req / minute` keyed on `floor(now / 60)`): simplest to implement, but vulnerable to a **2× boundary burst** — an attacker sends 100 requests at `00:59` and another 100 at `01:00`, pushing 200 requests through in two seconds.
- **Sliding window (log or counter):** eliminates the boundary spike by weighting the previous window proportionally to elapsed time (`prev_count * (1 - elapsed_ratio) + curr_count`), offering smooth, accurate enforcement with only two Redis keys.
- **Token bucket:** refills tokens at a steady rate up to a `burst` capacity. Ideal for SaaS APIs because legitimate clients can send short interactive bursts (loading a dashboard of 15 parallel requests) while sustained throughput stays strictly bounded.

### Bad vs fixed: race-free Redis counters

A common bug is reading a Redis counter and incrementing it in two separate round trips. Under 50 concurrent requests, every request reads `count = 9` before anyone writes `10`, letting all 50 bypass a limit of 10:

```ts
// BAD: non-atomic GET then INCR creates a race condition under concurrency
const current = Number((await redis.get(key)) ?? 0);
if (current >= limit) return { allowed: false };
await redis.incr(key);
```

Run the check and update atomically inside Redis using a single **Lua script** (Redis executes each Lua script sequentially without interleaving):

```ts
// GOOD: atomic token-bucket / fixed-window check in one Redis round trip
const LUA_RATE_LIMIT = `
  local current = redis.call('INCR', KEYS[1])
  if current == 1 then
    redis.call('PEXPIRE', KEYS[1], ARGV[1])
  end
  local ttl = redis.call('PTTL', KEYS[1])
  return { current, ttl }
`;

export async function checkRateLimit(key: string, limit: number, windowMs: number) {
  const [count, ttlMs] = (await redis.eval(
    LUA_RATE_LIMIT,
    1,
    key,
    String(windowMs),
  )) as [number, number];
  const retryAfterSec = Math.max(1, Math.ceil(ttlMs / 1000));
  return { allowed: count <= limit, remaining: Math.max(0, limit - count), retryAfterSec };
}
```

## HTTP `429`, `Retry-After`, and stopping retry storms

When a caller hits a limit, return **`429 Too Many Requests`** with a numeric `Retry-After` header (and optional IETF `RateLimit-Limit` / `RateLimit-Remaining` / `RateLimit-Reset` headers):

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42
Content-Type: application/json

{"error": "rate_limit_exceeded", "retry_after_seconds": 42}
```

Returning `500` or omitting `Retry-After` triggers **retry storms**: well-meaning SDKs and background workers treat the error as transient and retry immediately in a tight loop, multiplying traffic by 10× and turning a minor spike into a self-inflicted outage. Pair clear `Retry-After` responses with **exponential backoff plus random jitter** in your own SDKs and webhooks so synchronized clients spread out instead of hammering your API at the exact same second.

## Operational trade-off: CAP theorem — fail open vs fail closed

Under the **CAP theorem (Consistency, Availability, Partition tolerance)**, when a network partition or failover temporarily disconnects your API from Redis, you cannot have both strict global consistency and 100% availability for the rate-limit check. You must choose per endpoint:

- **Fail open (choose Availability — default for general API routes):** if Redis times out (use a tight 50–100 ms timeout so requests never hang), allow the request through, increment a metric, and fire a high-priority alert. A brief Redis restart must never take down your entire SaaS for paying customers — especially while edge rate limits still guard the perimeter.
- **Fail closed (choose Consistency — reserved for high-risk gates):** reject with `503 Service Unavailable` when proceeding could cause irreversible loss. Use fail-closed strictly for OTP/password brute-force gates, hard financial spend caps (e.g., expensive LLM/SMS dispatch), and credential revocation checks.

## Separate disposable counters from durable billing quotas

Keep rate-limit counters in Redis with short **TTLs (Time to Live)** — losing them during a failover is harmless. Store **billing usage and monthly plan quotas** as durable rows in PostgreSQL so a cache restart never wipes out customer usage history or breaks invoicing.

## Verifying rate limits and failure modes in CI

Add two targeted end-to-end tests to CI:

1. **Limit and header check:** fire `N + 1` requests to a test-configured rate-limited endpoint (`POST /v1/projects`), assert the first `N` succeed and request `N + 1` returns `429` with a positive integer `Retry-After` header.
2. **Redis fault-injection check:** point a test worker at an unreachable Redis port and assert that a general read route **fails open** (`200 OK` + warning log emitted) while an OTP verification route **fails closed** (`503 Service Unavailable`).

> [!PRINCIPLE] Core principle
> Absorb raw floods at the edge, throttle fairly by IP, target identifier, and `tenant_id` using atomic Redis counters, guide clients away from retry storms with `429` and `Retry-After`, and make explicit per-endpoint CAP choices between fail-open availability and fail-closed protection.
