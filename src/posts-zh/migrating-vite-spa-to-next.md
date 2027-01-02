---
title: "把 Vite SPA 遷移到 Next.js：改了什麼，以及怎麼驗證"
---

**你會學到：** 把 Vite 單頁應用程式（SPA）遷移到 Next.js 時到底會改到哪些東西、動手前要先決定什麼，以及怎麼確認行為沒有跑掉。

把 Vite SPA 遷移到 Next.js，並不需要重寫大多數元件。真正改變的只有三件事：路由、資料來源，以及哪些程式碼只能在瀏覽器裡執行。這篇文章用這個作品集自己的遷移當範例，整理出改動對照表和驗證方式。

## 為什麼要遷移

單頁應用程式（也就是 [CSR、SSG 與 SSR](/blog/csr-ssg-ssr) 裡的 CSR）對每個網址都回傳同一份 `index.html`，所以每篇文章都沒有自己的標題和分享預覽。改用 Next.js 的 static export 之後，每個網址在 build 時都會產出真正的 HTML 檔案，而且部署的地方完全不變（一樣是 GitHub Pages）。

## 改了什麼

| Vite | Next.js | 原因 |
| --- | --- | --- |
| `index.html` 裡的 `<head>`、字體與 script | `app/layout.tsx` | Root layout 負責 `<html>`、metadata 與整個網站的外框 |
| 用 `import.meta.glob` 讀 Markdown | build 時在伺服器端用 `fs` 讀取 | Next.js 沒有這個 API，而且讀檔本來就該在 build 時做 |
| `import.meta.env.BASE_URL` | 在 `next.config.ts` 用 `env` inline `NEXT_PUBLIC_BASE_PATH` | 前綴現在改由 Next.js 設定提供 |
| `import.meta.env.VITE_*` | `process.env.NEXT_PUBLIC_*` | Next.js 中暴露給前端的環境變數改用 `NEXT_PUBLIC_` 前綴 |
| `import x from './a.svg?raw'` | 用腳本把每個 `.svg` 轉成 TS 模組（或在 Server Component 用 `fs.readFileSync` 讀取／設定 Turbopack `raw-loader` 規則） | Next.js 預設不支援 `?raw` |
| 手寫的 History API router（或 React Router／TanStack Router：`<Outlet />`、`useNavigate()`）加 `404.html` fallback | `layout.tsx` `children`、`usePathname()`、`useRouter()`；每個網址都有真正的 HTML 檔案 | 路由交給框架負責，不再需要 fallback 技巧 |
| 所有頁面共用一個 `App` 元件 | 每個網址對應一個頁面，共用的部分放進 layout | 見 [App Router 與 layout](/blog/app-router-and-layouts) |
| `vite.config.ts`、`vite/client` 型別 | 移除；改用 `next.config.ts` | 工具鏈換了 |

## 動手前先決定三件事

1. **哪些畫面在換頁時必須維持不動。** 這決定了 layout 要怎麼切（見 [App Router 與 layout](/blog/app-router-and-layouts)）。
2. **哪些程式碼只能在伺服器跑、哪些只能在瀏覽器跑。** 負責讀檔的模組不能被 Client Component import，會碰到 `window` 的函式庫需要 `ssr: false`（見 [Server Components 與 Client Components](/blog/server-and-client-components)）。
3. **路徑前綴與 static export 的限制。** 部署在子路徑需要 `basePath`，而且沒有 `proxy.ts`、也沒有自動轉址（見[靜態匯出](/blog/static-export-and-build-time)）。

## 怎麼驗證

1. **在乾淨的環境裡 build。** 安裝好的 `node_modules` 裡面含有針對該平台的原生檔案，不能跨平台共用。到另一台機器或 CI 上重新執行 `npm ci`（嚴格依 lockfile 安裝），再 build。
2. **檢查產出。** 每個預期的網址在 `out/` 裡都要有對應的 HTML 檔案，而且連結和資源都帶著前綴（例如 `/portfolio/_next/…`）。
3. **用 headless browser 跑過真實流程。** 首頁、頁面導覽、直接打開深層網址、鍵盤操作、瀏覽器的上一頁與下一頁、切換檢視模式、重新整理後主題是否保留，以及 console 沒有任何錯誤。
4. **誠實記下哪些沒驗證到。** 例如光看網址有變，並不能證明換頁沒有觸發整頁重載——必須在瀏覽器的 Network 面板裡確認，或在 headless Playwright 中以程式斷言（例如檢查掛在 `window` 上的標記是否在導覽後保留，或確認沒有發出新的 `document` 請求）。

## 留下來的技術債

為了縮小改動範圍，這次遷移保留了 `<a href>` 搭配全域點擊攔截器，沒有把所有連結都改成 Next.js 的 `<Link>`。這樣能運作，但攔截器會把每個內部連結都當成換頁導覽，所以指向 `public/` 底下檔案（例如 PDF）的連結必須加上 `download` 或 `target`。長遠來看還是應該改成 `<Link>`。

> [!PRINCIPLE] 核心原則
> 遷移不是重寫。先把路由、資料來源和瀏覽器專用程式碼拆出來，其餘元件原封不動搬過去，再用自動化流程證明行為沒有改變。

想看所有選擇的總整理，請見[技術堆疊速查表](/blog/stack-cheat-sheet)，或回到[系列頁面](/series/web-frontend)。這個系列停下來的地方，就是[後端系列](/series/web-backend)接手的地方。
