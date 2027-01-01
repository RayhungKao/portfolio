---
title: "Handling untrusted uploads: MIME spoofing, polyglots and SVG traps"
date: 2026-12-31
summary: Why file extensions and Content-Type headers cannot be trusted, how SVGs hide XSS, and how content-addressed write-once storage protects integrity.
series: web-security
order: 402
part: Backend, data and edge
draft: false
---

**What you'll learn:** why accepting user files is harder than validating JSON, how to defend against disguised executables, SVG scripts, and image decompression bombs, and why serving uploads safely matters as much as validating them.

File uploads cross a dangerous boundary: users hand you raw binary bytes that your image processor will parse and another user's browser may later render.

## Five upload attacks to plan for

| Attack | How it works | Defence |
| --- | --- | --- |
| **MIME / extension spoofing** | Attacker renames `evil.html` or an executable to `logo.png` with `Content-Type: image/png` | Ignore extension and header; inspect the file's **magic bytes** (binary signature) |
| **Malicious SVG (Stored XSS)** | SVG is XML — it can embed `<script>`, `onload="..."`, or external `<image href="http://169.254.169.254/...">` | Parse and strictly sanitize SVG with an allowlist, rejecting scripts, event attributes, and external refs |
| **Decompression bomb (OOM)** | A tiny 50 KB compressed PNG expands to 50,000 × 50,000 px and crashes your Node/image worker | Enforce strict pixel limits *before* full decode, plus max upload bytes at the proxy |
| **Path traversal** | Filename `../../etc/passwd` tricks code that writes uploads by original filename | Never use user filenames as storage keys; store by **SHA-256 content hash** |
| **Polyglot / sniffing execution** | Browser interprets a disguised file as HTML/JS when served from your main origin | Set exact verified `Content-Type`, add `X-Content-Type-Options: nosniff`, and use `Content-Disposition: attachment` for downloads |

## Validate at both the proxy and the worker

1. **Proxy layer:** reject bodies larger than your limit (for example 10 MB) before buffering the entire file in memory.
2. **API ingestion:** sniff magic bytes, sanitize SVG (or convert unsupported raster formats deterministically to PNG), verify dimensions, and reject corrupt files clearly.
3. **Storage layer:** write objects to S3/R2 keyed by their **SHA-256 digest** with write-once semantics. If two users upload identical bytes, they share the same immutable ID safely.
4. **Read layer:** recompute the SHA-256 hash when serving files (or scrub asynchronously in high-scale setups) so silent corruption or storage tampering fails loudly (`500`) instead of serving altered bytes.

## Never serve raw uploads from your app origin if you can avoid it

Serving untrusted HTML or SVG directly from `app.example.com` puts it on the same origin as your user's session cookies. Either sanitize strictly + force `nosniff`, serve downloads as attachments, or host user-generated files on a separate cookieless domain.

> [!PRINCIPLE] Core principle
> Treat every uploaded file as hostile bytes. Check magic bytes instead of names, sanitize or re-encode risky formats like SVG, store by content hash, and serve with `nosniff` and safe headers.
