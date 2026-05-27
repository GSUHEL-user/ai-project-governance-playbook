# Case Study — CET-4 Learning App Rebuild

> **This repo ships the governance template only.** The application code lives in a separate private/local project.  
> Numbers below come from a real AI-assisted refactor (2026-05-27).

## Before

| Metric | Value |
|--------|-------|
| Form | Single `index.html` monolith |
| Size | ~10,764 lines, ~645 KB |
| Structure | Inline data + logic + UI + `onclick="..."` |
| Pain | Encoding damage (U+FFFD), globals, unmaintainable |

## After (in progress)

| Layer | Status |
|-------|--------|
| `data/*.json` | vocab (503), dictionary (4544), exercises (cloze 29 + phrases 30) |
| `scripts/core/` | events, storage, toast, wrongbook, wordnotebook, dataService |
| `scripts/modules/` | flashcard (MVP) |
| UI | Test shell + minimal flashcard; full panels not migrated |

## Deliberate skips (documented)

| Item | Reason |
|------|--------|
| BANKED_CLOZE (5 passages) | 43 U+FFFD in baseline — unrecoverable by script |
| 10 vocabulary lemmas | Missing from source dictionary — 2% gap |
| Listening module | Deferred — 50+ functions, media/storage complexity |

## Lessons baked into the template

1. **Three-tier one-way flow** — stops monolith regrowth  
2. **Event delegation** — fixes module-scope `onclick` breakage  
3. **External memory** — Decision Log + Tech Debt + key registry  
4. **Stop-loss at 3 attempts** — no endless repair of dead data  
5. **HTTP + UTF-8** — `fetch` JSON and encoding discipline  

## Related files in template repo

- [PLAYBOOK_TEMPLATE.md](../PLAYBOOK_TEMPLATE.md) — full governance playbook  
- [docs/AI_AGENT_SETUP.md](AI_AGENT_SETUP.md) — how to wire Cursor / agents  
