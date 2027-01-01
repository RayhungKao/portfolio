---
title: "同步 RPC、REST 與 gRPC 比較，以及 Schema 演進"
---

**你會學到：** 微服務之間什麼時候該用同步 Remote Procedure Call（RPC）、Representational State Transfer（REST）搭配 HTTP 與 JavaScript Object Notation（JSON）和 gRPC 搭配 HTTP/2 與 Protocol Buffers（Protobuf）的取捨、如何用 expand-and-contract 在不中斷既有呼叫端的情況下演進 schema，以及如何在 Continuous Integration（CI）攔截破壞性契約變更。

當一個微服務需要立刻拿到另一個服務的答案——例如扣款前先確認庫存，或建立 workspace 前先檢查租戶方案的額度——它會發出一次同步 Remote Procedure Call（RPC）。呼叫端送出請求、等待回應，在被呼叫端回覆或請求逾時之前，自己無法完成手邊的工作。

同步呼叫很容易理解，因為它看起來就像本機函式呼叫，但它把呼叫端的延遲與可用性直接綁死在被呼叫端身上。正如[分散式謬誤與 CAP/PACELC](/blog/distributed-fallacies-and-cap-pacelc)所說明的，每一次網路跳躍都可能停滯、掉封包或出現部分失敗。選對傳輸協定並嚴格把關 schema 相容性，才能避免同步呼叫邊界把一群獨立服務變成必須全部同時部署的分散式單體。

## REST/HTTP+JSON 與 gRPC/Protobuf/HTTP/2 的比較

大多數線上微服務會統一採用兩種同步傳輸方式之一：以 HTTP/1.1 或 HTTP/2 傳送 JSON payload 的 Representational State Transfer（REST），或是以 HTTP/2 傳送二進位 Protocol Buffers（Protobuf）payload 的 gRPC。

| 面向 | REST（HTTP + JSON） | gRPC（HTTP/2 + Protobuf） |
| --- | --- | --- |
| 契約定義 | 非強制；通常以 OpenAPI 文件描述 | 必須撰寫 `.proto` Interface Definition Language（IDL）檔 |
| 傳輸編碼 | 人類可讀的 UTF-8 文字（JSON） | 精簡的二進位 tag-length-value 格式 |
| 串流（Streaming） | 有限（Server-Sent Events 或分塊回應） | 原生支援 unary、server、client 與雙向串流 |
| 瀏覽器支援 | 所有瀏覽器與 `curl` 原生支援 | 需要 gRPC-Web 或轉碼 proxy |
| 程式碼產生 | 非強制（OpenAPI generator） | 內建強型別 client 與 server stub |
| 除錯與檢視 | log 與 proxy 封包中直接可讀純文字 | 需要 `grpcurl`、Postman 或 server reflection |
| 典型場景 | 公開 API、合作夥伴 webhook、面對瀏覽器的邊界 | 高吞吐內部東西向呼叫、多語言服務群 |

兩種協定沒有誰絕對比較快或比較安全。REST 擅長對外邊界，第三方開發者、瀏覽器與 webhook 接收端都需要通用工具與可讀 payload。gRPC 則擅長內部東西向路徑，當團隊同時維護 Go、TypeScript、Java 與 Python 服務，且需要自動產生的強型別 client、內建 deadline 傳遞，以及透過 HTTP/2 多工連線傳送更小的 payload 時，優勢特別明顯。

### 序列化成本與 HTTP/2 串流

JSON 會在每一則訊息裡重複傳送每個欄位名稱。一份包含 500 筆明細的訂單摘要，會把 `"unit_price_cents"` 與 `"quantity"` 重複傳 500 次，還逼迫收發雙方把 UTF-8 文字解析成數字與字串。Protobuf 用精簡的數字欄位編號（通常只有 1 個 byte）取代欄位名稱，並用變長 varint 編碼整數，能將 payload 縮小 50–80%，大幅減輕高吞吐服務的記憶體回收壓力。

HTTP/2 也讓 gRPC 原生支援四種 RPC 模式：

- **Unary：** 一次請求、一次回應（等同一般 HTTP 呼叫）。
- **Server streaming：** 一次請求、一連串回應（例如串流回傳搜尋分頁結果或即時報價，而不必輪詢）。
- **Client streaming：** 一連串請求、一次最終回應（例如分批上傳遙測資料或大型媒體中繼資料）。
- **Bidirectional streaming：** 在同一條長連線上雙向獨立串流。

> [!WARNING] HTTP/2 連線固定會讓 L4 負載平衡失效
> 由於 gRPC 會把大量 RPC 多工塞進同一條長壽的 Transmission Control Protocol（TCP）連線，Layer 4（L4）負載平衡器會把同一個 client 的所有請求都導向同一個後端 pod，即使你已經擴容也一樣。內部 gRPC 流量必須搭配 Layer 7（L7）負載平衡——透過 client 端負載平衡或 proxy——詳見[服務探索、負載平衡與健康探針](/blog/service-discovery-load-balancing-and-probes)。

## 為什麼直接修改 schema 會造成事故

在單體應用裡，把欄位改名或換型別只需要一個 pull request；編譯器會在同一個二進位檔裡同步更新所有呼叫端與被呼叫端。但在微服務裡，呼叫端與被呼叫端各自獨立部署，而且在滾動更新期間，同一個服務的兩個版本會同時在線上運作。

假設帳務服務直接原地修改了 Protobuf 回應：

```protobuf
// Bad: reuses field number 3 with an incompatible type and renames meaning
message Invoice {
  string invoice_id = 1;
  string currency = 2;
  // Previously: int64 amount_cents = 3;
  string amount_decimal = 3; // Breaks every caller still decoding tag 3 as varint
}
```

帳務服務上線後，尚未更新的結帳服務 pod 仍預期編號 `3` 是 varint 整數。在網路傳輸層上，Protobuf 不會送出欄位名稱，只會送出欄位編號與 wire type。舊版 client 要麼直接拋出解碼錯誤（讓每筆結帳回傳 HTTP 500），要麼在 wire type 剛好相同時（例如把同一個編號從 `int64 amount_cents` 改成 `int64 amount_micros`），靜悄悄地向客戶收取相差一萬倍的錯誤金額。

在 REST/JSON 裡也會發生完全相同的事故：如果伺服器把 `amount_cents` 改名為 `amount`，或把 `status` 從 `"paid"` 改成 `2`，卻沒在呼叫端遷移期間保留舊欄位，所有舊呼叫端就會立刻壞掉。

## Expand-and-contract 的 schema 演進

安全的 schema 演進需要同時具備**向後相容（backward compatibility）**（新版伺服器能讀懂舊版 client 的請求）與**向前相容（forward compatibility）**（舊版 client 能安全忽略新版伺服器回傳的未知欄位）。這兩項特性要靠分三階段部署的 **expand-and-contract** 模式來達成：

```text
Phase 1 (Expand)    Add new field alongside old field; server populates both, accepts either
Phase 2 (Migrate)   Deploy all callers to read/write the new field; verify zero old-field traffic
Phase 3 (Contract)  Stop writing old field; mark field number/name reserved so it is never reused
```

以下是上述帳務服務變更的安全 Protobuf 演進寫法：

```protobuf
// Fixed: additive field + reserved legacy tag after migration
message Invoice {
  string invoice_id = 1;
  string currency = 2;

  // Phase 1: keep tag 3 populated while callers migrate to tag 4
  int64 amount_cents = 3 [deprecated = true];
  Money amount = 4;
}

message Money {
  int64 units = 1;
  int32 nanos = 2;
  string currency_code = 3;
}
```

等監控指標確認已經沒有任何呼叫端在讀取 `amount_cents`，而且也過了回滾視窗之後，再移除編號 `3` 並用 `reserved` 永久鎖定：

```protobuf
message Invoice {
  reserved 3;
  reserved "amount_cents";

  string invoice_id = 1;
  string currency = 2;
  Money amount = 4;
}
```

`reserved` 宣告會讓 Protobuf 編譯器直接拒絕未來任何不小心重複使用編號 `3` 或名稱 `"amount_cents"` 的 pull request。

### OpenAPI 與 Protobuf 的安全增量變更規則

| 變更類型 | Protobuf 是否安全？ | OpenAPI（REST/JSON）是否安全？ |
| --- | --- | --- |
| 新增選填的請求或回應欄位 | 安全（使用未用過的新編號） | 安全（請求欄位不可設為 `required`） |
| 新增 enum 值 | 僅在呼叫端能安全處理未知 enum 值時安全 | 僅在呼叫端能安全處理未知字串時安全 |
| 欄位改名 | 二進位傳輸安全，但會破壞 JSON 對應與產生的程式碼 | 對所有 JSON 呼叫端皆具破壞性 |
| 更改欄位型別（`int64` → `string`） | 具破壞性 | 具破壞性 |
| 重複使用已刪除的欄位編號 | 具破壞性（破壞解碼） | 不適用（JSON 用欄位名；切勿以新語意重複使用舊名） |
| 把選填請求欄位改成必填 | 破壞舊版呼叫端 | 破壞舊版呼叫端 |

在兩種協定裡，有兩條容易被忽略的細部規則：

1. **寬容讀取端（Tolerant reader）。** 每個 JSON client 都應該忽略未知屬性，而不是用嚴格驗證直接報錯（在 client 端驗證器開啟 `additionalProperties: false`，會讓伺服器的每一次增量新增欄位都變成事故）。
2. **明確處理未知 enum。** 在 Protobuf 裡務必把 `<ENUM>_UNSPECIFIED = 0` 設為零值，並確保呼叫端的 `switch` 敘述都有安全的 default 分支，能妥善處理尚未編譯進來的未來 enum 值。

## 同步呼叫鏈的維運取捨

就算 schema 滴水不漏，同步 RPC 呼叫鏈仍會放大長尾延遲與失敗率。服務 A 呼叫 B、B 再呼叫 C，若每個服務可用性目標為 99.9%，整條鏈的可用性會降到 $0.999^3 \approx 99.7\%$——錯誤預算消耗變成三倍——而且 p99 延遲會在每一跳累加。

同步 RPC 只應保留給回覆使用者前真正需要的即時決策（身分驗證、權限檢查、庫存保留、刷卡授權）。不需卡住回應的副作用——寄送收據、更新分析投影、同步搜尋索引——應移到非同步通道（[非同步訊息、佇列、事件串流與 DLQ](/blog/async-messaging-queues-streams-and-dlq)），並替每條同步呼叫加上 deadline 與重試預算（[逾時、重試、Jitter 與重試風暴](/blog/timeouts-retries-jitter-and-retry-storms)）。

## 在 CI 中強制執行 schema 相容性把關

人工 code review 容易漏掉細微的 wire 破壞性變更，例如重編 Protobuf 編號或把 OpenAPI 欄位從選填改成必填。應在 Continuous Integration（CI）對每個 pull request 自動與 `main` 比對相容性。

Protobuf 專案使用 `buf breaking`：

```yaml
# buf.yaml
version: v2
breaking:
  use: [FILE]
```

```bash
buf lint
buf breaking --against "https://github.com/acme/contracts.git#branch=main"
```

使用 OpenAPI 的 REST API 則執行 `oasdiff`：

```bash
git show origin/main:api/openapi.yaml > /tmp/openapi-main.yaml
oasdiff breaking /tmp/openapi-main.yaml api/openapi.yaml --fail-on ERR
```

把靜態檢查搭配 consumer-driven contract testing（[以契約測試與容器測試微服務](/blog/testing-microservices-contracts-and-containers)），才能在部署前抓出欄位型別沒變、但金額四捨五入規則改了的語意變更。

> [!PRINCIPLE] 核心原則
> 把每一個同步 RPC schema 都當作長期對外承諾的契約來維護。對外通用邊界選 REST、高吞吐內部路徑選 gRPC，演進 schema 嚴格遵守 expand-and-contract，並交由自動化 CI 破壞性檢查把關，在變更進入線上前就攔下不相容的修改。
