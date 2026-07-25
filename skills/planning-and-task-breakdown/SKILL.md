---
name: planning-and-task-breakdown
description: 把工作拆解成有順序的任務。Use when you have a spec or clear requirements and need to break work into implementable tasks. Use when a task feels too large to start, when you need to estimate scope, or when parallel work is possible.
---

# 規劃與任務拆解

## 概觀

把工作分解成小而可驗證、帶明確驗收條件的任務。好的任務拆解，決定了一個 agent 是穩定完成工作、還是產出一團亂麻。每個任務都應該小到能在單一次專注的 session 裡實作、測試並驗證完。

## 使用時機

- 你有規格，需要拆成可實作的單位
- 任務感覺太大或太模糊，不知從何開始
- 工作需要在多個 agent 或 session 之間平行化
- 你需要向人溝通範圍
- 實作順序不明顯

**不適用時機：**範圍明顯的單檔變更，或規格已內含定義完善的任務。

## 規劃流程

### 步驟 1：進入 Plan Mode

寫任何程式碼之前，先以唯讀模式操作：

- 閱讀規格與相關的程式碼區段
- 辨認既有的模式與慣例
- 描繪元件之間的相依關係
- 記下風險與未知數

**規劃期間不要寫程式碼。**產出是存到 `tasks/plan.md` 的計畫文件與存到 `tasks/todo.md` 的任務清單，不是實作。

### 步驟 2：找出相依圖

畫出誰依賴誰：

```
資料庫 schema
    │
    ├── API 模型／型別
    │       │
    │       ├── API endpoint
    │       │       │
    │       │       └── 前端 API client
    │       │               │
    │       │               └── UI 元件
    │       │
    │       └── 驗證邏輯
    │
    └── Seed 資料 / migration
```

實作順序沿著相依圖由下而上：先打地基。

### 步驟 3：垂直切片

不要先蓋完整個資料庫、再蓋完所有 API、再蓋完所有 UI——一次打通一條完整的功能路徑：

**壞例子（水平切片）：**
```
Task 1: 建好整個資料庫 schema
Task 2: 建好所有 API endpoint
Task 3: 建好所有 UI 元件
Task 4: 全部接起來
```

**好例子（垂直切片）：**
```
Task 1: 使用者可以建立帳號（註冊的 schema + API + UI）
Task 2: 使用者可以登入（auth schema + API + 登入 UI）
Task 3: 使用者可以建立任務（任務 schema + API + 建立 UI）
Task 4: 使用者可以檢視任務列表（查詢 + API + 列表 UI）
```

每個垂直切片都交付可運作、可測試的功能。

### 步驟 4：撰寫任務

每個任務遵循這個結構：

```markdown
## Task [N]: [簡短的描述性標題]

**Description:** 一段話說明這個任務要達成什麼。

**Acceptance criteria:**
- [ ] [具體、可測試的條件]
- [ ] [具體、可測試的條件]

**Verification:**
- [ ] 測試通過：`npm test -- --grep "feature-name"`
- [ ] Build 成功：`npm run build`
- [ ] 手動檢查：[描述要驗證什麼]

**Dependencies:** [依賴的任務編號，或「None」]

**Files likely touched:**
- `src/path/to/file.ts`
- `tests/path/to/test.ts`

**Estimated scope:** [Small: 1-2 個檔案 | Medium: 3-5 個檔案 | Large: 5 個以上]
```

### 步驟 5：排序與設檢查點

任務的安排要做到：

1. 相依先被滿足（先打地基）
2. 每個任務完成後系統都處於可運作狀態
3. 每 2–3 個任務就有一個驗證檢查點
4. 高風險任務排前面（fail fast）

加上明確的檢查點：

```markdown
## Checkpoint: After Tasks 1-3
- [ ] 所有測試通過
- [ ] 應用程式 build 無錯誤
- [ ] 核心使用者流程端對端可運作
- [ ] 續行前先由人審查
```

## 任務大小準則

| 大小 | 檔案數 | 範圍 | 範例 |
|------|-------|-------|---------|
| **XS** | 1 | 單一函式或設定變更 | 加一條驗證規則 |
| **S** | 1-2 | 一個元件或 endpoint | 新增一個 API endpoint |
| **M** | 3-5 | 一個功能切片 | 使用者註冊流程 |
| **L** | 5-8 | 多元件功能 | 帶篩選與分頁的搜尋 |
| **XL** | 8+ | **太大——再往下拆** | — |

任務到 L 以上就該拆成更小的任務。agent 在 S 和 M 大小的任務上表現最好。

**什麼時候該再往下拆：**
- 一次專注的 session 做不完（約 2 小時以上的 agent 工作量）
- 驗收條件沒辦法用 3 點以內寫完
- 觸及兩個以上彼此獨立的子系統（例如 auth 和帳務）
- 你發現任務標題裡寫了「和」（這是兩個任務的徵兆）

## 產出檔案

- **計畫文件：**實作計畫存到 `tasks/plan.md`。
- **任務清單：**checklist 形式的任務清單存到 `tasks/todo.md`。

`tasks/` 目錄不存在就建立。這些路徑是 `/build` 指令與其他下游工具預期的慣例。

## 計畫文件範本

```markdown
# Implementation Plan: [功能／專案名稱]

## Overview
[一段話總結我們要建什麼]

## Architecture Decisions
- [關鍵決策 1 與理由]
- [關鍵決策 2 與理由]

## Task List

### Phase 1: Foundation
- [ ] Task 1: ...
- [ ] Task 2: ...

### Checkpoint: Foundation
- [ ] 測試通過、build 乾淨

### Phase 2: Core Features
- [ ] Task 3: ...
- [ ] Task 4: ...

### Checkpoint: Core Features
- [ ] 端對端流程可運作

### Phase 3: Polish
- [ ] Task 5: ...
- [ ] Task 6: ...

### Checkpoint: Complete
- [ ] 所有驗收條件達成
- [ ] 可送審

## Risks and Mitigations
| 風險 | 影響 | 緩解措施 |
|------|--------|------------|
| [風險] | [High/Med/Low] | [策略] |

## Open Questions
- [需要人回答的問題]
```

## 平行化機會

當有多個 agent 或 session 可用時：

- **可安全平行化：**彼此獨立的功能切片、已實作功能的測試、文件
- **必須循序：**資料庫 migration、共享狀態的變更、相依鏈
- **需要協調：**共用 API 契約的功能（先定契約，再平行化）

## 常見的自我合理化

| 合理化說法 | 實際情況 |
|---|---|
| 「我邊做邊想」 | 這就是一團亂麻和重工的由來。10 分鐘的規劃省下數小時。 |
| 「任務很明顯啊」 | 還是寫下來。明確的任務會讓隱藏的相依和被遺忘的邊界案例浮現。 |
| 「規劃是額外負擔」 | 規劃就是任務本身。沒有計畫的實作只是打字。 |
| 「我全都記在腦子裡」 | Context window 是有限的。寫下來的計畫能撐過 session 邊界與壓縮。 |

## 警訊

- 沒有書面任務清單就開始實作
- 任務只寫「實作這個功能」，沒有驗收條件
- 計畫中沒有驗證步驟
- 所有任務都是 XL 大小
- 任務之間沒有檢查點
- 沒有考慮相依順序

## 驗證

開始實作前，確認：

- [ ] 每個任務都有驗收條件
- [ ] 每個任務都有驗證步驟
- [ ] 任務相依已辨識並正確排序
- [ ] 沒有任務觸及超過約 5 個檔案
- [ ] 主要階段之間設有檢查點
- [ ] 計畫已由人審查並核准

## 延伸閱讀

驗收條件是逐任務的，回答「我們做的東西對嗎？」。它們架在全專案的 Definition of Done 之上——那是每個任務在算數之前都必須跨過的固定標準。見 `references/definition-of-done.md`。
