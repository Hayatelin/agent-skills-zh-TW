---
name: git-workflow-and-versioning
description: 建立有紀律的 git 工作流程。任何程式碼變更都適用。適用於 commit、開分支、解衝突、把凌亂工作目錄裡未 commit 的成果拆成乾淨的原子化 commit、開啟或審查 pull request（PR）、push 到遠端，或需要把工作組織成多條平行進行的工作流時。也適用於發版、決定語意化版本號要跳哪一級、打 tag 或撰寫 changelog。被要求為某個變更撰寫 commit 訊息或 changelog 條目，或把一個變更拆成多個 commit 時也適用，即使 diff 是直接貼在對話裡、訊息看起來照著寫就好。Use when making any code change. Use when committing, branching, resolving conflicts, splitting uncommitted work in a messy working tree into clean atomic commits, opening or reviewing a pull request (PR), pushing to a remote, or when you need to organize work across multiple parallel streams. Use when cutting a release, choosing a semantic version bump, tagging, or writing a changelog. Use when asked to write a commit message or a changelog entry for a change, or to split a change into commits, even when the diff is pasted inline and the message seems easy to write from it.
---

# Git 工作流程與版本管理

## 總覽

Git 是你的安全網。把 commit 當存檔點、branch 當沙盒、history 當文件。在 AI agent 高速產出程式碼的時代，有紀律的版本控制正是讓變更保持可管理、可審查、可回復的機制。

## 使用時機

隨時。每一次程式碼變更都要走 git。

## 核心原則

### 主幹開發（Trunk-Based Development，建議採用）

讓 `main` 隨時可部署。在短命的 feature branch 上工作，1-3 天內就 merge 回去。長壽的開發分支是隱藏成本——它們會發散、製造 merge 衝突、拖延整合。DORA 的研究一再顯示，主幹開發與高績效工程團隊高度相關。

```
main ──●──●──●──●──●──●──●──●──●──  (隨時可部署)
        ╲      ╱  ╲    ╱
         ●──●─╱    ●──╱    ← 短命 feature branch（1-3 天）
```

這是建議的預設做法。採用 gitflow 或長壽分支的團隊，可以把這些原則（原子化 commit、小變更、有意義的訊息）套到自己的分支模型上——commit 紀律比具體的分支策略更重要。

- **開發分支是成本。** 分支每多活一天，就多累積一天的 merge 風險。
- **Release branch 可以接受。** 當你需要在 main 繼續前進的同時穩定一個 release 時。
- **Feature flag 勝過長壽分支。** 未完成的功能寧可藏在 flag 後面部署出去，也不要在分支上放好幾週。

### 1. 早 commit、常 commit

每完成一個小增量就 commit 一次。不要累積大量未 commit 的變更。

```
工作模式：
  實作一小塊 → 測試 → 驗證 → Commit → 下一塊

而不是：
  全部做完 → 祈禱能動 → 一個巨型 commit
```

Commit 就是存檔點。如果下一個變更弄壞了東西，你可以立刻回到上一個已知良好的狀態。

### 2. 原子化 commit

每個 commit 只做一件邏輯上完整的事：

```
# 好：每個 commit 各自獨立完整
git log --oneline
a1b2c3d Add task creation endpoint with validation
d4e5f6g Add task creation form component
h7i8j9k Connect form to API and add loading state
m1n2o3p Add task creation tests (unit + integration)

# 不好：什麼都混在一起
git log --oneline
x1y2z3a Add task feature, fix sidebar, update deps, refactor utils
```

### 3. 有意義的訊息

Commit 訊息要解釋*為什麼*，不只是*做了什麼*：

```
# 好：解釋意圖
feat: add email validation to registration endpoint

Prevents invalid email formats from reaching the database.
Uses Zod schema validation at the route handler level,
consistent with existing validation patterns in auth.ts.

# 不好：只描述 diff 一看就知道的事
update auth.ts
```

**格式：**
```
<type>: <short description>

<optional body explaining why, not what>
```

**類型：**
- `feat` — 新功能
- `fix` — 修 bug
- `refactor` — 既不修 bug 也不加功能的程式碼變更
- `test` — 新增或更新測試
- `docs` — 純文件
- `chore` — 工具、相依套件、設定

### 4. 關注點分離

不要把排版變更和行為變更混在一起，也不要把重構和新功能混在一起。每種變更都應該是獨立的 commit——最好也是獨立的 PR：

```
# 好：關注點分離
git commit -m "refactor: extract validation logic to shared utility"
git commit -m "feat: add phone number validation to registration"

# 不好：混在一起
git commit -m "refactor validation and add phone number field"
```

**重構和功能開發要分開。** 一個重構變更和一個功能變更是兩個不同的變更——分開提交。這讓每個變更都更容易審查、回復，也更容易在歷史中理解。小型清理（例如改個變數名）可以視 reviewer 的裁量併入功能 commit。

### 5. 控制變更大小

以每個 commit/PR 約 100 行為目標。超過約 1000 行的變更應該拆分。拆分策略見 `code-review-and-quality` 中的說明。

```
~100 行   → 容易審查、容易回復
~300 行   → 單一邏輯變更可接受的上限
~1000 行  → 拆成更小的變更
```

## 分支策略

### Feature branch

```
main (隨時可部署)
  │
  ├── feature/task-creation    ← 一個分支一個功能
  ├── feature/user-settings    ← 平行工作
  └── fix/duplicate-tasks      ← 修 bug
```

- 從 `main`（或團隊的預設分支）開分支
- 讓分支保持短命（1-3 天內 merge）——長壽分支是隱藏成本
- Merge 後刪除分支
- 未完成的功能優先用 feature flag，不要養長壽分支

### 分支命名

```
feature/<short-description>   → feature/task-creation
fix/<short-description>       → fix/duplicate-tasks
chore/<short-description>     → chore/update-deps
refactor/<short-description>  → refactor/auth-module
```

## 使用 Worktree

要讓多個 AI agent 平行工作，用 git worktree 同時跑多個分支：

```bash
# 建立 worktree，並各自開新的 feature branch
git worktree add -b feature/task-creation ../project-feature-a
git worktree add -b feature/user-settings ../project-feature-b

# 若是既有的分支，路徑要放在前面：
# git worktree add ../project-feature-a feature/task-creation

# 每個 worktree 是一個獨立目錄，各自掛著自己的分支
# 多個 agent 可以平行工作互不干擾
ls ../
  project/              ← main branch
  project-feature-a/    ← task-creation branch
  project-feature-b/    ← user-settings branch

# 完成後 merge 並清理
git worktree remove ../project-feature-a
```

好處：
- 多個 agent 可以同時做不同功能
- 不需要切換分支（每個目錄自帶分支）
- 某個實驗失敗，刪掉 worktree 就好——什麼都不會損失
- 變更在明確 merge 之前都是隔離的

## 存檔點模式

```
Agent 開始工作
    │
    ├── 做一個變更
    │   ├── 測試通過？ → Commit → 繼續
    │   └── 測試失敗？ → 回復到上一個 commit → 調查
    │
    ├── 再做一個變更
    │   ├── 測試通過？ → Commit → 繼續
    │   └── 測試失敗？ → 回復到上一個 commit → 調查
    │
    └── 功能完成 → 所有 commit 構成乾淨的歷史
```

這個模式保證你最多只損失一個增量的工作。如果 agent 開始暴走，`git reset --hard HEAD` 就能帶你回到上一個成功狀態。

## 變更摘要

每次修改之後，提供一份結構化摘要。這讓審查更容易、記錄範圍紀律，也讓意料之外的變更浮上檯面：

```
CHANGES MADE:
- src/routes/tasks.ts: Added validation middleware to POST endpoint
- src/lib/validation.ts: Added TaskCreateSchema using Zod

THINGS I DIDN'T TOUCH (intentionally):
- src/routes/auth.ts: Has similar validation gap but out of scope
- src/middleware/error.ts: Error format could be improved (separate task)

POTENTIAL CONCERNS:
- The Zod schema is strict — rejects extra fields. Confirm this is desired.
- Added zod as a dependency (72KB gzipped) — already in package.json
```

這個模式能及早抓到錯誤假設，並給 reviewer 一張清楚的變更地圖。「DIDN'T TOUCH」那一節尤其重要——它證明你守住了範圍紀律，沒有擅自展開大翻修。

## Commit 前檢查

當 status、diff 與歷史輸出是要給機器讀取時，使用 `references/shared/agent-first-clis.md` 裡穩定的 Git 格式與安全邊界。

每次 commit 之前：

```bash
# 1. 檢查你即將 commit 的內容
git diff --staged

# 2. 確保沒有機密資訊（只列出符合的檔名——只要有任何輸出，就要檢查那些檔案）
git diff --staged -i -G'password|secret|api_key|token' --name-only

# 3. 跑測試
npm test

# 4. 跑 lint
npm run lint

# 5. 跑型別檢查
npx tsc --noEmit
```

用 git hook 把這些自動化：

```json
// package.json（使用 lint-staged + husky）
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

## 處理生成檔案

- **只在專案預期時 commit 生成檔案**（例如 `package-lock.json`、Prisma migrations）
- **不要 commit** build 產物（`dist/`、`.next/`）、環境檔（`.env`）、IDE 設定（`.vscode/settings.json`，除非是團隊共用）
- **要有 `.gitignore`**，至少涵蓋：`node_modules/`、`dist/`、`.env`、`.env.local`、`*.pem`

## 用 Git 除錯

```bash
# 找出哪個 commit 引入了 bug
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# Git 會 checkout 中間點；在每個點跑測試逐步縮小範圍

# 查看最近改了什麼
git log --oneline -20
git diff HEAD~5..HEAD -- src/

# 找出某一行最後是誰改的
git blame src/services/task.ts

# 用關鍵字搜尋 commit 訊息
git log --grep="validation" --oneline
```

## 發版與版本管理

Commit 是*你*追蹤變更的方式；**版本**是你的*使用方*追蹤變更的方式。一旦有任何東西依賴你的程式碼——另一個團隊、一個發布出去的套件、一個已部署的 client——「main 上最新的」就不再足以回答「我現在跑的是什麼？升級安全嗎？」。版本號和 changelog 正是回答這個問題的契約。

### 語意化版本（Semantic Versioning）

只要有使用方，就用 `MAJOR.MINOR.PATCH` 標版本，讓數字自己說話：

```
  MAJOR  破壞性變更 — 使用方必須改程式碼才能升級
  MINOR  新功能、向後相容 — 可以安全升級
  PATCH  修 bug、向後相容 — 可以安全升級
```

版本號是一個承諾，所以程式碼要配得上它。一個改變了使用方所依賴行為的「patch」，其實是偽裝成小修的 major 變更（Hyrum's Law——見 `api-and-interface-design` skill）。不確定一個變更算不算破壞性時，就當它是；一次出乎意料的 major，遠比弄壞使用方便宜。

### 為 release 打 tag，讓 tag 成為唯一事實來源

Release 是歷史上一個不可變的點，不是一個會移動的分支。打上 tag，讓它永遠可以重現：

```bash
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin v1.4.0
```

版本號應從 tag 推導，而不是散落在各檔案裡手動改，這樣 artifact、tag 和 changelog 才永遠不會互相矛盾。

### 維護一份寫給人看的 changelog

Changelog 不是 `git log`。它是經過整理、面向使用方的回答：「改了什麼？我需要在意嗎？」——按 `Added / Changed / Fixed / Deprecated / Removed / Security` 分組，最新的放最上面，每一條都圍繞使用者影響來寫，而不是內部機制。

```markdown
## [1.4.0] - 2025-06-12
### Added
- Bulk task import via CSV
### Fixed
- Timezone drift in recurring task due dates
### Deprecated
- `GET /v1/tasks/all` — use the paginated `GET /v1/tasks` (removal in 2.0)
```

在做出變更的同一個變更裡順手寫下條目，趁影響還記憶猶新——不要等到發版時才從 commit 裡考古重建。破壞性變更要附上遷移說明和棄用緩衝期（遵循 `deprecation-and-migration` skill）；把 release 實際發出去是 `shipping-and-launch` skill 的工作——本節是餵給它的版本契約。

## 常見的合理化說詞

| 合理化說詞 | 現實 |
|---|---|
| 「功能做完我再 commit」 | 一個巨型 commit 無法審查、無法除錯、無法回復。每完成一塊就 commit。 |
| 「訊息不重要」 | 訊息就是文件。未來的你（和未來的 agent）需要知道改了什麼、為什麼改。 |
| 「之後再整個 squash」 | Squash 會摧毀開發脈絡。從一開始就維持乾淨的增量 commit。 |
| 「開分支很麻煩」 | 短命分支零成本，還能避免互相衝突的工作撞在一起。有問題的是長壽分支——1-3 天內 merge。 |
| 「這個變更之後再拆」 | 大變更更難審查、部署風險更高、更難回復。提交前拆，不是提交後。 |
| 「我不需要 .gitignore」 | 直到裝著 production 機密的 `.env` 被 commit 進去為止。立刻設好。 |
| 「只是小修，跳個 patch 就好」 | 看使用方能觀察到什麼。他們依賴的行為變了就是 major，跟 diff 大小無關。 |
| 「changelog 就是 commit log」 | Commit 是給你看的；changelog 是給使用方看的，按影響整理過。直接從原始 commit 生成只會把重點埋掉。 |
| 「發版時再寫 changelog」 | 到那時影響只能憑記憶重建，一半都不見了。條目要跟著變更一起寫。 |

## 警訊

- 大量未 commit 的變更持續累積
- Commit 訊息只寫「fix」、「update」、「misc」
- 排版變更和行為變更混在一起
- 專案沒有 `.gitignore`
- Commit 了 `node_modules/`、`.env` 或 build 產物
- 長壽分支與 main 嚴重發散
- 對共享分支 force push
- 破壞性變更以 minor 或 patch 版本號出貨
- Release 沒打 tag，或版本號手動改到和 tag 不同步
- 面向使用者的 release 沒有 changelog 條目，或 changelog 只是傾倒的 commit 訊息

## 驗證

每個 commit：

- [ ] Commit 只做一件邏輯上完整的事
- [ ] 訊息解釋為什麼，並遵循類型慣例
- [ ] Commit 前測試已通過
- [ ] Diff 中沒有機密資訊
- [ ] 沒有純排版變更混入行為變更
- [ ] `.gitignore` 涵蓋標準排除項

每個 release（任何有使用方的東西）：

- [ ] 版本跳級符合變更性質：破壞性 → major、新增功能 → minor、修 bug → patch
- [ ] Release 已打 tag，且版本號由 tag 推導、沒有手動改到不同步
- [ ] Changelog 有一條為此版本整理過、按影響分組、寫給人看的條目
