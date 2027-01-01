---
title: "Threat modelling without the bureaucracy: assets, attackers and blast radius"
date: 2026-12-31
summary: A lightweight four-step threat model you can run in fifteen minutes before shipping a feature.
series: web-security
order: 102
part: The map
draft: false
---

**What you'll learn:** the four questions that replace heavy security spreadsheets, how to think in terms of assets and blast radius, and how to separate launch blockers from hardening you can defer safely.

Teams often skip threat modelling because they picture week-long workshops and rigid matrices. For a small product or a new feature, a fifteen-minute pass with four plain questions catches most high-impact design mistakes before a line of code is written.

## The four questions

1. **What are we building?** Sketch the data flow on a whiteboard or in markdown: actors, endpoints, queues, storage, and external services (see [Where attacks happen](/blog/where-attacks-happen)).
2. **What is worth protecting?** List the concrete assets — session tokens, user emails, private files, immutable history, cloud credentials, billing state, compute budget (CPU/RAM/egress).
3. **What can go wrong?** Walk each trust boundary and ask how someone could abuse it: spoof an identity, tamper with data, read someone else's record, exhaust resources, or trick the server into calling an internal address.
4. **What do we do about it?** For each risk, pick one of four honest decisions: *mitigate* (fix the design), *contain* (limit the blast radius), *detect* (alert when it happens), or *accept* (write down why it is deferred and when to revisit).

## Think in blast radius

Not every bug has the same cost. A useful shortcut is ranking risks by **blast radius** — if this single flaw is exploited, how much breaks?

| Flaw | Blast radius | Priority |
| --- | --- | --- |
| Exposed database password or cloud IAM key | Entire product, all users, all history | Fix immediately before launch |
| Missing account filter on `GET /items/:id` (IDOR) | Every tenant's private data | Fix immediately before launch |
| SSRF reaching cloud metadata endpoint | Cloud credentials stolen from the host | Fix immediately before launch |
| Missing CSP header on a static marketing page with no user input | Low immediate risk, weaker defence in depth | Harden before wide launch |
| Occasional noisy crawler hitting a cached public page | Minor bandwidth | Monitor and rate-limit if needed |

## Document what you defer

Writing down deferred items is not an excuse to ignore security; it is how you keep priorities honest. When a small team decides to launch with a single server or defer a WAF custom rule, recording the accepted risk and its trigger for revisiting ("revisit when paying customers sign up") prevents forgotten gaps from becoming permanent blind spots.

> [!PRINCIPLE] Core principle
> Good threat modelling is short, concrete, and tied to a diagram. Focus first on flaws with the largest blast radius, and record every risk you knowingly defer.
