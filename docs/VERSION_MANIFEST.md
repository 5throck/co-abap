# VERSION_MANIFEST.md

**Generated**: deterministic (from the committed tree; provenance in git history)
**Manifest Version**: 1.0
**Location**: docs/VERSION_MANIFEST.md

---

## Summary

- **Agents**: 25
- **Skills**: 51
- **Scripts**: 140 *(top-level CLI scripts; library/helper modules under `scripts/lib/`, `scripts/helpers/`, `scripts/hooks/`, and `scripts/validators/` plus experiment files under `scripts/experiments/` are excluded here — `scripts/SCRIPTS.md` is the full registry)*
- **Commands**: 19

---

## Agents

| Name | File | Tier | Model | Last Modified |
|------|------|------|-------|---------------|
| architect | agents/architect.md | high | claude-opus-5-6 | 2026-11-07 |
| automation-engineer | agents/automation-engineer.md | medium | claude-sonnet-5-6 | 2026-11-15 |
| co-analyst | agents/co-analyst.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| code-writer | agents/code-writer.md | low | claude-haiku-5-5 | 2026-11-07 |
| contract-gate-engineer | agents/contract-gate-engineer.md | medium | claude-sonnet-5-6 | 2026-11-15 |
| dba | agents/dba.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| design-system-lead | agents/design-system-lead.md | medium | claude-sonnet-5-6 | 2026-11-15 |
| devops-admin | agents/devops-admin.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| fi-analyst | agents/fi-analyst.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| fiori-developer | agents/fiori-developer.md | medium | claude-sonnet-5-6 | 2026-10-28 |
| form-expert | agents/form-expert.md | medium | claude-sonnet-5-6 | 2026-10-28 |
| gui-scripter | agents/gui-scripter.md | low | claude-haiku-5-5 | 2026-10-28 |
| i18n-specialist | agents/i18n-specialist.md | medium | claude-sonnet-5-6 | 2026-11-15 |
| interface-expert | agents/interface-expert.md | medium | claude-sonnet-5-6 | 2026-10-28 |
| le-analyst | agents/le-analyst.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| mm-analyst | agents/mm-analyst.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| pm | agents/pm.md | medium | inherit | 2026-12-25 |
| pp-analyst | agents/pp-analyst.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| public-data-analyst | agents/public-data-analyst.md | medium | claude-sonnet-5-6 | 2026-11-15 |
| read-only-analyst | agents/read-only-analyst.md | medium | claude-sonnet-5-6 | 2026-10-28 |
| sap-investigator | agents/sap-investigator.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| schema-inspector | agents/schema-inspector.md | medium | claude-sonnet-5-6 | 2026-10-28 |
| sd-analyst | agents/sd-analyst.md | medium | claude-sonnet-5-6 | 2026-11-07 |
| security-monitor | agents/security-monitor.md | low | claude-haiku-5-5 | 2026-10-28 |
| test-runner | agents/test-runner.md | low | claude-haiku-5-5 | 2026-11-07 |

---

<!-- validate-md-language:allowlist-begin reason="Triggers column embeds verbatim Korean search keywords copied from k-* SKILL.md frontmatter (proper-noun data values, not prose). Generated region — a whole-file lang: ko exception would be dishonest and would un-validate the rest of the manifest, so scripts/validate-md-language.ts exempts only this marked section (T-20260912-015)." -->
## Skills

| Name | Version | Status | Location | Platform | Triggers | Owner |
|------|---------|--------|----------|----------|----------|-------|
| abap-code-review | 1.0.2 | active | skills/abap-code-review/SKILL.md | workspace | abap-code-review, code review, Clean ABAP, naming convention, pretty printer, anti-pattern | code-writer |
| abap-dev | 1.3.0 | active | skills/abap-dev/SKILL.md | workspace | abap-dev, BAPI, transport, ABAP Unit, performance analysis, impact analysis | code-writer |
| accessibility-audit | 1.1.2 | active | skills/accessibility-audit/SKILL.md | workspace | accessibility-audit, /accessibility-audit, axe-core audit, wcag accessibility check, wcag 2.1 aa | pm |
| agent-lifecycle-manager | 1.4.0 | active | skills/agent-lifecycle-manager/SKILL.md | workspace | create agent, new agent, validate agents, agent lifecycle, manage agents, hire agent, fire agent, deprecate agent | pm |
| api-documentation | 1.0.2 | active | skills/api-documentation/SKILL.md | workspace | api documentation, document api, api reference, developer documentation, rest api docs, graphql docs, sdk documentation | pm |
| ci-triage | 0.2.2 | active | skills/ci-triage/SKILL.md | workspace | ci failure, triage failure, audit gate failed, scaffold failed, fix the pipeline | pm |
| decision-record | 1.2.0 | active | skills/decision-record/SKILL.md | workspace | decision record, record a gate ruling, go/no-go decision, escalation decision, record a decision | pm |
| delegate-to-hub | 1.2.0 | active | skills/delegate-to-hub/SKILL.md | workspace | delegate to hub, delegation ticket, hub delegation, escalate to hub, file delegation, change request, change-request approval, approve scope change | pm |
| design-foundation | 1.2.0 | active | skills/design-foundation/SKILL.md | workspace | design foundation, design principles, design guide, design tokens setup, design decision record | design-system-lead |
| desktop-app-fallback | 1.0.1 | active | skills/desktop-app-fallback/SKILL.md | workspace | desktop-app-fallback, manual QA, Desktop App | test-runner |
| documentation-writing | 1.0.3 | active | skills/documentation-writing/SKILL.md | workspace | write documentation, create guide, draft communication, write manual, create tutorial, documentation, technical writing | pm |
| dump-monitor | 1.0.1 | active | skills/dump-monitor/SKILL.md | workspace | dump-monitor, ListDumps, GetDump, short dump, system health | devops-admin |
| evidence-ledger | 1.2.0 | active | skills/evidence-ledger/SKILL.md | workspace | evidence ledger, citation ledger, ledger row, claim-to-source trace, supersede a ledger row | pm |
| explain-me | 1.0.1 | experimental | skills/explain-me/SKILL.md | workspace | /explain-me, /reportme, make a report, create report, explain this topic | pm |
| finishing-a-development-branch | 1.1.1 | active | skills/finishing-a-development-branch/SKILL.md | workspace | finish branch, complete work, wrap up, finishing a development branch, merge branch, create PR, push and PR | pm |
| fiori-rap-dev | 1.0.0 | active | skills/fiori-rap-dev/SKILL.md | workspace | fiori-rap-dev, Fiori, UI5, RAP, BDEF, SRVD, SRVB, Fiori Elements, OData V4 | fiori-developer |
| gateguard | 1.0.2 | active | skills/gateguard/SKILL.md | workspace | gateguard, /gateguard, investigate file, check before edit, pre-edit check | pm |
| handbook | 0.8.0 | active | skills/handbook/SKILL.md | workspace | make handbook, create handbook, build course site, companion handbook, update handbook, handbook sync, handbook maintenance | pm |
| handbook-sync-audit | 1.0.5 | active | skills/handbook-sync-audit/SKILL.md | workspace | audit handbook, handbook parity check, handbook sync audit, textbook drift check | pm |
| i18n-audit | 1.0.2 | active | skills/i18n-audit/SKILL.md | workspace | i18n audit, locale parity, translation parity, glossary audit, L10N parity | i18n-specialist |
| i18n-formatting | 1.0.1 | active | skills/i18n-formatting/SKILL.md | workspace | date format, number format, currency format, unit conversion, paper size, korean numerals | i18n-specialist |
| i18n-layout | 1.1.1 | active | skills/i18n-layout/SKILL.md | workspace | character encoding, RTL, bidi, font selection, CRLF, BOM | i18n-specialist |
| i18n-locale-config | 1.0.1 | active | skills/i18n-locale-config/SKILL.md | workspace | locale config, locale code, BCP 47, collation, collation order, timezone | i18n-specialist |
| meeting-facilitation | 1.6.0 | active | skills/meeting-facilitation/SKILL.md | workspace | meeting, agent discussion, collaborative decision, multi-agent coordination, facilitate meeting | pm |
| org-readiness-assessment | 2.0.0 | active | skills/org-readiness-assessment/SKILL.md | workspace | organizational readiness, change readiness, change capacity, readiness assessment, transformation readiness | pm |
| performance-tuning | 1.0.1 | active | skills/performance-tuning/SKILL.md | workspace | performance-tuning, TraceExecution, ListSQLTraces, GetCallGraph, slow program | dba |
| platform-command-lifecycle-manager | 1.1.1 | active | skills/platform-command-lifecycle-manager/SKILL.md | workspace | create platform command, new .claude command, new .gemini command, platform command lifecycle, command parity, propagate command | pm |
| platform-skill-lifecycle-manager | 1.1.1 | active | skills/platform-skill-lifecycle-manager/SKILL.md | workspace | create platform skill, new .claude skill, new .gemini skill, platform skill version, platform skill lifecycle, update platform skill | pm |
| post-write-chain | 1.3.2 | active | skills/post-write-chain/SKILL.md | workspace | post-write-chain, WriteSource, EditSource, Activate | test-runner |
| project-review | 1.3.5 | active | skills/project-review/SKILL.md | workspace | project review, review project, audit project, quality review | pm |
| research-analysis | 1.0.2 | active | skills/research-analysis/SKILL.md | workspace | research, analyze, investigate, synthesize, evidence gathering, data analysis, literature review | pm |
| sap-co | 1.0.0 | active | skills/sap-co/SKILL.md | workspace | sap-co, cost center, internal order, CO-PA, cost allocation | co-analyst |
| sap-fi | 1.0.0 | active | skills/sap-fi/SKILL.md | workspace | sap-fi, journal entry, GL, accounts payable, accounts receivable, financial reporting | fi-analyst |
| sap-le | 1.0.0 | active | skills/sap-le/SKILL.md | workspace | sap-le, shipping, transport, warehouse, delivery, handling unit | le-analyst |
| sap-mm | 1.0.0 | active | skills/sap-mm/SKILL.md | workspace | sap-mm, purchasing, goods receipt, material master, inventory, P2P | mm-analyst |
| sap-pp | 1.0.0 | active | skills/sap-pp/SKILL.md | workspace | sap-pp, BOM, routing, production order, MRP, work center | pp-analyst |
| sap-sd | 1.0.0 | active | skills/sap-sd/SKILL.md | workspace | sap-sd, sales order, delivery, billing, pricing, O2C | sd-analyst |
| script-lifecycle-manager | 1.2.3 | active | skills/script-lifecycle-manager/SKILL.md | workspace | create script, update script, deprecate script, script lifecycle, manage scripts | pm |
| security-scan | 1.3.0 | active | skills/security-scan/SKILL.md | workspace | security scan, scan for vulnerabilities, security check, run security | pm |
| service-design | 1.1.0 | active | skills/service-design/SKILL.md | workspace | service design, customer journey, service blueprint, touchpoint design, customer experience, service innovation, operational alignment | pm |
| skill-lifecycle-manager | 1.5.2 | active | skills/skill-lifecycle-manager/SKILL.md | workspace | create skill, new skill, validate skills, skill lifecycle, manage skills, skill request, deprecate skill, remove skill | pm |
| source-command-celebrate | 1.0.0 | active | skills/source-command-celebrate/SKILL.md | workspace | source-command-celebrate, celebrate, task complete | pm |
| source-command-commit-push-pr | 1.0.3 | active | skills/source-command-commit-push-pr/SKILL.md | workspace | commit-push-pr, commit and push, create PR | pm |
| standup-synthesizer | 1.1.0 | active | skills/standup-synthesizer/SKILL.md | workspace | standup digest, daily standup, synthesize standup, work summary | pm |
| sync | 1.13.2 | active | skills/sync/SKILL.md | workspace | sync, /sync, commit and push, create PR | automation-engineer |
| team-builder | 1.2.0 | active | skills/team-builder/SKILL.md | workspace | build new agent team, create agent team, agent team setup, team builder | pm |
| token-usage-lint | 1.1.0 | active | skills/token-usage-lint/SKILL.md | workspace | token lint, hardcoded color, design token compliance, raw hex values, hardcoded spacing | pm |
| translate | 1.0.3 | active | skills/translate/SKILL.md | workspace | translate, translation, Korean translation | pm |
| ui-ux-design-intelligence | 1.0.1 | active | skills/ui-ux-design-intelligence/SKILL.md | workspace | design system, ui design, ux design, component design, visual design, design tokens, interface design | pm |
| update-bun-packages | 1.3.1 | active | skills/update-bun-packages/SKILL.md | workspace | update bun packages, upgrade bun packages, bun update, update dependencies, upgrade dependencies | pm |
| zod-contract-gate | 1.0.3 | active | skills/zod-contract-gate/SKILL.md | workspace | zod-contract-gate, /zod-contract-gate, zod contract validation, schema contract gate, runtime schema validation | contract-gate-engineer |

<!-- validate-md-language:allowlist-end -->

---

## Scripts

| Name | Version | Location | Dependencies |
|------|---------|----------|--------------|
| agent-create.ts | 1.0.2 | scripts/agent-create.ts | fs, path |
| agent-delete.ts | 1.0.2 | scripts/agent-delete.ts | fs, path |
| agent-lifecycle-audit.ts | 1.11.0 | scripts/agent-lifecycle-audit.ts | child_process, fs, path, process |
| agent-list.ts | 1.1.0 | scripts/agent-list.ts | fs, path |
| agent-verify.ts | 1.0.3 | scripts/agent-verify.ts | fs, path |
| analyze-git-history.ts | 1.0.2 | scripts/analyze-git-history.ts | child_process |
| apply-handbook-theme.test.ts | 1.1.0 | scripts/tests/apply-handbook-theme.test.ts | bun:test, child_process, fs, os, path |
| apply-handbook-theme.ts | 1.3.0 | scripts/handbook/apply-handbook-theme.ts | fs, path |
| archive-memory.ts | 1.3.0 | scripts/archive-memory.ts | fs, path |
| audit.ts | 2.85.0 | scripts/audit.ts | bun, child_process, crypto, fs, os, path, url |
| battery.ts | 1.2.0 | scripts/battery.ts | crypto, fs, path |
| bootstrap-stages.ts | 1.1.1 | scripts/bootstrap-stages.ts | fs, js-yaml, path |
| build-search-index.ts | 1.0.0 | scripts/handbook/build-search-index.ts | fs, path |
| changelog-normalize.ts | 1.0.0 | scripts/changelog-normalize.ts | fs |
| check-a11y.ts | 1.0.1 | scripts/handbook/check-a11y.ts | path |
| check-authoring.ts | 1.4.0 | scripts/handbook/check-authoring.ts | fs, path |
| check-external-links.ts | 1.3.4 | scripts/handbook/check-external-links.ts | http, https, path, url |
| check-generated-content.ts | 1.0.1 | scripts/handbook/check-generated-content.ts | path |
| check-i18n-parity.ts | 1.0.1 | scripts/handbook/check-i18n-parity.ts | fs, path |
| check-labels.ts | 1.0.0 | scripts/handbook/check-labels.ts | path |
| check-links.ts | 1.0.0 | scripts/handbook/check-links.ts | path |
| check-lint.ts | 1.0.2 | scripts/handbook/check-lint.ts | path |
| check-project-meta.test.ts | 1.1.0 | scripts/tests/check-project-meta.test.ts | bun:test |
| check-project-meta.ts | 1.1.0 | scripts/check-project-meta.ts | child_process, fs, path |
| check-search.ts | 2.0.0 | scripts/handbook/check-search.ts | fs, path |
| check-spell.ts | 1.0.1 | scripts/handbook/check-spell.ts | path |
| check-structure.test.ts | 1.1.1 | scripts/tests/check-structure.test.ts | bun:test, fs, os, path |
| check-structure.ts | 1.1.0 | scripts/handbook/check-structure.ts | fs, path |
| check-symmetry.ts | 1.0.0 | scripts/handbook/check-symmetry.ts | path |
| check-tables.ts | 1.0.0 | scripts/handbook/check-tables.ts | fs, path |
| cleanup-completed-md.ts | 1.1.0 | scripts/cleanup-completed-md.ts | fs, path |
| clear-pm-approval.ts | 1.0.0 | scripts/clear-pm-approval.ts | fs |
| compile-tokens.ts | 1.3.0 | scripts/compile-tokens.ts | fs, path |
| delegate.ts | 1.2.0 | scripts/delegate.ts | child_process, fs, path |
| dependency-audit.ts | 1.4.1 | scripts/dependency-audit.ts | fs, path |
| deploy-handbook.ts | 1.1.2 | scripts/handbook/deploy-handbook.ts | child_process, fs, path |
| deploy-readme-patch.test.ts | 1.0.2 | scripts/tests/deploy-readme-patch.test.ts | bun:test, fs, os, path |
| design-lint.ts | 2.6.1 | scripts/design-lint.ts | fs, path |
| detect-backport.ts | 1.1.0 | scripts/detect-backport.ts | child_process, crypto, fs, path |
| dev-sync.ts | 1.67.6 | scripts/dev-sync.ts | bun, crypto, fs, path |
| dispatch-parallel.test.ts | 1.5.2 | scripts/tests/dispatch-parallel.test.ts | bun:test, fs, os, path |
| dispatch-parallel.ts | 1.1.0 | scripts/co-abap/dispatch-parallel.ts | N/A |
| dispatch-parallel.ts | 2.4.1 | scripts/dispatch-parallel.ts | fs, path |
| dispatch-serial.ts | 1.1.0 | scripts/co-abap/dispatch-serial.ts | N/A |
| dispatch-serial.ts | 1.2.0 | scripts/dispatch-serial.ts | fs, path, url |
| dispatch.ts | 1.1.0 | scripts/co-abap/dispatch.ts | N/A |
| dispatch.ts | 1.3.0 | scripts/dispatch.ts | fs, path |
| evidence-backport-scan.ts | 1.4.0 | scripts/evidence-backport-scan.ts | child_process, fs, path |
| external-deps.ts | 1.3.1 | scripts/external-deps.ts | child_process, fs, path |
| extract-copycode.ts | 1.0.0 | scripts/handbook/extract-copycode.ts | fs, path |
| gen-pr-body.ts | 1.2.1 | scripts/gen-pr-body.ts | bun, fs |
| generate-ide-rules.ts | 1.0.1 | scripts/generate-ide-rules.ts | fs, path |
| generate-raci.ts | 1.2.1 | scripts/generate-raci.ts | fs, js-yaml, path |
| generate-skill-graph.ts | 2.3.2 | scripts/generate-skill-graph.ts | child_process, fs, path, url |
| generate-skill-lifecycle-records.ts | 1.5.2 | scripts/generate-skill-lifecycle-records.ts | fs, js-yaml, path, url |
| generate-version-manifest.ts | 1.16.0 | scripts/generate-version-manifest.ts | bun, child_process, fs, module, path |
| graph-delta-log.ts | 1.1.1 | scripts/graph-delta-log.ts | child_process, fs, path, url |
| handbook-doctor.ts | 1.1.0 | scripts/handbook/handbook-doctor.ts | fs, path |
| handbook-mobile-drawer.test.ts | 1.2.1 | scripts/tests/handbook-mobile-drawer.test.ts | bun:test, fs, os, path |
| handbook-sync-audit.ts | 1.0.1 | scripts/handbook/handbook-sync-audit.ts | fs, path |
| harness-metrics.test.ts | 1.0.0 | scripts/tests/harness-metrics.test.ts | bun:test, fs, os, path |
| harness-metrics.ts | 1.0.0 | scripts/harness-metrics.ts | child_process, fs, path |
| install-bun.ts | 1.0.1 | scripts/co-abap/install-bun.ts | bun |
| install-vsp.ts | 1.2.0 | scripts/co-abap/install-vsp.ts | bun, crypto, fs, path |
| lifecycle-sync-audit.ts | 1.27.2 | scripts/lifecycle-sync-audit.ts | child_process, crypto, fs, path, process |
| lint-instructions.ts | 1.0.0 | scripts/lint-instructions.ts | fs, path |
| md-to-ooxml.ts | 1.2.0 | scripts/md-to-ooxml.ts | fs, path |
| merge-gate.ts | 1.8.1 | scripts/merge-gate.ts | child_process, fs, path |
| migrate-quality-gates.ts | 1.1.3 | scripts/migrate-quality-gates.ts | fs, js-yaml, path |
| migrate-sidebar-drawer.ts | 1.0.0 | scripts/handbook/migrate-sidebar-drawer.ts | fs, path |
| nav-utils.ts | 1.0.1 | scripts/handbook/nav-utils.ts | fs, path |
| new-requirement.ts | 1.2.1 | scripts/co-abap/new-requirement.ts | fs, path |
| normalize-registry-provenance.ts | 1.2.2 | scripts/normalize-registry-provenance.ts | fs, path |
| orca-dispatch.ts | 2.1.1 | scripts/orca-dispatch.ts | fs, os, path |
| qa-gate.ts | 1.3.0 | scripts/qa-gate.ts | bun, crypto |
| readme-lifecycle-audit.ts | 1.1.1 | scripts/readme-lifecycle-audit.ts | fs, path, process |
| regenerate-agents-md.ts | 1.6.0 | scripts/regenerate-agents-md.ts | fs, path |
| render-commands.test.ts | 1.1.0 | scripts/tests/render-commands.test.ts | bun:test, fs, os, path |
| render-commands.ts | 1.1.0 | scripts/render-commands.ts | fs, path |
| render-pdf-deck.ts | 1.0.2 | scripts/render-pdf-deck.ts | fs, path, url |
| resolve-variants.ts | 1.0.3 | scripts/resolve-variants.ts | fs, js-yaml, path |
| retry-handler.ts | 1.1.0 | scripts/co-abap/retry-handler.ts | N/A |
| retry-handler.ts | 1.1.0 | scripts/retry-handler.ts | path |
| route-audit-scan.ts | 1.0.1 | scripts/route-audit-scan.ts | fs, path |
| sap-action-gate.test.ts | 2.0.0 | scripts/tests/sap-action-gate.test.ts | bun:test, fs, os, path |
| sap-approve.test.ts | 2.1.0 | scripts/tests/sap-approve.test.ts | bun:test, fs, os, path |
| sap-approve.ts | 2.1.0 | scripts/sap-approve.ts | fs, os, path, url |
| sap-integrity.ts | 1.0.0 | scripts/sap-integrity.ts | fs, path |
| sap-mcp-proxy.test.ts | 2.1.1 | scripts/tests/sap-mcp-proxy.test.ts | bun:test, fs, os, path |
| sap-mcp-proxy.ts | 2.1.0 | scripts/sap-mcp-proxy.ts | child_process, fs, path, string_decoder |
| sap-secure-home.ts | 1.0.0 | scripts/tests/fixtures/sap-secure-home.ts | fs, os, path |
| scaffold-handbook.ts | 1.4.0 | scripts/handbook/scaffold-handbook.ts | fs, path |
| scratch-cleanup.ts | 1.1.0 | scripts/co-abap/scratch-cleanup.ts | fs, path |
| setup-github-branch-protection.ts | 1.1.1 | scripts/setup-github-branch-protection.ts | bun, fs, os, path |
| setup.ts | 1.1.0 | scripts/co-abap/setup.ts | bun, fs, path |
| skill-lifecycle-audit.ts | 1.16.0 | scripts/skill-lifecycle-audit.ts | fs, path, process |
| skill-session-review.ts | 1.5.2 | scripts/skill-session-review.ts | bun, fs, path |
| spec-register.ts | 1.7.0 | scripts/spec-register.ts | fs, path |
| stub-vsp.ts | 1.1.0 | scripts/tests/fixtures/stub-vsp.ts | fs |
| sync-agent-mirrors.ts | 1.4.1 | scripts/sync-agent-mirrors.ts | fs, path, url |
| sync-disclaimer.ts | 1.0.0 | scripts/sync-disclaimer.ts | crypto, fs, path |
| sync-md.ts | 1.4.1 | scripts/sync-md.ts | N/A |
| sync-skill-status.ts | 1.1.0 | scripts/sync-skill-status.ts | child_process, fs, path, process |
| sync-skills.ts | 1.12.0 | scripts/sync-skills.ts | fs, path |
| team-builder.ts | 1.5.0 | scripts/team-builder.ts | fs, path |
| test-runner.ts | 1.26.4 | scripts/test-runner.ts | fs, os, path |
| toolchain-check.ts | 2.3.1 | scripts/toolchain-check.ts | fs, path |
| translate-readme.ts | 1.0.0 | scripts/translate-readme.ts | bun, crypto, fs, path, url |
| typecheck.ts | 1.2.0 | scripts/typecheck.ts | fs, path |
| update-footers.ts | 1.1.1 | scripts/handbook/update-footers.ts | fs, path |
| validate-abap-platform-parity.ts | 1.2.1 | scripts/validate-abap-platform-parity.ts | crypto, fs, path, url |
| validate-agents.ts | 1.4.2 | scripts/validate-agents.ts | fs, path, process |
| validate-decisions.ts | 1.5.0 | scripts/validate-decisions.ts | child_process, fs, js-yaml, path, process |
| validate-doc-folder.ts | 1.11.0 | scripts/validate-doc-folder.ts | fs, path |
| validate-docs-links.test.ts | 1.0.0 | scripts/tests/validate-docs-links.test.ts | bun:test, fs, os, path |
| validate-docs-links.ts | 1.6.2 | scripts/validate-docs-links.ts | fs, path |
| validate-handbook.ts | 1.1.0 | scripts/handbook/validate-handbook.ts | child_process, path |
| validate-md-language.ts | 1.18.0 | scripts/validate-md-language.ts | child_process, fs, path |
| validate-model-registry.ts | 2.5.2 | scripts/validate-model-registry.ts | fs, path, url |
| validate-nav.ts | 1.0.0 | scripts/handbook/validate-nav.ts | N/A |
| validate-platform-parity.test.ts | 1.0.0 | scripts/tests/validate-platform-parity.test.ts | bun:test, fs, os, path |
| validate-platform-parity.ts | 1.0.0 | scripts/validate-platform-parity.ts | crypto, fs, path |
| validate-pm-extends.ts | 0.3.2 | scripts/validate-pm-extends.ts | child_process, fs, path |
| validate-procedures.ts | 1.1.0 | scripts/validate-procedures.ts | fs, js-yaml, path |
| validate-process.ts | 1.0.0 | scripts/validate-process.ts | fs, js-yaml, path |
| validate-raci.ts | 1.2.1 | scripts/validate-raci.ts | fs, js-yaml, path |
| validate-skills.ts | 1.5.2 | scripts/validate-skills.ts | fs, path, process |
| validate-surface-registry.ts | 1.1.3 | scripts/validate-surface-registry.ts | fs, path |
| validate-templates.ts | 1.103.0 | scripts/validate-templates.ts | child_process, crypto, fs, js-yaml, path, url |
| validate-variant-readiness.ts | 3.2.0 | scripts/validate-variant-readiness.ts | child_process, fs, path |
| verify-agent-deliverables.ts | 1.0.1 | scripts/verify-agent-deliverables.ts | fs |
| verify-memory.ts | 1.5.0 | scripts/verify-memory.ts | fs, path |
| verify-platform-lifecycle.ts | 1.6.2 | scripts/verify-platform-lifecycle.ts | fs, path |
| verify-readme-sync.ts | 1.5.0 | scripts/verify-readme-sync.ts | bun, crypto, fs, path |
| verify-scripts.ts | 1.16.0 | scripts/verify-scripts.ts | crypto, fs, path |
| verify-skill-graph.ts | 2.0.1 | scripts/verify-skill-graph.ts | fs, path, url |
| verify-skills.ts | 1.5.2 | scripts/verify-skills.ts | fs, path |
| vsp-audit.ts | 1.2.0 | scripts/co-abap/vsp-audit.ts | fs, path |
| vsp-publish.ts | 1.1.1 | scripts/co-abap/vsp-publish.ts | bun, crypto, fs, path |
| vsp-task.ts | 1.0.1 | scripts/co-abap/vsp-task.ts | fs, path |

---

## Commands

| Name | File | Platform | Skill Integration |
|------|------|----------|-------------------|
| abap-dev | .claude/commands/abap-dev.md | all | N/A |
| celebrate | .claude/commands/celebrate.md | all | N/A |
| changelog | .claude/commands/changelog.md | all | N/A |
| commit-push-pr | .claude/commands/commit-push-pr.md | all | N/A |
| gateguard | .claude/commands/gateguard.md | all | N/A |
| memlog | .claude/commands/memlog.md | all | N/A |
| new-task | .claude/commands/new-task.md | all | N/A |
| post-write | .claude/commands/post-write.md | all | N/A |
| project-review | .claude/commands/project-review.md | all | N/A |
| sap-co | .claude/commands/sap-co.md | all | N/A |
| sap-fi | .claude/commands/sap-fi.md | all | N/A |
| sap-le | .claude/commands/sap-le.md | all | N/A |
| sap-mm | .claude/commands/sap-mm.md | all | N/A |
| sap-pp | .claude/commands/sap-pp.md | all | N/A |
| sap-sd | .claude/commands/sap-sd.md | all | N/A |
| security-check | .claude/commands/security-check.md | all | N/A |
| sync | .claude/commands/sync.md | all | N/A |
| transport | .claude/commands/transport.md | all | N/A |
| triage | .claude/commands/triage.md | all | N/A |

---

## Platform Parity Status

**Checked**: Claude (.claude/), Gemini (.gemini/), Antigravity (.agents/), Codex (.codex/ prompts mapping)

- **Commands with parity (gemini mirror)**: 19 / 19
- **Commands with codex prompts mapping**: 19 / 19
- **Skills in all four mirrors**: 51 / 51
- **Skills in claude+gemini only (both)**: 0 / 51 (common-template skills are parity-exempt)

---

## Drift Detection

⚠️ **Drift detected**:

- [WARNING] Command post-write has no matching skill of the same name
- [WARNING] Command transport has no matching skill of the same name
- [WARNING] Command triage has no matching skill of the same name
