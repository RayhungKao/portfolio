---
title: "CSRF, CORS and SameSite: which requests actually come from your own pages"
date: 2026-12-31
summary: How Cross-Site Request Forgery abuses ambient browser cookies, why CORS does not stop CSRF (and how bad CORS leaks private data), and how to layer SameSite=Lax with Fetch Metadata and Origin verification.
series: web-security
order: 205
part: Browser and frontend
draft: false
---

**What you'll learn:** how Cross-Site Request Forgery (CSRF) hijacks a user's ambient cookies without needing XSS, the exact difference between the Same-Origin Policy (SOP), Cross-Origin Resource Sharing (CORS), and CSRF, why a misconfigured `Access-Control-Allow-Origin` header leaks private SaaS data, how to build a stateless two-layer CSRF defence with `SameSite=Lax`, `Sec-Fetch-Site`, and `Origin` checks, and the real operational edge cases around OAuth callbacks and subdomains.

Whenever a browser automatically attaches an [`HttpOnly` session cookie](/blog/cookies-tokens-and-bff) to outgoing requests, a subtle attack becomes possible: **Cross-Site Request Forgery (CSRF)**. Unlike XSS — which injects code *inside* your origin — CSRF abuses the browser's default habit of sending ambient cookies whenever *another* website triggers a request to your endpoints.

## How a CSRF attack actually works

To understand CSRF, start with the browser's foundational rule: the **Same-Origin Policy (SOP)**. Two URLs share an **origin** only when their scheme, host, and port match identically (`https://app.example.com:443`). SOP prevents `https://evil.example` from *reading* responses from `https://app.example.com`, **but it does not stop `evil.example` from sending requests** to `app.example.com`.

### Exact attack mechanics

- **Who is targeted:** an authenticated SaaS user (for instance, a workspace owner currently signed in to `https://app.example.com` with a session cookie).
- **How the attack works:** while that session is active, the user clicks a link in an email or visits a malicious page at `https://evil.example`. That page contains a hidden HTML form that submits automatically:
  ```html
  <!-- Hosted on https://evil.example -->
  <form action="https://app.example.com/api/projects/123/delete" method="POST">
    <input type="hidden" name="confirm" value="true" />
  </form>
  <script>document.forms[0].submit();</script>
  ```
- **Impact:** if the session cookie lacks `SameSite` protection and the server does not verify where the request originated, the browser dutifully attaches the victim's cookie to the `POST`. Your server sees a valid session, deletes project `123` (or invites the attacker as an admin), and returns `200 OK`. The attacker never sees the response, and does not need to — the damage is already committed in your database.

## Why CORS is not CSRF protection (and how bad CORS leaks data)

Developers routinely confuse SOP, CORS, and CSRF because all three involve cross-origin traffic. Keep their roles strictly separate:

| Mechanism | What it controls | Stops cross-site state changes (CSRF)? |
| --- | --- | --- |
| **Same-Origin Policy (SOP)** | Browser default blocking one origin from *reading* another origin's response | **No** — forms and simple `fetch` calls still reach your server |
| **CORS (`Access-Control-Allow-*`)** | Server opt-in that *relaxes* SOP so listed origins may read responses or send custom headers | **No** for simple requests; only gates preflighted requests |
| **CSRF Defence (`SameSite` + Fetch Metadata + `Origin`)** | Blocks browsers or servers from executing *unwanted state changes* triggered by another site | **Yes** |

### Why CORS fails as a CSRF shield

Browsers divide cross-origin requests into **preflighted requests** (which send an `OPTIONS` check first) and **simple requests** (which skip `OPTIONS` entirely). A plain HTML `<form method="POST">` with `Content-Type: application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain` is a **simple request**. Even if your server sends zero CORS headers, the browser sends the `POST` straight to your backend and your server executes the mutation *before* the browser blocks `evil.example` from reading the reply.

### How misconfigured CORS creates a data-read breach

Conversely, a sloppy CORS configuration actively *breaks* SOP and hands private data to any website on the internet:

```ts
// BAD: blindly echoing the incoming Origin header with credentials enabled
const origin = req.headers.get('origin');
if (origin) {
  res.headers.set('Access-Control-Allow-Origin', origin); // trusts https://evil.example!
  res.headers.set('Access-Control-Allow-Credentials', 'true');
}
```

Another classic mistake is `origin.endsWith('example.com')`, which matches `https://notexample.com`! If an attacker hosts `https://evil.example` and calls `fetch('https://app.example.com/api/invoices', { credentials: 'include' })`, your server echoes their origin and the browser hands over every private invoice.

```ts
// GOOD: exact allowlist (or omit CORS headers completely for a same-origin BFF)
const ALLOWED_ORIGINS = new Set(['https://app.example.com']);
const origin = req.headers.get('origin');
if (origin && ALLOWED_ORIGINS.has(origin)) {
  res.headers.set('Access-Control-Allow-Origin', origin);
  res.headers.set('Access-Control-Allow-Credentials', 'true');
  res.headers.set('Vary', 'Origin'); // prevents CDN from serving one origin's CORS header to another
}
```

## Two-layer CSRF defence for modern browsers

Historically, apps defended against CSRF using **synchronizer tokens** (random per-session values embedded in every HTML form). For modern cookie-authenticated BFFs (`/api/*`), OWASP's CSRF Prevention Cheat Sheet and MDN recommend a cleaner, stateless **two-layer defence** that eliminates token sync bugs across tabs:

### Layer 1: `SameSite` cookie attribute (`Lax` vs `Strict` vs `None`)

The `SameSite` flag tells the browser when to attach your session cookie on cross-site requests:

- **`SameSite=Strict`:** never attaches the cookie on *any* cross-site navigation. **Operational trade-off:** clicking a link to `https://app.example.com/invoices/42` from Gmail, Slack, or an OAuth redirect strips the cookie, forcing the user to sign in again even though they already have a valid session.
- **`SameSite=Lax` (recommended default):** withholds the cookie on cross-site `POST`, `PUT`, `PATCH`, `DELETE`, and background subrequests, while still attaching it on top-level safe `GET` navigations so email links and bookmarks work seamlessly. *(Critical rule: never allow `GET` requests to mutate state!)*
- **`SameSite=None; Secure`:** sends the cookie on all cross-site requests. Avoid unless building an embedded cross-site widget inside third-party `<iframe>`s, in which case you *must* pair it with explicit anti-CSRF tokens.

### Layer 2: Server-side Fetch Metadata (`Sec-Fetch-Site`) and `Origin` check

Never rely on `SameSite=Lax` alone. First, `SameSite` operates at the **site** boundary (registrable domain, `example.com`), not the **origin** boundary: a compromised sibling subdomain (`blog.example.com` or `docs.example.com`) is considered `same-site` to `app.example.com` and *will* send `SameSite=Lax` cookies! Second, defence in depth demands an independent server-side check.

Modern browsers automatically send **Fetch Metadata** headers — specifically `Sec-Fetch-Site` (`same-origin`, `same-site`, `cross-site`, or `none`) — which are forbidden headers that client-side JavaScript cannot spoof. Pair `Sec-Fetch-Site` with strict `Origin` matching and a JSON `Content-Type` requirement on every non-`GET`/`HEAD` BFF route:

```ts
// GOOD: stateless CSRF guard for cookie-authenticated BFF mutations
const SAFE_METHODS = new Set(['GET', 'HEAD', 'OPTIONS']);
const CANONICAL_ORIGIN = 'https://app.example.com';

export function verifySameOriginMutation(req: Request): Response | null {
  if (SAFE_METHODS.has(req.method)) return null;

  // 1. Fetch Metadata check (strictly require same-origin, blocking sibling subdomains too)
  const fetchSite = req.headers.get('sec-fetch-site');
  if (fetchSite && fetchSite !== 'same-origin') {
    return new Response('Forbidden: cross-origin mutation rejected', { status: 403 });
  }

  // 2. Origin header fallback & strict canonical match
  const origin = req.headers.get('origin');
  if (origin) {
    if (origin !== CANONICAL_ORIGIN) {
      return new Response('Forbidden: origin mismatch', { status: 403 });
    }
  } else if (!fetchSite) {
    // Browser mutation with neither Sec-Fetch-Site nor Origin: fail closed
    return new Response('Forbidden: missing origin metadata', { status: 403 });
  }

  // 3. Reject simple HTML form Content-Types on JSON API endpoints
  const contentType = req.headers.get('content-type') ?? '';
  if (!contentType.toLowerCase().startsWith('application/json')) {
    return new Response('Unsupported Media Type', { status: 415 });
  }

  return null;
}
```

## Operational trade-offs and edge cases

When deploying strict origin checks in production SaaS, plan explicitly for three real-world edge cases:

1. **OAuth / SAML / payment provider callbacks:** an Identity Provider (IdP) or payment gateway posting back to `/api/auth/callback` is legitimately `cross-site`. Exempt *only* that exact callback route from the `Sec-Fetch-Site` guard, and protect it instead with a cryptographic `state` parameter (bound to an `HttpOnly` cookie) plus PKCE (Proof Key for Code Exchange) or an HMAC webhook signature.
2. **Multi-subdomain SaaS (`*.example.com`):** if you host user-generated sites or marketing blogs on sibling subdomains, requiring `Sec-Fetch-Site: same-origin` (rather than merely rejecting `cross-site`) plus [`__Host-` cookies](/blog/cookies-tokens-and-bff) stops a compromised sibling subdomain from forging requests against `app.example.com`.
3. **Destructive actions:** as a final safety net on irreversible operations (deleting a tenant workspace or transferring billing ownership), require a deliberate confirmation value in the JSON body (such as the exact workspace slug) or fresh re-authentication.

## Verifying CSRF and CORS controls in CI

Add three fast HTTP integration tests to CI so a middleware refactor never opens a hole:

- **Cross-site mutation rejected:** send a cookie-authenticated `POST /api/projects` with `Sec-Fetch-Site: cross-site` and `Origin: https://evil.example` -> assert `403 Forbidden` and zero database rows created.
- **Simple form submission rejected:** send a cookie-authenticated `POST /api/projects` with `Content-Type: application/x-www-form-urlencoded` and valid same-origin headers -> assert `415 Unsupported Media Type`.
- **Untrusted CORS origin rejected:** send `GET /api/invoices` with `Origin: https://evil.example` -> assert `Access-Control-Allow-Origin` is absent (never `https://evil.example` and never `*` with `Access-Control-Allow-Credentials: true`).

> [!PRINCIPLE] Core principle
> Use CORS strictly to control who may read responses — never rely on it to stop state changes. Pair `SameSite=Lax` cookies with `Sec-Fetch-Site: same-origin`, exact `Origin` matching, and `application/json` enforcement on every cookie-authenticated mutation.
