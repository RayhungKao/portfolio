---
title: "Where attacks happen: trust boundaries across browser, edge, server and storage"
date: 2026-12-31
summary: How to draw the trust boundaries in a modern web stack so you know what each request can reach and what you must verify at each hop.
series: web-security
order: 101
part: The map
draft: false
---

**What you'll learn:** what a trust boundary is, the five boundaries inside a modern web app, why every assumption across a boundary is a vulnerability waiting to happen, and how to use this map to prioritize security work.

Security bugs rarely come from broken cryptography. Most come from one component trusting data that crossed a boundary from a less-trusted component without checking it first.

## Five hops, five boundaries

Trace a typical request from a user's browser to your database:

```text
Browser  ──(1)──▶  Edge / CDN  ──(2)──▶  Web app (BFF)  ──(3)──▶  API  ──(4)──▶  DB / Object storage
                                                                  │
                                                                 (5)
                                                                  ▼
                                                          External services
```

Every arrow is a **trust boundary** — a line where the caller and the callee do not share the same identity, privileges, or ability to inspect each other.

| Boundary | What crosses it | What the receiver must never assume |
| --- | --- | --- |
| 1. Browser → Edge | HTTP requests, cookies, headers, form bodies, uploads | That the request came from your UI, is well-formed, or comes from a human |
| 2. Edge → Origin | Forwarded requests, client IP headers, TLS termination | That a request actually came through the edge rather than straight to your server IP |
| 3. Web app → API | Internal HTTP calls, session tokens, JSON payloads | That the browser-facing layer already caught every authorization or validation rule |
| 4. API → Storage | SQL queries, object keys, file bytes | That input cannot alter query syntax, overwrite immutable records, or serve corrupted bytes |
| 5. API → External services | Outgoing URL fetches, emails, webhooks, payment calls | That the remote server is fast, honest, or pointing at a public IP address |

## Two directions of risk

A common blind spot is thinking only about requests coming *in*. A modern backend is also a client — it fetches user-supplied URLs, parses uploaded images, and calls third-party APIs. Each outgoing hop is a boundary too.

The same goes for *non-browser callers* (webhooks, CLIs, mobile apps, AI agents). They often skip your web frontend entirely and hit the API directly, which means any security check that lives only in your browser UI or Next.js middleware does not protect them.

## Start from boundaries, not checklists

When reviewing a new feature, ask three questions before writing code:

1. Which trust boundaries does the data cross?
2. What is the worst thing an attacker can make this component do if the previous layer fails?
3. What proof (signature, schema check, role check, or hash) verifies the data right at the boundary?

> [!PRINCIPLE] Core principle
> Trust stops at the boundary. Every component verifies the identity, shape, and authorization of what it receives instead of assuming the previous hop already did.
