---
title: "Where attacks happen: trust boundaries across browser, edge, server and storage"
date: 2026-12-31
summary: How to map the five trust boundaries in a modern web stack, the concrete assumptions that break at each hop, and the verification proof required to cross safely.
series: web-security
order: 101
part: The map
draft: false
---

**What you'll learn:** what a trust boundary actually is, the five boundaries inside a modern web app, concrete failure examples of what happens when a boundary is crossed without verification, and why non-browser callers and outgoing requests create hidden boundaries most teams miss.

Security bugs rarely start with broken cryptography. Nobody cracks AES-256 or SHA-256 to break into a normal web app. Most breaches happen because one component **trusted data that crossed a line from a less-trusted component** without checking whether that data was authentic, well-formed, or authorized.

That line is a **trust boundary**.

## Five hops, five boundaries

Trace a typical request from a user's browser through a modern architecture — a CDN edge in front of a Next.js Backend-for-Frontend (BFF), a separate HTTP API, relational and object storage, and outgoing calls to third-party services:

![Five trust boundaries in a modern web stack](diagram:security-trust-boundaries)

Every arrow marks a place where the caller and the callee do not share the same identity, permissions, or visibility. The table below summarizes what crosses each boundary, the false assumption developers commonly make, and the proof required on the receiving side:

| Boundary | What crosses it | Common false assumption | Proof required at the boundary |
| --- | --- | --- | --- |
| 1. Browser → Edge | HTTP requests, cookies, headers, JSON bodies, file uploads | "The request came from my React form, so client validation already ran." | Edge WAF/rate limits, TLS, strict parsing, magic-byte inspection |
| 2. Edge → Origin | Forwarded requests, `CF-Connecting-IP`, TLS-terminated traffic | "Every packet hitting my server came through Cloudflare." | Outbound-only tunnel or firewall allowlist, plus an edge-injected origin secret header |
| 3. Web app (BFF) → API | Internal HTTP calls, bearer tokens, parsed params | "The Next.js middleware or UI already hid buttons the user shouldn't click." | Token verification, schema validation, and per-resource `account_id` ownership checks |
| 4. API → Storage | SQL queries, object keys, file bytes | "An immutable row or a stored file cannot change once written." | Parameterized queries, least-privilege DB roles, triggers, and SHA-256 verification |
| 5. API → External services | Outgoing URL fetches, emails, webhooks, payment calls | "A user-supplied URL points to the public internet and responds quickly." | Resolved-IP check at connect time, manual redirect re-checks, timeouts, byte caps |

## Three boundaries where real bugs happen

Seeing the rule in the abstract is easy; spotting the broken assumption in real code is harder.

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

Every retry with a spoofed header looks like a brand-new visitor and slips past IP rate limiting. The fix is enforcing Boundary 2 structurally: close inbound HTTP ports with an outbound-only tunnel (or accept traffic only from the CDN's published IP ranges) and require a secret header injected by the edge (see [The edge security layer](/blog/edge-security-layer)).

### Boundary 3: putting authorization only in the frontend layer

In a Next.js + separate API stack, it is tempting to put session checks and redirect rules in `proxy.ts` / `middleware.ts` and assume `/v1/*` on the API is safe. That assumption fails in two ways:

1. **Direct API callers** (CLIs, webhooks, mobile apps, AI agents) skip the Next.js layer entirely.
2. **Even inside the BFF**, a route handler might forget to check ownership when forwarding a dynamic ID like `/api/brands/[id]` to `/v1/brands/[id]`.

Treat the API itself as the authoritative gate for authentication, authorization, and rate limiting. The BFF handles browser-specific jobs: keeping tokens inside `HttpOnly` cookies, checking CSRF headers, and rendering HTML with a strict CSP.

## The two directions teams forget

Most diagrams only draw arrows moving *left to right* (inbound user requests). Two other directions carry equal risk:

- **Your backend acting as a client (Boundary 5):** when an endpoint accepts a URL to audit a site, fetch an avatar, or call a webhook target, the attacker picks the destination. Without IP validation and timeout caps, your backend becomes an internal proxy (see [When your backend is a client: preventing SSRF](/blog/preventing-ssrf)).
- **Asynchronous and indirect entries:** webhooks from payment or email providers, scheduled background jobs reading queued payloads, and image workers decoding untrusted uploads. These run with *no* browser session and often higher privileges than a normal web request — so their boundary checks matter just as much as your HTTP routes.

## A pre-PR habit: trace the boundaries first

Before opening or reviewing a pull request that adds a route, integration, or storage path, spend two minutes asking:

1. **Which of the five boundaries does this data cross?** Draw a quick line if it adds a new hop (for example a third-party webhook or a CDN cache).
2. **What is the caller's real identity and worst-case input?** Ignore what your UI sends; assume an attacker crafts the HTTP request, header, filename, or URL by hand.
3. **What hard proof verifies the data right after it crosses?** Name the exact mechanism: signature verification, Zod/JSON schema parse, `WHERE account_id = $2`, magic-byte check, SHA-256 digest, or DB trigger.
4. **If this layer fails, what stops it next?** Knowing the fallback layer tells you whether a bug is an isolated annoyance or a full breach.

> [!PRINCIPLE] Core principle
> Trust stops at the boundary. Every component must verify the identity, shape, and authorization of what it receives — instead of assuming the previous hop already did.
