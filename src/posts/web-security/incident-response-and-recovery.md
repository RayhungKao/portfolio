---
title: "Incident response and recovery: backups, key rotation and closing the loop"
date: 2026-12-31
summary: Applying the NIST SP 800-61 incident response lifecycle to a SaaS stack, a concrete first-hour containment playbook, RPO/RTO and non-destructive PostgreSQL restore drills, and turning postmortems into permanent CI tests.
series: web-security
order: 505
part: Verify, detect and respond
draft: false
---

**What you'll learn:** how to apply the NIST SP 800-61 incident response lifecycle to a modern SaaS team, a minute-by-minute first-hour containment playbook, how to define Recovery Point Objective (RPO) and Recovery Time Objective (RTO) with non-destructive restore drills, and how every postmortem feeds back into permanent CI regression tests.

When a high-severity security alert fires at 2 a.m., nobody writes their best engineering plan under adrenaline. Teams that recover cleanly do not rely on heroics — they follow a short, rehearsed playbook that separates **stopping the bleeding** from **investigating the root cause**.

## The NIST SP 800-61 incident response lifecycle

The industry benchmark for handling security incidents is the **National Institute of Standards and Technology (NIST) Special Publication (SP) 800-61** incident response lifecycle. It organizes every incident into four continuous phases:

1. **Preparation:** Build the logging, alerting, off-host backups, key-rotation runbooks, and access controls *before* an incident happens.
2. **Detection and Analysis:** Validate alerts from your [observability and SIEM stack](/blog/security-observability-and-siem), determine scope and severity, and preserve forensic evidence.
3. **Containment, Eradication, and Recovery:** Stop active abuse, remove the root cause or compromised credentials, and restore clean services from verified builds and backups.
4. **Post-Incident Activity:** Run a blameless postmortem and turn lessons learned into automated controls so the same class of failure cannot repeat.

For a small or mid-sized SaaS team, that lifecycle translates directly into a concrete first-hour playbook.

## The first-hour containment playbook

When a real alert fires — such as a spike in cross-tenant `404` probing, unexpected cloud Identity and Access Management (IAM) key creation, or an `integrity_mismatch` on object storage — execute these four blocks in order:

### Minutes 0–10: Triage and preserve evidence
- **Confirm the signal:** Check whether the alert is a true security event or a broken deploy (for example, a frontend release sending malformed headers).
- **Start a single incident timeline:** Open one dedicated channel or incident document and assign an Incident Commander (even on a two-person team, one person coordinates while the other executes).
- **Snapshot before wiping:** Never restart a compromised container or truncate logs before capturing evidence. Export relevant log slices, edge Web Application Firewall (WAF) events, running process lists, and the deployed container image digest (`image_sha`) to an isolated location.

### Minutes 10–25: Contain (stop the bleeding first)
- **Block at the edge:** Apply a CDN WAF rule blocking the offending IP range, ASN, or abused path, or toggle Under Attack mode to challenge automated traffic.
- **Cut compromised access:** Revoke suspect session tokens, API keys, webhook secrets, or cloud IAM credentials immediately.
- **Isolate the blast radius:** Disable the affected feature flag, put high-risk write endpoints into maintenance mode, or roll back the application to the last known-good immutable container `image_sha`.

### Minutes 25–45: Assess the blast radius
Using `request_id` correlation keys across your edge WAF logs, API structured logs, and database audit timestamps, answer four concrete questions:

1. **When** did the first anomalous request arrive?
2. **Which** `tenant_id` accounts, projects, or records were read or modified?
3. **What** data left the system (response byte counts, export endpoints, or object-storage downloads)?
4. **How** did the attacker enter (stolen credential, unpatched dependency, missing authorization check, or leaked secret)?

### Minutes 45–60: Eradicate, rotate, and notify
- **Patch the entry point:** Ship a targeted fix through your normal CI pipeline — never hot-edit production files over SSH, which breaks reproducibility and auditability.
- **Rotate every secret in the blast radius:** Follow zero-downtime dual-key rotation where possible (issue new key → deploy → revoke old key), or revoke immediately when active compromise is confirmed (see [Secrets management](/blog/secrets-management)). Include database passwords, JWT signing keys, webhook secrets, and third-party API keys.
- **Trigger notification clocks:** If Personally Identifiable Information (PII) or customer credentials were exposed, start your legal and customer communication process immediately. Regulations such as the General Data Protection Regulation (GDPR) mandate notifying supervisory authorities within **72 hours** of becoming aware of a personal data breach.

## RPO, RTO, and why an untested backup is not a backup

Every recovery plan rests on two measurable numbers:

- **Recovery Point Objective (RPO):** The maximum amount of data loss your business can tolerate, measured in time (for example, an RPO of 5 minutes means you can lose at most the last 5 minutes of writes).
- **Recovery Time Objective (RTO):** The maximum time allowed to bring the service back online after a disaster (for example, an RTO of 30 minutes).

Automated daily database dumps alone give you an RPO of up to 24 hours. To reach a low RPO, modern PostgreSQL stacks combine encrypted full/differential backups with continuous **Write-Ahead Log (WAL)** archiving — using tools such as `pgBackRest` or a managed database's **Point-in-Time Recovery (PITR)** — written to **off-host object storage** in a separate cloud account or with Write-Once-Read-Many (WORM) object locks. Isolating backup credentials matters: if an attacker or ransomware gains write access to your primary environment, they must *not* be able to delete your backup bucket.

Yet backups fail silently far more often than teams realize: expired encryption keys, misconfigured IAM write-only permissions, missing WAL segments, or a major PostgreSQL version mismatch that breaks restore scripts. **An untested backup is an assumption, not a backup.**

### Non-destructive restore drill checklist

Run this drill on a fixed cadence (monthly or quarterly) against an isolated environment so production is never touched:

1. **Provision an isolated target:** Spin up a clean temporary container or staging database instance with zero network path to production.
2. **Pull from off-host storage:** Fetch the latest encrypted base backup and WAL archive using the exact runbook credentials an on-call engineer would use at 2 a.m.
3. **Replay to a specific timestamp:** Execute a Point-in-Time Recovery to a target timestamp (for example, 10 minutes before the drill started) and start a stopwatch.
4. **Verify database health and integrity:** Confirm PostgreSQL starts cleanly without WAL errors, check row counts on core tables (`tenants`, `projects`, `audit_events`), and run a read/write application smoke test against the restored instance.
5. **Measure and update the runbook:** Stop the clock and record the actual **measured RTO**, **measured RPO**, exact command transcript, and any drift between the runbook and reality.
6. **Tear down cleanly:** Destroy the temporary database and verify no production secrets or PII remain on scratch disks.

```bash
# Example non-destructive pgBackRest PITR drill into a scratch data directory
pgbackrest --stanza=prod-db \
  --type=time \
  --target="2026-12-31 02:00:00+00" \
  --pg1-path=/tmp/pitr-drill-data \
  --delta restore
```

## Closing the loop: turning postmortems into CI tests

An incident is not finished when the graphs turn green. Within 48 hours of recovery, write a **blameless postmortem** covering the timeline, root cause, blast radius, what worked, and what broke. Focus on system gaps rather than blaming individuals — engineers hide mistakes in blame cultures, which guarantees the next incident takes longer to detect.

Every security postmortem must produce **two permanent engineering artifacts**:

1. **A Stage 2 runtime guard:** A WAF rule, stricter rate limit, schema validation check, or alerting threshold that narrows the live attack surface immediately.
2. **A Stage 1 regression test in CI:** A unit, API integration, or browser end-to-end test reproducing the exact attack payload or broken authorization path (see [Security testing in CI](/blog/security-testing-in-ci)) so that the same vulnerability can never be reintroduced in a future refactor.

## Keep a 5-item incident kit ready

Before you ever get paged, verify that every on-call engineer knows the exact URL or command for five actions:

| Action | Readiness check |
| --- | --- |
| **1. Roll back a deploy** | Revert to a known-good immutable `image_sha` in under 5 minutes without rebuilding from scratch. |
| **2. Block traffic at the edge** | Toggle CDN WAF rules, IP/path blocks, or Under Attack mode with pre-tested credentials. |
| **3. Revoke compromised credentials** | Invalidate user sessions, rotate API/webhook secrets, and disable cloud IAM keys via documented runbooks. |
| **4. Restore database and storage** | Execute a rehearsed off-host PITR restore with a measured RTO. |
| **5. Notify stakeholders** | Maintain up-to-date contacts for customers, upstream providers, legal counsel, and regulatory breach portals. |

> [!PRINCIPLE] Core principle
> Measure incident readiness by what you have actually rehearsed. Preserve evidence before wiping, contain before investigating, drill non-destructive restores to know your real RTO, and convert every postmortem into a permanent CI regression test.
