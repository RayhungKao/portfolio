---
title: "Where attacks happen: trust boundaries and threat map across a web stack"
date: 2026-12-31
summary: Abstracting a modern SaaS app into its core services and trust boundaries, mapping eight major attack classes and CAP failure modes to the exact hop they target, and explaining each threat in plain language.
series: web-security
order: 101
part: The map
draft: false
---

**What you'll learn:** how to abstract any modern SaaS application into five trust boundaries, **where** all eight major attack classes strike on that architecture map, what each threat does in plain language, how **traffic spikes, network partitions, and CAP** force fail-open vs fail-closed trade-offs, and a two-minute pre-PR boundary check.

Security bugs rarely start with broken cryptography. Nobody cracks AES-256 or SHA-256 to break into a normal web app. Most breaches happen because one component **trusted data that crossed a line from a less-trusted component** without verifying whether it was authentic, well-formed, or authorized.

That line is a **trust boundary**. Before naming any defence tool or HTTP header, step back to system design and map the whole architecture first.

## Start from system design: five hops, five boundaries

Abstract away framework names and almost every production SaaS looks like the same multi-tier flow: a **Browser or Mobile client** talks through **Edge / CDN / Ingress** to a **Web Frontend (BFF)**, which calls **Core API / Services** backed by **Primary DB, Cache, Object Storage, Message Queue, Secrets/KMS**, an **Async Worker**, and **External services & IdP**:

![Five trust boundaries in a modern web stack](diagram:security-trust-boundaries)

Every dashed line marks a boundary where caller and callee do not share identity, permissions, or visibility:

| Boundary | What crosses it | Common false assumption | Proof required at the boundary |
| --- | --- | --- | --- |
| 1. Browser → Edge | HTTP requests, cookies, headers, JSON, file uploads | "Frontend validation already ran." | Edge WAF/rate limits, TLS, strict schema parsing, magic-byte checks |
| 2. Edge → Origin | Forwarded requests, `CF-Connecting-IP` / `X-Forwarded-For` | "Every packet came through our CDN." | Private VPC / outbound-only tunnel / IP allowlist + origin secret |
| 3. Web (BFF) → API | Internal HTTP/RPC calls, bearer tokens, params | "The UI hid buttons the user shouldn't click." | Token verification, schema check, per-resource `tenant_id` ownership check |
| 4. API → Storage | SQL queries, object keys, file bytes | "Immutable rows and stored files stay untouched." | Parameterized queries, least-privilege DB roles, triggers, SHA-256 checks |
| 5. API → External | Outgoing URL fetches, mail, webhooks, payment APIs | "User-supplied URLs point to fast public hosts." | Resolved-IP check at connect, manual redirect re-checks, timeouts, byte caps |

## The threat map: eight attack classes on the architecture

Pinning every major vulnerability class — plus distributed traffic and outage boundaries — onto that same SaaS design turns a wall of acronyms into a clear map. Every threat targets a **specific service or data-flow arrow**:

![Universal SaaS architecture map: security threats and traffic / outage / CAP boundaries](diagram:security-threat-map)

Here is what each of the eight threats on the map actually does in plain language:

1. **XSS (Cross-Site Scripting) — *Browser rendering flow*:** An attacker sneaks JavaScript into a displayed string (profile name, comment, or URL). The victim's browser runs it inside your origin, letting it read screen data, steal `localStorage` tokens, or call your API as the victim. *([XSS](/blog/xss-from-first-principles), [Strict CSP](/blog/strict-csp-vs-allowlists))*
2. **CSRF (Cross-Site Request Forgery) — *Browser → Edge / BFF cookie flow*:** Because browsers attach session cookies automatically, a malicious site (`evil.example`) can auto-submit a hidden `<form method="POST">` to your app from the victim's open browser unless cookies and the server verify request origin. *([CSRF, CORS & SameSite](/blog/csrf-cors-and-samesite))*
3. **DDoS, Brute-force & Origin Bypass — *Internet → Edge → Origin flow*:** Attackers either flood costly endpoints (sign-in emails, search, uploads) to exhaust CPU and budget, or hit your server's real IP directly to bypass CDN rate limits and forge `CF-Connecting-IP`. *([Rate limiting](/blog/rate-limiting-and-abuse-control), [Edge security](/blog/edge-security-layer))*
4. **IDOR & Broken Authorization — *Web (BFF) / API Client → Core API flow*:** OWASP's #1 API vulnerability. A logged-in attacker (Tenant B) swaps the ID in `GET /v1/projects/proj_from_A` using their own valid token; if the API only checks authentication and skips ownership, it leaks Tenant A's data. *([AuthN vs AuthZ](/blog/authn-authz-and-idor))*
5. **SQL Injection & Data Tampering — *API → DB & Object Storage flow*:** Gluing untrusted input into raw SQL lets attackers alter queries to dump or wipe tables; broader tampering happens when buggy handlers or over-privileged DB roles overwrite immutable history or swap stored files. *([DB-level integrity](/blog/database-level-integrity))*
6. **Malicious Uploads & Decompression Bombs — *API → Async Worker → Storage flow*:** Attackers rename HTML/JS to `logo.png` (MIME spoofing), embed `<script>` inside an SVG (Stored XSS), or upload a 50 KB PNG that decodes to 50,000 × 50,000 pixels and OOM-crashes your worker. *([Untrusted uploads](/blog/handling-untrusted-uploads))*
7. **SSRF & Forged Webhooks — *API ↔ External Services flow*:** **SSRF (Server-Side Request Forgery)** tricks outbound URL fetchers into calling internal targets like `http://169.254.169.254/latest/meta-data/` (cloud credentials) or `http://127.0.0.1:6379`. **Forged webhooks** hit inbound `/webhooks/*` endpoints with fake "payment succeeded" or bounce events unless you verify cryptographic signatures on raw bytes. *([Preventing SSRF](/blog/preventing-ssrf), [Webhook security](/blog/webhook-security))*
8. **Supply Chain & Secret Leaks — *Build & Deploy Pipeline*:** A leaked `.env` or API key in git, a hijacked npm/PyPI package, or an unpinned CI action running with deploy credentials can compromise the whole platform before a single user request arrives. *([Secrets management](/blog/secrets-management), [Supply chain](/blog/supply-chain-security))*

## Traffic spikes, network partitions, and CAP: Availability is part of security

In a microservice or distributed SaaS architecture, security (Confidentiality, Integrity, **Availability**) cannot be separated from reliability. Every arrow crosses an unreliable network, and every service must expect **extreme traffic bursts, packet loss, network partitions, and sudden machine crashes** — whether from DDoS or a legitimate retry storm.

When a network partition (**P** in **CAP**) hits, every security control must explicitly choose between **Consistency (Fail-Closed)** and **Availability (Fail-Open)**:

| Boundary / Failure scenario | Risk if handled wrong | Recommended CAP choice & control |
| --- | --- | --- |
| **A. Traffic spikes & retry storms** | One slow dependency drains worker/DB pools and cascades into a full outage | Absorb bursts at Edge/Ingress, shed load with `429`/`503` + `Retry-After`, buffer heavy work in a bounded **Message Queue**, and enforce timeouts + **circuit breakers** |
| **B. Partition on AuthN / AuthZ / KMS / Primary DB** | Letting requests through without verifying permissions causes an immediate breach | **CP (Fail-Closed):** return `503 Service Unavailable`. Never bypass token, tenant, or signature checks during an outage |
| **B. Partition on Rate-Limit Cache (Redis)** | A brief cache restart locks out every paying customer | **AP (Fail-Open + edge backstop):** allow traffic at the app layer while Edge rate limits still guard the front door, and fire a high-priority alert |
| **C. Packet loss, worker crash & retries** | Retried writes, jobs, or webhooks double-charge customers or corrupt state | Make every write and consumer **idempotent** (`Idempotency-Key` on writes, `UNIQUE (provider, event_id)` inside the same DB transaction) |

## Three false assumptions that break most often

- **Treating frontend validation as security (Boundary 1):** `maxLength`, `<input accept="image/png">`, and disabled buttons are UX only. A single `curl -F "file=@payload.html;type=image/png"` bypasses them completely — always re-verify size, magic bytes, schema, and ownership on the server.
- **Trusting forwarded IP headers without locking the origin (Boundary 2):** If port 443 is publicly reachable, anyone can send `CF-Connecting-IP: 198.51.100.42` straight to your server IP and rotate IPs on every request to dodge rate limits. Lock the origin inside a private VPC or outbound-only tunnel and verify an edge-injected origin secret.
- **Checking authorization only in the web/BFF layer (Boundary 3):** CLIs, mobile apps, webhooks, and AI agents bypass the frontend entirely, and BFF proxy routes can easily miss ownership checks on dynamic IDs like `/api/projects/[id]`. Keep the Core API as the authoritative gate for AuthN, AuthZ, and rate limits, while the BFF handles browser-only controls (`HttpOnly` cookies, CSRF checks, Strict CSP).

## A two-minute pre-PR habit

Before opening or reviewing any PR that adds a route, integration, or storage path, ask four questions:

1. **Which service and boundary on the map does this data cross?**
2. **Which of the eight threat classes and CAP failure modes apply to that hop?** Assume an attacker crafts every HTTP header, filename, and URL by hand — and assume the network can drop or spike anytime.
3. **What hard proof verifies the data right after it crosses?** Name the exact mechanism: signature check, Zod/JSON schema parse, `WHERE tenant_id = $2`, magic bytes, SHA-256, or DB trigger.
4. **If this layer fails or partitions, what happens next?** Knowing both the fallback layer and the fail-open/fail-closed rule tells you whether a bug stays contained or becomes a breach.

> [!PRINCIPLE] Core principle
> Trust stops at the boundary. Map every new feature onto your SaaS architecture first, name the threats and CAP failure modes on each hop, and verify identity, shape, and authorization right at the boundary instead of assuming the previous service already did.
