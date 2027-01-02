---
title: "技術堆疊速查表：三種典型組合與各自取捨"
---

**你會學到：** 三種典型技術堆疊由上到下的分層、怎麼挑起點，以及一份隨時可以回來查的設定表。

這篇文章把整個系列濃縮成三種典型技術堆疊，以及它們之間的取捨。內容涵蓋前面幾篇的前端部分，以及[後端系列](/series/web-backend)的後端部分。

![三種典型技術堆疊由上到下的分層與後端層](diagram:three-stacks-with-backend-layers)

這三種技術堆疊對應三種架構：A 是 SPA，B 是 SSG，C 是 SSR。A 和 B 在有需要時都可以加上虛線標示的後端層；C 則是原本就內建。該補上哪一種後端，請見[選擇技術堆疊](/blog/choosing-the-stack)。

## 取捨

| 技術堆疊 | 適合 | 優點 | 代價 |
| --- | --- | --- | --- |
| A · SPA | 登入後使用的 App、儀表板、創作工具 | 部署最簡單、互動流暢、工具鏈輕量 | SEO 較弱、首次載入要等 JS、路由要自己選 |
| B · 靜態內容 | 作品集、部落格、文件網站 | 快、便宜、利於 SEO、不需要伺服器 | 內容在 build 時就固定，更新就要重新 build |
| C · 全端 SSR | 商店、社群 App、大量動態頁面 | 即時內容、個人化、利於 SEO、內建路由與 API | 需要伺服器 runtime、成本與維運較高、框架較重 |

## 怎麼開始

- 不確定需不需要 SEO：從 A 開始，之後再為部分路由加上預先渲染（往 B 靠攏）。
- 內容大多固定：選 B。如果頁面會定期更新，或需要在靜態外殼中混搭動態區塊，Next.js 等框架也提供介於 B 與 C 之間的 ISR（Incremental Static Regeneration）與 PPR（`use cache`）。
- 每個訪客看到的內容不同，而且頁面必須讓搜尋引擎找得到：選 C。

## 設定速查表

| 項目 | 建議 |
| --- | --- |
| Node | 固定在 Node 22 或 24 LTS（Node 20 已於 2026 年 4 月停止維護）；Next.js 16 需要 `>=20.9.0`，Vite 8 需要 20.19+ 或 22.12+ |
| 套件管理工具 | pnpm 或 npm；每個專案只用一種，並用 `packageManager` 欄位固定版本 |
| CI | 嚴格安裝相依套件、lint、型別檢查、測試、build、部署 |
| 型別檢查 | `tsc --noEmit`；有使用 project references 時改用 `tsc -b` |
| 環境變數 | 只有加上 client 前綴（`VITE_`、`NEXT_PUBLIC_`）的變數會進到 client；不要把機密放在這裡 |
| SPA 部署 | 設定 history fallback；部署在子路徑時設定 `base` |
| 伺服器端機密 | 金鑰放在伺服器端的環境變數裡，瀏覽器永遠看不到。請見[什麼時候需要後端](/blog/when-you-need-a-backend) |
| 登入 | Session cookie 或 JWT；取捨請見[身分驗證：session 與 JWT](/blog/authentication-session-vs-jwt) |
| 資料庫 | 通常預設選 PostgreSQL；請見[資料與儲存](/blog/data-and-storage) |
| 後端型態 | 三選一：放在前端旁邊的 function、全端框架，或獨立的 API 服務；請見[全端框架，還是獨立的後端](/blog/full-stack-or-separate-backend) |

## 延伸閱讀

系列的其他文章請見[系列頁面](/series/web-frontend)。如果想看選定 Next.js 之後實際上怎麼用，接著看 [Next.js 實戰](/blog/app-router-and-layouts)。伺服器端的部分，請接著看[後端系列](/series/web-backend)。

> [!PRINCIPLE] 核心原則
> 用能滿足當下需求的最簡單技術堆疊，等新的需求出現再往上移。
