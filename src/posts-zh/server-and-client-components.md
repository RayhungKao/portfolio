---
title: "Server Components 與 Client Components：誰在哪裡執行"
---

**你會學到：** Server Components 與 Client Components 的差別、為什麼 Client Component 會執行兩次，以及 Next.js 除了元件之外還有哪些伺服器端入口。

在 App Router 裡，沒有加上 `'use client'` 的檔案預設就是 Server Component。只有在需要互動或瀏覽器功能時，才切換成 Client Component。一個問題就能決定：這個檔案需要互動或瀏覽器嗎？

## 兩種元件

| | Server Component（預設） | Client Component（`'use client'`） |
| --- | --- | --- |
| 在哪裡執行 | Node.js：build 時（SSG）、每次請求時（SSR），或開發時的 dev server | 瀏覽器（初始 HTML 也會先在伺服器端預先渲染一次） |
| 可以用 | `fs`、`export const metadata`、`generateStaticParams` | `useState`、`useEffect`、`onClick`、`window`、`localStorage` |
| 不能用 | Hooks、事件處理函式、`window` | `fs`、`metadata`、`generateStaticParams` |
| 送到瀏覽器的內容 | 不送元件 JS；只送 HTML 與 RSC Payload（Flight stream） | 元件 JS bundle，在瀏覽器中進行 hydration |

## 規則：Server Component 包住 Client Components

`'use client'` 會往下傳遞：一個檔案標成 client 之後，它 import 的檔案也會一起變成 client。反過來則沒問題：Server Component 可以 import 並渲染 Client Component。常見的寫法是外層用 Server Component 讀資料、設定 metadata，再把資料當作 props 傳給內層的 Client Component。

掌握三個邊界規則，就能維持清晰的切分：

- **Props 必須可序列化（RSC 序列化邊界）。** 從 Server Component 傳給 Client Component 的資料都要經過網路序列化：純物件、陣列、字串、數字、`Date`、`Map`、`Set` 與 Promise 都可以，但函式、class 實例與原始 ORM 物件不行。往下傳之前，先將資料轉成純 DTO。
- **用 `import 'server-only'` 保護伺服器端模組。** 只能在伺服器上跑的模組（例如用到 `fs` 或資料庫連線憑證的模組），一旦被 Client Component 誤 import 就會讓 build 失敗。在檔案頂部加上 `import 'server-only'`，就能在建置期立刻擋下誤用；共用的型別和純函式則拆到另一個檔案讓兩邊都能 import。
- **把 Server Component 當成 `children` 傳進 Client Component。** Client Component 不能直接 `import` Server Component，但可以接收由外層 Server Component 渲染好、透過 `children`（或 slot）prop 傳進來的 Server Component，例如 `<Modal><ServerRenderedDetails /></Modal>`。

## Client Component 會預先渲染一次

Client Component 在伺服器端（build 時或請求時）也會先預先渲染成 HTML，讓訪客一打開頁面就能看到內容。接著瀏覽器載入 JavaScript 接手畫面，這就是 hydration（見 [CSR、SSG 與 SSR](/blog/csr-ssg-ssr)）。因此 Client Component 會在 Node 跑一次、在瀏覽器又跑一次，這帶來兩個限制。

- **不要在伺服器與瀏覽器產出不同結果。** 預先渲染跑在 Node 上，那裡沒有 `window`，而且 `Date.now()` 或依賴語系的格式化（如 `toLocaleDateString()`）也可能與訪客瀏覽器不同，任何差異都會讓 React 回報 hydration 錯誤。在 React 19 中，針對視窗寬度或 `matchMedia` 等瀏覽器限定值，優先使用 `useSyncExternalStore`（搭配穩定的 server snapshot）而非在 `useEffect` 裡 `setState`；格式化日期時則明確指定 `timeZone` 與語系。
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
| `proxy.ts` | 放在專案根目錄的單一檔案（在 Next.js 16 取代了 `middleware.ts`） | 在比對路由之前執行 | 把沒有 session 的訪客從 `/dashboard` 導走 |

**Server Action 是一個公開的 POST endpoint。** 它在元件裡看起來像一般的函式呼叫，但在底層 Next.js 會配給它一個網址，任何找到那個網址的人都可以對它送請求，還能塞入你沒預期到的資料。所以每一個 action 都必須做跟一般 endpoint 一樣的檢查。下面這個範例把每一層都標出來，對照[後端內部](/blog/inside-a-backend)的分層：

```ts
// app/orders/actions.ts
'use server'

import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'

export async function placeOrder(formData: FormData) {
  // 1. 誰在呼叫？任何人都打得到這個 endpoint，所以每次都要檢查。
  const user = await getSessionUser() // 讀取 session cookie
  if (!user) redirect('/login')       // 或回傳 { error: 'login required' }

  // 2. 輸入的格式對嗎？永遠不要信任表單資料。
  const parsed = orderSchema.safeParse(Object.fromEntries(formData))
  if (!parsed.success) return { error: 'bad input' }

  // 3. 交給掌握商業規則的 service 層處理，接著重新驗證快取畫面。
  const order = await createOrder(user.id, parsed.data)
  revalidatePath('/orders')           // 或 revalidateTag('orders')
  return { order }
}
```

對於可預期的失敗（驗證錯誤、未登入），建議回傳具型別的錯誤物件或呼叫 `redirect()`，而不是直接 `throw`：在正式環境中，Next.js 會把拋出的錯誤訊息遮罩成一般的 digest，避免洩漏內部細節。資料寫入成功後，呼叫 `revalidatePath` 或 `revalidateTag` 讓受影響的 Server Components 取得最新資料。

`proxy.ts` 只是粗略的第一道關卡，不能取代上面這些檢查。它適合拿來提早導向，但 Route Handler 和 Server Action 仍可能透過其他方式被呼叫，所以每一個都還是要自己驗證使用者身分。

在 static export 裡，這三個在收到請求時都不會運作。[靜態匯出](/blog/static-export-and-build-time)會列出最後還剩下哪些功能。

> [!PRINCIPLE] 核心原則
> 預設用 Server Components，只把需要互動或瀏覽器的一小部分標成 `'use client'`。把每一個 Server Action 都當成公開的 endpoint 來保護。

下一篇：[靜態匯出](/blog/static-export-and-build-time)。
