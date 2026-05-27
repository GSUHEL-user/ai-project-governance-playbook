# AI Agent Setup (Cursor, Copilot, Claude, etc.)

## Goal

Make the playbook **visible every session**, so the agent cannot claim "done" without checklist evidence.

## Cursor

1. Copy [PLAYBOOK_TEMPLATE.md](../PLAYBOOK_TEMPLATE.md) principles into `.cursor/rules/governance.mdc` (or reference the file).
2. Example rule frontmatter:

```yaml
---
description: Project governance — constitution, migration pipeline, verification
alwaysApply: true
---
```

3. Rule body (short):

- Follow `PLAYBOOK_TEMPLATE.md` Articles 1–10.
- Before finishing a module: complete `templates/MODULE_MIGRATION_CHECKLIST.md`.
- Never add string `onclick`; use `data-action` + delegation.
- Never call `saveData('PREFIX_key')` — only short keys; PREFIX is added in storage wrapper.
- Log skips and constitution violations in `DECISION_LOG.md`.

## AGENTS.md (optional)

At repo root:

```markdown
## Governance
Read PLAYBOOK_TEMPLATE.md before structural changes.
Per-module work: copy templates/MODULE_MIGRATION_CHECKLIST.md.
```

## Session prompt (paste when starting work)

```text
@PLAYBOOK_TEMPLATE.md @templates/MODULE_MIGRATION_CHECKLIST.md
Task: migrate module [NAME]. Fill intent card (Part 2 §0) first.
Do not mark complete until checklist is satisfied and Decision Log updated.
```

## What to forbid the agent from saying

- "Should work" without browser verification  
- "Quickly paste into index.html for now" (Article 1 violation)  
- "We'll refactor later" for a new 500-line block (signal: monolith regrowth)  

## Privacy defaults

When re-enabling features like translation or grammar APIs: **opt-in UI**, default off (see Playbook anti-patterns).
