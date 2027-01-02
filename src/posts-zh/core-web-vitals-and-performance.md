---
title: "Core Web Vitals 與前端效能：LCP、INP 與 CLS 實戰"
---

**你會學到：** LCP、INP 與 CLS 實際量測的是什麼（以及為什麼 INP 取代了 FID）、實驗室分數與第 75 百分位真實使用者監控（RUM）的差異、三項指標各自常見的反模式與修正寫法，以及如何在 CI 裡把關 bundle 體積與 Lighthouse 效能預算。

在一台高階筆電加上光纖網路上跑出來的本機效能，幾乎無法反映 SaaS 網頁在中階 Android 手機搭配壅塞 4G 網路上的真實體感。前端效能調校需要直接對應使用者「看得到、感覺得到」的指標，而不只是看 `DOMContentLoaded` 什麼時候觸發。

Google 的 **Core Web Vitals** 把使用者的速度體感濃縮成三項核心指標，分別涵蓋載入速度、互動反應與視覺穩定度。

## 三項 Core Web Vitals（2026–2027 標準）

每項指標都是以行動裝置與桌機真實造訪的**第 75 百分位（p75）**來評估——也就是至少 75% 的真實頁面載入都要落在「良好（Good）」門檻以內：

| 指標 | 全名 | 量測對象 | 良好（Good） | 需改善 | 不佳（Poor） |
| --- | --- | --- | --- | --- | --- |
| **LCP** | Largest Contentful Paint | 視窗可視範圍內最大的圖片、影片封面或文字區塊完成算繪的時間 | ≤ 2.5 秒 | 2.5 – 4.0 秒 | > 4.0 秒 |
| **INP** | Interaction to Next Paint | 從使用者操作（點擊、觸控、按鍵）到下一個視覺畫面繪製完成的延遲，量測整個頁面停留期間最慢的互動 | ≤ 200 毫秒 | 200 – 500 毫秒 | > 500 毫秒 |
| **CLS** | Cumulative Layout Shift | 頁面生命週期內所有非預期版面位移分數（影響比例 × 位移距離比例）的總和 | ≤ 0.1 | 0.1 – 0.25 | > 0.25 |

**為什麼 INP 在 2024 年取代了 FID：** 過去的 **First Input Delay（FID）** 只量測*第一次*點擊在事件處理函式開始跑之前的輸入延遲。一個頁面就算 FID 只有 10 毫秒，只要使用者之後每次點開篩選選單都卡住 600 毫秒，體感依然很差。**INP** 會追蹤整段停留期間的每一次點擊、輕觸與按鍵，並量測完整週期——輸入延遲、事件回呼執行時間，加上瀏覽器的排版與繪製——回報最慢的那次互動（在極長停留的工作階段則取第 98 百分位）。

## 實驗室數據 vs. 現場數據（RUM 與 CrUX）

許多團隊看到 Lighthouse 跑出 98 分就安心上線，結果客戶還是抱怨後台很頓。落差來自**實驗室數據（lab data）**與**現場數據（field data）**的本質不同：

- **實驗室數據**（Lighthouse、WebPageTest、Chrome DevTools Performance 面板）是在可重現的模擬限速環境下測出來的。它非常適合在上線前抓出退化、或在 Continuous Integration（CI）裡把關 pull request，但它無法還原登入後的真實資料量、冷熱快取比例與真實點擊流程——這也是為什麼 Lighthouse 無法直接量出真實工作階段的 INP，只能用 **Total Blocking Time（TBT）** 作為實驗室替代指標。
- **現場數據 / Real User Monitoring（RUM）** 量測的是正式環境裡真實使用者的工作階段。**Chrome User Experience Report（CrUX）** 會彙整近 28 天內同意回傳統計的 Chrome 使用者公開數據（PageSpeed Insights 與 Google Search Console 採用的就是這份資料）。但對於需要登入的 SaaS 後台，CrUX 往往無法細分到個別路由或功能，這時應該導入官方的 `web-vitals` 套件，把 p75 指標回傳到自己的遙測端點：

```ts
import { onCLS, onINP, onLCP } from 'web-vitals'

function reportVital(metric: { name: string; value: number; rating: string }) {
  const body = JSON.stringify({
    name: metric.name,
    value: Math.round(metric.name === 'CLS' ? metric.value * 1000 : metric.value),
    rating: metric.rating,
    path: window.location.pathname,
  })
  navigator.sendBeacon('/api/telemetry/vitals', body)
}

onLCP(reportVital)
onINP(reportVital)
onCLS(reportVital)
```

使用 `navigator.sendBeacon` 可以確保使用者跳轉頁面或關閉分頁時，遙測資料仍會可靠送出，同時不會阻塞主執行緒。

## 修正 LCP：別再拖延首屏主視覺元素

LCP 可以拆成四個階段：**Time to First Byte（TTFB）**、資源載入延遲、資源載入耗時與元素算繪延遲。最常見、也最冤枉的 LCP 殺手，就是幫首屏（above-the-fold）的主圖加上 `loading="lazy"`，或是非得等前端 JavaScript 下載完再發 JSON 請求才知道圖片網址。

```tsx
// 不良示範：首屏主圖設成 lazy-loading，會延遲瀏覽器發現並調降下載優先權
<img
  src="/images/dashboard-hero.png"
  alt="Workspace overview"
  loading="lazy"
/>
```

```tsx
// 修正後：初始 HTML 就能發現圖片、拉高優先權、使用現代格式並標明尺寸
<img
  src="/images/dashboard-hero.avif"
  alt="Workspace overview"
  width={1200}
  height={630}
  fetchPriority="high"
  decoding="async"
/>
```

在 Next.js 裡，幫 `next/image` 加上 `priority`（或較新版本的 `preload`）會自動帶入 `fetchpriority="high"` 並在 `<head>` 插入 `<link rel="preload">`。再搭配 Server-Side Rendering（SSR）或 Static Site Generation（SSG）（詳見 [CSR、SSG 與 SSR](/blog/csr-ssg-ssr)），瀏覽器的預載掃描器在收到第一塊 HTML 時就能立刻抓主圖，完全不必苦等 JavaScript hydration。

## 修正 CLS：在資源到達前先預留空間

版面位移的根源，是瀏覽器先把文字排好版，接著晚到的圖片、網頁字型或動態插入的公告橫幅突然把下方內容往下擠——讓使用者原本要按「取消」，結果誤按到「刪除」。

```tsx
// 不良示範：圖片沒有尺寸，且動態公告列沒有預留高度
export function PromoHeader({ banner }: { banner: string | null }) {
  return (
    <header>
      {banner && <div className="banner">{banner}</div>}
      <img src="/images/product-shot.webp" alt="Product screenshot" />
    </header>
  )
}
```

```css
/* 修正後：先用 aspect-ratio 保留媒體比例，並為字型設定尺寸對齊 */
.product-shot {
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
}

@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-var.woff2') format('woff2');
  font-display: swap;
  size-adjust: 100%;
}
```

在 Next.js 中，`next/font` 會自動產生對齊字體高度與寬度的替代字型參數（`ascent-override`、`descent-override`、`size-adjust`），從系統預設字型切換成網頁字型時幾乎不會引發文字重排。至於動態公告列、Skeleton 佔位區或廣告區塊，則應該事先用 `min-height` 預留空間，或改以固定浮層顯示，避免把整份文件往下推。

## 修正 INP：拆解主執行緒上的 Long Tasks

瀏覽器的主執行緒同時負責執行 JavaScript、計算樣式、排版與繪製。任何連續執行超過 **50 毫秒**的同步 JavaScript 區塊都稱為 **Long Task**；如果使用者剛好在一段 300 毫秒的 Long Task 執行期間點擊按鈕，瀏覽器連開始處理點擊都得排隊等它跑完。

```tsx
// 不良示範：每次按鍵都同步篩選並重繪一萬列資料，直接卡死輸入框畫面更新
function handleSearch(value: string) {
  setQuery(value)
  setFilteredRows(filterAndSortRows(allRows, value))
}
```

```tsx
// 修正後：輸入框保持最高優先權，把耗時的表格重繪標記為非緊急的 transition
import { startTransition, useState } from 'react'

function handleSearch(value: string) {
  setQuery(value) // 緊急更新：瀏覽器立刻繪出剛輸入的字元
  startTransition(() => {
    setFilteredRows(filterAndSortRows(allRows, value))
  })
}
```

實務上有三種互補的做法能把 INP 壓在 200 毫秒以下：

1. **用 `startTransition` 或 `useDeferredValue` 區分更新優先權：** 讓 React 先把控制權還給瀏覽器繪出輸入字元或按鈕點擊回饋，再處理龐大的清單比對與重繪。
2. **在長迴圈裡主動讓出主執行緒：** 前端處理大批次資料時，透過 `await scheduler.yield()`（在不支援的瀏覽器退回 `new Promise((r) => setTimeout(r, 0))`）切分工作，讓中途進來的使用者操作能夠插隊。
3. **把重運算搬離主執行緒：** CSV 解析、雜湊計算、語法高亮或圖片處理都適合放進 **Web Worker**（詳見 [Web Worker 與 Service Worker](/blog/web-worker-vs-service-worker)），把主執行緒完整留給畫面算繪。

## 維運與架構上的取捨

- **什麼都設高優先權，等於沒有優先權。** 幫五張圖片同時加 `fetchPriority="high"` 只會排擠關鍵 CSS 與字型。高優先權只留給唯一的首屏 LCP 候選元素。
- **過度拆包（code splitting）可能傷害 INP。** 把每個小彈窗都拆成 lazy chunk 會縮小初始 JavaScript，但慢速網路下點擊按鈕得多跑一趟網路請求。可在滑鼠移入或聚焦時預先抓取。
- **Web Worker 有序列化成本。** 把只跑 2 毫秒的排序丟進 Worker 往往比主執行緒更慢，因為除非轉移 `ArrayBuffer`，`postMessage` 會複製資料。先用 Profiler 量測，只搬超過 16–50 毫秒的重運算。

## 在 CI 裡落實效能預算（Lighthouse CI 與 Bundle 檢查）

效能退化幾乎都是悄悄發生的：一個 180 KB 的日期處理套件，或一張沒壓縮的首屏 PNG，只要混進一個 pull request 就足以讓手機版 LCP 翻倍。可以在 CI 裡用 **Lighthouse CI**（`@lhci/cli`）搭配 bundle 體積預算自動把關：

```json
{
  "ci": {
    "collect": {
      "url": ["http://localhost:3000/", "http://localhost:3000/pricing"],
      "numberOfRuns": 3
    },
    "assert": {
      "assertions": {
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
        "cumulative-layout-shift": ["error", { "maxNumericValue": 0.1 }],
        "total-blocking-time": ["error", { "maxNumericValue": 200 }],
        "resource-summary:script:size": ["warn", { "maxNumericValue": 204800 }]
      }
    }
  }
}
```

設定 `numberOfRuns: 3`（或 5）讓 Lighthouse CI 取中位數，避免受 CI 機器負載波動影響而誤報；再搭配建置期的 bundle 體積檢查（例如 `size-limit` 或 Next.js build 輸出門檻），在 pull request 階段就把過胖的 JavaScript chunk 攔下來。

> [!PRINCIPLE] 核心原則
> 效能調校要看真實使用者在第 75 百分位的體驗，而不是本機跑出來的一次 Lighthouse 高分。讓 LCP 資源第一時間可被發現、在資源抵達前先預留版面空間、避免主執行緒被 Long Task 阻塞，並用 CI 效能預算守住成果。
