---
title: "部署與環境設定：託管、CI 與環境變數"
---

**你會學到：** 靜態託管必備的三項設定、環境變數在 Vite 和 Next.js 裡的運作方式、CI pipeline 該包含哪些步驟，以及一份上線前檢查清單。

部署要回答的第一個問題是：你的產出就只是檔案，還是有程式碼必須在每次請求時執行？

![Where each kind of output is deployed](diagram:where-each-output-is-deployed)

CSR 和 SSG 的產出是檔案，靜態託管服務或 CDN 就能提供。SSR 則需要能執行程式碼的環境，這部分在[伺服器程式在哪裡執行](/blog/running-server-code)有詳細介紹。

## 靜態託管必備的三項設定

- **History fallback。** 像 `/blog/my-post` 這種網址，使用者重新整理頁面時，瀏覽器會直接向伺服器要這個路徑，但伺服器上根本沒有這個檔案。你必須設定「找不到檔案時，回傳 `index.html`」。Dev server 會自動幫你處理，所以這個問題通常要到上線後才會碰到。
- **Cache header。** `assets/*` 底下帶 hash 的檔案可以設成 immutable 長期快取。`index.html` 則不該快取，或只快取很短的時間，這樣使用者才拿得到指向新檔名的 HTML。
- **Base path。** 部署在子路徑下時（例如 `https://user.github.io/repo/`），要設定建置工具的 `base`，並讓 router 處理相同的前綴。

常見平台設定 fallback 的方式：

| 平台 | 做法 |
| --- | --- |
| Netlify | 在 `public/_redirects` 加一行 `/*  /index.html  200` |
| Vercel | 在 `vercel.json` 裡設定 `rewrites` |
| GitHub Pages | 不支援 rewrite；常見做法是在建置後把 `index.html` 複製一份成 `404.html` |

## 環境變數

```text
# .env
VITE_SITE_URL=https://example.com
```

```ts
const url = import.meta.env.VITE_SITE_URL
```

Vite 只會把 `VITE_` 開頭的變數暴露給前端程式碼，而且是在建置時直接代換進產出裡。這代表它們對使用者完全公開：它們是設定值，不是密鑰。真正的密鑰應該放在後端（請見[什麼時候需要後端](/blog/when-you-need-a-backend)）。也不要把 `.env.local` 這類本機覆蓋檔 commit 進版控。

從 Vite 換到 Next.js 時，命名規則不同：前端看得到的變數改用 `NEXT_PUBLIC_` 開頭，同樣會在建置時直接內嵌進程式碼。沒加這個前綴的變數只會留在 server 端，這也是為什麼 Next.js 可以在 server 端程式碼裡放密鑰，而 Vite 不行。

| | Vite | Next.js |
| --- | --- | --- |
| 前端程式碼看得到 | `VITE_` 前綴，用 `import.meta.env` 讀取 | `NEXT_PUBLIC_` 前綴，用 `process.env` 讀取 |
| 值何時固定 | 建置時 | 建置時（針對前端程式碼） |
| 密鑰 | 無法放進前端程式碼 | 不加前綴的 server 專用變數 |

## CI/CD pipeline

```text
checkout → setup Node → install (frozen lockfile) → typecheck → build → deploy
```

- **鎖定 Node 版本。** Vite 8 需要 Node.js 20.19+ 或 22.12+。
- **嚴格安裝：** `npm ci`、`pnpm install --frozen-lockfile` 或 `yarn install --immutable`。
- **型別檢查：** `tsc --noEmit`。如果你的 tsconfig 用了 project references，要改跑 `tsc -b`，否則在根目錄跑 `tsc --noEmit` 其實一個檔案都不會檢查。

## 什麼時候需要伺服器

SSR 每次收到請求都要執行程式碼，所以部署目標必須提供 runtime。這就是為什麼部署 SSR 框架比部署靜態檔案複雜，也是下一篇文章要談的主題。

## 上線前檢查清單

- [ ] Node 與套件管理工具的版本都已鎖定（`engines`、`packageManager`）
- [ ] CI 使用 frozen lockfile 安裝
- [ ] 型別檢查真的有檢查到檔案
- [ ] Production build 已用 `vite preview` 驗證過
- [ ] 平台已設定好 SPA fallback
- [ ] `base` 與 router 的 base path 一致
- [ ] 任何會進到前端的環境變數都不含密鑰

> [!PRINCIPLE] 核心原則
> 先確定產出是檔案還是程式碼，再決定要部署到哪裡。
