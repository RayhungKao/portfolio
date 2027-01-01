---
title: "Secrets management: .env, git hooks, gitleaks and rotation"
date: 2026-12-31
summary: Why deleting a secret in a second commit never fixes a leak, OWASP secrets management rules, catching credentials with gitleaks, OIDC keyless deploys, and zero-downtime dual-key rotation.
series: web-security
order: 501
part: Verify, detect and respond
draft: false
---

**What you'll learn:** why removing a credential in a follow-up commit still leaves it exposed in git history, five OWASP-aligned rules for storing and validating secrets, how to eliminate static deploy keys with OpenID Connect (OIDC), how to catch leaks at both pre-commit and Continuous Integration (CI) gates with `gitleaks`, and how to rotate production keys without downtime using a dual-key window.

Once a real Application Programming Interface (API) key, database password, or signing secret hits a git repository, assume it is compromised — even on a private repository (see the [SaaS threat map](/blog/where-attacks-happen)). Automated bots scan public GitHub commits within seconds of a push, and private repositories are routinely cloned across developer laptops, CI runners, backup mirrors, and coding assistants.

## Why a follow-up commit never fixes a git leak

A common reflex after accidentally committing `.env` or hardcoding a cloud token is to delete the line and push a second commit titled `fix: remove secret`. That cleans up `HEAD`, not history.

```bash
# BAD: "cleanup" commit still leaves the credential readable in git history
git rm .env
git commit -m "fix: remove accidentally committed .env"
git push

# Anyone with read access can still extract the leaked key in one command:
git log -p -S "sk_live_"
```

Even rewriting history with `git filter-repo` or BFG Repo-Cleaner cannot erase copies that already left your machine — CI caches, pull request refs on GitHub, forked clones, or scraping bots. Following the **Open Worldwide Application Security Project (OWASP)** Secrets Management Cheat Sheet, deleting the string from git is hygiene; **rotating the credential at the provider is the actual fix**.

## Five rules for handling secrets

### 1. Commit `.env.example`, never `.env`
List every environment variable your application reads in `.env.example` with empty or clearly dummy values, and ignore `.env*` (except `.env.example`) in `.gitignore`. Pair this with a unit test in CI that scans your config loader and fails if code reads an environment variable missing from `.env.example`.

### 2. Fail fast on missing or malformed config
Never fall back to a hardcoded default secret (`process.env.JWT_SECRET ?? 'dev-secret'`) when an environment variable is missing. Validate all environment variables once at process startup using a strict schema:

```ts
// BAD: silent fallback lets production boot with a public, guessable signing key
const jwtSecret = process.env.JWT_SECRET ?? 'local-dev-secret';
const bypassAuth = process.env.AUTH_BYPASS === 'true';

// GOOD: fail fast on startup and forbid dev shortcuts in production
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  AUTH_BYPASS: z.enum(['true', 'false']).default('false'),
}).refine(
  (env) => !(env.NODE_ENV === 'production' && env.AUTH_BYPASS === 'true'),
  { message: 'AUTH_BYPASS must never be enabled in production' },
);

export const config = envSchema.parse(process.env);
```

This catches missing values, accidental surrounding quotes from copy-paste, short keys, and dangerous test flags before the server accepts a single request.

### 3. Isolate environments completely
Staging and production must share zero credentials: separate database users and passwords, separate object-storage buckets, separate OAuth client IDs and secrets, separate webhook signing keys, and separate analytics tokens. A leaked staging secret or a compromised staging container must never be able to read or mutate production tenant data.

### 4. Keep secrets out of logs and container images
Never bake credentials into a `Dockerfile` using `ENV` or `ARG` — both are preserved in image layers and visible via `docker history` or `docker inspect`.

```dockerfile
# BAD: secret is baked permanently into the container image layer
ARG STRIPE_SECRET_KEY
ENV STRIPE_SECRET_KEY=$STRIPE_SECRET_KEY

# GOOD: inject secrets only at runtime via your orchestrator or secret manager
# (no secret ENV/ARG lines in the Dockerfile at all)
```

At runtime, configure your structured logger and error tracker to redact sensitive headers (`Authorization`, `Cookie`, `x-api-key`, `x-origin-secret`) and raw request bodies so a crash dump never copies a live credential into a third-party log aggregator.

### 5. Use a secret manager and OIDC keyless deploys
Store runtime secrets in a dedicated secret manager — such as **AWS Secrets Manager**, **Google Cloud Secret Manager**, **HashiCorp Vault**, or a cloud **Key Management Service (KMS)** — with audit logging and least-privilege **Role-Based Access Control (RBAC)** so each service can read only the keys it owns.

Even better, eliminate static long-lived deploy keys in CI altogether by using **OpenID Connect (OIDC)** workload identity federation. Instead of saving an `AWS_SECRET_ACCESS_KEY` or service-account JSON file in GitHub Actions secrets, the CI runner requests a short-lived signed OIDC token from GitHub and exchanges it directly with your cloud provider for temporary credentials scoped to a specific repository, branch, and environment. If a token leaks, it expires in minutes rather than living forever.

## Catching leaks early with `gitleaks`

Wire a secret scanner such as `gitleaks` at **two independent gates** (matching [Defence in depth](/blog/defence-in-depth-three-stages)):

1. **Local pre-commit hook (fast feedback):** scans staged diffs on the developer's laptop and blocks the commit before a secret ever enters local git history.
2. **CI pull-request and history scan (hard enforcement):** runs on every pull request in CI so a bypassed hook (`git commit --no-verify`) or a misconfigured laptop cannot merge a secret into `main`.

If `gitleaks` flags a genuine credential, **never bypass the hook with `--no-verify`**. Remove the secret, commit the clean diff, and rotate the key immediately. If it flags a harmless test fixture (for example, a synthetic token format in a unit test), document it in `.gitleaksignore` or an inline allowlist comment so reviewers can verify it is not a live credential.

## Zero-downtime rotation: the dual-key pattern

Swapping a single secret environment variable in production often causes a brief outage: during a rolling deploy, half your servers hold the new key while the other half — or an external webhook sender — still use the old key.

```ts
// BAD: single active key breaks in-flight requests during a rolling deploy
function verifyWebhook(payload: string, sig: string): boolean {
  return timingSafeVerify(payload, sig, config.WEBHOOK_SECRET);
}

// GOOD: dual-key (expand-and-contract) window supports zero-downtime rotation
function verifyWebhook(payload: string, sig: string): boolean {
  const activeKeys = [
    config.WEBHOOK_SECRET_CURRENT,
    config.WEBHOOK_SECRET_PREVIOUS,
  ].filter(Boolean);

  return activeKeys.some((key) => timingSafeVerify(payload, sig, key));
}
```

Use this four-step order for both planned rotation and emergency leak remediation:

1. **Generate and stage:** create a new key at the provider, set it as `CURRENT`, and move the old key into `PREVIOUS` in your secret manager.
2. **Rolling deploy:** deploy so every running instance accepts both keys (while signing any new outbound requests with `CURRENT`).
3. **Revoke and contract:** revoke the old key at the provider, verify that requests signed with the old key fail, then remove `PREVIOUS` in the next deploy.
4. **Audit access logs:** inspect provider and application audit logs between the leak timestamp and the revocation timestamp for unexpected calls, new tokens, or data exports (see [Incident response and recovery](/blog/incident-response-and-recovery)).

## Operational trade-offs and CI verification

Centralized secret managers introduce a real operational trade-off: **latency and availability**. Fetching a secret from KMS or Secrets Manager on every incoming HTTP request adds network overhead and turns a cloud control-plane hiccup into an application outage. Fetch secrets at startup or cache them in memory with a bounded Time-to-Live (TTL) and graceful fallback to the last known good value during transient API errors. Similarly, keep local development ergonomic with an untracked `.env` populated from `.env.example` rather than forcing every developer to run a local Vault cluster just to execute unit tests.

To keep these rules enforced automatically in CI:
- Run `gitleaks` in both pre-commit hooks and every pull request workflow.
- Add a unit test verifying that every key read by your config module is declared in `.env.example`, and that startup validation rejects `AUTH_BYPASS=true` or short keys when `NODE_ENV=production`.
- Add a logging unit test that passes a mock `Authorization: Bearer secret-token` header through your request logger and asserts the serialized log output contains `[REDACTED]` and never the raw token.

> [!PRINCIPLE] Core principle
> Prevention is `.env.example`, strict startup validation, OIDC keyless deploys, and two-gate `gitleaks` scanning. Remediation is always dual-key rotation and provider log auditing — never a follow-up commit deleting the string.
