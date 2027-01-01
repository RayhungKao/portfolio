---
title: "機密管理：.env、git hooks、gitleaks 與無停機金鑰輪替"
---

**你會學到：** 為什麼補一個 commit 刪掉金鑰依然無法清除 git 歷史外洩、五條符合 OWASP 標準的機密存放與啟動驗證規則、如何用 OpenID Connect（OIDC）無金鑰部署淘汰靜態雲端金鑰、怎麼在本地 pre-commit 與持續整合（CI）兩道關卡串接 `gitleaks`，以及如何透過雙金鑰視窗完成零停機輪替。

只要一把真實的 API key、資料庫密碼或簽章密鑰進過 git 儲存庫，就必須假設它已經外洩——就算那是私有儲存庫也一樣（見 [SaaS 威脅地圖](/blog/where-attacks-happen)）。自動化爬蟲會在 push 後幾秒內掃過公開 GitHub commit；而私有儲存庫同樣會被 clone 到多位工程師筆電、CI runner、備份鏡像與 AI 輔助開發工具裡。

## 為什麼補一個 commit 刪掉機密根本沒用

許多人不小心把 `.env` 或雲端 token commit 上去後，第一個反應是把那行刪掉、再補一筆 `fix: remove secret` 推上去。這只清乾淨了最新的 `HEAD`，沒有清掉歷史紀錄。

```bash
# 壞例子：補一筆刪除 commit，外洩的金鑰依然完整留在 git 歷史裡
git rm .env
git commit -m "fix: remove accidentally committed .env"
git push

# 任何有讀取權限的人一行指令就能撈出外洩金鑰：
git log -p -S "sk_live_"
```

就算用 `git filter-repo` 或 BFG Repo-Cleaner 改寫歷史，也無法抹除已經離開你電腦的副本——包含 CI 快取、GitHub 上的 pull request ref、其他人的本機 clone，或早一步抓走的自動化掃描器。依據 **OWASP（Open Worldwide Application Security Project）** Secrets Management Cheat Sheet 的核心準則：從 git 刪掉字串只是清理環境，**立刻在供應商端輪替（rotate）並撤銷舊金鑰才是真正的修復**。

## 處理機密的五條基本規則

### 1. 只 commit `.env.example`，絕不 commit `.env`
把程式會讀取的每一個環境變數全部列在 `.env.example` 裡（值留空或填明顯的假值），並在 `.gitignore` 忽略所有 `.env*`（排除 `.env.example`）。同時在 CI 加一條單元測試，掃描設定檔載入程式：只要程式碼讀到任何沒寫進 `.env.example` 的變數就直接讓測試失敗。

### 2. 啟動時快速失敗（Fail fast），絕不使用預設密鑰
千萬不要在環境變數漏設時退回寫死的預設字串（例如 `process.env.JWT_SECRET ?? 'dev-secret'`）。請在服務啟動時用嚴格 schema 一次驗證所有環境變數：

```ts
// 壞例子：靜默 fallback 讓正式環境帶著公開可猜測的密鑰啟動
const jwtSecret = process.env.JWT_SECRET ?? 'local-dev-secret';
const bypassAuth = process.env.AUTH_BYPASS === 'true';

// 正確寫法：啟動即驗證並禁止正式環境開啟開發用捷徑
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  AUTH_BYPASS: z.enum(['true', 'false']).default('false'),
}).refine(
  (env) => !(env.NODE_ENV === 'production' && env.AUTH_BYPASS === 'true'),
  { message: 'AUTH_BYPASS must never be enabled in production' },
);

export const config = envSchema.parse(process.env);
```

這能在伺服器接下第一個請求之前，就先攔住漏填的變數、複製貼上多出來的引號、過短的金鑰，以及不小心在正式環境打開的測試開關。

### 3. 徹底隔離測試與正式環境
Staging（測試環境）與 production（正式環境）不應該共用任何一把憑證：不同的資料庫帳號與密碼、不同的物件儲存 bucket、不同的 OAuth client ID 與 secret、不同的 webhook 簽章密鑰，以及不同的分析工具 token。就算測試環境的金鑰外洩或容器遭入侵，也絕對碰不到正式環境的租戶（tenant）資料。

### 4. 別讓機密流進容器映像檔與系統日誌
絕對不要在 `Dockerfile` 裡用 `ENV` 或 `ARG` 寫入憑證——兩者都會留在容器映像檔層（image layer）裡，透過 `docker history` 或 `docker inspect` 就能一覽無遺。

```dockerfile
# 壞例子：金鑰被永久烤進容器映像檔的 layer 裡
ARG STRIPE_SECRET_KEY
ENV STRIPE_SECRET_KEY=$STRIPE_SECRET_KEY

# 正確寫法：只在執行期由部署平台或 secret manager 注入
# （Dockerfile 裡完全不出現機密的 ENV/ARG）
```

在執行期，也要設定結構化 logger 與錯誤追蹤工具，自動遮蔽（redact）敏感標頭（`Authorization`、`Cookie`、`x-api-key`、`x-origin-secret`）與原始請求 body，避免系統崩潰時的 dump 把活生生的憑證抄進第三方日誌平台。

### 5. 使用專用 Secret Manager 與 OIDC 無金鑰部署
正式環境的機密應存放在專用的機密管理服務——例如 **AWS Secrets Manager**、**Google Cloud Secret Manager**、**HashiCorp Vault** 或雲端 **KMS（Key Management Service，金鑰管理服務）**——並搭配稽核日誌與最小權限的 **RBAC（Role-Based Access Control，角色存取控制）**，確保每個微服務只能讀取自己所屬的金鑰。

更進一步的做法，是用 **OIDC（OpenID Connect）** 工作負載身分聯合，徹底消滅 CI 裡長期有效的靜態部署金鑰。不用再把 `AWS_SECRET_ACCESS_KEY` 或服務帳號 JSON 檔案存進 GitHub Actions secrets；改由 CI runner 向 GitHub 請求一張短效簽章的 OIDC token，直接向雲端供應商換取僅限特定儲存庫、分支與環境使用的臨時憑證。即使 token 外洩，幾分鐘後就會自動失效，而不是永久有效。

## 用 `gitleaks` 在兩道關卡提前攔截外洩

把像 `gitleaks` 這樣的機密掃描工具接在**兩道獨立關卡**（對應[縱深防禦](/blog/defence-in-depth-three-stages)）：

1. **本機 pre-commit hook（即時回饋）：** 在開發者筆電掃描 staged diff，在機密進入本機 git 歷史前就先擋下。
2. **CI pull request 與歷史掃描（強制把關）：** 每次開 PR 都在 CI 跑一次，就算有人跳過本機 hook（`git commit --no-verify`）或本機沒裝工具，也別想把金鑰合併進 `main`。

如果 `gitleaks` 攔到真正的憑證，**絕不要用 `--no-verify` 繞過**。請移除機密、commit 乾淨版本，並立刻輪替金鑰。如果攔到的是無害的測試假資料（例如單元測試裡的模擬 token 格式），請記錄在 `.gitleaksignore` 或加上行內 allowlist 註解，讓 reviewer 可以確認那不是真實憑證。

## 無停機輪替：雙金鑰（Expand-and-Contract）模式

在正式環境直接替換單一環境變數，經常會造成短暫服務中斷：在滾動部署（rolling deploy）期間，一半伺服器已經拿新金鑰、另一半（或外部 webhook 發送端）還在使用舊金鑰。

```ts
// 壞例子：只認單一金鑰，滾動部署期間正在傳輸的請求會立刻驗證失敗
function verifyWebhook(payload: string, sig: string): boolean {
  return timingSafeVerify(payload, sig, config.WEBHOOK_SECRET);
}

// 正確寫法：雙金鑰視窗（expand-and-contract）支援零停機輪替
function verifyWebhook(payload: string, sig: string): boolean {
  const activeKeys = [
    config.WEBHOOK_SECRET_CURRENT,
    config.WEBHOOK_SECRET_PREVIOUS,
  ].filter(Boolean);

  return activeKeys.some((key) => timingSafeVerify(payload, sig, key));
}
```

無論是例行輪替或緊急外洩補救，都照這四個步驟執行：

1. **建立並預置：** 在供應商端建立新金鑰，在 secret manager 把它設成 `CURRENT`，並把舊金鑰移到 `PREVIOUS`。
2. **滾動部署：** 部署讓所有運作中的實例同時接受新舊兩把金鑰（對外簽章的新請求則一律用 `CURRENT`）。
3. **撤銷並收斂：** 在供應商端撤銷舊金鑰，確認帶舊金鑰的請求確實失敗後，在下一次部署把 `PREVIOUS` 清掉。
4. **稽核存取日誌：** 檢查從外洩時間點到撤銷時間點之間的供應商與應用稽核日誌，確認沒有異常呼叫、新建立的 token 或資料匯出紀錄（見[事件回應與復原](/blog/incident-response-and-recovery)）。

## 實務取捨與 CI 自動化驗證

集中式 secret manager 會帶來一個真實的維運取捨：**延遲與可用性**。如果每收到一個 HTTP 請求就去呼叫 KMS 或 Secrets Manager，不只增加網路延遲，還會把雲端控制平面的短暫抖動直接變成你的服務中斷。正確做法是在服務啟動時載入，或在記憶體內搭配有限的 **TTL（Time-to-Live，存活時間）** 快取，遇到暫時性 API 錯誤時優雅降級使用最後一次成功的值。同樣地，本機開發維持以不受 git 追蹤的 `.env`（從 `.env.example` 複製）即可，不必強迫每位工程師跑單元測試前都得先在本機架一座 Vault 叢集。

把這些規則固定進 CI 自動檢查：
- 在 pre-commit hook 與每個 pull request workflow 都執行 `gitleaks`。
- 寫一條單元測試，驗證設定模組讀到的每個 key 都有列在 `.env.example`，且啟動驗證在 `NODE_ENV=production` 時會拒絕 `AUTH_BYPASS=true` 或過短的金鑰。
- 寫一條日誌單元測試，把模擬的 `Authorization: Bearer secret-token` 標頭送進 request logger，斷言序列化後的輸出包含 `[REDACTED]` 且絕不出現原始 token。

> [!PRINCIPLE] 核心原則
> 預防靠的是 `.env.example`、嚴格啟動驗證、OIDC 無金鑰部署與雙關卡 `gitleaks` 掃描；補救永遠是雙金鑰輪替與稽核供應商日誌——絕不是補一筆刪掉字串的 commit。
