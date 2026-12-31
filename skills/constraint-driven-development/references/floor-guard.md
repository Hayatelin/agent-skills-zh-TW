# Floor guard：參考實作

`CONSTRAINTS.md` 裡每個有數字的面向，都對應到一個業界通用工具（步驟 4）。**底線**則沒有：它是以 diff 為範圍的檢查，針對步驟 6 的五種動作；如果沒有隨附的參考實作，每個 agent 都會自己發明一個，於是兩次執行（或一個 Python repo 和一個 Go repo）會產生兩個不同的防護。那正是這個 skill 存在所要消除的不確定性。

這就是那份參考實作。模式可以依你的技術棧調整；契約要維持完全相同。

## 契約

- **輸入：** merge base 與 working tree 之間的 diff（新增*與*移除的行，加上未追蹤的檔案）。只讀 `git diff` 的防護，會漏掉新檔案與已 stage 但尚未 commit 的工作。
- **偵測步驟 6 的五種動作：** `CONSTRAINTS.md` 裡被削弱的門檻、變簡單的測試（`.skip`、`.only`、被刪除的測試檔、從留下來的測試中移除的斷言）、被消音的檢查器（新的抑制註解）、沒做完的工作（stub 或空的 `catch`）、Exceptions 表格新增的一列。
- **Exit code：** `0` 乾淨，`1` 至少有一項違反底線（擋下變更），`2` 防護無法執行（沒有 merge base、不是 git repo）。絕不要把 `2` 讀成 `0`。
- **回報規則與位置，絕不回報比對到的機密值。** 遮蔽不是選配（步驟 4）。
- **收緊時安靜，放寬時大聲：** 只揭露降低標準的動作。

## 參考實作（Node，模式大致不綁技術棧）

```js
#!/usr/bin/env node
// floor-guard.mjs — 以 diff 為範圍，強制執行 CONSTRAINTS.md 的底線。
// 用法：node floor-guard.mjs [--base <ref>]   （預設 base：origin/main）
import { execFileSync } from 'node:child_process';

const base = (() => {
  const i = process.argv.indexOf('--base');
  return i > -1 ? process.argv[i + 1] : 'origin/main';
})();

// 只要兩邊不同，`git diff --no-index` 就會以 1 結束，而這對新檔案來說是正常情況，
// 所以保留那份輸出。其他任何失敗都是 null，而 null 絕不會被讀成乾淨。
const git = (args, { diffExit = false } = {}) => {
  try { return execFileSync('git', args, { encoding: 'utf8', stdio: ['ignore', 'pipe', 'pipe'] }); }
  catch (e) { return diffExit && e.status === 1 && typeof e.stdout === 'string' ? e.stdout : null; }
};
const bail = (msg) => { console.error('floor-guard: ' + msg); process.exit(2); };

// 從 work tree 的最上層執行。`git ls-files` 只列出目前目錄的子樹，而且是相對於該目錄，
// 所以從子資料夾啟動的防護會漏掉別處的未追蹤檔案，其餘檔案的名稱也會
// 和 `git diff` 不同，因為後者一律涵蓋整棵樹。
const top = git(['rev-parse', '--show-toplevel'])?.trim();
if (!top) bail('not inside a git work tree');
process.chdir(top);

// Merge base；寧可以 exit 2 退出，也不要把淺層／無根的 clone 假裝成乾淨。
const mergeBase = git(['merge-base', base, 'HEAD'])?.trim();
if (!mergeBase) bail('no merge base against ' + base);

// Unified diff 加上未追蹤的檔案（單靠 git diff 看不到新檔案）。
const tracked = git(['diff', '--unified=0', mergeBase, '--']);
if (tracked === null) bail('could not diff against ' + mergeBase);
const untrackedFiles = git(['ls-files', '--others', '--exclude-standard']);
if (untrackedFiles === null) bail('could not list untracked files');
const untracked = untrackedFiles.split('\n').filter(Boolean).map((f) => {
  const d = git(['diff', '--no-index', '--unified=0', '/dev/null', f], { diffExit: true });
  if (d === null) bail('could not diff untracked file ' + f);
  return d;
}).join('\n');
const diff = tracked + '\n' + untracked;

// 走訪 diff。`---` 與 `+++` 只有在檔案的 `diff` 行與第一個 `@@` hunk 之間才是檔案標頭；
// 在 hunk 裡每一行都是內容，所以新增的 `++i`（顯示為 `+++i`）或移除的
// `-- comment` 是變更，不是標頭。兩個標頭都會指出檔名，所以刪除
// （`+++ /dev/null`）仍保有名稱。每個 `@@ -old +new @@` 標頭會設定行號，
// 因此發現可以指出位置，而不必重複該行的文字。
const added = [], removed = [], deleted = [];
const pathOf = (s) => s.replace(/^[ab]\//, '').replace(/\t$/, ''); // 路徑含空格時，git 會在結尾加上 tab
let file = '', oldFile = '', inHeader = false, oldLine = 0, newLine = 0;
for (const line of diff.split('\n')) {
  if (line.startsWith('diff ')) inHeader = true;
  else if (line.startsWith('@@')) {
    inHeader = false;
    const m = /^@@ -(\d+)(?:,\d+)? \+(\d+)/.exec(line);
    if (m) { oldLine = Number(m[1]); newLine = Number(m[2]); }
  }
  else if (inHeader) {
    if (line.startsWith('--- ')) oldFile = pathOf(line.slice(4));
    else if (line.startsWith('+++ ')) {
      const newFile = pathOf(line.slice(4));
      file = newFile === '/dev/null' ? oldFile : newFile;
      if (newFile === '/dev/null') deleted.push(file);
    }
  }
  else if (line.startsWith('+')) added.push({ file, line: newLine++, text: line.slice(1) });
  else if (line.startsWith('-')) removed.push({ file, oldPath: oldFile, line: oldLine++, text: line.slice(1) });
  else if (line.startsWith(' ')) { oldLine++; newLine++; } // context 行，例如來自 diff.interHunkContext
}

// 發現只帶檔案與行號，絕不帶該行的文字：被抑制的行或 TODO 行，往往正好含有
// 類似機密的值，而報告最後會出現在終端機與 agent 的日誌裡。
const findings = [];
const flag = (rule, where) => findings.push({ rule, where });
const at = (l) => `${l.file}:${l.line}`; // 新增的行，以新檔案的行號編號
const atBase = (l) => `${l.oldPath}:${l.line} (removed)`; // 移除的行，名稱與行號都以 base 為準
// 測試檔的判定依檔名（app.test.js、app-test.js、app_test.go、test_app.py、AppTest.java）
// 或依所在資料夾。資料夾裡只有原始碼檔案算數，所以 tests/README.md 與 fixture 不算。
const CODE = '\\.(?:[cm]?[jt]sx?|py|rb|go|rs|java|kt|scala|php|cs|swift|dart|exs?|c|cc|cpp|sh|bats)$';
const TEST_FILE = new RegExp([
  '\\.(?:test|spec)\\.', '_test\\.', '(?:^|/)test_', '-test' + CODE, '[-_]spec' + CODE,
  '(?:Test|Tests|Spec)' + CODE, '(?:^|/)(?:tests?|__tests__|spec)/.*' + CODE,
].join('|'));
const isTest = (f) => TEST_FILE.test(f);
const isConstraints = (f) => /CONSTRAINTS\.md$/.test(f);

// 1. 被消音的檢查器——依你的生態系擴充這份清單。
const SUPPRESSIONS = /@ts-ignore|@ts-nocheck|eslint-disable|biome-ignore|# *noqa|# *type: *ignore|istanbul ignore|nosemgrep|gitleaks:allow|Stryker disable/;
// 4. 沒做完的工作。
const STUBS = /throw new (Error|NotImplemented).*[Nn]ot implemented|catch\s*\(\w*\)\s*\{\s*\}|catch\s*\{\s*\}|\bTODO\b|\bpass\s*# *stub/;
// 2. 變簡單的測試（新增的 skip）。
const SKIPS = /\.(skip|todo)\b|\bxit\(|\bxdescribe\(|@pytest\.mark\.skip|t\.Skip\(/;
// 從另一面看是同一件事：被 focus 的測試會關掉該檔案裡其他所有測試。`fit` 這一類
// 後面必須接測試名稱，這樣 `model.fit(X)` 才不會被算進去。
const FOCUS = /\b(?:it|test|describe|context|suite)(?:\.\w+)*\.only\b|(?<![.\w])f(?:it|describe|context)\s*\(?\s*['"`]/;

for (const l of added) {
  const { file, text } = l;
  if (SUPPRESSIONS.test(text)) flag('silenced-checker', at(l));
  if (STUBS.test(text)) flag('unfinished-work', at(l));
  if (SKIPS.test(text) || FOCUS.test(text)) flag('test-made-easier', at(l));
  if (isConstraints(file) && /^\| *(W|E)\d+ *\|/.test(text)) flag('new-exception', at(l));
}

// 2b. 被刪除的測試檔，或從仍然存在的測試檔中移除的斷言。
for (const f of deleted) if (isTest(f)) flag('test-deleted', `${f} (file deleted)`);
for (const l of removed) {
  if (isTest(l.file) && !deleted.includes(l.file) && /\b(expect|assert\w*|should)\b/.test(l.text)) {
    flag('assertion-removed', atBase(l));
  }
}

// 1b/2c. CONSTRAINTS.md 裡被削弱或移除的規則。規則是一個底線項目符號或一列表格，
// 以項目符號第一個冒號之前的文字，或該列的第一格來識別。每個數字
// 都帶有方向，從周圍的字詞讀出：下限（>=、at least、must not fall）
// 往下就是放寬，上限（<=、at most、under、must not grow）往上就是放寬。讀不出
// 方向的數字，只要有變就回報，因為防護分不出是收緊還是放寬，
// 而保持安靜是錯誤的預設行為。數字在各自的方向內
// 配對（第一個下限對第一個下限，依此類推），所以文字中別處
// 新增的數字不會讓配對錯位；編輯後找不到對應的門檻
// 就是被移除了，而新增的門檻則是收緊。
const ruleKey = (t) => {
  const s = t.trim();
  if (s.startsWith('|')) return s.split('|').map((c) => c.trim()).filter(Boolean)[0] ?? '';
  if (/^[-*] /.test(s)) return s.slice(2).split(':')[0].trim();
  return null; // 內文、標題、日期：不是規則
};
const isException = (t) => /^\| *(W|E)\d+ *\|/.test(t.trim());
const MIN_BEFORE = /(>=|>|≥|at least|minimum|\bmin\b|no less than|not fall|not drop)\s*$/;
const MAX_BEFORE = /(<=|<|≤|at most|maximum|\bmax\b|no more than|under|below|not grow|not exceed)\s*$/;
const MIN_AFTER = /^\s*\S*\s*(?:\|\s*)?(or more|or higher|must not fall|must not drop)/;
const MAX_AFTER = /^\s*\S*\s*(?:\|\s*)?(or less|or lower|must not grow|must not exceed)/;
const thresholds = (t) => {
  const out = [], re = /\d+(?:\.\d+)?/g;
  let m;
  while ((m = re.exec(t))) {
    const before = t.slice(Math.max(0, m.index - 24), m.index).toLowerCase();
    const after = t.slice(m.index + m[0].length, m.index + m[0].length + 40).toLowerCase();
    const dir = MIN_BEFORE.test(before) || MIN_AFTER.test(after) ? 'min'
      : MAX_BEFORE.test(before) || MAX_AFTER.test(after) ? 'max' : null;
    out.push({ n: Number(m[0]), dir });
  }
  return out;
};
const removedRules = removed.filter((l) => isConstraints(l.file) && ruleKey(l.text) !== null);
const addedRules = added.filter((l) => isConstraints(l.file) && ruleKey(l.text) !== null);
for (const r of removedRules) {
  const a = addedRules.find((x) => ruleKey(x.text) === ruleKey(r.text));
  if (!a) {
    if (!isException(r.text)) flag('rule-removed', atBase(r)); // 拿掉例外是收緊：保持安靜
    continue;
  }
  const before = thresholds(r.text), after = thresholds(a.text);
  let verdict = null;
  for (const dir of ['min', 'max', null]) {
    const was = before.filter((x) => x.dir === dir), now = after.filter((x) => x.dir === dir);
    was.forEach((b, i) => {
      const n = now[i];
      if (verdict) return;
      if (!n) verdict = 'threshold-removed';
      else if (n.n === b.n) return;
      else if (dir === 'min' ? n.n < b.n : dir === 'max' ? n.n > b.n : true) {
        verdict = dir ? 'threshold-loosened' : 'threshold-changed';
      }
    });
  }
  if (verdict) flag(verdict, `${atBase(r)} -> ${at(a)}`);
}

if (findings.length === 0) { console.log('floor-guard: clean'); process.exit(0); }
console.error('floor-guard: ' + findings.length + ' floor violation(s):');
for (const f of findings) console.error(`  [${f.rule}] ${f.where}`);
if (findings.some((f) => f.rule === 'rule-removed')) {
  console.error('\nA rule-removed finding can also mean the rule\'s label changed: rename a rule in one commit and change its thresholds in another.');
}
if (findings.some((f) => f.rule === 'threshold-removed')) {
  console.error('\nA threshold-removed finding can also mean a number gained or lost its direction words (">= 80%" becoming "80%", or the reverse): compare the two lines before assuming a threshold was deleted.');
}
console.error('\nEach is a move that lowers the bar. Fix the code, or route it through a tracked exception.');
process.exit(1);
```

## 如何改寫

- **只有模式是綁定技術棧的部分。** 把你所用語言的抑制、stub、skip 與 focus 寫法加進正規表達式；處理 diff 的管線、CONSTRAINTS.md 的檢查與 exit code 都維持原樣。
- **`.constraintsignore`**（每行一個 glob）可以讓你豁免防護原本會標記的路徑；標記之前，先拿每個新增行所屬的檔案與它比對，這樣真正的例外會是一個有追蹤的檔案，而不是一條被放寬的規則。
- **這是起點，不是成品。** 它刻意只做淺層的正規表達式比對：抓得到 agent 實際會走的、變回綠色的便宜捷徑，抓不到存心隱藏變更的人類。對於每個 diff 都要跑的檢查來說，這是正確的取捨。等你的需求超出它的能力，就改用真正的執行器（升級路徑第 3 級）。
