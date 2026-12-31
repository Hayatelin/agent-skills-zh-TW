# Agent Skills 繁體中文版（agent-skills-zh-TW）

> 給 AI coding agent 的正式工程 skill 庫，26 個，涵蓋整個開發生命週期。

這是 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) 的**繁體中文在地化版本**。原專案作者 Addy Osmani 是 Google Chrome 團隊的工程領導，把資深工程師實際在用的工作流程、品質關卡與最佳實務，寫成 AI agent 看得懂、而且會一致遵守的 skill。

簡體中文版請看 [agent-skills-zh-CN](https://github.com/Hayatelin/agent-skills-zh-CN)。

---

## 這東西解決什麼問題

AI coding agent 寫程式的問題不是不會寫，是**沒有紀律**。它會跳過規格直接寫、會為了通過測試而改測試、會在沒量測的情況下亂做效能最佳化、會把三個不相干的改動塞進同一個 commit。

這 26 個 skill 就是把「資深工程師會怎麼做」寫成明確規則。裝上去之後，agent 在設計 API 時會自動套用 API 設計規範、在寫 UI 時套用前端工程規範、在 review 前套用五軸審查清單。

```
  定義            規劃            建置            驗證            審查            出貨
 ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐      ┌──────┐
 │ 構想 │ ───▶ │ 規格 │ ───▶ │ 實作 │ ───▶ │ 測試 │ ───▶ │ 品質 │ ───▶ │ 上線 │
 │ 打磨 │      │ PRD  │      │ 程式 │      │ 除錯 │      │ 關卡 │      │      │
 └──────┘      └──────┘      └──────┘      └──────┘      └──────┘      └──────┘
```

---

## 26 個 skill

**規劃與定義**

| Skill | 做什麼 |
|---|---|
| `idea-refine` | 把模糊的想法逼問成可執行的規格 |
| `interview-me` | 一次問一個問題，把需求挖出來 |
| `spec-driven-development` | 先有規格才有程式碼 |
| `constraint-driven-development` | 把品質標準寫成有數字的契約，防止 agent 偷偷降低它 |
| `planning-and-task-breakdown` | 拆成小的、原子性的任務 |

**建置**

| Skill | 做什麼 |
|---|---|
| `incremental-implementation` | 一次只做一片，做完就驗證 |
| `test-driven-development` | 紅燈—綠燈—重構，強制執行 |
| `source-driven-development` | 從既有程式碼推導，不憑空想像 |
| `doubt-driven-development` | 對自己的假設保持懷疑 |
| `api-and-interface-design` | 介面設計規範 |
| `frontend-ui-engineering` | 前端工程實務 |
| `context-engineering` | 管理 agent 的上下文預算 |

**驗證與審查**

| Skill | 做什麼 |
|---|---|
| `code-review-and-quality` | 五軸審查，merge 前的品質關卡 |
| `code-simplification` | 清楚優先於聰明 |
| `debugging-and-error-recovery` | 系統化除錯，不亂猜 |
| `browser-testing-with-devtools` | 用 DevTools 實測，不靠想像 |
| `performance-optimization` | 先量測，再最佳化 |
| `security-and-hardening` | 安全檢查與加固 |
| `accessibility-engineering` | 稽核既有介面的無障礙（WCAG 2.2 AA）並修正違規 |
| `observability-and-instrumentation` | 可觀測性與埋點 |

**出貨與維護**

| Skill | 做什麼 |
|---|---|
| `shipping-and-launch` | 更快出貨反而更安全 |
| `ci-cd-and-automation` | CI/CD 與自動化 |
| `git-workflow-and-versioning` | Git 工作流與版本管理 |
| `deprecation-and-migration` | 棄用與遷移策略 |
| `documentation-and-adrs` | 文件與架構決策紀錄 |
| `using-agent-skills` | 統管其他 skill 如何被叫用的 meta-skill |

---

## 安裝

### Claude Code

**方式一：plugin marketplace（最快）**

```
/plugin marketplace add Hayatelin/agent-skills-zh-TW
/plugin install agent-skills-zh-TW@agent-skills-zh-TW
```

**方式二：手動複製**

```bash
git clone https://github.com/Hayatelin/agent-skills-zh-TW.git
cp -r agent-skills-zh-TW/skills/* ~/.claude/skills/
```

Windows PowerShell：

```powershell
git clone https://github.com/Hayatelin/agent-skills-zh-TW.git
Copy-Item -Recurse agent-skills-zh-TW\skills\* $env:USERPROFILE\.claude\skills\
```

只想裝其中幾個？複製對應的資料夾就好，每個 skill 都是獨立的：

```bash
cp -r agent-skills-zh-TW/skills/code-review-and-quality ~/.claude/skills/
cp -r agent-skills-zh-TW/skills/test-driven-development ~/.claude/skills/
```

### 其他 agent

| 工具 | 放置位置 |
|---|---|
| Cursor | `.cursor/skills/` |
| Codex | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Windsurf | `.windsurf/skills/` |
| GitHub Copilot | `.github/skills/` |
| Cline | `.clinerules/skills/` |

---

## 怎麼用

大部分時候你不用做什麼——skill 會依照你正在做的事自動觸發。你說「幫我設計這個 API」，`api-and-interface-design` 就會啟動；你說「這段要 review」，`code-review-and-quality` 就會接手。

想手動指定的話，直接講 skill 名稱：

```
用 test-driven-development 的方式做這個功能
按 code-review-and-quality 審查這個 PR
用 idea-refine 幫我把這個想法打磨清楚
```

---

## 關於這個繁中版

**完整翻譯，沒有摘要。** 26 個 skill 共 30 個翻譯檔、約 8000 行，逐行對照翻譯，章節數、表格數、程式碼區塊數與各自對應版本的原文一致（見下方「版本對應」）。

**中英夾雜是刻意的。** 台灣工程圈本來就這樣講話。「review 這個 PR」比「審查這個合併請求」自然，`commit`、`merge`、`deploy`、`lint`、`build` 這類詞保留英文；「相依套件」、「重構」、「非同步」這類有穩定中譯的則用中文。全篇術語一致。

**要被複製使用的內容不翻。** 程式碼、YAML、指令、review checklist 範本、給 agent 的 prompt 範例——這些是要直接被拿去用的，翻了就壞了。只有程式碼裡的說明性註解會翻成中文。

**觸發語中英並存。** frontmatter 的 description 翻成中文，但原文的英文觸發情境語句完整保留，兩種語言都能觸發。

**專有概念保留原文加註。** Chesterton's Fence（切斯特頓的柵欄）、The Beyoncé Rule（碧昂絲法則）、DAMP、Shift Left 這類有典故的詞，保留英文並附中譯，方便你進一步查資料。

---

## 版本對應

全 repo 原本對應原版 [`ff2df4c`](https://github.com/addyosmani/agent-skills/commit/ff2df4c07e7836a092ed28e1e9b42f4d6009280c)（2026-07-24）。2026-12-31 只把下面這 7 個 skill 同步到原版 [`abeb209c`](https://github.com/addyosmani/agent-skills/commit/abeb209c43eb9fff62ab078d48c16d8d11d6257c)（2026-12-29），其餘 19 個仍是 7 月版。最新內容請看[原版](https://github.com/addyosmani/agent-skills)。

| 同步到 `abeb209c` 的 skill | 狀態 |
|---|---|
| `security-and-hardening` | 更新 |
| `performance-optimization` | 更新 |
| `spec-driven-development` | 更新 |
| `context-engineering` | 更新 |
| `api-and-interface-design` | 更新 |
| `constraint-driven-development` | 新增 |
| `accessibility-engineering` | 新增 |

[`references/`](references/) 是原版 `abeb209c` 的英文原文，沒有翻譯。為了讓單獨複製一個 skill 也找得到檔案，各 skill 的 `references/`（或 `references/shared/`）裡另外放了它會用到的那幾份，內容和根目錄的相同。`security-and-hardening` 的 `hardening-patterns.md` 與 `performance-optimization` 的 `optimization-patterns.md` 也是英文原文；`constraint-driven-development` 的 `floor-guard.md` 則有翻譯。

原版的 `agents/`（審查用的 persona）與 `commands/`（`/build`、`/review` 等指令）沒有收錄，skill 裡提到它們的地方請到原版查看。

`spec-driven-development` 提到的「任務清單目標」，定義在原版新版的 `planning-and-task-breakdown`，本 repo 尚未同步，請用預設的 `tasks/todo.md`。

---

## 授權與致謝

MIT License。

- 原專案：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) © 2025 Addy Osmani — 所有工程方法論的內容都是他的功勞
- 繁體中文在地化：© 2026 [VictorLin](https://github.com/Hayatelin)

覺得好用的話，請優先去給[原專案](https://github.com/addyosmani/agent-skills)一顆星。

翻譯有問題、用詞不順、或發現漏譯，歡迎開 issue 或送 PR。
