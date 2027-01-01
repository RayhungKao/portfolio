---
title: "Automated security testing in CI: SAST, DAST and security e2e tests"
date: 2026-12-31
summary: Building a practical security testing pyramid across SAST, DAST, and security end-to-end tests, concrete bad-vs-fixed examples, and why breaking every new security control once proves your test actually guards the door.
series: web-security
order: 503
part: Verify, detect and respond
draft: false
---

**What you'll learn:** what Static Application Security Testing (SAST), Dynamic Application Security Testing (DAST), and security End-to-End (E2E) tests each catch and miss, how to wire OWASP ZAP and Semgrep into Continuous Integration (CI) without drowning in false positives, concrete bad-vs-fixed security tests for multi-tenant SaaS, and why you should deliberately break every new security control once to verify the test fails.

A security rule written in a wiki or pull request checklist decays within weeks as deadlines pile up and new engineers join. A security rule encoded as an automated test in CI stays enforced on every pull request forever.

## The security testing pyramid: SAST, DAST, and security E2E

Just like functional testing, automated security verification works best as a layered pyramid (matching [Defence in depth](/blog/defence-in-depth-three-stages)). Each layer inspects a different surface and has blind spots the other two cover:

| Layer | What it inspects | Typical tools | Speed & CI stage | What it catches best | Blind spots |
| --- | --- | --- | --- | --- | --- |
| **SAST** (Static) | Source code and Abstract Syntax Tree (AST) without running the app | Semgrep, CodeQL, ESLint security rules | Seconds; every push & PR | Unsafe sinks (`eval`, raw SQL concatenation, `dangerouslySetInnerHTML`, weak randomness) | Cannot verify runtime headers, reverse-proxy config, or multi-tenant business logic |
| **DAST** (Dynamic) | The running application over real HTTP | OWASP Zed Attack Proxy (ZAP) baseline scan | 1–3 min; PR or staging | Missing security headers (`CSP`, `HSTS`, `X-Content-Type-Options`), cookie flags, exposed debug paths | Cannot understand domain authorization rules or authenticated multi-step workflows |
| **Security E2E** | Real business flows against real auth, DB, and browser | Playwright, Cucumber, HTTP integration suites | 2–5 min; PR merge gate | Authorization bugs (IDOR `404`), CSRF `403`, SSRF blocking, CSP nonce checks, DB immutability triggers | Slower to run and pricier to maintain; should not duplicate fast unit-level checks |

No single layer replaces the others. **OWASP ZAP cannot know** that Tenant B must not read Tenant A's `project_id` — an **Insecure Direct Object Reference (IDOR)** — because a leaked JSON payload returns a perfectly valid `200 OK`. Conversely, **Semgrep cannot verify** that your reverse proxy or Next.js middleware actually emits `Strict-Transport-Security` (**HTTP Strict Transport Security (HSTS)**) or a valid **Content Security Policy (CSP)** nonce at runtime.

## SAST and DAST in practice (and taming false positives)

### SAST: catch dangerous sinks in seconds
SAST tools parse your code before it ever runs. For example, a Semgrep or ESLint rule can immediately block raw SQL string interpolation, `innerHTML` assignments, or using `Math.random()` for security tokens instead of `crypto.randomBytes()`.

```ts
// BAD: string interpolation invites SQL injection — flagged immediately by SAST
const row = await db.query(`SELECT * FROM projects WHERE id = '${req.params.id}'`);

// GOOD: parameterized query keeps data strictly separate from SQL syntax
const row = await db.query('SELECT * FROM projects WHERE id = $1 AND tenant_id = $2', [
  req.params.id,
  req.user.tenantId,
]);
```

The main operational trade-off with SAST is **false positives**. Enabling every noisy community ruleset on day one trains developers to ignore scanner warnings. Start with a high-signal baseline (such as Semgrep's `p/owasp-top-ten` or CodeQL default queries) plus custom repository rules tailored to your own frameworks — for instance, flagging any new `dangerouslySetInnerHTML` or raw SQL helper so a reviewer must explicitly approve it.

### DAST: verify the real HTTP response
DAST probes your running application the way an external scanner does. Wiring an **OWASP ZAP** baseline scan in CI against an ephemeral container (built from the pull request's code) catches regressions that never appear in source-level unit tests: a refactor that accidentally drops `Content-Security-Policy` or `X-Content-Type-Options: nosniff`, a session cookie missing `HttpOnly`, `Secure`, or `SameSite=Lax`, or an internal `/metrics` or `/debug` route accidentally exposed on the public listener.

## High-value security E2E tests for every SaaS app

Security E2E tests encode your **domain invariants** — the rules specific to your data model and trust boundaries. Always test both the authorized happy path and the unauthorized attack path:

```ts
// BAD: only verifies Tenant A can read their own project (misses IDOR completely)
test('owner can fetch project', async ({ request }) => {
  const res = await request.get(`/api/projects/${tenantAProject.id}`, {
    headers: { Cookie: tenantACookie },
  });
  expect(res.status()).toBe(200);
});

// GOOD: proves Tenant B cannot read or probe Tenant A's project (IDOR defence)
test('other tenant cannot read project (returns 404)', async ({ request }) => {
  const res = await request.get(`/api/projects/${tenantAProject.id}`, {
    headers: { Cookie: tenantBCookie },
  });
  expect(res.status()).toBe(404);
  expect(await res.text()).not.toContain(tenantAProject.name);
});
```

Six high-leverage security E2E invariants belong in almost every SaaS CI suite:

1. **Tenant isolation (IDOR):** create a resource as Tenant A; call every read, update, and delete endpoint with Tenant B's credentials and assert `404` (see [AuthN, AuthZ and IDOR](/blog/authn-authz-and-idor)).
2. **CSP nonce and Cross-Site Scripting (XSS) execution:** save a payload like `"><img src=x onerror="window.__xss=1">` into a project title, load the page in Playwright, and assert `window.__xss === undefined`, every `<script>` carries the response's CSP nonce, and zero CSP violations appear in the browser console (see [XSS from first principles](/blog/xss-from-first-principles) and [CSP nonce vs hash](/blog/csp-nonce-vs-hash)).
3. **Cross-Site Request Forgery (CSRF) rejection:** send state-changing requests (`POST`, `PATCH`, `DELETE`) with `Sec-Fetch-Site: cross-site` or a foreign `Origin` header and assert `403` (see [CSRF, CORS and SameSite](/blog/csrf-cors-and-samesite)).
4. **Webhook and origin validation:** call protected webhook endpoints without the shared origin secret or with an invalid **Hash-based Message Authentication Code (HMAC)** signature and assert rejection (see [Webhook security](/blog/webhook-security) and [Edge security layer](/blog/edge-security-layer)).
5. **Upload and Server-Side Request Forgery (SSRF) rejection:** upload a disguised HTML or SVG payload and attempt to fetch cloud metadata (`http://169.254.169.254/latest/meta-data/`) and assert both are blocked (see [Handling untrusted uploads](/blog/handling-untrusted-uploads) and [Preventing SSRF](/blog/preventing-ssrf)).
6. **Database immutability:** execute a raw SQL `UPDATE` or `DELETE` against append-only audit or version tables and assert the PostgreSQL trigger raises an exception (see [Database-level integrity](/blog/database-level-integrity)).

## Mutation-testing your security tests: break the control once

A passing security test can still be completely worthless. Common failure modes include hitting a typoed URL that always returns `404` anyway, asserting `status !== 200` when the server actually crashed with `500`, or testing against a mocked middleware that bypasses the real authorization layer.

Apply manual **mutation testing** to every new security test before merging:

1. Write the security test and confirm it passes against your hardened code.
2. **Deliberately break the security control once** with a small, compiling mutation — for example, drop `AND tenant_id = $2` from the SQL query, omit the `nonce` attribute on a `<script>` tag, or comment out the CSRF `Origin` check.
3. **Run the test and watch it fail for the exact right reason** (e.g., Tenant B receives `200` instead of `404`). If the test stays green while the vulnerability is open, the test is broken — fix the test first.
4. Restore the control and confirm the test returns to green.

## Operational trade-offs and keeping CI fast

Running every heavy browser and DAST check on every keystroke slows teams down and encourages bypassing CI. Design your pipeline in tiers:

- **Fast PR loop (~30–60 seconds):** SAST (Semgrep / ESLint), secret scanning (`gitleaks`), dependency audit, and fast unit/component security tests (URL allowlist parsing, JSON Web Token (JWT) expiry checks, schema validation).
- **Merge-blocking PR gate (~2–5 minutes):** security E2E tests running against real ephemeral PostgreSQL, Redis, and headless Chromium, plus OWASP ZAP baseline scan against the built app container.
- **Periodic pyramid refactoring:** whenever your E2E suite grows slow, move pure parsing or rendering assertions down to fast unit or component tests, keeping full browser and database E2E tests focused on real trust-boundary crossings.

> [!PRINCIPLE] Core principle
> Combine SAST for dangerous code patterns, DAST for HTTP and header hygiene, and security E2E tests for tenant isolation and business invariants — and break each control once to prove its test actually guards the door.
