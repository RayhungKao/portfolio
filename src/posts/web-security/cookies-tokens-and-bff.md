---
title: "Cookies, tokens and BFF: keeping credentials out of browser JavaScript"
date: 2026-12-31
summary: Why storing API tokens in localStorage widens the blast radius of XSS, and how a Backend-for-Frontend keeps credentials inside HttpOnly cookies.
series: web-security
order: 204
part: Browser and frontend
draft: false
---

**What you'll learn:** the difference between storing session tokens in `localStorage` versus `HttpOnly` cookies, what the four cookie security flags do, and how a Next.js Backend-for-Frontend (BFF) isolates browser JavaScript from your API token.

For a deeper look at session tokens versus JWTs, see [Authentication: session vs JWT](/blog/authentication-session-vs-jwt). This article focuses on where the browser *keeps* the credential after sign-in.

## Comparing storage choices

| Location | Readable by JS (`document.cookie` / `localStorage`) | Automatically sent by browser | Risk if an XSS bug occurs |
| --- | --- | --- | --- |
| `localStorage` / `sessionStorage` | Yes | No (code attaches `Authorization` header) | Attacker reads the raw token and uses it offline from anywhere |
| Regular cookie (no `HttpOnly`) | Yes | Yes | Same — attacker reads the raw token |
| `HttpOnly; Secure; SameSite=Lax` cookie | **No** | Yes | Attacker cannot steal the raw token; limited to actions inside the victim's open tab |

## The four cookie flags that matter

Set all four on every session cookie in production:

```http
Set-Cookie: session=<opaque-token>; HttpOnly; Secure; SameSite=Lax; Path=/
```

- **`HttpOnly`:** hides the cookie from JavaScript.
- **`Secure`:** sends the cookie only over HTTPS, never plain HTTP.
- **`SameSite=Lax`:** stops the browser from attaching the cookie on cross-site `POST`/`PATCH`/`DELETE` requests (mitigating [CSRF](/blog/csrf-cors-and-samesite)).
- **Opaque, server-revokable value:** store only a hash (such as SHA-256) of the token in the database, enforce idle/absolute expiration, and cap active sessions per account so a leaked token can be revoked immediately.

## How a BFF completes the boundary

When your frontend is a separate SPA calling `api.example.com` directly from the browser, JavaScript usually needs to hold a bearer token. With a **Backend-for-Frontend (BFF)** — such as Next.js App Router route handlers sitting in front of an independent API:

![BFF keeping API bearer tokens out of browser JavaScript via HttpOnly cookies](diagram:bff-cookie-token-boundary)

- The browser **never sees** the raw API token.
- The BFF reads the `HttpOnly` cookie on the server, attaches `Authorization: Bearer ...`, and forwards the request over a private network to the API.
- The API remains stateless and reusable for non-browser callers (CLIs, webhooks, agents) that authenticate with [API keys or OAuth 2.1](/blog/api-keys-and-oauth-2-1).

## Watch out for CDN cache poisoning

Any page whose server-rendered HTML changes based on the `HttpOnly` session cookie (for example showing a user's email or a "My Account" button) **must never be cached by a CDN**. Set `Cache-Control: private, no-store` on authenticated responses and keep public CDN-cached pages completely anonymous.

> [!PRINCIPLE] Core principle
> Keep credentials out of browser JavaScript. An `HttpOnly` cookie behind a BFF does not prevent XSS, but it cuts the blast radius dramatically when XSS happens.
