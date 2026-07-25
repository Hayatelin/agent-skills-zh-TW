---
name: performance-optimization
description: 對前端、後端、查詢與資料庫進行應用程式效能最佳化。Use when performance requirements exist, when you suspect performance regressions, when Core Web Vitals or load times need improvement, when N+1 query patterns need fixing, or when profiling reveals bottlenecks.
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

**不適用時機：**在有問題的證據之前不要最佳化。過早最佳化增加的複雜度，比它換來的效能更貴。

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
4. VERIFY   → 再量一次，確認有改善
5. GUARD    → 加上監控或測試防止回歸
```

### 步驟 1：量測

兩種互補的方法——兩者都要用：

- **合成量測（Lighthouse、DevTools Performance 分頁）：**條件受控、可重現。最適合 CI 回歸偵測與隔離特定問題。
- **RUM（web-vitals 函式庫、CrUX）：**真實使用者在真實條件下的資料。要驗證修正確實改善了使用者體驗，非它不可。

**前端：**
```bash
# 合成量測：Chrome DevTools 的 Lighthouse（或 CI）
# Chrome DevTools → Performance 分頁 → Record
# Chrome DevTools MCP → Performance trace

# RUM：程式碼中使用 Web Vitals 函式庫
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```

**後端：**
```bash
# 回應時間日誌
# 應用程式效能監控（APM）
# 帶時間資訊的資料庫查詢日誌

# 簡單計時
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

### 步驟 3：修正常見反模式

#### N+1 查詢（後端）

```typescript
// 壞例子：N+1——每個 task 為了 owner 各查一次
const tasks = await db.tasks.findMany();
for (const task of tasks) {
  task.owner = await db.users.findUnique({ where: { id: task.ownerId } });
}

// 好例子：單一查詢加 join/include
const tasks = await db.tasks.findMany({
  include: { owner: true },
});
```

#### 無上限的資料撈取

```typescript
// 壞例子：撈出所有紀錄
const allTasks = await db.tasks.findMany();

// 好例子：分頁加上限
const tasks = await db.tasks.findMany({
  take: 20,
  skip: (page - 1) * 20,
  orderBy: { createdAt: 'desc' },
});
```

#### 缺少圖片最佳化（前端）

```html
<!-- 壞例子：沒有尺寸、沒有格式最佳化 -->
<img src="/hero.jpg" />

<!-- 好例子：Hero / LCP 圖片——art direction + 解析度切換、高優先度 -->
<!--
  兩種技巧併用：
  - Art direction（media）：每個 breakpoint 不同的裁切／構圖
  - 解析度切換（srcset + sizes）：依螢幕密度給對的檔案大小
-->
<picture>
  <!-- 行動版：直式裁切（8:10） -->
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.avif 400w, /hero-mobile-800.avif 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/avif"
  />
  <source
    media="(max-width: 767px)"
    srcset="/hero-mobile-400.webp 400w, /hero-mobile-800.webp 800w"
    sizes="100vw"
    width="800"
    height="1000"
    type="image/webp"
  />
  <!-- 桌面版：橫式裁切（2:1） -->
  <source
    srcset="/hero-800.avif 800w, /hero-1200.avif 1200w, /hero-1600.avif 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/avif"
  />
  <source
    srcset="/hero-800.webp 800w, /hero-1200.webp 1200w, /hero-1600.webp 1600w"
    sizes="(max-width: 1200px) 100vw, 1200px"
    width="1200"
    height="600"
    type="image/webp"
  />
  <img
    src="/hero-desktop.jpg"
    width="1200"
    height="600"
    fetchpriority="high"
    alt="Hero image description"
  />
</picture>

<!-- 好例子：首屏以下的圖片——lazy load + 非同步解碼 -->
<img
  src="/content.webp"
  width="800"
  height="400"
  loading="lazy"
  decoding="async"
  alt="Content image description"
/>
```

#### 不必要的 re-render（React）

```tsx
// 壞例子：每次 render 都建立新物件，導致子元件跟著 re-render
function TaskList() {
  return <TaskFilters options={{ sortBy: 'date', order: 'desc' }} />;
}

// 好例子：穩定的參照
const DEFAULT_OPTIONS = { sortBy: 'date', order: 'desc' } as const;
function TaskList() {
  return <TaskFilters options={DEFAULT_OPTIONS} />;
}

// 昂貴的元件用 React.memo
const TaskItem = React.memo(function TaskItem({ task }: Props) {
  return <div>{/* 昂貴的渲染 */}</div>;
});

// 昂貴的計算用 useMemo
function TaskStats({ tasks }: Props) {
  const stats = useMemo(() => calculateStats(tasks), [tasks]);
  return <div>{stats.completed} / {stats.total}</div>;
}
```

#### Bundle 太大

```typescript
// 現代 bundler（Vite、webpack 5+）會自動對 named import 做 tree-shaking，
// 前提是該相依套件出貨 ESM 且在 package.json 標了 `sideEffects: false`。
// 改 import 寫法前先 profile——真正的收益來自 splitting 和 lazy loading。

// 好例子：重量級、少用的功能用動態 import
const ChartLibrary = lazy(() => import('./ChartLibrary'));

// 好例子：以 Suspense 包住的 route 層級 code splitting
const SettingsPage = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <SettingsPage />
    </Suspense>
  );
}
```

#### 缺少快取（後端）

```typescript
// 快取常讀、少變的資料
const CACHE_TTL = 5 * 60 * 1000; // 5 分鐘
let cachedConfig: AppConfig | null = null;
let cacheExpiry = 0;

async function getAppConfig(): Promise<AppConfig> {
  if (cachedConfig && Date.now() < cacheExpiry) {
    return cachedConfig;
  }
  cachedConfig = await db.config.findFirst();
  cacheExpiry = Date.now() + CACHE_TTL;
  return cachedConfig;
}

// 靜態資產的 HTTP 快取 header
app.use('/static', express.static('public', {
  maxAge: '1y',           // 快取一年
  immutable: true,        // 永不重新驗證（檔名要帶 content hash）
}));

// API 回應的 Cache-Control
res.set('Cache-Control', 'public, max-age=300'); // 5 分鐘
```

## 效能預算

設定預算並強制執行：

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

# Lighthouse CI
npx lhci autorun
```

## 延伸閱讀

詳細的效能檢查清單、最佳化指令與反模式參考，見 `references/performance-checklist.md`。


## 常見的自我合理化

| 合理化說法 | 實際情況 |
|---|---|
| 「之後再最佳化」 | 效能債會複利成長。明顯的反模式現在就修，微最佳化才延後。 |
| 「在我機器上很快」 | 你的機器不是使用者的機器。在有代表性的硬體與網路上 profile。 |
| 「這個最佳化很明顯」 | 沒量測就是不知道。先 profile。 |
| 「使用者感覺不到 100ms」 | 研究顯示 100ms 的延遲會影響轉換率。使用者比你想的敏感。 |
| 「框架會處理效能」 | 框架能預防一些問題，但修不了 N+1 查詢或過大的 bundle。 |

## 警訊

- 沒有 profiling 資料佐證的最佳化
- 資料撈取中的 N+1 查詢模式
- 沒有分頁的列表 endpoint
- 沒設尺寸、沒 lazy loading、沒響應式大小的圖片
- Bundle 大小無人審查地持續成長
- 正式環境沒有效能監控
- 到處都是 `React.memo` 和 `useMemo`（濫用和不用一樣糟）

## 驗證

任何效能相關變更之後：

- [ ] 有改動前後的量測數據（具體數字）
- [ ] 已找出並處理該特定瓶頸
- [ ] Core Web Vitals 落在「良好」門檻內
- [ ] Bundle 大小沒有顯著增加
- [ ] 新的資料撈取程式碼沒有 N+1 查詢
- [ ] 效能預算在 CI 通過（若有設定）
- [ ] 既有測試仍通過（最佳化沒有破壞行為）
