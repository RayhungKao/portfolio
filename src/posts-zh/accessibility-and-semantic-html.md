---
title: "無障礙設計與語意化 HTML：從預設就打造好用的介面"
---

**你會學到：** 為什麼無障礙設計（a11y）是核心工程品質而不是事後補救、為什麼語意化 HTML 勝過手寫 ARIA 屬性、`<div onClick>` 與彈窗焦點陷阱的具體修正、WCAG 2.2 AA 的鍵盤焦點、對比度與動態效果規範，以及 CI 裡的 `axe-core` 檢查能抓到什麼、又抓不到什麼。

無障礙設計（**a11y**，取自 `a` 與 `y` 之間 11 個字母的縮寫）常被誤解為只服務螢幕報讀器使用者的合規清單。但在實務上，良好的語意結構同樣讓習慣鍵盤操作的重度使用者效率倍增、讓介面在強光下的反光手機螢幕依然清晰可讀、讓 [Testing Library](/blog/frontend-testing-strategy) 元件測試更好寫，也同時符合美國身心障礙者法（ADA）與歐盟無障礙法案（EAA）等法規要求。

大多數無障礙缺陷根本不需要引入複雜套件來修；它們的根源，往往是團隊用 `<div>` 和 `<span>` 從零重造瀏覽器早就內建好的互動元件。

## 語意化 HTML 優先——以及 ARIA 第一定律

瀏覽器在原生 Hypertext Markup Language（HTML）元素裡，早已內建經過數十年驗證的鍵盤操作、焦點順序、表單送出與輔助科技語意：

| 互動需求 | 使用原生 HTML | 免費獲得的能力 |
| --- | --- | --- |
| 觸發動作 | `<button type="button">` | 可用 `Tab` 聚焦、`Enter` 與 `Space` 觸發、宣告為「按鈕」角色、支援 `disabled` |
| 跳轉到其他 URL | `<a href="/billing">` | 新分頁開啟（`Cmd/Ctrl+Click`）、複製連結、右鍵選單、瀏覽器歷史紀錄 |
| 頁面地標區域 | `<header>`、`<nav>`、`<main>`、`<footer>` | 螢幕報讀器可快速跳區，並支援「跳至主要內容」導覽 |
| 表單欄位名稱 | `<label htmlFor="email">` + `<input id="email">` | 點擊標籤即可聚焦輸入框；螢幕報讀器會唸出欄位名稱與錯誤說明 |
| 互動視窗（Modal） | `<dialog>` 搭配 `showModal()` | 原生頂層顯示、`Escape` 關閉、背景內容自動 inert，關閉後自動歸還焦點 |

**Accessible Rich Internet Applications（ARIA）** 屬性（`role`、`aria-expanded`、`aria-controls`、`aria-live`）存在的目的，是補齊原生 HTML 沒有對應元件的場景——例如可搜尋的下拉選單（combobox）、樹狀目錄或動態 toast 通知。

這正是 W3C **ARIA 第一定律**的核心精神：*只要原生 HTML 元素已經具備你需要的語意與行為，就優先用原生元素，不要拿通用標籤硬加 ARIA。* 寫錯的 ARIA 比完全不寫更糟，因為 ARIA 只會改變輔助科技**唸出來的角色**，完全不會幫你加上任何鍵盤行為。一個只加了 `role="button"` 卻沒寫 `tabIndex={0}` 與 `Enter`／`Space` 鍵盤監聽的 `<div>`，等於向螢幕報讀器使用者承諾「這是一顆按鈕」，按下卻毫無反應。

## 修正 `<div onClick>` 與彈窗焦點陷阱

在 React 專案裡，有兩個反模式佔了絕大多數的鍵盤操作阻礙。

第一個是用可點擊的 `<div>` 取代 `<button>`：

```tsx
// 不良示範：Tab 鍵移不過去、按 Enter/Space 無效、輔助科技看不見它是按鈕
<div className="icon-btn" onClick={handleArchive}>
  <TrashIcon />
</div>
```

```tsx
// 修正後：原生按鈕，並為純圖示按鈕補上可讀的無障礙名稱
<button type="button" className="icon-btn" onClick={handleArchive} aria-label="Archive project">
  <TrashIcon aria-hidden="true" />
</button>
```

留意兩個細節：`type="button"` 可以避免按鈕剛好位在 `<form>` 裡面時誤觸表單送出；`aria-hidden="true"` 則會把純裝飾用的 Scalable Vector Graphics（SVG）圖示藏起來，讓螢幕報讀器與自動化測試統一讀取 `aria-label`。

第二個是自製彈窗時沒有鎖住鍵盤焦點（focus trap），導致按 `Tab` 會跑到背景頁面，關閉後焦點也遺失：

```tsx
// 不良示範：遮罩只是普通 div，Tab 會穿透到背景，按 Escape 也關不掉
export function ConfirmModal({ open, onClose }: { open: boolean; onClose: () => void }) {
  if (!open) return null
  return (
    <div className="backdrop">
      <div className="modal">
        <h2>Delete API key?</h2>
        <button onClick={onClose}>Cancel</button>
      </div>
    </div>
  )
}
```

```tsx
// 修正後：原生 <dialog> 自動處理頂層焦點鎖定、Escape 關閉與焦點歸還
import { useEffect, useRef } from 'react'

export function ConfirmModal({ open, onClose }: { open: boolean; onClose: () => void }) {
  const dialogRef = useRef<HTMLDialogElement>(null)

  useEffect(() => {
    const dialog = dialogRef.current
    if (!dialog) return
    if (open && !dialog.open) dialog.showModal()
    if (!open && dialog.open) dialog.close()
  }, [open])

  return (
    <dialog ref={dialogRef} aria-labelledby="confirm-title" onClose={onClose}>
      <h2 id="confirm-title">Delete API key?</h2>
      <p>Active services using this key will immediately receive 401 errors.</p>
      <button type="button" onClick={onClose}>Cancel</button>
    </dialog>
  )
}
```

如果因為設計系統需要自訂 Portal 動畫而無法使用 `<dialog>`，建議直接採用 Radix UI、React Aria 或 Headless UI 這類持續維護的無障礙基礎元件，確保 `aria-modal="true"`、焦點鎖定、`Escape` 關閉以及關閉後把焦點還給觸發按鈕等細節一次到位。

## 鍵盤焦點、WCAG 2.2 AA 對比度與動態效果

除了語意正確，還需要搭配三項源自 **Web Content Accessibility Guidelines（WCAG）2.2 Level AA** 的視覺與互動預設值：

1. **絕對不要直接拿掉焦點外框卻不補上替代樣式。** 在 CSS 裡寫 `outline: none` 會讓鍵盤使用者完全迷失方向。改用 `:focus-visible`，滑鼠點擊時不會出現多餘外框，但用鍵盤按 `Tab` 時一定看得到清晰的高對比焦點框：

```css
button:focus-visible,
a:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

2. **符合 WCAG 2.2 AA 色彩對比標準。** 一般內文與背景的對比度至少要達到 **4.5:1**；大型文字（≥ 18 pt 或 ≥ 14 pt 粗體）與 User Interface（UI）元件（輸入框邊線、焦點框、圖示按鈕、圖表長條）至少要達到 **3:1**。現代 SaaS 介面最常踩到的雷，就是白底配淺灰提示字（例如 `#9ca3af` 配 `#ffffff` 對比度只有約 2.5:1）。
3. **尊重使用者的 `prefers-reduced-motion` 設定。** 對前庭功能敏感的使用者而言，視差捲動、大幅度彈跳彈窗或滑動轉場可能會引發不適。用媒體查詢把非必要動畫關掉：

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

## 維運與設計上的取捨

打造無障礙介面時，常會遇到幾個務實的取捨：

- **原生表單元素 vs. 自訂元件。** 原生 `<select>` 與 `<input type="date">` 零 bundle 成本，在手機與螢幕報讀器上也最穩健，但 CSS 客製空間有限。只有在產品確實需要可搜尋多選框或自訂彈出層時，才引入無障礙 headless 套件——不要自己手刻整套 ARIA 鍵盤矩陣。
- **嚴格的 WCAG AA 對比度 vs. 品牌色。** 許多柔和粉嫩的品牌主色配白字都過不了 4.5:1。不必因此放棄品牌識別，可以把亮色留給裝飾邊框或大型徽章，互動按鈕底色與文字連結則改用同色系較深一階的色票。
- **自動化卡關 vs. 導入節奏。** 在舊專案裡一口氣開啟全域 `axe-core` 嚴格檢查，可能會把不相關的 pull request 全部擋住。實務上建議先對新元件與關鍵流程要求零違規，再分階段清理舊頁面。

## CI 自動化檢查（`axe-core`）與自動化抓不到的盲點

在 Continuous Integration（CI）裡把 **`axe-core`** 接進 Vitest（`vitest-axe`）和 Playwright（`@axe-core/playwright`），大約能自動抓出 **30% 到 50%** 的無障礙問題——包含缺少 alt 文字、重複 ID、無效 ARIA 角色、未綁定標籤的輸入框與對比度不足：

```ts
// Playwright E2E 無障礙檢查
import AxeBuilder from '@axe-core/playwright'
import { expect, test } from '@playwright/test'

test('billing page has no WCAG 2.2 AA violations', async ({ page }) => {
  await page.goto('/billing')
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa'])
    .analyze()

  expect(results.violations).toEqual([])
})
```

但要記住：**`axe-core` 全綠不代表頁面真的無障礙。** 自動化工具無法判斷 `alt="image1.png"` 對使用者有沒有意義、無法判斷 `Tab` 焦點移動順序是否符合視覺閱讀動線、也無法驗證抽屜選單開關時焦點是否自然移入與歸還，或是動態 toast 在 VoiceOver 或 NVDA 上聽起來是否清楚。

每次上線新的互動元件前，花兩分鐘做一次人工檢查：把滑鼠放開，只靠 `Tab`、`Shift+Tab`、`Enter`、`Space` 與 `Escape` 走完整個流程，再用螢幕報讀器（macOS VoiceOver 或 Windows NVDA）實際聽過一遍。

> [!PRINCIPLE] 核心原則
> 從語意化 HTML 開始，讓瀏覽器原生處理鍵盤操作與輔助科技角色；只在原生元素不夠用時才加上 ARIA，在 CI 裡用 `axe-core` 把關，並用真實鍵盤親手走過每一個新的互動流程。
