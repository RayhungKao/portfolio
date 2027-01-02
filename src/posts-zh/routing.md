---
title: "Routing：自己寫、用套件，還是檔案系統路由"
---

**你會學到：** router 要做的四件事、寫成程式碼長什麼樣子、取得這四件事的三種做法，以及什麼時候該從手寫 routing 往上換。

Routing 的意思是把一個 URL 對應到一個畫面。做法有三種，各自的成本不同，適合的專案規模也不一樣。

![Router 負責的四項工作](diagram:router-four-jobs)

Matching 把 URL 轉成一個 route。Rendering 替那個 route 挑出對應的元件。Subscription 在 URL 不是由你的程式碼改變時（例如使用者按了上一頁或下一頁）讓畫面保持同步。Navigation 則是反過來：點擊連結或由你的程式碼改變 URL，但不重新載入整頁。

## 三種做法

| 做法 | 例子 | 適合 | 代價 |
| --- | --- | --- | --- |
| 自己寫 | 一個 route 物件加上一個 `switch` | 路由非常少的專案 | 瀏覽紀錄、捲動位置、連結攔截和 base path 都要自己處理 |
| Router 套件 | React Router、TanStack Router、wouter | 巢狀版面（nested layouts）、依路由做 code splitting、資料載入 | 多一個相依套件；預設跑在 client 端，不過 React Router v7 framework mode 與 TanStack Start 也支援 SSR |
| 檔案系統路由（file-system routing） | Next.js、Nuxt、Astro、SvelteKit | 有使用 framework 時 | 路由由資料夾結構決定，而且會綁在這個 framework 上 |

## 四件事寫成程式碼（手寫版）

| 工作 | 程式碼裡長什麼樣子 |
| --- | --- |
| Matching | `matchRoute(pathname, search)` 把 URL 轉成 route 物件 |
| Rendering | `renderRoute(route)` 用 `switch` 回傳對應的元件 |
| Subscription | 透過 `useSyncExternalStore` 訂閱 `popstate` 與應用程式內的導覽事件 |
| Navigation | 呼叫 `history.pushState`，再通知訂閱者；點 `<a>` 時也必須攔截下來 |

把路由定義成 discriminated union，TypeScript 就會根據 `route.name` 自動縮窄型別。加上窮舉檢查（exhaustive check）後，新增路由卻忘了處理就會直接變成編譯錯誤：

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

上面那段是 Rendering。另外三件事長這樣：

```tsx
// Matching：URL → route 物件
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

// Subscription 與 Navigation：精簡的 pub/sub store + useSyncExternalStore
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

## 用 Next.js，四件事都交給 framework

| 工作 | 手寫 | Next.js（App Router） |
| --- | --- | --- |
| Matching | `matchRoute()` | 資料夾結構：`app/blog/[slug]/page.tsx` 對應 `/blog/:slug` |
| Rendering | `switch` | 該資料夾底下 `page.tsx` 的 default export |
| Subscription | `useSyncExternalStore` + `popstate` | 由 framework 內部處理 |
| Navigation | `pushState` 與點擊攔截 | `<Link href>` 與 `useRouter().push()`（在 `'use client'` 元件中從 `next/navigation` 引入） |

不用寫 router 設定檔，也不用另外裝 router 套件。資料夾就是路由：

```text
app/
├── page.tsx                → /
├── blog/
│   ├── page.tsx            → /blog
│   └── [slug]/page.tsx     → /blog/hello
└── not-found.tsx           → 找不到頁面
```

```tsx
// app/blog/[slug]/page.tsx
export default async function Post({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  return <BlogPost slug={slug} />
}
```

```tsx
// Navigation：不用攔截點擊，也不用 pushState
import Link from 'next/link'

<Link href="/blog/hello">Hello</Link>
```

從 Next.js 15 開始，`params` 是一個 Promise，所以必須用 `await` 取得（Next.js 16 已經移除原本暫時保留的同步存取方式）。如果要產出靜態頁面（SSG），動態路由還需要加上 `generateStaticParams()`。

## 自己寫會遇到的坑

手寫 router 還得自己處理捲動位置、用新分頁開啟連結、非 ASCII 字元的 slug，以及網站部署在子路徑時的 base path。每一件看起來都很小，但加起來就是上表裡說的代價。

## History mode 還是 hash mode

單頁應用程式（SPA）只有一個 HTML 檔案，但它的網址看起來可以像有很多頁。網址有兩種寫法：

- **History mode**（`/blog/my-post`）：網址乾淨。但如果有人重新整理，或直接打開這個連結，瀏覽器會向伺服器請求 `/blog/my-post`，而伺服器上並沒有這個檔案。主機端必須設定好，遇到未知路徑時統一回傳 App 的 `index.html`（fallback）。詳見[部署與環境設定](/blog/deployment-and-env-setup)。
- **Hash mode**（`/#/blog/my-post`）：瀏覽器永遠不會把 `#` 後面的內容送到伺服器，所以伺服器每次都只會回傳 `index.html`，不需要額外設定。代價是網址比較不好看，而且伺服器看不到 `#` 後面的部分。

## 後端也有 routing

後端一樣有 router，它負責把 URL 和 HTTP method 對應到一個函式：`GET /orders/42` 會執行回傳第 42 筆訂單的函式。前端 router 決定要顯示哪個元件，後端 router 決定要執行哪個函式。Next.js 兩邊都用資料夾來對應：`app/blog/[slug]/page.tsx` 是頁面，`app/api/orders/[id]/route.ts` 則是後端函式。伺服器端怎麼運作，請見[後端內部](/blog/inside-a-backend)。

## 什麼時候該往上換

當手寫 routing 開始變得吃力時，就該換成 router 套件或 framework。例如當你需要：

- **巢狀版面（nested layouts）**：側邊欄留在畫面上，只切換裡面的頁面內容。
- **依路由做 code splitting**：每一頁的程式碼等到有人造訪那一頁時才下載。
- **依路由做資料載入（data loading）**：路由一比對成功，就立刻開始載入該頁需要的資料。
- **依路由做錯誤處理（error handling）**：某一頁出錯時只顯示錯誤畫面，不會讓整個 App 壞掉。

> [!PRINCIPLE] 核心原則
> Routing 看起來只是一個 `switch`，其實包含四件事。路由很少時可以自己寫，需求長大後就換成套件或 framework。
