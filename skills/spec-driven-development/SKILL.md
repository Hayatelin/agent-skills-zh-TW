---
name: spec-driven-development
description: 先寫規格再寫程式。Use when starting a new project, feature, or significant change and no specification exists yet. Use when drafting a PRD or requirements document with objectives and scope, or when requirements are unclear, ambiguous, or only exist as a vague idea. Use when a single requirement spans several independently testable capabilities and needs decomposing into a capability map of modules before specifying. Use when evolving a shipped spec — scoping a V1, deferring ideas to a V2 backlog, or writing a follow-up spec for a change to an existing feature.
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

Spec-driven development 有四個階段，前面另有一道範圍檢查（階段 0），只有在單一請求綑綁了多個可獨立測試的能力時才啟動。目前階段沒通過驗證前，不要推進到下一階段。

```
SPECIFY ──→ PLAN + TASKS ──→ IMPLEMENT
   │             │               │
   ▼             ▼               ▼
 Human         Human           Human
 reviews       reviews         reviews
```

### 階段 0：Scope Check（範圍檢查）

大多數請求只描述一項能力。如果這次也是，就跳過這個階段，直接進入 Specify —— 階段 0 是為例外而設，不是常規，它不會替單一能力的功能加上任何層級。

**偵測。** 當單一需求綑綁了多個可獨立測試的能力時，先拆解再訂規格：

- 需求點名了不同的能力，各有自己的使用方或資料（例如 identity、billing、notifications、reporting）
- 驗收條件聚成幾組，可以分開出貨、分開驗證
- 其中一項能力可以砍掉或替換，而不必改寫其他能力的需求

**寫任何規格之前，先提出一份能力地圖（capability map）。** 要小、要可審查 —— 一張模組表加上建置順序，不是專案計畫：

```markdown
# Capability Map: [Initiative Name]

| Module id | Responsibility | Depends on |
|---|---|---|
| identity | 帳號、session、SSO | — |
| billing | 方案、發票、付款 | identity |
| notifications | Email 與 webhook 的 fan-out | identity |
| reporting | 用量 dashboard | billing, notifications |

Build order: identity → billing, notifications → reporting
```

- **穩定的模組 id。** 用 kebab-case，選定一次，整個計畫進行中都不改名。規格、計畫與下游指令都用這些 id 選取工作，而不是去猜哪一份規格正在生效。
- **相依有方向，不能有循環。** 箭頭只指向一邊。如果兩個模組互相需要對方，它們就是同一個模組。
- **介面位於邊界上。** 地圖記錄 `billing` 相依於 `identity`；兩者之間的契約則寫在提供方模組的規格裡（如何設計契約，見 `api-and-interface-design`）。

**地圖和每個階段一樣有閘門。** 在寫任何模組規格之前，由人類審查模組邊界、相依方向與建置順序。地圖弄錯的代價很高；審查十行字的代價不高。

**接著逐一對每個模組遞迴。** 依相依順序，對每個模組跑一遍 Specify → Plan → Tasks → Implement。每個模組都有自己的規格，範圍限於該模組的目標、邊界與成功條件。把核准的地圖存成 `spec/capability-map.md`，各模組的規格則一起放在 `spec/`，以模組 id 命名（`spec/SPEC-identity.md`、`spec/SPEC-billing.md`）—— `/build` 本來就接受 `spec/` 底下的規格，根目錄也能保持整潔 —— 目前有哪些規格，以地圖為索引，不是靠猜檔名。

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
   Lint: npm run lint -- --fix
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
# Spec: [Project/Feature Name] — V[N]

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

## Out of Scope (Deferred)
[明確排除在這一版之外的想法 —— 也就是 V2 backlog。每項一行：是什麼、為什麼延後。]

## Open Questions
[任何尚未解決、需要人類拍板的事項]
```

**外部規格工具：** 這套工作流不綁定格式。如果專案已經在用 OpenSpec 或其他規格系統，就沿用該系統的產出物格式與存放慣例，不要另外建立一份重複的 `SPEC.md`。釐清、內容與核准的閘門由這個 skill 負責；核准後的規格以什麼形式呈現，由外部工具負責。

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

**寫完規格就停下來（CRITICAL）。** 規格一存檔：

1. 摘要規格內容，並列出所有 Open Questions。
2. 請人類核准，或提出修改要求。
3. **立刻結束你這一輪（STOP YOUR TURN IMMEDIATELY）。** 不要在這一輪開始階段 2、呼叫 `planning-and-task-breakdown` 或寫程式碼。人類在之後的輪次核准規格後，才開始規劃。

### 階段 2：Plan（規劃）

拿著通過驗證的規格，產出一份技術實作計畫：

1. 找出主要元件以及它們之間的相依關係
2. 決定實作順序（什麼必須先做出來）
3. 記下風險與緩解策略
4. 分辨哪些可以平行進行、哪些必須依序處理
5. 定義各階段之間的驗證檢查點

> 上述步驟背後的相依圖繪製與垂直切片手法，請遵循 `planning-and-task-breakdown`，那份才是正式來源。上面的條列只是輕量摘要；兩者若有出入，以 `planning-and-task-breakdown` 為準。
>
> **輸出慣例：** 把計畫存到 `tasks/plan.md`，任務清單則記錄在 `planning-and-task-breakdown` 所定義的任務清單目標（預設 `tasks/todo.md`；專案也可以改指定外部的 tracker）。若 `tasks/` 不存在就建立它。下游指令（`/build` 等）預期會用到這些預設值。

計畫必須是可審查的：人類讀完後能夠說「對，方向沒錯」或「不對，把 X 改掉」。

階段 2 與階段 3 共用一次審查：把計畫和任務清單一起呈上，等核准後才進入階段 4。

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

## 規格演進：V1 範圍界定與後續變更

一份規格描述的是工作的一個版本。新想法與出貨後的變更不會撐大它 —— 它們排在它後面。

### 明確界定每個版本的範圍

在標題標明規格所描述的版本（`# Spec: Invoice Pipeline — V1`）。已出貨的增量併回規格時，就把版本往上加 —— 標籤永遠說明這份規格描述的是系統的哪個版本，也讓「那是 V2 的想法」成為客觀判定，而不是做到一半的臨場判斷。

在 Specify 階段，進不了這一版的想法放到 **Out of Scope (Deferred)** 之下 —— 記下來，不會遺失。這讓 V1 的邊界可以真正執行：實作期間，凡是不在規格需求裡的都算範圍外，即使它就寫在同一個檔案的 Deferred 底下。做到一半冒出想法時，先停放到 Deferred 清單，然後繼續做；重新界定範圍發生在版本與版本之間，不是在版本進行中。

### 後續變更要有增量規格（delta spec）

規格一旦出貨，新的需求 —— 更換儲存引擎、用 OCR 取代人工步驟、把延後的 V2 項目提上來 —— 都要有自己的一份小規格，而不是直接手改已出貨的那份。增量規格只涵蓋有變的部分：

```markdown
# Spec Delta: [Change Name]

Status: proposed

## Objective
[這次變更是什麼、為什麼做。實作的是哪個延後項目或新需求。]

## Current Behavior
[目前的狀況 —— 連到原規格的相關章節。]

## New Behavior
[變更後會成立的事。]

## Success Criteria
[具體、可測試的條件 —— 包括哪些事*不可以*改變。]

## Boundaries
[只寫與原規格邊界的差異；其餘一律繼承。]
```

把它存在原規格旁邊（例如 `SPEC.md` 旁邊的 `SPEC-postgres-migration.md`），並走同一套帶閘門的工作流：先人類審查，再規劃、拆任務、實作。下游指令認得這個慣例 —— `/build auto` 接受根目錄的 `SPEC-<change>.md` 作為後續變更的規格，並在它的乾淨基準線檢查中把它視為規劃產出物。一份增量規格只放一項變更 —— 這樣每一輪規劃／建置都小而可審查。

變更出貨後，把結果併回原規格（依照〈讓規格保持活著〉），讓它繼續作為現況的唯一真實來源，並把增量規格的 `Status:` 那一行改成 `Status: implemented`，標示為已實作。原規格永遠描述目前的系統；增量規格描述的是轉變過程。

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「這很簡單，不需要規格」 | 簡單任務不需要*長*規格，但仍然需要驗收條件。兩行的規格也是規格。 |
| 「我寫完程式再補規格」 | 那叫文件，不叫規格。規格的價值在於強迫你在寫程式*之前*就想清楚。 |
| 「寫規格會拖慢進度」 | 花 15 分鐘寫規格，可以省下好幾小時的重工。花 15 分鐘走瀑布式，勝過花 15 小時除錯。 |
| 「反正需求本來就會變」 | 所以規格才是活文件。過時的規格仍然勝過沒有規格。 |
| 「使用者知道自己要什麼」 | 就算是講得很清楚的需求，也藏著隱含假設。規格的作用就是把這些假設攤開。 |
| 「這個想法很好，我把它併進目前的規格」 | 做到一半擴大範圍，V1 就是這樣延誤的。把它停放到 Out of Scope (Deferred) —— 記下來，又不會撐大目前這一輪。 |
| 「這個功能已經有規格了，我直接改它就好」 | 已出貨的規格描述的是現況。增量規格讓這次變更可以單獨審查；原規格在變更出貨之後才更新，不是之前。 |
| 「這是一個大功能，拆開是額外負擔」 | 如果驗收條件聚成幾個可獨立測試的群組，單一巨型規格會迫使每個下游任務都要對整份契約做推理。十行的能力地圖是便宜的替代方案。 |
| 「我在規劃時再拆解」 | 規劃是在一份規格之內切任務。到那時，過大的產出物已經存在 —— 模組邊界與相依方向必須在寫規格之前決定，不是之後。 |

## 危險訊號

- 沒有任何書面需求就開始寫程式
- 在釐清「做完」的定義之前就問「我可以直接開始做了嗎？」
- 實作任何規格或任務清單裡都沒提到的功能
- 做出架構決策卻沒有留下文件
- 因為「要做什麼很明顯」而跳過規格
- 實作途中 V1 需求不斷增加，因為新想法被直接寫進規格
- 改動已出貨的功能卻沒有為這次變更寫規格，理由是「這個功能已經有規格了」
- 在同一輪裡寫完規格又開始規劃或寫程式碼
- 一份規格的需求橫跨多個可獨立測試的能力
- 因為事前沒有核准能力地圖，模組邊界或建置順序在實作期間被默默決定

## 驗證

進入實作階段之前，確認：

- [ ] 規格涵蓋了全部六大核心區塊（指完整規格；增量規格只涵蓋變更影響到的區塊 —— 至少要有目標、成功條件與邊界差異 —— 其餘繼承自原規格）
- [ ] 人類已經審查並核准規格
- [ ] 規格存檔後該輪就結束；核准是在之後的輪次取得的
- [ ] 成功條件具體且可測試
- [ ] 邊界（一律照做／先問再做／絕不能做）已定義
- [ ] 規格已存成 repo 裡的檔案
- [ ] 從這一版砍掉的想法都記在 Out of Scope (Deferred) 之下，沒有默默丟掉，也沒有默默納入
- [ ] 如果這是對已出貨規格的變更，它是一份引用原規格的增量規格，不是重寫原規格
- [ ] 如果請求綑綁了多個可獨立測試的能力，在寫任何模組規格之前，能力地圖（模組 id、相依方向、建置順序）已獲核准
- [ ] 每份模組規格都能追溯到已核准地圖裡的某個模組 id
