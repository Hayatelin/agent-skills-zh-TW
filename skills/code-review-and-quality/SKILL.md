---
name: code-review-and-quality
description: 執行多面向的 code review。Use before merging any change. Use when reviewing code written by yourself, another agent, or a human. Use when you need to assess code quality across multiple dimensions before it enters the main branch. Use when asked to review a diff or a pull request, even when the diff is pasted inline and the review looks quick to do from reading it.
---

# Code Review and Quality

## 概觀

帶有品質關卡的多維度 code review。每一次變更在 merge 前都要經過 review——沒有例外。review 涵蓋五個面向：正確性、可讀性、架構、安全性、效能。

**核准標準：** 只要一次變更確實改善了整體程式碼健康度，就該核准，即使它不完美。完美的程式碼並不存在——目標是持續改善。不要只因為「不是你會寫的寫法」就擋下變更。只要它讓 codebase 變好、也遵循專案慣例，就核准。

## 使用時機

- merge 任何 PR 或變更之前
- 完成一個功能實作之後
- 另一個 agent 或模型產出了你需要評估的程式碼時
- 重構既有程式碼時
- 修完任何 bug 之後（同時 review 修正本身與 regression 測試）

## 五面向 review

每次 review 都要從以下維度評估程式碼：

### 1. 正確性

程式碼真的做到它宣稱要做的事嗎？

- 是否符合規格或任務需求？
- 邊界情況是否處理了（null、空值、邊界值）？
- 錯誤路徑是否處理了（不只有 happy path）？
- 是否通過所有測試？這些測試真的在測對的東西嗎？
- 有沒有 off-by-one 錯誤、race condition 或狀態不一致？

### 2. 可讀性與簡潔性

另一位工程師（或 agent）不靠作者解釋，能看懂這段程式碼嗎？

- 命名是否具描述性、且與專案慣例一致？（不要出現沒有 context 的 `temp`、`data`、`result`）
- 控制流程是否直觀（避免巢狀三元運算、深層 callback）？
- 程式碼組織是否合乎邏輯（相關程式碼集中、模組界線清楚）？
- 有沒有該被簡化的「炫技」寫法？
- **這件事能不能用更少的行數做完？** （100 行就夠卻寫了 1000 行，就是失敗）
- **抽象層有沒有值回它帶來的複雜度？** （在第三個使用情境出現前不要急著泛化）
- 註解能不能幫忙釐清不明顯的意圖？（但不要替顯而易見的程式碼寫註解。）
- 有沒有殘留的死碼：無作用的變數（`_unused`）、向後相容的 shim，或 `// removed` 註解？
- **是不是把一個新的條件判斷硬接在不相干的流程上？** 這是設計上的異味，不是小毛病——把邏輯推進它自己的 helper、state 或 policy，不要去纏繞既有路徑。
- **有沒有針對同一種形狀重複出現的條件判斷？** 那代表缺了一個模型或 dispatcher。「暫時性」的分支通常會變成永久的債。

### 3. 架構

這次變更符合系統的設計嗎？

- 它遵循既有模式，還是引入了新模式？如果是新的，理由充分嗎？
- 是否維持乾淨的模組界線？
- 有沒有應該共用卻重複的程式碼？
- 相依方向是否正確（沒有循環相依）？
- 抽象層級是否恰當（沒有過度設計、也沒有過度耦合）？
- **這次重構是降低了複雜度，還是只是把它搬了個位置？** 數一數讀者要同時記住幾個概念才能看懂這次變更。如果「更乾淨」的版本讓這個數字沒變，那它就不算更乾淨——比起把同樣的邏輯重新集中起來，優先選擇能讓整條分支、整個模式或整層直接消失的重組方式。刪掉一個抽象，勝過把它擦得更亮。
- **有沒有把特定功能的邏輯漏進共用或泛用模組？** 邏輯要留在它所屬的那一層，重用既有的正規 helper 而不是寫一個近乎重複的版本，也不要把架構漂移當成常態。
- **型別界線是否明確？** 質疑那些沒必要的 `any`/`unknown`/optional／型別轉換，以及用來掩蓋模糊不變條件的靜默 fallback——把界線講清楚，往往能讓周邊的控制流程跟著變簡單。

### 4. 安全性

詳細的安全性指引請見 `security-and-hardening`。這次變更是否引入了漏洞？

- 使用者輸入是否經過驗證與淨化？
- 機密是否有排除在程式碼、日誌與版本控制之外？
- 需要的地方是否有做身分驗證／授權檢查？
- SQL 查詢是否使用參數化（不用字串串接）？
- 輸出是否有編碼以防止 XSS？
- 相依套件是否來自可信來源、且沒有已知漏洞？
- 來自外部來源的資料（API、日誌、使用者內容、設定檔）是否一律視為不可信？
- 外部資料流在進入邏輯或渲染之前，是否於系統邊界做過驗證？

### 5. 效能

詳細的 profiling 與最佳化請見 `performance-optimization`。這次變更是否引入效能問題？

- 有沒有 N+1 查詢模式？
- 有沒有無上限的迴圈或不受限的資料抓取？
- 有沒有該改成非同步的同步操作？
- UI 元件有沒有不必要的重新渲染？
- 列表型 endpoint 有沒有漏掉分頁？
- 有沒有在 hot path 建立大型物件？

## 結構性的補救方案

當你標出一個結構性問題時，要一併提出解法——而不是只丟出問題。只說「這裡很複雜」的 review 會讓作者無從下手。請直接指名一種重組手法：

- **把一串條件判斷換成**具型別的模型或明確的 dispatcher。
- **把重複的分支收斂成**單一、更清楚的流程。
- **把 orchestration 與商業邏輯分開**，讓兩邊各自都能獨立讀懂。
- **把特定功能的邏輯搬出**共用模組，移到擁有該概念的套件裡。
- **重用正規的 helper**，而不是自己刻一個近乎重複的版本。
- **把型別界線寫明確**，讓下游的分支判斷自然消失。
- **刪掉只是穿透用的 wrapper**——它只增加一層間接，並沒有讓 API 更清楚。
- **抽出 helper，或把大檔案拆成**職責集中的模組。

在幾種解法之間，優先選「減少活動零件」的那個，而不是把同樣的複雜度攤到各處的那個。

## 變更規模

小而聚焦的變更比較好 review、merge 得比較快、部署也比較安全。目標規模如下：

```
~100 lines changed   → Good. Reviewable in one sitting.
~300 lines changed   → Acceptable if it's a single logical change.
~1000 lines changed  → Too large. Split it.
```

**要看檔案大小，不能只看 diff 大小。** 一個小 diff 仍可能把檔案推過健康的界線——單一檔案*總*行數大約 1000 行（與上面 ~1000 *變更*行的門檻是兩回事）通常是該檢視的訊號，而不是硬性上限。當一次變更讓一個本來就很大的檔案顯著變大時，先問要不要*先*抽出 helper、子元件或模組，再往上疊東西。先拆解，再新增。

**什麼算「一次變更」：** 一個自成一體的修改，只處理一件事，包含相關測試，而且送出後系統仍能正常運作。是一個功能的其中一部分——不是整個功能。

**變更過大時的拆分策略：**

| 策略 | 做法 | 適用時機 |
|----------|-----|------|
| **Stack（堆疊）** | 先送出一個小變更，下一個基於它繼續做 | 有先後相依關係 |
| **依檔案群組** | 需要不同 reviewer 的檔案群組拆成不同變更 | 橫切性的關注點 |
| **水平切** | 先建立共用程式碼／stub，再做使用端 | 分層架構 |
| **垂直切** | 把功能切成較小的 full-stack 切片 | 功能開發 |

**什麼情況下大變更可以接受：** 整檔刪除，以及自動化重構——這類情況 reviewer 只需要確認意圖，不必逐行看。

**把重構和功能開發分開。** 一次同時重構既有程式碼又加入新行為的變更，其實是兩次變更——分開送。小幅清理（例如變數改名）可由 reviewer 自行斟酌是否併入。

## 變更說明

每次變更都需要一段在版本控制歷史中能獨立成立的說明。

**第一行：** 簡短、祈使句、可獨立閱讀。要寫 "Delete the FizzBuzz RPC" 而不是 "Deleting the FizzBuzz RPC."。資訊量必須足夠讓翻歷史的人不看 diff 也能理解這次變更。

**內文：** 改了什麼、為什麼改。寫入 context、決策，以及程式碼本身看不出來的推理過程。適當時附上 bug 編號、benchmark 結果或設計文件連結。做法有缺點時，就誠實承認。

**反面模式：** "Fix bug"、"Fix build"、"Add patch"、"Moving code from A to B"、"Phase 1"、"Add convenience functions"。

## Review 流程

### 步驟 1：先理解 context

看程式碼之前，先弄懂意圖：

```
- What is this change trying to accomplish?
- What spec or task does it implement?
- What is the expected behavior change?
```

### 步驟 2：先看測試

測試會透露意圖與覆蓋範圍：

```
- Do tests exist for the change?
- Do they test behavior (not implementation details)?
- Are edge cases covered?
- Do tests have descriptive names?
- Would the tests catch a regression if the code changed?
```

最後一個問題要用實驗回答，不是用讀的。把這次變更加入的某個條件反轉（拿掉一個否定、把 `&&` 換成 `||`），跑一遍測試套件，再用備份還原該檔案。變異（mutation）之後仍然全綠，就是一項發現：指出缺了哪個測試案例。若要整個專案的 mutation score，見 `constraint-driven-development`。

### 步驟 3：再看實作

帶著五個面向逐段走過程式碼：

```
For each file changed:
1. Correctness: Does this code do what the test says it should?
2. Readability: Can I understand this without help?
3. Architecture: Does this fit the system?
4. Security: Any vulnerabilities?
5. Performance: Any bottlenecks?
```

### 步驟 4：把發現分類

回報一項發現之前，先對照會觸及這段變更程式碼的呼叫端、guard 與測試；如果它們排除了這個問題，就捨棄這項發現。base 裡本來就存在的缺陷，要和這次變更引入的 regression 分開標示。零項發現是有效的結果；不要硬編一個出來。

每則留言都標上嚴重度，讓作者知道哪些必須改、哪些是選配：

| 前綴 | 意義 | 作者該做什麼 |
|--------|---------|---------------|
| *（無前綴）* | 必要修改 | merge 前必須處理 |
| **Critical:** | 擋 merge | 安全漏洞、資料遺失、功能壞掉 |
| **Nit:** | 小事、選配 | 作者可以忽略——格式、風格偏好 |
| **Optional:** / **Consider:** | 建議 | 值得考慮但非必要 |
| **FYI** | 純資訊 | 不需行動——提供日後參考的 context |

這能避免作者把所有回饋都當成強制要求，在選配建議上浪費時間。

**先講重要的。** 依槓桿效益排序你的發現：正確性與安全性排最前，其次是結構退化與錯過的簡化機會，最後才是其他。不要把真正的問題埋在一堆外觀小毛病底下——幾則高把握度的留言，勝過落落長的清單。如果你有一個結構性問題加十個 nit，那個結構性問題*就是*這次 review 的全部。

### 步驟 5：驗證「驗證本身」

檢查作者的驗證說法：

```
- What tests were run?
- Did the build pass?
- Was the change tested manually?
- Are there screenshots for UI changes?
- Is there a before/after comparison?
```

自己跑測試或探測之前，先確認 checkout 是乾淨的，而且位在受 review 的 ref 上（`git status --short` 沒有輸出，且 `git rev-parse HEAD` 與 PR head 相符），並在 review 中寫明是哪個 ref。工作副本裡可能有另一個 session 留下的未 commit 修改，所以從中得到的證據，描述的可能是不在這次變更裡的程式碼。

## 多模型 review 模式

用不同模型取得不同的 review 視角：

```
Model A writes the code
    │
    ▼
Model B reviews for correctness and architecture
    │
    ▼
Model A addresses the feedback
    │
    ▼
Human makes the final call
```

這能抓到單一模型可能漏掉的問題——不同模型有不同的盲點。

**給 review agent 的 prompt 範例：**
```
Review this code change for correctness, security, and adherence to
our project conventions. The spec says [X]. The change should [Y].
Flag any issues as Critical, Required, Optional, or Nit.
```

## 死碼衛生

任何重構或實作變更之後，檢查有沒有變成孤兒的程式碼：

1. 找出現在已無法到達或不再被使用的程式碼
2. 明確列出來
3. **刪之前先問：** 「這些現在沒人用的東西要移除嗎：[清單]？」

不要讓死碼留在那裡——它會誤導日後的讀者與 agent。但也不要把不確定的東西默默刪掉。拿不準就問。

```
DEAD CODE IDENTIFIED:
- formatLegacyDate() in src/utils/date.ts — replaced by formatDate()
- OldTaskCard component in src/components/ — replaced by TaskCard
- LEGACY_API_URL constant in src/config.ts — no remaining references
→ Safe to remove these?
```

## Review 速度

慢的 review 會卡住整個團隊。切換 context 去 review 的成本，低於你讓別人乾等所造成的成本。

- **一個工作日內回覆**——這是上限，不是目標
- **理想節奏：** 收到 review 請求後不久就回覆，除非正深陷在專注的 coding 中。一次典型的變更應該能在同一天內跑完多輪 review
- **優先「每一輪回得快」**，而不是「一次就核准完」。就算需要好幾輪，快速回饋也能降低挫折感
- **大型變更：** 請作者拆開，而不是硬啃一整包巨大 changeset

## 處理歧見

解決 review 爭議時，套用這個優先順序：

1. **技術事實與數據**勝過意見與偏好
2. **Style guide** 在風格問題上是絕對權威
3. **軟體設計**必須以工程原則評估，而不是個人喜好
4. **與 codebase 一致**在不損害整體健康度的前提下是可接受的

**不要接受「我之後會清乾淨」。** 經驗顯示延後的清理很少真的發生。除非真的是緊急狀況，否則要求送出前就清乾淨。如果周邊問題無法在這次變更中處理，就要求開一張 bug 並指派給自己。

## Review 中的誠實

review 程式碼時——不論是你自己、另一個 agent 還是人類寫的：

- **不要蓋橡皮圖章。** 沒有 review 證據的 "LGTM" 對誰都沒幫助。
- **不要淡化真正的問題。** 明明是會打到 production 的 bug，卻說「這可能是個小顧慮」，是不誠實。
- **盡量把問題量化。** 「這個 N+1 查詢會讓列表中每一項多花約 50ms」比「這可能會慢」好得多。
- **對明顯有問題的做法要直接反對。** 逢迎在 review 中是一種失效模式。實作有問題就直說，並提出替代方案。
- **被推翻時要優雅接受。** 如果作者掌握完整 context 而且不同意你，就尊重他的判斷。評論程式碼，不要評論人——把針對個人的批評改寫成針對程式碼本身。

## 相依套件紀律

code review 有一部分就是相依套件的 review：

**加入任何相依套件之前：**
1. 現有技術棧能解決嗎？（通常可以。）
2. 這個套件有多大？（檢查對 bundle 的影響。）
3. 它有在積極維護嗎？（看最後一次 commit、open issue。）
4. 有已知漏洞嗎？（`npm audit`）
5. 授權條款是什麼？（必須與專案相容。）

**規則：** 優先用標準函式庫與既有工具函式，而不是新增相依套件。每一個相依套件都是一份負債。

**升級既有相依套件**和其他程式碼變更一樣是一次變更，而風險最高的升級，正是那種用 "bump deps" 這種訊息批次 merge 進去的。請用同樣的紀律 review：

1. **讀 changelog，不要只看版號。** semver 是維護者不見得守住的承諾——一個 "patch" 也可能夾帶行為變更。遇到 major 升級，讀 migration notes，找出哪裡會壞。
2. **一次變更只升一個套件。** 一個一個升、一個一個 merge（或以小的相關群組為單位）。批次升版把 build 弄壞時，你已經無從得知是哪個套件害的；單一套件的變更則讓成因一目了然、revert 也乾淨。
3. **讓測試來裁決。** 升級的驗收標準是升級*前後*測試都全綠，而不是「它裝起來了」。如果該套件行為周邊的覆蓋率很薄，那個缺口才是真正的發現——先補一個測試。
4. **注意 transitive 相依圖。** 大部分安裝的套件都不是誰直接選的。要 review lockfile 的 diff，不是只看 `package.json`；單一個直接升版可能連帶拉進數十個間接變更。
5. **保持 lockfile 誠實。** 把它 commit 進去、review 它的 diff，而且絕不手動編輯。lockfile 才是真正釘住「實際出貨內容」的東西。

關於 `npm audit` 發現的分流以及供應鏈風險（typosquatting、維護者帳號被入侵），請依循 `security-and-hardening` skill——本節談的是升級*流程*，那邊談的是安全性的判定。

## Review 檢查清單

```markdown
## Review: [PR/Change title]

### Context
- [ ] I understand what this change does and why

### Correctness
- [ ] Change matches spec/task requirements
- [ ] Edge cases handled
- [ ] Error paths handled
- [ ] Tests cover the change adequately

### Readability
- [ ] Names are clear and consistent
- [ ] Logic is straightforward
- [ ] No unnecessary complexity

### Architecture
- [ ] Follows existing patterns
- [ ] No unnecessary coupling or dependencies
- [ ] Appropriate abstraction level
- [ ] Refactors reduce complexity rather than relocate it
- [ ] No feature logic in shared modules; file stays within a healthy size

### Security
- [ ] No secrets in code
- [ ] Input validated at boundaries
- [ ] No injection vulnerabilities
- [ ] Auth checks in place
- [ ] External data sources treated as untrusted

### Performance
- [ ] No N+1 patterns
- [ ] No unbounded operations
- [ ] Pagination on list endpoints

### Verification
- [ ] Tests pass
- [ ] Build succeeds
- [ ] Manual verification done (if applicable)

### Verdict
- [ ] **Approve** — Ready to merge
- [ ] **Request changes** — Issues must be addressed
```
## 延伸閱讀

- 如何選擇可解析、非互動的靜態分析指令，見 `references/shared/agent-first-clis.md`
- 詳細的安全性 review 指引，見 `references/shared/security-checklist.md`
- 效能 review 的檢查項目，見 `references/shared/performance-checklist.md`

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「它會動，這樣就夠好了」 | 會動但難讀、不安全或架構錯誤的程式碼，會製造出會複利累積的債。 |
| 「我寫的，我知道它是對的」 | 作者看不見自己的假設。每次變更都值得多一雙眼睛。 |
| 「我們之後再清乾淨」 | 「之後」永遠不會來。review 就是品質關卡——用它。要求 merge 前清乾淨，不是 merge 後。 |
| 「AI 產的程式碼應該沒問題吧」 | AI 產的程式碼需要更嚴格的檢視，而不是更寬鬆。它就算錯，也錯得很自信、很像樣。 |
| 「測試都過了，所以沒問題」 | 測試是必要條件，但不是充分條件。它抓不到架構問題、安全問題或可讀性問題。 |
| 「這次重構讓它更乾淨了」 | 搬移複雜度不等於降低複雜度。如果讀者要記的概念數量沒變，結構就沒有變好——去找那個能讓分支消失的版本。 |
| 「只是在這個檔案裡加一點點而已」 | 小 diff 一樣會把檔案推過健康的大小，也一樣會把分支硬接到不相干的流程上。要看的是變更後的結構，不是 diff 大小。 |
| 「只是升個版而已」 | 升版是一次「不是你寫的」行為變更。去讀 changelog；semver 不保證不會壞。 |
| 「我一個 PR 全部升完比較省時間」 | 批次升版一旦弄壞 build，就看不出是哪個套件害的。一次變更只升一個套件，成因與 revert 都乾淨。 |

## 危險訊號

- PR 沒有經過任何 review 就 merge
- review 只確認測試有沒有過（忽略其他面向）
- 沒有實際 review 證據的 "LGTM"
- 涉及安全性的變更沒有以安全性為重點的 review
- 「大到沒辦法好好 review」的大 PR（拆開它）
- 修 bug 的 PR 沒有附 regression 測試
- review 留言沒有標嚴重度——讓人搞不清楚哪些必要、哪些選配
- 接受「我之後會修」——那永遠不會發生
- 只是把程式碼搬來搬去、卻沒有減少讀者必須記住的概念數量的重構
- 讓一個本來就很大的檔案繼續變大、而不去拆解它的變更
- 新的條件判斷被散落到不相干的程式碼路徑（代表缺了一層抽象）
- 自己刻的 helper 重複了既有的正規版本，或把功能邏輯放進共用模組
- 一個沒 review changelog、也沒逐套件隔離的批次 "bump dependencies" PR
- 被手動編輯、沒 commit，或沒 review diff 就 merge 的 lockfile 變更

## 驗證

review 完成之後：

- [ ] 所有 Critical 問題都已解決
- [ ] 所有 Required（無前綴）的修改都已解決，或明確附理由延後
- [ ] 測試通過
- [ ] build 成功
- [ ] 驗證的來龍去脈已記錄（改了什麼、如何驗證的）
- [ ] 相依套件升級已對照 changelog review 過、逐套件隔離，並以全綠測試與已 review 的 lockfile diff 驗證

**推定的擋關項目：** 以下每一項都要主動提出並給出更簡單的設計方案；只有當變更確實讓結構變糟時，才升級為 Required：搬移而非降低複雜度的重構；讓檔案越過大小界線卻不做拆解的變更；把功能邏輯加進共用模組；與既有正規 helper 幾乎重複的實作；掩蓋模糊不變條件的靜默 fallback。
