---
title: "Compiler 與 bundler：從 TSX 到瀏覽器能跑的檔案"
---

**你會學到：** 逐檔處理的 compiler 和看整個專案的 bundler 怎麼分工，以及哪些工作歸哪一層負責。

Compiler 一次只看一個檔案。Bundler 看的是整個專案。兩者接力合作，把你寫的程式碼變成瀏覽器能高效執行的檔案。

![Compiler 逐檔轉換，bundler 則針對整張相依圖作業](diagram:compiler-then-bundler)

Compiler 一次處理一個檔案，所以速度快，也能平行執行。Bundler 必須先看到完整的模組相依圖（module graph），才能合併和最佳化。

## Compiler：一次改寫一個檔案

瀏覽器只看得懂 JavaScript，但你寫的是 TypeScript 和 JSX。Compiler 會把每個檔案改寫成純 JavaScript。它改的是寫法，不是行為：

```tsx
// 輸入
type Props = { name: string }
export function Hello({ name }: Props) {
  return <h1>Hi, {name}</h1>
}
```

```js
// 輸出
import { jsxs as _jsxs } from "react/jsx-runtime";
export function Hello({ name }) {
  return _jsxs("h1", { children: ["Hi, ", name] });
}
```

它會拿掉型別、把 JSX 轉成函式呼叫、把新語法降級成目標瀏覽器看得懂的版本，並在開發模式下注入 React Refresh 需要的程式碼。它不做型別檢查，不合併檔案，也不會加 polyfill。

## Bundler：處理整張相依圖

1. **Module graph（模組相依圖）：** 從進入點（entry file）出發，順著每個 `import` 找出所有有用到的模組。
2. **Tree-shaking：** 移除完全沒有人用到的 export。
3. **Code splitting：** 遇到動態 `import()` 時，把那一段拆成獨立的 chunk，等到使用者進入需要它的頁面時才下載。
4. **Minify 與 hash：** 精簡程式碼，並在檔名裡加上 content hash。只要內容沒變，檔名就不會變，瀏覽器就能把這個檔案快取很久。

## 為什麼要分成兩層

Compiler 不需要知道其他檔案的內容，所以可以獨立最佳化、平行處理。Tree-shaking 和 code splitting 則需要知道誰用到了哪個模組，這只有看到整張相依圖的 bundler 做得到。

## React 的 code splitting 跟 bundler 有什麼關係

React 的 `lazy` 和 `Suspense` 並不是用來取代 bundler 的，它們是 bundler 在前端的介面：

```tsx
const Resume = lazy(() => import('./Resume'))   // 在這裡標記切分點
```

分工是這樣的：`import()` 是 JavaScript 語法，意思是「之後再載入這個模組」。Bundler 看到它之後，才會把 `Resume` 和它獨享的相依模組拆成另一個獨立的 chunk。React 的 `lazy` 和 `Suspense` 則負責決定載入期間畫面上要顯示什麼。你負責標記切分點，bundler 負責拆檔，React 負責處理等待畫面。

另外三件事 React 也一樣不會做：

| Bundler 的四項工作 | React 自己做得到嗎？ |
| --- | --- |
| Module graph | 做不到：解析 `import` 是 bundler 的工作 |
| Tree-shaking | 做不到：由 bundler 分析，而且前提是你寫的是 ES modules |
| Code splitting | 做一半：React 的 `lazy` 標記切分點，實際拆檔的是 bundler |
| Minify 與 hash | 做不到：由 bundler 的 minifier 和輸出設定負責 |

Next.js 這類 framework 會自動依路由做 code splitting，所以不用自己手寫 `lazy`。

## 常見工具

| 層次 | 工具 |
| --- | --- |
| Compiler | Babel（JavaScript，外掛最多、速度最慢）、esbuild（Go）、SWC（Rust，Next.js 使用）、Oxc（Rust，Vite 8 使用） |
| Bundler | webpack、Rollup、esbuild、Rolldown（Vite 8 使用）、Turbopack（Next.js 使用） |

esbuild 兩件事都做，所以兩列都有它。

## 兩個要知道的限制

- 因為檔案是逐一轉換的，需要跨檔案資訊的 TypeScript 語法（例如跨檔案使用 `const enum`）會出錯。在 `tsconfig.json` 裡打開 `isolatedModules`、`verbatimModuleSyntax` 與 `erasableSyntaxOnly`，就能讓 TypeScript 提早抓出跨檔案或無法直接抹除的語法。
- Tree-shaking 依賴靜態的 `import` 和 `export`。Bundler 預設會假設模組在載入時可能有副作用（side effects）而予以保留；套件可以在 `package.json` 設定 `"sideEffects": false` 來主動*退出*這個假設——或改用陣列例如 `["*.css"]`，避免只為副作用引入的 CSS 被誤刪。

> [!PRINCIPLE] 核心原則
> Compiler 改寫單一檔案；bundler 重組整個專案。
