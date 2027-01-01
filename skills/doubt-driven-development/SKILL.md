---
name: doubt-driven-development
description: 讓每個非平凡的決策在定案前，都先經過一次 fresh-context 的對抗性審查。Use when you want every assumption cross-examined before proceeding, when stress-testing a plan for hidden failure modes, when correctness matters more than speed, when working in unfamiliar code, when stakes are high (production auth, security-sensitive logic, a high-stakes migration, irreversible operations), or any time a confident output would be cheaper to verify now than to debug later.
---

# 懷疑驅動開發（Doubt-Driven Development）

## 概觀

有信心的答案不等於正確的答案。長時間的 session 會累積 context，悄悄把假設變成「事實」而沒人察覺。懷疑驅動開發是一種紀律：在任何非平凡的產出定案之前，先實體化一個 fresh-context 的審查者——它的立場偏向**推翻**，不是背書。

這不是 `/review`。`/review` 是對完成品的終審；這是一種進行中的姿態：非平凡的決策在修正方向還很便宜的時候，就先被交叉檢驗。

## 使用時機

一個決策只要滿足以下任一條件，就算**非平凡**：

- 引入或修改分支邏輯
- 跨越模組或服務邊界
- 主張一個型別系統或編譯器無法驗證的性質（執行緒安全、冪等性、順序、不變量）
- 其正確性依賴未來讀者看不到的脈絡
- 影響範圍不可逆（production 部署、資料遷移、公開 API 變更）

在以下情況套用本 skill：

- 即將在不確定之下做出架構決策
- 即將 commit 非平凡的程式碼
- 即將主張一個不顯而易見的事實（「這是安全的」、「這能 scale」、「這符合規格」）
- 在你沒有完全理解的程式碼裡工作

**不適用的時機：**

- 機械性操作（改名、格式化、搬檔案）
- 遵循清楚、無歧義的使用者指示
- 閱讀或摘要既有程式碼
- 正確性顯而易見的一行修改
- 純工具操作（跑測試、列檔案）
- 使用者明確表示速度優先於驗證

如果每敲一個鍵都要懷疑，你什麼都出不了貨。本 skill 只適用於上面定義的非平凡決策。

## 載入限制

本 skill 是為**主 session 的 orchestrator**設計的——在那裡，步驟 3（DOUBT，詳見下文）才能生出一個 fresh-context 的審查者。

- **不要把本 skill 加進任何 persona 的 `skills:` frontmatter。** persona 一旦執行步驟 3，就會再生出另一個 persona——這正是 `references/shared/orchestration-patterns.md` 明文禁止的 orchestration 反模式（「persona 不得呼叫其他 persona」）。
- **如果你發現自己是在 subagent context 裡套用本 skill**（Claude Code 禁止巢狀 subagent 生成）：首選做法是向使用者說明懷疑驅動無法在巢狀環境執行，交回主 session 處理。萬不得已才用降級的自我提問備案——把 ARTIFACT + CONTRACT 重寫成一個全新的 self-prompt，與你先前的推理做出強硬的心理分隔，然後走完步驟 1–5。這**不是** fresh-context 審查（你的 context 還跟著你），所以要把結果標註為降級，只要聯絡得上使用者就優先升級處理。

## 流程

套用本 skill 時，複製這份檢查清單：

```
Doubt cycle:
- [ ] 步驟 1：CLAIM——寫下主張 + 為什麼重要
- [ ] 步驟 2：EXTRACT——分離出 artifact + contract，剝除推理過程
- [ ] 步驟 3：DOUBT——以對抗性 prompt 呼叫 fresh-context 審查者
- [ ] 步驟 4：RECONCILE——對照 artifact 原文逐條分類所有發現
- [ ] 步驟 5：STOP——達到停止條件（發現皆瑣碎、滿 3 輪、或使用者放行）
```

### 步驟 1：CLAIM——把要定案的東西攤出來

用兩三行寫清楚這個決策：

```
CLAIM:「新的快取層在規格所述的讀取密集
        工作負載下是執行緒安全的。」
WHY THIS MATTERS: 這裡出現 race 會毀損使用者資料，
                  而且在 QA 很難被偵測到。
```

如果你沒辦法把主張寫得這麼精簡，那你手上的是一種感覺，不是決策。先把它成形，再來檢驗。

### 步驟 2：EXTRACT——最小可審查單位

fresh-context 審查者需要的是 **artifact** 和 **contract**，不是你的心路歷程。

- 程式碼：diff 或該函式——不是整個檔案
- 決策：3–5 句話的提案，加上它必須滿足的限制
- 斷言：主張本身，加上據稱支持它的證據（與步驟 1 的 CLAIM 區塊保持區隔——後者是 orchestrator 受檢驗的假說）

剝掉你的推理。如果你交出去的是結論，收回來的就是對你結論的背書。這個單位必須小到審查者一次讀完就能整個放進腦中——如果是 500 行的 PR，先拆解。

剝掉的是推理，不是證據：如果有呼叫端、guard 或測試與主張相矛盾，就把它納入這個單位。

### 步驟 3：DOUBT——呼叫 fresh-context 審查者

給審查者的 prompt **必須是對抗性的**。框架決定答案。

```
對抗性審查。找出這個 artifact 的問題。
假設作者過度自信。檢查：
- 未言明的假設
- 未處理的邊界情況
- 隱藏的耦合或共用狀態
- contract 可能被違反的方式
- 這可能打破的既有慣例
- 非預期輸入下的失敗模式

不要背書。不要摘要。找出問題；若徹底檢查後
真的找不到，就明確聲明找不到。

ARTIFACT: <貼上 artifact>
CONTRACT: <貼上 contract>
```

**只傳 ARTIFACT + CONTRACT，不要傳 CLAIM。** 把你的結論交給審查者，會使它偏向同意。審查者必須獨立判斷 artifact 是否滿足 contract。

在 Claude Code 中，`agents/` 裡以角色為基礎的審查者在設計上就是以隔離的 context 起手，可以直接用在這裡——名冊與各領域的對應見 `agents/`。

**上面的對抗性 prompt 優先於 persona 預設的回應形式。** 像 `code-reviewer` 這類 persona 天生會產出優缺點並陳的平衡評語；懷疑驅動需要的是只列問題的輸出。把對抗性 prompt 原封不動貼進呼叫內容，讓它蓋過 persona 的預設。若某個 persona 的回應形式無法乾淨地覆寫，就退回使用帶著對抗性 prompt 的一般 subagent。

#### 跨模型升級

單一模型的審查者和原作者共享盲點——一個更冷、架構不同的模型能抓到這些盲點。懷疑驅動本來就只在非平凡決策時選擇性啟用，所以在這個範圍內，主動提供跨模型選項是本 skill 價值的一部分，不是可有可無的摩擦。

**互動式 session：一律要提供選項。絕不默默跳過。**

**第 1 步：詢問使用者**

在上面步驟 3 的單一模型審查之後、RECONCILE 之前，暫停並詢問：

> *「單一模型審查完成。要不要跨模型第二意見？選項：Gemini CLI、Codex CLI、手動外部審查（由你貼到別處）、或跳過。」*

這個提問在每一輪互動式 doubt cycle 都是強制的——即使 artifact 看起來風險很低。決定成本值不值得的是使用者，不是 agent。agent 的職責是把選項端出來。

**第 2 步：使用者選了某個 CLI——先驗證，再呼叫**

1. 確認工具在 PATH 裡（`which gemini`、`which codex`）。
2. 在餵入完整 prompt 前先測它能動（`gemini --version` 或同等指令）——過期或壞掉的執行檔可能通過 `which` 卻在真正輸入時失敗。
3. 與使用者確認確切的呼叫方式，包括必要的旗標、認證與環境變數（例如 API key）。各家實作不同，絕不要用猜的。
4. **只**傳 ARTIFACT + CONTRACT + 對抗性 prompt。不帶 session context，不帶 CLAIM。
5. 留意 shell 跳脫。如果 artifact 含引號、`$(...)` 或反引號，優先用 stdin（`echo … | gemini`）或 heredoc，不要用行內 `-p "…"`。拿不準時，先請使用者確認呼叫指令再執行。
6. 把輸出帶進步驟 4（RECONCILE）。

**絕不要把 artifact 內插進以 shell 引號包住的參數。** 程式碼、markdown 與審查 prompt 經常含有反引號、`$(...)` 與引號字元，會截斷 prompt 或執行內嵌的 shell。把完整 prompt 寫進檔案，透過 stdin 餵進去。

指令範例形式（實際旗標請對照你安裝的工具驗證——語法因實作與版本而異）：

```bash
# 先把對抗性 prompt + ARTIFACT + CONTRACT 寫進暫存檔。
# 再經由 stdin 餵入，讓 artifact 裡的 shell 中繼字元保持惰性。

# Codex（唯讀沙箱可防止 CLI 寫入你的工作區）：
codex exec --sandbox read-only -C <repo-path> - < /tmp/doubt-prompt.md

# Gemini（'--approval-mode plan' 是唯讀；'-p ""' 觸發非互動
# 模式，prompt 從 stdin 讀入）：
gemini --approval-mode plan -p "" < /tmp/doubt-prompt.md
```

唯讀沙箱是承重的關鍵細節：doubt 的 artifact 本身就可能含有指令（蓄意或意外的 prompt injection），跨模型 CLI 若無沙箱，就會拿它對你的工作區動手。

**第 3 步：CLI 不可用或執行失敗**

明確把失敗攤出來。提供選項：手動執行、換一個工具、或跳過。不要默默退回單一模型——使用者應該知道跨模型沒有發生。

**第 4 步：使用者選擇跳過**

在輸出中確認這次跳過（*「僅以單一模型的發現繼續」*），然後進入 RECONCILE。跳過沒關係；默默跳過不行。

**非互動情境**（CI、`/loop`、autonomous-loop、排程執行）：

- 跨模型**一律跳過**，且必須在輸出中**宣告**：*「跨模型已跳過：非互動情境。」*
- **絕不在未經使用者明確授權下呼叫外部 CLI**——這是承重的安全性質。

跨模型會增加成本、延遲與工具脆弱性。agent 每一輪都把選項端出來；由使用者決定這個 artifact 值不值得。

### 步驟 4：RECONCILE——把發現折回來

審查者的輸出是資料，不是判決。**orchestrator 仍然是你。** 分類每條發現之前，先對照該發現重讀 artifact 原文——對審查者照單全收，和無視審查者是同一種失敗模式。

每條發現依這個**優先順序**分類（符合的第一類勝出）：

1. **contract 誤讀**——審查者會標記這一點，正是因為你給的 CONTRACT 不清楚或不完整。先修 contract，下一輪再重新分類。
2. **有效且可行動**——真實問題，需要修改 artifact。改掉，重跑一輪。
3. **有效的取捨**——問題是真的，但修正成本高於接受成本。把取捨明確記錄下來，讓使用者看到。
4. **雜訊**——審查者標記的東西，在它沒拿到的 context 下其實是正確的。記下、繼續，並自問：如果把那個 context 加進 contract，這個誤報是不是就不會發生？

fresh 的審查者可能因為缺乏 context 而出錯。不要只因為它「fresh」就照單全收。

### 步驟 5：STOP——有界迴圈，不是遞迴

滿足以下任一即停止：

- 下一輪只回傳瑣碎或已考慮過的發現，**或**
- 已完成 3 輪（升級給使用者，不要自己硬磨第 4 輪），**或**
- 使用者明確說「ship it」

如果 3 輪之後審查者仍持續提出實質問題，這個 artifact 可能還沒準備好。把這件事回報給使用者——三輪未解本身就是關於 artifact 的資訊，不是繼續繞圈的理由。

如果因為 artifact 太大而覺得 3 輪「顯然不夠」：那是 artifact 太大——回到步驟 2 拆解。不要放寬上限。

## 常見的自我合理化

| 合理化說法 | 現實 |
|---|---|
| 「我很有信心，跳過懷疑這步」 | 在新問題上，信心與正確性的相關性很差。最篤定的時刻，正是盲點藏身之處。 |
| 「生一個審查者很貴」 | 在 production 除錯一個錯誤的 commit 更貴。這個檢查是有界的；bug 不是。 |
| 「審查者只會挑毛病」 | 只有在沒設範圍時才會。把 prompt 限縮在「會讓它違反 contract 的問題」。 |
| 「最後用 `/review` 一次做完就好」 | `/review` 是終點閘門。懷疑驅動在方向還便宜可改時就抓出錯誤方向。到 PR 階段已經太遲。 |
| 「每一步都懷疑，我永遠出不了貨」 | 本 skill 只適用於非平凡決策，不是每一次按鍵。重讀「不適用的時機」。 |
| 「兩個意見一定比一個好」 | 當第二個意見 context 更少、只產生雜訊時就不是。要調和（reconcile），不要照單全收。 |
| 「審查者不同意，所以是我錯了」 | 審查者缺乏你的 context——不同意是資訊，不是判決。重讀 artifact、分類，然後再決定。 |
| 「跨模型永遠更好」 | 跨模型能抓到單一模型自我共享的盲點，但也增加成本與工具脆弱性。每一輪互動式 doubt cycle 都提供選項——由使用者決定這個 artifact 值不值得。agent 的職責是端出選項，不是把關。 |
| 「使用者說過一次好，我就可以一直呼叫 CLI」 | 每次呼叫都是獨立的授權。artifact、prompt 與旗標每次都會變——每次執行前都要和使用者重新確認確切指令。 |

## 警訊

- 為一行改名或格式化修改生出 fresh-context 審查者
- 沒有重讀 artifact 原文，就把審查者輸出當權威
- 迴圈超過 3 輪還不升級給使用者
- 用「這樣好嗎？」而不是「找出問題」來 prompt 審查者
- 在高風險決策上因時間壓力跳過懷疑
- 對未變更的 artifact 重新生 fresh-context（你只會拿到一樣的發現；你是在拖延）
- **懷疑作秀（可檢核的訊號）**：在審查者提出實質發現的 2 輪以上循環中，被分類為可行動的發現是零。你在背書，不是在懷疑。停下來，升級。
- commit 之後才懷疑——那是 `/review`，不是懷疑驅動開發
- 未與使用者確認工具存在、已設定、且接受該確切語法，就把外部 CLI 呼叫寫死
- **在互動式 doubt cycle 中默默跳過跨模型。** 即使不推薦它，選項也必須可見。跳過沒關係；默默跳過不行。
- 外部 CLI 出錯或不存在時默默退回——把失敗攤出來，讓使用者重新指路
- 把 contract 從審查者的輸入中剝掉
- 把 CLAIM 傳給審查者（會偏向同意）

## 與其他 skill 的互動

- **`code-review-and-quality` / `/review`**：互補。`/review` 是事後的 PR 判決；懷疑驅動是進行中的逐決策檢驗。兩者都用。
- **`source-driven-development`**：SDD 對照官方文件驗證*關於框架的事實*。懷疑驅動驗證*你對 artifact 的推理*。SDD 確認 API 存在；懷疑驅動確認你在 contract 之下用得正確。
- **`test-driven-development`**：TDD 的 RED 步驟就是具體化的懷疑——一個失敗的測試就是一次反證嘗試。當 TDD 適用時，那個失敗的測試*就是*行為性主張的懷疑步驟。
- **`debugging-and-error-recovery`**：當審查者找出真實的失敗模式時，切入除錯 skill 進行定位與修正。
- **repo 的 orchestration 規則**（`references/shared/orchestration-patterns.md`）：本 skill 從主 session 進行 orchestration。persona 呼叫另一個 persona 是反模式 B——見上方「載入限制」。

## 驗證

套用懷疑驅動開發之後：

- [ ] 每個非平凡決策（依上文定義）在定案前，都被明確寫成 CLAIM
- [ ] 每個非平凡 artifact 至少經過一次 fresh-context 審查（依「與其他 skill 的互動」，TDD RED 步驟產出的失敗測試可滿足行為性主張的這項要求）
- [ ] 審查者收到的是 ARTIFACT + CONTRACT——沒有 CLAIM、沒有你的推理
- [ ] 給審查者的 prompt 是對抗性的（「找出問題」），不是求背書的（「這樣好嗎」）
- [ ] 各項發現都對照 artifact 原文分類（沒有照單全收），依優先順序：contract 誤讀 / 可行動 / 取捨 / 雜訊
- [ ] 達到停止條件（發現皆瑣碎、3 輪、或使用者放行）
- [ ] 互動模式下，跨模型選項有**明確提供**給使用者（無論 artifact 風險高低），且其回覆有在輸出中確認
- [ ] 非互動模式下，跨模型已跳過且有宣告
- [ ] 任何外部 CLI 呼叫之前，都做過 PATH 檢查、執行檔可用性測試、與使用者的語法確認，並取得明確的執行授權
