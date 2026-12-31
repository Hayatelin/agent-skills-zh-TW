---
name: security-and-hardening
description: 強化程式碼以抵禦漏洞。Use when auditing an input handler for vulnerabilities, when handling user input, authentication, data storage, or external integrations, or when checking a login flow is safe against the OWASP Top Ten. Use when building any feature that accepts untrusted data, manages user sessions or session cookies, or interacts with third-party services. Use when auditing dependencies for known vulnerabilities, triaging package-manager audit findings, or assessing supply-chain risk in a new package. Use when personal data or privacy compliance (GDPR, CCPA) is involved.
---

# 安全性與強化

## 概觀

Web 應用程式的安全優先開發實務。把每一筆外部輸入當成惡意的、每一個 secret 當成神聖不可洩漏的、每一個授權檢查當成強制的。安全不是一個階段——它是對每一行接觸使用者資料、身分驗證或外部系統的程式碼的約束。

## 使用時機

- 建置任何接受使用者輸入的東西
- 實作身分驗證（authentication）或授權（authorization）
- 儲存或傳輸敏感資料
- 整合外部 API 或服務
- 加入檔案上傳、webhook 或 callback
- 處理金流或 PII 資料

## 流程：先做威脅建模

沒有威脅模型就硬上的控制措施只是猜測。開始強化之前，花五分鐘用攻擊者的腦袋想：

1. **畫出信任邊界。** 不受信任的資料從哪裡進入你的系統？HTTP 請求、表單欄位、檔案上傳、webhook、第三方 API、訊息佇列，還有 **LLM 輸出**——再加上那些因為是作業系統交給你、看起來像內部資料的本機值：另一個行程的命令列或環境變數、共用磁碟區上的檔名、job payload 裡的路徑。信任取決於值是誰*寫*的，不是從哪個管道送來的。每一個邊界都是攻擊面。
2. **點名資產。** 什麼東西值得偷、值得破壞？憑證、PII、金流資料、管理員操作、資金移動。
3. **對每個邊界跑一遍 STRIDE**——這是快速的檢視鏡頭，不是儀式：

| 威脅 | 要問的問題 | 典型緩解措施 |
|---|---|---|
| **S**poofing（冒充） | 有人能冒充使用者或服務嗎？ | 身分驗證、簽章驗證 |
| **T**ampering（竄改） | 資料在傳輸或儲存時能被改嗎？ | 完整性檢查、參數化查詢、HTTPS |
| **R**epudiation（否認） | 操作事後能被否認嗎？ | 安全事件的稽核日誌 |
| **I**nformation disclosure（資訊洩漏） | 資料會外洩嗎？ | 加密、欄位 allowlist、一般化的錯誤訊息 |
| **D**enial of service（阻斷服務） | 它能被打爆嗎？ | 速率限制、輸入大小上限、逾時 |
| **E**levation of privilege（權限提升） | 使用者能取得不該有的權限嗎？ | 授權檢查、最小權限 |

4. **在 use case 旁邊寫 abuse case。** 每個功能都問「我會怎麼濫用它？」——然後把那當成你的第一個測試。

如果你說不出一個功能的信任邊界，你就還沒準備好保護它。這就是 OWASP **A06:2025 Insecure Design**——多數資安事件始於設計，不是程式碼。

## 三層邊界系統

### 永遠要做（沒有例外）

- 在系統邊界（API route、表單 handler）**驗證所有外部輸入**
- **所有資料庫查詢都參數化**——絕不把使用者輸入串接進 SQL
- **對輸出做編碼**以防 XSS（用框架的自動跳脫，不要繞過它）
- 所有對外通訊都**使用 HTTPS**
- **密碼要雜湊**，用 bcrypt/scrypt/argon2（絕不存明文）
- **設定安全 header**（CSP、HSTS、X-Frame-Options、X-Content-Type-Options）
- Session **使用 httpOnly、secure、sameSite 的 cookie**
- 每次釋出前，**用偵測到的套件管理器原生 audit** 對已 commit 的 lockfile 掃一次

### 先問再做（需要人核准）

- 新增身分驗證流程或改動 auth 邏輯
- 儲存新類別的敏感資料（PII、金流資訊）
- 新增外部服務整合
- 變更 CORS 設定
- 新增檔案上傳 handler
- 修改速率限制或節流
- 授予更高的權限或角色

### 絕對不做

- **絕不把 secret commit 進版本控制**（API key、密碼、token）
- **絕不記錄敏感資料**（密碼、token、完整信用卡號）
- **絕不把客戶端驗證當成安全邊界**
- **絕不為了方便停用安全 header**
- **絕不對使用者提供的資料使用 `eval()` 或 `innerHTML`**
- **絕不把 session 存在客戶端可存取的儲存**（用 localStorage 放 auth token）
- **絕不向使用者曝露 stack trace** 或內部錯誤細節

## 強化控制措施

以下規則就是工作流程；每一條的具體實作放在 [references/hardening-patterns.md](references/hardening-patterns.md)。寫到那段程式碼時再打開需要的章節，不要提前讀。

### Injection、XSS 與存取控制

- 每個查詢都要參數化。絕不用輸入字串拼出 SQL、NoSQL 或 shell 指令。
- 透過框架的自動跳脫對輸出做編碼。如果非用原始 HTML 不可，先用 allowlist 式的 sanitizer 消毒。
- 每個請求都要檢查**授權**，不能只檢查身分：已通過驗證的使用者必須擁有該特定資源，或獲准存取它（A01:2025、IDOR）。

模式：[Injection](references/hardening-patterns.md#injection)、[XSS](references/hardening-patterns.md#cross-site-scripting-xss)、[存取控制](references/hardening-patterns.md#broken-access-control)。

### 身分驗證與 session

- 用 bcrypt（≥12 rounds）、scrypt 或 argon2 雜湊密碼。Session secret 來自環境變數，絕不寫在程式碼裡。
- Session cookie 要設 `httpOnly`、`secure`，以及 `sameSite: 'lax'` 或 `'strict'`（這是 CSRF 防護；`'none'` 會在跨站請求中送出 cookie），並設定有上限的 `maxAge`。

模式：[身分驗證](references/hardening-patterns.md#broken-authentication)。

### Header、CORS 與回應

- 每個回應都帶安全 header（用 helmet 或框架的對等功能）；CSP 從 `default-src 'self'` 起步，只收緊，不放寬。
- CORS 限制在設定檔明列的 origin 清單。允許帶憑證時絕不用 `*`。
- 任何回應送出前都先去除敏感欄位（`passwordHash`、重設 token）。錯誤內容用一般化的說法；內部細節只進伺服器日誌。

模式：[安全設定錯誤](references/hardening-patterns.md#security-misconfiguration)、[敏感資料外洩](references/hardening-patterns.md#sensitive-data-exposure)。

### 輸入驗證與上傳

- 在邊界用 schema 驗證：以 allowlist 限定結構、長度、列舉值、格式。不合格就以 422 加上結構化的細節拒絕；下游程式碼只使用解析過、有型別的值。
- 上傳：限制大小、從內容（magic bytes）偵測類型並以 allowlist 把關。副檔名與 `Content-Type` 都由客戶端提供，證明不了任何事。

模式：[Schema 驗證](references/hardening-patterns.md#schema-validation-at-boundaries)、[檔案上傳](references/hardening-patterns.md#file-upload-safety)。

### 伺服器端抓取（SSRF）

任何使用者能影響的 URL——webhook、從 URL 匯入、圖片代理、連結預覽——都可能被對準內部服務。對 scheme 與 host 做 allowlist，解析**所有** DNS 紀錄，只要有任何私有或保留位址就拒絕（loopback、link-local `169.254.169.254`、私有、unique-local，IPv4 與 IPv6 都要），並禁止重導。這個檢查仍有 DNS rebinding 的 TOCTOU 缺口：對高風險面，釘住解析出的 IP，或在前面擋一層會過濾位址的請求代理（filtering agent）。

模式：[SSRF](references/hardening-patterns.md#server-side-request-forgery-ssrf)。

### 對推導出的路徑做破壞性操作

刪除、搬移或覆寫有多安全，取決於指定目標的那個值有多安全；而信任取決於那個值是誰*寫*的，不是從哪個管道送來的：另一個行程的命令列和表單欄位一樣可由攻擊者控制。格式檢查證明的是格式正確，不是已獲授權。呼叫之前，三項條件缺一不可：解析後的目標（symlink 也要解析）位於 **allowlist 內的根目錄**之下；它比該根目錄**至少低一層**；而且它帶有**在操作之前就讀取到的所有權證據**。拒絕時，記錄被拒的目標並停止；絕不退而使用範圍更大的預設路徑。

為什麼這個檢查比字面上看起來更弱（標記自我證明、檢查與使用之間的 race）：[破壞性路徑](references/hardening-patterns.md#destructive-operations-on-derived-paths)。完整程式碼範例：`references/shared/security-checklist.md`。

### 速率限制

API 做一般限制，auth endpoint 則嚴格限制（大約每 15 分鐘 10 次嘗試）。一旦有超過一個行程在處理流量，記憶體內的計數器就會悄悄變成 `max × instances`，在 serverless 上甚至永遠不會觸發：限制器背後要用共用儲存。

模式：[速率限制](references/hardening-patterns.md#rate-limiting)。

### Secrets

Secret 來自環境變數。`.env.example` 放佔位值並 commit；真正的 `.env*` 檔案與金鑰檔列入 gitignore；commit 前先 grep 已 stage 的 diff。**Secret 一碰到 remote 就已經外洩：先輪替，再從歷史中清除。**

模式：[Secrets 管理](references/hardening-patterns.md#secrets-management)。

### 相依套件與供應鏈

1. **找出安裝邊界與管理器。** 以擁有 lockfile 的 workspace root 為準；只有位於該 workspace 之外的獨立巢狀專案才另計。交叉核對 `packageManager`（若有）、lockfile 與 CI；出現矛盾或多份互相競爭的 lockfile 就停下來。鎖定管理器版本。
2. **在第一次執行前就擋下相依套件的 script。** 以停用 script 或一套書面的 fail-closed 政策進行 bootstrap，檢視待執行的 script 原始碼，只核准最少必要的項目，把政策 commit 起來，再用乾淨的 frozen/immutable 安裝驗證。絕不整批核准。
3. **每次釋出前，對已 commit 的 lockfile 執行原生 audit。** Critical/high 依**可達性**（runtime、build、測試、部署路徑）與有無修補版本分級處理。絕不自動套用強制修復（`npm audit fix --force` 或同等指令），因為強制修復可能跨越宣告的相依範圍；先預覽、讀 changelog、測試每個升級。每次延後修復都要記下原因與審視日期。
4. **Audit 只比對已知通報。** 它抓不到剛轉為惡意的套件或 typosquat 套件（`cross-env` vs `crossenv`）。把新相依、lockfile diff 與 script 政策變更放在一起審：擁有者、維護狀況、釋出時間、provenance、傳遞相依圖。在支援之處驗證 registry 簽章（`npm audit signatures`、`pnpm audit signatures`），把「缺簽章」視為需要調查的訊號，而不是被入侵的自動證據（A03:2025、LLM03）。

分級決策樹：[相依套件稽核分級](references/hardening-patterns.md#dependency-audit-triage)。管理器對照表與安裝 script 閘門：`references/shared/security-checklist.md`。

### 個人資料與隱私

強化問的是「攻擊者讀得到嗎？」隱私問的是「*我們*到底該不該持有它？要持有多久？」不論是保護、外洩善後還是法遵，成本最低的都是你從未蒐集的資料；把個人資料當成應該縮到最小的負債。

- **新增欄位時就分類**（非個人資料、PII、敏感），並依各類別處理。找不到的資料，你既無法保護，也無法履行刪除請求。
- **只為明確陳述的目的蒐集。** 「以後可能有用」是潛在的外洩範圍，不是目的。讓 PII 遠離遙測資料（`observability-and-instrumentation` skill 從維運角度講的是同一件事）。
- **一開始就設定保存期限，然後真的刪掉。** 每個存放個人資料的儲存都需要 TTL 與可運作的刪除路徑，包括備份、快取、搜尋索引與分析用副本。
- **支援你所在司法管轄區要求的資料主體權利**（GDPR、CCPA 及同類法規）：匯出、更正、刪除。設計 schema 時就要讓使用者的資料找得到、刪得掉，而不是散落在各系統裡再也收不回來。
- **同意是蒐集與分享給第三方的前提，而且要可稽核。** 把 PII 送給分析、廣告或 LLM 廠商就是分享；該廠商需要簽資料處理協議。把地區做成可設定的政策，而不是寫死的假設。

分類表：[資料分類](references/hardening-patterns.md#data-classification)。隱私事件一發生，外洩通報的時限就開始計算；用 `debugging-and-error-recovery` skill 進行事後檢討（postmortem）。

### AI / LLM 功能

呼叫 LLM——聊天機器人、摘要器、agent、RAG——會增加一片新的攻擊面；對照 [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/)：

- **模型輸出是不受信任的輸入**（LLM05）。絕不直接進入 `eval`、SQL、shell、`innerHTML` 或檔案路徑；防禦性解析、用 schema 驗證，再編碼。
- **Prompt 可能被劫持**（LLM01）。Context 裡的不受信任文字——使用者訊息、抓來的網頁、PDF——都可能夾帶指令。System prompt 不是安全邊界；權限要在程式碼裡強制。
- **讓 secret、其他租戶的資料與完整的 system prompt 遠離 context window**（LLM02、LLM07）；限縮工具權限、驗證每個工具參數，並對破壞性操作要求確認（LLM06）；對 token、請求速率與遞迴深度設上限（LLM10）；RAG 的 embedding 按租戶分區，並在建索引前驗證文件（LLM08）。

模式：[LLM 輸出處理](references/hardening-patterns.md#llm-output-handling)。

## 審查檢查清單

簽核之前，逐項走過 `references/shared/security-checklist.md`：它涵蓋身分驗證、授權、輸入、資料保護與隱私、header 與 CORS、相依套件與供應鏈、AI/LLM 與錯誤處理，另附 OWASP 速查表。

## 常見的自我合理化

| 合理化說法 | 實際情況 |
|---|---|
| 「這是內部工具，安全無所謂」 | 內部工具照樣被入侵。攻擊者專打最弱的一環。 |
| 「安全之後再加」 | 事後補安全比一開始就內建難 10 倍。現在就加。 |
| 「沒人會來打這個」 | 自動掃描器會找到它。靠隱蔽求安全不是安全。 |
| 「框架會處理安全」 | 框架提供的是工具，不是保證。你仍然得正確使用它們。 |
| 「這只是 prototype」 | Prototype 會變成 production。安全習慣從第一天養成。 |
| 「這裡做威脅建模太小題大作」 | 五分鐘的「我會怎麼攻擊這個？」能預防日後任何控制措施都補不了的設計缺陷。 |
| 「只是 LLM 輸出，不過是文字」 | 那段「文字」可以是 SQL 陳述式、script 標籤或 shell 指令。當成任何不受信任的輸入處理。 |
| 「audit 過了，所以這個套件是安全的」 | Audit 比對的是已知通報。它偵測不到剛轉為惡意的套件，也不會讓未審查的安裝 script 變得安全。 |
| 「先蒐集起來，以後可能用得到」 | 你沒持有的資料不會外洩、不會被法院調閱，也不會誤刪。「可能用得到」是外洩範圍，不是目的。 |
| 「刪除請求我們人工處理就好」 | 人工刪除會漏掉備份、快取與分析用副本。如果 schema 找不到某個使用者的資料，你就無法履行請求——設計時就要納入。 |
| 「法遵是法務的問題，不是我們的」 | 匯出、刪除、保存期限與同意都是 schema 和程式碼。等你把 PII 散落到十個系統之後，法務也沒辦法事後補上。 |

## 警訊

- 使用者輸入直接進入資料庫查詢、shell 指令或 HTML 渲染
- 刪除、搬移或覆寫的目標來自 payload、設定值或另一個行程的命令列，卻只靠路徑的格式檢查把關
- 原始碼或 commit 歷史中有 secret
- 沒有身分驗證或授權檢查的 API endpoint
- 缺 CORS 設定，或用了萬用字元（`*`）origin
- auth endpoint 沒有速率限制，或在超過一個 instance 前面用記憶體內的限制器
- Stack trace 或內部錯誤曝露給使用者
- 相依套件有已知 critical 漏洞、同一安裝邊界有互相競爭的 lockfile、安裝不可重現、或 script 被整批核准
- 伺服器抓取使用者提供的 URL 而沒有 allowlist（SSRF）
- LLM／模型輸出被丟進查詢、DOM、shell 或 `eval`
- secret、PII 或完整的 system prompt 被放進 LLM context window
- 蒐集個人資料卻沒有明確目的、保存期限或刪除路徑
- 未經同意或沒有資料處理協議，就把 PII 送給分析／廣告／LLM 廠商
- 「刪除我的帳號」只改了一個旗標，個人資料仍留在各儲存與備份裡

## 驗證

實作安全相關程式碼後：

- [ ] 原生 audit 沒有未緩解、可達的 critical/high 發現；CI 保留權威 lockfile 並封鎖未審查的相依 script
- [ ] 原始碼與 git 歷史中沒有 secret
- [ ] 所有使用者輸入在系統邊界驗證
- [ ] 破壞性檔案系統操作會先解析 symlink，再驗證 allowlist 內的根目錄、最小深度與所有權，然後才執行
- [ ] 每個受保護的 endpoint 都檢查了身分驗證與授權
- [ ] 回應中有安全 header（用瀏覽器 DevTools 檢查）
- [ ] 錯誤回應不曝露內部細節
- [ ] auth endpoint 的速率限制已生效；有超過一個 instance 處理流量時，背後使用共用儲存
- [ ] 伺服器端抓取 URL 都經過 allowlist 驗證（無 SSRF）
- [ ] LLM／模型輸出使用前都經過驗證與編碼（若有 AI 功能）
- [ ] 個人資料已分類、縮減到明確目的所需的最小範圍，並設有保存期限
- [ ] 刪除與匯出請求能端對端運作（包括備份、快取與分析用副本）
