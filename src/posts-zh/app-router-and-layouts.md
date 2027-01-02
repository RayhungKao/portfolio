---
title: "App Router：資料夾就是路由，layout 讓畫面維持不重建"
---

**你會學到：** 資料夾怎麼變成路由、為什麼換頁時 layout 不會被 unmount，以及怎麼讓網址改變但畫面不重建。

在 Next.js 的 App Router 裡，網址是由資料夾決定的，而且 layout 是巢狀的：換頁時，兩個頁面共用的 layout 不會被 unmount，所以它的狀態和畫面都會保留下來。如果某個頁面需要「網址改變，但畫面不能重建」，那就該放進 layout 裡。

## 資料夾就是路由

每個資料夾裡都可以放一個 `page.tsx`（這個網址要顯示的內容）和一個 `layout.tsx`（這個資料夾底下所有頁面共用的外框）。用中括號包起來的資料夾是動態路由：`[id]` 會比對任何 id。

```text
app/layout.tsx               ← root layout，包住整個網站
├─ app/page.tsx              → /
├─ app/blog/page.tsx         → /blog
└─ app/work/layout.tsx       ← 只包住 /work 底下的頁面
   ├─ app/work/page.tsx         → /work
   └─ app/work/[id]/page.tsx    → /work/ai-agent
```

只有 root layout 是必要的，因為它必須輸出 `<html>` 和 `<body>`。其他 layout 都是選配：有一組網址需要共用外框時再加。你也可以用 **route group**（例如 `(marketing)`）來共用 layout 或整理資料夾，而不影響網址路徑。在 static export 裡，動態路由還需要 `generateStaticParams` 列出所有的 id，build 才知道要產生哪些頁面。

在 Next.js 15 與 16 中，傳進 page 與 layout 的 `params` 和 `searchParams` 都是 Promise，必須先 `await`：

```tsx
// app/work/[id]/page.tsx
export default async function WorkItemPage({
  params,
  searchParams,
}: {
  params: Promise<{ id: string }>
  searchParams: Promise<{ tab?: string }>
}) {
  const { id } = await params
  const { tab } = await searchParams
  return <ProjectSlide id={id} tab={tab} />
}
```

## Layout 是巢狀的，換頁時不會被 unmount

在 `/work/ai-agent` 這個網址，畫面是一層包著一層的：root layout 包住 work layout，work layout 再包住 `[id]/page.tsx`。在同一個 layout 底下的頁面之間進行用戶端軟導覽（soft navigation）時，這個 layout 的 React 狀態和 DOM 都會保留，只會換掉 `children`（也就是頁面本身）。若是整頁重新整理或硬導覽，畫面仍會重新建立；反過來說，如果你明確希望外框在每次導覽時都重新掛載並重設狀態，改用 `template.tsx` 而非 `layout.tsx`。

| 導覽 | Root layout | Work layout |
| --- | --- | --- |
| `/work` → `/work/ai-agent` | 保留 | 保留 |
| `/work/ai-agent` → `/work/canvas` | 保留 | 保留 |
| `/work` → `/blog` | 保留 | Unmount |

## 範例：為什麼互動式畫布放在 layout 裡

這個作品集的 Work 頁面是一個用 Fabric 畫出來的畫布，上面擺著所有卡片。點一張卡片，鏡頭會飛過去、卡片放大成投影片，同時網址從 `/work` 變成 `/work/ai-agent`。這件事能成立的前提是**網址改變，但畫布不能重建**。一旦重建，鏡頭會重設、動畫會失去起點，訪客拖曳過的卡片位置也會全部不見。

如果畫布放在 `app/work/[id]/page.tsx`，那麼 `/work` 和 `/work/ai-agent` 就會是兩個不同的頁面元件。換頁時一個會 unmount、另一個會 mount，畫布每次都會重建。

所以畫布要放在它們共用的父層 `app/work/layout.tsx`。底下的頁面檔案簡化到只回傳 `null`，只負責宣告這個網址存在並提供 `generateStaticParams`。由於 `app/work/layout.tsx` 預設是 Server Component，互動畫布本身是一個渲染在裡面的 `'use client'` 元件，並由這個 client 元件透過 `usePathname()` 讀取網址，決定現在有沒有打開哪一張卡片。

## 另一種做法與代價

另一種做法是只做一個 `/work` 頁面，改用 query parameter 來開卡片，例如 `?card=ai-agent`。這樣不需要動用 layout 的技巧，但在 static export 裡，每張卡片就沒有自己獨立的 HTML 檔案，連結預覽和搜尋引擎也就分辨不出這個連結指向哪一張卡片。如果每個網址都需要自己的標題和預覽，就該幫每張卡片配一個真正的網址，並把畫布放進 layout。

這個做法的代價是頁面檔案看起來像空的，第一次讀程式碼的人會一頭霧水。在 layout 裡留一行註解說明原因就好。

> [!PRINCIPLE] 核心原則
> 想讓畫面的一部分在換頁時維持不動，就放進共用的父層 layout，不要放進個別頁面裡。

下一篇：[Server Components 與 Client Components](/blog/server-and-client-components)。複習：[CSR、SSG 與 SSR](/blog/csr-ssg-ssr)（渲染與 hydration），以及[路由](/blog/routing)（三種路由做法）。
