---
title: "瀏覽器 Worker：跨越邊界的資料、scope 與更新"
---

**你會學到：** 資料傳進 Web Worker 時會發生什麼事、什麼時候該用 transfer 取代複製，以及使用 Service Worker 時最容易絆倒人的規則。

[Web Worker 與 Service Worker](/blog/web-worker-vs-service-worker) 說明了為什麼會有這兩種 worker。這篇談的是實際用起來最容易讓人意外的細節。

## 跨越邊界的資料：clone 還是 transfer

頁面和 Web Worker 之間傳遞的訊息，走的是 **structured clone**：也就是複製一份，而不是共用。這有它的限制與成本：

- 函式、DOM 節點和 class 的方法都無法被 clone。Class 實例傳過去之後，只會剩下一個沒有方法的純物件。
- 複製大型資料既花時間，兩邊也都會各自佔用一份記憶體。

碰到大型二進位資料時，改用 **transfer**。記憶體會直接轉移給 worker，不會複製，原本送出的那一邊則失去它的所有權。

![Structured clone copies; a transfer moves](diagram:clone-vs-transfer)

```ts
const buffer = new ArrayBuffer(8 * 1024 * 1024)
worker.postMessage({ buffer }, [buffer])   // 第二個參數列出要 transfer 的對象
console.log(buffer.byteLength)             // 0：現在它屬於 worker 了
```

常見的可轉移物件（transferable）有 `ArrayBuffer`、`ImageBitmap`、`OffscreenCanvas` 和 `MessagePort`。舉例來說，要把一份 8 MB 的圖片 buffer 送進 worker 套濾鏡，預設會整個複製一份；改用 transfer 幾乎沒有成本。

## 訊息傳遞只是管線，函式庫可以幫你藏起來

原生 worker 靠 `postMessage` 溝通，所以每次呼叫都得自己訂訊息格式、想辦法把回應跟請求配對，還要處理錯誤。Comlink 是一個只有 1.1 kB 的函式庫，把 `postMessage` 包起來，讓你用 `await` 像呼叫本機函式一樣呼叫 worker 裡的函式。另一條路是自己寫訊息處理，如果只有一兩種訊息類型還可以，再多就會很繁瑣。

## 容易絆倒人的 Service Worker 規則

- **Scope。** Service Worker 只能控制它所在目錄以及子目錄底下的頁面。`/sw.js` 可以控制整個網站；`/app/sw.js` 只能控制 `/app/*`。Worker 無法自己擴大 scope，所以通常會放在網站根目錄。
- **要用 production build 測。** Service Worker 在開發模式下常常是被關掉的，快取根本不會生效。驗證時要跑 production build，並打開瀏覽器開發者工具的 Application → Service Workers 檢查。
- **更新行為。** 新版 worker 裝好之後會先等待，直到所有舊頁面都關閉才會接手，除非你呼叫 `skipWaiting`。要想清楚你要哪種行為，以及該怎麼提示使用者。
- **僅限 HTTPS。** Service Worker 只會在 HTTPS 或 `localhost` 上註冊，所以用區網 IP 測試會失敗。

## 不要手寫快取邏輯

快取邏輯最容易出 bug，所以大多數專案都會用函式庫。Workbox 是 Google 出的。Serwist 是 Workbox 開發停滯後分出來的維護分支，提供對應 Next.js、Vite、webpack、Nuxt 和 SvelteKit 的套件。`vite-plugin-pwa` 則是基於 Workbox 的 Vite plugin，可以幫你自動產生 worker（預設的 `generateSW`），或是把 precache 清單注入你自己寫的 worker 裡（`injectManifest`）。用 Next.js 的話，記得對照你用的 bundler 查一下 Serwist 目前的文件，因為 webpack 和 Turbopack 的設定不一樣，文件也未必會寫清楚能不能搭配 `output: 'export'`。正式依賴之前一定要先實測。

## Background Sync

Background Sync 讓 Service Worker 可以在網路恢復後，重試先前失敗的請求，就算頁面已經關掉也沒關係。截至 2026 年 10 月，MDN 將它標為有限支援（limited availability）：Chromium 系瀏覽器能用，Firefox 和 Safari 都不支援。因此絕對不要把它當成送出變更的唯一途徑，還是要保留在 App 開著時重試的 fallback。至於重試佇列怎麼實作，不在本系列範圍內。

> [!PRINCIPLE] 核心原則
> 跨進 worker 的資料預設會被複製，除非你明確用 transfer；Service Worker 的管轄範圍取決於它放在哪個路徑；而快取行為一定要用 production build 測過才能信。
