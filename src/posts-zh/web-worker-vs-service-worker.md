---
title: "Web Worker 與 Service Worker"
---

**你會學到：** Web Worker 和 Service Worker 各自解決什麼問題、如何在 React 或 Next.js 專案中使用，以及使用 Service Worker 最常踩到的三個坑。

兩者都是在頁面之外執行的 JavaScript，名字裡也都有「worker」。但它們的相似處就到此為止。

![Web Worker 與 Service Worker 在瀏覽器中的位置](diagram:web-worker-vs-service-worker-position)

| | Web Worker | Service Worker |
| --- | --- | --- |
| 解決什麼問題 | 繁重運算讓頁面卡死 | 離線使用、快取與推播通知 |
| 生命週期 | 由元件建立，停止時結束 | 每個網站註冊一次，由瀏覽器管理 |
| 攔截請求 | 否 | 是，頁面發出的每個請求都會經過 |
| 服務範圍 | 只服務建立它的那個頁面 | 整個網站的所有分頁 |
| 例子 | 排序 200,000 筆資料但不讓畫面凍結 | 搭捷運沒訊號時，仍能打開剛看過的新聞文章 |

兩者有兩個共同限制：都不能碰 DOM 或 `window`，所以無法讀取或修改畫面上的內容；且兩者與頁面之間的通訊都必須跨越非同步的 `postMessage` 邊界。此外，Service Worker 還需要 Secure Context（正式環境使用 HTTPS，開發時允許 `localhost`）。

## Web Worker：把繁重工作移出 main thread

頁面上的 JavaScript 跑在單一執行緒上，這條執行緒同時還負責繪製畫面。長時間的運算會卡住它，讓整個頁面失去回應。Web Worker 把運算移到另一條執行緒去跑，算完再把結果送回來。

```ts
// sort.worker.ts
self.onmessage = (e: MessageEvent<number[]>) => {
  self.postMessage([...e.data].sort((a, b) => a - b))
}

// 在 React 元件中
const workerRef = useRef<Worker | null>(null)

useEffect(() => {
  const worker = new Worker(new URL('./sort.worker.ts', import.meta.url), { type: 'module' })
  worker.onmessage = (e: MessageEvent<number[]>) => setSorted(e.data)
  workerRef.current = worker
  return () => {
    worker.terminate()
    workerRef.current = null
  }
}, [])

useEffect(() => {
  workerRef.current?.postMessage(numbers)
}, [numbers])
```

`new URL(…, import.meta.url)` 這種寫法，能讓 bundler 把 worker 檔案分開打包，而 `{ type: 'module' }` 允許在 worker 內使用 ES import。把 worker 存在 `useRef` 中，可以避免每次 `numbers` 變動都重新銷毀並建立執行緒；第二個 effect 只負責送出新輸入。在 Next.js 裡，於 `useEffect` 中建立 worker 也能避免 server rendering 時因沒有瀏覽器與 `Worker` 而回報錯誤。Cleanup function 則負責在元件卸載時終止 worker。

## Service Worker：瀏覽器裡的可程式化 proxy

Service Worker 是瀏覽器在背景隨時待命的一段腳本。頁面發出的每個請求都會先經過它，由它決定怎麼處理。

![Service Worker 對每個請求能做的處理決策](diagram:service-worker-request-decision)

由此衍生出四種用途：

| 用途 | 做什麼 | 例子 |
| --- | --- | --- |
| 離線使用 | 沒有網路時，用已存下來的副本回應請求。 | 已安裝的 App 在飛機上依然打得開。 |
| 快取策略 | 針對不同請求，決定走快取還是走網路。 | 字型走快取，價格走網路。 |
| 推播通知 | 即使網站沒開，也能喚醒並顯示通知。 | 「你的訂單已出貨。」 |
| 背景同步（Background sync） | 網路恢復後自動重試請求。 | 排隊等著送出的訊息。截至 2026 年 10 月，僅 Chromium 系瀏覽器支援。 |

其中你最常設定的會是快取策略。

![Service Worker 可使用的三種快取策略](diagram:service-worker-cache-strategies)

*Cache first* 適合很少變動的檔案，例如 logo。*Network first* 適合必須保持最新的資料，網路不通時再用快取墊底。*Stale-while-revalidate* 會先立刻用快取回應，同時在背景抓新版來更新快取。

以下是一個最精簡的 worker，包含舊快取清理、HTML 導覽走 Network-First、靜態資源走 Cache-First：

```js
// public/sw.js
const CACHE = 'app-v1'
self.addEventListener('install', (e) =>
  e.waitUntil(caches.open(CACHE).then((c) => c.addAll(['/logo.svg']))))

self.addEventListener('activate', (e) =>
  e.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(keys.filter((k) => k !== CACHE).map((k) => caches.delete(k))))))

self.addEventListener('fetch', (e) => {
  if (e.request.method !== 'GET') return
  if (e.request.mode === 'navigate') {
    // HTML 走 Network-First，避免部署後一直卡在舊版頁面
    e.respondWith(fetch(e.request).catch(() => caches.match(e.request)))
    return
  }
  e.respondWith(caches.match(e.request).then((hit) => hit || fetch(e.request)))
})

// 在頁面中註冊一次
if ('serviceWorker' in navigator) navigator.serviceWorker.register('/sw.js')
```

## 三個常見的坑

![新版 Service Worker 接手的時間軸](diagram:service-worker-update-timeline)

| 坑 | 會發生什麼事 | 該怎麼做 |
| --- | --- | --- |
| 更新沒有生效 | 新版本裝好了，但會等到所有跑著舊版的分頁都關掉才接手，使用者因此一直看到舊版程式。 | 為快取名稱加上版本號。只有在你能接受中途切換版本時，才使用 `skipWaiting()` 與 `clients.claim()`。 |
| 快取到私密資料 | 在 `/api/me` 套用 cache-first 規則，在共用裝置上可能把前一位使用者的資料顯示給下一個人。 | 只快取公開的靜態檔案，絕不快取需要登入驗證的回應。 |
| 只在 HTTPS 下運作 | 在非 Secure Context（純 HTTP）下，`navigator.serviceWorker` 為 `undefined`，因此註冊根本不會執行。 | 正式環境使用 HTTPS，開發時使用 `localhost`。 |

要除錯時，打開 Chrome DevTools 並切到 Application 面板：**Service Workers** 可以檢視 active 與 waiting 版本、強制更新，以及略過或取消註冊 worker；**Manifest** 則可檢查可安裝性與圖示設定（Google 已於 2024 年 5 月在 Lighthouse 12 中移除獨立的 PWA 稽核分類）。

> [!NOTE] 其他相關內容
> 資料傳進 worker 時會發生什麼事、Service Worker 的 scope 與更新規則，以及相關的快取函式庫，請見[瀏覽器 Worker](/blog/browser-workers-boundaries)。至於從 queue 拿工作來做的 server 端 worker，請見 [Queue 與 worker](/blog/queues-and-workers)。

> [!PRINCIPLE] 核心原則
> Web Worker 解決的是頁面卡死，Service Worker 解決的是頁面依賴網路。它們跑在不同的地方，目的也完全不同。
