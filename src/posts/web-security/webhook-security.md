---
title: "Webhook security: verifying signatures, timestamps and idempotency"
date: 2026-12-31
summary: Why public webhook endpoints are prime forgery targets, the raw-body HMAC vs parsed-JSON pitfall, anti-replay timestamp windows, transactional deduplication and out-of-order guards, IETF Idempotency-Key for client writes, and CI verification tests.
series: web-security
order: 304
part: Identity, access and APIs
draft: false
---

**What you'll learn:** why webhook endpoints are intentionally public attack surfaces, how to verify HMAC and RSA signatures safely without falling into the parsed-JSON trap, how timestamp windows stop replay attacks, how to handle duplicate and out-of-order deliveries inside a single database transaction, how to apply the IETF `Idempotency-Key` draft to client writes, and how to test every webhook failure mode in CI.

A webhook is a reverse API call: an external provider (such as Stripe, GitHub, or **AWS SNS (Amazon Web Services Simple Notification Service)**) sends an HTTP `POST` directly to your server when an event occurs — an invoice is paid, a subscription is canceled, or an email bounces. Because external providers do not carry a user's browser session cookie, your webhook route (`POST /v1/webhooks/billing`) is intentionally unauthenticated at the session layer (Threat #7 on the [SaaS threat map](/blog/where-attacks-happen)).

**Who and what is targeted:** your billing state, tenant entitlements, and internal queues. Without strict cryptographic verification and replay protection, an attacker who discovers your webhook URL can:

1. **Forge events:** `curl -X POST https://api.example.com/v1/webhooks/billing -d '{"type":"invoice.paid","tenant_id":"ten_evil"}'` to upgrade their own account to Enterprise for free.
2. **Replay legitimate events:** capture a real signed webhook payload and re-send it 20 times to trigger duplicate account credits or welcome emails.
3. **Exploit out-of-order delivery:** if a network retry causes an older `subscription.active` event to arrive after `subscription.canceled`, a naive handler overwrites the cancellation and grants free access indefinitely.

## Four mandatory checks for every webhook handler

### 1. Origin gate (defence in depth)
Host webhooks on your dedicated API hostname (`api.example.com/v1/webhooks/...`) behind your CDN and WAF, with an edge-injected origin secret header (`x-origin-secret`) so scanners cannot bypass edge rate limits and connect to your origin IP directly (see [Edge security](/blog/edge-security-layer)).

### 2. Cryptographic signature verification on the raw body
For **HMAC (Hash-based Message Authentication Code)** webhooks (Stripe, GitHub, Slack), the provider signs the **exact raw byte sequence** of the HTTP body with a shared secret. The most common production bug is mounting a global `express.json()` middleware first and re-serializing `JSON.stringify(req.body)` to verify the signature:

```ts
// BAD: JSON.parse -> JSON.stringify alters whitespace, key order, and Unicode escapes.
// Verification breaks on valid webhooks, tempting teams to disable signature checks!
app.use(express.json());
app.post('/v1/webhooks/billing', (req, res) => {
  const sig = crypto
    .createHmac('sha256', WEBHOOK_SECRET)
    .update(JSON.stringify(req.body))
    .digest('hex');
  if (sig !== req.headers['x-webhook-signature']) return res.status(401).end(); // also timing-unsafe!
});
```

Always capture the **unparsed raw `Buffer`** on webhook routes, include the signed timestamp in the HMAC input (`${timestamp}.${rawBody}`), and compare digests with `crypto.timingSafeEqual` so attackers cannot recover signature bytes via timing side channels:

```ts
// GOOD: raw Buffer + signed timestamp window + constant-time HMAC comparison
import crypto from 'node:crypto';

const MAX_SKEW_SECONDS = 300; // 5-minute replay tolerance

app.post(
  '/v1/webhooks/billing',
  express.raw({ type: 'application/json', limit: '256kb' }),
  async (req, res) => {
    const header = req.header('x-webhook-signature') ?? '';
    const parts = Object.fromEntries(header.split(',').map((kv) => kv.split('=')));
    const timestamp = Number(parts.t);
    const receivedHex = parts.v1 ?? '';

    // Check 3: Anti-replay timestamp tolerance
    const nowSec = Math.floor(Date.now() / 1000);
    if (!Number.isFinite(timestamp) || Math.abs(nowSec - timestamp) > MAX_SKEW_SECONDS) {
      return res.status(400).json({ error: 'Stale or invalid webhook timestamp' });
    }

    // Check 2: Raw-body HMAC over `${timestamp}.${rawBody}`
    const rawBody = req.body as Buffer;
    const expected = crypto
      .createHmac('sha256', WEBHOOK_SECRET)
      .update(`${timestamp}.`)
      .update(rawBody)
      .digest();
    const received = Buffer.from(receivedHex, 'hex');

    if (received.length !== expected.length || !crypto.timingSafeEqual(expected, received)) {
      return res.status(401).json({ error: 'Invalid webhook signature' });
    }

    await handleVerifiedEvent(JSON.parse(rawBody.toString('utf8')));
    return res.status(200).json({ received: true });
  },
);
```

For **certificate-based webhooks** (such as AWS SNS), verify three things before trusting the payload: (a) `SigningCertURL` uses `https:` and matches an exact allowlisted provider hostname (preventing **SSRF (Server-Side Request Forgery)** — see [Preventing SSRF](/blog/preventing-ssrf)), (b) `TopicArn` matches the exact topic you expect, and (c) the **RSA (Rivest-Shamir-Adleman)** signature validates against the downloaded certificate.

### 3. Timestamp tolerance (anti-replay)
Because the provider signs `${timestamp}.${rawBody}`, an attacker cannot alter the timestamp without invalidating the HMAC. Rejecting timestamps older than 5 minutes (300 seconds) shrinks the replay window dramatically; pairing that with event deduplication closes replay attacks completely.

### 4. Idempotent deduplication and out-of-order guards
Webhook providers guarantee **at-least-once** delivery, not *exactly-once* or strictly ordered delivery. Handle both realities inside the **same PostgreSQL transaction** as your business state mutation:

```sql
-- 1. Deduplicate by (provider, event_id) atomically
INSERT INTO webhook_events (provider, event_id, event_created_at, received_at)
VALUES ($1, $2, $3, now())
ON CONFLICT (provider, event_id) DO NOTHING
RETURNING event_id;

-- 2. Guard against out-of-order overwrites using the provider's event timestamp
UPDATE tenant_subscriptions
SET status = $4, last_event_at = $3
WHERE tenant_id = $5
  AND (last_event_at IS NULL OR last_event_at < $3);
```

If step 1 returns zero rows, you already processed this event — commit and return `200 OK` immediately so the provider stops retrying. If step 2 updates zero rows because a newer event already landed, you safely preserve the newer state instead of rolling back a cancellation.

## Respond fast, process asynchronously, reconcile periodically

Most webhook providers time out after 5–30 seconds and treat timeouts as failures, triggering exponential retries. Keep the synchronous handler minimal: verify the signature, insert the event row (and enqueue a background job if heavy work like PDF generation or email dispatch is needed), and return `200 OK` quickly.

Because webhooks can still be dropped during prolonged outages or misconfigured secrets, pair webhooks with a **scheduled reconciliation job** (for example, hourly) that queries the provider's API for recently updated subscriptions and invoices. Webhooks give you real-time updates; reconciliation guarantees eventual consistency.

## Generalizing retry safety with `Idempotency-Key`

The exact same deduplication pattern protects client-triggered writes such as `POST /v1/projects` or `POST /v1/invoices` when a mobile network drops after your server commits but before the client receives `201 Created`. Following the **IETF `Idempotency-Key` HTTP Header Field draft**:

- Accept a client-generated UUID in `Idempotency-Key` and persist `(tenant_id, idempotency_key, request_hash, status, response_body)` for 24 hours.
- **Exact retry (same key + same payload hash):** return the stored original response without creating a second project or invoice.
- **Payload mismatch (same key + different payload hash):** return `422 Unprocessable Entity` so buggy clients cannot silently reuse keys across different requests.
- **Concurrent in-flight duplicate:** return `409 Conflict` while the first request is still executing.

## Verifying webhook security in CI

Add four automated end-to-end tests in CI against your real webhook endpoint:

1. **Tampered body:** sign a payload, flip one byte in the body, and assert `401 Unauthorized` with zero database mutations.
2. **Replay window:** sign a payload with a timestamp 10 minutes in the past and assert `400` rejection.
3. **Duplicate delivery:** send the same valid signed `invoice.paid` event twice; assert both return `200 OK` while the tenant's credit balance increases **once**.
4. **Out-of-order delivery:** deliver `subscription.canceled` (`t = 200`), then deliver an older `subscription.active` (`t = 100`); assert the tenant's subscription remains `canceled`.

> [!PRINCIPLE] Core principle
> Never trust a webhook payload because its JSON looks valid. Verify the cryptographic signature over raw bytes in constant time, enforce a short timestamp window, deduplicate and guard event ordering inside a single database transaction, and reconcile periodically against the provider's API.
