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

**不適用時機：** 範圍明顯的單檔變更，或規格已內含定義完善的任務。

## 規劃流程

### 步驟 1：進入 Plan Mode

寫任何程式碼之前，先以唯讀模式操作：

- 閱讀規格與相關的程式碼區段
- 辨認既有的模式與慣例
- 描繪元件之間的相依關係
- 記下風險與未知數

**規劃期間不要寫程式碼。** 產出是存到 `tasks/plan.md` 的計畫文件，以及記錄在任務清單目標的任務清單（見〈產出檔案〉；預設 `tasks/todo.md`），不是實作。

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

每個任務遵循這個結構，無論它是寫進 markdown 任務清單，還是成為外部 tracker 裡的一個項目（見〈產出檔案〉）：

```markdown
## Task [N]: [簡短的描述性標題]

**Description:** 一段話說明這個任務要達成什麼。

**Acceptance criteria:**
- [ ] [具體、可測試的條件]
- [ ] [具體、可測試的條件]

**Verification:**
- [ ] 測試通過：[該儲存庫的單一測試指令]
- [ ] Build 成功：[該儲存庫的 build 指令]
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

在任務清單目標中加上明確的檢查點：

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

- **計畫文件：** 實作計畫存到 `tasks/plan.md`。這一律是 markdown 檔——設計決策、風險與待解問題，沒辦法乾淨地對應到 tracker 的個別 issue。
- **任務清單：** 把每個任務記錄在**任務清單目標**（定義見下方）。

`tasks/` 目錄不存在就建立。

**絕不覆寫未完成的計畫。** 寫入 `tasks/plan.md` 或 `tasks/todo.md` 之前，先檢查它們是否已經存在、而且還有未勾選的任務：

- 同一份工作重新規劃（使用者要求修訂或延伸這份計畫）→ 就地更新既有檔案。
- 不同的工作 → **停下來問。** 未勾選的任務可能正在另一個 session 裡建置到一半。不要自行刪除、覆寫或重新命名既有檔案；把衝突攤開，讓使用者決定（先完成舊計畫、明確捨棄它，或告訴你新計畫該放哪裡）。

同一條規則也適用於外部的任務清單目標：絕不要為了騰出空間給新項目，而批次關閉或刪除另一份計畫仍開啟的 tracker 項目。

### 任務清單目標

任務清單目標是記錄任務與檢查點的地方。它只在這裡定義一次；本 skill 其他提到它的地方都以此為準。

- **預設：`tasks/todo.md`，一份 checklist 形式的 markdown 檔。** 這是 `/build` 指令與其他下游工具預期的慣例。除非專案另有說明，否則就用它。
- **外部 tracker：** 如果專案的 agent 規則（`CLAUDE.md`、`AGENTS.md` 等）或使用者指定了 issue tracker（例如 GitHub Issues、Jira、Linear、`bd`/beads），就為每個任務建立一個 tracker 項目，而不是寫 `tasks/todo.md`。把步驟 4 的結構對應到 tracker 的欄位：驗收條件與驗證步驟放在項目內文，相依關係用 tracker 的連結機制（`bd dep add`、「blocked by」等）。步驟 5 的檢查點也記錄成 tracker 項目；如果 tracker 沒有自然對應的東西，就在計畫文件裡寫成 checklist。

使用外部 tracker 時，在 `tasks/plan.md` 註明（例如「Tasks tracked in Linear project FOO」），讓下游步驟與未來的 session 知道該去哪裡找；計畫文件的 Task List 區段則維持為 tracker 項目 ID 或連結的有序索引，而不是重複一份 checklist。

## 計畫文件範本

```markdown
# Implementation Plan: [功能／專案名稱]

Source spec: [產生這份計畫所依據的規格路徑，例如 SPEC.md 或 SPEC-<change>.md；沒有規格就省略]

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

當任務放在外部 tracker 時，上面的 Task List 區段要維持為 tracker 項目 ID 或連結的有序索引，而不是重複一份 checklist。

## 平行化機會

當有多個 agent 或 session 可用時：

- **可安全平行化：** 彼此獨立的功能切片、已實作功能的測試、文件
- **必須循序：** 資料庫 migration、共享狀態的變更、相依鏈
- **需要協調：** 共用 API 契約的功能（先定契約，再平行化）

## 常見的自我合理化

| 合理化說法 | 實際情況 |
|---|---|
| 「我邊做邊想」 | 這就是一團亂麻和重工的由來。10 分鐘的規劃省下數小時。 |
| 「任務很明顯啊」 | 還是寫下來。明確的任務會讓隱藏的相依和被遺忘的邊界案例浮現。 |
| 「規劃是額外負擔」 | 規劃就是任務本身。沒有計畫的實作只是打字。 |
| 「我全都記在腦子裡」 | Context window 是有限的。寫下來的計畫能撐過 session 邊界與壓縮。 |
| 「舊的 `tasks/plan.md` 過時了，我直接換掉就好」 | 未勾選的任務可能正在另一個 session 裡建置到一半。覆寫它們會毀掉別處都不存在的工作狀態。停下來問。 |

## 警訊

- 沒有書面任務清單就開始實作
- `tasks/plan.md` 或 `tasks/todo.md` 裡還有屬於不同工作的未勾選任務，卻沒問過就覆寫
- 專案已指定外部 tracker，卻還是寫 `tasks/todo.md`（或把任務分散在兩邊）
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
- [ ] 任務已記錄在任務清單目標（預設 `tasks/todo.md`）
- [ ] 沒有在未經使用者明確確認的情況下，覆寫任何先前就存在的未完成計畫
- [ ] 沒有任務觸及超過約 5 個檔案
- [ ] 主要階段之間設有檢查點
- [ ] 計畫已由人審查並核准

## 延伸閱讀

驗收條件是逐任務的，回答「我們做的東西對嗎？」。它們架在全專案的 Definition of Done 之上——那是每個任務在算數之前都必須跨過的固定標準。見 `references/shared/definition-of-done.md`。
