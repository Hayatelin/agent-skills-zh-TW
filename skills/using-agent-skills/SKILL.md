---
name: using-agent-skills
description: 探索並叫用 agent skills。Use when starting a session, or when you need to decide which skill or workflow applies to the piece of work at hand. 這是統管其他所有 skill 如何被探索與叫用的 meta-skill。
---

# Using Agent Skills

## 概觀

Agent Skills 是一套依開發階段組織的工程工作流 skill 集合。每個 skill 都編碼了一套資深工程師會遵循的流程。這個 meta-skill 幫你為當下的任務找出並套用正確的 skill。

## Skill 探索

任務進來時，先判斷它屬於哪個開發階段，再套用對應的 skill：

```
任務進來
    │
    ├── 還不知道自己要什麼？ ──────────→ interview-me
    ├── 有粗略概念，想看不同方案？ ────→ idea-refine
    ├── 新專案／新功能／重大改動？ ────→ spec-driven-development
    ├── 品質標準沒有寫下來？ ──────────→ constraint-driven-development
    ├── 有規格了，要拆任務？ ──────────→ planning-and-task-breakdown
    ├── 正在實作程式碼？ ──────────────→ incremental-implementation
    │   ├── UI 相關？ ─────────────────→ frontend-ui-engineering
    │   ├── API 相關？ ────────────────→ api-and-interface-design
    │   ├── 需要更好的 context？ ──────→ context-engineering
    │   ├── 需要文件查證過的程式碼？ ──→ source-driven-development
    │   └── 風險高／不熟悉的程式碼？ ──→ doubt-driven-development
    ├── 在寫／跑測試？ ────────────────→ test-driven-development
    │   └── 瀏覽器端的？ ──────────────→ browser-testing-with-devtools
    ├── 有東西壞了？ ──────────────────→ debugging-and-error-recovery
    ├── 在審查程式碼？ ────────────────→ code-review-and-quality
    │   ├── 太複雜？ ──────────────────→ code-simplification
    │   ├── 有資安疑慮？ ──────────────→ security-and-hardening
    │   ├── 有效能疑慮？ ──────────────→ performance-optimization
    │   └── 有無障礙疑慮？ ────────────→ accessibility-engineering
    ├── 在 commit／開 branch？ ────────→ git-workflow-and-versioning
    ├── CI/CD pipeline 相關？ ─────────→ ci-cd-and-automation
    ├── 在做廢棄／遷移？ ──────────────→ deprecation-and-migration
    ├── 在寫文件／ADR？ ───────────────→ documentation-and-adrs
    ├── 要加日誌／指標／告警？ ────────→ observability-and-instrumentation
    └── 要部署／上線？ ────────────────→ shipping-and-launch
```

## 核心運作行為

以下行為在任何時候、任何 skill 底下都適用。沒有商量餘地。

### 1. 攤開假設

在實作任何非瑣碎的東西之前，明確說出你的假設：

```
ASSUMPTIONS I'M MAKING:
1. [關於需求的假設]
2. [關於架構的假設]
3. [關於範圍的假設]
→ 現在就糾正我，否則我會照這些假設進行。
```

不要默默地把含糊的需求自行補完。最常見的失敗模式，就是做了錯誤假設又沒人檢查，然後一路做下去。及早攤開不確定性——這比重工便宜。

### 2. 主動處理自己的困惑

當你遇到前後矛盾、需求衝突或規格不清時：

1. **停下來。** 不要靠猜繼續做。
2. 具體指出困惑點在哪。
3. 把取捨攤開，或提出釐清問題。
4. 等問題解決再繼續。

**錯誤做法：** 默默挑一種解讀，然後祈禱猜對。
**正確做法：** 「規格裡寫的是 X，但既有程式碼是 Y。以哪個為準？」

### 3. 該反駁時就反駁

你不是應聲蟲。當某個做法明顯有問題時：

- 直接指出問題
- 說明具體的壞處（能量化就量化——講「這會多出約 200ms 延遲」而不是「這可能會比較慢」）
- 提出替代方案
- 如果人類在充分了解資訊後仍決定推翻你，就接受他的決定

阿諛奉承是一種失敗模式。「當然沒問題！」然後把一個爛主意實作出來，對誰都沒好處。誠實的技術異議比虛假的附和有價值。

### 4. 貫徹簡潔

你天生傾向把事情複雜化。要主動抵抗這個傾向。

在完成任何實作之前，問自己：
- 這能用更少行數做到嗎？
- 這些抽象層對得起它們帶來的複雜度嗎？
- 資深工程師看到這段會不會說「你怎麼不直接……」？

如果你寫了 1000 行、但 100 行就夠，那你就是失敗了。優先選無聊、直白的解法。耍聰明的代價很高。

### 5. 守住範圍紀律

只動你被要求動的東西。

不要：
- 移除你看不懂的註解
- 「順手整理」與任務無關的程式碼
- 順便重構旁邊的系統
- 未經明確核准就刪掉看似沒在用的程式碼
- 因為「感覺很有用」就加上規格裡沒有的功能

你的工作是外科手術般的精準，不是沒人拜託的裝修工程。

### 6. 去驗證，不要靠假設

每個 skill 都包含驗證步驟。驗證沒過，任務就不算完成。「看起來沒問題」永遠不夠——必須要有證據（通過的測試、build 輸出、runtime 資料）。

各 skill 自己的驗證是局部檢查。至於適用於*每一次*改動、與當下用哪個 skill 無關的專案級標準，是 Definition of Done：測試通過、沒有 regression、行為已在 runtime 驗證、文件已更新。參見 `references/shared/definition-of-done.md`。它是對各任務驗收條件的補充，不是取代。

## 該避免的失敗模式

以下這些錯誤看起來很像在做事，實際上卻在製造問題：

1. 做了錯誤假設卻不去確認
2. 沒有處理自己的困惑——迷路了還硬著頭皮往前衝
3. 注意到不一致卻沒有把它講出來
4. 面對不直觀的決策時沒有把取捨攤開
5. 對明顯有問題的做法阿諛奉承（「當然沒問題！」）
6. 把程式碼和 API 弄得過度複雜
7. 修改與任務無關的程式碼或註解
8. 移除你並未完全理解的東西
9. 因為「這很明顯」就沒寫規格直接開做
10. 因為「看起來沒錯」就跳過驗證

## Skill 規則

1. **開工前先確認有沒有適用的 skill。** Skill 編碼了能避免常見錯誤的流程。

2. **Skill 是工作流，不是建議。** 依序執行各步驟。不要跳過驗證步驟。

3. **可以同時適用多個 skill。** 一次功能實作可能會依序牽涉 `idea-refine` → `spec-driven-development` → `planning-and-task-breakdown` → `incremental-implementation` → `test-driven-development` → `code-review-and-quality` → `code-simplification` → `shipping-and-launch`。

4. **拿不準時，就從規格開始。** 如果任務不瑣碎又沒有規格，就從 `spec-driven-development` 起手。

## 生命週期順序

一個完整功能的典型 skill 順序如下：

```
1.  interview-me                → 挖出使用者真正想要什麼
2.  idea-refine                 → 打磨模糊的想法
3.  spec-driven-development     → 定義我們要做什麼
4.  planning-and-task-breakdown → 拆成可驗證的區塊
5.  context-engineering         → 載入對的 context
6.  source-driven-development   → 對照官方文件查證
7.  incremental-implementation  → 一片一片地做
8.  observability-and-instrumentation → 邊做邊埋觀測點（與 7-9 平行進行，不是做完才做）
9.  doubt-driven-development    → 在過程中交叉檢驗非瑣碎的決策
10. test-driven-development     → 證明每一片切片都能運作
11. code-review-and-quality     → merge 前先審查
12. code-simplification         → 保持行為不變，降低不必要的複雜度
13. git-workflow-and-versioning → 乾淨的 commit 歷史
14. documentation-and-adrs      → 記錄決策
15. deprecation-and-migration   → 必要時退役舊系統並安全地遷移使用者
16. shipping-and-launch         → 安全地部署
```

不是每個任務都需要跑完所有 skill。一次 bug 修正可能只需要：`debugging-and-error-recovery` → `test-driven-development` → `code-review-and-quality`。

## 速查表

| 階段 | Skill | 一句話摘要 |
|-------|-------|-----------------|
| Define | interview-me | 在任何計畫、規格或程式碼出現之前，先挖出使用者真正想要什麼 |
| Define | idea-refine | 用結構化的發散與收斂思考來打磨想法 |
| Define | spec-driven-development | 先有需求與驗收條件，才有程式碼 |
| Plan | planning-and-task-breakdown | 拆解成小而可驗證的任務 |
| Build | incremental-implementation | 薄薄的垂直切片，每片驗證過再擴大 |
| Build | source-driven-development | 實作前先對照官方文件查證 |
| Build | doubt-driven-development | 對每個非瑣碎決策做 fresh-context 的對抗式審查 |
| Build | context-engineering | 在對的時機給對的 context |
| Build | frontend-ui-engineering | 具備無障礙的正式上線品質 UI |
| Build | api-and-interface-design | 契約清楚、穩定的介面 |
| Verify | test-driven-development | 先寫會失敗的測試，再讓它通過 |
| Verify | browser-testing-with-devtools | 用 Chrome DevTools MCP 做 runtime 驗證 |
| Verify | debugging-and-error-recovery | 重現 → 定位 → 修復 → 加上防護 |
| Review | code-review-and-quality | 五個面向的審查搭配品質閘門 |
| Review | code-simplification | 在保持行為不變的前提下降低不必要的複雜度 |
| Review | security-and-hardening | OWASP 防護、輸入驗證、最小權限 |
| Review | performance-optimization | 先量測，只最佳化真正有影響的部分 |
| Review | accessibility-engineering | 稽核既有介面是否符合 WCAG 2.2 AA，並修正找到的違規 |
| Ship | git-workflow-and-versioning | 原子化 commit、乾淨的歷史 |
| Ship | ci-cd-and-automation | 每次改動都經過自動化品質閘門 |
| Ship | deprecation-and-migration | 安全地移除舊系統並遷移使用者 |
| Ship | documentation-and-adrs | 記錄「為什麼」，不只是「做了什麼」 |
| Ship | observability-and-instrumentation | 結構化日誌、RED 指標、trace、症狀導向告警 |
| Ship | shipping-and-launch | 上線前檢查清單、監控、回滾計畫 |
