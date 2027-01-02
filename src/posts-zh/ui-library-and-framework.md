---
title: "UI library 與 framework：React、Vue、Next.js 和 Astro 之間的關係"
---

**你會學到：** UI library 和 framework 的界線在哪裡、什麼時候需要 framework、怎麼挑選 UI library，以及怎麼看懂市場數據而不被誤導。

UI library 決定**單一畫面怎麼建出來**。Framework 決定**整個網站怎麼運作**。兩者屬於不同的層次，不是互相取代的關係。

![Framework 包住 UI library，並補上網站其餘的基礎設施](diagram:ui-library-in-framework)

Framework 把 UI library 包在裡面，再加上 routing、渲染模式、資料載入和建置設定。如果不用 framework，這些東西你都得自己拼起來。

## UI library：畫面怎麼建出來

UI library 負責管理元件、狀態，以及更新畫面。下表列出的是業界常見的印象，只是普遍的口碑，不是定論。

| 選項 | 大家通常對它的印象 |
| --- | --- |
| React | 生態系最大，套件和職缺都最多 |
| Vue | 學習曲線平緩，官方配套工具齊全 |
| Svelte | 在建置階段就編譯完成，語法精簡 |
| Solid | 細粒度的畫面更新，語法接近 React |

## Framework：整個網站怎麼運作

| Framework | UI library | 定位 |
| --- | --- | --- |
| Next.js | React | 全端框架，支援 SSR 和 SSG，採用檔案系統路由（file-based routing） |
| Nuxt | Vue | Vue 的全端框架 |
| SvelteKit | Svelte | Svelte 的全端框架 |
| Astro | React、Vue、Svelte 等 | 以內容型網站為優先，預設輸出靜態 HTML，並透過 Islands 架構依需求 hydrate |
| React Router（framework mode） | React | 原本是 routing 套件，也能當成 framework 使用，底層是 Vite，提供 SSR 和預先渲染選項 |
| TanStack Start | React（與 Solid） | 建構在 Vite 與 TanStack Router 之上的全端框架，提供型別安全的 SSR 與 server functions |

## 什麼時候需要 framework

需要 SSG 或 SSR、檔案系統路由，或是 API routes 時，就需要 framework。即使在 React 19 中，React Server Components（RSC）與 Server Functions 仍需要 framework 或 bundler 整合，無法單靠 React 獨立運作。需要登入才能用的應用程式（SPA）可以只從 UI library 搭配建置工具開始，但規模稍大的 SPA 最後通常還是會自己組裝 router 與資料快取層（例如 TanStack Query）。

## 怎麼挑選 UI library

團隊熟悉度、生態系（套件與人才），以及你想搭配的 framework，通常比效能差異更重要。如果你已經決定用 Next.js，那 UI library 的答案就已經確定了：React。

## 怎麼看市場數據

State of JavaScript 2025（約 13,000 名填答者，樣本偏向活躍開發者）顯示，Next.js 的使用率約 59%，Vite 約 84%。但兩者並不是競爭對手：Vite 是建置工具，同時也是 Nuxt、SvelteKit 和 Astro 等 framework 的底層；Next.js 則是 framework。在同一份調查中，約有 17% 的 Next.js 使用者對它抱持負面評價。

> [!PRINCIPLE] 核心原則
> 先讓渲染需求決定你需不需要 framework，再依團隊與生態系挑選 UI library。
