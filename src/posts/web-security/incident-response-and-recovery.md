---
title: "Incident response and recovery: backups, key rotation and closing the loop"
date: 2026-12-31
summary: What to do in the first hour after a real security alert, why an untested backup is not a backup, and how postmortems harden CI.
series: web-security
order: 505
part: Verify, detect and respond
draft: false
---

**What you'll learn:** the four-step incident response sequence (contain, assess, recover, learn), why restore drills matter more than backup cron jobs, and how every incident feeds straight back into preventive tests.

When an alert fires at 2 a.m., you do not want to invent your process under pressure. A short, repeatable playbook turns panic into calm execution.

## Four steps when an alert fires

1. **Contain (stop the bleeding first):** block the abusive IP/path at the WAF, revoke compromised tokens or API keys, disable the affected feature flag, or roll back to the previous immutable container `image_sha`. Do not delete logs or wipe the affected container before saving evidence.
2. **Assess (find the blast radius):** using request IDs in your logs, edge WAF events, and database audit timestamps, answer *when did it start, which accounts were touched, and what data left?*
3. **Recover (restore cleanly):** patch the vulnerability, rotate every secret that could have been exposed (see [Secrets management](/blog/secrets-management)), and restore corrupted data from verified backups if needed.
4. **Learn (close the loop):** write a blameless postmortem documenting root cause, timeline, what worked, and what broke. Convert the attack into **two permanent artifacts**:
   - A **Stage 2 runtime rule** (WAF rule, rate limit, or validation check).
   - A **Stage 1 regression test** in CI so the exact same bug can never return.

## An untested backup is not a backup

Automated daily backups (such as `pgBackRest` writing encrypted full/differential backups and WAL archives to separate object storage like R2) give you point-in-time recovery (PITR). Yet backups fail silently more often than teams expect — wrong permissions, missing encryption key, or broken restore configs.

Practice a **non-destructive restore drill** on a schedule:

- Restore a real backup into a fresh temporary directory or isolated test database.
- Verify the database starts, row counts match, and application data is readable.
- Record the exact date, steps, and restore duration in your runbook so you know your real Recovery Time Objective (RTO).

## Keep an incident kit ready

Before you ever need it, know where five things live:

- How to **roll back** a deploy to a known-good SHA in under 5 minutes.
- How to **block traffic** or enable Under Attack mode at the CDN edge.
- How to **revoke** session tokens, API keys, and cloud IAM keys.
- How to **restore** PostgreSQL from encrypted off-host backups.
- Who to **notify** (affected users, providers, or regulators if personal data was exposed).

> [!PRINCIPLE] Core principle
> Measure readiness by what you have actually rehearsed. Test restores before you need them, contain before you investigate, and feed every postmortem back into CI as a permanent test.
