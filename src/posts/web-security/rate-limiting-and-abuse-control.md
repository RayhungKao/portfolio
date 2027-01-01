---
title: "Rate limiting and abuse control: protecting compute without locking out users"
date: 2026-12-31
summary: Where to enforce rate limits along the request path, how to key limits fairly, and why a rate-limit outage should usually fail open.
series: web-security
order: 303
part: Identity, access and APIs
draft: false
---

**What you'll learn:** the difference between edge rate limiting and application rate limiting, the four keys you need to throttle separately, and why Redis holds only disposable counters that fail open when unavailable.

Every expensive or abusable endpoint — sending sign-in emails, hashing uploads, fetching external URLs, building asset packs — needs a limit. Without one, a single loop can exhaust CPU, drain your email quota, or run up a surprise cloud bill.

## Two layers: edge vs application

| Layer | Where it runs | Best for | Limitation |
| --- | --- | --- | --- |
| **Edge rate limit** | Cloudflare / API Gateway | Stopping IP floods, brute-force `/auth/*` bursts, and scraping before packets hit your host | Knows IP and path, not the authenticated `account_id` or email target |
| **App rate limit** | API + Redis | Per-account quotas, per-email caps (e.g. 5 sign-in codes/hour), expensive job caps | Request already reached your API and consumed TLS/parse overhead |

Stack both. The edge stops raw volume cheaply; the API enforces business-aware fairness.

## Key your limits on what is being abused

One global limit either fails to stop abuse or blocks innocent offices sharing a NAT IP:

- **Per IP** on unauthenticated endpoints (`/auth/*`, public URL checks).
- **Per email address** on outbound sign-in codes so an attacker cannot spam one victim's inbox from 50 IPs.
- **Per account** on authenticated writes and expensive background jobs.
- **Per day / hard global cap** on metered third-party dependencies (like email sending) with an alert at 70–80% usage.

## Always return `429` with clear retry guidance

Return HTTP `429 Too Many Requests` with a `Retry-After` header so well-behaved clients back off instead of retrying immediately in a tight loop.

## Fail open vs fail closed

When Redis goes down, you must decide what your API does:

- **Fail open (recommended for most rate-limit counters):** allow requests through and emit a high-priority warning alert. A transient Redis restart should not take down your entire site for legitimate users — especially when edge rate limits still guard the front door.
- **Fail closed:** appropriate only for high-value hard caps (for example strict spend limits or security revocation checks where proceeding could cause irreversible loss).

## Separate rate limits from durable usage records

Rate-limit counters live in Redis with short TTLs; losing them is harmless. **Billing and quota records** belong in PostgreSQL as durable rows so a cache flush never wipes out usage history.

> [!PRINCIPLE] Core principle
> Stop raw floods at the edge, throttle fairly by IP/email/account in the API, and keep disposable Redis counters separate from durable database quotas so a cache blip does not cause an outage.
