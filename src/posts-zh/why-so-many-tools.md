---
title: "為什麼工具這麼多：從 script 標籤到整個工具鏈"
---

**你會學到：** 為什麼模組、套件、compiler、bundler 和框架會一個接一個出現，以及怎麼把工具鏈看成一條環環相扣的鏈條，而不是一堆零散的名詞。

這串工具清單乍看之下很嚇人，但只要你看出來，其實每一個工具都是在解決專案長大之後冒出來的新問題，整件事就清楚了。

![由一連串問題串起的前端工具鏈](diagram:toolchain-chain)

這個順序是依照邏輯排的，不是嚴格的歷史順序。每一個工具，後面都會有專文介紹。

## 起點：script 標籤

在這些工具出現之前，要加 JavaScript 就是放一個 `<script>` 標籤。所有檔案共用同一個 **global scope**，所以某個檔案宣告的變數，其他檔案全部看得到。如果兩個檔案都宣告了 `user`，就會互相蓋掉；而且 `b.js` 要用 `a.js` 的東西，HTML 裡就一定得先把 `a.js` 排在前面。只有幾個小檔案時還管得住，一旦變成幾十個檔案，你根本分不清是哪個檔案改了什麼。下面的工具之所以出現，就是因為專案規模超出了這種做法的負荷。

## 1. ES modules

`import` 和 `export` 讓每個檔案都有自己獨立的 scope，你只匯出想給別人用的東西。範例：`import { formatDate } from "./date.js"` 只引入一個函式，完全不會碰到其他東西。

## 2. 套件管理工具（Package manager）

程式碼拆成模組之後，自然會想重複使用別人寫好的模組，而且要確保大家裝的版本一致。像 npm 這樣的套件管理工具會幫你下載它們，並把確切版本記在 lockfile 裡。請見[套件管理工具](/blog/package-manager)。

## 3. Compiler

瀏覽器看不懂 TypeScript 或 JSX，而且各家瀏覽器支援新語法的速度也不一樣。Compiler 負責把你寫的程式碼轉成瀏覽器看得懂的 JavaScript。範例：把 TSX 轉成一般的 JavaScript。請見[Compiler 與 Bundler](/blog/compiler-and-bundler)。

## 4. Bundler

即使在 HTTP/2 與 HTTP/3 下，載入幾百個未打包的 ES 模組仍會引發多層巢狀的網路請求瀑布（waterfall），因為瀏覽器得一層一層解析 import，同時還會送出沒用到的程式碼。Bundler 會事先解析模組相依圖，將它們合併成幾個最佳化過的檔案——藉此實現 tree-shaking、code splitting、壓縮（minification）以及用於快取的 content-hashed 檔名。請見[Compiler 與 Bundler](/blog/compiler-and-bundler)。

## 5. 框架（Framework）

就算前面這些全都有了，每個專案還是得決定網址怎麼對應到頁面、資料怎麼載入，以及畫面要在哪裡渲染。框架就是把這些慣例先訂好。請見[UI 函式庫與框架](/blog/ui-library-and-framework)與[路由](/blog/routing)。

## 這些工具通常會打包在一起

實務上你很少需要一個一個挑工具。像 Vite（底層為 Rolldown）、Turbopack，或較早期的 webpack 這類 build tool 裡面就包了 compiler 和 bundler；像 Next.js 這樣的框架裡面又包了 build tool。搞懂這條鏈條的好處是，哪天東西壞掉時，你會知道自己現在站在哪一層。

> [!PRINCIPLE] 核心原則
> 工具鏈是一連串隨著專案變大而浮現的問題，每一個問題都有一個對應的工具來解。後面的文章會一節一節講清楚。
