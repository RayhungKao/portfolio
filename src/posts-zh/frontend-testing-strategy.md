---
title: "前端測試策略：單元測試、元件測試、MSW 與 Playwright E2E"
---

**你會學到：** 如何用 Vitest、Testing Library 與 Playwright 搭建現代前端測試金字塔、為什麼用無障礙角色（accessible roles）查詢元素比 CSS selector 與 snapshot 更可靠、如何用 Mock Service Worker（MSW）加上 Zod schema 防止假資料與 API 脫鉤，以及如何規劃快速且不浮動（flake-free）的 CI 測試流程。

大多數前端測試套件最後都會掉進兩種陷阱之一：要嘛塞滿脆弱的 snapshot 與過度 mock 的測試，正式環境的結帳流程都壞了測試還全綠；要嘛把每個邊界條件都寫成慢吞吞的 End-to-End（E2E）瀏覽器測試，搞到 Continuous Integration（CI）跑一次要 25 分鐘，工程師看到紅燈直接按「Re-run failed jobs」連 log 都懶得看。

真正能長期維護的測試策略，是把每一個斷言（assertion）放在**仍能提供真實信心的最低測試層級**。

## 現代前端測試金字塔

與其把所有測試混為一談，不如切分成三個職責明確的層級：

| 層級 | 常用工具 | 驗證對象 | 速度 | Mock 的邊界 |
| --- | --- | --- | --- | --- |
| **單元測試（Unit）** | Vitest | 純 TypeScript 函式：價格計算、日期格式、表單驗證器、狀態 reducer | 每支 < 5 毫秒 | 不需要（純輸入 → 輸出） |
| **元件測試（Component）** | Vitest + Testing Library + MSW | 互動式 UI 元件、表單驗證、loading/error/rollback 狀態、鍵盤行為 | 每支 20–100 毫秒 | 僅在網路邊界（MSW） |
| **端對端測試（E2E）** | Playwright | 接上真實伺服器與資料庫的關鍵跨頁流程（註冊、帳單、核心工作流） | 每條流程 2–10 秒 | 真實系統（僅 mock 第三方金流或寄信服務） |

留意中間那一層：在現代前端應用裡，**元件測試**扛起最主要的測試重量。它把真實元件算繪到模擬的 Document Object Model（DOM，例如 `jsdom` 或 `happy-dom`）裡，透過 `@testing-library/user-event` 模擬真實點擊與輸入，幾秒內就能跑完數百個情境——讓 Playwright 專心守住真正需要真實瀏覽器、真實路由與真實後端的少數高價值流程。

## 像使用者一樣查詢元素，而不是像編譯器

讓元件測試變得脆弱最快的方法，就是綁死 CSS class 名稱、內部元件狀態，或是使用者根本看不見的 `data-testid`。Testing Library 提倡用**無障礙角色（role）與標籤（label）**來找元素——這同時也順手驗證了你的[無障礙語意結構](/blog/accessibility-and-semantic-html)。

```tsx
// 不良示範：綁死內部 CSS class、DOM 巢狀結構與脆弱的 snapshot
it('submits the invite form', async () => {
  const { container } = render(<InviteForm />)
  const input = container.querySelector('.invite-box input[type="text"]')!
  fireEvent.change(input, { target: { value: 'alex@acme.test' } })
  fireEvent.click(container.querySelector('.btn-primary')!)

  expect(container).toMatchSnapshot()
})
```

```tsx
// 修正後：用使用者的操作方式互動，並驗證可觀察到的畫面結果
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

it('sends an invite and confirms the recipient email', async () => {
  const user = userEvent.setup()
  render(<InviteForm />)

  await user.type(screen.getByLabelText(/teammate email/i), 'alex@acme.test')
  await user.click(screen.getByRole('button', { name: /send invite/i }))

  expect(await screen.findByRole('status')).toHaveTextContent(/invite sent to alex@acme.test/i)
})
```

**為什麼 snapshot 測試很難長久維持：** 只要有人微調了一個 Tailwind padding class 或多包一層 `<div>`，`toMatchSnapshot()` 就會失敗，久而久之工程師養成習慣直接跑 `vitest -u` 更新快照，根本不看 diff。同時，snapshot 完全無法證明送出按鈕是否真的可按、失敗時是否出現錯誤橫幅。Snapshot 只適合用在小而確定的序列化輸出（例如產生的設定檔字串），不該拿來照整棵元件樹。

## 用 MSW + Zod 乾淨地 Mock 網路邊界

測試會擷取資料的元件時（詳見[狀態管理與資料擷取](/blog/state-management-and-data-fetching)），盡量不要直接替換 `global.fetch` 或把自己的 `apiClient.ts` 模組整個 mock 掉。Mock 內部模組會跳過序列化、HTTP header、狀態碼判斷與 URL 組合——導致 `JSON.stringify` 壞掉或路徑拼錯時測試照樣通過，上線才爆炸。

**Mock Service Worker（MSW）** 是在網路層攔截往外的 HTTP 請求（在 Vitest 裡透過 Node 請求攔截器，在瀏覽器裡則透過 Service Worker）。你的應用程式會照常執行真實的 `fetch`、真實的 TanStack Query hook 與真實的錯誤處理流程。

任何 mock 最大的風險都是**契約漂移（contract drift）**：後端把 `teamName` 改名成 `workspaceName`，但你的 MSW handler 還回傳 `teamName`，於是前端測試全綠、正式環境直接壞掉。解法是在 API 層與 MSW handler 之間共用 **Zod** schema，並在每個 mock 裡呼叫 `.parse()`：

```ts
// shared/api-schemas.ts
import { z } from 'zod'

export const ProjectSchema = z.object({
  id: z.string().uuid(),
  workspaceName: z.string().min(1),
  status: z.enum(['active', 'archived']),
})

export type Project = z.infer<typeof ProjectSchema>
```

```ts
// test/msw/handlers.ts
import { http, HttpResponse } from 'msw'
import { ProjectSchema } from '../../shared/api-schemas'

export const handlers = [
  http.get('/api/projects', () => {
    const payload = ProjectSchema.array().parse([
      { id: '550e8400-e29b-41d4-a716-446655440000', workspaceName: 'Core', status: 'active' },
    ])
    return HttpResponse.json(payload)
  }),
]
```

只要 `ProjectSchema` 裡的 API 契約一改，`ProjectSchema.array().parse(...)` 就會立刻讓測試失敗，逼著你把 mock 和元件一起更新。

## 讓 Playwright E2E 保持快速且不浮動

Playwright 擅長驗證 `jsdom` 模擬不出來的東西：真實 CSS 排版、跨頁導覽、cookie、登入導轉、檔案上傳與伺服器端算繪。團隊常犯的錯是寫了 80 支 Playwright 腳本去測每一條表單驗證文字與空狀態，把 CI 拖成又慢又常莫名失敗的瓶頸。

把 E2E 收斂在 **5 到 15 條關鍵使用者流程**，並守住三條防浮動（anti-flake）守則：

1. **絕對不要寫 `waitForTimeout(2000)`。** 寫死的等待時間不是浪費時間，就是在 CI CPU 忙的時候超時失敗。改用 Playwright 內建自動等待的 locator（`await expect(page.getByRole('heading', { name: 'Billing' })).toBeVisible()`）。
2. **每個測試隔離自己的測試資料。** 不要假設前一支測試已經建好某筆資料，也不要讓併行（parallel）的 worker 共用同一個會被修改的帳號。每支測試開始前透過 API helper 建立全新的 tenant 或使用者。
3. **同時斷言使用者可見的狀態與網路完成。** 觸發儲存操作時，同時等待預期的畫面確認與（必要時）寫入端點的 `page.waitForResponse`，避免測試在資料庫寫入完成前就搶先往下跑。

## 維運與測試成本的取捨

每一層測試都是在速度與信心之間做取捨：

- **`jsdom` / `happy-dom` 不是真實瀏覽器。** 它們不會計算真實 CSS 版面、`IntersectionObserver` 幾何位置或焦點外框。不要拿元件測試去證明固定頁首不會蓋住按鈕——那是 Playwright 的工作。
- **Playwright Browser Component Testing vs. Vitest。** 在真實無頭瀏覽器裡跑元件測試能抓出 CSS 與瀏覽器差異，但啟動比 Vitest + `jsdom` 慢。多數 SaaS 團隊用 Vitest 跑單元與元件測試、把 Playwright 留給全端 E2E 流程，能在速度與信心之間拿到最好的平衡。
- **覆蓋率數字是底線，不是目標。** 盲目追求 100% 行覆蓋率只會催生一堆測 getter 回傳值的無意義測試。真正該檢視的是：每個關鍵失敗路徑（登入過期、500 錯誤、空狀態、併發編輯）是不是都有一支「把實作故意弄壞時真的會紅燈」的測試。

## CI 執行策略

設計 CI 管線時，讓開發者先拿到最快的回饋，昂貴的瀏覽器測試只在必要時才啟動：

```yaml
# .github/workflows/ci.yml（節錄）
jobs:
  unit-and-component:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run typecheck && npm run lint
      - run: npx vitest run

  e2e:
    runs-on: ubuntu-latest
    needs: unit-and-component
    strategy:
      matrix:
        shard: [1, 2]
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test --shard=${{ matrix.shard }}/2
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-trace-${{ matrix.shard }}
          path: test-results/
```

有兩個細節能在 CI 裡省下大量除錯時間：**分片執行（sharding）**（`--shard=1/2`）讓 E2E 總耗時不會隨著流程增加而線性膨脹；**失敗時上傳 Playwright trace**（`trace: 'on-first-retry'`）則讓工程師能在本機重播完整的 DOM 快照、網路請求時間軸與主控台錯誤，不必靠猜想通靈無頭瀏覽器為什麼失敗。

> [!PRINCIPLE] 核心原則
> 把驗證放在能抓出真實 bug 的最低層級：純邏輯交給 Vitest，畫面互動與錯誤路徑交給 Testing Library 搭配有 schema 驗證的 MSW mock，只把最關鍵的端對端旅程留給 Playwright。
