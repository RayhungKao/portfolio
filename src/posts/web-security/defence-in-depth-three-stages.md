---
title: "Defence in depth: prevent, block in real time, and detect and respond"
date: 2026-12-31
summary: The three-stage security loop that ties design, runtime enforcement, observability, and recovery together across the entire stack.
series: web-security
order: 103
part: The map
draft: false
---

**What you'll learn:** why no single security control is ever enough, the three stages of a complete security lifecycle (prevent, block in real time, detect and respond), and how modern teams turn every incident back into a test.

Every control fails eventually. A developer forgets to escape a string. A dependency ships a vulnerability. A rate-limit store restarts. **Defence in depth** assumes one layer will break and designs the next layer to catch it.

The cleanest way to organize those layers across a whole web application is a **three-stage loop**:

```text
  [1] Prevent (Shift Left)
          │   threat model, strict types, least privilege,
          │   SAST, secret scanning, security e2e tests in CI
          ▼
  [2] Block in real time (Runtime)
          │   WAF, rate limits, origin secrets, strict CSP,
          │   signature verification, DB triggers
          ▼
  [3] Detect and respond (Feedback loop)
          │   structured logs, metrics alerts, CSP reports,
          │   backups, key rotation, postmortem
          │
          └──── every real attack becomes a new rule & CI test ────┘
```

## Stage 1: Prevent before code ships

Prevention aims to keep bugs out of production entirely:

- **Design constraints:** `HttpOnly` cookies, immutable database triggers, separate API and BFF layers, zero inbound server ports.
- **Automated CI checks:** lockfile audits, SHA-pinned CI actions, secret scanners (`gitleaks`), static analysis (SAST), passive DAST scans (OWASP ZAP), and end-to-end security tests.

## Stage 2: Block in real time

When an attacker sends a bad request against production, prevention has already happened — now runtime controls must stop it in milliseconds without waking a human:

- **At the edge:** Cloudflare WAF managed rules, DDoS absorption, IP rate limiting, origin secret injection.
- **In the browser:** Strict CSP blocking unauthorized scripts; `SameSite` cookies preventing cross-site sends.
- **At the API and database:** schema validation, `Origin`/`Sec-Fetch-Site` checks, `WHERE account_id = $2`, webhook signature checks, and database triggers rejecting illegal mutations.

## Stage 3: Detect, respond, and close the loop

Blocking is not the end of the job. You need to know *that* someone tried, *what* they hit, and *how* to recover if a layer failed:

- **Observability:** metrics and log alerts (for example Prometheus and Loki in Grafana) watching spikes in `401`/`403`/`404`, `origin_refused`, or integrity mismatches.
- **Browser and cloud telemetry:** CSP violation reports, frontend error tracking, and audit logs (CloudTrail, WAF events).
- **Recovery:** tested database restores, documented credential rotation, and postmortems that feed new WAF rules and regression tests back into Stage 1.

## How this series maps to the three stages

| Part | Focus | Primary stage |
| --- | --- | --- |
| Part 2 | Browser and frontend (XSS, CSP, Nonce vs Hash, BFF, CSRF) | Prevent + Block |
| Part 3 | Identity, access and APIs (IDOR, OAuth 2.1, rate limits, webhooks) | Prevent + Block |
| Part 4 | Backend, data and edge (SSRF, uploads, DB triggers, tunnels) | Prevent + Block |
| Part 5 | CI verification, observability, incident response, and five traced attacks | Prevent + Detect & Respond |

> [!PRINCIPLE] Core principle
> Security is not a single wall. Prevent bugs before deploy, block attacks in real time at multiple layers, and turn everything you detect into a permanent test.
