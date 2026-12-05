## Upgrade delivery

Auto-composed from `.claude/last-upgrade-delivery.json` at delivery time — this body describes exactly the merged content.

- Variant: co-abap
- Template: 0.32.2 → 0.32.2
- Delivered: 28 file(s) at 2026-12-05T09:11:29.443Z

### Delivery footprint

- scripts/ — 25 file(s)
- .github/ — 1 file(s)
- docs/ — 1 file(s)
- (root) — 1 file(s)

### Decisions

- INFO: 173 / WARN: 139 / ERROR: 1

**Unresolved ERROR dispositions** (CONFLICT/TOMBSTONED: delivery skipped, project copy preserved; BEHAVIOR_REGRESSION: delivered, new sibling-test failure):
- `skills/project-review/SKILL.md` (SYNC_IF_NEWER: skills/) — no delivery baseline + project copy carries a LOCAL-PATCH marker — CONFLICT disposition: delivery SKIPPED, project copy preserved (re-run with --disposition adopt-template[=glob] once the upstream fix is verified in the template)

_Full inventory: `.claude/last-upgrade-delivery.json` (dev-sync Step 3.9 auto-E5 diff attribution; ERROR dispositions block auto-E5 until resolved)._
