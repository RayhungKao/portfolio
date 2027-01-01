---
title: "API keys and OAuth 2.1: designing safe non-browser access"
date: 2026-12-31
summary: Why browser session cookies must never be reused by CLIs or AI agents, how to build prefixed, hashed, scoped API keys with constant-time lookup, when to adopt OAuth 2.1 + PKCE (RFC 7636) with refresh token rotation, and how to test credential boundaries in CI.
series: web-security
order: 302
part: Identity, access and APIs
draft: false
---

**What you'll learn:** why interactive browser sessions should never be reused as programmatic credentials, the five properties of a production-grade API key system (with concrete TypeScript and SQL), when to adopt OAuth 2.1 and PKCE (RFC 7636) for delegated access, how refresh token rotation catches theft, and what credential tests to enforce in CI.

Browser sessions protected by `HttpOnly` cookies and a **BFF (Backend for Frontend)** are built for humans clicking through a web app (see [Cookies, tokens, and BFF](/blog/cookies-tokens-and-bff)). Once your SaaS serves non-browser callers — **CLIs (Command-Line Interfaces)**, **CI (Continuous Integration)** pipelines, scheduled sync scripts, or **MCP (Model Context Protocol)** servers for AI agents — those callers have no browser cookie jar and no interactive sign-in screen.

Reusing a web session token for machines creates a high-impact failure mode: **attackers target leaked credentials in git history, CI build logs, or compromised third-party integrations**. If a leaked token carries full interactive tenant privileges, has no expiration, and cannot be revoked independently, an attacker can replay it offline indefinitely — bypassing browser protections and **MFA (Multi-Factor Authentication)** in a single `curl` call.

## Production API keys: five non-negotiable properties

API keys are the right tool when a developer creates a credential for **their own** CLI, Terraform provider, or CI runner. Never store plaintext keys in your database or hand out unscoped "master keys." A production API key design has five properties:

1. **Recognizable, environment-scoped prefix:**
   Format keys as `app_live_<random>` for production and `app_test_<random>` for staging. Secret scanners such as `gitleaks` and GitHub Secret Scanning match high-signal prefixes automatically and can alert or auto-revoke leaked keys within seconds. Developers also stop accidentally pasting production keys into local `.env` files.
2. **High entropy with hash-only storage:**
   Generate at least 256 bits of cryptographic randomness (`crypto.randomBytes(32)`), display the full plaintext key **exactly once** at creation, and store only its **SHA-256 (Secure Hash Algorithm 256-bit)** digest alongside a short lookup prefix. Unlike low-entropy human passwords — which require slow memory-hard hashing like `Argon2id` or `bcrypt` to resist offline brute-force — a 256-bit uniformly random key cannot be brute-forced, so fast `SHA-256` keeps per-request API latency near zero.
3. **Least-privilege scopes:**
   Restrict each key to explicit permissions such as `projects:read` or `invoices:write` instead of full tenant deletion or billing access. Enforce scopes at every route handler alongside `tenant_id` isolation (see [Authentication vs authorization](/blog/authn-authz-and-idor)).
4. **Expiration and independent per-key revocation:**
   Support optional `expires_at` dates and immediate `revoked_at` timestamps so a user can revoke one compromised CI runner without logging out their browser session or breaking other integrations.
5. **Per-key attribution and rate limits:**
   Record `key_id` in audit logs and key your rate limiter on `key_id` so one runaway script can be throttled and traced cleanly without impacting the rest of the tenant.

### Bad vs fixed: storing and verifying API keys

```ts
// BAD: plaintext key stored in DB, compared with string equality, unscoped
const row = await db.query(
  'SELECT tenant_id FROM api_keys WHERE raw_key = $1',
  [token],
);
```

If an attacker obtains a read-only database dump or SQL injection read access, every customer's live API key is immediately usable. Instead, store only the prefix and SHA-256 hash, and compare digests in constant time (`crypto.timingSafeEqual`) to prevent timing side-channel leaks:

```ts
// GOOD: prefix lookup + SHA-256 hash + constant-time comparison + revocation/expiry
import crypto from 'node:crypto';

export function generateApiKey(env: 'live' | 'test') {
  const secret = crypto.randomBytes(32).toString('base64url');
  const prefix = `app_${env}_${secret.slice(0, 8)}`;
  const plaintext = `app_${env}_${secret}`;
  const keyHash = crypto.createHash('sha256').update(plaintext).digest();
  return { prefix, plaintext, keyHash }; // return plaintext once; persist prefix + keyHash
}

export async function verifyApiKey(bearerToken: string, requiredScope: string) {
  const prefix = bearerToken.slice(0, 17); // e.g. "app_live_" (9) + 8 chars
  const row = await db.query(
    `SELECT id, tenant_id, key_hash, scopes, expires_at, revoked_at
     FROM api_keys
     WHERE key_prefix = $1`,
    [prefix],
  );
  const key = row.rows[0];
  if (!key || key.revoked_at || (key.expires_at && key.expires_at < new Date())) {
    return null;
  }

  const candidateHash = crypto.createHash('sha256').update(bearerToken).digest();
  if (!crypto.timingSafeEqual(candidateHash, key.key_hash)) {
    return null;
  }
  if (!key.scopes.includes(requiredScope)) {
    throw new ForbiddenError(`Missing scope: ${requiredScope}`);
  }
  return { keyId: key.id, tenantId: key.tenant_id };
}
```

Notice the distinction in status codes: an invalid, expired, or revoked key returns `401 Unauthorized`, while a valid key missing `invoices:write` returns `403 Forbidden`.

## When API keys break down: OAuth 2.1 and PKCE

API keys work well when a developer pastes a key into their own CI secret store. They break down the moment a **third-party SaaS integration, mobile app, or remote AI agent** wants to act on a user's behalf:

- Asking non-technical users to copy-paste long-lived API keys into another vendor's form is poor UX and encourages over-broad keys.
- You have no standardized consent screen showing which scopes the third party requested, and no automatic short-lived token expiration.

**OAuth 2.1** (the IETF draft consolidating a decade of OAuth 2.0 security best practices) solves delegated access by removing legacy footguns — specifically the **Implicit Grant** (which leaked tokens in URL fragments) and the **ROPC (Resource Owner Password Credentials)** grant — and mandating four strict controls:

1. **Authorization Code + PKCE (RFC 7636) is mandatory for all clients:**
   **PKCE (Proof Key for Code Exchange)** protects public clients (CLIs, desktop apps, mobile apps, and remote MCP clients that cannot safely hide a static `client_secret`) from authorization code interception:
   - Before redirecting the user to `/oauth/authorize`, the client generates a high-entropy random string `code_verifier` and computes `code_challenge = BASE64URL(SHA256(code_verifier))`.
   - The client sends `code_challenge` and `code_challenge_method=S256` on the authorization request.
   - When the authorization server redirects back with `?code=abc123`, the client exchanges `code` **plus the original `code_verifier`** at `POST /oauth/token`.
   - Even if a malicious local app or browser extension intercepts `code=abc123` from the redirect, it cannot compute `code_verifier` from the SHA-256 challenge, so the token exchange fails.
2. **Short-lived access tokens + Refresh Token Rotation:**
   Keep access tokens short-lived (5–15 minutes). Issue a new refresh token on every refresh call and mark the previous refresh token as spent. If a spent refresh token is ever replayed — a strong signal that an attacker stole and used it — **revoke the entire token family immediately** so both the attacker and the compromised session are cut off.
3. **Exact `redirect_uri` matching:**
   Compare the requested `redirect_uri` byte-for-byte against the client's registered allowlist. Wildcard or prefix matching (`https://partner.example/*`) lets attackers chain an open redirect on the partner domain to steal authorization codes.
4. **Never pass tokens in URL query strings:**
   Require `Authorization: Bearer <token>` headers only. Tokens in query strings leak into proxy logs, browser history, and `Referer` headers.

## Comparing the three credential types

| Caller | Recommended credential | Storage in DB | Lifetime & revocation |
| --- | --- | --- | --- |
| Logged-in browser user | `HttpOnly`, `SameSite=Lax` opaque session cookie via BFF | SHA-256 hash + idle & absolute expiry | Short idle timeout; revocable per device |
| User's own CLI / CI pipeline | Prefixed, scoped API key (`app_live_...`) via `Authorization: Bearer` | `key_prefix` + SHA-256 `key_hash` + `scopes` | Optional expiry; instant per-key revocation |
| Third-party app / remote MCP client | OAuth 2.1 Authorization Code + PKCE (`S256`) | Hashed refresh token family + short-lived access token (**JWT (JSON Web Token)** or opaque) | 5–15 min access token; rotation + reuse revocation |

## Verifying credential boundaries in CI

Automate four security assertions in your CI API test suite so regressions never slip into production:

1. **One-time plaintext guarantee:** create an API key, verify the creation response returns `app_live_...`, then call `GET /v1/api-keys` and assert the response contains only `id`, `key_prefix`, `scopes`, and `last_used_at` — never the plaintext or hash.
2. **Scope and revocation enforcement:** call `POST /v1/invoices` with a `projects:read`-only key and assert `403`; revoke a valid key and assert subsequent calls immediately return `401`.
3. **PKCE enforcement:** attempt `POST /oauth/token` with a valid authorization code but a missing or wrong `code_verifier`, and assert `400 invalid_grant`.
4. **Refresh token reuse detection:** replay a previously rotated refresh token and assert that the server rejects it (`400 invalid_grant`) and invalidates the active token family.

> [!PRINCIPLE] Core principle
> Match the credential to the caller. Keep browser sessions, machine API keys, and delegated OAuth 2.1 tokens strictly separate — prefixed for secret scanning, hashed at rest, narrowly scoped, short-lived or individually revokable, and proven with automated CI tests.
