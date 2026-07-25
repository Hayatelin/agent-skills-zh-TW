---
name: spec-driven-development
description: 先寫規格再寫程式。Use when starting a new project, feature, or significant change and no specification exists yet. Use when requirements are unclear, ambiguous, or only exist as a vague idea.
---

# Spec-Driven Development

## 概觀

在寫任何程式碼之前，先寫一份結構化的規格。規格是你與人類工程師之間共享的唯一真實來源（source of truth）——它定義了我們要做什麼、為什麼要做，以及怎樣才算做完。沒有規格就寫程式，等於在猜。

## 使用時機

- 開始一個新專案或新功能
- 需求含糊或不完整
- 這次改動會動到多個檔案或模組
- 你正要做出一個架構決策
- 這個任務實作起來會超過 30 分鐘

**不該用的時機：** 單行修正、錯字訂正，或需求本身毫無歧義且自成一體的改動。

## 帶閘門的工作流

Spec-driven development 有四個階段。目前階段沒通過驗證前，不要推進到下一階段。

```
SPECIFY ──→ PLAN ──→ TASKS ──→ IMPLEMENT
   │          │        │          │
   ▼          ▼        ▼          ▼
 Human      Human    Human      Human
 reviews    reviews  reviews    reviews
```

### 階段 1：Specify（訂規格）

從高層次的願景開始。持續向人類提出釐清問題，直到需求具體為止。

**立刻攤開你的假設。** 在寫任何規格內容之前，先列出你正在假設什麼：

```
ASSUMPTIONS I'M MAKING:
1. 這是一個 web 應用程式（不是原生行動 app）
2. 身分驗證使用 session-based cookies（不是 JWT）
3. 資料庫是 PostgreSQL（根據既有的 Prisma schema 推斷）
4. 只支援現代瀏覽器（不含 IE11）
→ 現在就糾正我，否則我會照這些假設進行。
```

不要默默地把含糊的需求自行補完。規格存在的全部目的，就是在程式碼寫下去*之前*把誤解攤開來——而假設正是最危險的一種誤解。

**規格文件要涵蓋以下六大核心區塊：**

1. **目標（Objective）** —— 我們在做什麼、為什麼做？使用者是誰？成功長什麼樣子？

2. **指令（Commands）** —— 完整可執行的指令連同 flag，不是只寫工具名稱。
   ```
   Build: npm run build
   Test: npm test -- --coverage
   Lint: npm run lint --fix
   Dev: npm run dev
   ```

3. **專案結構（Project Structure）** —— 原始碼放哪、測試放哪、文件放哪。
   ```
   src/           → 應用程式原始碼
   src/components → React 元件
   src/lib        → 共用工具函式
   tests/         → 單元測試與整合測試
   e2e/           → 端對端測試
   docs/          → 文件
   ```

4. **程式風格（Code Style）** —— 一段真實的程式碼片段展示你的風格，勝過三段文字描述。要包含命名慣例、格式規則，以及良好輸出的範例。

5. **測試策略（Testing Strategy）** —— 用什麼框架、測試放在哪、覆蓋率期望、哪一層測試負責哪類問題。

6. **邊界（Boundaries）** —— 三層制：
   - **一律照做：** commit 前跑測試、遵循命名慣例、驗證輸入
   - **先問再做：** 資料庫 schema 變更、新增相依套件、修改 CI 設定
   - **絕不能做：** commit 機密資訊、修改 vendor 目錄、未經核准就移除失敗的測試

**規格範本：**

```markdown
# Spec: [Project/Feature Name]

## Objective
[我們要做什麼、為什麼做。使用者故事或驗收條件。]

## Tech Stack
[框架、語言、關鍵相依套件與版本]

## Commands
[Build、test、lint、dev —— 完整指令]

## Project Structure
[目錄結構與說明]

## Code Style
[範例片段 + 關鍵慣例]

## Testing Strategy
[框架、測試位置、覆蓋率要求、測試層級]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Success Criteria
[怎樣才算做完 —— 具體、可測試的條件]

## Open Questions
[任何尚未解決、需要人類拍板的事項]
```

**把指示重新表述成成功條件。** 收到含糊的需求時，把它翻譯成具體條件：

```
REQUIREMENT：「把 dashboard 變快一點」

REFRAMED SUCCESS CRITERIA:
- 4G 連線下 dashboard 的 LCP < 2.5s
- 初始資料載入在 500ms 內完成
- 載入過程沒有版面位移（CLS < 0.1）
→ 這些是正確的目標嗎？
```

這樣你才能朝著明確目標反覆迭代、重試、解決問題，而不是在猜「更快」到底是什麼意思。

### 階段 2：Plan（規劃）

拿著通過驗證的規格，產出一份技術實作計畫：

1. 找出主要元件以及它們之間的相依關係
2. 決定實作順序（什麼必須先做出來）
3. 記下風險與緩解策略
4. 分辨哪些可以平行進行、哪些必須依序處理
5. 定義各階段之間的驗證檢查點

> 上述步驟背後的相依圖繪製與垂直切片手法，請遵循 `planning-and-task-breakdown`，那份才是正式來源。上面的條列只是輕量摘要；兩者若有出入，以 `planning-and-task-breakdown` 為準。
>
> **輸出慣例：** 依照 `/plan` 指令的慣例，把計畫存到 `tasks/plan.md`、任務清單存到 `tasks/todo.md`。若 `tasks/` 不存在就建立它。下游指令（`/build` 等）預期會用到這些路徑。

計畫必須是可審查的：人類讀完後能夠說「對，方向沒錯」或「不對，把 X 改掉」。

### 階段 3：Tasks（拆任務）

把計畫拆成離散、可實作的任務：

- 每個任務應能在一次專注的 session 內完成
- 每個任務都有明確的驗收條件
- 每個任務都包含一個驗證步驟（測試、build、人工檢查）
- 任務依相依關係排序，不是依主觀認定的重要性
- 任何任務都不該需要改動超過約 5 個檔案

> 完整的任務規模拿捏與相依排序手法請遵循 `planning-and-task-breakdown`，那份才是正式來源。下面的範本只是輕量的內嵌版本；兩者若有出入，以 `planning-and-task-breakdown` 為準。

**任務範本：**
```markdown
- [ ] Task: [描述]
  - Acceptance: [完成時必須成立的條件]
  - Verify: [如何確認 —— 測試指令、build、人工檢查]
  - Files: [會動到哪些檔案]
```

### 階段 4：Implement（實作）

一次執行一個任務，遵循 `skills/incremental-implementation/SKILL.md`（`incremental-implementation`）與 `skills/test-driven-development/SKILL.md`（`test-driven-development`）。用 `skills/context-engineering/SKILL.md`（`context-engineering`）在每個步驟載入對的規格章節與原始碼檔案，而不是把整份規格灌進 agent。

## 讓規格保持活著

規格是活文件，不是一次性的產出物：

- **決策改變時就更新** —— 如果你發現資料模型需要調整，先更新規格，再實作。
- **範圍改變時就更新** —— 新增或砍掉的功能都要反映到規格裡。
- **把規格 commit 進去** —— 規格應該和程式碼一起進版本控制。
- **在 PR 裡引用規格** —— 每個 PR 都連回它所實作的那個規格章節。

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「這很簡單，不需要規格」 | 簡單任務不需要*長*規格，但仍然需要驗收條件。兩行的規格也是規格。 |
| 「我寫完程式再補規格」 | 那叫文件，不叫規格。規格的價值在於強迫你在寫程式*之前*就想清楚。 |
| 「寫規格會拖慢進度」 | 花 15 分鐘寫規格，可以省下好幾小時的重工。花 15 分鐘走瀑布式，勝過花 15 小時除錯。 |
| 「反正需求本來就會變」 | 所以規格才是活文件。過時的規格仍然勝過沒有規格。 |
| 「使用者知道自己要什麼」 | 就算是講得很清楚的需求，也藏著隱含假設。規格的作用就是把這些假設攤開。 |

## 危險訊號

- 沒有任何書面需求就開始寫程式
- 在釐清「做完」的定義之前就問「我可以直接開始做了嗎？」
- 實作任何規格或任務清單裡都沒提到的功能
- 做出架構決策卻沒有留下文件
- 因為「要做什麼很明顯」而跳過規格

## 驗證

進入實作階段之前，確認：

- [ ] 規格涵蓋了全部六大核心區塊
- [ ] 人類已經審查並核准規格
- [ ] 成功條件具體且可測試
- [ ] 邊界（一律照做／先問再做／絕不能做）已定義
- [ ] 規格已存成 repo 裡的檔案
