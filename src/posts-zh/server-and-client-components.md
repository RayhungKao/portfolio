---
title: "Server Components 與 Client Components：誰在哪裡執行"
---

**你會學到：** Server Components 與 Client Components 的差別、為什麼 Client Component 會執行兩次，以及 Next.js 除了元件之外還有哪些伺服器端入口。

在 App Router 裡，沒有加上 `'use client'` 的檔案預設就是 Server Component。只有在需要互動或瀏覽器功能時，才切換成 Client Component。一個問題就能決定：這個檔案需要互動或瀏覽器嗎？

## 兩種元件

| | Server Component（預設） | Client Component（`'use client'`） |
| --- | --- | --- |
| 在哪裡執行 | Node.js：build 時，或開發時的 dev server | 瀏覽器（build 時也會先預先渲染一次） |
| 可以用 | `fs`、`export const metadata`、`generateStaticParams` | `useState`、`useEffect`、`onClick`、`window`、`localStorage` |
| 不能用 | Hooks、事件處理函式、`window` | `fs`、`metadata`、`generateStaticParams` |
| 送到瀏覽器的 JavaScript | 沒有，只送算好的 HTML | 有，使用者需要下載 |

## 規則：Server Component 包住 Client Components

`'use client'` 會往下傳遞：一個檔案標成 client 之後，它 import 的檔案也會一起變成 client。反過來則沒問題：Server Component 可以 import 並渲染 Client Component。常見的寫法是外層用 Server Component 讀資料、設定 metadata，再把資料當作 props 傳給內層的 Client Component。

有一件事要注意：只能在伺服器上跑的模組（例如用到 `fs` 的模組），如果被 Client Component import，build 就會失敗。把型別和純函式拆到另一個檔案裡，讓 client 只 import 那個檔案。

## Client Component 會預先渲染一次

Client Component 在 build 時也會先預先渲染成 HTML，讓訪客一打開頁面就能看到內容。接著瀏覽器載入 JavaScript 接手畫面，這就是 hydration（見 [CSR、SSG 與 SSR](/blog/csr-ssg-ssr)）。因此 Client Component 會在 Node 跑一次、在瀏覽器又跑一次，這帶來兩個限制。

- **初始化時不要讀 `window`。** 預先渲染跑在 Node 上，那裡沒有 `window`。依賴螢幕寬度的狀態必須等 mount 之後在 `useEffect` 裡設定。否則預先渲染出來的 HTML 會跟瀏覽器第一次渲染的結果不同，React 就會報 hydration 錯誤。
- **有些程式碼連預先渲染都不行。** 畫布函式庫一載入就會碰到 `window` 和 `canvas`。改用 `next/dynamic` 搭配 `{ ssr: false }`，讓它在 build 時完全不執行，只在瀏覽器裡跑。`ssr: false` 只能寫在 Client Component 裡，所以要在伺服器端的 layout 和畫布之間加一層非常薄的 `'use client'` 檔案。

## 為什麼不能全部 Client，也不能全部 Server

不能全部做成 Client Component：

1. 有些功能只存在於 Server Component。`metadata` 決定每個網址的標題與分享預覽，`generateStaticParams` 決定要產生哪些頁面。
2. 有些程式碼不能在瀏覽器裡跑，例如用來讀檔的 `fs`。
3. Server Component 的程式碼不會送到瀏覽器，所以每多一個 `'use client'`，使用者就要多下載一份 JavaScript。

也不能全部做成 Server Component：任何需要 `useState`、`useEffect`、事件處理或 `window` 的東西（主題切換、畫布、在導覽列標出目前頁面），沒有瀏覽器就跑不起來。

實務上都是 Server Component 包住 Client Components：外層負責讀資料和設定 metadata，內層負責互動。

## 除了 Server Components 之外的伺服器入口

Server Components 負責渲染頁面。伺服器有時也要回應各種動作，Next.js 為此提供了三個入口。

| 入口 | 檔案 | 是什麼 | 範例 |
| --- | --- | --- | --- |
| Route Handler | `app/api/orders/route.ts` | 給任何呼叫者用的標準 HTTP endpoint | 金流服務的 webhook、手機 App 的 API |
| Server Action | 標記 `'use server'` 的函式 | 可以直接從表單或元件呼叫的函式 | 「送出訂單」按鈕 |
| `proxy.ts` | 放在專案根目錄的單一檔案（在 Next.js 16 取代了 `middleware.ts`） | 在匹配路由之前執行 | 把沒有 session 的訪客從 `/dashboard` 導走 |

**Server Action 是一個公開的 POST endpoint。** 它在元件裡看起來像一般的函式呼叫，但在底層 Next.js 會配給它一個網址，任何找到那個網址的人都可以對它送請求，還能塞入你沒預期到的資料。所以每一個 action 都必須做跟一般 endpoint 一樣的檢查。下面這個範例把每一層都標出來，對照[後端內部](/blog/inside-a-backend)的分層：

```ts
// app/orders/actions.ts
'use server'

export async function placeOrder(formData: FormData) {
  // 1. 誰在呼叫？任何人都打得到這個 endpoint，所以每次都要檢查。
  const user = await getSessionUser() // 讀取 session cookie
  if (!user) throw new Error('login required')

  // 2. 輸入的格式對嗎？永遠不要信任表單資料。
  const parsed = orderSchema.safeParse(Object.fromEntries(formData))
  if (!parsed.success) return { error: 'bad input' }

  // 3. 交給掌握商業規則的 service 層處理。
  return createOrder(user.id, parsed.data)
}
```

`proxy.ts` 只是粗略的第一道關卡，不能取代上面這些檢查。它適合拿來提早導向，但 Route Handler 和 Server Action 仍可能透過其他方式被呼叫，所以每一個都還是要自己驗證使用者身分。

在 static export 裡，這三個在收到請求時都不會運作。[靜態匯出](/blog/static-export-and-build-time)會列出最後還剩下哪些功能。

> [!PRINCIPLE] 核心原則
> 預設用 Server Components，只把需要互動或瀏覽器的一小部分標成 `'use client'`。把每一個 Server Action 都當成公開的 endpoint 來保護。

下一篇：[靜態匯出](/blog/static-export-and-build-time)。
