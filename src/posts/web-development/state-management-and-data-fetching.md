---
title: "State management and data fetching: server state vs. client UI state"
date: 2027-01-01
summary: "Why dumping API responses into Redux or React Context causes stale-data and waterfall bugs, how TanStack Query and URL parameters solve server and navigation state, and how React Server Components change the boundary."
series: web-frontend
order: 308
part: The toolchain
draft: false
---

**What you'll learn:** how to separate server state from client UI state, why storing API responses in a global store creates stale-data bugs, how TanStack Query and URL parameters handle caching and navigation state, how React 19 Server Components and Server Actions interact with client caches, and how to test loading, error, and rollback paths in CI.

Most frontend state bugs start with a category error: treating data fetched from a backend Application Programming Interface (API) the same way you treat whether a sidebar is open. Both live in memory while the user is on the page, so teams drop both into React Context, Redux, or Zustand and wonder why the application grows brittle once two tabs or a slow network enter the picture.

Separating **server state** from **client User Interface (UI) state** eliminates most of that complexity before you write a single reducer.

## Two kinds of state, two different owners

State belongs in one of four buckets depending on who owns the source of truth:

| State category | Examples | Source of truth | Best storage |
| --- | --- | --- | --- |
| Server state | Invoices, team members, project list | Backend database (remote, async, shared) | Async cache (TanStack Query, SWR) or server render |
| URL state | Filters, search query, pagination, sort order | Browser address bar (`URLSearchParams`) | Router / URL query parameters |
| Local UI state | Input draft, dropdown open/closed, hover | Single component instance | `useState` / `useReducer` |
| Global client UI state | Theme preference, collapsed sidebar, toast queue | Browser session / client memory | React Context, Zustand, or Jotai |

Server state is remote, asynchronous, shared, and goes stale—another teammate or background worker can change a record while your tab is idle, and every read has pending, success, error, and refetching states. Client UI state is synchronous, owned exclusively by the browser tab, and never drifts from a remote database.

## Why dumping API responses into Redux or Context fails

Older Single-Page Applications (SPAs) often fetch inside `useEffect` and store the result in a global store or Context provider:

```tsx
// Bad: manual fetch into React Context causes waterfalls, races, and stale data
export function ProjectsProvider({ children }: { children: React.ReactNode }) {
  const [projects, setProjects] = useState<Project[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch('/api/projects')
      .then((res) => res.json())
      .then((data) => {
        setProjects(data)
        setLoading(false)
      })
  }, [])

  return (
    <ProjectsContext.Provider value={{ projects, loading, setProjects }}>
      {children}
    </ProjectsContext.Provider>
  )
}
```

In a real Software-as-a-Service (SaaS) dashboard, this breaks in four ways:

1. **Duplicate requests and waterfalls.** Three widgets calling `useEffect` fire three identical requests; child components waiting on a parent's `loading` flag turn parallel fetches into sequential waterfalls.
2. **Race conditions.** Typing `"ab"` then `"abc"` lets a slower `"ab"` response overwrite `"abc"` unless every `useEffect` wires up an `AbortController`.
3. **Stale data.** Updating a project on `/settings` leaves `ProjectsContext` stale unless every mutation manually patches every affected slice.
4. **Broad re-renders.** Putting frequently changing server records in React Context forces every consumer to re-render on every change.

## Server state with TanStack Query (or SWR)

**TanStack Query** and **SWR** (Stale-While-Revalidate) are asynchronous cache managers keyed by deterministic query keys. They handle deduplication, caching, cancellation, and invalidation out of the box:

```tsx
// Fixed: TanStack Query manages deduplication, caching, aborting, and invalidation
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

export const projectKeys = {
  all: ['projects'] as const,
  list: (status: string) => ['projects', 'list', { status }] as const,
}

export function useProjects(status: string) {
  return useQuery({
    queryKey: projectKeys.list(status),
    queryFn: async ({ signal }) => {
      const res = await fetch(`/api/projects?status=${encodeURIComponent(status)}`, { signal })
      if (!res.ok) throw new Error(`Failed to load projects (${res.status})`)
      return res.json() as Promise<Project[]>
    },
    staleTime: 60_000, // Fresh for 60s; avoids redundant refetches on mount
    gcTime: 5 * 60_000, // Keep inactive cache entries for 5 minutes
  })
}
```

Four concepts govern production behavior:

- **`staleTime` vs. `gcTime`:** `staleTime` sets how long cached data stays fresh (default `0` refetches on every mount or window focus). `gcTime` (garbage collection time) sets how long *unused* cache entries remain in memory after the last subscriber unmounts.
- **Request deduplication:** Three components calling `useProjects('active')` in the same render issue one `fetch` and share the promise.
- **Structured invalidation:** After a mutation, `queryClient.invalidateQueries({ queryKey: projectKeys.all })` marks matching queries stale and refetches active views automatically.
- **Optimistic updates with rollback:** Update the cache immediately for snappy UI, snapshot the previous value, roll back on error, and revalidate in `onSettled`:

```tsx
export function useRenameProject(status: string) {
  const queryClient = useQueryClient()
  const key = projectKeys.list(status)

  return useMutation({
    mutationFn: async ({ id, name }: { id: string; name: string }) => {
      const res = await fetch(`/api/projects/${id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name }),
      })
      if (!res.ok) throw new Error(`Rename failed (${res.status})`)
      return res.json() as Promise<Project>
    },
    onMutate: async ({ id, name }) => {
      await queryClient.cancelQueries({ queryKey: key })
      const previous = queryClient.getQueryData<Project[]>(key)
      queryClient.setQueryData<Project[]>(key, (old = []) =>
        old.map((p) => (p.id === id ? { ...p, name } : p)),
      )
      return { previous }
    },
    onError: (_err, _vars, ctx) => {
      if (ctx?.previous) queryClient.setQueryData(key, ctx.previous)
    },
    onSettled: () => queryClient.invalidateQueries({ queryKey: key }),
  })
}
```

## URL as state: stop hiding navigation in `useState`

When a user filters invoices by `status=overdue&page=2` and pastes that Uniform Resource Locator (URL) into Slack, what should a teammate see? If filters live in `useState` or Zustand, the teammate lands on an unfiltered page 1, reload wipes the view, and the Back button breaks.

Storing view parameters in `URLSearchParams` (via `useSearchParams` or typed helpers like `nuqs`) gives you shareable links, browser history, and reload persistence for free. Put anything that controls *which slice of data is displayed* in the URL; keep only ephemeral state (unsaved form drafts, hover states) in component memory.

## React 19 Server Components, Server Actions, and client caches

In React 19 and Next.js App Router (see [Server components and client components: who runs where](/blog/server-and-client-components)), **React Server Components (RSC)** fetch initial data on the server and stream Hypertext Markup Language (HTML) with zero client fetching bundle. **Server Actions** (`'use server'`) submit mutations directly to the server and refresh the tree via `revalidatePath()` or `revalidateTag()`.

| Use case | Recommended boundary |
| --- | --- |
| Initial page load, SEO pages, read-mostly dashboards | RSC initial fetch + Server Actions with `revalidateTag` |
| Rapid client filtering, infinite scroll, polling, optimistic drag-and-drop | TanStack Query / SWR in a Client Component |
| Hybrid: fast initial HTML + rich client interactivity | Prefetch in RSC, dehydrate into `HydrationBoundary` |

Avoid two competing sources of truth: either hydrate the client cache from RSC so one cache owns the view after mount, or let Server Actions + `router.refresh()` own the full lifecycle.

## Operational trade-offs

- **Long `staleTime` (e.g., 5 minutes)** reduces API traffic and makes navigation instant, at the cost of showing slightly older numbers until refresh.
- **`staleTime: 0` with `refetchOnWindowFocus: true`** keeps tabs fresh, but can trigger traffic spikes when many users switch back at once.
- **Optimistic updates** feel instant on slow mobile networks, but add rollback complexity—reserve them for high-success actions (toggles, reorders), never irreversible billing or permission changes.

## Verifying data-fetching states in CI

Data-fetching bugs hide in non-happy paths: stuck spinners, unhandled 500s, and broken rollbacks. Continuous Integration (CI) tests should exercise loading, error, and rollback deterministically with [Mock Service Worker (MSW)](/blog/frontend-testing-strategy):

```tsx
it('rolls back optimistic rename when the server returns 500', async () => {
  server.use(
    http.get('/api/projects', () => HttpResponse.json([{ id: '1', name: 'Alpha' }])),
    http.patch('/api/projects/1', () => new HttpResponse(null, { status: 500 })),
  )

  renderWithQueryClient(<ProjectList />)
  expect(await screen.findByText('Alpha')).toBeInTheDocument()

  await userEvent.click(screen.getByRole('button', { name: /rename alpha/i }))
  await userEvent.type(screen.getByRole('textbox'), 'Beta{enter}')

  expect(await screen.findByText('Alpha')).toBeInTheDocument()
  expect(screen.getByRole('alert')).toHaveTextContent(/rename failed/i)
})
```

Always create a fresh `QueryClient` per test with `retry: false` so failures surface immediately without leaking cached state between tests.

> [!PRINCIPLE] Core principle
> Separate who owns the data before choosing a tool: let a server-state cache (or React Server Components) own remote records, let the URL own shareable view parameters, and keep global client stores small enough to hold only true browser-side UI state.
