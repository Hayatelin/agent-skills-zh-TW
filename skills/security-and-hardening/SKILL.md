---
name: security-and-hardening
description: 強化程式碼以抵禦漏洞。Use when handling user input, authentication, data storage, or external integrations. Use when building any feature that accepts untrusted data, manages user sessions, or interacts with third-party services.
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

1. **畫出信任邊界。**不受信任的資料從哪裡進入你的系統？HTTP 請求、表單欄位、檔案上傳、webhook、第三方 API、訊息佇列，還有 **LLM 輸出**。每一個邊界都是攻擊面。
2. **點名資產。**什麼東西值得偷、值得破壞？憑證、PII、金流資料、管理員操作、資金移動。
3. **對每個邊界跑一遍 STRIDE**——這是快速的檢視鏡頭，不是儀式：

| 威脅 | 要問的問題 | 典型緩解措施 |
|---|---|---|
| **S**poofing（冒充） | 有人能冒充使用者或服務嗎？ | 身分驗證、簽章驗證 |
| **T**ampering（竄改） | 資料在傳輸或儲存時能被改嗎？ | 完整性檢查、參數化查詢、HTTPS |
| **R**epudiation（否認） | 操作事後能被否認嗎？ | 安全事件的稽核日誌 |
| **I**nformation disclosure（資訊洩漏） | 資料會外洩嗎？ | 加密、欄位 allowlist、一般化的錯誤訊息 |
| **D**enial of service（阻斷服務） | 它能被打爆嗎？ | 速率限制、輸入大小上限、逾時 |
| **E**levation of privilege（權限提升） | 使用者能取得不該有的權限嗎？ | 授權檢查、最小權限 |

4. **在 use case 旁邊寫 abuse case。**每個功能都問「我會怎麼濫用它？」——然後把那當成你的第一個測試。

如果你說不出一個功能的信任邊界，你就還沒準備好保護它。這就是 OWASP **A04: Insecure Design**——多數資安事件始於設計，不是程式碼。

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

## OWASP Top 10 防範模式

這些是防範模式，不是排名。2021 年的排序見 `references/security-checklist.md` 的速查表。

### Injection（SQL、NoSQL、OS 指令）

```typescript
// 壞例子：字串串接造成 SQL injection
const query = `SELECT * FROM users WHERE id = '${userId}'`;

// 好例子：參數化查詢
const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

// 好例子：帶參數化輸入的 ORM
const user = await prisma.user.findUnique({ where: { id: userId } });
```

### 失效的身分驗證

```typescript
// 密碼雜湊
import { hash, compare } from 'bcrypt';

const SALT_ROUNDS = 12;
const hashedPassword = await hash(plaintext, SALT_ROUNDS);
const isValid = await compare(plaintext, hashedPassword);

// Session 管理
app.use(session({
  secret: process.env.SESSION_SECRET,  // 來自環境變數，不是寫死在程式碼裡
  resave: false,
  saveUninitialized: false,
  cookie: {
    httpOnly: true,     // JavaScript 無法存取
    secure: true,       // 僅限 HTTPS
    sameSite: 'lax',    // CSRF 防護
    maxAge: 24 * 60 * 60 * 1000,  // 24 小時
  },
}));
```

### 跨站腳本（XSS）

```typescript
// 壞例子：把使用者輸入當 HTML 渲染
element.innerHTML = userInput;

// 好例子：用框架的自動跳脫（React 預設就會）
return <div>{userInput}</div>;

// 如果非渲染 HTML 不可，先消毒
import DOMPurify from 'dompurify';
const clean = DOMPurify.sanitize(userInput);
```

### 失效的存取控制

```typescript
// 永遠要檢查授權，不能只檢查身分
app.patch('/api/tasks/:id', authenticate, async (req, res) => {
  const task = await taskService.findById(req.params.id);

  // 確認已通過驗證的使用者確實擁有這個資源
  if (task.ownerId !== req.user.id) {
    return res.status(403).json({
      error: { code: 'FORBIDDEN', message: 'Not authorized to modify this task' }
    });
  }

  // 繼續進行更新
  const updated = await taskService.update(req.params.id, req.body);
  return res.json(updated);
});
```

### 安全設定錯誤

```typescript
// 安全 header（Express 用 helmet）
import helmet from 'helmet';
app.use(helmet());

// Content Security Policy
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'"],
    styleSrc: ["'self'", "'unsafe-inline'"],  // 可以的話再收緊
    imgSrc: ["'self'", 'data:', 'https:'],
    connectSrc: ["'self'"],
  },
}));

// CORS——限制在已知的 origin
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || 'http://localhost:3000',
  credentials: true,
}));
```

### 敏感資料外洩

```typescript
// 絕不在 API 回應中回傳敏感欄位
function sanitizeUser(user: UserRecord): PublicUser {
  const { passwordHash, resetToken, ...publicFields } = user;
  return publicFields;
}

// secret 用環境變數
const API_KEY = process.env.STRIPE_API_KEY;
if (!API_KEY) throw new Error('STRIPE_API_KEY not configured');
```

### 伺服器端請求偽造（SSRF）

只要伺服器會抓取使用者能影響的 URL——webhook、「從 URL 匯入」、圖片代理、連結預覽——攻擊者就能把它對準內部服務（雲端 metadata、`localhost`、私有 IP）。

```typescript
// 壞例子：使用者給什麼就抓什麼
await fetch(req.body.webhookUrl);

// 好例子：allowlist scheme + host，只要有任一解析出的 IP 是私有位址就拒絕，並禁止重導
import { lookup } from 'node:dns/promises';
import ipaddr from 'ipaddr.js';

const ALLOWED_HOSTS = new Set(['hooks.example.com']);

async function assertSafeUrl(raw: string): Promise<URL> {
  const url = new URL(raw);
  if (url.protocol !== 'https:') throw new Error('https only');
  if (!ALLOWED_HOSTS.has(url.hostname)) throw new Error('host not allowed');
  // 解析全部紀錄；只要有一個私有／保留位址就不通過。
  const addrs = await lookup(url.hostname, { all: true });
  if (addrs.some((a) => ipaddr.parse(a.address).range() !== 'unicast')) {
    throw new Error('private/reserved IP');
  }
  return url;
}

await fetch(await assertSafeUrl(req.body.webhookUrl), { redirect: 'error' });
```

`range() !== 'unicast'` 這個檢查涵蓋了 IPv4 與 IPv6 的 loopback、link-local `169.254.169.254`（雲端 metadata，SSRF 的頭號目標）、私有與 unique-local 範圍。

**注意——這仍有 TOCTOU 缺口。**`fetch` 在檢查後會再解析一次 DNS，攻擊者用短 TTL 紀錄就能在驗證與連線之間重新綁定到內部 IP。對高風險面，解析一次後直接連到釘住的 IP，或在前面擋一層過濾 agent（`request-filtering-agent` / `ssrf-req-filter`）。

## 輸入驗證模式

### 在邊界做 schema 驗證

```typescript
import { z } from 'zod';

const CreateTaskSchema = z.object({
  title: z.string().min(1).max(200).trim(),
  description: z.string().max(2000).optional(),
  priority: z.enum(['low', 'medium', 'high']).default('medium'),
  dueDate: z.string().datetime().optional(),
});

// 在 route handler 驗證
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid input',
        details: result.error.flatten(),
      },
    });
  }
  // result.data 此時已通過驗證且有型別
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

### 檔案上傳安全

```typescript
// 限制檔案類型與大小
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
const MAX_SIZE = 5 * 1024 * 1024; // 5MB

function validateUpload(file: UploadedFile) {
  if (!ALLOWED_TYPES.includes(file.mimetype)) {
    throw new ValidationError('File type not allowed');
  }
  if (file.size > MAX_SIZE) {
    throw new ValidationError('File too large (max 5MB)');
  }
  // 不要相信副檔名——關鍵場景要檢查 magic bytes
}
```

## 處理相依套件稽核結果

套件管理器的 audit 回報的是已知的安全通報；它不能證明套件可信，也不能證明有漏洞的程式碼真的會被執行到。用這個決策樹：

```
原生套件管理器 audit 回報了一個漏洞
├── 嚴重度：critical 或 high
│   ├── 有漏洞的程式碼在 runtime、build、測試或部署路徑中會被執行到嗎？
│   │   ├── 會 --> 立刻修（更新、patch 或替換該相依套件）
│   │   └── 不會（已確認上述路徑皆未用到） --> 盡快修，但不是 blocker
│   └── 有修補版本嗎？
│       ├── 有 --> 更新到修補後的版本
│       └── 沒有 --> 找 workaround、考慮替換套件，或加進 allowlist 並設定審視日期
├── 嚴重度：moderate
│   ├── 正式環境會執行到？ --> 在下個 release 週期修
│   └── 僅開發環境？ --> 有空再修，記進 backlog
└── 嚴重度：low
    └── 追蹤，在例行相依套件更新時修
```

**關鍵問題：**
- 有漏洞的函式真的在你的程式路徑中被呼叫嗎？
- 這個相依是 runtime 相依還是 dev-only？
- 就你的部署情境而言，這個漏洞可被利用嗎（例如純客戶端 app 裡的伺服器端漏洞）？

延後修復時，記下原因並設定審視日期。

### 供應鏈衛生

不要假設就是 npm，也不要把最近的 manifest 當成安裝根。依這個順序：

1. **找出安裝邊界與管理器。**以擁有 lockfile 的 workspace root 為準；只有位於該 workspace 之外的獨立巢狀專案才另計。在那裡交叉核對 `packageManager`（若有）、lockfile 與 CI；出現矛盾或多份互相競爭的 lockfile 就停下來。鎖定管理器版本，並使用 `references/security-checklist.md` 的對照表。
2. **在第一次執行前就擋下相依套件的 script。**以停用 script 或一套書面的 fail-closed 政策進行 bootstrap，檢視待執行的 script 原始碼，只核准最少必要的套件，把政策 commit 起來，再用乾淨的 frozen/immutable 安裝驗證。絕不整批核准 script。

Audit 只能找到已知通報；它抓不到剛轉為惡意的套件或 typosquat 套件。因此：

- **絕不自動套用強制的 audit 修復**（`npm audit fix --force` 或同等指令）。先預覽修復內容、讀 changelog、測試每個因此產生的升級；強制修復可能跨越宣告的相依範圍。
- **在支援之處驗證 registry 簽章與 provenance**（`npm audit signatures`、`pnpm audit signatures`），把「缺簽章」視為需要調查的訊號，而不是被入侵的自動證據。
- **把新相依、lockfile diff 與 script 政策變更放在一起審**——擁有者、維護狀況、釋出時間、provenance、傳遞相依圖，以及 `cross-env` vs `crossenv` 這類 typosquat（OWASP **A06**、**LLM03**）。

## 速率限制

```typescript
import rateLimit from 'express-rate-limit';

// 一般 API 速率限制
app.use('/api/', rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分鐘
  max: 100,                   // 每個時間窗 100 個請求
  standardHeaders: true,
  legacyHeaders: false,
}));

// auth endpoint 用更嚴格的限制
app.use('/api/auth/', rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,  // 每 15 分鐘 10 次嘗試
}));
```

## Secrets 管理

```
.env 檔案：
  ├── .env.example  → 要 commit（放佔位值的範本）
  ├── .env          → 不 commit（放真正的 secret）
  └── .env.local    → 不 commit（本機覆寫）

.gitignore 必須包含：
  .env
  .env.local
  .env.*.local
  *.pem
  *.key
```

**Commit 前永遠先檢查：**
```bash
# 檢查是否不小心 stage 了 secret
git diff --cached | grep -i "password\|secret\|api_key\|token"
```

**secret 一旦被 commit 過，就要輪替。**刪掉那一行或改寫歷史都不夠——它一碰到 remote 就要當成已外洩。先撤銷並重發金鑰，再從歷史中清除。

## 保護 AI / LLM 功能

如果你的 app 會呼叫 LLM——聊天機器人、摘要器、agent、RAG——它就繼承了一片新的攻擊面。對照 [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/)：

- **把所有模型輸出當成不受信任的輸入（LLM05: Improper Output Handling）。**絕不把 LLM 輸出直接丟進 `eval`、SQL、shell、`innerHTML` 或檔案路徑。像處理原始使用者輸入一樣驗證與編碼。
- **假設 prompt 可能被劫持（LLM01: Prompt Injection）。**context window 裡的不受信任文字——使用者訊息、抓來的網頁、PDF——都可能夾帶指令。System prompt 不是安全邊界；權限要在程式碼裡強制，不是在 prompt 裡。
- **讓 secret 與其他使用者的資料遠離 prompt（LLM02 / LLM07）。**放進 context 的任何東西都可能被吐回來。不要把 API key、跨租戶資料或完整的 system prompt 放在模型能複誦的地方。
- **限縮工具與 agent 的權限（LLM06: Excessive Agency）。**工具權限縮到最小、破壞性或不可逆的操作要求確認、每個工具參數都要驗證。
- **限制消耗（LLM10: Unbounded Consumption）。**對 token、請求速率與迴圈／遞迴深度設上限，讓精心構造的輸入無法燒光成本或吊死系統。
- **隔離檢索資料（LLM08: Vector and Embedding Weaknesses）。**在 RAG 中把向量儲存當成信任邊界：embedding 按租戶分區，讓一個使用者撈不到別人的資料；建索引前先驗證文件，讓被下毒的內容無法帶偏答案。

```typescript
// 壞例子：把模型輸出當指令或標記語言信任
const sql = await llm.generate(`Write SQL for: ${userQuestion}`);
await db.query(sql);                                   // 任意查詢執行
container.innerHTML = await llm.reply(userMessage);   // 經由模型產生的 stored XSS

// 好例子：模型輸出是資料——防禦性解析、再驗證、再編碼
let intent;
try {
  intent = CommandSchema.parse(JSON.parse(await llm.replyJson(userMessage)));
} catch {
  throw new ValidationError('unexpected model output'); // JSON.parse 或 schema 失敗
}
await runAllowlistedAction(intent.action, intent.params);
container.textContent = await llm.reply(userMessage);
```

## 安全審查檢查清單

```markdown
### Authentication
- [ ] 密碼以 bcrypt/scrypt/argon2 雜湊（salt rounds ≥ 12）
- [ ] Session token 是 httpOnly、secure、sameSite
- [ ] 登入有速率限制
- [ ] 密碼重設 token 會過期

### Authorization
- [ ] 每個 endpoint 都檢查使用者權限
- [ ] 使用者只能存取自己的資源
- [ ] 管理操作會驗證 admin 角色

### Input
- [ ] 所有使用者輸入在邊界驗證
- [ ] SQL 查詢已參數化
- [ ] HTML 輸出已編碼／跳脫
- [ ] 伺服器端抓取 URL 有 allowlist（不會 SSRF 到內部服務）

### Data
- [ ] 程式碼或版本控制中沒有 secret
- [ ] API 回應排除敏感欄位
- [ ] PII 靜態加密（如適用）

### Infrastructure
- [ ] 安全 header 已設定（CSP、HSTS 等）
- [ ] CORS 限制在已知 origin
- [ ] 相依套件已做漏洞稽核
- [ ] 錯誤訊息不曝露內部細節

### Supply Chain
- [ ] 只有一份權威 lockfile 已 commit；CI 使用該管理器的 frozen/immutable 安裝
- [ ] 原生 audit 已按可達性與修復風險分級處理；相依套件的安裝 script 除非明確核准否則一律封鎖
- [ ] 新相依已審查（擁有者、provenance、釋出時間、傳遞相依圖）

### AI / LLM (if used)
- [ ] 模型輸出視為不受信任（不進 eval/SQL/innerHTML/shell）
- [ ] secret 與其他使用者的資料不進 prompt
- [ ] 工具／agent 權限已限縮；破壞性操作要求確認
```
## 延伸閱讀

詳細的安全檢查清單與 commit 前驗證步驟，見 `references/security-checklist.md`。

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

## 警訊

- 使用者輸入直接進入資料庫查詢、shell 指令或 HTML 渲染
- 原始碼或 commit 歷史中有 secret
- 沒有身分驗證或授權檢查的 API endpoint
- 缺 CORS 設定，或用了萬用字元（`*`）origin
- auth endpoint 沒有速率限制
- Stack trace 或內部錯誤曝露給使用者
- 相依套件有已知 critical 漏洞、同一安裝邊界有互相競爭的 lockfile、安裝不可重現、或 script 被整批核准
- 伺服器抓取使用者提供的 URL 而沒有 allowlist（SSRF）
- LLM／模型輸出被丟進查詢、DOM、shell 或 `eval`
- secret、PII 或完整的 system prompt 被放進 LLM context window

## 驗證

實作安全相關程式碼後：

- [ ] 原生 audit 沒有未緩解、可達的 critical/high 發現；CI 保留權威 lockfile 並封鎖未審查的相依 script
- [ ] 原始碼與 git 歷史中沒有 secret
- [ ] 所有使用者輸入在系統邊界驗證
- [ ] 每個受保護的 endpoint 都檢查了身分驗證與授權
- [ ] 回應中有安全 header（用瀏覽器 DevTools 檢查）
- [ ] 錯誤回應不曝露內部細節
- [ ] auth endpoint 的速率限制已生效
- [ ] 伺服器端抓取 URL 都經過 allowlist 驗證（無 SSRF）
- [ ] LLM／模型輸出使用前都經過驗證與編碼（若有 AI 功能）
