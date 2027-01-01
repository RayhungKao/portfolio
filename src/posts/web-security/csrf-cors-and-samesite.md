---
title: "CSRF, CORS and SameSite: which requests actually come from your own pages"
date: 2026-12-31
summary: How browsers enforce cross-origin rules, why CORS does not stop CSRF, and the two-layer defence for cookie-authenticated mutations.
series: web-security
order: 205
part: Browser and frontend
draft: false
---

**What you'll learn:** the difference between CSRF and CORS, why a misconfigured `Access-Control-Allow-Origin` leaks private data, and how to combine `SameSite=Lax` with `Sec-Fetch-Site` and `Origin` header checks in your proxy.

Whenever a browser automatically attaches a session cookie, a subtle attack becomes possible: **Cross-Site Request Forgery (CSRF)**. A malicious page on `https://evil.example` tricks a logged-in user's browser into sending a request to `https://app.example.com/api/items/123`.

```html
<!-- Hidden on evil.example -->
<form action="https://app.example.com/api/items/123" method="POST">
  <input type="hidden" name="action" value="delete" />
</form>
<script>document.forms[0].submit()</script>
```

Because the request leaves the *victim's* browser, it looks normal unless your cookies and server check where it came from.

## CORS is not CSRF protection

Developers often confuse the two:

- **CSRF** is about stopping *unwanted state changes* triggered by another site.
- **CORS** (`Access-Control-Allow-Origin`) is about telling the browser *which other origins are allowed to read the response*.

A cross-site `POST` form submission does not even wait for a CORS preflight — the request reaches your server and executes the mutation even if the attacker cannot read the reply. And conversely, never set `Access-Control-Allow-Origin: *` alongside `Access-Control-Allow-Credentials: true` or blindly echo back the incoming `Origin` header, because that hands other sites permission to read private responses.

## Two-layer CSRF defence for modern browsers

For cookie-authenticated BFF routes (`/api/*`), stack two simple, stateless controls:

1. **Cookie attribute (`SameSite=Lax`):** modern browsers withhold the cookie on cross-site `POST`, `PATCH`, `PUT`, and `DELETE` requests, allowing it only on top-level safe navigations (clicking a link to your site).
2. **Server-side origin check on every non-`GET`/`HEAD` request:** reject requests marked cross-site by the browser's Fetch Metadata headers or carrying a mismatched `Origin`:

```ts
function isCrossSite(req: Request): boolean {
  if (req.headers.get('sec-fetch-site') === 'cross-site') return true;
  const origin = req.headers.get('origin');
  if (!origin) return false;
  const host = req.headers.get('x-forwarded-host') ?? req.headers.get('host');
  try {
    return new URL(origin).host !== host;
  } catch {
    return true;
  }
}
```

If `isCrossSite(req)` returns `true`, respond immediately with `403` before forwarding anything to the backend API.

## Add friction to destructive actions

As a final safety net on irreversible operations (like deleting an account or a workspace), require a deliberate confirmation value in the JSON body (such as the exact resource name) and reject simple `application/x-www-form-urlencoded` submissions.

> [!PRINCIPLE] Core principle
> Use CORS to control who may read responses, and pair `SameSite=Lax` cookies with `Sec-Fetch-Site` and `Origin` checks to stop cross-site state changes.
