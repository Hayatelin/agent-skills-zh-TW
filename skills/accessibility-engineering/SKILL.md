---
name: accessibility-engineering
description: 稽核既有介面是否符合 WCAG 2.2 AA，並修正找到的違規。Use when auditing a page or component for accessibility, running axe-core or pa11y, triaging a11y violations, or checking screen reader and contrast issues before shipping.
---

# 無障礙工程

## 概觀

無障礙不是最後的打磨步驟——它在許多司法管轄區是法律要求，是工程品質標準，也是出貨的先決條件。這個 skill 會稽核既有介面、為發現的問題分級，並修正經確認的違規。目標是符合 WCAG 2.2 AA，並以自動化工具與手動測試佐證。

## 使用時機

- 出貨前，面向使用者的變更需要無障礙稽核
- 有人回報 a11y 問題（例如「螢幕閱讀器讀不到這個」、「鍵盤導覽壞了」）
- 稽核既有介面是否合規
- 為 axe-core 或 pa11y 的發現分級
- 修正經確認的無障礙違規

**不要用於**從零打造新的 UI 元件；建構指引請用 `frontend-ui-engineering`。也不要用於純後端變更、CLI，或沒有 UI 輸出的程式庫程式碼。

## 工作流程

### 階段 1：轉介新的 UI 工作

元件建構、互動模式與 focus 管理的指引，請用 `../frontend-ui-engineering/SKILL.md`。不要在這裡重述那個 skill。等介面已經存在、需要稽核或修正時，再回到這個工作流程。

### 階段 2：執行自動化稽核

依以下順序執行無障礙檢查：

```bash
# 透過鎖定版本的 @axe-core/cli 執行 axe-core 規則（axe-core 套件本身不附 CLI）
npx --yes @axe-core/cli@4.13.0 http://localhost:3000 --exit

# 保留 JSON 給 accessibility-auditor 使用
npx --yes @axe-core/cli@4.13.0 http://localhost:3000 --dir ./a11y-reports --save axe.json

# 用鎖定版本的 pa11y 做 HTML 驗證（透過 HTML_CodeSniffer 執行 WCAG2AA 規則）
npx --yes pa11y@9.1.1 http://localhost:3000
```

若要合併報告，先以本 skill 的目錄為基準解析 [scripts/audit-a11y.sh](scripts/audit-a11y.sh) 的路徑，再執行 `bash "<absolute-skill-directory>/scripts/audit-a11y.sh" url <url> --json`。把 `<absolute-skill-directory>` 換成這份已載入的 `SKILL.md` 所在目錄的絕對路徑；以 plugin 或單一 skill 方式安裝時，它可能位於被稽核的專案之外。這支腳本會執行兩個鎖定版本的工具、記錄它們的狀態與版本，而且只要任一工具沒有產生有效報告就會失敗，而不是回報乾淨的結果。

檢視依嚴重程度分組的違規：
- **Critical** — 完全阻擋螢幕閱讀器存取（資訊性圖片缺少 alt 文字、空按鈕）
- **Serious** — 讓內容難以或無法存取（對比度過低、缺少標籤）
- **Moderate** — 造成混淆或額外負擔（標題層級跳級、多餘的 ARIA）
- **Minor** — 外觀性或漸進增強的問題（內層元素缺少 lang 屬性）

對每一項違規，都要在瀏覽器中檢視該元素，確認它是真正的問題（不是誤報）。

### 階段 3：手動測試

自動化檢查只是 smoke test，不是合規的證明。稽核要靠手動測試完成。

**鍵盤稽核：**
1. 用 Tab 走過每個互動元素——看得出自己在哪裡嗎？
2. 用 Enter/Space 觸發按鈕與連結
3. 用 Escape 關閉 modal
4. 用方向鍵瀏覽清單
5. 確認沒有鍵盤陷阱

**螢幕閱讀器稽核（macOS 用 VoiceOver，Windows 用 NVDA）：**
1. 依標題導覽（VoiceOver：Ctrl+Option+Cmd+H）——結構合乎邏輯嗎？
2. 依 landmark 導覽（用 Ctrl+Option+U 開啟轉輪，選擇 Landmarks）——各區域有標籤嗎？
3. 依連結導覽（用 Ctrl+Option+U 開啟轉輪，選擇 Links）——脫離上下文時，連結描述還看得懂嗎？
4. 操作表單——標籤有播報嗎？錯誤訊息有讀出來嗎？
5. 瀏覽動態更新的內容——變更有播報嗎？

**視覺稽核：**
1. 確認色彩對比度（文字 4.5:1、大字 3:1、UI 元件 3:1）
2. 縮放到 200%——版面會壞掉或重疊嗎？
3. 用強制色彩／高對比模式測試（Windows High Contrast）
4. 減少動態效果（prefers-reduced-motion）——動畫有停用嗎？
5. 測試 focus 可見性——focus 外框在所有背景上都看得到嗎？

### 階段 4：修正違規

對每一項發現，依序套用以下修正：

1. **修正根本原因** — 把 `<div>` 換成 `<button>`、加上 `<label>`、設定 `alt` 文字
2. **用 ARIA 當橋樑** — 若原生 HTML 無法表達該模式，再加上 ARIA 屬性
3. **測試修正結果** — 重新執行自動化檢查與手動驗證

以無障礙檢查清單（`references/shared/accessibility-checklist.md`）作為最低基準。

## 常見的自我合理化

| 合理化說法 | 現實 |
|---|---|
| 「a11y 之後再修」 | 拖延修正會在各元件間不斷累積，還可能產生法律責任。出貨前就要稽核。 |
| 「自動化工具全都抓到了」 | 自動化檢查無法證明鍵盤或螢幕閱讀器的行為。手動測試是必要的。 |
| 「螢幕閱讀器使用者只是極少數」 | 無障礙是要求，不是使用占比的計算題。鍵盤導覽、字幕與清楚的結構，也能幫助各種情境下的使用者。 |
| 「這是內部工具，不需要 a11y」 | 內部工具受同樣的法規約束。身心障礙的員工與約聘人員也需要能使用。 |
| 「我到處加 aria-label 就好」 | ARIA 是橋樑，不是地基。語意化 HTML 優先。濫用 ARIA 會增加維護負擔，還可能讓情況更糟。 |
| 「設計系統會處理無障礙」 | 設計系統提供的是無障礙的基礎元件。最後的成果是否無障礙，取決於你怎麼組合它們。 |
| 「稽核通過 axe-core 了，所以完成了」 | 把通過 axe-core 當成 smoke test，接著用螢幕閱讀器與鍵盤測試。Lighthouse 綠燈不代表健康檢查全數過關。 |

## 警訊

- 看起來可以點擊、卻無法用鍵盤 focus 的元素
- 以顏色作為狀態的唯一指標（紅色代表錯誤、綠色代表成功）
- 移除 focus 外框卻沒有可見的替代樣式
- 表單輸入缺少標籤
- 沒有標題階層，或標題層級跳級
- 空的或沒有標籤的按鈕與連結
- modal 沒有把 focus 困在裡面，或關閉時沒有還原 focus
- 有意義的圖片沒有 `alt` 文字（或裝飾性圖片缺少 `alt=""`）
- 觸控目標未達 SC 2.5.8 的 24x24 CSS px 尺寸或間距要求，且不符合例外條件（AA；44x44 是 AAA 目標，SC 2.5.5）
- 自動播放影片或音訊卻沒有控制項
- 低對比文字（尤其是 hover、停用狀態與 placeholder）

## 延伸閱讀

- `references/shared/accessibility-checklist.md` — WCAG 2.2 AA 速查表
- `../frontend-ui-engineering/SKILL.md` — 從一開始就打造無障礙元件
- `../../agents/accessibility-auditor.md` — 供深度審查使用的專門 a11y 稽核 persona

## 驗證

完成無障礙工作流程之後：

- [ ] 自動化稽核通過，沒有 Critical 或 Serious 違規
- [ ] 所有互動元素都能用鍵盤操作（Tab、Enter、Escape、方向鍵）
- [ ] 已用指名的瀏覽器 + AT 組合，驗證螢幕閱讀器依標題、landmark 與連結的導覽（或記錄為 `manual` 且未測試——絕不回報為已驗證）
- [ ] focus 順序與視覺順序一致
- [ ] 色彩對比度達到文字 4.5:1／大字 3:1／UI 元件 3:1
- [ ] 所有表單輸入都有關聯的標籤
- [ ] 所有圖片都有適當的 `alt` 文字
- [ ] 動態內容變更會播報（aria-live）
- [ ] 頁面在 200% 縮放下仍可使用，沒有內容遺失
- [ ] 觸控目標符合 SC 2.5.8 的 24x24 CSS px 尺寸或間距要求，或符合規範性例外（AA）；44x44 是進階的 AAA 目標（SC 2.5.5）
