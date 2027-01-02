---
title: "從需求到架構：一條決策流程"
---

**你會學到：** 怎麼用三個問題把需求轉成架構、每個結果對應哪些常見選項，以及為什麼要從最簡單的那一種開始。

前兩篇文章可以接成一條決策流程：前兩個問題選出渲染模式，第三個問題決定要不要加上後端。

![決策流程：前兩個問題決定渲染模式，第三個問題決定是否加上後端](diagram:decision-flow-with-backend-branch)

## 三個問題

1. **需要搜尋引擎找得到這個頁面，或分享時顯示預覽嗎？** 不需要的話，就做 **SPA**（single-page app，在瀏覽器裡渲染）。範例：登入後才看得到的儀表板。
2. **如果需要：內容在 build time 就已經知道了嗎？** 知道的話用 **SSG**；不知道的話用 **SSR**——或者當頁面大部分是靜態、只有局部隨請求變動時，採用混合渲染（**ISR**、**Partial Prerendering（PPR）** 或 **Islands**）。範例：技術文件用 SSG，顯示即時庫存的商品頁用 SSR 或混合渲染。
3. **需要伺服器端邏輯嗎，例如 API、登入或資料庫？** 這個問題不在主幹上，因為它可以搭配上面任何一種渲染模式。怎麼判斷，請見[什麼時候需要後端](/blog/when-you-need-a-backend)。

上一篇文章提到的「互動程度」並不會改變渲染模式；它改變的是模式選好之後，有多少工作留在瀏覽器裡做。

## 需求、架構與常見選擇

| 需求 | 架構 | 常見選擇 |
| --- | --- | --- |
| 登入後的 App、儀表板、canvas 工具 | SPA | Vite 搭配 React 或 Vue |
| 作品集、部落格或技術文件，內容在 build time 就已知 | SSG | Astro、Next.js static export |
| 大量動態頁面、個人化內容、需要 SEO | SSR | Next.js、Nuxt |
| 需要 API、登入或資料庫（問題 3） | 加上後端 | 像 Next.js 這樣的全端框架、BaaS，或 serverless functions |

Next.js 出現在不只一列，是因為同一個框架可以支撐好幾種架構。當專案搭配 server runtime 執行時，你可以依路由在同一個專案裡混用靜態頁面、SSR 與 API routes；相對地，static export（`output: 'export'`）是整個專案層級的設定，它會輸出純靜態檔案供靜態託管使用，並停用 SSR 與 API routes。

還有兩種需求在這條流程之外：發布套件給別人用（Vite library mode），以及在多個 App 之間共用程式碼（monorepo，例如用 pnpm workspaces）。

## 先從最簡單的架構開始，有需要再加

原則只有一條：用運作環節最少、能滿足眼前需求的架構開始，等新需求出現時再往上加一層。SPA 是常見的起點：它的產出只有靜態檔案，只要靜態託管就能上線，你不需要自己跑任何伺服器程式。這不代表 SPA 不能有後端——當 App 需要登入或資料庫時，SPA 就去呼叫後端 API，也就是在下面第 3 階段才把那一層加上去。「最簡單」指的是架構，不是工具：Vite 是打造 SPA 的常見方式，webpack 或 Parcel 也能做到一樣的事。

| 階段 | 出現的新需求 | 要加上什麼 |
| --- | --- | --- |
| 1 | 只需要互動，不需要 SEO | SPA（靜態檔案） |
| 2 | 有些頁面需要被搜尋引擎找到 | 把這些頁面預先渲染（SSG） |
| 3 | 每次請求才知道的資料，或需要 API、登入、資料庫 | 加上後端：BaaS（backend as a service，例如 Firebase 或 Supabase）、serverless functions，或改用 SSR 框架 |

**Serverless functions** 是幾小段後端程式（例如單一個 API endpoint），雲端平台只在請求進來時才執行，所以你不用一直開著一台伺服器（例如 AWS Lambda 或 Vercel Functions）。它們的限制以及與其他後端形式的比較，請見[選擇技術堆疊](/blog/choosing-the-stack)。

> [!PRINCIPLE] 核心原則
> 兩個問題決定渲染模式，第三個問題決定要不要加後端。從最簡單的架構開始，真的有需求時才多加一層。
