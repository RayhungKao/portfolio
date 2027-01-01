---
title: "Security observability: what Grafana catches, what it misses, and where SIEM starts"
date: 2026-12-31
summary: Why standard metrics and log stacks cover a large slice of security monitoring for small teams, the four blind spots they leave open, and how industry-standard SIEM fills the gap.
series: web-security
order: 504
part: Verify, detect and respond
draft: false
---

**What you'll learn:** which attacks Grafana, Prometheus, and Loki can already detect, the four blind spots of application observability, and when a team needs CSP violation reporting, runtime security, or a full SIEM.

Once your app already ships logs and metrics to a stack like Grafana Cloud (Alloy + Prometheus + Loki), a fair question comes up: *can this double as our security monitoring?*

The honest answer: **yes, for roughly 60–70% of what a small team needs first — but it is not a complete security detection and response system.**

## What application observability already catches

With structured logs and basic HTTP metrics, you can alert on:

- **Spikes in `401` / `403` / `404` rates:** credential stuffing, brute-force sign-in attempts, or someone probing resource IDs (IDOR scanning).
- **Rate-limit triggers (`429`):** scraping, abuse loops, or denial-of-wallet attacks on expensive endpoints.
- **Boundary rejections:** `origin_refused`, invalid webhook signatures, CSRF `cross_site` blocks, or rejected SSRF URLs.
- **Integrity alerts:** SHA-256 mismatch when reading an asset or pack (`asset_corrupt`, `pack_corrupt`).
- **Third-party anomalies:** email bounce/complaint spikes that threaten sender reputation or signal abuse of sign-in emails.

## Four blind spots of Grafana-style observability

| Blind spot | Why your app stack misses it | What closes the gap |
| --- | --- | --- |
| **1. It observes; it does not block** | By the time an email alert fires, an attack has already been running for minutes | Put [WAF, rate limits, and Strict CSP](/blog/edge-security-layer) in front so runtime blocking happens in milliseconds |
| **2. Client-side attacks in the browser** | When Strict CSP blocks an injected `<script>`, the browser stops it silently — your backend API never receives a log | Add CSP violation reporting (`report-to` / `report-uri`) and a frontend error tracker (e.g. Sentry) |
| **3. Host and container runtime compromise** | If an attacker gets a shell via a dependency bug and runs `curl | sh` or a cryptominer, your Node.js app logs stay completely quiet | Use host/container runtime security (AWS GuardDuty, Falco, syscall monitoring) |
| **4. Long-term immutable audit & cross-source correlation** | Short log retention cannot support forensic investigations months later, and app logs do not see cloud IAM changes | Send CDN WAF logs, cloud audit logs (CloudTrail), DB audit logs, and app logs into a **SIEM** with immutable storage |

## Small team vs enterprise security monitoring

| Capability | Lean / early SaaS standard | Larger / regulated enterprise standard |
| --- | --- | --- |
| App metrics & structured logs | Grafana Cloud (Prometheus + Loki) with alert rules | Full observability platform + dedicated security team |
| Edge attack logs | Cloudflare Security Events dashboard | Streamed continuously into SIEM |
| Browser CSP / crash telemetry | CSP reporting endpoint + Sentry (PII scrubbed) | Integrated with SOAR triage |
| Cloud & IAM activity | AWS CloudTrail enabled (alert on root / IAM changes) | Centralized CloudTrail + VPC Flow Logs + Security Hub |
| Threat detection & correlation | Manual alert playbooks | **SIEM** (Datadog Cloud SIEM, Splunk, Sentinel) + WORM archive |

## Log safely so monitoring does not create a leak

Never write passwords, session tokens, API keys, `Cookie` headers, `Authorization` headers, or unnecessary personal data into Loki or Sentry. Log **IDs, event types, status codes, truncated hashes, and request IDs** — enough to trace an attack timeline without turning your log store into a target.

> [!PRINCIPLE] Core principle
> Observability tells you *that* something abnormal happened inside your app. Pair it with real-time blocking at the edge, browser CSP reporting, cloud audit logs, and — as scale and compliance grow — a dedicated SIEM.
