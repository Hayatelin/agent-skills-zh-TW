---
name: code-simplification
description: 為了可讀性而簡化程式碼。Use when refactoring code for clarity without changing behavior. Use when code works but is harder to read, maintain, or extend than it should be. Use when reviewing code that has accumulated unnecessary complexity. Use when asked to simplify, clean up, or reduce the nesting of a function or module that already works, even when the code is pasted inline and nothing else needs to change.
---

# Code Simplification

> 靈感來自 [Claude Code Simplifier plugin](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md)。這裡改寫成不綁特定模型、以流程為主的 skill，適用於任何 AI coding agent。

## 概觀

在完全保留行為的前提下降低複雜度，藉此簡化程式碼。目標不是行數變少——而是讓程式碼更好讀、更好懂、更好改、更好除錯。每一次簡化都必須通過一個簡單的檢驗：「新進的團隊成員看這一版，會比看原版更快看懂嗎？」

## 使用時機

- 功能已經會動、測試也過了，但實作感覺比它該有的樣子更笨重
- code review 中被標出可讀性或複雜度問題時
- 遇到深層巢狀邏輯、超長函式或語意不清的命名時
- 重構在時間壓力下趕出來的程式碼
- 把散落在多個檔案的相關邏輯收攏起來時
- merge 完引入了重複或不一致的變更之後

**不適用時機：**

- 程式碼已經乾淨好讀——不要為了簡化而簡化
- 你還不了解這段程式碼在做什麼——先看懂，再簡化
- 這段程式碼對效能很關鍵，而「比較簡單」的版本會明顯變慢
- 你即將整個重寫這個模組——簡化即將丟掉的程式碼是白費力氣

## 五個原則

### 1. 完全保留行為

不要改變程式碼「做什麼」——只改變它「怎麼表達」。所有輸入、輸出、副作用、錯誤行為與邊界情況都必須維持一模一樣。如果你不確定某個簡化是否保留了行為，就不要做。

```
ASK BEFORE EVERY CHANGE:
→ Does this produce the same output for every input?
→ Does this maintain the same error behavior?
→ Does this preserve the same side effects and ordering?
→ Do all existing tests still pass without modification?
```

### 2. 遵循專案慣例

簡化的意思是讓程式碼更貼近這個 codebase 的一致性，而不是把外來的偏好強加上去。簡化之前：

```
1. Read CLAUDE.md / project conventions
2. Study how neighboring code handles similar patterns
3. Match the project's style for:
   - Import ordering and module system
   - Function declaration style
   - Naming conventions
   - Error handling patterns
   - Type annotation depth
```

破壞專案一致性的簡化不是簡化——那只是攪動（churn）。

### 3. 清楚優先於聰明

當簡潔的版本需要讓人停下來在腦中解析一下時，明確的程式碼就比簡潔的程式碼好。

```typescript
// UNCLEAR: Dense ternary chain
const label = isNew ? 'New' : isUpdated ? 'Updated' : isArchived ? 'Archived' : 'Active';

// CLEAR: Readable mapping
function getStatusLabel(item: Item): string {
  if (item.isNew) return 'New';
  if (item.isUpdated) return 'Updated';
  if (item.isArchived) return 'Archived';
  return 'Active';
}
```

```typescript
// UNCLEAR: Chained reduces with inline logic
const result = items.reduce((acc, item) => ({
  ...acc,
  [item.id]: { ...acc[item.id], count: (acc[item.id]?.count ?? 0) + 1 }
}), {});

// CLEAR: Named intermediate step
const countById = new Map<string, number>();
for (const item of items) {
  countById.set(item.id, (countById.get(item.id) ?? 0) + 1);
}
```

### 4. 拿捏分寸

簡化也有它的失效模式：過度簡化。留意這些陷阱：

- **inline 得太兇**——把一個替概念命名的 helper 拿掉，反而讓呼叫端更難讀
- **把不相干的邏輯合併**——兩個簡單函式併成一個複雜函式，並沒有比較簡單
- **移除「沒必要的」抽象**——有些抽象是為了可擴充性或可測試性而存在，不是複雜度
- **為行數做最佳化**——目標不是行數變少，而是更容易理解

### 5. 把範圍限縮在有動到的地方

預設只簡化最近修改過的程式碼。除非有人明確要求擴大範圍，否則不要順手重構不相干的程式碼。沒有範圍限制的簡化會讓 diff 充滿雜訊，也有造成非預期 regression 的風險。

## 簡化流程

### 步驟 1：動手前先看懂（Chesterton's Fence）

在改動或移除任何東西之前，先搞懂它為什麼存在。這就是 Chesterton's Fence（切斯特頓的柵欄）：你在路中間看到一道柵欄卻不明白它為何在那，就不要把它拆掉。先搞懂理由，再判斷這個理由今天是否還成立。

```
BEFORE SIMPLIFYING, ANSWER:
- What is this code's responsibility?
- What calls it? What does it call?
- What are the edge cases and error paths?
- Are there tests that define the expected behavior?
- Why might it have been written this way? (Performance? Platform constraint? Historical reason?)
- Check git blame: what was the original context for this code?
```

如果你答不出這些問題，就還不到能簡化的時候。先多讀一些 context。

### 步驟 2：找出可簡化的機會

掃描以下這些模式——每一項都是具體的訊號，而不是模糊的「異味」：

**結構性複雜度：**

| 模式 | 訊號 | 簡化方式 |
|---------|--------|----------------|
| 深層巢狀（3 層以上） | 控制流程難以追蹤 | 把條件抽成 guard clause 或 helper 函式 |
| 超長函式（50 行以上） | 責任不只一個 | 拆成職責集中、命名具描述性的函式 |
| 巢狀三元運算 | 需要在腦中堆疊才能解析 | 換成 if/else 串、switch 或查表物件 |
| 布林參數旗標 | `doThing(true, false, true)` | 換成 options 物件或拆成不同函式 |
| 重複的條件判斷 | 同一個 `if` 檢查散落多處 | 抽成一個命名良好的述詞函式 |

**命名與可讀性：**

| 模式 | 訊號 | 簡化方式 |
|---------|--------|----------------|
| 過於泛用的名稱 | `data`、`result`、`temp`、`val`、`item` | 改成描述內容的名稱：`userProfile`、`validationErrors` |
| 縮寫名稱 | `usr`、`cfg`、`btn`、`evt` | 用完整單字，除非該縮寫是通用的（`id`、`url`、`api`） |
| 有誤導性的名稱 | 叫 `get` 的函式卻同時改動狀態 | 改名以反映實際行為 |
| 解釋「做了什麼」的註解 | `count++` 上面寫 `// increment counter` | 刪掉註解——程式碼本身已經夠清楚 |
| 解釋「為什麼」的註解 | `// Retry because the API is flaky under load` | 留著——它承載了程式碼無法表達的意圖 |

**冗餘：**

| 模式 | 訊號 | 簡化方式 |
|---------|--------|----------------|
| 重複的邏輯 | 同樣的 5 行以上出現在多處 | 抽成共用函式 |
| 死碼 | 到不了的分支、沒用到的變數、被註解掉的區塊 | 移除（先確認它真的是死的） |
| 沒必要的抽象 | 不帶任何價值的 wrapper | 把 wrapper inline 掉，直接呼叫底層函式 |
| 過度設計的模式 | 生產工廠的工廠、只有一個策略的 strategy | 換成簡單直接的做法 |
| 多餘的型別斷言 | 對已經能推導出型別的東西做轉型 | 移除該斷言 |

### 步驟 3：漸進式套用變更

一次只做一項簡化。每改一次就跑一次測試。**重構的變更要和功能或修 bug 的變更分開送出。** 一個既重構又加功能的 PR，其實是兩個 PR——拆開它。

```
FOR EACH SIMPLIFICATION:
1. Make the change
2. Run the test suite
3. If tests pass → commit (or continue to next simplification)
4. If tests fail → revert and reconsider
```

不要把多項簡化打包成一次沒測過的變更。萬一壞了，你必須知道是哪一項簡化造成的。

**500 行法則：** 如果一次重構會動到超過 500 行，就該投資在自動化上（codemod、sed 腳本、AST 轉換），而不是手動一個個改。到那個規模，手動編輯既容易出錯，review 起來也很折磨人。

### 步驟 4：驗證結果

所有簡化做完之後，退一步從整體評估：

```
COMPARE BEFORE AND AFTER:
- Is the simplified version genuinely easier to understand?
- Did you introduce any new patterns inconsistent with the codebase?
- Is the diff clean and reviewable?
- Would a teammate approve this change?
```

如果「簡化後」的版本反而更難懂或更難 review，就 revert。不是每一次簡化嘗試都會成功。

## 各語言的具體指引

### TypeScript / JavaScript

```typescript
// SIMPLIFY: Redundant return await
// Before
async function getUser(id: string): Promise<User> {
  return await userService.findById(id);
}
// After (keep `async`: without it, a synchronous throw in findById escapes instead of rejecting)
async function getUser(id: string): Promise<User> {
  return userService.findById(id);
}

// SIMPLIFY: Verbose conditional assignment
// Before
let displayName: string;
if (user.nickname) {
  displayName = user.nickname;
} else {
  displayName = user.fullName;
}
// After
const displayName = user.nickname || user.fullName;

// SIMPLIFY: Manual array building
// Before
const activeUsers: User[] = [];
for (const user of users) {
  if (user.isActive) {
    activeUsers.push(user);
  }
}
// After
const activeUsers = users.filter((user) => user.isActive);

// SIMPLIFY: Redundant boolean return
// Before
function isValid(input: string): boolean {
  if (input.length > 0 && input.length < 100) {
    return true;
  }
  return false;
}
// After
function isValid(input: string): boolean {
  return input.length > 0 && input.length < 100;
}
```

### Python

```python
# SIMPLIFY: Verbose dictionary building
# Before
result = {}
for item in items:
    result[item.id] = item.name
# After
result = {item.id: item.name for item in items}

# SIMPLIFY: Nested conditionals with early return
# Before
def process(data):
    if data is not None:
        if data.is_valid():
            if data.has_permission():
                return do_work(data)
            else:
                raise PermissionError("No permission")
        else:
            raise ValueError("Invalid data")
    else:
        raise TypeError("Data is None")
# After
def process(data):
    if data is None:
        raise TypeError("Data is None")
    if not data.is_valid():
        raise ValueError("Invalid data")
    if not data.has_permission():
        raise PermissionError("No permission")
    return do_work(data)
```

### React / JSX

```tsx
// SIMPLIFY: Verbose conditional rendering
// Before
function UserBadge({ user }: Props) {
  if (user.isAdmin) {
    return <Badge variant="admin">Admin</Badge>;
  } else {
    return <Badge variant="default">User</Badge>;
  }
}
// After
function UserBadge({ user }: Props) {
  const variant = user.isAdmin ? 'admin' : 'default';
  const label = user.isAdmin ? 'Admin' : 'User';
  return <Badge variant={variant}>{label}</Badge>;
}

// SIMPLIFY: Prop drilling through intermediate components
// Before — 先考慮用 context 或 composition 是不是更好的解法。
// 這是需要判斷的情況——把它標示出來，不要自動重構。
```

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「它會動，不用去碰它」 | 會動但難讀的程式碼，壞掉時也會很難修。現在簡化，能省下未來每一次變更的時間。 |
| 「行數越少一定越簡單」 | 一行的巢狀三元運算並不比五行的 if/else 簡單。簡潔講的是理解速度，不是行數。 |
| 「順手把這段不相干的也簡化一下」 | 沒有範圍限制的簡化會產生雜訊 diff，也會在你原本沒打算改的程式碼裡埋下 regression。專注在範圍內。 |
| 「型別已經讓它自我說明了」 | 型別說明的是結構，不是意圖。命名良好的函式解釋*為什麼*，比型別簽章解釋*是什麼*更有價值。 |
| 「這個抽象之後可能用得到」 | 不要保留臆測性的抽象。現在沒人用，它就是沒有價值的複雜度。刪掉，需要時再加回來。 |
| 「原作者一定有他的理由」 | 也許吧。去看 git blame——套用 Chesterton's Fence。但累積下來的複雜度往往沒有理由，它只是壓力下不斷迭代留下的殘渣。 |
| 「我順便在加功能時重構」 | 把重構和功能開發分開。混在一起的變更更難 review、更難 revert，在歷史紀錄裡也更難理解。 |

## 危險訊號

- 需要改測試才能過的簡化（你八成改到行為了）
- 「簡化後」的程式碼比原版更長、更難跟
- 依你個人偏好而非專案慣例來改名
- 因為「這樣程式碼比較乾淨」就把錯誤處理拿掉
- 簡化你並未完全理解的程式碼
- 把大量簡化打包成一次又大又難 review 的 commit
- 沒人要求，卻去重構當前任務範圍以外的程式碼

## 驗證

完成一輪簡化之後：

- [ ] 所有既有測試在未經修改的情況下通過
- [ ] build 成功且沒有新的 warning
- [ ] linter／formatter 通過（沒有風格上的退步）
- [ ] 每一項簡化都是可 review 的漸進式變更
- [ ] diff 乾淨——沒有混入不相干的變更
- [ ] 簡化後的程式碼遵循專案慣例（已對照 CLAUDE.md 或等效文件檢查）
- [ ] 沒有移除或削弱任何錯誤處理
- [ ] 沒有留下死碼（未使用的 import、到不了的分支）
- [ ] 團隊成員或 review agent 會認定這次變更是淨改善並予以核准
