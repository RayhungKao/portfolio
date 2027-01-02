---
title: "狀態管理與資料擷取：Server State 與 Client UI State 的邊界"
---

**你會學到：** 如何區分 server state 與 client UI state、為什麼把 API 回應塞進全域 store 會引發資料過期與 waterfall 問題、TanStack Query 與 URL 參數如何處理快取與導覽狀態、React 19 Server Components 與 Server Actions 如何與前端快取協作，以及如何在 CI 中測試 loading、error 與 rollback 路徑。

大多數前端狀態相關的 bug，都源自同一個分類錯誤：把從後端 Application Programming Interface（API）抓回來的資料，和「側邊欄有沒有展開」當成同一種狀態來管。兩者都暫存在瀏覽器記憶體裡，於是團隊把兩者一股腦塞進 React Context、Redux 或 Zustand；只要使用者多開分頁或遇到慢速網路，整個應用就開始出現難以追蹤的異常。

在寫下第一個 reducer 之前，先把 **server state** 和 **client User Interface（UI）state** 切開，就能消滅大部分複雜度。

## 兩種狀態，兩種不同的擁有者

依據誰掌握資料的真實來源（source of truth），前端狀態可以分成四類：

| 狀態類型 | 常見例子 | 真實來源 | 最適合的存放位置 |
| --- | --- | --- | --- |
| Server state | 帳單紀錄、團隊成員、專案清單 | 後端資料庫（遠端、非同步、共享） | 非同步快取（TanStack Query、SWR）或伺服器算繪 |
| URL state | 篩選條件、搜尋關鍵字、分頁、排序 | 瀏覽器網址列（`URLSearchParams`） | Router / URL query parameters |
| 區域 UI state | 輸入框草稿、下拉選單開合、hover | 單一元件實例 | `useState` / `useReducer` |
| 全域 client UI state | 佈景主題、側邊欄收合、toast 佇列 | 瀏覽器工作階段 / 前端記憶體 | React Context、Zustand 或 Jotai |

Server state 是遠端、非同步、多人共享且會過期的——分頁閒置時，同事或背景 worker 隨時可能改動紀錄，每次讀取都伴隨 pending、success、error 與 refetching 狀態。Client UI state 則是同步的、只屬於眼前分頁，永遠不會與遠端資料庫不同步。

## 為什麼把 API 回應塞進 Redux 或 Context 會出事

早期 Single-Page Application（SPA）常在 `useEffect` 裡呼叫 API，再把結果放進全域 store 或 Context provider：

```tsx
// 不良示範：在 React Context 裡手動 fetch，容易引發 waterfall、race condition 與過期資料
export function ProjectsProvider({ children }: { children: React.ReactNode }) {
  const [projects, setProjects] = useState<Project[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch('/api/projects')
      .then((res) => res.json())
      .then((data) => {
        setProjects(data)
        setLoading(false)
      })
  }, [])

  return (
    <ProjectsContext.Provider value={{ projects, loading, setProjects }}>
      {children}
    </ProjectsContext.Provider>
  )
}
```

在真實的 Software-as-a-Service（SaaS）後台裡，這種寫法會以四種方式壞掉：

1. **重複請求與 waterfall。** 三個小工具各自跑 `useEffect` 會發出三次相同請求；子元件等父元件 `loading` 結束才開始抓資料，會讓原本可併行的請求變成串行 waterfall。
2. **Race condition。** 搜尋框先打 `"ab"` 再打 `"abc"`，若 `"ab"` 較慢回應就會蓋掉 `"abc"`——除非每個 `useEffect` 都手動接上 `AbortController`。
3. **過期資料。** 在 `/settings` 改完專案名稱，`ProjectsContext` 仍是舊清單，除非每次寫入都手動修補所有受影響的 slice。
4. **大範圍 re-render。** 把頻繁變動的伺服器紀錄塞進 React Context，只要一個欄位更新，所有訂閱者都會重新算繪。

## 用 TanStack Query（或 SWR）管理 Server State

**TanStack Query** 與 **SWR**（Stale-While-Revalidate）是以明確 query key 為索引的非同步快取管理器，內建去重、快取、取消請求與快取失效機制：

```tsx
// 修正後：交給 TanStack Query 處理去重、快取、取消請求與快取失效
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'

export const projectKeys = {
  all: ['projects'] as const,
  list: (status: string) => ['projects', 'list', { status }] as const,
}

export function useProjects(status: string) {
  return useQuery({
    queryKey: projectKeys.list(status),
    queryFn: async ({ signal }) => {
      const res = await fetch(`/api/projects?status=${encodeURIComponent(status)}`, { signal })
      if (!res.ok) throw new Error(`Failed to load projects (${res.status})`)
      return res.json() as Promise<Project[]>
    },
    staleTime: 60_000, // 60 秒內視為新鮮，避免每次 mount 重複抓資料
    gcTime: 5 * 60_000, // 元件卸載後，閒置快取保留 5 分鐘才回收
  })
}
```

四個核心概念決定了正式環境的行為：

- **`staleTime` 與 `gcTime`：** `staleTime` 控制資料多久內算新鮮（預設 `0` 會在每次 mount 或視窗切回焦點時重新擷取）。`gcTime`（garbage collection time）控制最後一個訂閱者卸載後，*閒置的*快取項目還要在記憶體裡留多久。
- **請求去重（deduplication）：** 同一次 render 有三個元件呼叫 `useProjects('active')`，只會發出一次 `fetch` 並共用同一個 Promise。
- **結構化失效（invalidation）：** 寫入完成後呼叫 `queryClient.invalidateQueries({ queryKey: projectKeys.all })`，就能標記所有相符查詢過期並自動刷新使用中的畫面。
- **搭配 rollback 的樂觀更新：** 先立即更新快取提升體感、備份舊值，失敗時還原，並在 `onSettled` 重新同步伺服器權威狀態：

```tsx
export function useRenameProject(status: string) {
  const queryClient = useQueryClient()
  const key = projectKeys.list(status)

  return useMutation({
    mutationFn: async ({ id, name }: { id: string; name: string }) => {
      const res = await fetch(`/api/projects/${id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name }),
      })
      if (!res.ok) throw new Error(`Rename failed (${res.status})`)
      return res.json() as Promise<Project>
    },
    onMutate: async ({ id, name }) => {
      await queryClient.cancelQueries({ queryKey: key })
      const previous = queryClient.getQueryData<Project[]>(key)
      queryClient.setQueryData<Project[]>(key, (old = []) =>
        old.map((p) => (p.id === id ? { ...p, name } : p)),
      )
      return { previous }
    },
    onError: (_err, _vars, ctx) => {
      if (ctx?.previous) queryClient.setQueryData(key, ctx.previous)
    },
    onSettled: () => queryClient.invalidateQueries({ queryKey: key }),
  })
}
```

## 把 URL 當成狀態：別再把導覽條件藏在 `useState` 裡

使用者把帳單篩選成 `status=overdue&page=2` 後，把 Uniform Resource Locator（URL）貼到 Slack 給同事，同事點開應該看到什麼？如果條件放在 `useState` 或 Zustand，同事只會看到未篩選的第 1 頁，重整畫面會遺失位置，上一頁按鈕也會失效。

把畫面參數放進 `URLSearchParams`（透過 `useSearchParams` 或 `nuqs` 等帶型別輔助工具），就能免費獲得可分享連結、瀏覽器歷史與重整保留。凡是決定**畫面上顯示哪一塊資料**的狀態都該放進 URL；只有短暫互動狀態（未送出草稿、hover）才留在元件記憶體。

## React 19 Server Components、Server Actions 與前端快取

在 React 19 與 Next.js App Router（詳見[Server components 與 client components：誰跑在哪裡](/blog/server-and-client-components)）裡，**React Server Components（RSC）** 把初次資料擷取移到伺服器端，串流 Hypertext Markup Language（HTML）且不增加前端 bundle。**Server Actions**（`'use server'`）則讓寫入直接送回伺服器，並透過 `revalidatePath()` 或 `revalidateTag()` 刷新畫面。

| 使用情境 | 建議的邊界劃分 |
| --- | --- |
| 初次頁面載入、SEO 頁面、以讀取為主的儀表板 | RSC 初次擷取 + Server Actions 搭配 `revalidateTag` |
| 高頻前端篩選、無限捲動、輪詢、樂觀拖放排序 | Client Component 搭配 TanStack Query / SWR |
| 混合型：要快的首屏 HTML，又要豐富前端互動 | RSC 預先擷取，dehydrate 進 `HydrationBoundary` |

避免兩套真實來源互相打架：要嘛由 RSC hydrate 進前端快取、由單一快取接管 mount 後的畫面；要嘛全程交給 Server Actions 搭配 `router.refresh()`。

## 維運與體驗上的取捨

- **較長的 `staleTime`（例如 5 分鐘）** 能減少 API 流量並讓導覽瞬間完成，代價是重整前可能看到稍舊的數字。
- **`staleTime: 0` 搭配 `refetchOnWindowFocus: true`** 能保持多分頁最新，但大量使用者同時切回分頁時可能造成流量尖峰。
- **樂觀更新** 在慢速行動網路上體感極佳，但增加 rollback 複雜度——只適合成功率高的操作（勾選、排序），不可用於不可逆的扣款或權限異動。

## 在 CI 中驗證資料擷取狀態

資料擷取的 bug 常藏在非正常路徑：轉不停的 spinner、未接住的 500 錯誤與失敗的 rollback。Continuous Integration（CI）測試應透過 [Mock Service Worker（MSW）](/blog/frontend-testing-strategy) 穩定覆蓋 loading、error 與 rollback：

```tsx
it('rolls back optimistic rename when the server returns 500', async () => {
  server.use(
    http.get('/api/projects', () => HttpResponse.json([{ id: '1', name: 'Alpha' }])),
    http.patch('/api/projects/1', () => new HttpResponse(null, { status: 500 })),
  )

  renderWithQueryClient(<ProjectList />)
  expect(await screen.findByText('Alpha')).toBeInTheDocument()

  await userEvent.click(screen.getByRole('button', { name: /rename alpha/i }))
  await userEvent.type(screen.getByRole('textbox'), 'Beta{enter}')

  expect(await screen.findByText('Alpha')).toBeInTheDocument()
  expect(screen.getByRole('alert')).toHaveTextContent(/rename failed/i)
})
```

每個測試都要建立全新且設定 `retry: false` 的 `QueryClient`，讓失敗立刻浮現且不跨測試外洩快取。

> [!PRINCIPLE] 核心原則
> 挑工具之前先分清楚誰擁有資料：遠端紀錄交給 server-state 快取（或 React Server Components），可分享的檢視條件放進 URL，全域 client store 只留給真正屬於瀏覽器端的 UI 狀態。
