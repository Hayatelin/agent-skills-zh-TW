---
name: frontend-ui-engineering
description: 打造 production 品質、無障礙、響應式的使用者介面。適用於建立或修改介面與頁面、建立元件、實作版面、符合 WCAG 無障礙要求、管理狀態，或當產出需要具備 production 質感、而非一眼就看出是 AI 生成的時候。Use when building or modifying interfaces and pages, creating components, implementing layouts, meeting WCAG accessibility requirements, managing state, or when the output needs to look and feel production-quality rather than AI-generated.
---

# 前端 UI 工程

## 總覽

打造無障礙、高效能、視覺上精緻的 production 品質使用者介面。目標是讓 UI 看起來像一流公司裡具備設計素養的工程師做出來的——而不是 AI 生成的。這代表要真正遵循設計系統、落實無障礙、細心設計互動模式，並且杜絕千篇一律的「AI 美學」。

## 使用時機

- 建立新的 UI 元件或頁面
- 修改既有的使用者介面
- 實作響應式版面
- 加入互動或狀態管理
- 修復視覺或 UX 問題

## 用專案現有的工具驗證

執行專案自己的測試、型別檢查或 lint 指令。不要只為了檢查自己的成果，就安裝框架、test runner 或型別檢查器；如果專案一個都沒有，就對照[驗證](#驗證)清單審查程式碼，並說明哪些項目你無法執行。

## 元件架構

### 檔案結構

與元件相關的東西全部放在一起（colocate）：

```
src/components/
  TaskList/
    TaskList.tsx          # 元件實作
    TaskList.test.tsx     # 測試
    TaskList.stories.tsx  # Storybook stories（如有使用）
    use-task-list.ts      # 自訂 hook（狀態較複雜時）
    types.ts              # 元件專屬型別（需要時）
```

### 元件模式

**優先用組合（composition），不要堆設定（configuration）：**

```tsx
// 好：可組合
<Card>
  <CardHeader>
    <CardTitle>Tasks</CardTitle>
  </CardHeader>
  <CardBody>
    <TaskList tasks={tasks} />
  </CardBody>
</Card>

// 避免：過度設定
<Card
  title="Tasks"
  headerVariant="large"
  bodyPadding="md"
  content={<TaskList tasks={tasks} />}
/>
```

**讓元件保持單一職責：**

```tsx
// 好：只做一件事
export function TaskItem({ task, onToggle, onDelete }: TaskItemProps) {
  return (
    <li className="flex items-center gap-3 p-3">
      <Checkbox checked={task.done} onChange={() => onToggle(task.id)} />
      <span className={task.done ? 'line-through text-muted' : ''}>{task.title}</span>
      <Button variant="ghost" size="sm" onClick={() => onDelete(task.id)}>
        <TrashIcon />
      </Button>
    </li>
  );
}
```

**把資料抓取和呈現分開：**

```tsx
// Container：負責資料
export function TaskListContainer() {
  const { tasks, isLoading, error, refetch, toggleTask, deleteTask } = useTasks();

  if (isLoading) return <TaskListSkeleton />;
  if (error) return <ErrorState message="Failed to load tasks" retry={refetch} />;
  if (tasks.length === 0) return <EmptyState message="No tasks yet" />;

  return <TaskList tasks={tasks} onToggle={toggleTask} onDelete={deleteTask} />;
}

// Presentation：負責渲染
export function TaskList({ tasks, onToggle, onDelete }: { tasks: Task[] } & Pick<TaskItemProps, 'onToggle' | 'onDelete'>) {
  return (
    <ul role="list" className="divide-y">
      {tasks.map(task => <TaskItem key={task.id} task={task} onToggle={onToggle} onDelete={onDelete} />)}
    </ul>
  );
}
```

## 狀態管理

**選擇能解決問題的最簡單做法：**

```
Local state (useState)           → 元件自身的 UI 狀態
Lifted state                     → 2-3 個 sibling 元件之間共享
Context                          → 主題、auth、locale（讀多寫少）
URL state (searchParams)         → 篩選、分頁、可分享的 UI 狀態
Server state (React Query, SWR)  → 帶快取的遠端資料
Global store (Zustand, Redux)    → 全 app 共享的複雜 client 狀態
```

**避免 prop drilling 超過 3 層。** 如果 props 一路穿過根本用不到它們的元件，就該引入 context 或重整元件樹。

## 遵循設計系統

### 以參考案例引導 UI 品質

當產品需要鮮明的視覺方向時，先蒐集證據，再選擇版面：

1. 搜尋可信的參考案例目錄，或使用產品團隊提供的參考案例。
2. 研究兩三個相關畫面。記錄它們在層級、密度、導覽、控制項、響應式行為與互動狀態上的決策。
3. 實作之前，把這些決策整理成一份簡短的設計契約。寫明這個畫面的任務、主要動作、必要狀態、響應式規則，以及要拒絕的模式。
4. 用產品自己的元件、token、內容與視覺語言，重建其中有用的結構。絕不要複製其他產品的品牌識別、專有文字、圖像或一模一樣的版面。

把參考案例當證據，不要當範本。如果沒有參考案例可用，就把假設記錄下來，並對照產品既有的設計系統驗證成果。

### 避開 AI 美學

AI 生成的 UI 有一眼可辨的固定套路，全部都要避免：

| AI 預設套路 | 為什麼有問題 | Production 品質做法 |
|---|---|---|
| 什麼都用紫色/靛藍 | 模型預設挑視覺上「安全」的色盤，讓每個 app 長得一模一樣 | 使用專案實際的色彩調色盤 |
| 到處都是漸層 | 漸層增加視覺雜訊，和多數設計系統相衝 | 平面色或符合設計系統的低調漸層 |
| 什麼都圓角到底（rounded-2xl） | 圓角開到最大是在傳達「友善」，卻無視真實設計中圓角半徑的層級 | 依設計系統使用一致的 border-radius |
| 制式 hero 區塊 | 套範本的版面，和實際內容或使用者需求毫無關聯 | 內容優先的版面 |
| Lorem ipsum 式的文案 | 佔位文字會掩蓋真實內容才會暴露的版面問題（長度、換行、溢出） | 貼近真實的佔位內容 |
| 到處塞超大 padding | 均一的大留白摧毀視覺層級，浪費螢幕空間 | 一致的間距尺度 |
| 罐頭卡片網格 | 均一網格是版面上的偷懶，無視資訊優先序與掃視動線 | 目的導向的版面 |
| 陰影堆滿的設計 | 層層陰影堆出的立體感會和內容搶注意力，還拖慢低階裝置的渲染 | 低調陰影或不用陰影，除非設計系統有規範 |

### 間距與版面

使用一致的間距尺度，不要自己發明數值：

```css
/* 依循尺度：0.25rem 為單位遞增（或依專案規範） */
/* 好 */    padding: 1rem;      /* 16px */
/* 好 */    gap: 0.75rem;       /* 12px */
/* 不好 */  padding: 13px;      /* 不在任何尺度上 */
/* 不好 */  margin-top: 2.3rem; /* 不在任何尺度上 */
```

### 字體排印

尊重文字層級：

```
h1 → 頁面標題（每頁只有一個）
h2 → 區段標題
h3 → 子區段標題
body → 預設內文
small → 次要/輔助文字
```

不要跳過標題層級，也不要把標題樣式套在非標題內容上。

### 色彩

- 使用語意化色彩 token：`text-primary`、`bg-surface`、`border-default`——不要直接寫 hex 值
- 確保足夠的對比度（一般文字 4.5:1，大字 3:1）
- 不要只靠顏色傳達資訊（同時使用圖示、文字或紋理）

## 無障礙（WCAG 2.1 AA）

每個元件都必須符合以下標準：

選單、dialog、tabs、listbox 與 combobox，要完全依照 [WAI-ARIA APG 模式](https://www.w3.org/WAI/ARIA/apg/patterns/)實作。

### 鍵盤導覽

```tsx
// 每個互動元素都必須可用鍵盤操作
<button onClick={handleClick}>Click me</button>        // ✓ 預設即可 focus
<div onClick={handleClick}>Click me</div>               // ✗ 無法 focus
<div role="button" tabIndex={0} onClick={handleClick}    // ✓ 但優先用 <button>
     onKeyDown={e => {
       if (e.key === 'Enter') handleClick();
       if (e.key === ' ') e.preventDefault();
     }}
     onKeyUp={e => {
       if (e.key === ' ') handleClick();
     }}>
  Click me
</div>
```

### ARIA 標籤

```tsx
// 為沒有可見文字的互動元素加上標籤
<button aria-label="Close dialog"><XIcon /></button>

// 為表單輸入加上標籤
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// 沒有可見 label 時改用 aria-label
<input aria-label="Search tasks" type="search" />
```

### Focus 管理

```tsx
// 內容變化時移動 focus
function Dialog({ isOpen, onClose }: DialogProps) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  // 開啟時把 focus 困在 dialog 內
  return (
    <dialog open={isOpen}>
      <button ref={closeRef} onClick={onClose}>Close</button>
      {/* dialog 內容 */}
    </dialog>
  );
}
```

### 有意義的空狀態與錯誤狀態

```tsx
// 不要顯示空白畫面
function TaskList({ tasks, onCreateTask }: { tasks: Task[]; onCreateTask: () => void }) {
  if (tasks.length === 0) {
    return (
      <div role="status" className="text-center py-12">
        <TasksEmptyIcon className="mx-auto h-12 w-12 text-muted" />
        <h3 className="mt-2 text-sm font-medium">No tasks</h3>
        <p className="mt-1 text-sm text-muted">Get started by creating a new task.</p>
        <Button className="mt-4" onClick={onCreateTask}>Create Task</Button>
      </div>
    );
  }

  return <ul role="list">...</ul>;
}
```

## 響應式設計

行動裝置優先，再往上擴展：

```tsx
// Tailwind：mobile-first 響應式
<div className="
  grid grid-cols-1      /* Mobile：單欄 */
  sm:grid-cols-2        /* Small：2 欄 */
  lg:grid-cols-3        /* Large：3 欄 */
  gap-4
">
```

在這些斷點測試：320px、768px、1024px、1440px。

## 載入與過場

```tsx
// Skeleton 載入（內容區不要用 spinner）
function TaskListSkeleton() {
  return (
    <div className="space-y-3" role="status" aria-busy="true" aria-label="Loading tasks">
      {Array.from({ length: 3 }).map((_, i) => (
        <div key={i} className="h-12 bg-muted animate-pulse rounded" />
      ))}
    </div>
  );
}

// Optimistic update 提升體感速度
function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: toggleTask,
    onMutate: async (taskId) => {
      await queryClient.cancelQueries({ queryKey: ['tasks'] });
      const previous = queryClient.getQueryData(['tasks']);

      // 清單載入完成前 `old` 是 undefined；這裡若出錯，請求就不會送出
      queryClient.setQueryData(['tasks'], (old?: Task[]) =>
        old?.map(t => t.id === taskId ? { ...t, done: !t.done } : t)
      );

      return { previous };
    },
    onError: (_err, _taskId, context) => {
      queryClient.setQueryData(['tasks'], context?.previous);
    },
    // mutation 結束後（不論成敗）重新抓取：onMutate 取消了所有進行中的抓取，而
    // 清單最後該顯示的是伺服器上的那份資料，不是預先猜測的結果
    onSettled: () => queryClient.invalidateQueries({ queryKey: ['tasks'] }),
  });
}
```

## 延伸閱讀

詳細的無障礙要求與測試工具，見 `references/shared/accessibility-checklist.md`。

## 常見的合理化說詞

| 合理化說詞 | 現實 |
|---|---|
| 「無障礙是加分項」 | 在許多司法管轄區它是法律要求，同時也是工程品質標準。 |
| 「響應式之後再做」 | 事後補做響應式設計，難度是一開始就做的 3 倍。 |
| 「設計還沒定稿，先不管樣式」 | 用設計系統的預設值。沒有樣式的 UI 給 reviewer 的第一印象就是壞掉的。 |
| 「這只是 prototype」 | Prototype 終究會變成 production 程式碼。地基一開始就要打好。 |
| 「AI 美學暫時先這樣沒關係」 | 它傳達的是低品質。從一開始就用專案實際的設計系統。 |

## 警訊

- 超過 200 行的元件（拆掉它）
- Inline style 或隨意的像素值
- 缺少錯誤狀態、載入狀態或空狀態
- 沒有做鍵盤導覽測試
- 只靠顏色表達狀態（紅/綠但沒有文字或圖示）
- 千篇一律的「AI 長相」（紫色漸層、超大卡片、罐頭版面）

## 驗證

UI 建好之後，能檢查的就用專案自己的工具檢查，其餘對照這份清單審查。不要只為了驗證就新增相依套件或安裝工具鏈；說明哪些檢查你無法執行。

- [ ] 元件渲染時 console 沒有錯誤
- [ ] 所有互動元素都能用鍵盤操作（用 Tab 走一遍整頁）
- [ ] 螢幕閱讀器能傳達頁面的內容與結構
- [ ] 響應式：在 320px、768px、1024px、1440px 都正常
- [ ] 載入、空、錯誤、成功與權限狀態，凡適用者都有處理
- [ ] 遵循專案的設計系統（間距、色彩、字體排印）
- [ ] 渲染出來的成果通過最後一道 UI 專屬的完工關卡審查
- [ ] 開發工具或 axe-core 沒有無障礙警告
