---
title: "Supply chain security: lockfiles, SHA-pinned CI actions and dependency audits"
date: 2026-12-31
summary: Reducing risk from the hundreds of third-party packages and CI actions you did not write.
series: web-security
order: 502
part: Verify, detect and respond
draft: false
---

**What you'll learn:** why `npm install` and mutable GitHub Action tags are supply-chain blind spots, how lockfiles and SHA pinning lock your builds down, and how to handle dependency updates sustainably.

Modern web apps run more third-party code than first-party code. A compromised npm package or hijacked CI action runs with full access to your build runner, secrets, and production deploy credentials.

## Lockfiles and reproducible installs

- Commit `package-lock.json` (or `pnpm-lock.yaml` / `yarn.lock`).
- Always run **`npm ci`** in CI and Docker builds instead of `npm install`, so the build installs the exact versions and integrity hashes recorded in the lockfile and fails on any mismatch.
- Keep dependencies lean: every new package you add is code you must keep patched and audited.

## Pin GitHub Actions to full commit SHAs

A mutable tag like `actions/checkout@v7` can be moved to a different commit if an upstream repository or token is compromised. Pin every action in `.github/workflows/*.yml` to its **full 40-character commit SHA** and leave the human-readable tag as a comment:

```yaml
- uses: actions/checkout@3d3c42e509b885e6a47e3717d63d4425c618a7f1 # v7.0.1
```

Give each workflow job the **minimum `permissions:`** it needs (typically `contents: read` for CI, elevating only in the specific job that pushes images or posts PR comments).

## Automated audits and batched updates

- Run `npm audit` (failing on high/critical vulnerabilities) in CI.
- Configure **Dependabot** or **Renovate** to group dependency updates (for example monthly per ecosystem) and open pull requests that must pass your full CI suite before merging.
- Verify major upgrades — especially framework and runtime updates like Node 22/24 or Next.js — on your test environment before promoting to production.

## Protect your deploy pipeline from direct pushes

- Enforce branch protection or repository rules so deploys run only from tested commits (for example, production deploys accepting only an immutable `image_sha` that already passed CI and succeeded on the test environment).
- Build container images **once** with an immutable git-SHA tag and promote the exact same image from test to production — never rebuild separately for prod.

> [!PRINCIPLE] Core principle
> Trust exact bytes, not floating names. Use `npm ci` with lockfiles, pin CI actions to commit SHAs, audit dependencies continuously, and promote immutable build artifacts.
