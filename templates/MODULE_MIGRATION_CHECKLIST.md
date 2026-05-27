# Module Migration Checklist

> Copy one file per module migration. See PLAYBOOK_TEMPLATE.md Part 9.

### Module: ___  Date: ___

**Data**
- [ ] JSON imported / build script PASS
- [ ] Count matches architecture doc
- [ ] No U+FFFD (`\uFFFD`) in source
- [ ] `JSON.parse` verify PASS

**Code**
- [ ] `scripts/modules/<name>.js` exists
- [ ] Data read only via `DATA_LAYER` (no new globals)
- [ ] Storage keys registered in playbook §3
- [ ] Events registered in playbook §4
- [ ] No string `onclick`
- [ ] User input escaped (no raw `innerHTML`)

**UI**
- [ ] `pages/<name>.html` or dedicated area in shell
- [ ] Styles from `css/`, not copy-pasted blocks

**Verification**
- [ ] Project test checklist updated
- [ ] Manual browser test done (no red console errors)
- [ ] State persists after refresh
- [ ] Decision Log row appended

**Scope**
- [ ] No scope creep into other panels
