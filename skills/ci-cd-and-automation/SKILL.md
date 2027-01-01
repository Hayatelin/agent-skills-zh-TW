---
name: ci-cd-and-automation
description: 自動化 CI/CD pipeline 的建置。Use when setting up or modifying build and deployment pipelines. Use when you need to automate quality gates, configure test runners in CI, or establish deployment strategies.
---

# CI/CD and Automation

## 概觀

把品質關卡自動化，讓任何變更都必須通過測試、lint、型別檢查與 build 才能進到 production。CI/CD 是其他所有 skill 的執法機制——它會抓到人類與 agent 漏掉的東西，而且對每一次變更都一致地執行。

**Shift Left（把問題往左推）：** 盡量在 pipeline 越早的階段抓到問題。lint 階段抓到的 bug 只花幾分鐘；同一個 bug 到 production 才被抓到就要花好幾小時。把檢查往上游搬——靜態分析先於測試，測試先於 staging，staging 先於 production。

**越快越安全：** 更小的批次、更頻繁的發布會降低風險，而不是提高風險。含 3 個變更的部署比含 30 個的好除錯。頻繁發布本身也會累積對發布流程的信心。

## 使用時機

- 為新專案建立 CI pipeline
- 新增或修改自動化檢查
- 設定部署 pipeline
- 某個變更應該觸發自動化驗證時
- 除錯 CI 失敗

## 品質關卡 pipeline

每次變更在 merge 前都要通過這些關卡：

```
Pull Request Opened
    │
    ▼
┌─────────────────┐
│   LINT CHECK     │  eslint, prettier
│   ↓ pass         │
│   TYPE CHECK     │  tsc --noEmit
│   ↓ pass         │
│   UNIT TESTS     │  jest/vitest
│   ↓ pass         │
│   BUILD          │  npm run build
│   ↓ pass         │
│   INTEGRATION    │  API/DB tests
│   ↓ pass         │
│   E2E (optional) │  Playwright/Cypress
│   ↓ pass         │
│   SECURITY AUDIT │  npm audit
│   ↓ pass         │
│   BUNDLE SIZE    │  bundlesize check
└─────────────────┘
    │
    ▼
  Ready for review
```

**任何關卡都不能跳過。** lint 失敗就修 lint——不要把規則關掉。測試失敗就修程式碼——不要把測試跳過。

## GitHub Actions 設定

### 基本 CI pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npx tsc --noEmit

      - name: Test
        run: npm test -- --coverage

      - name: Build
        run: npm run build

      - name: Security audit
        run: npm audit --audit-level=high
```

### 搭配資料庫的整合測試

```yaml
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: ci_user
          POSTGRES_PASSWORD: ${{ secrets.CI_DB_PASSWORD }}
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Run migrations
        run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
      - name: Integration tests
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://ci_user:${{ secrets.CI_DB_PASSWORD }}@localhost:5432/testdb
```

> **注意：** 就算只是 CI 專用的測試資料庫，帳密也要用 GitHub Secrets，不要寫死。這能養成好習慣，也能避免測試帳密不小心被拿去別的地方重用。

### E2E 測試

```yaml
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '22'
          cache: 'npm'
      - run: npm ci
      - name: Install Playwright
        run: npx playwright install --with-deps chromium
      - name: Build
        run: npm run build
      - name: Run E2E tests
        run: npx playwright test
      - uses: actions/upload-artifact@v6
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

## 把 CI 失敗餵回給 agent

CI 搭配 AI agent 的威力就在於這個回饋迴圈。當 CI 失敗時：

```
CI fails
    │
    ▼
Copy the failure output
    │
    ▼
Feed it to the agent:
"The CI pipeline failed with this error:
[paste specific error]
Fix the issue and verify locally before pushing again."
    │
    ▼
Agent fixes → pushes → CI runs again
```

**關鍵模式：**

```
Lint failure → Agent runs `npm run lint -- --fix` and commits
Type error  → Agent reads the error location and fixes the type
Test failure → Agent follows debugging-and-error-recovery skill
Build error → Agent checks config and dependencies
```

## 部署策略

### Preview 部署

每個 PR 都有一份 preview 部署可供人工測試：

```yaml
# Deploy preview on PR (Vercel/Netlify/etc.)
deploy-preview:
  runs-on: ubuntu-latest
  if: github.event_name == 'pull_request'
  steps:
    - uses: actions/checkout@v6
    - name: Deploy preview
      env:
        VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
        # 指明是哪個專案：全新 checkout 沒有 .vercel 資料夾，而 CLI
        # 在 runner 上無法詢問。`npx vercel link` 會把這兩個 ID 寫進
        # 你電腦上的 .vercel/project.json。
        VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
        VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
      run: npx vercel --token "$VERCEL_TOKEN"
```

### Feature flag

Feature flag 讓「部署」與「發布」解耦。把未完成或高風險的功能藏在 flag 後面部署出去，你就能：

- **把程式碼出貨但先不啟用。** 早點 merge 進 main，準備好了再啟用。
- **不用重新部署就能回退。** 關掉 flag，而不是 revert 程式碼。
- **對新功能做 canary。** 先開給 1% 使用者，再 10%，再 100%。
- **跑 A/B 測試。** 比較有無該功能的行為差異。

```typescript
// Simple feature flag pattern
if (featureFlags.isEnabled('new-checkout-flow', { userId })) {
  return renderNewCheckout();
}
return renderLegacyCheckout();
```

**Flag 的生命週期：** 建立 → 開給測試 → canary → 全量推出 → 移除 flag 與死碼。永遠不死的 flag 會變成技術債——建立時就先訂好清除日期。

### 分階段推出

```
PR merged to main
    │
    ▼
  Staging deployment (auto)
    │ Manual verification
    ▼
  Production deployment (manual trigger or auto after staging)
    │
    ▼
  Monitor for errors (15-minute window)
    │
    ├── Errors detected → Rollback
    └── Clean → Done
```

### 回退計畫

每次部署都應該是可逆的：

```yaml
# Manual rollback workflow
name: Rollback
on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to rollback to'
        required: true

jobs:
  rollback:
    runs-on: ubuntu-latest
    steps:
      - name: Rollback deployment
        env:
          VERSION: ${{ inputs.version }}
          VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
        run: |
          # 部署指定的先前版本。輸入值要透過 env 傳入，
          # 絕不要內插進腳本（shell injection）。runner
          # 沒有登入 Vercel，所以 CLI 需要明確給它 token。
          npx vercel rollback "$VERSION" --token "$VERCEL_TOKEN" --yes
```

## 環境管理

```
.env.example       → Committed (template for developers)
.env                → NOT committed (local development)
.env.test           → Committed (test environment, no real secrets)
CI secrets          → Stored in GitHub Secrets / vault
Production secrets  → Stored in deployment platform / vault
```

CI 永遠不該持有 production 的機密。CI 測試要用獨立的一組機密。

全新的 worktree 或 CI checkout 不會包含被 gitignore 的 fixture（`.env`、seed 資料、產生的 demo 內容）。要在品質關卡執行之前明確把它們準備好，否則關卡驗證的環境就不是你以為的那一個。

## CI 之外的自動化

### Dependabot / Renovate

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 5
```

### Build Cop 角色

指派一個人負責維持 CI 綠燈。build 壞掉時，Build Cop 的職責就是修好或 revert——而不是等那個把 build 弄壞的人來處理。這能避免大家都以為別人會修，導致壞掉的 build 一路累積。

### PR 檢查

- **必要 review：** merge 前至少 1 個核准
- **必要狀態檢查：** CI 必須通過才能 merge
- **Branch protection：** 禁止對 main 做 force-push
- **Auto-merge：** 所有檢查通過且已核准時，自動 merge

## CI 最佳化

當 pipeline 超過 10 分鐘時，依照影響力大小依序套用這些策略：

```
Slow CI pipeline?
├── Cache dependencies
│   └── Use the setup-node cache option (or actions/cache) for the package manager cache, not node_modules
├── Run jobs in parallel
│   └── Split lint, typecheck, test, build into separate parallel jobs
├── Only run what changed
│   └── Use path filters to skip unrelated jobs (e.g., skip e2e for docs-only PRs)
├── Use matrix builds
│   └── Shard test suites across multiple runners
├── Optimize the test suite
│   └── Remove slow tests from the critical path, run them on a schedule instead
└── Use larger runners
    └── GitHub-hosted larger runners or self-hosted for CPU-heavy builds
```

**範例：快取與平行化**
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm run lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npx tsc --noEmit

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: '22', cache: 'npm' }
      - run: npm ci
      - run: npm test -- --coverage
```

## 常見的自我合理化

| 自我合理化 | 現實 |
|---|---|
| 「CI 太慢了」 | 去最佳化 pipeline（見上方「CI 最佳化」），不要跳過它。一條 5 分鐘的 pipeline 可以省掉好幾小時的除錯。 |
| 「這變更很小，跳過 CI 吧」 | 再小的變更也會把 build 弄壞。而且對小變更來說 CI 本來就跑得快。 |
| 「這測試很 flaky，重跑一次就好」 | Flaky 測試會掩蓋真正的 bug，並浪費所有人的時間。去修好 flakiness。 |
| 「CI 之後再加」 | 沒有 CI 的專案會累積各種壞掉的狀態。第一天就把它建好。 |
| 「人工測試就夠了」 | 人工測試無法規模化，也不可重現。能自動化的就自動化。 |

## 危險訊號

- 專案裡根本沒有 CI pipeline
- CI 失敗被忽略或被消音
- 為了讓 pipeline 過關而在 CI 裡把測試停用
- 沒經過 staging 驗證就部署到 production
- 沒有回退機制
- 機密存在程式碼或 CI 設定檔裡（而不是 secrets manager）
- CI 時間很長卻沒有任何最佳化的努力

## 驗證

建立或修改 CI 之後：

- [ ] 所有品質關卡都到位（lint、型別、測試、build、audit）
- [ ] 每個 PR 與推向 main 的 push 都會跑 pipeline
- [ ] 失敗會擋住 merge（branch protection 已設定）
- [ ] CI 結果會回饋進開發迴圈
- [ ] 機密存放在 secrets manager，而不是程式碼裡
- [ ] 部署具備回退機制
- [ ] 測試套件的 pipeline 可在 10 分鐘內跑完
