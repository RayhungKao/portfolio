---
title: "Security observability: what Grafana catches, what it misses, and where SIEM starts"
date: 2026-12-31
summary: Which attacks standard application metrics and logs already detect, concrete PromQL and LogQL security alerts, the four blind spots of observability stacks, how SIEM and WORM archives close the gap, and how to redact logs safely.
series: web-security
order: 504
part: Verify, detect and respond
draft: false
---

**What you'll learn:** which attacks an application observability stack (Prometheus, Loki, Grafana) can already detect, concrete alert queries to wire up on day one, the four blind spots where observability stops and a Security Information and Event Management (SIEM) system begins, and how to redact logs so monitoring never creates a second breach.

Once a SaaS application already ships structured logs and metrics to an observability stack — for example Grafana Cloud fed by OpenTelemetry or Grafana Alloy, Prometheus for metrics, and Loki for logs — a practical question comes up immediately: *can this double as our security monitoring?*

The honest answer is **yes, for roughly 60–70% of what a small team needs first — but observability is not a complete security detection and response platform.** Application observability was designed to answer *why is checkout slow?* or *which pod is throwing `500` errors?* Security monitoring has to answer a harder question: *is an adversary quietly probing our boundaries, running code in a user's browser, or escalating cloud privileges while our API returns `200 OK`?*

## What application observability already catches

If your API emits structured JSON logs and standard HTTP metrics, you can detect a large share of active web attacks without buying another vendor on day one. Five high-signal patterns deserve dedicated alerts:

1. **Spikes in `401`, `403`, and `404` rates:** A sudden burst of `401 Unauthorized` on `/api/auth/login` signals credential stuffing or brute-force sign-in attempts. A burst of `403 Forbidden` or `404 Not Found` from a single authenticated `tenant_id` across sequential project IDs is the classic fingerprint of Insecure Direct Object Reference (IDOR) scanning.
2. **Rate-limit triggers (`429 Too Many Requests`):** Sustained `429` responses reveal scraping, automated abuse loops, or denial-of-wallet attacks targeting expensive endpoints such as PDF rendering, image processing, or Large Language Model (LLM) generation.
3. **Boundary-rejection events:** Every security boundary in your [edge layer](/blog/edge-security-layer), Backend-for-Frontend (BFF), and API should emit a consistent structured event (for example `event="boundary_rejected"`) with a low-cardinality `reason` label: `invalid_origin_secret`, `invalid_webhook_signature`, `csrf_cross_site`, or `ssrf_blocked_cidr`.
4. **Integrity-mismatch alerts:** When your application verifies SHA-256 checksums on read from object storage (see [Database-level integrity](/blog/database-level-integrity)), even a *single* `integrity_mismatch` event is a page-worthy anomaly indicating storage corruption or unauthorized tampering.
5. **Third-party abuse anomalies:** Unexpected spikes in transactional email bounces, spam complaints, or outbound webhook failures often show up before users complain — signalling that an attacker is abusing your password-reset or invite endpoint as a spam relay.

### Concrete day-one alert queries

Good security alerts stay narrow enough to avoid alert fatigue while catching sustained probing within minutes.

```promql
# Prometheus (PromQL): alert on credential stuffing or auth brute force
# Fires when 401/403 responses on auth routes exceed 20/min over 5 minutes
sum by (route, status) (
  rate(http_requests_total{route=~"/api/auth/.*", status=~"401|403"}[5m])
) * 60 > 20
```

```logql
# Loki (LogQL): alert on repeated security boundary rejections
# Catches forged webhooks, CSRF blocks, origin bypasses, and SSRF probes
sum by (reason) (
  count_over_time(
    {service="api"} | json | event="boundary_rejected" [5m]
  )
) > 10
```

Pair every alert with a short runbook link explaining what the signal means, how to verify whether it is a bug or an attack, and which containment step to take first.

## Four blind spots of Grafana-style observability

Even with sharp PromQL and LogQL rules, an application observability stack leaves four structural blind spots open:

| Blind spot | Why your app stack misses it | What closes the gap |
| --- | --- | --- |
| **1. It observes; it does not block** | Metrics scrape every 15–60 seconds and alerts evaluate over 1–5 minutes. By the time a notification reaches Slack, an automated script has already sent thousands of requests. | Put a [Web Application Firewall (WAF), rate limits, and Strict CSP](/blog/edge-security-layer) in front so runtime blocking happens in milliseconds. |
| **2. Client-side attacks in the browser** | When a Strict Content Security Policy (CSP) blocks an injected `<script>`, the browser stops execution locally — your backend API never receives an HTTP request or writes a log line. | Configure CSP violation reporting (`Reporting-Endpoints` / `report-to`) and a frontend error tracker (such as Sentry) with personal data scrubbed. |
| **3. Host, container, and cloud runtime compromise** | If an attacker exploits a dependency flaw, pops a reverse shell, runs `curl \| sh`, or mines cryptocurrency inside a container, your Node.js HTTP logs stay completely quiet. | Add host/container runtime security (such as Falco for Linux syscall monitoring or AWS GuardDuty) plus cloud control-plane audit logs. |
| **4. Long-term immutable audit trails & cross-source correlation** | Observability logs usually expire after 14–30 days and can be altered or dropped by someone with admin credentials. App logs also cannot correlate a sudden cloud Identity and Access Management (IAM) key creation with a database dump. | Stream CDN WAF logs, cloud audit logs (such as AWS CloudTrail), database audit logs, and app logs into a **SIEM** backed by **Write-Once-Read-Many (WORM)** immutable storage. |

### Why WORM audit logs matter

If an attacker compromises an administrator account or a CI deploy role, one of their first moves is erasing tracks. Standard log indices are mutable or short-lived. **Write-Once-Read-Many (WORM)** storage — such as Amazon S3 Object Lock in compliance mode or Google Cloud Storage bucket retention locks — prevents *anyone*, including the cloud root account, from deleting or modifying archived audit logs before the retention window expires (typically 1–7 years depending on SOC 2, ISO 27001, or PCI-DSS requirements).

## Where SIEM starts: lean SaaS vs. regulated enterprise

A **Security Information and Event Management (SIEM)** platform does two things an observability stack does not: it normalizes security telemetry across *every* layer (edge CDN, identity provider, cloud IAM, database, endpoint, and application) into a common schema, and it runs cross-source correlation rules (for example, *"same IP triggered a WAF block, logged into an admin account from a new country, and exported 50,000 rows within 10 minutes"*).

You do not need a six-figure SIEM on day one, but you should know which capabilities belong at each stage:

| Capability | Lean / early SaaS standard | Larger / regulated enterprise standard |
| --- | --- | --- |
| **App metrics & structured logs** | Prometheus + Loki + Grafana with security alert rules | Full observability platform + dedicated security operations team |
| **Edge attack telemetry** | CDN Security Events dashboard (e.g. Cloudflare WAF events) | Continuous log streaming into SIEM |
| **Browser CSP & crash telemetry** | CSP `report-to` endpoint + Sentry (PII scrubbed) | Automated triage via Security Orchestration, Automation, and Response (SOAR) |
| **Cloud & IAM activity** | CloudTrail enabled; alerts on root login, IAM policy changes, and new access keys | Centralized CloudTrail + Virtual Private Cloud (VPC) Flow Logs + Security Hub |
| **Threat detection & retention** | Manual alert playbooks + 90-day S3/R2 archive | **SIEM** (Datadog Cloud SIEM, Microsoft Sentinel, Splunk) + multi-year WORM archive |

## Redaction pitfalls: never let monitoring create a leak

Logs are one of the easiest ways to accidentally leak secrets and Personally Identifiable Information (PII). Developers frequently pass `req` or `err` objects straight into a logger during debugging, silently shipping `Cookie` headers, `Authorization: Bearer ...` tokens, API keys, password-reset URLs, and customer emails into a third-party log store where dozens of engineers — or an attacker who compromises a single SaaS monitoring seat — can read them in plaintext.

```ts
// BAD: dumps Cookie, Authorization headers, and raw password/token fields into logs
logger.warn({ req, body: req.body }, 'auth failed');

// GOOD: log opaque IDs, low-cardinality reasons, and explicit redaction rules
const logger = pino({
  redact: {
    paths: [
      'req.headers.authorization',
      'req.headers.cookie',
      'req.headers["x-api-key"]',
      '*.password',
      '*.token',
      '*.secret',
    ],
    censor: '[REDACTED]',
  },
});

logger.warn(
  {
    event: 'boundary_rejected',
    reason: 'invalid_session',
    request_id: req.id,
    tenant_id: req.auth?.tenantId ?? null,
    route: req.routePath,
    status: 401,
  },
  'Rejected unauthenticated request',
);
```

Follow one strict rule for every log sink (Loki, Sentry, Datadog, or SIEM): **log IDs, event types, status codes, truncated hashes, and `request_id` correlation keys — never raw credentials, session cookies, tokens, or unnecessary personal data.** That gives you everything needed to reconstruct an incident timeline without turning your observability stack into a high-value target.

> [!PRINCIPLE] Core principle
> Observability tells you *that* something abnormal happened inside your application. Pair it with real-time blocking at the edge, browser CSP violation reporting, cloud IAM audit logs, strict log redaction, and — as scale and compliance requirements grow — a SIEM backed by WORM retention.
