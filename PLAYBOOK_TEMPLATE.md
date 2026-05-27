# AI 辅助项目治理手册 / AI-Assisted Project Governance Playbook

> **范本说明 / About This Template**  
> 本文档是从真实 AI 辅助重构项目（10764 行单文件 HTML → 三层架构）中提炼的治理模板。  
> 替换所有 `___` 占位符即可适配你的项目。双语是为了让中英文社区的 AI 开发者都能用。  
>  
> *Extracted from a real AI-assisted rebuild (10,764-line monolith → 3-tier architecture).  
> Replace all `PREFIX`, `DATA_LAYER`, and `___` placeholders to adapt. Bilingual so both CN and EN communities can use it.*

### Placeholder table / 占位符对照表

| Placeholder | Replace with | Example |
|-------------|--------------|---------|
| `PREFIX` | `localStorage` key prefix (one place only) | `cet4_`, `myapp_` |
| `DATA_LAYER` | Module path that loads JSON / API | `scripts/core/dataService.js` |
| `GLOBAL_VOCAB` | Legacy global array name (remove over time) | `VOCAB` |
| `___` | Your module / key / feature name | `flashcard`, `wrong` |

> **Disclaimer:** Case-study product names and exam/vocabulary data are **not** licensed by this template. Third-party APIs need your own privacy/compliance choices.

---

## 为什么这份文档有效 / Why This Document Works

### 它解决的核心问题 / The Core Problem It Solves

```
AI 写代码很快，但 AI 不会主动维护项目结构。
AI writes code fast. AI does not proactively maintain project structure.

结果：5000 行之后，每次加功能都像在垃圾填埋场上盖楼。
Result: after 5,000 lines, every feature feels like building on a landfill.
```

### 四个设计规律 / Four Design Patterns

**规律 1 / Pattern 1：制度不靠自觉 / Rules Don't Rely on Self-Discipline**

原则声明（"保持简单"）可以被 AI 合理化绕过去。Checklist（"□ 意图卡片不在范围栏已填"）绕不过去。
*Principles ("keep it simple") can be rationalized away by AI. A checkbox ("□ scope boundary filled") cannot.*

**规律 2 / Pattern 2：流程化 > 一次性 / Process Over One-Shot Fixes**

修一个 bug 只解决今天的问题。把 bug 归档为反模式条目，未来所有模块都不会重蹈覆辙。
*Fixing a bug solves today. Archiving it as an anti-pattern entry prevents it in every future module.*

**规律 3 / Pattern 3：外部记忆 > 会话记忆 / External Memory > Session Memory**

AI 每次新会话失忆。存储键注册表、决策日志、技术债清单——这些存在项目文件里，不依赖任何 AI 的上下文窗口。
*AI resets every session. Storage key registry, decision log, tech debt list — these live in project files, not in any AI's context window.*

**规律 4 / Pattern 4：止损点前置 / Stop-Loss Is Pre-Placed**

不是等人意识到"我钻牛角尖了"才停——是制度规定第 3 次失败就强制停止。不依赖人的直觉。
*Not "stop when you realize you're stuck" — the system mandates stop at the 3rd failed attempt. Doesn't depend on human intuition.*

### 为什么传统工程方法对 AI 辅助项目不够用 / Why Traditional Engineering Methods Fall Short for AI-Assisted Projects

| 传统方法 / Traditional | 对 AI 辅助项目的缺口 / Gap for AI-Assisted Projects |
|---|---|
| Code Review 靠同事 | 个人 + AI 没有同事，需要制度替代 |
| 架构决策靠团队讨论 | AI 不挑战你的架构，只会照做 |
| 技术债靠 Tech Lead 盯着 | 没有 Tech Lead，债悄悄积累到崩盘 |
| 知识传递靠文档和 onboarding | AI 每次会话从零开始，需要外挂知识库 |

**核心洞察 / Core Insight**：个人 + AI 编程模式，缺乏传统团队中"人"提供的治理功能（喊停、质疑、记录、约束）。这套文档就是用制度填补这个空缺。
*Solo + AI programming lacks the governance functions that humans provide in teams (stop signals, challenge, documentation, constraints). This document fills that gap with process.*

---

# 第一部分 / Part 1：架构宪法 / Architecture Constitution

> 每一条都是不可协商的底线。违反需要 Decision Log 明确记录理由。  
> *Each article is non-negotiable. Violation requires explicit justification in Decision Log.*

## 宪法 1 / Article 1 — 三层永不倒流 / Three Tiers, One-Way Only

```
data/*.json  →  scripts/**/*.js  →  pages/*.html + css/
     ↑              ↑                      ↑
  只放数据       只放逻辑              只放结构与样式
  Data only     Logic only            Structure & style only
```

- **禁止 / Forbidden**：HTML 内嵌超过 50 行数据定义 / inline data > 50 lines in HTML
- **禁止 / Forbidden**：JSON 文件内含函数、事件、DOM 操作 / functions, events, or DOM ops in JSON
- **允许 / Allowed**：HTML 内极少量启动脚本 / minimal bootstrap script in HTML: `import { initX } from '...'; initX();`

## 宪法 2 / Article 2 — 单一路径读数据 / Single Data Access Path

所有业务代码只通过 **`DATA_LAYER`**（如 `scripts/core/dataService.js`）获取数据：
*All business code reads data exclusively through **DATA_LAYER** (e.g. `scripts/core/dataService.js`):*

```js
// ✅
const words = await loadVocab();
const meaning = (await loadDictionary())[w];

// ❌ 禁止 / Forbidden — no new reliance on legacy globals
typeof GLOBAL_VOCAB !== 'undefined'
window.MY_INLINE_DATA_ARRAY
```

## 宪法 3 / Article 3 — 禁止字符串 onclick / No String onclick

```html
<!-- ❌ -->
<button onclick="removeItem(0)">

<!-- ✅ -->
<button data-action="remove" data-index="0">
```

模块内用事件委托（容器一个 listener + `_delegated` 守卫防重复绑定）。
*Use event delegation: one listener on container + `_delegated` guard against double-binding.*

## 宪法 4 / Article 4 — 存储键单一前缀 / Single Storage Key Prefix

`storage.js`（或等价封装）**只在一处**加前缀 `PREFIX`：

```js
// storage.js: localStorage.setItem(PREFIX + key, ...)
// ✅ 短键名 / short key only in arguments
saveData('wrong', list)     // → localStorage['PREFIX' + 'wrong']  e.g. cet4_wrong

// ❌ 禁止参数再写前缀 / don't repeat PREFIX in the argument
saveData('PREFIX_wrong')    // → PREFIX + PREFIX_wrong = double prefix bug
```

**首版发布前：** 提供一次性 `scripts/migrate-storage.js` 若键名曾变更。
*Before first public release: ship a one-time storage migrator if keys changed.*

## 宪法 5 / Article 5 — 横切能力走事件 / Cross-Cutting via Events

| 需求 / Need | ✅ | ❌ |
|-------------|-----|-----|
| 错题触发打卡 / wrong answer triggers streak | `emit('wrongbook:added')` | `if (typeof markStreak === 'function')` |
| 模块间联动 / cross-module联动 | `on('timer:phase', ...)` | `window.tmrToggle = ...` |

事件命名 / Event naming: `<domain>:<action>`，全小写 / all lowercase。  
Payload: 只传普通对象，不传 DOM 节点 / plain objects only, never DOM nodes.

## 宪法 6 / Article 6 — 用户内容不裸拼 HTML / Escape User Content

| 内容来源 / Source | 渲染方式 / Render method |
|---|---|
| 用户输入（笔记、错题）/ user input | `textContent` 或 `escapeHtml()` |
| 自有 JSON 静态内容 / own static JSON | 可 HTML，优先 textContent |
| 外部 API 返回 / external API | **必须转义 / must escape** — 视为不可信 |

## 宪法 7 / Article 7 — 数据进库必经校验 / Data Import Must Pass Validation

- 程序化 / scripted：`scripts/build/*.js` → `data/*.json` → 校验脚本 / verify script
- 手工 / manual：直接改 JSON → 必须 UTF-8 无 BOM → 过 `JSON.parse` 校验
- **禁止 / Forbidden**：从损坏的 HTML 片段"肉眼复制"而不跑校验

## 宪法 8 / Article 8 — 必须 HTTP 运行 / HTTP Serving Required

`fetch('./data/...')` 在 `file://` 下不可靠。  
本地用 `python server.py`（必须带 `charset=utf-8`）。  
不接受 "双击 HTML 能开" 作为验收标准。  
*"Double-click the HTML works" is not a valid acceptance criterion.*

## 宪法 9 / Article 9 — 每个模块可独立验证 / Each Module Independently Verifiable

最小交付 = 模块 + 测试入口 + 验证清单至少 1 行。未验证 ≠ 完成。  
*Minimal deliverable = module + test entry + at least 1 checklist item. Unverified ≠ done.*

## 宪法 10 / Article 10 — 不可恢复则文档化跳过 / Unrecoverable → Document & Skip

参考 BANKED_CLOZE（43 处数据损坏）：止损 → 记录原因 → Decision Log → 不投入第 4 次同类尝试。  
*Stop → document cause → Decision Log → no 4th attempt on the same dead data.*

---

# 第二部分 / Part 2：标准迁移流水线 / Standard Migration Pipeline

```
意图卡片       → 数据切片      → JSON 入库     → 模块骨架
Intent Card     Data Slice       JSON Import     Module Skeleton

→ Core 接线    → 页面接线      → 验证环       → 决策记录
   Core Wiring    Page Wiring     Verification    Decision Log
```

### 0. 意图卡片模板 / Intent Card Template

```markdown
## 模块 / Module：___
- 旧版入口 / Old entry point：___
- 用户故事 / User story：作为 ___，我能 ___
- 数据依赖 / Data dependency：vocab / dict / exercises / 无
- 存储依赖 / Storage keys：___
- 外部依赖 / External deps：API / FileReader / Audio / iframe
- 不在范围 / Out of scope：___
```

### 1–7 步关键检查点 / Key Checkpoints Per Step

| 步骤 / Step | 不可跳过的验证 / Non-Skippable Verification |
|-------------|----------------------------------------------|
| 1. 数据切片 | 源数据完整？有 U+FFFD？计数对？ |
| 2. JSON 入库 | JSON.parse 通过？FFFD count = 0？ |
| 3. 模块骨架 | export init* 存在？未引入全局变量？ |
| 4. Core 接线 | storage 键已登记？事件已登记？ |
| 5. 页面接线 | 无 onclick 字符串？无裸 innerHTML？ |
| 6. 验证环 | 自动化 + 浏览器 + 回归旧雷扫描 |
| 7. 决策记录 | Decision Log 追加一行 |

### 推荐迁移顺序 / Suggested migration order

*Adjust for your app; respect dependencies.*

```
Core + DATA_LAYER JSON loading
  → highest-value user module (e.g. flashcard / core loop)
  → exercises with JSON already extracted (cloze, quizzes)
  → wrongbook / notebook wired to real UI
  → reading / translation / writing content
  → heavy media (listening, video) last — IndexedDB, not localStorage Base64
  → cross-cutting popups (translation) after host panel exists
  → stats / timer / mascot via events only (no monkey-patch)
```

---

# 第三部分 / Part 3：存储规范 / Storage Specification

### 键名注册表 / Key Registry（新增必须登记 / Must Register New Keys）

| 短键名 / Short Key | 用途 / Purpose | 类型 / Type | 模块 / Module |
|-------------------|---------------|-------------|---------------|
| `___` | ___ | ___ | ___ |

### 规则 / Rules

- 参数永远用短键名，storage.js 自动加前缀 / *Always pass short key; storage.js adds prefix automatically*
- 单键 < 100KB / *Single key < 100KB*
- 音视频禁止 Base64 进 localStorage / *No Base64 audio/video in localStorage*

---

# 第四部分 / Part 4：模块契约表 / Module Contract Table

| 模块 / Module | init 签名 / Signature | 发出事件 / Emits | 订阅事件 / Subscribes | Storage 键 / Keys | DOM 容器 / Container |
|--------------|----------------------|------------------|----------------------|-------------------|---------------------|
| `___` | `init___(el)` → `{total}` | `___:init` | — | `___` | `#___` |

事件命名 / Event naming: `<domain>:<action>`  
Payload: 只传 `{ index, word, ... }`，不传 DOM 节点 / *plain objects, no DOM nodes*

---

# 第五部分 / Part 5：验证环 / Verification Loop

### 自动化 / Automated
- [ ] 模块 JS fetch → 200
- [ ] 数据条数断言（若适用）

### 浏览器手动 / Manual (Browser) — 不可省 / Mandatory
- [ ] 刷新无红错 / No red errors on refresh
- [ ] 核心路径点一遍 / Core user path works
- [ ] 刷新后状态持久化 / State persists after refresh

### 回归旧雷扫描 / Regression Scan
- [ ] 无 `onclick="` 在新生成的 HTML 中
- [ ] 无存储双前缀
- [ ] 无新增 `window.xxx` 全局函数

---

# 第六部分 / Part 6：反模式速查 / Anti-Pattern Quick Reference

| 症状 / Symptom | 错误做法 / Wrong Approach | 正确做法 / Right Approach |
|---------------|--------------------------|--------------------------|
| 单文件持续膨胀 / file keeps growing | 继续往里加 / keep adding | 模块 + pages |
| onclick 失效 / onclick broken | 动态拼 `onclick="..."` | data-action 委托 |
| 数据编码损坏 / corrupted encoding | 从坏源提取 / extract from bad source | 干净基线 + verify |
| 全局变量蔓延 / global var sprawl | `window.myState =` | 模块内 state |
| 存储爆炸 / storage explosion | localStorage 存大文件 | IndexedDB / 仅存路径 |
| 重复前缀 / double prefix | `saveData('prefix_x')` | `saveData('x')` |
| 静默 API 调用 / silent API calls | 默认开启 / on by default | 明示开关 / explicit toggle |
| 无验证提交 / commit without verification | "应该能跑" | Checklist 全勾 |
| 硬修损坏数据 / force-fix bad data | 第 N 个修复脚本 | 跳过 + 记录 |
| 30 分钟无验证狂写 / coding 30m without verify | 继续堆代码 | 停止 → 浏览器 → checklist |
| AI 说「应该能跑」/ "should work" | merge without checklist | Part 5 全勾 |

### 单文件复发信号 / Monolith regrowth signals

| Signal | Action |
|--------|--------|
| "Just put it in index.html to test" | ≤20 lines bootstrap only; logic in module |
| "Copy 300 lines from old file" | Logic only; no onclick / inline data |
| "Temporary window.foo" | Use `emit` / export |
| "Fix later" for 500-line block | Split now |

---

# 第七部分 / Part 7：技术债管理 / Technical Debt Management

维护 `TECH_DEBT.md`。每项格式 / *Format per entry*：

```markdown
| ID | 项 / Item | 严重度 / Severity | 计划 / Plan |
|----|----------|------------------|------------|
| TD-001 | ___ | 高/中/低 | ___ |
```

**规则 / Rule**：每个迭代至少消 1 项，或 Decision Log 说明延期原因。  
*At least 1 item resolved per iteration, or explicit deferral reason in Decision Log.*

---

# 第八部分 / Part 8：决策日志 / Decision Log

维护 `DECISION_LOG.md`。格式 / *Format*：

```markdown
| 日期 / Date | 决策 / Decision | 原因 / Reason | 影响 / Impact |
|-------------|----------------|---------------|---------------|
| YYYY-MM-DD | ___ | ___ | ___ |
```

**什么需要记 / What to log**：跳过功能、改存储格式、引入外部依赖、违反宪法。  
*Skip decisions, storage format changes, new external dependencies, constitution violations.*

---

# 第九部分 / Part 9：单模块迁移 Checklist / Single Module Migration Checklist

```markdown
### 模块 / Module：___  日期 / Date：___

**数据 / Data**
- [ ] JSON 已入库 / JSON imported
- [ ] 条数一致 / Count matches
- [ ] 无 U+FFFD
- [ ] verify 脚本 PASS

**代码 / Code**
- [ ] scripts/modules/<name>.js 存在 / exists
- [ ] 仅通过 DATA_LAYER 读数据 / reads data only via DATA_LAYER
- [ ] storage 键已登记 / keys registered
- [ ] 事件已登记 / events registered
- [ ] 无 onclick 字符串
- [ ] 用户输入不裸 innerHTML / user input escaped

**UI**
- [ ] pages/<name>.html 或 index 区域 / page or index area exists
- [ ] 样式来自 css/ 非复制粘贴 / styles from css/ not copy-paste

**验证 / Verification**
- [ ] Checklist 已更新
- [ ] 浏览器手动已做 / manual browser test done
- [ ] Decision Log 已追加 / appended

**范围 / Scope**
- [ ] 未 scope creep 到别面板 / no creep into other panels
```

---

# 第十部分 / Part 10：隧道视野止损 / Tunnel-Vision Stop-Loss

同一问题分类，最多 **3 次**尝试（换脚本、换编码、换正则算同类）。
*Maximum 3 attempts on the same problem category (different scripts, encodings, or regex count as same category).*

第 3 次仍失败 → 强制动作 / *Mandatory actions*：

1. 停止编码 15 分钟 / *Stop coding for 15 minutes*
2. 写 3 行：现象 / 已排除 / 最可能根因 / *Write: symptom / ruled out / most likely cause*
3. 选择：跳过并记录 **或** 换数据源 **或** 降 scope / *Choose: skip & document, or switch data source, or reduce scope*

**禁止**：第 5 个诊断脚本仍用同一损坏输入。
*Forbidden: 5th diagnostic script on the same corrupted input.*

---

# 第十一部分 / Part 11：迭代回顾 / Iteration retrospective

**每个迭代结束 10 分钟** / *10 minutes at end of each iteration:*

```markdown
## Retrospective YYYY-MM-DD
**Shipped:**
**Constitution violated? (which article):**
**New anti-pattern discovered:**
**Next session first action:**
**Tech debt: resolved / added:**
```

---

# 第十一部分 B / Part 11B：安全与隐私默认 / Security & privacy defaults

| Capability | Default | User control |
|------------|---------|--------------|
| External grammar API | off | explicit opt-in |
| External translation API | off | explicit opt-in |
| Third-party embeds (video) | click-to-load | no autoplay on load |

User-generated HTML rendering: **escape** (see Appendix B).

---

# 附录 A / Appendix A：如何把这份模板用到你的项目 / How to Adapt

1. Set **`PREFIX`** and **`DATA_LAYER`** in the placeholder table at the top
2. Copy `templates/DECISION_LOG.md`, `templates/TECH_DEBT.md` to your repo
3. **填宪法 1**：确定你的数据/逻辑/UI 三层边界
4. **跑一个模块**走完 §9 Checklist（或 `templates/MODULE_MIGRATION_CHECKLIST.md`）
5. **每次踩坑**追加到 §6 反模式表
6. **每次架构决策**追加到 DECISION_LOG
7. **定期回顾**：每 5–10 commits 扫 §3 键名表 + §7 技术债 + Part 11 回顾
8. Wire AI agents — see [docs/AI_AGENT_SETUP.md](docs/AI_AGENT_SETUP.md)

---

# 附录 B / Appendix B：`escapeHtml` (minimal)

```js
export function escapeHtml(s) {
  if (s == null) return '';
  return String(s)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}
```

---
*本模板从真实 AI 辅助重构项目中提炼。原始案例：一个 10764 行的 CET-4 英语学习单文件 HTML，通过 10 次 commit 重建为三层架构。详见 [docs/CASE_STUDY.md](docs/CASE_STUDY.md)。*
*Extracted from a real AI-assisted rebuild. See [docs/CASE_STUDY.md](docs/CASE_STUDY.md) in this repository.*
