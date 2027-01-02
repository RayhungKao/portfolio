---
title: "靜態匯出：伺服器程式碼只在 build 時執行"
---

**你會學到：** 在 static export 裡 Server Components 實際上什麼時候執行、build 會產出什麼、哪些伺服器功能會消失，以及部署在子路徑時 `basePath` 怎麼運作。

設定了 `output: 'export'` 的 Next.js 專案，部署出去之後並沒有 Node.js 在跑。Server Components 裡的「server」，意思只是「執行 JavaScript 的 Node 環境」。它只在 `npm run build` 的那一刻執行，並把結果寫成 HTML 檔案。這就是 Next.js 版本的 SSG（見 [CSR、SSG 與 SSR](/blog/csr-ssg-ssr)）。

## Server Components 什麼時候執行

| 時機 | 位置 | 發生什麼事 |
| --- | --- | --- |
| `npm run build` | 你的電腦，或 GitHub Actions 這類 CI 機器 | 執行 Server Components，把結果寫成 HTML 檔案 |
| `npm run dev` | 你電腦上的 dev server | 每次請求都會執行，方便開發 |
| 部署之後 | 沒有任何地方 | 使用者拿到的是 build 時就已經算好的 HTML |

## Build 時發生了什麼事

| 項目 | 結果 |
| --- | --- |
| 用 `fs` 讀取 `src/posts/*.md` | 內容變成每篇文章頁面的 HTML；`.md` 檔案本身不會跟著發布出去 |
| `metadata`、`generateMetadata` | 每個頁面的標題和描述都會寫進該頁的 `<head>` |
| `generateStaticParams` | 決定有哪些網址存在，每個網址產出一個 `.html` 檔案 |

你可以直接驗證：打開 `out/blog/some-post.html`，裡面裝的是已經算好的文章全文，而不是等瀏覽器載入後才填進去的空殼。

## Static export 放棄了什麼

需要 Node.js 伺服器，或依賴即時請求的功能都無法使用。對照 Next.js 官方的 static export 指南整理如下：

| 伺服器機制 | 在 static export 裡 | 原因 |
| --- | --- | --- |
| Server Actions | 不支援 | 它們是 POST endpoint，沒有伺服器在跑可以收 POST |
| `proxy.ts` | 不支援 | 它在每個請求進來、路由之前執行 |
| Route Handlers | 只支援在 build 時產出固定回應的 `GET`（`export const dynamic = 'force-static'`）；會讀請求內容的都不行 | 沒有伺服器可以針對不同請求回傳不同內容 |
| Cookies | 不支援 | 它屬於單次請求 |
| `next.config` 裡的 `redirects`、`rewrites`、`headers` | 不支援 | 提供檔案的是託管平台而不是 Next.js，所以這些規則要由平台來套用 |
| 沒有 `generateStaticParams` 的動態路由，或設了 `dynamicParams: true` | 不支援 | build 時必須事先知道所有網址 |
| ISR（incremental static regeneration） | 不支援 | 它要在伺服器上重新產生頁面 |
| 使用預設 loader 的圖片最佳化 | 不支援（改用 `images: { unoptimized: true }` 或自訂 loader） | 預設 loader 是在伺服器上即時縮圖 |
| Draft Mode | 不支援 | 它會針對不同請求切換渲染模式 |
| Intercepting Routes | 不支援 | 官方指南把它列為不支援，但沒有說明原因 |

其他影響還包括：更新內容只能重新 build 再部署、不存在的網址會拿到真正的 404 頁面而不是 fallback 回首頁，以及任何呼叫 `useSearchParams()` 的 Client Component 都必須包在 `<Suspense>` 裡，靜態預先渲染才會成功。

如果拿掉 static export，同一份程式碼可以跑在真正的伺服器上（例如 Vercel），Server Components 就會在請求抵達時才執行。你需要其中哪些機制、對應哪種託管方式，請見[全端框架，還是獨立的後端](/blog/full-stack-or-separate-backend)。

## 部署在子路徑：basePath

GitHub Pages 的專案網站位址是 `https://account.github.io/project/`，不在網域根目錄。一份典型的 static export `next.config.ts` 長這樣：

```ts
// next.config.ts
import type { NextConfig } from 'next'

const basePath = process.env.BASE_PATH ?? ''

const nextConfig: NextConfig = {
  output: 'export',
  basePath,
  trailingSlash: true, // 產出 /blog/post/index.html 而非 /blog/post.html
  images: { unoptimized: true },
  env: { NEXT_PUBLIC_BASE_PATH: basePath },
}

export default nextConfig
```

設定 `basePath: '/project'`，Next.js 就會自動幫連結和資源加上前綴。有幾點要注意：

- 前綴來自環境變數（這個作品集用的是 `BASE_PATH`），由 CI 裡的 Pages 設定提供。換成自訂網域時，前綴會自動變成空字串，程式碼不用改。
- Next.js 自己產生的連結和資源（`<Link>`、搭配 loader 或 `unoptimized: true` 的 `next/image`）會自動帶上前綴。手寫的 `<a href>` 和 `public/` 底下的檔案網址不會，所以要統一經過一個 helper。
- `trailingSlash: true` 會產出 `/blog/post/index.html` 而非 `/blog/post.html`，能避免在預設以目錄索引為優先的靜態託管平台上發生轉址不一致。
- Client 端程式碼需要建置期數值時，可以在 `next.config.ts` 裡用 `env` 選項內嵌。注意：`next.config.ts` 的 `env` 會把放進去的**任何**鍵值都內嵌進前端 bundle（不只限 `NEXT_PUBLIC_`），所以絕不能放機密——保留 `NEXT_PUBLIC_` 前綴仍是清楚標示公開值的好習慣。

部署流程與環境設定請見[部署與環境設定](/blog/deployment-and-env-setup)。

> [!PRINCIPLE] 核心原則
> Static export 把「伺服器」縮成 build 的那一刻。凡是 build 時就能算完的事，就不要留給訪客的瀏覽器去做。

下一篇：[把 Vite SPA 遷移到 Next.js](/blog/migrating-vite-spa-to-next)。
