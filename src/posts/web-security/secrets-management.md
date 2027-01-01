---
title: "Secrets management: .env, git hooks, gitleaks and rotation"
date: 2026-12-31
summary: Keeping credentials out of git history, separating test and production secrets, and rotating leaked keys without downtime.
series: web-security
order: 501
part: Verify, detect and respond
draft: false
---

**What you'll learn:** why deleting a secret in a second commit does not remove it from git, how to catch leaks before they leave your laptop, and how to separate and rotate environment secrets safely.

Once a real API key, database password, or private token hits a git repository, assume it is compromised — even on a private repo. Bots scan public commits within seconds, and private repos get cloned across laptops, CI runners, and coding tools.

## Five rules for handling secrets

1. **Commit `.env.example`, never `.env`.** List every environment variable the code reads in `.env.example` with empty values, and add a unit test that fails if code reads an undocumented variable.
2. **Fail fast on missing or malformed config.** Validate environment variables at process startup (reject missing values, accidental quotes, or test hooks enabled in production).
3. **Separate test and production completely.** Different database passwords, different object-storage buckets, different OAuth clients, different webhook secrets, and different analytics tokens. A leak in staging must never touch production.
4. **Never log secret values.** Redact `Authorization`, `Cookie`, `x-origin-secret`, and raw request bodies from application logs and error trackers.
5. **Store deployment secrets in a dedicated secret manager** (GitHub Environments, AWS Secrets Manager, or encrypted deploy config) — never inside container images or `Dockerfile` `ENV` lines.

## Catching leaks early with `gitleaks`

Wire a secret scanner (`gitleaks`) in **two places**:

- **Local pre-commit hook (fast feedback):** blocks commits containing keys before they enter local history.
- **CI full-history scan:** scans the repo history on every pull request in case someone bypassed a local hook.

If a hook flags a real secret, **do not bypass it with `--no-verify`**. Remove the secret, commit the clean version, and **rotate the credential immediately**.

## Rotating a leaked key cleanly

Deleting a line from git is cleanup, not remediation. Real remediation follows a short order:

1. **Create a new key** at the provider and update the secret store.
2. **Deploy** so running instances use the new key (briefly supporting both keys if zero-downtime is required, such as origin secrets or webhook signing keys).
3. **Revoke the old key** at the provider and confirm requests with the old key fail.
4. **Audit provider logs** for any unexpected activity between leak time and revocation time.

> [!PRINCIPLE] Core principle
> Prevention is `.env.example` plus pre-commit `gitleaks`. Remediation is always key rotation — never just a follow-up commit deleting the string.
