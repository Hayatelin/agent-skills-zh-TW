---
name: documentation-and-adrs
description: 記錄決策與文件，並偵測文件是否已偏離它所描述的程式碼。Use when you need to document an architecture decision (ADR) or the reasoning behind a design choice, when changing public APIs, shipping features, when docs may be stale or out of sync with the code they describe, when working out which module docs are still accurate, or when setting up a check so docs cannot silently go out of date again.
---

# 文件與 ADR

## 概觀

要記錄的是決策，不只是程式碼。最有價值的文件捕捉的是*為什麼*——導致某個決策的脈絡、限制與取捨。程式碼呈現*做了什麼*；文件解釋*為什麼這樣做*以及*考慮過哪些替代方案*。這些脈絡對未來在這個 codebase 工作的人和 agent 都不可或缺。

## 使用時機

- 做出重大架構決策
- 在多個相互競爭的做法之間抉擇
- 新增或變更公開 API
- 出貨一個改變使用者可見行為的功能
- 讓新團隊成員（或 agent）上手專案
- 發現自己一再解釋同一件事的時候

**不適用的時機：** 不要為顯而易見的程式碼寫文件。不要加只是複述程式碼的註解。不要為用完即丟的 prototype 寫文件。

## 架構決策紀錄（ADR）

ADR 記錄重大技術決策背後的推理，是你能寫的價值最高的文件。

### 何時該寫 ADR

- 選擇框架、程式庫或重大相依套件
- 設計資料模型或資料庫 schema
- 選定身分驗證策略
- 決定 API 架構（REST vs. GraphQL vs. tRPC）
- 在 build 工具、託管平台或基礎設施之間選擇
- 任何反悔代價高昂的決策

### 先比照既有慣例

建立 ADR 前，先檢視 repository 裡可得的脈絡，找出既定慣例——既有的 ADR、專案指示，以及 ADR 相關的設定或工具（例如 `.adr-dir` 檔）。既定慣例優先於下方的預設值。要比照：

- **位置與格式**——例如 `docs/adr/*.md`、`Documentation/Decisions/*.rst`、MADR 版型，或 `adr-tools` 的配置。沿用既有的目錄、副檔名與標記語言（Markdown vs reStructuredText）。
- **編號與命名**——接續既有的序號與檔名模式（`ADR-004-Title.rst`、`0004-title.md`……）；不要從 001 重新開始，也不要引入第二套規則。
- **章節標題**——沿用專案既有的標題組合，不要硬套本範本的。

若手上的證據互相衝突，把衝突攤開來，不要默默引入另一套規則。只有在確定沒有任何慣例可循時，才套用下方的預設值。

### ADR 範本

ADR 存放在 `docs/decisions/`，採循序編號（除非專案已使用其他位置——見上文）：

```markdown
# ADR-001：主資料庫採用 PostgreSQL

## 狀態
Proposed | Accepted | Superseded by ADR-XXX | Deprecated

## 日期
2025-01-15

## 脈絡
任務管理應用需要一個主資料庫。關鍵需求：
- 關聯式資料模型（使用者、任務、團隊及其關聯）
- 任務狀態變更需要 ACID 交易
- 支援任務內容的全文檢索
- 有代管託管方案（團隊小、維運量能有限）

## 決策
使用 PostgreSQL，搭配 Prisma ORM。

## 考慮過的替代方案

### MongoDB
- 優點：schema 彈性，容易起步
- 缺點：我們的資料本質上是關聯式的；得手動管理關聯
- 否決：把關聯式資料放進文件型資料庫，會導致複雜的 join 或資料重複

### SQLite
- 優點：零設定、內嵌式、讀取快
- 缺點：併發寫入支援有限，production 沒有代管託管方案
- 否決：不適合 production 環境的多使用者 web 應用

### MySQL
- 優點：成熟、支援廣
- 缺點：PostgreSQL 的 JSON 支援、全文檢索與生態系工具都更好
- 否決：就我們的功能需求而言，PostgreSQL 更合適

## 後果
- Prisma 提供型別安全的資料庫存取與 migration 管理
- 可以用 PostgreSQL 的全文檢索，不必另外加 Elasticsearch
- 團隊需要 PostgreSQL 知識（常見技能，風險低）
- 託管於代管服務（Supabase、Neon 或 RDS）
```

### ADR 生命週期

```
PROPOSED → ACCEPTED →（SUPERSEDED 或 DEPRECATED）
```

- **不要刪除舊 ADR。** 它們保存了歷史脈絡。
- 決策改變時，寫一份新的 ADR 引用並取代（supersede）舊的那份。

## 行內文件

### 何時該寫註解

註解要寫*為什麼*，不是*做什麼*：

```typescript
// 壞：複述程式碼
// 計數器加 1
counter += 1;

// 好：解釋不明顯的意圖
// rate limit 採固定視窗：前一個視窗過期後的第一個請求才開啟新視窗，
// 而非依時鐘排程。已知缺口：client 可以在重置前一刻用完
// 全部額度，重置後又立刻再用一次（瞬間 2 倍）
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

### 何時不該寫註解

```typescript
// 不要為不言自明的程式碼寫註解
function calculateTotal(items: CartItem[]): number {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// 不要為「現在就該做掉」的事留 TODO 註解
// TODO: add error handling  ← 直接加上去

// 不要留下註解掉的程式碼
// const oldImplementation = () => { ... }  ← 刪掉，git 有歷史紀錄
```

### 記錄已知地雷

```typescript
/**
 * 重要：此函式必須在第一次 render 之前呼叫。
 * 若在 hydration 之後才呼叫，會出現一瞬間的無樣式內容，
 * 因為 SSR 期間拿不到 theme context。
 *
 * 完整設計理由見 ADR-003。
 */
export function initializeTheme(theme: Theme): void {
  // ...
}
```

## API 文件

公開 API（REST、GraphQL、程式庫介面）的做法：

### 與型別並存的行內文件（TypeScript 首選）

```typescript
/**
 * 建立新任務。
 *
 * @param input - 任務建立資料（title 必填，description 選填）
 * @returns 建立完成的任務，含伺服器產生的 ID 與時間戳
 * @throws {ValidationError} 當 title 為空或超過 200 字元
 * @throws {AuthenticationError} 當使用者未通過身分驗證
 *
 * @example
 * const task = await createTask({ title: 'Buy groceries' });
 * console.log(task.id); // "task_abc123"
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // ...
}
```

### REST API 用 OpenAPI / Swagger

```yaml
paths:
  /api/tasks:
    post:
      summary: Create a task
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateTaskInput'
      responses:
        '201':
          description: Task created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Task'
        '422':
          description: Validation error
```

## README 結構

每個專案都該有一份涵蓋以下內容的 README：

```markdown
# 專案名稱

一段話說明這個專案在做什麼。

## 快速開始
1. clone 這個 repo
2. 安裝相依套件：`npm install`
3. 設定環境：`cp .env.example .env`
4. 啟動開發伺服器：`npm run dev`

## 指令
| 指令 | 說明 |
|---------|-------------|
| `npm run dev` | 啟動開發伺服器 |
| `npm test` | 執行測試 |
| `npm run build` | production build |
| `npm run lint` | 執行 linter |

## 架構
專案結構與關鍵設計決策的簡要概觀。
細節連結到 ADR。

## 貢獻指南
如何貢獻、程式碼規範、PR 流程。
```

## Changelog 維護

已出貨的功能：

```markdown
# Changelog

## [1.2.0] - 2025-01-20
### Added
- 任務分享：使用者可以與團隊成員分享任務（#123）
- 任務指派的 email 通知（#124）

### Fixed
- 快速連點建立按鈕時出現重複任務（#125）

### Changed
- 任務清單改為每頁載入 50 筆（原為 20 筆），改善 UX（#126）
```

## 給 agent 的文件

針對 AI agent 的 context，需要特別考量：

- **CLAUDE.md / 規則檔**——把專案慣例寫下來，agent 才會遵循
- **規格檔**——保持規格最新，agent 才會做出對的東西
- **ADR**——幫助 agent 理解過去為何這樣決策（避免重新決策一次）
- **行內地雷註記**——防止 agent 掉進已知的坑

## 文字審查

檢查完技術內容之後，站在實際使用者的角度審查文字。措辭更清楚，不代表可以改變決策或它的限制。

1. 標出編輯後必須留存的細節：名稱、數字與單位、指令、路徑、連結、條件、取捨，以及不確定之處。對照手邊可得的程式碼與決策脈絡逐一檢查；凡是你無法證實的，都要標記出來。
2. 把套話開場、宣傳式形容詞與重複的摘要，換成讀者需要的具體資訊。不要用杜撰的例子或更強的保證，去取代沒有根據的主張。保留必要的技術性重複，以及專案既有的術語。
3. 把編輯後的文件和原文及其來源互相比對。補回任何遺失的限定詞或但書，確認指令與程式碼範例仍如文件所述運作；遇到尚未解決的事實問題，要說明清楚，而不是把它潤飾掉。

## 文件偏離（Documentation Drift）

一份寫下當時正確的文件，在程式碼往前走之後，讀起來仍然很權威。當文件可能過時的時候，要依版本控制來判斷，而不是看文件的語氣有多篤定：

```bash
code=$(git log -1 --format=%H -- src/rate-limiter.js)
doc=$(git log -1 --format=%H -- docs/rate-limiter.md)
shallow=$(git rev-parse --git-path shallow)
if [ -z "$code" ] || [ -z "$doc" ]; then echo "can't tell: no commit touches one of the paths"
elif [ -f "$shallow" ] && grep -qx -e "$code" -e "$doc" "$shallow"; then
  echo "can't tell: shallow boundary commit, older history was not fetched"
elif [ "$code" = "$doc" ]; then echo "current: changed together"
elif git merge-base --is-ancestor "$doc" "$code"; then echo "stale: code changed after the doc"
elif git merge-base --is-ancestor "$code" "$doc"; then echo "current: doc changed after the code"
else echo "can't tell"; fi
```

沒有先後順序的歷史（分歧的分支、rebase、被 shallow 邊界切開的一對 commit）代表「無法判斷」（can't tell）。照實說；絕不要回報成最新。shallow clone 會在它的邊界上失準，因為 git 把抓到的最舊 commit 當成根：凡是最後一次變更落在切點以下的路徑，都會解析到那個 commit，於是兩個這樣的路徑比起來相等，檢查就對從未一起變動過的檔案回報「current: changed together」。用 `--depth 1` 時，這個邊界就是最新的 commit，所以每個路徑都會解析到它。當兩個 commit 都比邊界新時，這項檢查讀取的內容沒有任何部分被切掉，正常的答案仍然成立，所以不要只因為 clone 是 shallow 就放棄判斷。CI checkout 預設就是 shallow，所以當答案很重要時，先取得完整歷史（`git fetch --unshallow`）再回答。兩個空的結果——路徑被改名、打錯字、檔案未追蹤——同樣不能當作一起變更過的證據。

修正一份附有變更紀錄的文件時，要追加一筆有日期的條目，說明為什麼改。絕不要改寫或合併先前的條目：git 會保留舊文字，但變更紀錄是那些理由的唯一紀錄。

## 常見的自我合理化

| 合理化說法 | 現實 |
|---|---|
| 「程式碼會自我說明」 | 程式碼呈現的是「什麼」。它不會說明「為什麼」、否決了哪些替代方案、或受哪些限制約束。 |
| 「等 API 穩定再寫文件」 | 有文件的 API 穩定得更快。文件是對設計的第一個測試。 |
| 「沒人看文件」 | agent 會看。未來的工程師會看。三個月後的你自己也會看。 |
| 「ADR 是額外負擔」 | 花 10 分鐘寫的 ADR，能省下六個月後為同一個決策吵兩小時。 |
| 「註解會過時」 | 寫「為什麼」的註解很穩定。寫「什麼」的註解才會過時——所以只寫前者。 |
| 「既然都打開了，我順便整理一下變更紀錄」 | git 保存舊文字；變更紀錄保存理由。改寫它會毀掉這些推理的唯一一份副本，而且什麼也沒保住。 |

## 警訊

- 架構決策沒有留下書面理由
- 公開 API 沒有文件或型別
- README 沒有說明專案怎麼跑起來
- 用註解掉的程式碼代替刪除
- 放了好幾週的 TODO 註解
- 有重大架構選擇的專案卻沒有任何 ADR
- 文件只是複述程式碼，而非解釋意圖
- 變更紀錄被改寫，而不是往後追加
- 無法判定文件與其程式碼的 commit 先後順序，卻把文件說成是最新的

## 驗證

完成文件後：

- [ ] 所有重大架構決策都有 ADR
- [ ] README 涵蓋快速開始、指令與架構概觀
- [ ] API 函式有參數與回傳型別的文件
- [ ] 已知地雷在關鍵位置有行內註記
- [ ] 沒有殘留註解掉的程式碼
- [ ] 規則檔（CLAUDE.md 等）保持最新且準確
- [ ] 文字編輯保留了來源細節、決策取捨與限定詞，沒有加入缺乏根據的保證
- [ ] 變更紀錄是往後追加，不是改寫
- [ ] 無法判定是否過時的文件，回報為「無法判斷」，而不是最新
