---
title: "Browser workers: what crosses the boundary, scope and updates"
date: 2026-10-18
summary: "What a copy and a transfer cost when data crosses to a Web Worker, and the scope, update and HTTPS rules that trip people up with Service Workers."
series: web-frontend
order: 307
part: The toolchain
draft: false
---

**What you'll learn:** what happens to data that crosses to a Web Worker, when to transfer instead of copy, and the rules that trip people up with Service Workers.

[Web Worker vs Service Worker](/blog/web-worker-vs-service-worker) explains why there are two. This article covers the parts that surprise people when they use them.

## What crosses the boundary: clone or transfer

A message between the page and a Web Worker is **structured cloned**: copied, not shared. That has limits and a cost.

- Functions and DOM nodes cannot be cloned at all — passing them throws a `DataCloneError`. Class instances do not throw, but they silently lose their prototype and arrive as plain objects without methods.
- Copying a large value takes time and memory on both sides.

For big binary data, **transfer** it instead. The memory moves to the worker without copying, and the sender loses it.

![Structured clone copies; a transfer moves](diagram:clone-vs-transfer)

```ts
const buffer = new ArrayBuffer(8 * 1024 * 1024)
worker.postMessage({ buffer }, [buffer])   // the second argument lists what to transfer
console.log(buffer.byteLength)             // 0: it now belongs to the worker
```

Typical transferables are `ArrayBuffer`, `ImageBitmap`, `OffscreenCanvas` and `MessagePort`. Example: an 8 MB image buffer sent to a worker for filtering is copied by default; transferring it costs almost nothing.

## Shared memory: `SharedArrayBuffer` and `Atomics`

When threads must read and write the same bytes without transferring ownership back and forth (for example, audio DSP, video codecs, or WebAssembly multithreading), use `SharedArrayBuffer` paired with `Atomics` for lock-free synchronization. Because of Spectre-class side-channel mitigations, browsers only expose `SharedArrayBuffer` under **Cross-Origin Isolation**, which requires two HTTP response headers on the document:

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

(Where third-party subresources cannot send `Cross-Origin-Resource-Policy` headers, `credentialless` can replace `require-corp`.) The trade-off is strict isolation: third-party iframes, embeds, and cross-origin OAuth popups that rely on `window.opener` can break unless configured to cooperate.

## Messages are plumbing; a library can hide it

Raw workers talk through `postMessage`, so every call needs a message format, a way to match replies to questions, and error handling. Comlink is a 1.1 kB library that wraps `postMessage` so you call the worker's functions as if they were local, with `await` (and `Comlink.transfer(value, [buffer])` when you still want zero-copy transfers). The alternative is writing the messages yourself, which is fine for one or two message types and tedious beyond that.

## Service Worker rules that trip people up

- **Scope.** A Service Worker controls the pages at or below the folder it is served from. `/sw.js` can control the whole site; `/app/sw.js` controls only `/app/*`. A worker cannot widen its own scope unless the server explicitly sends a `Service-Worker-Allowed` response header, which is why it usually lives at the root.
- **Never cache `sw.js` as immutable.** Browsers detect Service Worker updates by doing a byte-for-byte comparison of the worker script. Serve `sw.js` with `Cache-Control: no-cache` and keep its filename stable — never give it a content hash or `max-age=31536000, immutable`, or clients can stay stuck on an old worker until the cache expires.
- **Test the production build.** Service Worker setups are often switched off in development, so caching is not active there. Verify with a production build and check Application → Service Workers in the browser's developer tools.
- **Update behaviour.** A new worker installs but waits until old pages close, unless you call `skipWaiting`. Decide what you want, and what to tell the user.
- **HTTPS only.** Service Workers register only on HTTPS or `localhost`, so testing from a LAN IP address fails.

## Do not write the caching by hand

Caching logic is where most bugs come from, so most projects use a library. Workbox is Google's. Serwist is a maintained fork of Workbox, created after Workbox's development stalled, with packages for Next.js, Vite, webpack, Nuxt and SvelteKit. `vite-plugin-pwa` is a Vite plugin that uses Workbox, either generating the worker (`generateSW`, the default) or injecting a precache list into one you write (`injectManifest`). For Next.js, check Serwist's current documentation for your bundler, because the setup differs between webpack and Turbopack and the documentation may not say whether it works with `output: 'export'`. Test before you depend on it.

## Background Sync

Background Sync lets a Service Worker retry a failed request later, when the connection returns, even if the page is closed. As of October 2026, MDN lists it as limited availability: it works in Chromium-based browsers, and Firefox and Safari do not support it. So never make it the only way a change gets sent. Keep a fallback that retries when the app is open. How a retry queue is built is beyond this series.

> [!PRINCIPLE] Core principle
> Data crossing to a worker is copied unless you transfer it, a Service Worker's reach is set by where it is served from, and its caching should only be trusted after testing a production build.
