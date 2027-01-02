---
title: "HTML 是什麼時候產生的：CSR、SSG 與 SSR"
---

**你會學到：** 三種渲染模式差在哪裡、各自要付出的代價是什麼，以及什麼是 hydration。

這三種渲染模式的差別只有一件事：**HTML 是在什麼時候產生的**。

![三種渲染模式的差異在於頁面 HTML 產生的時間點](diagram:when-html-is-produced)

每一列都有一格特別標出來，那就是該頁面的 HTML 真正誕生的時間點。

## CSR：Client-side rendering

HTML 只是一個空殼，由 JavaScript 在瀏覽器裡把內容組出來。部署起來最單純，因為產出只有靜態檔案，而且在頁面之間切換非常順暢。代價是第一次載入得等 JavaScript 下載並執行完——這會拖累 Largest Contentful Paint（LCP）——而且 SEO 與連結分享較弱：Googlebot 會在延遲的第二波階段才執行 JavaScript，而社群平台的連結預覽機器人（Open Graph）和許多 AI 爬蟲根本不執行 JavaScript，只會看到一個空殼。

常見用途：儀表板、SaaS 工具與創作工具。範例：登入後才進得去的管理後台畫面。

## SSG：Static site generation

HTML 在 build time 就先產好了，每個路由對應一個檔案。速度快、成本低、對 SEO 友善，而且不需要跑伺服器。代價是內容在 build time 就必須是已知的，所以資料一改就得重新 build 一次。

常見用途：部落格、技術文件與作品集。範例：這個部落格本身，每篇文章在網站 build 的時候就會變成一個 HTML 檔案。

## SSR：Server-side rendering

每次有請求進來，伺服器就即時產生這頁的 HTML。內容永遠是最新的、可以針對不同訪客給不同畫面，對 SEO 也很友善。代價是你必須維持一個一直待命的 server runtime，這代表更高的費用與維運負擔，而且回應速度現在取決於伺服器。

常見用途：商品頁與社群動態牆。範例：一個既要出現在搜尋結果裡、又要顯示當下庫存的商品頁。伺服器在請求抵達時去查庫存，再把完整的 HTML 送回來。

## Hydration

SSG 和 SSR 送來的 HTML 只是純靜態的標記：畫面看得到內容，但點什麼都還不會有反應。要讓頁面開始有互動，JavaScript 必須接手，這個接手的過程就叫做 **hydration**。

| 名詞 | 意思 | 發生在哪裡 |
| --- | --- | --- |
| Rendering（渲染） | 把元件（頁面上可重複使用的區塊，例如一顆按鈕）轉成 HTML 或可視畫面。這是統稱。 | 三個地方都有可能 |
| Pre-rendering（預先渲染） | 在使用者收到頁面之前就先把 HTML 產出來。SSG 和 SSR 都會做這件事。 | Build time 或伺服器 |
| Hydration | HTML 已經畫在螢幕上之後，JavaScript 下載進來、接上這份 HTML、綁定事件並建立 state，讓頁面能開始回應操作。 | 瀏覽器 |

所以 SSG 和 SSR 會先 pre-render 出 HTML，再靠 hydration 讓這份 HTML 變得能互動。CSR 沒有 pre-render，自然也就沒有東西需要 hydrate。

![預先渲染與 CSR 在每個階段的畫面狀態比較](diagram:hydration-steps)

在上面那一列（SSG 或 SSR），HTML 會先送達，所以內容很快就能看到，但按鈕在 JavaScript 接手之前都不會有作用。CSR 那一列沒有 hydration：HTML 是空的，由 JavaScript 從零開始把畫面建出來。

具體來說，送來的 HTML 裡已經有一顆按鈕，但這顆按鈕身上沒有 click handler。到了瀏覽器之後，React 會再執行一次你的元件（因為先前已經執行過一次來產出 HTML），把它們跟頁面上既有的 HTML 對起來，把 click handler 掛上去，而不是把原本的 HTML 丟掉重畫。代價是 JavaScript 還是得先下載完、跑完，畫面才會開始回應。React 用兩種方式減輕這個負擔：Selective hydration 會一塊一塊讓頁面變得可互動，並且優先處理使用者先點到的那一塊；Server Components 則只在伺服器上執行，它們的程式碼根本不會送到瀏覽器，也就完全不需要 hydrate。

Hydration 也要求瀏覽器第一次渲染的結果必須與伺服器產出的 HTML 完全一致。如果在初始渲染期間讀取瀏覽器專屬 API（例如 `window`）或非決定性的值（例如 `Date.now()` 或 `Math.random()`），就會發生 **hydration mismatch**，迫使框架發出警告，甚至丟棄並重新渲染該區塊。

## 渲染模式可以混用，也能融合

同一個網站裡，不同頁面可以用不同的模式：首頁用 SSG、商品頁用 SSR、管理後台用 CSR。現代框架還會進一步融合這三種基礎模式，避免非黑即白的取捨：

- **ISR 與隨需重新驗證（on-demand revalidation）**：像 SSG 一樣提供預先渲染的 HTML，再依排程或在 CMS webhook 觸發時於背景重新產生單一頁面——不必重建整個網站就能保持內容最新。
- **Streaming SSR（`<Suspense>`）**：伺服器不必等到最慢的資料庫查詢完成才送出第一個位元組，而是先即時串流頁面外殼，待各個查詢完成後再把 `<Suspense>` 區塊依序補上。
- **Partial Prerendering（PPR）、Next.js 16 `use cache` 與 Islands**：即使在*同一個*頁面裡，靜態與動態也能共存——透過 PPR 或 Next.js 16 的 `use cache` 指令先立即送出靜態外殼並串流補入動態區塊，或是像 Astro 的 Islands 架構一樣，以靜態 HTML 為主，只針對獨立的互動元件依需求進行 hydration。

## 渲染模式和後端是兩件分開的事

渲染模式回答的是「HTML 從哪裡來」。它並沒有回答資料存在哪裡、權限由誰把關，這兩件事是可以各自獨立選擇的。

用 CSR 或 SSG 時，瀏覽器是從 CDN 拿頁面檔案；如果頁面需要每位使用者專屬的資料，JavaScript 再去呼叫後端 API，由後端讀資料庫並回傳 JSON。

![CSR 與 SSG 的請求流程：靜態檔案來自 CDN，資料來自 API](diagram:csr-ssg-request-flow)

用 SSR 時，則是後端自己把完整的 HTML 產出來，順手在過程中把資料庫讀完，而 JavaScript 和 CSS 依然是從 CDN 來。

![SSR 的請求流程：後端直接回傳完整的 HTML](diagram:ssr-request-flow)

所以「SSR」只是擁有後端的其中一種做法，不是唯一的一種。幾種做法之間怎麼挑，請見[全端框架，還是獨立的後端](/blog/full-stack-or-separate-backend)。

> [!PRINCIPLE] 核心原則
> 選擇渲染模式，就是在選頁面的 HTML 要在哪個時間點產生：build time、請求進來時，還是在瀏覽器裡。
