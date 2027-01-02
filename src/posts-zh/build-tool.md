---
title: "建置工具：Vite、webpack 與 Turbopack"
---

**你會學到：** dev server 和 build 各自做什麼、為什麼兩邊的行為不一樣，以及什麼是 HMR。

建置工具（build tool）負責讓你在**寫程式的時候立刻看到結果**，以及**產出要部署上線的檔案**。Vite、webpack 和 Turbopack 最大的差別，在於開發階段的運作方式。

![開發模式與建置模式的比較](diagram:dev-vs-build)

左邊的開發模式只處理被請求到的檔案；右邊的 build 則是一次處理整個專案。兩邊的目標不同，行為自然也不一樣。

## 兩種模式，兩個目標

- **開發（development）：** 改完程式碼立刻看到結果。
- **建置（build）：** 產出最小、跑得最快的檔案。

## 主流建置工具

| 工具 | 定位 | 備註 |
| --- | --- | --- |
| Vite | Dev server 加 build；不綁定單一 framework | Nuxt、SvelteKit 和 Astro 等 framework 的底層；Vite 5–7 使用 esbuild 與 Rollup，從 Vite 8 起改用 Rolldown 和 Oxc |
| webpack | 老牌 bundler，設定彈性極高 | 開發時也會先打包，所以大型專案啟動比較慢 |
| Turbopack | Next.js 內建的 bundler | Next.js 16 預設採用；增量打包搭配持久化快取 |
| Rolldown / Rollup / esbuild | Bundler 或其底層引擎 | 通常被 Vite 這類工具包在裡面，很少直接使用 |

## 為什麼 Vite 的 dev server 這麼快

它不會一開始就把所有原始碼打包起來。瀏覽器以原生 ES modules 的方式逐一請求檔案，伺服器只在檔案被請求時當場轉換那一個檔案。不太會變動的相依套件則只會預先打包一次（pre-bundling），因為有些套件是用 CommonJS 發布的，或是內部拆成幾百個小模組。等你改了某個檔案，也只會更新那一個模組（HMR）。

## Turbopack 怎麼維持速度

Turbopack 走的是與 Vite 非打包式 dev server 不同的路線。它以 Rust 編寫，並在 Next.js 16 成為預設 bundler，採用增量打包（incremental bundling）：只有你實際造訪的路由所需的模組才會被編譯與打包，再加上持久化快取（persistent caching），重啟後也能重複利用先前的結果，不重做未變動的模組。

## 什麼是 HMR

HMR（Hot Module Replacement，熱模組替換）的意思是：你存檔時，dev server 只通知瀏覽器「這個模組改了」。瀏覽器只下載那一個模組，把舊版本換成新版本，不需要重新載入整頁。

| | 沒有 HMR | 有 HMR |
| --- | --- | --- |
| 存檔之後 | 整個頁面重新載入 | 只替換改動的那個模組 |
| 頁面上的狀態（打到一半的輸入、展開的選單） | 全部遺失 | 盡可能保留 |

React 專案裡的 HMR 是透過 React Refresh 實作的，所以改完元件後，元件裡原本的狀態通常還會留著。

## 如果從頭到尾都寫 ES module，CommonJS 還會是問題嗎？

對你自己寫的程式碼來說不是問題：用 `import` 和 `export` 的檔案就是 ES module（在 ES2015 引入，常被稱為 ES6 modules）。問題出在相依套件。npm 上有些套件仍然只提供 CommonJS（`require` 和 `module.exports`），或是兩種都有提供。開發模式下瀏覽器只認得 ES modules，所以 Vite 會在 pre-bundling 階段把這些 CommonJS 套件轉成 ES modules。新套件大多直接提供 ES modules，這種情況越來越少，但舊套件依然存在。

## 開發模式和建置結果並不完全相同

開發模式不打包，build 會打包，所以模組的載入方式不一樣。上線前，先用 `vite preview` 在本機檢查一次正式建置的結果。

## 型別檢查不是建置工具的工作

獨立的 compiler 只會把型別標記拿掉，不會幫你檢查型別，因此 `vite build` 預設不做型別檢查——型別檢查是 `tsc` 的工作，通常在編輯器和 CI 裡執行。不過部分 framework 的建置指令會把這一步包進去，例如 `next build` 預設就會執行 TypeScript 型別檢查。

> [!PRINCIPLE] 核心原則
> 開發模式追求快速回饋，建置模式追求產出品質，所以同一個工具在兩種模式下做的事並不一樣。
