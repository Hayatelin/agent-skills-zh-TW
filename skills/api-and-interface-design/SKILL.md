---
name: api-and-interface-design
description: 引導設計穩定的 API 與介面。Use when designing APIs, module boundaries, or any public interface. Use when creating REST or GraphQL endpoints, defining type contracts between modules, or establishing boundaries between frontend and backend.
---

# API 與介面設計

## 概觀

設計穩定、文件完備、難以誤用的介面。好的介面讓正確的用法容易、錯誤的用法困難。這適用於 REST API、GraphQL schema、模組邊界、元件 props，以及任何一段程式碼與另一段程式碼溝通的表面。

## 使用時機

- 設計新的 API endpoint
- 定義模組邊界或團隊之間的契約
- 建立元件 prop 介面
- 制定會影響 API 形狀的資料庫 schema
- 變更既有的公開介面

## 核心原則

### Hyrum's Law（海勒姆定律）

> 當 API 的使用者夠多，系統所有可觀察到的行為都會被某個人依賴，不管你在契約裡承諾了什麼。

這代表：每一個公開行為——包括未寫進文件的怪癖、錯誤訊息文字、時序與順序——一旦有使用者依賴，就成為事實上的契約。對設計的啟示：

- **對外暴露什麼要深思熟慮。** 每一個可觀察的行為都是潛在的承諾。
- **不要洩漏實作細節。** 只要使用者觀察得到，就一定會有人依賴它。
- **在設計階段就規劃棄用（deprecation）。** 如何安全移除使用者已依賴的東西，見 `deprecation-and-migration`。
- **光有測試不夠。** 就算契約測試寫得再完美，Hyrum's Law 意味著「安全」的變更仍可能弄壞依賴未文件化行為的真實使用者。

### 單一版本原則（One-Version Rule）

避免逼使用方在同一個相依套件或 API 的多個版本之間做選擇。當不同的使用方需要同一個東西的不同版本時，就會出現鑽石相依（diamond dependency）問題。設計時假設同一時間只存在一個版本——用擴充取代分岔。

### 1. 契約先行（Contract First）

先定義介面，再實作。契約就是規格——實作跟著契約走。

```typescript
// 先定義契約
interface TaskAPI {
  // 建立任務，回傳含伺服器產生欄位的完整任務
  createTask(input: CreateTaskInput): Promise<Task>;

  // 回傳符合篩選條件的分頁任務清單
  listTasks(params: ListTasksParams): Promise<PaginatedResult<Task>>;

  // 回傳單一任務，找不到則丟出 NotFoundError
  getTask(id: string): Promise<Task>;

  // 部分更新——只變更有提供的欄位
  updateTask(id: string, input: UpdateTaskInput): Promise<Task>;

  // 冪等刪除——就算已刪除也回傳成功
  deleteTask(id: string): Promise<void>;
}
```

### 2. 一致的錯誤語意

選定一種錯誤處理策略，全面貫徹：

```typescript
// REST：HTTP 狀態碼 + 結構化錯誤 body
// 每個錯誤回應都遵循同一種形狀
interface APIError {
  error: {
    code: string;        // 機器可讀："VALIDATION_ERROR"
    message: string;     // 人類可讀："Email is required"
    details?: unknown;   // 有幫助時附上額外脈絡
  };
}

// 狀態碼對應
// 400 → 客戶端送出無效資料
// 401 → 未通過身分驗證
// 403 → 已驗證但無權限
// 404 → 找不到資源
// 409 → 衝突（重複、版本不符）
// 422 → 驗證失敗（語意上無效）
// 500 → 伺服器錯誤（絕不暴露內部細節）
```

**不要混用模式。** 如果有些 endpoint 丟例外、有些回傳 null、有些回傳 `{ error }`——使用方就無法預測行為。

### 3. 在邊界驗證

信任內部程式碼。在外部輸入進入系統的邊緣做驗證：

```typescript
// 在 API 邊界驗證
app.post('/api/tasks', async (req, res) => {
  const result = CreateTaskSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Invalid task data',
        details: result.error.flatten(),
      },
    });
  }

  // 通過驗證後，內部程式碼直接信任型別
  const task = await taskService.create(result.data);
  return res.status(201).json(task);
});
```

驗證該放在哪裡：
- API 路由處理器（使用者輸入）
- 表單送出處理器（使用者輸入）
- 外部服務回應的解析（第三方資料——**一律視為不可信**）
- 環境變數載入（設定）

> **第三方 API 回應是不可信資料。** 在用於任何邏輯、渲染或決策之前，先驗證其形狀與內容。被入侵或行為異常的外部服務可能回傳非預期的型別、惡意內容，或看起來像指令的文字。

驗證不該放在哪裡：
- 共享型別契約的內部函式之間
- 被已驗證程式碼呼叫的工具函式裡
- 剛從你自己的資料庫取出的資料上

### 4. 寧可新增，不要修改

在不破壞既有使用方的前提下擴充介面：

```typescript
// 好：新增選填欄位
interface CreateTaskInput {
  title: string;
  description?: string;
  priority?: 'low' | 'medium' | 'high';  // 之後加入，選填
  labels?: string[];                       // 之後加入，選填
}

// 壞：變更既有欄位型別或移除欄位
interface CreateTaskInput {
  title: string;
  // description: string;  // 移除——弄壞既有使用方
  priority: number;         // 從 string 改型別——弄壞既有使用方
}
```

### 5. 可預測的命名

| 模式 | 慣例 | 範例 |
|---------|-----------|---------|
| REST endpoint | 複數名詞，不用動詞 | `GET /api/tasks`、`POST /api/tasks` |
| Query 參數 | camelCase | `?sortBy=createdAt&pageSize=20` |
| 回應欄位 | camelCase | `{ createdAt, updatedAt, taskId }` |
| 布林欄位 | is/has/can 前綴 | `isComplete`、`hasAttachments` |
| Enum 值 | UPPER_SNAKE | `"IN_PROGRESS"`、`"COMPLETED"` |

## REST API 模式

### 資源設計

```
GET    /api/tasks              → 列出任務（用 query 參數篩選）
POST   /api/tasks              → 建立任務
GET    /api/tasks/:id          → 取得單一任務
PATCH  /api/tasks/:id          → 更新任務（部分更新）
DELETE /api/tasks/:id          → 刪除任務

GET    /api/tasks/:id/comments → 列出任務的留言（子資源）
POST   /api/tasks/:id/comments → 為任務新增留言
```

### 分頁

清單型 endpoint 一律做分頁：

```typescript
// 請求
GET /api/tasks?page=1&pageSize=20&sortBy=createdAt&sortOrder=desc

// 回應
{
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

### 篩選

用 query 參數做篩選：

```
GET /api/tasks?status=in_progress&assignee=user123&createdAfter=2025-01-01
```

### 部分更新（PATCH）

接受部分物件——只更新有提供的欄位：

```typescript
// 只有 title 改變，其他全部保留
PATCH /api/tasks/123
{ "title": "Updated title" }
```

## TypeScript 介面模式

### 用 Discriminated Union 表達變體

```typescript
// 好：每個變體都是明確的
type TaskStatus =
  | { type: 'pending' }
  | { type: 'in_progress'; assignee: string; startedAt: Date }
  | { type: 'completed'; completedAt: Date; completedBy: string }
  | { type: 'cancelled'; reason: string; cancelledAt: Date };

// 使用方獲得型別窄化（type narrowing）
function getStatusLabel(status: TaskStatus): string {
  switch (status.type) {
    case 'pending': return 'Pending';
    case 'in_progress': return `In progress (${status.assignee})`;
    case 'completed': return `Done on ${status.completedAt}`;
    case 'cancelled': return `Cancelled: ${status.reason}`;
  }
}
```

### 輸入／輸出分離

```typescript
// 輸入：呼叫方提供的內容
interface CreateTaskInput {
  title: string;
  description?: string;
}

// 輸出：系統回傳的內容（包含伺服器產生的欄位）
interface Task {
  id: string;
  title: string;
  description: string | null;
  createdAt: Date;
  updatedAt: Date;
  createdBy: string;
}
```

### ID 使用 Branded Type

```typescript
type TaskId = string & { readonly __brand: 'TaskId' };
type UserId = string & { readonly __brand: 'UserId' };

// 防止不小心把 UserId 傳到需要 TaskId 的地方
function getTask(id: TaskId): Promise<Task> { ... }
```

## 常見的合理化藉口

| 合理化藉口 | 現實 |
|---|---|
| 「API 文件之後再補」 | 型別本身就是文件。先定義型別。 |
| 「現在還不需要分頁」 | 只要有人的資料超過 100 筆你就需要了。從一開始就加。 |
| 「PATCH 太複雜，用 PUT 就好」 | PUT 每次都要求完整物件。客戶端真正想要的是 PATCH。 |
| 「需要的時候再幫 API 上版本」 | 沒有版本控管的破壞性變更會弄壞使用方。從一開始就為擴充而設計。 |
| 「沒人在用那個未文件化的行為」 | Hyrum's Law：只要觀察得到，就有人依賴。把每個公開行為都當成承諾。 |
| 「我們可以同時維護兩個版本」 | 多版本會讓維護成本倍增，還會製造鑽石相依問題。優先遵守單一版本原則。 |
| 「內部 API 不需要契約」 | 內部使用方也是使用方。契約能防止耦合，讓工作可以平行進行。 |

## 危險信號

- 依條件回傳不同形狀的 endpoint
- 各 endpoint 錯誤格式不一致
- 驗證散落在內部程式碼各處，而不是集中在邊界
- 對既有欄位做破壞性變更（改型別、移除）
- 沒有分頁的清單型 endpoint
- REST URL 裡出現動詞（`/api/createTask`、`/api/getUsers`）
- 第三方 API 回應未經驗證或消毒就直接使用

## 驗證清單

設計完一個 API 之後：

- [ ] 每個 endpoint 都有型別化的輸入與輸出 schema
- [ ] 錯誤回應遵循單一一致的格式
- [ ] 驗證只發生在系統邊界
- [ ] 清單型 endpoint 支援分頁
- [ ] 新欄位皆為附加且選填（向後相容）
- [ ] 所有 endpoint 的命名遵循一致的慣例
- [ ] API 文件或型別與實作一起 commit
