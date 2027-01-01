---
title: "當你的後端變成用戶端：在 URL 抓取器中防範 SSRF"
---

**你會學到：** 為什麼單純檢查網址字串一定擋不住 SSRF、DNS rebinding、HTTP `302` 重導向與 IPv4-mapped IPv6 如何繞過基本過濾、如何用連線階段的 IP 驗證寫出安全的對外 fetcher，以及哪些基礎設施防線與 CI 測試能補齊最後的缺口。

每當你的後端接受使用者提供的網址——例如發送 webhook、產生連結預覽或匯入遠端頭像——你的伺服器就會在內網裡扮演一個 HTTP 用戶端。這讓原本普通的功能成為 **SSRF（Server-Side Request Forgery，伺服器端請求偽造）** 的入口（見 [SaaS 威脅地圖](/blog/where-attacks-happen)）。

關於對外呼叫的一般可靠性設計（timeout、retry、circuit breaker），請見[你的後端也是用戶端](/blog/backend-as-a-client)。這篇專注在安全邊界：防止外部使用者把你的伺服器導向不該碰的內部目標。

## 攻擊者想打什麼目標

從公開網際網路來看，你的內部服務藏在防火牆與 **VPC（Virtual Private Cloud，虛擬私有雲）** 後面。但從應用程式伺服器內部看出去，這些目標往往只差一個不需驗證的 HTTP 請求：

- **雲端中繼資料服務（IMDS，Instance Metadata Service）：** AWS 的 `http://169.254.169.254/latest/meta-data/iam/security-credentials/`（以及 GCP、Azure 對應的 link-local 端點）可能直接吐出掛在虛擬機或容器上的臨時 **IAM（Identity and Access Management，身分與存取管理）** 憑證。
- **內部資料庫與快取：** `http://127.0.0.1:6379`（Redis）、`http://10.0.1.24:9200`（Elasticsearch），或只靠網路隔離保護、未要求每次請求驗證的內部管理 API。
- **內網偵察（Blind SSRF）：** 就算你的伺服器沒有把回應內容原封不動回傳給使用者，攻擊者也能從回應時間差（`ECONNREFUSED` 2 毫秒 vs timeout 5 秒）掃描出私網裡開了哪些 port。

## 輕鬆擊敗字串檢查的四種繞過手法

最常見的第一版防禦，是在呼叫 `fetch()` 前用字串檢查擋掉 `"localhost"`、`"127.0.0.1"` 或 `"http://10."`。依據 OWASP SSRF Prevention 指南，這種黑名單會在四種經典手法下立刻破功：

1. **替代 IP 寫法與 IPv4-mapped IPv6：**
   作業系統解析器支援十進位、十六進位與簡寫 IP。`http://2130706433/`、`http://0x7f000001/`、`http://127.1/` 全都會連到 `127.0.0.1`。在雙堆疊主機上，**IPv4-mapped IPv6** 如 `http://[::ffff:127.0.0.1]/` 或 `http://[::ffff:169.254.169.254]/` 更會直接繞過只檢查 IPv4 的規則。
2. **HTTP `302` 重導向陷阱：**
   攻擊者送出 `https://attacker.example/logo.png`，解析到公開 IP、順利通過你的檢查；但伺服器抓過去時，對方回傳 `302 Found` 與 `Location: http://169.254.169.254/latest/meta-data/`。因為 `fetch()` 預設是 `redirect: 'follow'`，HTTP 用戶端會乖乖跟著跳進雲端 metadata，完全不重跑你的驗證。
3. **DNS rebinding（檢查與使用時間差，TOCTOU）：**
   攻擊者控制 `rebind.attacker.example` 的 **DNS（Domain Name System，網域名稱系統）**，把 TTL（Time-to-Live）設成 0 秒。第一次查詢（你的驗證步驟）回傳公開 IP `93.184.216.34`；幾毫秒後 `fetch()` 開 TCP 連線再查一次 DNS，對方立刻改回 `127.0.0.1` 或 `169.254.169.254`。
4. **協定與解析器落差：**
   沒限制 URL scheme 時，攻擊者可用 `file:///etc/passwd` 讀本機檔案，或用 `gopher://127.0.0.1:6379/_FLUSHALL` 對 Redis 塞入原始協定指令。就算限制了 HTTP，`https://allowed.example@127.0.0.1/` 這種 userinfo 語法也能騙過手寫 regex，讓實際連線落到 `127.0.0.1`。

## 打造安全的 `publicFetch`（壞寫法 vs 正確寫法）

先看常見的脆弱寫法：

```ts
// 壞例子：字串黑名單 + 分開的 DNS 查詢 + 自動跟隨 redirect
export async function unsafeFetch(rawUrl: string): Promise<Response> {
  if (rawUrl.includes('localhost') || rawUrl.includes('127.0.0.1')) {
    throw new Error('Blocked');
  }
  // 會被 0x7f000001、::ffff:127.0.0.1、302 redirect 與 DNS rebinding 繞過
  return fetch(rawUrl);
}
```

要在 Node.js 一次封死這四種繞過，必須用 `new URL()` 驗證協定、**在 socket 連線的 `lookup` hook 裡檢查解析出來的 IP**（只做一次 DNS 解析，且原本的 **TLS（Transport Layer Security）** 憑證驗證與 **SNI（Server Name Indication）** 仍能正常比對原主機名稱）、手動處理重導向，並嚴格限制時間與回應大小：

```ts
import dns from 'node:dns';
import net from 'node:net';
import { Agent, fetch as undiciFetch } from 'undici';

function isBlockedIp(rawIp: string): boolean {
  // 還原 IPv4-mapped IPv6（例如 ::ffff:127.0.0.1）
  const ip = rawIp.toLowerCase().startsWith('::ffff:') ? rawIp.slice(7) : rawIp.toLowerCase();

  if (net.isIPv4(ip)) {
    const [a, b] = ip.split('.').map(Number);
    return (
      a === 0 ||                            // 0.0.0.0/8
      a === 10 ||                           // 10.0.0.0/8（私網）
      (a === 100 && b >= 64 && b <= 127) || // 100.64.0.0/10（CGNAT）
      a === 127 ||                          // 127.0.0.0/8（loopback）
      (a === 169 && b === 254) ||           // 169.254.0.0/16（link-local / IMDS）
      (a === 172 && b >= 16 && b <= 31) ||  // 172.16.0.0/12（私網）
      (a === 192 && b === 168) ||           // 192.168.0.0/16（私網）
      a >= 224                              // multicast 與保留網段
    );
  }
  // IPv6 loopback (::1)、unspecified (::)、unique local (fc00::/7)、link-local (fe80::/10)
  return (
    ip === '::' ||
    ip === '::1' ||
    ip.startsWith('fc') ||
    ip.startsWith('fd') ||
    ip.startsWith('fe8') ||
    ip.startsWith('fe9') ||
    ip.startsWith('fea') ||
    ip.startsWith('feb')
  );
}

const safeAgent = new Agent({
  connect: {
    lookup(hostname, options, callback) {
      dns.lookup(hostname, { ...options, all: true }, (err, addresses) => {
        if (err) return callback(err, []);
        for (const entry of addresses) {
          if (isBlockedIp(entry.address)) {
            return callback(new Error(`SSRF blocked: ${entry.address}`), []);
          }
        }
        return callback(null, addresses);
      });
    },
  },
});

export async function publicFetch(rawUrl: string, maxRedirects = 5, maxBytes = 2 * 1024 * 1024) {
  let current = new URL(rawUrl);

  for (let hop = 0; hop <= maxRedirects; hop++) {
    if (current.protocol !== 'https:' && current.protocol !== 'http:') {
      throw new Error(`Unsupported protocol: ${current.protocol}`);
    }
    const res = await undiciFetch(current, {
      dispatcher: safeAgent,
      redirect: 'manual',
      signal: AbortSignal.timeout(8_000),
    });

    if (res.status >= 300 && res.status < 400) {
      const location = res.headers.get('location');
      if (!location) throw new Error('Redirect without Location header');
      current = new URL(location, current);
      continue;
    }

    // 串流限制回應大小，避免無限串流把記憶體撐爆（OOM，Out of Memory）
    const chunks: Uint8Array[] = [];
    let total = 0;
    for await (const chunk of res.body ?? []) {
      total += chunk.byteLength;
      if (total > maxBytes) throw new Error('Response exceeded max size');
      chunks.push(chunk);
    }
    return { status: res.status, headers: res.headers, body: Buffer.concat(chunks) };
  }
  throw new Error('Too many redirects');
}
```

正式環境建議改用經過驗證的 IP 解析套件（例如 `ipaddr.js`），完整涵蓋所有壓縮 IPv6 與 **CIDR（Classless Inter-Domain Routing）** 邊界情況（包含十六進位形式的 `::ffff:7f00:1`）。同時記得拒絕帶有帳密的 URL（`current.username || current.password`），也別把內部 cookie 或 `Authorization` header 轉送到外部網站。

## 維運權衡與基礎設施防線

應用層檢查只是[縱深防禦](/blog/defence-in-depth-three-stages)的其中一層。隨系統規模成長，請評估兩個架構取捨：

- **程式內建 safe fetcher vs 專用 egress proxy：** `publicFetch` 不需多維護元件，對小團隊最直接；但只要新增一個 Python 或 Go 服務忘了套用，缺口就又打開了。規模放大後，把所有使用者觸發的對外請求（webhook、連結預覽、PDF 轉檔）統一導向獨立 VPC 子網路裡的 **egress proxy**（如 Smokescreen 或 Squid），防火牆上徹底**不開任何通往資料庫、Redis 或內部管理 API 的路由**。
- **目標網域固定時，永遠用白名單：** 如果功能只需要呼叫少數合作夥伴 API（例如 Stripe 或 GitHub），直接做嚴格的 hostname 白名單，遠比開放任意公開網址安全。

再疊上兩層主機級防線：

1. **在雲端 VM 強制啟用 IMDSv2（Instance Metadata Service version 2）：** AWS IMDSv2 要求先送出帶自訂 header 的 `PUT /latest/api/token` 才能讀 metadata，直接擋掉單純的 `GET` SSRF；把 hop limit 設成 `1` 也能阻止容器跨網橋讀取主機 metadata。
2. **所有內部服務都要驗證：** 絕不把 `localhost` 或同在 VPC 內當成免驗證通行證。Redis、PostgreSQL 與內部管理 API 都要設密碼或雙向 TLS。

## CI 自動化驗證

在 **CI（Continuous Integration，持續整合）** 中針對 `publicFetch` 加上單元與整合測試，對接本機測試 HTTP 伺服器：

- 斷言 `127.0.0.1`、`[::1]`、`[::ffff:127.0.0.1]`、`169.254.169.254`、`0x7f000001`、`file:///etc/passwd` 與 `gopher://127.0.0.1:6379` 在建立 socket 前就被攔截。
- 啟動本機測試伺服器回傳 `302 Found` 指向 `http://127.0.0.1:9999/secret`，驗證 `publicFetch` 在重導向那一跳立刻中止。
- 串流吐出 5 MB 資料，斷言超過 2 MB 上限時乾淨中斷，不造成記憶體飆升。

> [!PRINCIPLE] 核心原則
> 在 socket 連線當下驗證解析後的真實 IP，不要在呼叫前只檢查網址字串。每一跳重導向都要重驗、限制逾時與回應大小，並用 IMDSv2 與對外網路隔離當成後盾，確保單一漏網之魚也偷不到雲端憑證。
