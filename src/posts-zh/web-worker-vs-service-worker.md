---
title: "Web Worker 與 Service Worker"
---

**你會學到：** Web Worker 和 Service Worker 各自解決什麼問題、如何在 React 或 Next.js 專案中使用，以及使用 Service Worker 最常踩到的三個坑。

兩者都是在頁面之外執行的 JavaScript，名字裡也都有「worker」。但它們的相似處就到此為止。

![Where a Web Worker and a Service Worker sit in the browser](diagram:web-worker-vs-service-worker-position)

| | Web Worker | Service Worker |
| --- | --- | --- |
| 解決什麼問題 | 繁重運算讓頁面卡死 | 離線使用、快取與推播通知 |
| 生命週期 | 由元件建立，停止時結束 | 每個網站註冊一次，由瀏覽器管理 |
| 攔截請求 | 否 | 是，頁面發出的每個請求都會經過 |
| 服務範圍 | 只服務建立它的那個頁面 | 整個網站的所有分頁 |
| 例子 | 排序 200,000 筆資料但不讓畫面凍結 | 搭捷運沒訊號時，仍能打開剛看過的新聞文章 |

兩者有兩個共同限制：都不能碰 DOM，所以無法讀取或修改畫面上的內容。Service Worker 另外要求使用 HTTPS，開發時則允許 `localhost`。

## Web Worker：把繁重工作移出 main thread

頁面上的 JavaScript 跑在單一執行緒上，這條執行緒同時還負責繪製畫面。長時間的運算會卡住它，讓整個頁面失去回應。Web Worker 把運算移到另一條執行緒去跑，算完再把結果送回來。

```ts
// sort.worker.ts
self.onmessage = (e: MessageEvent<number[]>) => {
  self.postMessage([...e.data].sort((a, b) => a - b))
}

// 在 React 元件中
useEffect(() => {
  const worker = new Worker(new URL('./sort.worker.ts', import.meta.url))
  worker.onmessage = (e) => setSorted(e.data)
  worker.postMessage(numbers)
  return () => worker.terminate()
}, [numbers])
```

`new URL(…, import.meta.url)` 這種寫法，能讓 bundler 把 worker 檔案分開打包。在 Next.js 裡，`new Worker` 必須放在 `useEffect` 裡面：server rendering 時沒有瀏覽器，也沒有 `Worker`，寫在模組頂層會直接報錯。Cleanup function 則負責在元件卸載時終止 worker。

## Service Worker：瀏覽器裡的可程式化 proxy

Service Worker 是瀏覽器在背景隨時待命的一段腳本。頁面發出的每個請求都會先經過它，由它決定怎麼處理。

![What a Service Worker can do with each request](diagram:service-worker-request-decision)

由此衍生出四種用途：

| 用途 | 做什麼 | 例子 |
| --- | --- | --- |
| 離線使用 | 沒有網路時，用已存下來的副本回應請求。 | 已安裝的 App 在飛機上依然打得開。 |
| 快取策略 | 針對不同請求，決定走快取還是走網路。 | 字型走快取，價格走網路。 |
| 推播通知 | 即使網站沒開，也能喚醒並顯示通知。 | 「你的訂單已出貨。」 |
| 背景同步（Background sync） | 網路恢復後自動重試請求。 | 排隊等著送出的訊息。截至 2026 年 10 月，僅 Chromium 系瀏覽器支援。 |

其中你最常設定的會是快取策略。

![Three caching strategies a Service Worker can use](diagram:service-worker-cache-strategies)

*Cache first* 適合很少變動的檔案，例如 logo。*Network first* 適合必須保持最新的資料，網路不通時再用快取墊底。*Stale-while-revalidate* 會先立刻用快取回應，同時在背景抓新版來更新快取。

以下是一個最精簡的 cache-first worker 以及它的註冊寫法：

```js
// public/sw.js
const CACHE = 'app-v1'
self.addEventListener('install', (e) =>
  e.waitUntil(caches.open(CACHE).then((c) => c.addAll(['/', '/logo.svg']))))
self.addEventListener('fetch', (e) =>
  e.respondWith(caches.match(e.request).then((hit) => hit || fetch(e.request))))

// 在頁面中註冊一次
if ('serviceWorker' in navigator) navigator.serviceWorker.register('/sw.js')
```

## 三個常見的坑

![How a new Service Worker version takes over](diagram:service-worker-update-timeline)

| 坑 | 會發生什麼事 | 該怎麼做 |
| --- | --- | --- |
| 更新沒有生效 | 新版本裝好了，但會等到所有跑著舊版的分頁都關掉才接手，使用者因此一直看到舊版程式。 | 為快取名稱加上版本號。只有在你能接受中途切換版本時，才使用 `skipWaiting()` 與 `clients.claim()`。 |
| 快取到私密資料 | 在 `/api/me` 套用 cache-first 規則，在共用裝置上可能把前一位使用者的資料顯示給下一個人。 | 只快取公開的靜態檔案，絕不快取需要登入驗證的回應。 |
| 只在 HTTPS 下運作 | 在純 HTTP 環境下，註冊會靜默失敗。 | 正式環境使用 HTTPS，開發時使用 `localhost`。 |

要除錯時，打開 Chrome DevTools，切到 Application 面板並選擇 Service Workers。你可以在這裡看到 active 和 waiting 的版本、強制更新，以及清除快取。Lighthouse 則提供 PWA 檢查，會回報還缺了哪些項目。

> [!NOTE] 其他相關內容
> 資料傳進 worker 時會發生什麼事、Service Worker 的 scope 與更新規則，以及相關的快取函式庫，請見[瀏覽器 Worker](/blog/browser-workers-boundaries)。至於從 queue 拿工作來做的 server 端 worker，請見 [Queue 與 worker](/blog/queues-and-workers)。

> [!PRINCIPLE] 核心原則
> Web Worker 解決的是頁面卡死，Service Worker 解決的是頁面依賴網路。它們跑在不同的地方，目的也完全不同。
