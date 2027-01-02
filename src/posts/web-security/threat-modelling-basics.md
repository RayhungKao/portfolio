---
title: "Threat modelling without the bureaucracy: assets, attackers and blast radius"
date: 2026-12-31
summary: A lightweight four-step threat model you can run in fifteen minutes before shipping a feature — with a concrete worked example and a clear way to rank risks by blast radius.
series: web-security
order: 102
part: The map
draft: false
---

**What you'll learn:** the four questions that replace heavy security spreadsheets, how to spot threats systematically using plain-English STRIDE, a worked threat model for a real URL-checker feature, and how to separate launch blockers from risks you can defer honestly.

Teams often skip threat modelling because they picture week-long workshops, compliance binders, and rigid scoring matrices. For a small product or a new feature, a fifteen-minute pass with four plain questions catches most high-impact design flaws **before a single line of code is written** — when changing the architecture is still cheap.

## The four questions

1. **What are we building?** Sketch the data flow on a whiteboard or in markdown: actors, endpoints, queues, storage, and external services (see [Where attacks happen](/blog/where-attacks-happen)).
2. **What is worth protecting?** List concrete assets — session tokens, user emails, private files, immutable history, cloud credentials, billing state, sender reputation, and compute budget (CPU, RAM, egress).
3. **What can go wrong?** Walk each trust boundary and ask how someone could abuse it.
4. **What do we do about it?** For every risk, pick one honest decision: *mitigate* (fix the design), *contain* (limit the blast radius), *detect* (alert when it happens), or *accept* (write down why it is deferred and what triggers revisiting it).

## Six questions to find what can go wrong (plain-English STRIDE)

Instead of guessing randomly at each arrow in your diagram, run the classic six-letter **STRIDE** checklist in plain developer language:

| Letter | Threat | Plain question to ask at each boundary | Concrete web example |
| --- | --- | --- | --- |
| **S** | Spoofing | Can someone pretend to be someone else? | Forged webhook call, spoofed `CF-Connecting-IP`, stolen session cookie |
| **T** | Tampering | Can someone alter data in flight or at rest? | Modifying an immutable version row, editing another user's draft, swapping a stored file |
| **R** | Repudiation | Could someone act without leaving proof? | Deleting an account or rotating a key with no audit log record |
| **I** | Information disclosure | Can someone read what they should not see? | IDOR (`GET /projects/:id` without `tenant_id`), leaking secrets in logs, stack traces |
| **D** | Denial of service | Can one caller exhaust CPU, RAM, or budget? | Image decompression bomb, unthrottled sign-in emails, infinite redirect loop |
| **E** | Elevation of privilege | Can a caller gain higher access than intended? | Running the app as DB superuser, SSRF stealing host IAM credentials, trusting `isAdmin: true` from JSON |

## Worked example: threat modelling a URL-checker feature

Suppose you are adding a feature where users paste any URL and your backend fetches it to check its favicons, Open Graph image, and metadata.

**1. Data flow:** `Browser → Web BFF (/api/checks) → Core API (/v1/checks) → External website (user-supplied URL) → Primary DB + Object Storage (thumbnails)`.

**2. Assets at risk:** host cloud credentials, internal private-network services (DB, cache), API worker memory/CPU, database storage, and other tenants' saved check history.

**3. Threats found along the boundary:**

- **Elevation of privilege / Information disclosure (SSRF — Server-Side Request Forgery):** an attacker tricks the server into calling its own internal network by submitting `http://169.254.169.254/latest/meta-data/` (the cloud host's credential endpoint) or a public URL that `302`-redirects to `http://127.0.0.1:6379` (internal cache).
- **Denial of service (slow/huge target & traffic burst):** an attacker submits a URL that streams a 10 GB response or hangs for 5 minutes, starving the worker pool and cascading into an outage for other tenants.
- **Information disclosure (IDOR — Insecure Direct Object Reference):** Tenant B swaps the ID in `GET /v1/checks/<id_from_A>` using their own valid login token to read Tenant A's private audit reports.
- **Tampering / XSS (Cross-Site Scripting):** fetched HTML contains `<script>` tags or an SVG thumbnail carries embedded JavaScript that runs in the viewer's browser if rendered straight into the report UI.

**4. Decisions before writing code:**

- Build a shared `publicFetch` helper that validates the resolved IP at connect time, re-checks every redirect hop manually, and caps redirects (5), timeouts (8 s), and response bytes (2 MB) — *mitigate*.
- Enforce **IMDSv2** on cloud hosts (Instance Metadata Service v2, which requires a `PUT` session token before reading host credentials and blocks simple `GET` SSRF), isolate internal services, and offload heavy fetches to a bounded queue with circuit breakers so slow targets cannot exhaust API threads — *contain*.
- Scope `check_reports` queries with `WHERE id = $1 AND tenant_id = $2`, returning `404` for foreign IDs — *mitigate*.
- Render extracted text through framework escaping, sanitize or re-encode thumbnails to PNG, and enforce a **Strict CSP** (a browser header that refuses to run scripts without a server-issued nonce or build-time hash) — *mitigate + contain*.
- Log rejected SSRF attempts and alert on unusual `404`/rate-limit spikes — *detect*.

That took five minutes on paper and eliminated four critical bugs before the first pull request existed.

## Think in blast radius, not abstract scores

Not every flaw deserves the same urgency. Instead of arguing whether something is a "6.4" or a "7.1," rank risks by **blast radius** — if this single flaw is exploited right now, how much breaks?

| Flaw | Blast radius | Priority |
| --- | --- | --- |
| Exposed database password or cloud IAM key | Entire product, all users, all history | Fix immediately before launch |
| Missing `tenant_id` filter on `GET /projects/:id` (IDOR) | Every tenant's private data | Fix immediately before launch |
| SSRF reaching cloud metadata endpoint | Host cloud credentials stolen | Fix immediately before launch |
| Missing CSP header on a static page with no user input | Low immediate risk, weaker defence in depth | Harden before wide launch |
| Occasional noisy crawler hitting a cached public page | Minor bandwidth | Monitor and rate-limit if needed |

## Document what you knowingly defer

Writing down deferred items is not an excuse to ignore security; it is how you keep priorities honest as a solo developer or small team. Every accepted risk entry needs **three fields**:

1. **What is deferred** (for example: "single-host deployment with no multi-AZ failover" or "deferring automated CSP violation collection").
2. **Why it is acceptable today** (for example: "free v1 launch, daily encrypted off-host backups tested").
3. **The concrete trigger to revisit** (for example: "first paying customer signs up, or traffic exceeds 500 concurrent users").

Without a trigger, "we'll do it later" silently turns into "never."

> [!PRINCIPLE] Core principle
> Good threat modelling is short, concrete, and tied to a diagram. Walk every boundary with STRIDE, fix the flaws with the largest blast radius first, and attach a revisit trigger to every risk you defer.
