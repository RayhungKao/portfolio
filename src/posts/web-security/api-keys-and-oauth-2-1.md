---
title: "API keys and OAuth 2.1: designing safe non-browser access"
date: 2026-12-31
summary: How to separate interactive browser sessions from programmatic API keys and OAuth 2.1 flows used by CLIs, scripts, and AI agents.
series: web-security
order: 302
part: Identity, access and APIs
draft: false
---

**What you'll learn:** why browser session cookies should not be reused as API keys, how to design prefixable, revokable, scoped API keys, and when OAuth 2.1 + PKCE is required instead.

Once your API serves callers outside a browser — CLIs, CI pipelines, webhooks, or MCP servers for AI agents — you need credentials designed for machines and delegated tools.

## API keys done right

Never store raw API keys in the database or reuse a full-access web session token for scripts. A production API key design has five properties:

1. **Recognizable prefix:** format keys like `stl_live_<random>`. Secret scanners (`gitleaks`, GitHub Secret Scanning) can detect leaked prefixes instantly, and developers can tell test keys from production keys.
2. **High entropy, hash-only storage:** generate at least 256 bits of cryptographic randomness, display the plaintext key *once* at creation, and store only its SHA-256 hash in PostgreSQL.
3. **Least-privilege scopes:** allow keys restricted to `brands:read` or `checks:write` rather than full account deletion.
4. **Expiration and per-key revocation:** let users revoke one compromised integration without logging out their browser session.
5. **Independent rate limits and usage logs:** attribute requests to the `key_id` so one runaway script can be throttled cleanly.

## When to move from API keys to OAuth 2.1

API keys work well when a developer pastes a key into their own CI secret store. They fall short when a **third-party app or remote AI agent** wants to act on a user's behalf: asking users to copy-paste long-lived keys is bad UX and hard to scope.

**OAuth 2.1** (which consolidates OAuth 2.0 best practices) solves delegated access:

- **Authorization Code + PKCE is mandatory:** prevents authorization code interception even on public clients (CLIs, mobile apps, desktop agents).
- **Short-lived access tokens + rotated refresh tokens:** if a token leaks, it expires quickly and reusing a rotated refresh token triggers revocation.
- **Exact redirect URI matching:** stops open-redirect token theft.

## Comparing the three credential types

| Caller | Recommended credential | Stored in DB as |
| --- | --- | --- |
| Logged-in browser user | `HttpOnly` opaque session cookie via BFF | SHA-256 hash + idle expiry |
| User's own CLI / CI script | Scoped, prefixed API key (`Authorization: Bearer ...`) | SHA-256 hash + scopes + expiry |
| Third-party app / remote MCP client | OAuth 2.1 + PKCE access token | Signed short-lived JWT or hashed token |

> [!PRINCIPLE] Core principle
> Match the credential to the caller. Keep browser sessions, machine API keys, and delegated OAuth tokens separate, hashed at rest, narrowly scoped, and individually revokable.
