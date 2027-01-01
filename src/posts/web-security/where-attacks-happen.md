---
title: "Where attacks happen: trust boundaries and threat map across a web stack"
date: 2026-12-31
summary: Abstracting a modern web app into its core services and data flows, mapping every major attack class (XSS, CSRF, IDOR, SQLi, SSRF, malicious uploads, forged webhooks) to the exact hop it targets, and explaining what each threat actually does in plain language.
series: web-security
order: 101
part: The map
draft: false
---

**What you'll learn:** how to abstract any modern web application into six core services and five trust boundaries, **where** each major web attack strikes on that architecture map, **what** each threat (XSS, CSRF, Origin Bypass, IDOR, SQL injection, SSRF, malicious uploads, and forged webhooks) actually does in plain language, and the pre-PR habit that catches boundary bugs before they ship.

Security bugs rarely start with broken cryptography. Nobody cracks AES-256 or SHA-256 to break into a normal web app. Most breaches happen because one component **trusted data that crossed a line from a less-trusted component** without verifying whether that data was authentic, well-formed, or authorized.

That line is a **trust boundary**. Before naming any defence tool or HTTP header, it helps to step back to system design and draw the whole architecture first.

## Start from system design: five hops, five boundaries

Abstract away framework names and almost every production web application looks like the same six-component data flow: a **Browser** talks through an **Edge / CDN** to a **Web app (BFF)**, which calls an **API** backed by **DB & Object Storage**, an **Async Worker** for heavy jobs, and **External services** (outbound URLs, email, billing, webhooks):

![Five trust boundaries in a modern web stack](diagram:security-trust-boundaries)

Every dashed line marks a place where the caller and the callee do not share the same identity, permissions, or visibility:

| Boundary | What crosses it | Common false assumption | Proof required at the boundary |
| --- | --- | --- | --- |
| 1. Browser → Edge | HTTP requests, cookies, headers, JSON bodies, file uploads | "The request came from my React form, so client validation already ran." | Edge WAF/rate limits, TLS, strict parsing, magic-byte inspection |
| 2. Edge → Origin | Forwarded requests, `CF-Connecting-IP`, TLS-terminated traffic | "Every packet hitting my server came through Cloudflare." | Outbound-only tunnel or firewall allowlist, plus an edge-injected origin secret header |
| 3. Web app (BFF) → API | Internal HTTP calls, bearer tokens, parsed params | "The Next.js middleware or UI already hid buttons the user shouldn't click." | Token verification, schema validation, and per-resource `account_id` ownership checks |
| 4. API → Storage | SQL queries, object keys, file bytes | "An immutable row or a stored file cannot change once written." | Parameterized queries, least-privilege DB roles, triggers, and SHA-256 verification |
| 5. API → External services | Outgoing URL fetches, emails, webhooks, payment calls | "A user-supplied URL points to the public internet and responds quickly." | Resolved-IP check at connect time, manual redirect re-checks, timeouts, byte caps |

## The threat map: which attack strikes which service

If you place every major web vulnerability class onto that same system design, the security landscape stops feeling like a random list of acronyms. Each attack targets a **specific service or data-flow arrow**:

![System design threat map: where major web attacks strike](diagram:security-threat-map)

Before we dive into individual defences across this series, here is what each threat on the map actually means in plain language — **how it happens, what it breaks, and where it lives**.

### 1. XSS (Cross-Site Scripting) — *Browser rendering flow*
An attacker sneaks malicious JavaScript into a string your app displays (such as a profile name, comment, or URL parameter). When another user opens the page, their browser cannot tell your code from the attacker's string and executes it inside your site's origin. Once running, the script can read private screen data, steal tokens stored in `localStorage`, or call your API as the victim. *(Deep dive: [XSS from first principles](/blog/xss-from-first-principles) and [Strict CSP](/blog/strict-csp-vs-allowlists).)*

### 2. CSRF (Cross-Site Request Forgery) — *Browser → Edge / BFF cookie flow*
When a user is logged in with a session cookie, browsers attach that cookie automatically to requests sent to your domain. An attacker's page (`evil.example`) can secretly submit a hidden `<form method="POST">` to `app.example.com/api/items/123` from the victim's own browser. Unless cookies and the server check where the request originated, your server executes the action as the victim. *(Deep dive: [CSRF, CORS and SameSite](/blog/csrf-cors-and-samesite).)*

### 3. DDoS, Brute-force & Origin Bypass — *Internet → Edge → Origin flow*
Attackers either flood expensive endpoints (login emails, search, uploads) to exhaust CPU and budget, or discover your server's real IP address and connect directly — completely bypassing your CDN's firewall and rate limits, and forging headers like `CF-Connecting-IP`. *(Deep dive: [Rate limiting](/blog/rate-limiting-and-abuse-control) and [The edge security layer](/blog/edge-security-layer).)*

### 4. IDOR & Broken Authorization — *Web (BFF) → API data flow*
**IDOR (Insecure Direct Object Reference)** is OWASP's #1 API vulnerability. A logged-in attacker (Account B) simply changes the ID in a URL — for example `GET /v1/brands/brand_from_A` — using their own valid login token. Because the API checked *who they are* (authentication) but forgot to check *whether they own that specific record* (authorization), it returns Account A's private data. *(Deep dive: [Authentication vs authorization](/blog/authn-authz-and-idor).)*

### 5. SQL Injection & Data Tampering — *API → DB & Object Storage flow*
**SQL injection (SQLi)** happens when untrusted input is glued directly into a SQL string instead of passed as a bound parameter, letting an attacker alter the query to dump or wipe tables. **Data tampering** is broader: a buggy route handler or compromised service role overwriting immutable history rows or silently swapping files in object storage. *(Deep dive: [Database-level integrity](/blog/database-level-integrity).)*

### 6. Malicious Uploads & Decompression Bombs — *API → Async Worker → Storage flow*
Accepting user files crosses into binary parsing. An attacker can rename an HTML/JavaScript file to `logo.png` (MIME spoofing), embed `<script>` tags inside an SVG image (Stored XSS), or upload a tiny 50 KB compressed PNG that expands into 50,000 × 50,000 pixels and crashes your image worker with an out-of-memory (OOM) error. *(Deep dive: [Handling untrusted uploads](/blog/handling-untrusted-uploads).)*

### 7. SSRF & Forged Webhooks — *API ↔ External Services flow*
- **SSRF (Server-Side Request Forgery)** targets **outbound** requests: when your backend fetches a user-supplied URL (for link previews or site audits), the attacker supplies an internal address like `http://169.254.169.254/latest/meta-data/` (cloud host credentials) or `http://127.0.0.1:6379` (internal cache), turning your server into a proxy into its own private network. *(Deep dive: [Preventing SSRF](/blog/preventing-ssrf).)*
- **Forged webhooks** target **inbound** callbacks: because payment or email providers do not carry user session cookies, anyone on the internet who guesses your `/webhooks/*` URL can POST fake "payment succeeded" or "email bounced" events unless you verify cryptographic signatures on raw bytes. *(Deep dive: [Webhook security](/blog/webhook-security).)*

### 8. Supply Chain & Secret Leaks — *Build & Deploy Pipeline*
Attacks do not only arrive over production HTTP. A single leaked `.env` file or API key committed to git, a hijacked third-party npm/PyPI package, or an unpinned CI action running with deploy credentials can compromise the entire platform before a single user request arrives. *(Deep dive: [Secrets management](/blog/secrets-management) and [Supply chain security](/blog/supply-chain-security).)*

## Traffic spikes, network partitions, and CAP: Availability is part of security

In a microservice or distributed SaaS architecture, you cannot separate security from reliability. Every arrow on the architecture map crosses an unreliable network, and every service must assume it will face **short-term extreme traffic spikes, packet loss, network partitions, and sudden machine crashes** — whether caused by a malicious DDoS or a legitimate retry storm.

When a network partition (**P** in the **CAP theorem**) hits, every security control is forced to choose between **Consistency (Fail-Closed)** and **Availability (Fail-Open)**:

| Boundary / Failure scenario | Risk if handled wrong | Recommended CAP choice & control |
| --- | --- | --- |
| **A. Traffic spikes & retry storms** (DDoS, viral burst, cascading retries) | Slow downstream service exhausts worker/DB pools and takes down the entire SaaS | Absorb floods at Edge/Ingress, shed load with `429`/`503` + `Retry-After`, buffer heavy work in a bounded **Message Queue**, and wrap internal calls in timeouts and **circuit breakers** |
| **B. Partition on AuthN / AuthZ / KMS / Primary DB** | Allowing requests through when permissions cannot be verified causes an immediate breach | **CP (Fail-Closed):** return `503 Service Unavailable`. Never bypass token verification, tenant checks, or signature checks during an outage |
| **B. Partition on Rate-Limit Cache (Redis)** | A brief Redis restart takes down the whole product for every legitimate customer | **AP (Fail-Open with edge backstop):** allow requests through at the app layer while Edge rate limits still guard the front door, and fire a high-priority alert |
| **C. Packet loss, worker crash & duplicate delivery** | Retried HTTP requests, queued jobs, or webhooks charge a customer twice or corrupt state | Design every write and consumer to be **idempotent** (`Idempotency-Key` on writes, `UNIQUE (provider, event_id)` deduplication inside the same DB transaction) |

## Three boundaries where real bugs happen

Seeing the map is step one; spotting the broken assumption in real code is step two.

### Boundary 1: client-side validation is UX, not security

A frontend form might enforce `maxLength={100}`, accept only `.png` files in `<input accept="image/png">`, or disable a "Delete" button for non-owners. None of those stop a single `curl` command:

```bash
# Bypasses React validation, disabled buttons, and file-picker filters completely
curl -X POST https://api.example.com/v1/assets \
  -H "Authorization: Bearer <token>" \
  -F "file=@payload.html;type=image/png"
```

Keep client-side validation because it makes errors instant and friendly. Never count on it to protect the server. Every limit — size, MIME magic bytes, string length, enum values, ownership — must be re-checked on the server.

### Boundary 2: trusting forwarded headers from anyone

When your server sits behind a CDN, it reads client IPs from `CF-Connecting-IP` or `X-Forwarded-For` to run rate limits and write audit logs. If your server's public IP is exposed on port 443 and an attacker sends traffic straight to it:

```http
GET /v1/auth/email HTTP/1.1
Host: api.example.com
CF-Connecting-IP: 198.51.100.42
```

Every retry with a spoofed header looks like a brand-new visitor and slips past IP rate limiting. The fix is enforcing Boundary 2 structurally: close inbound HTTP ports with an outbound-only tunnel (or accept traffic only from the CDN's published IP ranges) and require a secret header injected by the edge.

### Boundary 3: putting authorization only in the frontend layer

In a Next.js + separate API stack, it is tempting to put session checks and redirect rules in `proxy.ts` / `middleware.ts` and assume `/v1/*` on the API is safe. That assumption fails in two ways:

1. **Direct API callers** (CLIs, webhooks, mobile apps, AI agents) skip the Next.js layer entirely.
2. **Even inside the BFF**, a route handler might forget to check ownership when forwarding a dynamic ID like `/api/brands/[id]` to `/v1/brands/[id]`.

Treat the API itself as the authoritative gate for authentication, authorization, and rate limiting. The BFF handles browser-specific jobs: keeping tokens inside `HttpOnly` cookies, checking CSRF headers, and rendering HTML with a strict CSP.

## A pre-PR habit: trace the boundaries first

Before opening or reviewing a pull request that adds a route, integration, or storage path, spend two minutes asking:

1. **Which service and boundary on the map does this data cross?** Draw a quick line if it adds a new hop (for example a third-party webhook or a CDN cache).
2. **Which of the seven threat classes apply to that hop?** Ignore what your UI sends; assume an attacker crafts the HTTP request, header, filename, or URL by hand.
3. **What hard proof verifies the data right after it crosses?** Name the exact mechanism: signature verification, Zod/JSON schema parse, `WHERE account_id = $2`, magic-byte check, SHA-256 digest, or DB trigger.
4. **If this layer fails, what stops it next?** Knowing the fallback layer tells you whether a bug is an isolated annoyance or a full breach.

> [!PRINCIPLE] Core principle
> Trust stops at the boundary. Map every new feature onto your system design first, identify which threat classes live on each hop, and verify identity, shape, and authorization right at the boundary instead of assuming the previous service already did.
