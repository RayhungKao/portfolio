---
title: "Routing: write it yourself, use a library, or file-system routing"
date: 2026-10-18
summary: "Routing maps a URL to a screen. A router is four jobs, and there are three ways to get them."
series: web-frontend
order: 302
part: The toolchain
draft: false
---

**What you'll learn:** the four jobs of a router, what they look like in code, the three ways to get them, and when to move up from hand-written routing.

Routing means mapping a URL to a screen. Three approaches exist, and they differ in cost and in the size of project they suit.

![A router is four jobs](diagram:router-four-jobs)

Matching turns the URL into a route. Rendering picks the component for that route. Subscription keeps the screen in sync when the URL changes without your code, for example when someone presses Back or Forward. Navigation is the reverse: a link click or your own code changes the URL, without reloading the page.

## Three approaches

| Approach | Example | Suits | Cost |
| --- | --- | --- | --- |
| Write it yourself | A route object plus a `switch` | Projects with very few routes | You handle history, scroll, link interception and base path |
| Router library | React Router, TanStack Router, wouter | Nested layouts, per-route code splitting, data loading | One more dependency; client-side by default, though React Router v7 framework mode and TanStack Start also support SSR |
| File-system routing | Next.js, Nuxt, Astro, SvelteKit | When you use a framework | Routes are decided by folders and tied to the framework |

## The four jobs in code (hand-written)

| Job | What it looks like |
| --- | --- |
| Matching | `matchRoute(pathname, search)` turns a URL into a route object |
| Rendering | `renderRoute(route)` returns the matching component with a `switch` |
| Subscription | Subscribe to `popstate` and in-app navigation via `useSyncExternalStore` |
| Navigation | `history.pushState`, then notify listeners; clicks on `<a>` must be intercepted |

Define routes as a discriminated union and TypeScript narrows on `route.name`. With an exhaustive check, adding a route and forgetting to handle it becomes a compile error:

```tsx
type Route =
  | { name: 'home' }
  | { name: 'blog'; category?: string }
  | { name: 'post'; slug: string }
  | { name: 'notFound' }

function renderRoute(route: Route) {
  switch (route.name) {
    case 'home':     return <Home />
    case 'blog':     return <BlogList category={route.category} />
    case 'post':     return <BlogPost slug={route.slug} />
    case 'notFound': return <NotFound />
    default: {
      const _exhaustive: never = route
      return _exhaustive
    }
  }
}
```

That was Rendering. The other three:

```tsx
// Matching: URL → route object
function matchRoute(pathname: string, search = ''): Route {
  if (pathname === '/') return { name: 'home' }
  if (pathname === '/blog') {
    const category = new URLSearchParams(search).get('category') ?? undefined
    return { name: 'blog', category }
  }
  const m = pathname.match(/^\/blog\/([^/]+)$/)
  if (m) {
    try {
      return { name: 'post', slug: decodeURIComponent(m[1]) }
    } catch {
      return { name: 'notFound' }
    }
  }
  return { name: 'notFound' }
}

// Subscription & Navigation: small pub/sub store + useSyncExternalStore
const listeners = new Set<() => void>()

function subscribe(listener: () => void) {
  listeners.add(listener)
  window.addEventListener('popstate', listener)
  return () => {
    listeners.delete(listener)
    window.removeEventListener('popstate', listener)
  }
}

function getSnapshot() {
  return `${location.pathname}${location.search}`
}

function getServerSnapshot() {
  return '/'
}

function useRoute(): Route {
  const url = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)
  const q = url.indexOf('?')
  const pathname = q === -1 ? url : url.slice(0, q)
  const search = q === -1 ? '' : url.slice(q)
  return matchRoute(pathname, search)
}

function navigate(path: string) {
  history.pushState(null, '', path)
  listeners.forEach((fn) => fn())
}
```

## With Next.js, the framework handles all four

| Job | Hand-written | Next.js (App Router) |
| --- | --- | --- |
| Matching | `matchRoute()` | The folder structure: `app/blog/[slug]/page.tsx` matches `/blog/:slug` |
| Rendering | `switch` | The default export of that folder's `page.tsx` |
| Subscription | `useSyncExternalStore` + `popstate` | Handled inside the framework |
| Navigation | `pushState` and click interception | `<Link href>` and `useRouter().push()` (from `next/navigation` in a `'use client'` component) |

There is no router configuration and no router library to install. The route is the folder:

```text
app/
├── page.tsx                → /
├── blog/
│   ├── page.tsx            → /blog
│   └── [slug]/page.tsx     → /blog/hello
└── not-found.tsx           → page not found
```

```tsx
// app/blog/[slug]/page.tsx
export default async function Post({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  return <BlogPost slug={slug} />
}
```

```tsx
// Navigation: no click interception, no pushState
import Link from 'next/link'

<Link href="/blog/hello">Hello</Link>
```

Since Next.js 15, `params` is a Promise, so it has to be awaited (Next.js 16 removed the temporary synchronous access). For static pages (SSG), a dynamic route also needs `generateStaticParams()`.

## Pitfalls when you write it yourself

A hand-written router also has to handle scroll position, links opened in a new tab, non-ASCII slugs, and the base path when the site is deployed under a sub-path. Each is small, but together they are the cost listed in the table above.

## History mode or hash mode

A single-page app has one HTML file, but its URLs can look like many pages. There are two ways to write them.

- **History mode** (`/blog/my-post`): clean URLs. But if someone refreshes or opens that link directly, the browser asks the server for `/blog/my-post`, and no such file exists. The host has to be set up to answer unknown paths with the app's `index.html` (a fallback). See [Deployment and environment setup](/blog/deployment-and-env-setup).
- **Hash mode** (`/#/blog/my-post`): the browser never sends anything after the `#` to the server, so the server always returns `index.html` and needs no setup. The cost is uglier URLs, and the server cannot see the part after the `#`.

## Server-side routing also exists

A backend has a router too. It maps a URL and an HTTP method to a function: `GET /orders/42` runs the function that returns order 42. A frontend router picks which component to show, and a backend router picks which function to run. Next.js uses folders for both: `app/blog/[slug]/page.tsx` is a page, and `app/api/orders/[id]/route.ts` is a backend function. How the server side works is in [Inside a backend](/blog/inside-a-backend).

## When to move up

Move to a router library or framework when hand-written routing starts to strain. For example, when you need:

- **Nested layouts**: a sidebar that stays on screen while only the inner page changes.
- **Code splitting per route**: each page's code downloads only when someone visits it.
- **Data loading per route**: a page's data starts loading as soon as its route matches.
- **Error handling per route**: an error on one page shows an error screen without breaking the whole app.

> [!PRINCIPLE] Core principle
> Routing looks like one `switch` but is four jobs. Write it yourself while routes are few, and move to a library or framework when the needs grow.
