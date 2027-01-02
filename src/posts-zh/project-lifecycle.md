---
title: "開發、建置、部署：一個專案的生命週期"
---

**你會學到：** 一個專案有哪四個階段、每個階段各自最佳化的目標，以及讓「在我電腦上明明可以動」變成 bug 回報的盲點。

從第一次安裝到正式上線，一個專案會依序經過四個階段。每個階段的目標不同，所以同一個工具在不同階段的表現也不一樣。

![專案生命週期的四個階段各自最佳化不同目標](diagram:project-lifecycle-stages)

前面幾篇文章提到的工具，剛好都落在這四個格子裡：安裝階段是套件管理工具、開發階段是 dev server、建置階段是 bundler 和編譯器、部署階段是託管平台與 CI。

## 安裝：取得相依套件

像 `npm install` 這樣的指令會讀取 `package.json`、下載相依套件並寫入 lockfile。在 CI 裡要用嚴格安裝，這樣只要 lockfile 跟 `package.json` 對不上就會直接失敗。請見[套件管理工具](/blog/package-manager)。

## 開發：馬上看到修改結果

Dev server 只會在瀏覽器請求原始碼檔案時依需求轉換（不過仍會先將 `node_modules` 中的相依套件從 CJS 預先打包為 ESM）；改動檔案時也只更新那個模組（HMR）。這個階段不做型別檢查，也不做全專案打包。請見[建置工具](/blog/build-tool)。

## 建置：產出最小、最快的檔案

Bundler 會針對整個專案一起處理：合併、tree-shaking、code splitting、壓縮，並加上 hash，最後把結果寫進 `dist/`。上線前要用 `vite preview` 檢查過，因為開發模式和建置結果載入模組的方式不一樣。請見[編譯器與打包工具](/blog/compiler-and-bundler)。

## 部署：把檔案放到使用者拿得到的地方

把 `dist/` 放上主機。靜態檔案放上靜態託管服務或 CDN；只要有程式碼需要在執行期跑，就放到提供 runtime 的環境。CI 通常會自動把這套流程跑完：checkout、安裝、lint、typecheck、[測試](/blog/frontend-testing-strategy)、建置、部署。下一篇[部署與環境設定](/blog/deployment-and-env-setup)會詳細說明。

## 常見的盲點

開發階段跑得很順，不代表建置會過；建置過了，也不代表部署沒問題。常見例子包括：dev server 從沒檢查過的型別錯誤、開發時載得到但打包後被移掉的模組、在 macOS/Windows 能動但在區分大小寫的 Linux CI 檔案系統會失敗的 import 路徑大小寫錯誤，或是 CI 上的 Node 版本跟你本機不同。因此 pipeline 裡一定要有 lint、型別檢查、自動化測試、production build 檢查，以及鎖定好的環境（Node 與套件管理工具的版本）。

> [!PRINCIPLE] 核心原則
> 同一個專案，四個階段，四種不同的目標。
