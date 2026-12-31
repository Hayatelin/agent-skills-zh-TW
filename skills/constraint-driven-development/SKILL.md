---
name: constraint-driven-development
description: 把專案的品質標準立成書面契約，並阻止 agent 偷偷降低它。訪談使用者哪些面向重要，在對方心裡沒有數字時提供合理的預設門檻，把一切記錄在 CONSTRAINTS.md，並監看 diff 中標準被削弱的跡象——新的 @ts-ignore 或 eslint-disable 抑制註解、被跳過或刪除的測試、被拿掉的斷言、未實作的 stub、被改低的門檻。Use when no quality bar is written down, when the user says "set up constraints" or "define our standards", when the user wants dimensions they care about — accessibility, web performance, coverage — set up as enforced constraints, when an agent keeps silencing checks or skipping tests to get to green, when you need a coverage or performance threshold and don't know what number to pick, or when an agent writes more code than anyone will read.
---

# 約束驅動開發（Constraint-Driven Development）

## 概觀

這套 skill 裡的其他 skill 描述的是「好」長什麼樣子。`code-review-and-quality` 給你五個面向，`test-driven-development` 給你一個循環，`security-and-hardening` 給你一份威脅清單。這些全都活在 agent 會讀、但不一定會遵守的文字裡，而且沒有一樣撐得過 session 結束。

這個 skill 產出的東西不一樣：一份書面紀錄，寫下**這個專案**的標準，附上數字，比對話活得更久，而且可以用機械方式檢查。

原因很重要。程式碼是你自己寫的時候，讀一遍就知道好不好。agent 一個下午寫的量，比你那一週會讀的還多，所以判斷必須從你的腦袋移到圍繞著迴圈執行的檢查裡。這些檢查要存在，要有你真正選過的數字，而且要在離工作夠近的地方觸發，讓 agent 自己修好自己的產出。

規格驅動開發說明要做什麼。測試驅動開發證明它能運作。約束驅動開發則是在任何人於 pull request 裡爭論之前，先定義「好到可以出貨」是什麼意思。

## 使用時機

符合以下情況時採用本 skill：

- 正要開始一個專案或重要功能，而品質標準沒有寫下來
- 使用者要求「設定約束」、「加上品質關卡」、「定義我們的標準」，或「別讓 agent 出貨垃圾」
- agent 正在大量產出，而沒有人逐行閱讀
- CI 有檢查，但沒人說得出哪些會擋下 merge、哪些只是裝飾
- 覆蓋率、效能或無障礙的數字在每個 PR 裡反覆爭論，而不是一次決定
- 你正要執行 `/build auto` 或任何自主迴圈，而它和 main 之間唯一的屏障，是一套同樣由 agent 寫的測試

**不適用時機：**

- 專案已經有 `CONSTRAINTS.md`，而使用者沒有要改它——改為讀它並遵守
- 一次性腳本、spike、用完即丟的 prototype
- 使用者現在就要 code review（`code-review-and-quality`）或要建 CI pipeline（`ci-cd-and-automation`）
- 尚未達到 product-market fit、預期只活兩週的程式碼——下面的底線仍然值得做，其餘就不必了

## 載入限制

訪談需要一位在線的使用者。**不要在非互動情境中執行**（CI、`/loop`、自主執行）。如果約束不存在而你正處於這類情境，就套用下面的底線（Floor）、註明你這麼做了，並把其餘部分標記給人類處理。

## 流程

### 步驟 1：先偵測，再發問

讀得到的東西絕不要問。在第一個問題之前，先收集：

| 什麼 | 去哪裡找 |
|------|---------------|
| 語言與技術棧 | `package.json`、`pyproject.toml`、`go.mod`、`Cargo.toml` |
| 測試執行器 | dev dependencies、`test` script、既有的測試檔 |
| 既有的 linter | `eslint.config.*`、`biome.json`、`.ruff.toml` |
| 目前的覆蓋率 | `coverage/` 輸出，或把測試套件跑一次 |
| CI | `.github/workflows/`、`.gitlab-ci.yml` |
| agent harness | `.claude/`、`.codex/`、`AGENTS.md` |

用兩行回報你找到什麼，然後只問剩下的部分。

### 步驟 2：四個問題，每題都有預設值

遵循 `interview-me` 一次問一題的紀律，但有一點不同：這裡的每個問題都有預設值，所以「我不知道」也是完整的答案，仍然能產出可用的設定。

```
Q1: Beyond the floor, which of these do you want enforced?
    (a) Test coverage on new code
    (b) Security scanning
    (c) Performance budgets
    (d) Accessibility
    (e) Architecture boundaries
GUESS: (a) and (b) — you have a test runner already and you're handling user input.
DEFAULT if unsure: (a) and (b).
Say what each pick costs: (c) and (d) need a running URL, (e) needs a rules file written.
```

```
Q2: When a check fails while the agent is mid-task, should it block or warn?
GUESS: Block. You're running agents unattended and a warning nobody reads is a warning.
DEFAULT if unsure: Block on the floor, warn on everything else for the first two weeks.
```

```
Q3: Do you have target numbers in mind, or should I measure where you are today and hold that line?
GUESS: Measure. Most teams don't have a number, and an invented one gets ignored.
DEFAULT if unsure: Measure and hold. See "Ratchets" below.
```

```
Q4: What's the slowest check you'll tolerate before the agent hands work back?
GUESS: About 90 seconds. Longer and you'll stop running it.
DEFAULT if unsure: 90 seconds at task end, unlimited in CI.
```

問到四題就停。十二題的問卷會產出一份沒人看得懂的設定，和一位後悔開始的使用者。

### 步驟 3：寫出 CONSTRAINTS.md

一個檔案，放在 repo 根目錄。任何 harness 上的任何 agent 都能讀它，而對它的變更會出現在 review 裡，那正是它該出現的地方。

```markdown
# Constraints

Last reviewed: <YYYY-MM-DD> by @<owner>

## Floor (always enforced, no setup required)

- No new suppression comments: `@ts-ignore`, `eslint-disable`, `# noqa`, `# type: ignore`
- No unimplemented stubs: `throw new Error("Not implemented")`, empty `catch {}`
- No skipped or deleted tests without a reason in the commit message
- No secrets in source
- This file does not get weakened to make a change pass

## Enforced with numbers

| Dimension | Rule | Checked by | Runs at |
|-----------|------|-----------|---------|
| Types | Zero type errors | `tsc --noEmit` | every edit |
| Lint | Zero errors from our config | `biome check` | every edit |
| Secrets | No secrets in source | `gitleaks dir . --redact` | every edit |
| Coverage | Changed lines ≥ 80% covered | `vitest run --coverage` + git diff | task end, CI |
| Security: code | Nothing at high or above | `npm run check:security` | CI |
| Security: deps | Nothing at high or above | `osv-scanner scan source -r .` | CI |
| Accessibility | Zero critical or serious | `npm run check:a11y` | preview deploy |
| Performance | LCP ≤ 2500ms, CLS ≤ 0.1 | `lighthouse $PREVIEW_URL --output=json` | preview deploy |

Every row names the command that produces the verdict. A dimension with a
number and no command in this column is an aspiration, not a constraint.

## Measured, not yet enforced

| Metric | Today | Direction |
|--------|-------|-----------|
| Project coverage | 62.4% | must not fall |
| Bundle size (main) | 184 kB | must not grow |

## Exceptions

| ID | Rule | Path | Reason | Owner | Expires |
|----|------|------|--------|-------|---------|
| W1 | `no-explicit-any` | `src/legacy/**` | Rewrite tracked in ENG-441 | @<owner> | <YYYY-MM-DD> |
```

接著在 `AGENTS.md` 與 `CLAUDE.md` 加上一行：`Read CONSTRAINTS.md before writing code. Do not weaken it to make a change pass.`

### 步驟 4：安裝每個面向需要的東西

選了一個面向，就代表要安裝某個東西。不要只留給使用者一個數字而沒有機制，也不要在已有業界通用工具時自己發明檢查器——列出這些工具，是因為生態系裡其他東西都以它們的規則格式與門檻為目標，團隊既有的設定因此能繼續使用。

| 面向 | 工具 | 安裝 | 執行 | 把關條件 |
|-----------|------|---------|-----|---------|
| 型別（TS） | tsc | 本來就有 | `tsc --noEmit` | 任何錯誤 |
| 型別（Python） | mypy | `pip install mypy` | `mypy .` | 任何錯誤 |
| Lint | 你既有的設定 | 本來就有 | `eslint .` / `biome check` / `ruff check` | 任何錯誤 |
| 覆蓋率（JS） | 你的測試執行器 | Vitest：`npm i -D @vitest/coverage-v8`；Jest：本來就有 | `vitest run --coverage`（或 `jest --coverage`） | 變更行的覆蓋率 |
| 覆蓋率（Python） | pytest-cov | `pip install pytest-cov` | `pytest --cov --cov-report=lcov` | 同上 |
| 安全性：程式碼 | Semgrep | `pipx install semgrep` | `npm run check:security`（見下方） | high 或 critical，包含舊制的 `ERROR` |
| 安全性：機密 | gitleaks | `brew install gitleaks` | `gitleaks dir . --redact --no-banner` | 任何發現 |
| 安全性：相依套件 | osv-scanner | `brew install osv-scanner` | `osv-scanner scan source -r .` | 任何已知漏洞：它沒有嚴重程度門檻，所以要把每個已接受的漏洞列在 `osv-scanner.toml` 的 `[[IgnoredVulns]]` 底下並附上理由 |
| 效能：頁面 | Lighthouse | `npm i -D lighthouse` | `lighthouse $URL --output=json --quiet` | LCP、CLS、效能分數 |
| 效能：bundle | size-limit | `npm i -D size-limit @size-limit/preset-app`（程式庫則用 `@size-limit/preset-small-lib`） | `size-limit --json` | 每個進入點的位元組預算 |
| 無障礙 | axe-core | `npm i -D @axe-core/cli` | `npm run check:a11y`（見下方） | critical 與 serious 為零 |
| 架構 | dependency-cruiser | `npm i -D dependency-cruiser`，然後 `npx depcruise --init oneshot` | `depcruise src` | 任何 `error` 規則；把 `no-circular` 設為 `error`，因為產生的設定只會警告 |
| 斷言品質 | Stryker | `npm i -D @stryker-mutator/core` | `stryker run --mutate <changed files>` | mutation score，前提是已在 `stryker.config.json` 設定 `thresholds.break`；沒設的話，分數再低仍會以 0 結束 |

有五件事，略過就會吃虧：

1. **gitleaks 的 `--redact` 不是選配。** 少了它，比對到的機密會進到 agent 的對話紀錄，外洩的金鑰就是這樣跑進日誌、摘要或 commit message 的。回報規則與位置，絕不回報值。
2. **Lighthouse 和 axe 需要 URL。** 它們只能對執行中的應用程式運作，所以屬於 runtime 階段，對象是 preview deploy 或你先啟動的本機伺服器。如果專案沒有 URL 可以連——CLI、程式庫、桌面應用程式——就直說並放棄這個面向，而不是發明一個跑不起來的檢查。
3. **把昂貴的檢查限定在 diff 範圍。** 對整個 repo 跑 `stryker run --mutate` 要好幾個小時，最後會被關掉；只跑變更碰到的檔案則不到一分鐘。Semgrep 也一樣，它接受路徑清單。
4. **覆蓋率不需要再跑一次測試。** 讀測試套件本來就會寫出的 lcov，再和 `git diff` 取交集。為了一個數字把測試套件跑兩次，是讓大家討厭這件事最快的方法。
5. **Semgrep registry 的規則可以免費執行；要再散布之前先確認授權。** 如果你的法務團隊在意這點，`opengrep` 是可直接替換的 fork，規則格式與 JSON 輸出都相同。

`semgrep scan` 與 `axe` 有發現時仍可能以 0 結束；把 [scripts/quality-gate.mjs](scripts/quality-gate.mjs) 複製到專案的 `scripts/` 目錄，用來強制執行這些門檻。
掃描器要放在 `&&` 前面，這樣掃描失敗時整個指令才會停下。

把每一項都加進專案自己的 script，讓它不靠 agent 也能重現：

```json
{
  "scripts": {
    "check:fast": "tsc --noEmit && eslint . && gitleaks dir . --redact --no-banner",
    "check:task": "npm run check:fast && vitest run --coverage",
    "check:security": "semgrep scan --config p/default --strict --json > semgrep-results.json && node scripts/quality-gate.mjs semgrep semgrep-results.json",
    "check:a11y": "axe \"$PREVIEW_URL\" --tags wcag2a,wcag2aa,wcag21aa --stdout > axe-results.json && node scripts/quality-gate.mjs axe axe-results.json",
    "check:full": "npm run check:task && npm run check:security && osv-scanner scan source -r ."
  }
}
```

這個對應關係比工具本身更重要。`check:fast` 在編輯後執行，`check:task` 在 agent 認為自己做完時執行，`check:full` 在 CI 執行。`check:a11y` 要等 preview 可以連上之後，設好 `PREVIEW_URL` 再執行（範例使用 POSIX shell 語法）。

在宣稱任何一列已強制執行之前，先拿它實際的 CI 指令，對一個已知違規與一個乾淨的對照組各跑一次。確認違規會失敗、對照組會通過，而且掃描器出錯時也會失敗。若有嚴重程度門檻，還要確認低於門檻的發現會通過。每個面向都要這樣做，包括覆蓋率與 Lighthouse：光是產生報告，並不會強制執行 `CONSTRAINTS.md` 裡的數字。

指令現在存在兩個地方——`CONSTRAINTS.md` 的 `Checked by` 欄，以及這些 script。`CONSTRAINTS.md` 是正本：它在每個指令旁記著理由，也會出現在 review 裡。script 是必須與它一致的便利包裝，不是第二個事實來源；兩者若有出入，以檔案為準。

### 步驟 5：接進開發生命週期

最大的單一錯誤，就是在每個地方執行所有檢查。會卡住 agent 的檢查會被關掉，而被關掉的關卡比沒有關卡更糟，因為標準看起來還在。

| 階段 | 指令 | 執行什麼 | 預算 |
|-------|---------|-----------|--------|
| BUILD | `/build` | 型別、lint、機密、底線 | 5 秒內，只看變更的檔案 |
| VERIFY | `/test` | 相關測試、變更行的覆蓋率 | 90 秒內 |
| REVIEW | `/review` | 全部，加上下面的防護 | 數分鐘 |
| SHIP | `/ship` | 方向檢查，沒有 regression | CI |

有兩條規則能讓這件事維持在可忍受的範圍：

1. **限定在 diff 範圍。** 檢查這次變更碰到的行，不是整個 repo。變更行的覆蓋率是 agent 能推動的數字；專案覆蓋率則是它繼承來的。
2. **成本決定位置。** 任何超過幾秒的檢查都移出編輯迴圈。對整個 repo 做 mutation testing 要好幾個小時；只跑變更碰到的檔案則不到一分鐘，這就是大家會跑的檢查和不會跑的檢查之間的差別。

### 步驟 6：守住標準本身

會有人指出，如果程式碼和檢查都是 agent 寫的，那檢查什麼也證明不了。這話對了一半，值得用工程手段繞過去。

agent 不會精心設計漏洞。它們碰到紅色的檢查，就走最便宜的路變回綠色。在 review 時，留意 diff 中的這五種動作：

1. **門檻被移動。** 預算被調低、嚴重程度被降級、某項檢查從快速階段移除。拿 `CONSTRAINTS.md` 和它在分支點的狀態比對。
2. **測試變簡單。** 加上 `.skip`、加上 `.only`（它會跳過檔案裡其他所有測試）、刪掉測試檔、從留下來的測試中抽掉斷言。
3. **檢查器被消音。** 新的 `@ts-ignore` 或 `eslint-disable`。有四種抑制註解要特別注意，因為它們會關掉你正在倚賴的檢查：`istanbul ignore` 把程式碼排除在覆蓋率之外而不去測它，`Stryker disable` 把存活的 mutant 藏起來，`nosemgrep` 和 `gitleaks:allow` 則對安全性發現做同樣的事。
4. **工作沒做完。** 會丟例外的 stub、把失敗變成沉默的空 `catch`、站在實作該在的位置上的 `TODO`。
5. **冒出一個例外。** Exceptions 表格裡多了一列沒人討論過的內容。

這些全都不需要 `git diff` 以外的工具。收緊標準應該安靜無聲；放寬標準應該大聲引人注意。

和有數字的面向不同，底線沒有自己的業界通用工具，所以被要求強制執行底線的 agent 往往會從零寫一個檢查器，而兩個 agent 會寫出兩個不同的版本。這五項檢查的參考實作隨本 skill 附在 [references/floor-guard.md](references/floor-guard.md)（以 diff 為範圍，exit code 為 `0`/`1`/`2`，模式可依生態系調整）。請改寫它，而不是重新發明；理由和每個面向都指名一個業界通用工具相同：讓機制在每次執行、每種技術棧之間都一致。

**不是所有檢查的循環論證程度都一樣。** 用一個問題為它們排序：agent 能不能靠寫出不能運作的程式碼讓它通過？

- **外部** — axe-core 內建了 WCAG，`osv-scanner` 讀取漏洞資料庫，Lighthouse 量測真實的瀏覽器。agent 沒辦法跟它們爭辯。
- **專案** — 你的 lint 規則、你的分層邊界。檔案由人類負責。
- **測試套件** — 你自己的測試。最有用，也是唯一真正循環論證的一種。

完全由第三種構成的標準，價值不如其中有外部意見的標準。確認至少有一項外部約束存在。

### 步驟 7：沒有數字的時候，用棘輪（Ratchet）

在覆蓋率 62% 的 codebase 上設定 80%，你會得到永遠紅色的 build，接著是一個學會無視紅色 build 的團隊。

另一種做法不需要任何決定：記錄你目前在哪裡，然後拒絕變差。把它放進「Measured, not yet enforced」表格，附上今天的數字與方向。每次檢查都和記錄值比較，不是和理想值比較。數字進步時就更新它；數字下降時，那就是發現。

這也回應了對模型訓練的一項合理質疑。模型因為通過測試而得到獎勵，而測試幾秒內就能評估。架構腐化要幾個月才顯現，永遠進不了權重。棘輪就是那個缺少的懲罰，寫在 build 看得到的地方。

## 合理的預設值

使用者沒有意見時，就用這些。它們的選擇標準，是大多數 codebase 第一天就能達到。

| 約束 | 預設值 | 為什麼是這個數字 |
|------------|---------|-----------------|
| 變更行的覆蓋率 | ≥ 80% | 高到足以逼出測試，低到容得下一行設定 |
| 專案覆蓋率 | 今天的值，不得下降 | 不需要爭論就能採用 |
| Mutation score（若有使用） | 從 ≥ 60% 開始 | 從未做過 mutation 的測試套件常見的水準；80% 算成熟 |
| 相依套件漏洞 | 沒有 high 以上 | 低於這個等級的大多是雜訊 |
| LCP | ≤ 2500 ms | Core Web Vitals 的「良好」門檻 |
| CLS | ≤ 0.1 | 同上 |
| 無障礙 | critical 或 serious 的 axe 違規為零 | moderate 與 minor 往往有爭議空間 |
| 例外的有效期 | 90 天 | 長到足以規劃修正，短到還記得 |
| 棘輪容許誤差 | 0.5% | 吸收不相關檔案牽動數字時的漂移 |

數字和理由要一起說。沒有理由的門檻，會被下一個撞上它的人刪掉。

## 升級路徑

約束有三種強度等級。從第一級開始。

1. **只有書面。** `CONSTRAINTS.md` 存在，agent 會讀它。不花任何成本，抓得到無心之過，靠 agent 自願遵守。
2. **寫成 script。** 用 `npm run check`（或 `make check`）執行快速檢查，接進 agent 的編輯後 hook 與你的 CI。結果確定，沒有新的相依套件。
3. **有工具支撐。** 用專門的執行器處理 diff 範圍、預算、棘輪與防護檢查。設定超出 shell script 能負荷時使用。[references/floor-guard.md](references/floor-guard.md) 的 floor-guard 參考實作，是其中防護檢查那一半的起點。

大多數專案應該停在 2。當你維護的、用來執行檢查的 shell 超過大約三十行時，再移到 3。

**第一次執行可以只有底線。** floor guard 只看 diff，不需要安裝任何東西，所以你可以第一天就強制執行底線，再隨著每個工具安裝逐步加入有數字的面向，而不必等所有檢查器都架好才開始保護第一個 commit。安裝到整台機器的安全工具（gitleaks、osv-scanner）若你想讓筆電保持乾淨，也可以只在 CI 執行；在 `Runs at` 欄宣告每個面向在哪裡執行。

## 常見的自我合理化

| 合理化說法 | 現實 |
|--------|---------|
| 「等程式碼穩定下來再加約束」 | 程式碼會圍繞著它還在變動時被允許的東西穩定下來 |
| 「測試就是約束」 | 你寫的測試證明你同意自己；它們完全沒提到新程式碼的覆蓋率、相依套件風險或 bundle 成長 |
| 「我們達不到 80% 覆蓋率」 | 那就不要設 80%。設今天的數字並守住它 |
| 「這會拖慢 agent」 | 只有把慢的檢查放進快速迴圈才會。那是擺錯位置，不是反對約束的理由 |
| 「我會記得我們的標準是什麼」 | agent 不會，而大部分的程式碼是它在寫 |
| 「約束會擋住我們出貨」 | 一個有負責人、有日期的例外，能讓你繼續前進。刪掉約束，則是讓所有人永遠暢行無阻 |

## 警訊

如果注意到以下情況，停下來重新考慮：

- 訪談超過四題，或產出一份使用者無法解釋的設定
- 設定了 codebase 今天就過不了的預算，卻沒有達標計畫
- 某個面向寫進了 CONSTRAINTS.md，有數字卻沒有工具支撐
- 已有業界通用工具卻手刻檢查器，導致團隊既有的設定被忽略
- 每項約束都由專案自己的測試套件檢查，沒有外部意見
- `CONSTRAINTS.md` 和原本過不了的功能在同一個 commit 裡變更
- 例外沒有負責人，或到期日在一年以後
- agent 提議放寬門檻，而不是修正程式碼
- 慢的檢查落在編輯迴圈裡，而且已經有人開始加 `--no-verify`
- `CONSTRAINTS.md` 寫完之後就沒有人打開過

## 驗證

符合以下條件，代表本 skill 套用正確：

- [ ] `CONSTRAINTS.md` 存在，而且其中每個數字都有說明理由
- [ ] 底線已強制執行，而且目前的 codebase 不必修改就能通過
- [ ] 使用者選的每個面向都已安裝工具，並有今天就能執行的指令
- [ ] 每項約束都說明在哪裡執行，而且快速階段維持在幾秒內
- [ ] 至少有一項約束是外部的（不由本專案自己的測試判定）
- [ ] 只量測的指標記錄了今天的值與方向
- [ ] 例外都有負責人與到期日
- [ ] `AGENTS.md` 或 `CLAUDE.md` 有指向這個檔案
- [ ] 在目前分支試跑，沒有產生使用者不認同的失敗
- [ ] 每個強制執行的指令，遇到刻意製造的違規與掃描器錯誤都會失敗、遇到乾淨的對照組會通過，並維持約定的嚴重程度門檻

## 延伸閱讀

- `interview-me` — 本 skill 的訪談借用了它一次問一題的紀律
- `code-review-and-quality` — 如何 review；本 skill 決定 review 要強制執行什麼
- `ci-cd-and-automation` — 建立這些約束執行所在的 pipeline
- `test-driven-development` — 覆蓋率與 mutation 約束所量測的測試套件
- `security-and-hardening` — 安全性面向應該包含什麼
- `performance-optimization` — 效能數字的來源
