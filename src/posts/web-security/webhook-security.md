---
title: "Webhook security: verifying signatures, timestamps and idempotency"
date: 2026-12-31
summary: How to protect public webhook endpoints from forged events, replay attacks, out-of-order deliveries, and duplicate processing.
series: web-security
order: 304
part: Identity, access and APIs
draft: false
---

**What you'll learn:** why webhook endpoints are public unauthenticated attack targets, how to verify HMAC or RSA signatures safely over raw bytes, how to stop replay and duplicate events, and why webhooks belong on a dedicated API path.

A webhook is a reverse API call: a provider like Stripe or AWS SNS sends an HTTP `POST` straight to your server when something happens (a payment succeeds, an email bounces). Because external providers do not carry your user's browser cookie, **anyone on the internet who discovers the URL can send fake requests to it**.

## Four checks every webhook handler must run

1. **Origin gate (optional defence in depth):** route webhooks to your dedicated API host (`api.example.com/v1/webhooks/...`) behind your CDN with an edge-injected origin secret header (`x-origin-secret`) so scanners cannot bypass the WAF and hit the server directly.
2. **Cryptographic signature verification on the raw body:**
   - For **HMAC webhooks** (Stripe, GitHub): compute the HMAC over the **exact raw request bytes** (before JSON parsing alters whitespace), and compare with a constant-time function (`crypto.timingSafeEqual`) to avoid timing attacks.
   - For **certificate-based webhooks** (AWS SNS): validate that `SigningCertURL` belongs strictly to the provider's official HTTPS host, confirm the exact `TopicArn`, and verify the RSA signature.
3. **Timestamp tolerance (anti-replay):** reject signatures older than a short window (commonly 5 minutes) so a captured legitimate request cannot be replayed days later.
4. **Idempotent processing (deduplication):** providers deliver events *at least once* and sometimes *out of order*. Store each processed `event_id` in a table with a `UNIQUE` constraint inside the same database transaction as your state change:

```sql
INSERT INTO webhook_events (provider, event_id, received_at)
VALUES ($1, $2, now())
ON CONFLICT (provider, event_id) DO NOTHING
RETURNING event_id;
```

If nothing is returned, you already processed this event — reply `200 OK` immediately without repeating the side effect.

## Respond fast, reconcile periodically

Verify the signature, record the event durably, and reply `2xx` quickly (do heavy work in a background worker). Because webhooks can still be dropped during an outage, run a scheduled reconciliation job that pulls recent state from the provider's API so your local database stays the reliable source of truth without slowing down normal requests.

## Generalizing retry safety with `Idempotency-Key`

The same idea protects client-triggered writes like `POST /v1/brands` or `POST /v1/orders`. Accepting an `Idempotency-Key` header (stored per account for 24 hours with a request body hash) lets clients retry after a dropped connection without creating duplicates — returning the original response on an exact match, `422` if the key is reused with a different body, and `409` while the first request is still running.

> [!PRINCIPLE] Core principle
> Never trust a webhook payload because it looks valid. Verify the cryptographic signature on raw bytes, enforce a timestamp window, deduplicate by event ID in a transaction, and handle out-of-order deliveries cleanly.
