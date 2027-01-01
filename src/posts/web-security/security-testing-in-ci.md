---
title: "Automated security testing in CI: SAST, DAST and security e2e tests"
date: 2026-12-31
summary: Turning security requirements into automated checks that fail the build before a regression reaches production.
series: web-security
order: 503
part: Verify, detect and respond
draft: false
---

**What you'll learn:** what SAST, DAST, and security e2e tests each catch (and miss), how OWASP ZAP catches missing headers and CSP regressions, and why you should break every new security test once to prove it works.

A security rule written in a markdown doc decays over time. A security rule wired into CI stays enforced on every pull request forever.

## Three layers of automated security testing

| Test layer | What it inspects | Typical tool | What it catches best |
| --- | --- | --- | --- |
| **SAST** (Static) | Source code without running the app | Semgrep, CodeQL, ESLint security rules | Unsafe sinks (`eval`, raw SQL concatenation, weak crypto, unescaped HTML) |
| **DAST** (Dynamic) | The running app over HTTP | OWASP ZAP baseline scan | Missing headers (`CSP`, `HSTS`, `X-Content-Type-Options`), cookie flags, exposed paths |
| **Security e2e** | Real business flows with real auth/DB | Playwright / Cucumber / HTTP tests | Authorization bugs (IDOR `404`), CSRF `403`, SSRF rejection, immutability triggers, nonce checks |

No single tool replaces the others: **ZAP cannot know** that Account B shouldn't be able to read Account A's brand ID, and **SAST cannot verify** that your reverse proxy actually sets `Strict-Transport-Security` at runtime.

## Writing security e2e tests that stay trustworthy

High-value security tests to include in every web app's CI suite:

1. **Tenant isolation:** create a resource as Account A; call every endpoint with Account B's token → assert `404`.
2. **CSP nonce check:** load every route in a real browser and assert every `<script>` carries the response's CSP nonce (or valid hash on SSG routes) with zero CSP console errors.
3. **CSRF check:** send state-changing requests with `Sec-Fetch-Site: cross-site` or a foreign `Origin` → assert `403`.
4. **Origin & webhook checks:** call protected webhook paths without the origin secret or with a bad signature → assert rejection.
5. **Upload & SSRF checks:** upload a disguised HTML/SVG file and fetch `http://169.254.169.254/` → assert rejection.
6. **Immutability check:** execute a raw SQL `UPDATE` / `DELETE` against append-only tables → assert the database trigger raises an exception.

## Break every new test once

A security test that always passes might be testing the wrong URL or silently skipping an assertion. After writing a new security test, deliberately break the control once (drop the `AND account_id = $2` filter, remove the `nonce` attribute, disable the origin check), **watch the test fail**, then restore the fix.

> [!PRINCIPLE] Core principle
> Combine SAST for dangerous code patterns, DAST for HTTP and header hygiene, and security e2e tests for authorization and business invariants — and break each test once to prove it actually guards the door.
