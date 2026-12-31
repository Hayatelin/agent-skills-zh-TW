---
name: performance-optimization
description: 對前端、後端、查詢與資料庫進行應用程式效能最佳化。Use when performance requirements exist, when you suspect performance regressions, when Core Web Vitals or load times need improvement, when N+1 query patterns need fixing, or when profiling reveals bottlenecks. Use when asked why code is slow or how to make it fast, even when the code is pasted inline and the fix looks obvious.
---

# 效能最佳化

## 概觀

先量測，再最佳化。沒有量測的效能工作就是在猜——而猜測導致過早最佳化：增加了複雜度，卻沒改善真正重要的東西。先 profile、找出真正的瓶頸、修掉它、再量一次。只最佳化量測證明重要的部分。

## 使用時機

- 規格中有效能需求（載入時間預算、回應時間 SLA）
- 使用者或監控回報變慢
- Core Web Vitals 分數低於門檻
- 你懷疑某個變更引入了效能退化
- 建置處理大型資料集或高流量的功能

**不適用時機：** 在有問題的證據之前不要最佳化。過早最佳化增加的複雜度，比它換來的效能更貴。

## Core Web Vitals 目標

| 指標 | 良好 | 待改進 | 不佳 |
|--------|------|-------------------|------|
| **LCP**（Largest Contentful Paint） | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| **INP**（Interaction to Next Paint） | ≤ 200ms | ≤ 500ms | > 500ms |
| **CLS**（Cumulative Layout Shift） | ≤ 0.1 | ≤ 0.25 | > 0.25 |

## 最佳化工作流程

```
1. MEASURE  → 用真實資料建立基準線
2. IDENTIFY → 找出真正的瓶頸（不是想當然的那個）
3. FIX      → 針對該特定瓶頸處理
4. VERIFY   → 再量一次；保留或還原
5. GUARD    → 加上監控或測試防止回歸
```

### 步驟 1：量測

兩種互補的方法——兩者都要用：

- **合成量測（Lighthouse、DevTools Performance 分頁）：** 條件受控、可重現。最適合 CI 回歸偵測與隔離特定問題。
- **RUM（web-vitals 函式庫、CrUX）：** 真實使用者在真實條件下的資料。要驗證修正確實改善了使用者體驗，非它不可。

**前端：**
```javascript
// 合成量測：Chrome DevTools 的 Lighthouse（或 CI）
// Chrome DevTools → Performance 分頁 → Record
// Chrome DevTools MCP → Performance trace

// RUM：程式碼中使用 Web Vitals 函式庫
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```

**後端：**
```javascript
// 回應時間日誌
// 應用程式效能監控（APM）
// 帶時間資訊的資料庫查詢日誌

// 簡單計時
console.time('db-query');
const result = await db.query(...);
console.timeEnd('db-query');
```

### 從哪裡開始量測

用症狀決定先量什麼：

```
什麼變慢了？
├── 首次頁面載入
│   ├── Bundle 太大？ --> 量 bundle 大小、檢查 code splitting
│   ├── 伺服器回應慢？ --> 在 DevTools Network waterfall 量 TTFB
│   │   ├── DNS 很久？ --> 為已知 origin 加 dns-prefetch / preconnect
│   │   ├── TCP/TLS 很久？ --> 啟用 HTTP/2、檢查 edge 部署、keep-alive
│   │   └── Waiting（伺服器）很久？ --> profile 後端、檢查查詢與快取
│   └── 阻擋渲染的資源？ --> 檢查 network waterfall 中的 CSS/JS 阻擋
├── 互動感覺卡頓
│   ├── 點擊時 UI 凍結？ --> profile 主執行緒，找 long task（>50ms）
│   ├── 表單輸入延遲？ --> 檢查 re-render、controlled component 的負擔
│   └── 動畫掉格？ --> 檢查 layout thrashing、強制 reflow
├── 導航後的頁面
│   ├── 資料載入中？ --> 量 API 回應時間、檢查瀑布式請求鏈
│   └── 客戶端渲染？ --> profile 元件渲染時間、檢查 N+1 fetch
└── 後端 / API
    ├── 單一 endpoint 慢？ --> profile 資料庫查詢、檢查索引
    ├── 所有 endpoint 都慢？ --> 檢查連線池、記憶體、CPU
    └── 間歇性變慢？ --> 檢查鎖競爭、GC 暫停、外部相依
```

### 步驟 2：找出瓶頸

依類別列出常見瓶頸：

**前端：**

| 症狀 | 可能原因 | 調查方式 |
|---------|-------------|---------------|
| LCP 慢 | 大圖、阻擋渲染的資源、伺服器慢 | 檢查 network waterfall、圖片大小 |
| CLS 高 | 圖片沒設尺寸、晚載入的內容、字型位移 | 檢查 layout shift attribution |
| INP 差 | 主執行緒上的重 JavaScript、大量 DOM 更新 | 檢查 Performance trace 中的 long task |
| 初始載入慢 | Bundle 太大、網路請求太多 | 檢查 bundle 大小、code splitting |

**後端：**

| 症狀 | 可能原因 | 調查方式 |
|---------|-------------|---------------|
| API 回應慢 | N+1 查詢、缺索引、未最佳化的查詢 | 檢查資料庫查詢日誌 |
| 記憶體持續成長 | 洩漏的參照、無上限的快取、過大的 payload | Heap snapshot 分析 |
| CPU 突波 | 同步的重運算、regex 回溯 | CPU profiling |
| 高延遲 | 缺快取、重複運算、網路跳數 | 對整個堆疊做請求追蹤 |

### 步驟 3：修正瓶頸

只修步驟 2 找出的那一件事，其他都不動。以下反模式是常見的嫌疑犯；每一項都寫出規則與辨認特徵，並連到 [references/optimization-patterns.md](references/optimization-patterns.md) 裡的完整修正範例。寫到那段程式碼時再打開需要的那一項，不要提前讀。

**後端**

- **N+1 查詢。** 每一列各查一次，是最常見的後端瓶頸。在同一個查詢裡取回關聯資料（join/include），不要在迴圈裡取。[模式](references/optimization-patterns.md#n1-queries-backend)。
- **無上限的資料撈取。** 每個列表 endpoint 都要分頁，有上限且排序穩定。[模式](references/optimization-patterns.md#unbounded-data-fetching)。
- **沒用到索引的查詢。** 「加個索引」是猜測；`EXPLAIN ANALYZE` 才是量測。預期會走索引卻出現 `Seq Scan`、`rows=` 估計值差了一個數量級、掃描節點上方有 `Sort` 節點，這三種情況各需要不同的修法；`rows=` 估計失準代表統計資訊過時，該做的是執行 `ANALYZE`，不是加索引。依查詢的形狀建索引（等值欄位在前，接著才是範圍或排序欄位）。一般索引幫不了這幾種查詢：查的是選擇性低的主流值（partial index 適用於罕見值）、開頭就是萬用字元（需要 trigram 或全文檢索）、對欄位套用函式（要對運算式建索引，例如 `WHERE lower(email) = ?`）；而且每個索引都會拖累每一次寫入。之後再跑一次查詢計畫；沒有改變計畫的索引就還原。[模式](references/optimization-patterns.md#queries-that-ignore-their-index)。
- **連線池耗盡。** 特徵：*所有* endpoint 同時變慢，時間花在等連線而不是執行，而且資料庫顯示大多是閒置的 session。每個行程一個連線池，大小要讓 `instances × max` 低於資料庫的連線上限。更大不等於更快；那只是把排隊移到資料庫，變得更難看見。Instance 數量沒有上限時（serverless、自動擴展），透過 proxy（pgbouncer、RDS Proxy）多工共用連線，而不是調高 `max`。[模式](references/optimization-patterns.md#connection-pool-exhaustion)。
- **缺少快取。** 快取產生成本高、而且讀取遠比變動頻繁的東西；快取一個本來就很快的查詢，只會多一次網路跳轉和一個資料過時的 bug，什麼都沒換到。審慎選擇要放在哪一層（行程內、共用、CDN）。每個會改變回應的輸入都要放進 key（租戶、語系、權限、feature flag）：key 漏掉檢視者，就是某個使用者的資料被送給另一個人的原因。選定一種失效策略（TTL、依事件或 tag、帶版本的 key），並明確寫出可接受的過時時間窗。保護熱門 key 以防快取踩踏（stampede）：由一個請求重新計算，期間先回傳舊值；或把同時發生的 miss 合併到同一個進行中的 promise。絕不快取必須即時的東西（餘額、權限、結帳時的庫存）。[模式](references/optimization-patterns.md#missing-caching-backend)；請求合併、寫入策略與負向快取見 `references/shared/performance-checklist.md`。

**前端**

- **缺少圖片最佳化。** 每張圖片都要宣告 `width` 與 `height`（CLS）。LCP 圖片要有 `fetchpriority="high"`、透過 `<picture>` 提供現代格式（AVIF、WebP），並用 `srcset`/`sizes` 做解析度切換；首屏以下的圖片用 `loading="lazy"` 與 `decoding="async"`。[模式](references/optimization-patterns.md#missing-image-optimization-frontend)。
- **不必要的 re-render。** 在 render 中建立的物件或函式每次都是新的參照，會讓每個接收它的子元件 re-render。把常數提到元件外；`React.memo` 與 `useMemo` 留給 profile 顯示確實昂貴的工作，因為濫用本身也有成本。[模式](references/optimization-patterns.md#unnecessary-re-renders-react)。
- **Bundle 太大。** 現代 bundler 會自動對 ESM 的 named import 做 tree-shaking；真正的收益來自 route 層級的 code splitting，以及把重量級、少用的功能放在 `Suspense` 後面 lazy load。改 import 寫法前先 profile。[模式](references/optimization-patterns.md#large-bundle-size)。

### 步驟 4：驗證（保留或還原）

重新量測之前，修正只是假設。這一步決定它能不能留下來。

**用量基準線的方式重新量測：** 同樣的指令、同樣的條件、同樣的固定預算（實際經過時間、樣本數或請求數）。拿冷快取下量的基準線，去比暖快取下量的結果，量到的是快取，不是你的變更。

**一次只改一件事。** 三項最佳化一起上線只會得到一個數字，你無法判斷功勞歸誰。如果非得一起出貨，先個別隔離量測。

**要贏過雜訊，不只是贏過平均值。** 重複量測，並拿差值與每次執行之間的變異比較。±5% 變異範圍內的 3% 進步不是進步，只是另一個樣本。

然後嚴格地決定：

| 結果與基準線相比 | 動作 |
|---|---|
| 超過門檻，測試全綠 | **保留。** Commit，並在訊息中寫上前後數字。 |
| 在雜訊範圍內（沒有可量測的變化） | **還原。** |
| 變差 | **還原。** |
| 有改善，但有測試變紅 | **還原。** 這是披著勝利外衣的退化。 |

**「中性」就是還原，不是保留。** 這是團隊最常跳過的一步：變更已經寫好了，丟掉感覺很浪費，於是沒量測就進了主線，codebase 也跟著累積從未換來任何好處的複雜度。留下來的程式碼，你得永遠維護。要讓它自己賺回成本。

**正確性是指標的前提。** 測試套件維持全綠，*而且*數字有動。靠丟掉產品需要的工作而贏來的「最佳化」（跳過驗證、快取必須即時的東西、移除一個有實際作用的 `await`）是退化，不是勝利。

#### 記錄每一次嘗試，包括被還原的

被還原的工作在 git 歷史中不留痕跡，這正是同一個行不通的點子下一季又被拿出來試的原因。維護一份簡短的紀錄，讓被放棄的點子不再復活：

| 點子 | 基準線 → 結果 | 判定 | 原因 |
|---|---|---|---|
| 對列元件做 memoize | INP 240ms → 235ms | 還原 | 在雜訊範圍內（±15ms）。列元件不是瓶頸。 |
| 把列表虛擬化 | INP 240ms → 90ms | 保留 | Trace 中的 long task 消失了。 |
| 對 API origin 做 preconnect | LCP 2.8s → 2.8s | 還原 | 本來就是同源。 |

放在 PR 描述的一個段落，或 repo 裡的 `PERF.md`，兩種都行。重點是下一個人（或下一個 agent）在提出實驗之前會先讀它，不會重跑已經失敗過的實驗。

### 步驟 5：防止回歸

守住使用者真正感受得到的指標，而不是每一個拿得到的數字。使用當初證明該修的同一個 LCP、INP、p95 延遲或其他主要指標。

當影響範圍是使用者看得到的部分時，使用兩層互補的防護：

- **合成量測 CI 閘門：** 用效能預算在合併前攔下可重現的回歸。對雜訊大的量測要重複執行，或比較中位數／趨勢，讓每次執行之間的正常變異不會把閘門變成時好時壞的檢查。
- **實地監控（field monitoring）：** RUM 資料的 p75 出現有意義的變動時發出警報。用帶 attribution 的 `web-vitals` 資料定位原因；CrUX 的滾動時間窗用來確認，不要當成即時警報。

任一道防護觸發時，回到步驟 1，先建立新的基準線，再提出下一個修正。

**設定預算並強制執行：**

```
JavaScript bundle: < 200KB gzipped（初始載入）
CSS: < 50KB gzipped
Images: 每張 < 200KB（首屏內）
Fonts: 總計 < 100KB
API 回應時間: < 200ms（p95）
Time to Interactive: 4G 下 < 3.5s
Lighthouse Performance 分數: ≥ 90
```

**在 CI 強制執行：**
```bash
# Bundle 大小檢查
npx bundlesize --config bundlesize.config.json

# Lighthouse CI。CLI 套件是 @lhci/cli；npm 上沒有 scope 的 `lhci` 不是它。
npx --package=@lhci/cli lhci autorun
```

## 延伸閱讀

詳細的效能檢查清單、最佳化指令與反模式參考，見 `references/shared/performance-checklist.md`。


## 常見的自我合理化

| 合理化說法 | 實際情況 |
|---|---|
| 「之後再最佳化」 | 效能債會複利成長。明顯的反模式現在就修，微最佳化才延後。 |
| 「在我機器上很快」 | 你的機器不是使用者的機器。在有代表性的硬體與網路上 profile。 |
| 「這個最佳化很明顯」 | 沒量測就是不知道。先 profile。 |
| 「使用者感覺不到 100ms」 | 研究顯示 100ms 的延遲會影響轉換率。使用者比你想的敏感。 |
| 「框架會處理效能」 | 框架能預防一些問題，但修不了 N+1 查詢或過大的 bundle。 |
| 「查詢很慢，加個索引」 | 先讀查詢計畫。索引可能早就存在但用不上，而且每個索引都會永遠拖累寫入。 |
| 「快取起來就好」 | 快取本來就便宜的呼叫什麼都換不到，還多一個資料過時的 bug。要快取的是昂貴*而且*重讀次數遠多於寫入的東西。 |
| 「連線不夠用了，把連線池調大」 | 連線池大過資料庫能服務的量，只是把排隊移到更不容易看見的地方。找出是什麼占住連線。 |
| 「幫助不大，但也沒壞處」 | 中性的變更就該還原。你得永遠付維護成本，卻什麼都沒換到。 |
| 「都寫好了，不如留著」 | 沉沒成本。量測結果不在乎這個變更寫了多久。 |
| 「改善很明顯，不用重新量測」 | 那重新量測就很便宜，還能證明它。中性的複雜度就是靠沒量測的勝利混進來的。 |

## 警訊

- 沒有 profiling 資料佐證的最佳化
- 資料撈取中的 N+1 查詢模式
- 加了索引，卻沒有前後的查詢計畫佐證
- 快取 key 漏掉會影響回應的輸入（租戶、語系、檢視者）
- 快取沒有寫明過時時間窗，也沒有失效策略
- 連線池耗盡時直接調高大小，沒有找出是什麼占住連線
- 沒有分頁的列表 endpoint
- 沒設尺寸、沒 lazy loading、沒響應式大小的圖片
- Bundle 大小無人審查地持續成長
- 正式環境沒有效能監控
- 到處都是 `React.memo` 和 `useMemo`（濫用和不用一樣糟）
- 沒有重新量測佐證就保留的最佳化
- 把好幾項最佳化綁在一次量測裡，無法歸因到任何單一變更
- 需要修改、跳過或刪除測試才能成立的「勝利」
- 同一個失敗的最佳化被試了不只一次，因為沒人記錄第一次嘗試

## 驗證

任何效能相關變更之後：

- [ ] 有改動前後的量測數據（具體數字）
- [ ] 結果以和基準線相同的方式重新量測（同樣的指令、同樣的條件）
- [ ] 改善幅度超過每次執行之間的變異，不只是贏過平均值
- [ ] 沒有贏過基準線的變更已還原，沒有當成中性保留
- [ ] 嘗試都有記錄，保留的和還原的都記，讓行不通的點子不會重跑
- [ ] 已找出並處理該特定瓶頸
- [ ] Core Web Vitals 落在「良好」門檻內
- [ ] Bundle 大小沒有顯著增加
- [ ] 新的資料撈取程式碼沒有 N+1 查詢
- [ ] 任何新索引都有前後的查詢計畫佐證，並已考量寫入成本
- [ ] 任何新快取都寫明以什麼當 key、會如何過時
- [ ] 量測的使用者端指標有合成量測預算或實地監控，能偵測到回歸
- [ ] 既有測試仍通過（最佳化沒有破壞行為）
