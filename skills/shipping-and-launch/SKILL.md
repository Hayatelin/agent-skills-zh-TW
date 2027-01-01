---
name: shipping-and-launch
description: 為正式上線做好準備。適用於準備部署到 production、詢問出貨前需要備妥什麼、需要上線前檢查清單、建置監控、規劃分階段發布，或需要回滾策略的時候。Use when preparing to deploy to production, or when asking what needs to be in place before shipping. Use when you need a pre-launch checklist, when setting up monitoring, when planning a staged rollout, or when you need a rollback strategy.
---

# 出貨與上線（Shipping and Launch）

## 概觀

有信心地出貨。目標不只是把東西部署上去——而是安全地部署：監控就位、回滾方案備妥、清楚知道成功長什麼樣子。每一次上線都應該是可逆的、可觀測的、漸進的。

## 適用時機

- 第一次把功能部署到 production
- 對使用者釋出重大變更
- 遷移資料或基礎設施
- 開放 beta 或早期存取計畫
- 任何帶有風險的部署（其實每一次都是）

## 上線前檢查清單

### 程式碼品質

- [ ] 所有測試通過（unit、integration、e2e）
- [ ] build 成功且沒有警告
- [ ] lint 與型別檢查通過
- [ ] 程式碼已審查並核准
- [ ] 沒有應該在上線前解決的 TODO 註解
- [ ] production 程式碼中沒有殘留 `console.log` 除錯語句
- [ ] 錯誤處理涵蓋可預期的失敗模式

### 資安

- [ ] 程式碼與版本控制中沒有任何 secret
- [ ] 該生態系的相依套件稽核（`npm audit`、`pip-audit`、`cargo audit` 等等）沒有 critical 或 high 等級的弱點
- [ ] 所有面向使用者的 endpoint 都有輸入驗證
- [ ] 身分驗證（authentication）與授權（authorization）檢查已就位
- [ ] 資安標頭已設定（CSP、HSTS 等）
- [ ] 身分驗證相關 endpoint 有 rate limiting
- [ ] CORS 設定為特定來源（不是萬用字元）

### 效能

- [ ] Core Web Vitals 落在「Good」門檻內
- [ ] 關鍵路徑上沒有 N+1 查詢
- [ ] 圖片已最佳化（壓縮、響應式尺寸、lazy loading）
- [ ] bundle 大小在預算內
- [ ] 資料庫查詢有適當的索引
- [ ] 靜態資源與重複查詢已設定快取

### 無障礙

- [ ] 所有互動元素都能用鍵盤操作
- [ ] 螢幕閱讀器能正確傳達頁面內容與結構
- [ ] 色彩對比符合 WCAG 2.1 AA（文字 4.5:1）
- [ ] modal 與動態內容的焦點管理正確
- [ ] 錯誤訊息描述清楚，且與表單欄位正確關聯
- [ ] axe-core 或 Lighthouse 沒有無障礙警告

### 基礎設施

- [ ] production 的環境變數已設定
- [ ] 資料庫 migration 已套用（或準備好套用）
- [ ] DNS 與 SSL 已設定
- [ ] 靜態資源已設定 CDN
- [ ] 日誌與錯誤回報已設定
- [ ] health check endpoint 存在且有回應

### 文件

- [ ] README 已更新任何新的環境建置需求
- [ ] API 文件為最新狀態
- [ ] 架構決策都已寫成 ADR
- [ ] Changelog 已更新
- [ ] 面向使用者的文件已更新（如適用）

## Feature Flag 策略

把功能藏在 feature flag 後面出貨，讓「部署」與「釋出」脫鉤：

```typescript
// 檢查 feature flag
const flags = await getFeatureFlags(userId);

if (flags.taskSharing) {
  // 新功能：任務分享
  return <TaskSharingPanel task={task} />;
}

// 預設：維持既有行為
return null;
```

**Feature flag 生命週期：**

```
1. DEPLOY（flag 關閉）       → 程式碼已在 production，但尚未啟用
2. ENABLE（團隊/beta）       → 在 production 環境做內部測試
3. GRADUAL ROLLOUT          → 5% → 25% → 50% → 100% 的使用者
4. MONITOR（每個階段）       → 觀察錯誤率、效能、使用者回饋
5. CLEAN UP                 → 全量發布後移除 flag 與失效的程式路徑
```

**規則：**
- 每個 feature flag 都要有負責人與到期日
- 全量發布後兩週內把 flag 清掉
- 不要巢狀使用 feature flag（組合數會指數成長）
- CI 要同時測試 flag 開與關兩種狀態

## 分階段發布

### 發布順序

```
1. DEPLOY 到 staging
   └── 在 staging 環境跑完整測試套件
   └── 手動 smoke test 關鍵流程

2. DEPLOY 到 production（feature flag 關閉）
   └── 確認部署成功（health check）
   └── 檢查錯誤監控（沒有新錯誤）

3. ENABLE 給團隊（對內部使用者開啟 flag）
   └── 團隊在 production 實際使用該功能
   └── 24 小時監控窗口

4. CANARY 金絲雀發布（對 5% 使用者開啟 flag）
   └── 監控錯誤率、延遲、使用者行為
   └── 比較指標：canary vs. 基準線
   └── 24-48 小時監控窗口
   └── 所有門檻都通過才前進（見下表）

5. GRADUAL 逐步擴大（25% -> 50% -> 100%）
   └── 每一步做同樣的監控
   └── 隨時可以退回前一個百分比

6. FULL 全量發布（對所有使用者開啟 flag）
   └── 監控一週
   └── 清理 feature flag
```

### 發布決策門檻

用這些門檻決定每個階段要前進、暫停還是回滾：

| 指標 | 前進（綠燈） | 暫停並調查（黃燈） | 回滾（紅燈） |
|--------|-----------------|-------------------------------|-----------------|
| 錯誤率 | 與基準線相差 10% 以內 | 高於基準線 10-100% | 超過基準線 2 倍 |
| P95 延遲 | 與基準線相差 20% 以內 | 高於基準線 20-50% | 高於基準線 50% 以上 |
| 前端 JS 錯誤 | 沒有新的錯誤類型 | 新錯誤出現在 <0.1% 的 session | 新錯誤出現在 >0.1% 的 session |
| 業務指標 | 持平或正向 | 下降 <5%（可能只是雜訊） | 下降 >5% |

### 何時回滾

出現以下任一情況，立即回滾：
- 錯誤率超過基準線 2 倍
- P95 延遲增加超過 50%
- 使用者回報的問題暴增
- 偵測到資料完整性問題
- 發現資安弱點

## 監控與可觀測性

### 要監控什麼

```
應用程式指標：
├── 錯誤率（總體與各 endpoint）
├── 回應時間（p50、p95、p99）
├── 請求量
├── 活躍使用者
└── 關鍵業務指標（轉換率、參與度）

基礎設施指標：
├── CPU 與記憶體使用率
├── 資料庫連線池使用量
├── 磁碟空間
├── 網路延遲
└── 佇列深度（如適用）

前端指標：
├── Core Web Vitals（LCP、INP、CLS）
├── JavaScript 錯誤
├── 從前端視角看到的 API 錯誤率
└── 頁面載入時間
```

### 錯誤回報

```typescript
// 設定帶回報功能的 error boundary
class ErrorBoundary extends React.Component<React.PropsWithChildren> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    // 回報到錯誤追蹤服務
    reportError(error, {
      componentStack: info.componentStack,
      userId: getCurrentUser()?.id,
      page: window.location.pathname,
    });
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback onRetry={() => this.setState({ hasError: false })} />;
    }
    return this.props.children;
  }
}

// 伺服器端錯誤回報
app.use((err: Error & { status?: number }, req: Request, res: Response, next: NextFunction) => {
  if (err.status && err.status >= 400 && err.status < 500) return res.status(err.status).json({ error: { code: 'CLIENT_ERROR', message: err.message } });

  reportError(err, {
    method: req.method,
    url: req.url,
    userId: req.user?.id,
  });

  // 不要把內部細節暴露給使用者
  res.status(500).json({
    error: { code: 'INTERNAL_ERROR', message: 'Something went wrong' },
  });
});
```

### 上線後驗證

上線後的第一個小時內：

```
1. 確認 health endpoint 回傳 200
2. 檢查錯誤監控儀表板（沒有新的錯誤類型）
3. 檢查延遲儀表板（沒有效能退化）
4. 手動測試關鍵使用者流程
5. 確認日誌有正常流入且可讀
6. 確認回滾機制可用（可以的話做一次演練）
```

## Error Budget（錯誤預算）發布關卡

服務的 error budget——你的 SLO 容許失敗的請求或時間比例——決定現在出貨安不安全。把它當成客觀的關卡——不是拿來談判的：

```
預算剩餘 > 20%   →  正常出貨；密切監控
預算剩餘 0–20%   →  只做慢速發布；不做高風險變更
預算耗盡         →  凍結功能開發；全力投入可靠性
預算重置         →  恢復正常步調；把讓預算回復的修正固定下來
```

canary 期間的高 burn rate（消耗預算的速度快於基準線步調），在上面的發布門檻表中屬於**暫停**訊號——把它和錯誤率升高同等看待。

## 回滾策略

每一次部署，都要在部署之前準備好回滾方案：

```markdown
## [功能/版本] 的回滾方案

### 觸發條件
- 錯誤率 > 基準線 2 倍
- P95 延遲 > [X]ms
- 使用者回報 [特定問題]

### 回滾步驟
1. 關閉 feature flag（如適用）
   或
1. 部署前一個版本：`git revert <commit> && git push`
2. 驗證回滾結果：health check、錯誤監控
3. 溝通：通知團隊已回滾

### 資料庫注意事項
- Migration [X] 有對應的回滾方式：<驗證過的指令或 runbook 連結>
- 新功能寫入的資料：[保留 / 清除]

### 回滾所需時間
- Feature flag：< 1 分鐘
- 重新部署前一版：< 5 分鐘
- 資料庫回滾：< 15 分鐘
```
## 延伸閱讀

- 每個變更在進入本清單前都必須先通過的全專案 Definition of Done，見 `references/shared/definition-of-done.md`
- 上線前資安檢查，見 `references/shared/security-checklist.md`
- 上線前效能檢查清單，見 `references/shared/performance-checklist.md`
- 上線前無障礙驗證，見 `references/shared/accessibility-checklist.md`
- 告警規則與綁定 SLO 的門檻，見 `observability-and-instrumentation`

## 常見的自我合理化

| 藉口 | 現實 |
|---|---|
| 「staging 都沒問題，production 也會沒問題」 | production 的資料、流量模式與邊界情況都不一樣。部署後一定要監控。 |
| 「這個功能不需要 feature flag」 | 每個功能都值得有一個開關（kill switch）。就算是「簡單」的變更也可能出事。 |
| 「監控是額外負擔」 | 沒有監控，代表你是從使用者的抱怨、而不是從儀表板發現問題。 |
| 「監控之後再補」 | 上線前就要加。看不到的東西你無法除錯。 |
| 「回滾等於承認失敗」 | 回滾是負責任的工程作法。把壞掉的功能硬推出去才是失敗。 |
| 「錯誤率看起來沒問題，繼續出貨吧」 | 要看 burn rate，不只看目前的錯誤率。消耗預算的速度快於基準線就是暫停訊號，即使個別門檻都是綠燈。 |

## 警訊

- 沒有回滾方案就部署
- production 沒有監控、沒有錯誤回報
- 大爆炸式發布（一次全上、沒有 staging）
- feature flag 沒有到期日也沒有負責人
- 部署後的第一個小時沒有人盯著
- production 環境設定靠記憶而不是靠程式碼管理
- 「今天是週五下午，上了吧」
- error budget 已耗盡，功能開發卻照常進行

## 驗證

部署前：

- [ ] 上線前檢查清單全部完成（各區塊全綠）
- [ ] feature flag 已設定（如適用）
- [ ] 回滾方案已寫成文件
- [ ] 監控儀表板已建好
- [ ] 已通知團隊即將部署

部署後：

- [ ] health check 回傳 200
- [ ] 錯誤率正常
- [ ] 延遲正常
- [ ] 關鍵使用者流程正常運作
- [ ] 日誌正常流入
- [ ] 回滾已測試過或確認隨時可用

每個已出貨的服務：

- [ ] 已訂好 error budget 政策：知道預算低於 20% 時、以及耗盡時各該採取什麼行動
