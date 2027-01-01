---
name: incremental-implementation
description: 以薄而可驗證的切片，增量交付變更。Use when implementing any feature or change that touches more than one file, or when picking up the next task from a plan. Use when rolling a change out behind a feature flag, when you're about to write a large amount of code at once, or when a task feels too big to land in one step.
---

# 增量式實作

## 概觀

以薄的垂直切片逐步建置——實作一小塊、測試、驗證，然後再擴展。避免一口氣把整個功能實作完。每個增量都應讓系統停留在可運作、可測試的狀態。這是讓大型功能變得可駕馭的執行紀律。

## 使用時機

- 實作任何跨多個檔案的變更
- 依照任務拆解建置新功能
- 重構既有程式碼
- 任何你忍不住想在跑測試前一口氣寫超過約 100 行程式碼的時候

**不適用時機：** 單一檔案、單一函式、範圍本來就已經最小的變更。

## 增量循環

```
┌──────────────────────────────────────┐
│                                      │
│   Implement ──→ Test ──→ Verify ──┐  │
│       ▲                           │  │
│       └───── Commit ◄─────────────┘  │
│              │                       │
│              ▼                       │
│          Next slice                  │
│                                      │
└──────────────────────────────────────┘
```

每個切片依序：

1. **實作**最小但完整的一塊功能
2. **測試**——執行測試套件（沒有測試就先寫一個）
3. **驗證**——確認這個切片如預期運作（測試通過、build 成功、手動檢查）
4. **Commit**——用描述清楚的訊息保存進度（atomic commit 的原則見 `git-workflow-and-versioning`）
5. **進入下一個切片**——接續前進，不要重來

## 切片策略

### 垂直切片（優先採用）

一次打通技術堆疊的一條完整路徑：

```
Slice 1: 建立任務（DB + API + 基本 UI）
    → 測試通過，使用者可以透過 UI 建立任務

Slice 2: 列出任務（查詢 + API + UI）
    → 測試通過，使用者可以看到自己的任務

Slice 3: 編輯任務（更新 + API + UI）
    → 測試通過，使用者可以修改任務

Slice 4: 刪除任務（刪除 + API + UI + 確認機制）
    → 測試通過，完整 CRUD 完成
```

每個切片都交付可運作的端對端功能。

### 契約先行切片（Contract-First）

當後端與前端需要平行開發時：

```
Slice 0: 定義 API 契約（型別、介面、OpenAPI spec）
Slice 1a: 依契約實作後端 + API 測試
Slice 1b: 依契約用相符的 mock 資料實作前端
Slice 2: 整合並做端對端測試
```

### 風險先行切片（Risk-First）

先處理風險最高、最不確定的部分：

```
Slice 1: 證明 WebSocket 連線可行（風險最高）
Slice 2: 在已驗證的連線上建置即時任務更新
Slice 3: 加入離線支援與重新連線
```

如果 Slice 1 失敗，你會在投入 Slice 2、3 之前就發現。

## 實作規則

### 規則 0：簡單優先

動手寫任何程式碼前，先問：「能解決問題的最簡單做法是什麼？」

寫完程式碼後，用這些檢查點審視：
- 這段能不能用更少行數完成？
- 這些抽象化值回它們帶來的複雜度嗎？
- 一位 staff engineer 看到會不會說「你為什麼不直接……」？
- 我是在為假想的未來需求做設計，還是為眼前的任務？

```
SIMPLICITY CHECK:
✗ 為了一個通知做出帶 middleware pipeline 的泛用 EventBus
✓ 一個簡單的函式呼叫

✗ 為兩個相似元件套用抽象工廠模式
✓ 兩個直白的元件加上共用的工具函式

✗ 為三張表單做出設定驅動的 form builder
✓ 三個表單元件
```

三行相似的程式碼，勝過一個過早的抽象化。先實作天真但明顯正確的版本；等正確性經測試證明之後才做最佳化。

### 規則 0.5：範圍紀律

只動任務需要的東西。

不要：
- 「順手清理」變更範圍旁邊的程式碼
- 在你沒有要修改的檔案裡重整 import
- 移除你沒有完全理解的註解
- 因為「看起來有用」就加規格外的功能
- 在只是讀取的檔案裡順手翻新語法

如果你注意到任務範圍外有值得改進的地方，記下來——不要動手修：

```
NOTICED BUT NOT TOUCHING:
- src/utils/format.ts 有一個未使用的 import（與本任務無關）
- auth middleware 的錯誤訊息可以更清楚（另開任務）
→ 需要我為這些建任務嗎？
```

### 規則 1：一次只做一件事

每個增量只改一件邏輯上的事。不要混雜關注點：

**壞例子：** 一個 commit 同時新增元件、重構既有元件、又更新 build 設定。

**好例子：** 三個獨立的 commit——一個變更一個。

### 規則 2：保持可編譯

每個增量完成後，專案必須能 build、既有測試必須通過。不要讓程式碼庫在切片之間處於壞掉的狀態。

### 規則 3：未完成的功能用 feature flag

如果功能還沒準備好給使用者，但你需要先合併增量：

```typescript
// 進行中功能的 feature flag
const ENABLE_TASK_SHARING = process.env.FEATURE_TASK_SHARING === 'true';

if (ENABLE_TASK_SHARING) {
  // 新的分享 UI
}
```

這讓你能把小增量合併進主分支，而不把未完成的工作曝露給使用者。

### 規則 4：安全的預設值

新程式碼應預設採取安全、保守的行為：

```typescript
// 安全：預設停用，需明確啟用
export function createTask(data: TaskInput, options?: { notify?: boolean }) {
  const shouldNotify = options?.notify ?? false;
  // ...
}
```

### 規則 5：對 rollback 友善

每個增量都應能獨立還原（revert）：

- 加法式的變更（新檔案、新函式）容易還原
- 對既有程式碼的修改應最小化且聚焦
- 資料庫 migration 應有對應的 rollback migration
- 避免在同一個 commit 裡刪掉某個東西又補上替代品——拆開來做

## 與 agent 協作

指示 agent 進行增量式實作時：

```
「我們來實作計畫裡的 Task 3。

先只做資料庫 schema 變更和 API endpoint。
先不要動 UI——那是下一個增量的事。

實作完成後，執行這個儲存庫的測試與 build 指令，
確認沒有東西壞掉。」
```

對每個增量，明確說清楚什麼在範圍內、什麼不在。

## 增量檢查清單

每完成一個增量，用該儲存庫自己的指令確認（見 test-driven-development skill 的〈先摸清技術棧〉一節）：

- [ ] 這次變更只做一件事，而且做完整
- [ ] 所有既有測試仍然通過（該儲存庫的測試指令：`npm test`、`./gradlew test`、`pytest` 等等）
- [ ] Build 成功（該儲存庫的 build 指令）
- [ ] 型別檢查通過，前提是該技術棧有型別檢查（`npx tsc --noEmit`、`mypy` 等等）
- [ ] Linting 通過（該儲存庫的 lint 指令）
- [ ] 新功能如預期運作
- [ ] 變更已用描述清楚的訊息 commit

**注意：** 每個驗證指令，在變更可能影響它時才執行。成功跑過一次之後，除非程式碼又改了，不要重複同一個指令——對沒變的程式碼重跑不會帶來任何新資訊。

## 常見的自我合理化

| 合理化說法 | 實際情況 |
|---|---|
| 「我最後再一起測」 | Bug 會複利成長。Slice 1 的 bug 會讓 Slice 2–5 全都是錯的。每個切片都要測。 |
| 「一次做完比較快」 | *感覺*比較快——直到某處壞掉，你在 500 行變更裡找不到禍首。 |
| 「這些變更太小，不值得分開 commit」 | 小 commit 是免費的。大 commit 藏 bug，還讓 rollback 很痛苦。 |
| 「feature flag 之後再加」 | 功能沒完成就不該讓使用者看到。現在就加 flag。 |
| 「這個重構夠小，可以順便一起做」 | 重構混進功能變更，兩者都變得更難 review、更難除錯。分開做。 |
| 「保險起見再跑一次 build」 | 成功跑過之後，程式碼沒變就重跑同一個指令毫無意義。之後有改動再跑，不是為了求安心而跑。 |

## 警訊

- 寫了超過 100 行程式碼還沒跑過測試
- 單一增量裡混了多個不相關的變更
- 「讓我順便快速加一下這個」的範圍膨脹
- 為了趕進度跳過測試／驗證步驟
- 增量之間 build 或測試是壞的
- 大量未 commit 的變更持續累積
- 在第三個使用案例出現之前就先蓋抽象層
- 「反正都來了」就去動任務範圍外的檔案
- 為一次性操作建立新的工具檔案
- 程式碼完全沒改卻連續跑兩次同樣的 build／測試指令

## 驗證

完成一項任務的所有增量後：

- [ ] 每個增量都個別測試並 commit 過
- [ ] 完整測試套件通過
- [ ] Build 乾淨
- [ ] 功能依規格端對端運作
- [ ] 沒有殘留未 commit 的變更

## 延伸閱讀

逐增量驗證是局部檢查。在宣告任務完成之前，還要以全專案的 Definition of Done 作最終把關——那是每個增量無論任務為何都必須達到的固定標準。見 `references/shared/definition-of-done.md`。
