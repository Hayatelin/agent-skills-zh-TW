---
name: observability-and-instrumentation
description: 為程式碼加上儀器化，讓正式環境的行為可見、可診斷。Use when adding logging, metrics, tracing, or alerting. Use when shipping any feature that runs in production and you need evidence it works. Use when production issues are reported but you can't tell what happened from the available data.
---

# 可觀測性與儀器化

## 概觀

無法觀測的程式碼，就是無法維運的程式碼。可觀測性（observability）是從外部、透過程式碼發出的遙測資料（telemetry）回答「系統正在做什麼、為什麼」的能力。儀器化（instrumentation）不是上線後的附加品——它和功能一起寫，就像測試一樣。功能上線時沒帶遙測，第一個使用者回報的 bug 就會變成考古挖掘，而不是一句查詢。

## 使用時機

- 建置任何會跑在正式環境的功能
- 新增 service、endpoint、背景工作或外部整合
- 某次 production incident 花了太久才診斷出來（「我們看不出發生了什麼」）
- 建立或審查告警規則
- 審查一個新增了 I/O、重試、佇列或跨服務呼叫的 PR

**不適用於：**
- 診斷當下正在發生的故障——用 `debugging-and-error-recovery` skill（可觀測性是讓那個 skill 下次變快的東西）
- 對已量測到的緩慢做 profiling 與最佳化——用 `performance-optimization` skill
- 上線日的監控檢查清單與 rollback 觸發條件——見 `shipping-and-launch` skill；本 skill 涵蓋的是餵給它們的儀器化

## 流程

### 1. 儀器化之前，先定義什麼叫「正常運作」

沒有問題意識的遙測就是噪音。加任何儀器化之前，先寫下 2–4 個 on-call 工程師會對這個功能問的問題：

```
FEATURE: checkout payment retry
QUESTIONS ON-CALL WILL ASK:
1. 首次嘗試就成功 vs 重試後才成功的付款比例是多少？
2. 付款永久失敗時，原因是什麼？（provider 錯誤？逾時？驗證失敗？）
3. 付款 provider 是不是比平常慢？
→ 下面每個訊號都必須能幫忙回答其中一題。
```

如果你說不出這些問題，就還沒準備好做儀器化——你會什麼都記，卻什麼都學不到。

### 2. 為每個問題挑對訊號

| 訊號 | 回答的問題 | 成本輪廓 | 範例 |
|---|---|---|---|
| **結構化日誌** | 「這個特定案例發生了什麼？」 | 逐事件；隨流量成長 | 帶 provider 錯誤碼的 `payment_failed` |
| **Metric** | 「整體上多常發生／多快？」 | 每個 series 固定成本；查詢便宜 | provider 呼叫的 p99 延遲 |
| **Trace** | 「時間花在哪些服務上？」 | 逐請求；通常有取樣 | 一筆慢的 checkout，逐跳（hop）拆解 |

經驗法則：metrics 告訴你**有**問題，traces 告訴你問題在**哪**，logs 告訴你**為什麼**。

### 3. 結構化日誌

記事件，不要寫散文。每行日誌都是一個 JSON 物件，帶有穩定的事件名稱與機器可讀的欄位：

```typescript
// 壞例子：字串插值——無法查詢、格式不一致
logger.info(`Payment ${id} failed for user ${userId} after ${n} retries`);

// 好例子：穩定的事件名稱 + 結構化欄位
logger.warn({
  event: 'payment_failed',
  paymentId: id,
  provider: 'stripe',
  errorCode: err.code,
  attempt: n,
}, 'payment failed');
```

**日誌層級——用得一致：**

| 層級 | 意義 | on-call 動作 |
|---|---|---|
| `error` | 不變量被打破；可能需要有人處理 | 調查 |
| `warn` | 已劣化但有處理（重試成功、用了 fallback） | 觀察趨勢 |
| `info` | 重要的業務事件（下單、工作完成） | 無 |
| `debug` | 診斷細節 | 正式環境預設關閉 |

**Correlation ID 是強制的。** 在系統邊界產生（或接受）一個 request ID，附加到每一行日誌、每個 span、每次對外呼叫。沒有它，你無法從交錯的日誌中重建出單一請求：

```typescript
// Express：每個請求一個 child logger，ID 向下游傳遞
app.use((req, res, next) => {
  req.id = req.headers['x-request-id'] ?? crypto.randomUUID();
  req.log = logger.child({ requestId: req.id });
  res.setHeader('x-request-id', req.id);
  next();
});
```

**當多個進入點寫進同一份日誌時，要標明進入點。** Correlation ID 辨識的是某一次執行；它不會說明是哪條程式路徑啟動了這次執行。同一個工作由排程器、重播 endpoint 和手動 CLI 執行觸發時，會在同一個 sink 裡產生無法區分的日誌行，於是要判斷某一行的來源，只能退回排除法——交叉比對排程器的歷史紀錄、process table、部署日誌——而這套推論只在那些外部紀錄碰巧還在的時候才成立。在執行開始的地方就蓋上進入點，放在 correlation ID 旁邊，並用同樣的方式傳遞兩者：

```typescript
// 所有進入點共用一個 helper：這次執行專屬的 logger 同時帶著兩個欄位。
// 用 `entryPoint`，不用 `source`——ECS 把 `source.*` 保留給網路欄位。
export const runLog = (entryPoint: 'scheduler' | 'replay_endpoint' | 'cli', runId: string) =>
  logger.child({ entryPoint, requestId: runId });

// 排程器 tick           -> runLog('scheduler', crypto.randomUUID())
// POST /jobs/:id/replay -> runLog('replay_endpoint', req.id)
// CLI 呼叫              -> runLog('cli', process.env.RUN_ID ?? crypto.randomUUID())
```

兩個欄位都必須跨越與 correlation ID 相同的邊界——佇列 metadata、HTTP header——否則 worker 會自己重新推導進入點，也就是用猜的。只是和某個進入點相關的欄位是線索，不是歸因：任何能觸發這個工作的東西，都能產生一樣的欄位值。

**絕不記錄 secret、token、密碼或完整 PII。** 這是 `security-and-hardening` skill 的硬規則——遙測管線是經典的資料外洩路徑。用欄位 allowlist；不要整包 request body 都記。

### 4. Metrics

對請求驅動的服務，在每個 endpoint 與每個外部相依上儀器化 **RED**：**R**ate（每秒請求數）、**E**rrors（失敗率）、**D**uration（延遲直方圖，不是平均值）。對資源（佇列、pool、主機）則用 **USE**：**U**tilization（使用率）、**S**aturation（飽和度）、**E**rrors（錯誤）。

和 tracing 一樣，供應商中立的路線是 OpenTelemetry metrics API（與步驟 5 同一套 SDK 與 context）。下面的範例用 Prometheus 的 `prom-client`——這是一種常見的後端選擇，不是唯一；無論用哪套，RED/USE 與 cardinality 規則都一樣。

```typescript
import { Histogram } from 'prom-client';

const httpDuration = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status_class'],  // '2xx'，不是 '200'
  buckets: [0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});
```

**Cardinality 是這裡的失敗模式。** 每個獨特的標籤組合都是一條獨立的 time series。標籤必須來自小而固定的集合（route template、status class、provider 名稱）。絕不要拿 user ID、原始 URL、錯誤訊息這類沒有上界的值當標籤——那些屬於 logs 和 traces。

```
OK as label:    route="/api/tasks/:id"   status_class="5xx"   provider="stripe"
NEVER a label:  user_id, email, request_id, full URL, error message text
```

平均值永遠不要追，百分位數永遠要追：平均值會把那 1% 體驗極差的使用者藏起來。用直方圖，看 p50/p95/p99。

### 5. 分散式 tracing

用 OpenTelemetry——它是供應商中立的標準，auto-instrumentation 幾乎零程式碼就涵蓋 HTTP、gRPC 與常見的 DB client：

```typescript
// tracing.ts——必須在其他所有東西之前 import
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

const sdk = new NodeSDK({
  serviceName: 'checkout-service',
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

只在有意義的內部工作單位（例如 `applyDiscounts`、`chargeProvider`）加手動 span，並附上 on-call 會用來過濾的屬性。跨每一個非同步邊界傳遞 context——HTTP header、佇列訊息的 metadata——否則 trace 會在缺口處斷掉。預設用低取樣率的 head-based sampling；若後端支援 tail sampling，錯誤保留 100%。

### 6. 告警

對**使用者感受得到的症狀**告警，而不是對原因：

```
SYMPTOM (page-worthy):           CAUSE (dashboard, not a page):
error rate > 1% for 5 min        CPU at 85%
p99 latency > 2s                 one pod restarted
queue age > 10 min               disk at 70%
```

基於原因的告警會在沒事時亂響，卻漏掉你沒預測到的故障。基於症狀的告警恰好在使用者受害時響起，無論原因為何。

每建立一個告警都要遵守：

1. **必須可行動。** 如果回應是「不用理，它會自己好」，就刪掉這個告警。
2. **連結到 runbook**——就算只有三行：這代表什麼、第一個要跑的查詢、升級（escalation）路徑。
3. **閾值與持續時間**要有 SLO 或歷史資料背書，不是憑感覺。
4. 只用兩種嚴重度：**page**（影響使用者，立刻處理）與 **ticket**（劣化，本週處理）。第三層會變成噪音，訓練大家忽略一切。

#### 撰寫 Runbook

上面的規則 2 要求每個告警都連結到 runbook。Runbook 的工作是回答三個問題，而且不需要讀的人動腦：發生了什麼、先檢查什麼、如果那樣沒解決要找誰。存放在 `docs/runbooks/`，以告警名稱命名。

**最低可用的 runbook（三行）：**

```markdown
# Runbook: High Error Rate on /api/tasks
**Means:** DB 連線池很可能已耗盡，或是一次有問題的部署。
**First check:** `SELECT count(*) FROM pg_stat_activity WHERE backend_type = 'client backend';`
  — 若 count > pool 上限，見 Step 2。（換成你的資料庫的對應寫法。）
**Escalate to:** #db-oncall 或工程 on-call 輪值。
```

**何時該擴充到三行以上：** 只有在光靠第一項檢查不足以做決定時，才增加步驟。一份涵蓋三種最常見原因的五步驟 runbook，勝過一份涵蓋每個邊界情況、卻只被草草掃過的二十步驟文件。

**讓 runbook 保持最新。** 每次用到 runbook 的 incident，結案時都要一併更新它——過時的 runbook 會建立虛假的信心。如果某個步驟有錯或有缺，先修好它，再把 incident 標記為已解決。

### 7. 驗證遙測本身

儀器化也是程式碼；它也會寫錯。宣告完工之前，先觸發那些路徑、看實際輸出：

- 在 staging 強制製造一個錯誤 → 用 `requestId` 在日誌中找到它，確認欄位是結構化的（不是 `[object Object]`）
- 送測試流量 → 確認 metric series 有出現、標籤如預期、數值合理
- 在 tracing UI 中跟完一個跨服務請求 → 沒有斷掉的 span
- 每個新告警都實際觸發一次（暫時調低閾值）→ 確認它送達正確頻道、runbook 連結有效

## 常見的自我合理化

| 合理化說法 | 實際情況 |
|---|---|
| 「等它會動了我再加 logging」 | 「之後」會變成「第一次 incident 之後」，那是發現自己什麼都看不見的最貴時刻。邊建邊儀器化。 |
| 「log 越多 = 可觀測性越好」 | 非結構化的噪音讓 incident 處理更慢，不是更快。三個可查詢的事件勝過三百行散文。 |
| 「先用 console.log 就好」 | 非結構化輸出無法過濾、關聯或觸發告警。改用結構化 logger 只多花五分鐘，一次到位。 |
| 「壞掉時看 dashboard 就好」 | 沒有先定義問題就建的 dashboard 什麼都給你看，就是不給答案。從 on-call 的問題出發。 |
| 「重要的都先告警，之後再調」 | 吵鬧的 pager 會訓練大家忽略它。「之後再調」永遠不會發生；漏接的真警報會。 |
| 「用 user ID 當 metric 標籤比較好除錯」 | 它也會讓你的 metrics 後端倒掉。高 cardinality 的查找屬於 logs 和 traces。 |
| 「我們才兩個服務，tracing 太重了」 | 兩個服務就已經有 logs 回答不了的跨服務延遲問題。auto-instrumentation 讓成本微不足道。 |

## 警訊

- 帶重試、佇列或外部呼叫的功能 PR，卻沒有任何新遙測
- 用字串插值而非結構化欄位組出來的日誌
- 沒有 correlation/request ID——每行日誌都是孤兒
- 同一條日誌流由排程器、webhook 和手動執行共同寫入，卻沒有欄位標明每一行是哪個產生的
- metric 標籤裡有 user ID、原始 URL 或錯誤訊息文字（cardinality 炸彈）
- 延遲只追平均值、沒有百分位數
- 每天都響、被 acknowledge 掉卻沒人行動的告警
- 對原因（CPU、記憶體）page 真人，使用者面向的錯誤率卻沒人監控
- 日誌裡出現 secret、token 或完整 request body
- 「在我機器上會動」是正式環境功能健康的唯一證據

## 驗證

儀器化一個功能後，確認：

- [ ] 這個功能的 on-call 問題已寫下，且每個訊號都對應其中一題
- [ ] 所有日誌輸出都是結構化的（JSON），事件名稱穩定、每行都有 correlation ID
- [ ] 每個由多個進入點寫入的日誌 sink 都帶有進入點欄位，在執行開始的地方設定，並隨 correlation ID 一起傳遞，而不是在下游推斷
- [ ] 任何日誌行都沒有 secret、token 或未遮罩的 PII（抽查實際輸出）
- [ ] 每個新 endpoint、每個外部相依都有 RED metrics，且標籤集合有上界
- [ ] 延遲是直方圖；p95/p99 可查詢
- [ ] 單一請求能在 tracing UI 中端對端追完、沒有斷掉的 span
- [ ] 每個新告警都是症狀導向、附 runbook 連結、且實際觸發測試過一次
- [ ] 在 staging 誘發的故障能只靠遙測定位，不必讀原始碼

想看本清單的速覽版（含上線前的儀器化把關），見 `references/shared/observability-checklist.md`。
