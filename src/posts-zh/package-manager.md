---
title: "套件管理工具：npm、Yarn 與 pnpm"
---

**你會學到：** 套件是怎麼落到磁碟上的、lockfile 的作用，以及三個工具逐漸趨同的安全預設值。

npm、Yarn 和 pnpm 做的事都一樣：讀取 `package.json`、下載相依套件、寫入 lockfile。差別在於這些相依套件怎麼放進你的專案裡。

![node_modules layouts: npm versus pnpm](diagram:node-modules-layouts)

左邊每個專案都有一份完整的 `node_modules`。右邊的 pnpm 只在全域 store 留一份，各個專案用連結指過去。

## 三者都會做的事

讀取 `package.json`、下載相依套件、放進 `node_modules`、寫出 lockfile，然後執行 script。Lockfile 會記下每個套件的確切版本，讓每台機器、每一次安裝都得到相同的結果。

## 差別在於：`node_modules` 長什麼樣子

| | npm | Yarn Classic (v1) | Yarn Berry (v2 至 v4) | pnpm |
| --- | --- | --- | --- | --- |
| 隨 Node 附帶 | 是 | 否 | 否 | 否 |
| 相依套件怎麼存放 | 扁平的 `node_modules`，每個專案各一份 | 同 npm | 預設使用 PnP（沒有 `node_modules`），可切回傳統模式 | 全域 store 加上連結 |
| Lockfile | `package-lock.json` | `yarn.lock` | `yarn.lock` | `pnpm-lock.yaml` |
| CI 用的嚴格安裝 | `npm ci` | `yarn install --frozen-lockfile` | `yarn install --immutable` | `pnpm install --frozen-lockfile` |
| Phantom dependencies | 會出現 | 會出現 | PnP 模式下不會 | 預設不會 |

## Phantom dependencies

你的程式碼 import 了一個沒寫在 `package.json` 裡的套件，卻剛好能動，只是因為別的套件相依它，而且它被 hoist（提升）到了頂層。npm 會默默讓它通過；pnpm 預設會直接報錯，讓你提早發現問題。

```ts
// package.json 只宣告了 express，沒有宣告 qs
import qs from 'qs'   // 在 npm 下剛好能動；在 pnpm 下：Cannot find module
```

## 安全預設值已經趨於一致

npm 12 預設不會執行相依套件的 lifecycle script，並封鎖來自 Git 與遠端 URL 的相依套件。pnpm 從 v10 開始、Yarn 從 4.14 開始也都採取相同做法。確實需要執行 script 的套件，可以用 `npm approve-scripts --allow-scripts-pending` 核准。pnpm 另外提供 `minimumReleaseAge`，可以延後採用剛發佈不久的新版本。

## 實務建議

- 一個專案只用一種工具，並把 lockfile commit 進版控。三者的 lockfile 並不互通。
- 在 CI 裡使用嚴格安裝，這樣相依套件和 lockfile 不一致時會直接失敗，而不是默默更新。
- 用 `package.json` 裡的 `packageManager` 欄位鎖定版本。Yarn 和 pnpm 通常搭配 Corepack 使用。從 Node.js 25 開始，Corepack 不再隨 Node 附帶，必須另外用 `npm install -g corepack` 安裝。
- npm 不用額外設定就能用。pnpm 嚴格、省磁碟空間，對 monorepo 的支援也很好。Yarn Berry 的 PnP 沒有 `node_modules`，可能會跟假設這個資料夾存在的工具衝突。

> [!PRINCIPLE] 核心原則
> 差別在於 `node_modules` 的結構。每個專案選一種工具，並在 CI 裡使用嚴格安裝。
