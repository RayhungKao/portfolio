---
title: "Content Security Policy: why host allowlists fail and how Strict CSP works"
date: 2026-12-31
summary: Why traditional domain allowlists in script-src are easy to bypass, and what makes a CSP genuinely strict.
series: web-security
order: 202
part: Browser and frontend
draft: false
---

**What you'll learn:** what the `Content-Security-Policy` header tells the browser, why domain allowlists fail against modern XSS, the four directives that define a Strict CSP, and why trusting arbitrary tag managers breaks the whole policy.

A **Content Security Policy (CSP)** is an HTTP response header that lists what the browser is allowed to load and execute on a page. Its highest-value job is mitigating [XSS](/blog/xss-from-first-principles): even if an attacker manages to inject a `<script>` tag into your HTML, the browser refuses to execute it if it violates the policy.

## Why host allowlists fail

For years, the textbook CSP looked like this:

```http
Content-Security-Policy: script-src 'self' https://cdn.jsdelivr.net https://apis.google.com
```

The hidden assumption is that *every single file* served from those domains is safe to execute. In practice, large CDNs and third-party hosts serve JSONP endpoints, old libraries with gadget chains, or user-hosted packages. An attacker with an HTML injection bug simply loads a gadget from an allowed domain and bypasses the policy completely.

Allowlists are still useful as defence in depth for **non-script directives** (`img-src`, `font-src`, `connect-src`, `frame-src`, `form-action`), because those control where assets come from and where data can be sent. For `script-src`, Google and OWASP recommend moving to a **Strict CSP**.

## What makes a CSP "strict"

A Strict CSP replaces URL allowlists in `script-src` with cryptographic proof: either a **per-request nonce** or a **content hash**, combined with `'strict-dynamic'`:

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'nonce-R9k2xP7q==' 'strict-dynamic';
  style-src 'self' 'unsafe-inline';
  img-src 'self' blob: data:;
  font-src 'self';
  connect-src 'self';
  object-src 'none';
  base-uri 'self';
  form-action 'self';
  frame-ancestors 'none';
```

Four rules do the heavy lifting:

1. **Nonce or hash in `script-src`:** only scripts carrying the exact matching random nonce (for SSR) or matching SHA-256 hash (for SSG) can run. Inline event handlers (`onclick=...`) and `javascript:` URLs are blocked.
2. **`'strict-dynamic'`:** tells modern browsers to ignore host allowlists and trust any script *dynamically created* by an already-trusted script. This keeps legitimate framework code-splitting working without listing dozens of CDN domains.
3. **`object-src 'none'` and `base-uri 'self'`:** blocks legacy plugin embeds and prevents an attacker from injecting a `<base>` tag that hijacks relative script URLs.
4. **`frame-ancestors 'none'`:** prevents other sites from framing your app in clickjacking attacks.

## The third-party tag manager trap

`'strict-dynamic'` gives transitive trust: if you attach your nonce to a script, anything that script loads is also trusted. That creates a major trade-off with client-side tag managers like Google Tag Manager (GTM).

If you give GTM a nonce, any misconfiguration or compromised account inside the GTM dashboard can inject arbitrary JavaScript into every logged-in session — completely defeating Strict CSP. On sensitive apps, prefer first-party server telemetry or edge-side forwarding instead of injecting an unrestricted script loader into the browser.

> [!PRINCIPLE] Core principle
> Do not ask "which domains can run JavaScript?" Ask "which exact script tags did my application authorize?" Pair a nonce or hash with `'strict-dynamic'`, and never hand that trust to an unrestricted third-party script loader.
