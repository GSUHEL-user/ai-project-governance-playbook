# AI Project Governance Playbook

**Governance templates for solo developers working with AI coding agents** — constitution, migration pipeline, checklists, and external memory (decision log + tech debt) so structure does not collapse after ~5k lines.

[中文说明](#中文) · [Quick start](#quick-start) · [Files](#repository-layout)

---

## Why this exists

AI writes code fast but does not maintain architecture. Teams have code review; **solo + AI** often has nobody to say stop, document decisions, or enforce boundaries. This playbook fills that gap with **process**, not willpower.

**Case study:** a 10,764-line CET-4 learning app (monolith HTML) rebuilt into a 3-tier layout (`data/` → `scripts/` → `pages/`) over 10 commits. See [docs/CASE_STUDY.md](docs/CASE_STUDY.md).

> **Disclaimer:** The template is MIT-licensed. Case-study product names, exam content, and vocabulary data are **not** included here and are not granted by this license. Third-party APIs (translation, grammar check) require your own compliance choices.

---

## Quick start

1. **Copy** into your repo root (or `docs/governance/`):
   - `PLAYBOOK_TEMPLATE.md`
   - `templates/DECISION_LOG.md`
   - `templates/TECH_DEBT.md`
   - `templates/MODULE_MIGRATION_CHECKLIST.md`
2. **Replace placeholders** — see [PLAYBOOK_TEMPLATE.md — Placeholder table](PLAYBOOK_TEMPLATE.md#placeholder-table-占位符对照表).
3. **Set** `PREFIX` in your storage wrapper (e.g. `myapp_` → `localStorage['myapp_wrong']`).
4. **Migrate one module** using Part 9 checklist; append one row to `DECISION_LOG.md`.
5. **Point your AI agent** at the playbook (Cursor rules / `AGENTS.md`) — see [docs/AI_AGENT_SETUP.md](docs/AI_AGENT_SETUP.md).

---

## Repository layout

| Path | Purpose |
|------|---------|
| [PLAYBOOK_TEMPLATE.md](PLAYBOOK_TEMPLATE.md) | Main constitution + pipeline (bilingual CN/EN) |
| [templates/DECISION_LOG.md](templates/DECISION_LOG.md) | Architecture decision log (empty template) |
| [templates/TECH_DEBT.md](templates/TECH_DEBT.md) | Technical debt register |
| [templates/MODULE_MIGRATION_CHECKLIST.md](templates/MODULE_MIGRATION_CHECKLIST.md) | Per-module migration checklist |
| [docs/CASE_STUDY.md](docs/CASE_STUDY.md) | Real rebuild summary (English learning app) |
| [docs/AI_AGENT_SETUP.md](docs/AI_AGENT_SETUP.md) | Cursor / Copilot / Claude usage |
| [LICENSE](LICENSE) | MIT |

---

## Core ideas (30 seconds)

1. **Three tiers, one-way:** `data` → `scripts` → `pages` + `css` (never inline huge datasets in HTML).
2. **Single data access path** — one module loads JSON; no new global `VOCAB`-style variables.
3. **No string `onclick`** — event delegation + `data-action`.
4. **External memory** — `DECISION_LOG.md`, `TECH_DEBT.md`, storage key registry (AI forgets each session).
5. **Stop-loss at 3 attempts** on the same dead data (e.g. unrecoverable encoding corruption).

---

## Contributing

Issues and PRs welcome: anti-patterns, clearer checklists, translations. Keep the template **generic**; put project-specific notes in `docs/CASE_STUDY.md` or your own repo.

---

## 中文

### 这是什么？

面向 **个人开发者 + AI 编程助手** 的项目治理模板：十条架构宪法、标准迁移流水线、验证环、技术债与决策日志。目标是在项目变大后仍能 **可控、可验证、可复盘**，避免再次长成万行单文件。

### 快速开始

见上文 [Quick start](#quick-start)。主文档为双语 [PLAYBOOK_TEMPLATE.md](PLAYBOOK_TEMPLATE.md)。

### 案例

见 [docs/CASE_STUDY.md](docs/CASE_STUDY.md)（10764 行 HTML 单文件 → 三层架构 Rebuild）。

---

## License

[MIT](LICENSE)
