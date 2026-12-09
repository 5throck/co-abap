# SCRIPTS.md —Script Lifecycle Registry

> This file is the Single Source of Truth (Tier 1 SSOT) for all directly-invokable scripts in `scripts/` (workspace root) — i.e. scripts run via `bun scripts/<name>.ts` or `bun run <alias>`. Internal library/helper modules under `scripts/lib/`, `scripts/helpers/`, `scripts/hooks/`, `scripts/tests/`, and `scripts/co-abap/` that are imported by other scripts rather than run standalone are ALSO registered below — the Registry is the full tracked-script inventory (the majority of rows live in subdirectories), which keeps every file's `@version` header under Check A comparison. LOCAL-PATCH(upstream-request: U-20261028-012): corrected 2026-10-28 — the previous "intentionally excluded" prose contradicted the registry (design docs/designs/2026-10-28-project-review-remediation-design.md).
> Template `templates/common/scripts/` (Tier 2) is a snapshot published from here via `bun run propagate:apply`.
> Project `scripts/` (Tier 3) is a snapshot created from Tier 2 at `new-project` time.
>
> **Machine parsing**: `verify-scripts.ts --verify` reads the `## Registry` section only.
> **Human reading**: see `## Guide` section below for purpose, usage, and deprecation notes.

---

## Architecture: TypeScript-Only Policy (ADR-0036)

> **Policy change (2026-06-11)**: All scripts are TypeScript executed via Bun. The former Tier 1 sh/ps1 bootstrap tier has been abolished. See ADR-0036 (workspace root: `docs/adr/0036-script-ts-migration.md`) for rationale.

## Error Handling Standard (ADR-0054)

> **Policy (2026-08-16)**: Error and exit paths in all scripts MUST use `scripts/lib/error-handling.ts` (`die()`, `fatalError()` + `logError()`, `withSyncErrorHandling()`). Migration is **incremental** — a script migrates when it is otherwise modified (no pure-consistency rewrites). When migrating an L0+L1 script, sync the change to `templates/common/scripts/` in the same commit. See ADR-0054 (workspace root: `docs/adr/0054-error-handling-standardization.md`) and `docs/context.md` §8.11.

All scripts in this workspace are written in TypeScript and executed via `bun`. There is no longer a distinction between "bootstrap" and "ops" tiers — Bun is a hard prerequisite for the workspace and is assumed to be installed before any script runs.

**Single rule**: every new script must be a `.ts` file. No `.sh` or `.ps1` files will be accepted.

**Invocation pattern**:
```bash
bun scripts/<name>.ts [args]       # direct
bun run <alias>                     # via package.json alias (preferred for CI)
```

### Ops & Automation Scripts (Bun/TypeScript)
*   **Purpose**: All scripting tasks — project scaffolding, pipeline, code generation, linting, syncing, lifecycle audits.
*   **Implementation**: Written in TypeScript (`.ts`), executed via the Bun runtime.
*   **Execution**: `bun scripts/<name>.ts` or via `package.json` alias.
*   **Examples**: `upgrade-project.ts`, `cleanup-completed-md.ts`, `audit.ts`, `dev-sync.ts`.

---

## Registry

<!-- verify-scripts.ts parses rows between the Registry header and the next ## header. -->
<!-- Required columns: script | source | version | status | removal-date | security-advisory | layer | pair -->
<!-- status: active | deprecated | experimental -->
<!-- removal-date: YYYY-MM-DD (required when status=deprecated) or —-->
<!-- security-advisory: CVE-XXXX or —-->
<!-- Layer column values (ONLY 2 TYPES USED). L0/L1/L2/L3 here follow
     context.md's Terminology Definition (L1=templates/common, L2=templates/co-*,
     L3=Projects/*); these Layer values predate that document and use L2 to mean
     "reaches a scaffolded project," which context.md calls L3 — not renamed here
     since layer-filter.ts and verify-scripts.ts parse these literal strings:
  L0           = workspace root only; must NOT be copied to templates/common/ or L3 projects
  L0+L1        = exists in scripts/ AND templates/common/scripts/; scaffold-copies to L3 at new-project time
  L0+L1+L2     = reserved for future use (Fork Model architecture - not currently used)
-->
<!-- pair: reserved field (was used for sh/ps1 pair tracking — abolished per ADR-0036) -->
<!-- Check A (lifecycle-sync-audit.ts): verifies @version header == registry version (formal consistency only). Semantic content alignment —whether file content actually reflects version history —is NOT verified by tooling. Use git log to confirm content for Type-2 fixes. -->

| script | source | version | status | removal-date | security-advisory | layer | pair |
|--------|--------|---------|--------|--------------|-------------------|-------|------|
| `battery.ts` | L0 | 1.2.0 | active | v1.2.0 (2026-12-06, billing-wall fallback — spec docs/designs/2026-12-06-billing-fallback-merge-gate-design.md, ADR-0105 Decision 3 re-authorization, DEC-20261206-01): layer L0 -> L0+L1 so the CI-substitute battery ships to templates and fleet projects and can be run by scripts/merge-gate.ts when GitHub Actions is billing-blocked. No command-set change. Prior: v1.1.0 (2026-11-25, T-20261124-017 — spec docs/designs/2026-11-24-fleet-test-baseline-design.md §4.5, ADR-0106): the battery runs the CI command set. Tests run `bun scripts/test-runner.ts all` (the fleet entry point) — the `bun run test` and `bun test` fallbacks are gone, and a project without the runner records an exit-1 row without spawning; the row carries the runner's TEST-RUN-SUMMARY line as `summary`. The dependency audit runs `bun scripts/dependency-audit.ts` when that file exists (the CI wrapper, waivers included) and the raw `bun audit` only when it does not. The documentation audit is its own command (`bun scripts/audit.ts`); the hasScript("audit") branch is removed — v1.0.0 ran the documentation audit in the audit slot in 14 members and no dependency audit at all. v1.0.0 (2026-11-20, meeting-2026-11-20-batch-runner-hardening): recorded-exit-code compensation battery — runs the project audit + test suite (plus `-- <cmd>` extras) and records {cmd, exit, stdoutSha256, tail} per command to a JSONL ledger; the EXIT CODE is the verdict. | —| L0+L1 | —|
| `helpers/upgrade-versions.ts` | L0+L1 | 1.3.0 | active | —| —| L0+L1 | —|
| `resolve-variants.ts` | L0 | 1.0.3 | active | —| —| L0+L1 | —|
| `regenerate-agents-md.ts` | L0 | 1.6.0 | active | —| —| L0+L1 | —|
| `validate-templates.ts` | L0 | 1.95.0 | active | —| —| L0+L1 | —|
| `agent-create.ts` | L0 | 1.0.2 | active | —| —| L0+L1 | —|
| `agent-delete.ts` | L0 | 1.0.2 | active | —| —| L0+L1 | —|
| `agent-lifecycle-audit.ts` | L0 | 1.11.0 | active | —| —| L0+L1 | —|
| `agent-list.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `agent-verify.ts` | L0 | 1.0.3 | active | —| —| L0+L1 | —|
| `analyze-git-history.ts` | L0 | 1.0.2 | active | —| —| L0+L1 | —|
| `archive-memory.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `audit.ts` | L0 | 2.79.0 | active | —| —| L0+L1 | —|
| `cleanup-completed-md.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `clear-pm-approval.ts` | L0 | 1.0.0 | active | —| —| L0+L1 | —|
| `compile-tokens.ts` | L0 | 1.3.0 | active | —| —| L0+L1 | —|
| `design-lint.ts` | L0 | 2.6.1 | active | —| —| L0+L1 | —|
| `retry-handler.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `setup-github-branch-protection.ts` | L0 | 1.0.1 | active | `--repo`, `--branch`, `--check` (repeatable), `--dry-run` | —| L0+L1 | —|
| `sync-md.ts` | L0 | 1.4.1 | active | —| —| L0+L1 | —|
| `sync-skills.ts` | L0 | 1.11.0 | active | `--dir <path>`, `--all-variants` | — | L0+L1 | — |
| `verify-skills.ts` | L0 | 1.5.2 | active | —| —| L0+L1 | —|
| `dev-sync.ts` | L0 | 1.66.1 | active | —| —| L0+L1 | —|
| `dispatch-parallel.ts` | L0 | 2.4.1 | active | —| —| L0+L1 | —|
| `render-commands.ts` | L3 | 1.1.0 | active | Renders config/commands/*.md into .claude/commands, .codex/prompts and .gemini/commands/*.toml (--check fails on drift) | —| L3 | —|
| `validate-abap-platform-parity.ts` | L3 | 1.2.0 | active | Variant-delivered top-level script (auto-registered at upgrade, T-20261012-001): agent-shell protected-set parity checks (deny-rules SSOT; CI-checked). Restored 2026-11-08 after prune loss — T-20261108-008 | —| L3 | —|
| `validate-platform-parity.ts` | L3 | 1.0.0 | active | Cross-platform parity validator: rendered commands, MCP proxy routing, instruction sections, skills mirrors, schema models | —| L3 | —|
| `tests/dispatch-parallel.test.ts` | L3 | 1.5.2 | active | Stub-CLI tests for fan-out, prompt identity, timeout, failure isolation | — | L3 | — |
| `tests/render-commands.test.ts` | L3 | 1.1.0 | active | v1.1.0 (2026-10-14, T-20261013-009 phase 2): re-homed to the fleet .claude-SSOT renderer model. Renderer and drift tests | — | L3 | — |
| `tests/validate-platform-parity.test.ts` | L3 | 1.0.0 | active | Parity validator fixtures | — | L3 | — |
| `dispatch-serial.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `dispatch.ts` | L0 | 1.3.0 | active | v1.3.0 (2026-12-09): project fork on the 1.2.0 engine — parallel mode forwards --platform/--plan to dispatch-parallel.ts 2.4.1; serial contract from the template retained | —| L0+L1 | —|
| `gen-pr-body.ts` | L0 | 1.2.1 | active | —| —| L0+L1 | —|
| `generate-ide-rules.ts` | L0 | 1.0.1 | active | —| —| L0+L1 | —|
| `generate-skill-graph.ts` | L0 | 2.3.2 | active | v2.3.0 (2026-11-30, U-20261130-003 — spec docs/designs/2026-11-30-skillgraph-hash-platform-independence-design.md): resolveVariantName reads variant.json's `name` field (basename(ROOT) keyed the S2 compensation slug on a checkout-directory artifact and silently no-opped it in fresh worktrees — this PR's Documentation Audit drift class); every output-affecting sort now uses exported compareCodeUnit and discovery scans sort entries, making regenerated projections byte-stable across OS/ICU/filesystem iteration orders. —| —| L0+L1 | —|
| `handbook/apply-handbook-theme.ts` | L0 | 1.2.0 | active | — | — | common | — |
| `handbook/build-search-index.ts` | L0 | 1.0.0 | active | — | — | common | — |
| `handbook/check-a11y.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `handbook/check-authoring.ts` | L0 | 1.4.0 | active | — | — | common | — |
| `handbook/check-external-links.ts` | L0 | 1.3.1 | active | — | — | common | — |
| `handbook/check-i18n-parity.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `handbook/check-labels.ts` | L0 | 1.0.0 | active | — | — | common | — |
| `handbook/check-links.ts` | L0 | 1.0.0 | active | — | — | common | — |
| `handbook/check-lint.ts` | L0 | 1.0.2 | active | — | — | common | — |
| `handbook/check-search.ts` | L0 | 2.0.0 | active | — | — | common | — |
| `handbook/check-spell.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `handbook/check-structure.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `handbook/check-symmetry.ts` | L0 | 1.0.0 | active | — | — | common | — |
| `handbook/check-tables.ts` | L0 | 1.0.0 | active | — | — | common | — |
| `handbook/deploy-handbook.ts` | L0 | 1.1.2 | active | — | — | common | — |
| `handbook/extract-copycode.ts` | L0 | 1.0.0 | active | — | — | common | — |
| `handbook/handbook-doctor.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `handbook/handbook-sync-audit.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `handbook/nav-utils.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `handbook/scaffold-handbook.ts` | L0 | 1.3.1 | active | — | — | common | — |
| `handbook/update-footers.ts` | L0 | 1.1.1 | active | — | — | common | — |
| `handbook/validate-handbook.ts` | L0 | 1.1.0 | active | — | — | common | — |
| `handbook/validate-nav.ts` | L0 | 1.0.0 | active | — | — | common | — |
| `helpers/extends-validator.ts` | L0 | 1.0.2 | active | —| —| L0+L1 | —|
| `helpers/merge-frontmatter.ts` | L0 | 1.8.8 | active | —| —| L0+L1 | —|
| `helpers/security-validator.ts` | L0 | 1.3.0 | active | —| —| L0+L1 | —|
| `helpers/context-sections.ts` | L0 | 1.8.1 | active | —| —| L0+L1 | —|
| `helpers/pm-md-parser.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `helpers/template-utils.ts` | L0 | 1.4.0 | active | —| —| L0+L1 | —|
| `tests/apply-handbook-theme.test.ts` | L0 | 1.0.2 | active | — | — | common | — |
| `tests/check-structure.test.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `tests/deploy-readme-patch.test.ts` | L0 | 1.0.2 | active | — | — | common | — |
| `tests/validate-docs-links.test.ts` | L3 | 1.0.0 | active | — | — | L3 | — |
| `tests/sap-action-gate.test.ts` | L3 | 2.0.0 | active | Gate/audit tests (temp HOME); legacy approval files ignored, evidence MAC | — | L3 | — |
| `hooks/gateguard-fact-force.ts` | L0 | 1.3.4 | active | —| —| L0+L1 | —|
| `hooks/post-write-lifecycle-check.ts` | L0 | 1.3.0 | active | —| —| L0+L1 | —|
| `hooks/pre-commit.ts` | L0 | 1.16.0 | active | Re-renders platform command copies after stamping config/commands (LOCAL-PATCH)| —| L0+L1 | —|
| `hooks/pre-push.ts` | L0 | 1.10.0 | active | —| —| L0+L1 | —|
| `hooks/sap-action-gate.ts` | L3 | 3.0.0 | active | Shared R0-R3 policy evaluator (used in-process by sap-mcp-proxy.ts); R3 always needs a proxy approval (legacy session approval files removed); advisory-only when run as a hook — design docs/designs/2026-10-10-sap-write-safety-gate-design.md | —| L3 | —|
| `hooks/sap-action-audit.ts` | L3 | 2.0.0 | active | Audit/evidence recorder called by sap-mcp-proxy.ts; HMAC-signed evidence entries, clientId/grant fields (hashes only) | —| L3 | —|
| `lib/sap-action-lib.ts` | L3 | 2.1.0 | active | Shared policy/evidence/audit logic; secure store outside the workspace (~/.config/co-abap: HMAC key, signed approvals/pending, integrity manifest, dispatch grants), HMAC'd evidence and audit hash chain | —| L3 | —|
| `tests/sap-mcp-proxy.test.ts` | L3 | 2.1.1 | active | Proxy contract tests (temp HOME + stub vsp): replay, approvals/MAC/client binding, integrity, max class, strict JSON-RPC, grants, shutdown | — | L3 | — |
| `sap-mcp-proxy.ts` | L3 | 2.1.0 | active | Stdio MCP proxy in front of vsp: single SAP enforcement point; strict JSON-RPC, MAC-verified client-bound approvals, integrity manifest (R0-only on mismatch), --max-class/SAP_PROXY_MAX_CLASS, dispatch grants, .env can only narrow, stderr redaction, graceful SIGTERM drain — design docs/designs/2026-10-10-cross-platform-parity-design.md. Restored 2026-11-08 (0b40a06) after the recurring prune-removed loss — T-20261108-008 | —| L3 | —|
| `sap-approve.ts` | L3 | 2.1.0 | active | Human CLI: approve a pending call or sign a dispatch grant (--grant/--revoke-grant) via /dev/tty with typed id prefix; approver = OS user; HMAC-signed. Restored 2026-11-08 (0b40a06) — T-20261108-008 | —| L3 | —|
| `sap-integrity.ts` | L3 | 1.0.0 | active | Human CLI: init/sign the HMAC-signed integrity manifest (policy + enforcement code), verify, verify-audit. Restored 2026-11-08 (0b40a06) — T-20261108-008 | — | L3 | — |
| `tests/sap-approve.test.ts` | L3 | 2.1.0 | active | Secure store, approval MAC, CLI confirmation, audit chain, integrity manifest, dispatch grant tests | — | L3 | — |
| `tests/fixtures/stub-vsp.ts` | L3 | 1.1.0 | active | Stub vsp (echo MCP server, optional delay, logs EOF/SIGTERM) used by the proxy tests | — | L3 | — |
| `tests/fixtures/sap-secure-home.ts` | L3 | 1.0.0 | active | Test helper: temp HOME with approval key and signed manifest | — | L3 | — |
| `lib/context-md-schema.ts` | L0 | 1.0.1 | active | —| —| L0+L1 | —|
| `lib/auth.ts` | L0 | 1.0.0 | active | —| —| L0+L1 | —|
| `lib/encoding-utils.ts` | L0 | 1.4.0 | active | —| —| L0+L1 | —|
| `lib/error-handling.ts` | L0 | 1.4.0 | active | —| —| L0+L1 | —|
| `lib/language-guard.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `lib/pipeline-state.ts` | L0 | 1.2.1 | active | —| —| L0+L1 | —|
| `lib/platform-context.ts` | L0 | 1.0.1 | active | —| —| L0+L1 | —|
| `lib/ssrf.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `lifecycle-sync-audit.ts` | L0 | 1.27.0 | active | —| —| L0+L1 | —|
| `md-to-ooxml.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `qa-gate.ts` | L0 | 1.3.0 | active | —| —| L0+L1 | —|
| `readme-lifecycle-audit.ts` | L0 | 1.1.1 | active | —| —| L0+L1 | —|
| `check-project-meta.ts` | L3 | 1.1.0 | active | — | — | L3 | — |
| `tests/check-project-meta.test.ts` | L3 | 1.1.0 | active | — | — | L3 | — |
| `harness-metrics.ts` | L3 | 1.0.0 | active | — | — | L3 | — |
| `tests/harness-metrics.test.ts` | L3 | 1.0.0 | active | — | — | L3 | — |
| `render-pdf-deck.ts` | L0 | 1.0.2 | active | —| —| L0+L1 | —|
| `skill-lifecycle-audit.ts` | L0 | 1.16.0 | active | —| —| L0+L1 | —|
| `skill-session-review.ts` | L0 | 1.4.1 | active | `--date`, `--json`, `--dry-run` | —| L0+L1 | —|
| `sync-skill-status.ts` | L0 | 1.1.0 | active | — | — | L0+L1 | — |
| `team-builder.ts` | L0 | 1.5.0 | active | —| —| L0+L1 | —|
| `toolchain-check.ts` | L0 | 2.3.0 | active | —| —| L0+L1 | —|
| `test-runner.ts` | L0 | 1.26.2 | active | `--parallel`, `--sequential`, `--concurrency <n>`, `--timeout <ms>` | —| L0+L1 | —|
| `translate-readme.ts` | L0 | 1.0.0 | active | —| —| L0+L1 | —|
| `validate-agents.ts` | L0 | 1.4.2 | active | —| —| L0+L1 | —|
| `validate-doc-folder.ts` | L0 | 1.8.0 | active | —| —| L0+L1 | —|
| `validate-docs-links.ts` | L0 | 1.6.2 | active | —| —| L0+L1 | —|
| `validate-md-language.ts` | L0 | 1.17.0 | active | —| —| L0+L1 | —|
| `validate-model-registry.ts` | L0 | 2.5.2 | active | —| —| L0+L1 | —|
| `validate-procedures.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `validate-skills.ts` | L0 | 1.5.2 | active | —| —| L0+L1 | —|
| `validate-decisions.ts` | L0 | 1.5.0 | active | —| —| L0+L1 | —|
| `verify-agent-deliverables.ts` | L0 | 1.0.1 | active | —| —| L0+L1 | —|
| `verify-skill-graph.ts` | L0 | 2.0.1 | active | —| —| L0+L1 | —|
| `verify-memory.ts` | L0 | 1.5.0 | active | —| —| L0+L1 | —|
| `verify-platform-lifecycle.ts` | L0 | 1.6.2 | active | —| —| L0+L1 | —|
| `verify-readme-sync.ts` | L0 | 1.5.0 | active | —| —| L0+L1 | —|
| `verify-scripts.ts` | L0 | 1.16.0 | active | —| —| L0+L1 | —|
| `validate-pm-extends.ts` | L0 | 0.3.2 | active | —| —| L0+L1 | —|
| `validate-variant-readiness.ts` | L0 | 2.1.0 | active | —| —| L0+L1 | —|
| `typecheck.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `lib/local-date.ts` | L0 | 1.0.0 | active | —| —| L0+L1 | —|
| `spec-register.ts` | L0 | 1.7.0 | active | `--file`, `--source`, `--update`, `--status`, `--list`, `--ref`, `--id` | —| L0+L1 | —|
| `lib/git-status.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `helpers/l0-ref-policy.ts` | L0 | 1.3.1 | active | —| —| L0+L1 | —|
| `lib/constitution-scrub.ts` | L0 | 1.3.2 | active | —| —| L0+L1 | —|
| `lib/propagation-map-schema.ts` | L0 | 1.3.0 | active | —| —| L0+L1 | —|
| `helpers/markers.ts` | L0 | 1.3.0 | active | —| —| L0+L1 | —|
| `helpers/layer-filter.ts` | L0 | 1.5.0 | active | —| —| L0+L1 | —|
| `generate-version-manifest.ts` | L0 | 1.14.1 | active | shallow-tolerant `--check` (T-20260916-013); emits `validate-md-language:allowlist` markers around the generated Skills table (T-20260912-015) | —| L0+L1 | —|
| `helpers/rollback-partial-project.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `helpers/scaffold-markers.ts` | L0 | 1.10.8 | active | Shared scaffold marker constants + (marker→source) mapping + delivery-tree derivations + transient test-fixture predicate (T-20260916-001) | —| L0+L1 | —|
| `lib/managed-block-parity.ts` | L0 | 1.2.0 | active | —| —| L0+L1 | —|
| `lib/platform-delivery.ts` | L0 | 1.0.0 | active | —| —| L0+L1 | —|
| `lib/platform-mirror-freshness.ts` | L0 | 1.1.0 | active | Pure platform-skill-mirror vs skills/ SSOT version comparison for the platform-mirror-freshness check (T-20260916-008) | —| L0+L1 | —|
| `lib/variant-overlay-guard.ts` | L0 | 1.0.0 | active | —| —| L0+L1 | —|
| `lint-instructions.ts` | L0 | 1.0.0 | active | `--dir`, `--strict` | —| L0+L1 | —|
| `helpers/merge-state.ts` | L0 | 1.0.0 | active | §3.3 shared-file taxonomy + unresolved-conflict parsing for dev-sync main-drift/--conclude-merge (ADR-0081/T-20260918-002) | —| L0+L1 | —|
| `bootstrap-stages.ts` | L0 | 1.1.1 | active | —| —| L0+L1 | —|
| `evidence-backport-scan.ts` | L0 | 1.4.0 | active | Evidence Backporting scanner — read-only form detection (F1/F2/F3/F0/MIXED) + M1-M6 maturity bar over Projects/co-* evidence planes (ADR-0084 Decision 6, design §4); consumes graph-delta-log.ts output for M2/M4/M6b with git-log fallback; project-resync Step 2b | —| L0+L1 | —|
| `generate-raci.ts` | L0 | 1.2.1 | active | RACI matrix generator per ADR-0083 P4, ADR-0084 §3.4; derives A/R from procedures, accepts explicit C/I; loads governance/_human-roles.yaml when present; emits actor_types map when registry exists; sets schema_version: "1.1" for registries | —| L0+L1 | —|
| `graph-delta-log.ts` | L0 | 1.1.1 | active | Graph Delta Log — compute and persist per-scope structural diffs between committed and derived skill graphs (ADR-0084 §5); two-layer delivery (workspace root + projects); consumed by evidence-backport-scan.ts maturity bar (M2, M4, M6b tests) | —| L0+L1 | —|
| `migrate-quality-gates.ts` | L0 | 1.1.3 | active | Convert quality_gates prose entries to decision gates; automate classification (GATE vs INVARIANT vs MANUAL), YAML output, procedure schema updates, and _output-types.yaml enrichment (ADR-0083 P5); decider_agent derived from stage owner_agent, not procedure owner_agent | —| L0+L1 | —|
| `validate-process.ts` | L0 | 1.0.0 | active | Process/stages validation (ADR-0083 DEG-P-*), distinctness check (`--determinism` flag) | —| L0+L1 | —|
| `validate-raci.ts` | L0 | 1.2.1 | active | RACI validation per ADR-0083 DEG-R-01..05 + ADR-0084 DEG-R-06/07; DEG-R-06: human-accountable must match gate; DEG-R-07: actor_types key set must equal R/A/C/I union | —| L0+L1 | —|
| `lib/dependency-guard.ts` | L0 | 1.0.2 | active | DEPENDENCY GUARD — scans delivered scripts' bare-package imports vs project package.json, reports missing packages in the upgrade plan (T-20260920-001) | —| L0+L1 | —|
| `lib/upgrade-policy.ts` | L0 | 1.66.0 | active | exports `lifecyclelessText()` (equal-version agent drift) + `isDeliveredDiff()` (dev-sync 3.9 auto-E5, rollout hardening 2026-09-21) | —| L0+L1 | —|
| `helpers/golden-reference-loader.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `helpers/mirror-hygiene.ts` | L0 | 1.0.0 | active | v1.0.0 mirror-hygiene scanner (R6, spec docs/designs/2026-09-25-verifier-platform-expansion-design.md): a platform skill mirror contains only skill directories; stray files (SKILLS.md/README*.md) and non-skill dirs are findings; wired into validate-templates checkMirrorHygiene (WARN soak) | —| L0+L1 | —|
| `helpers/registries/capability-registry.ts` | L0 | 1.1.0 | active | —| —| L0+L1 | —|
| `helpers/registries/validation-policy.ts` | L0 | 1.4.0 | active | —| —| L0+L1 | —|
| `helpers/registries/variant-type-registry.ts` | L0 | 1.3.0 | active | —| —| L0+L1 | —|
| `helpers/resolve-pm-stub.ts` | L0 | 1.3.0 | active | v1.2.0 (registry & platform-policy completeness batch, spec docs/designs/2026-09-25-registry-policy-completeness-design.md R2.1): pure, read-only `composeResolvedAgentContent(agentPath, commonAgentPath, variant, opts)` returns exactly the content `resolveAgentExtendsStub` would write, without touching the filesystem (validators must not mutate the tree they audit); the resolver consumes the compose path so one merge implementation exists (in-place writer stays for the new-project/adopt-project delivery paths). Prior: v1.1.0 (T-20260924-003, spec docs/designs/2026-09-25-inventory-decisions-batch-design.md R2.2): generic `resolveAgentExtendsStub(agentPath, commonAgentPath, variant, opts)` wrapper — the pm canonical-prose check (H12) moves behind an injected `opts.isCanonicalStubBody` (pm passes isCanonicalPmStubBody; the empty-body i18n-specialist stubs skip it); `resolvePmExtendsStub` stays as a thin back-compat wrapper. Prior: Shared agents/pm.md normalization — ADR-0033 extends-stub resolution against the L1 body (H12 non-canonical prose flag) + L1-B metadata strip with project-local lifecycle regeneration; extracted verbatim from new-project §2.3b/§2.5, shared with the adopt-project settling pass | —| L0+L1 | —|
| `helpers/skills-registry.ts` | L0 | 1.2.0 | active | v1.2.0 (registry-policy-completeness batch W5, spec docs/designs/2026-09-25-registry-policy-completeness-design.md R5.1): registry auto-sync machinery — collectRegistryDrift, listSkillDirs, splitRootRegistry, collectCatalogEntries, collectCatalogDrift, syncVariantExclusiveCatalog, syncGenericRegistry, collectWorkspaceRegistryFindings (pure compute shared by the sync CLI, validate-templates VA-08, and unit tests; the root Variant-Exclusive catalog reconciles via a dedicated path — its 7th column is the owner-variant list, not notes). Prior: v1.1.0 (T-20260924-008, spec docs/designs/2026-09-24-skills-registry-overlay-reconcile-design.md): adds collectDeliveredSkills + pruneSkillRegistryRows (fresh-scaffold reconcile half); extractFrontmatterVersionAndReviewed moved in verbatim from upgrade-project.ts. v1.0.0: parse/reconcile project skills/SKILLS.md (T-20260922-001) | —| L0+L1 | —|
| `lib/platforms.ts` | L0 | 1.2.0 | active | Platform-list SSOT constants (PLATFORM_SKILL_BASES, PLATFORM_MIRROR_DIRS); Step 1 of the platform-parity program (spec: docs/designs/2026-09-24-platform-ssot-constant-design.md) | —| L0+L1 | —|
| `co-abap/new-requirement.ts` | L2 | 1.2.0 | active | Variant-local requirement scaffolder — creates `deliverables/REQ-NNN-<slug>/` (01_srs.md, 05_unit_test_plan.md, 06_release_report.md) and inserts the RTM row in deliverables/index.md. v1.1.0 (spec docs/designs/2026-09-26-new-requirement-scaffolding-design.md): repo-root resolution fix (folders were landing under scripts/deliverables/), --help/-h handling, 05/06 pre-scaffolding per the standardized deliverable set | —| L2-only | —|
| `lib/ci-workflow-merge.ts` | L0 | 1.1.0 | active | v1.0.0 (T-20260930-026 PR-A, ADR-0094): fail-closed merge/validate of a project `.github/workflows/ci.yml` against the template — 12 error codes (MARKER_*, REGION_*, YAML_PARSE, DUPLICATE_KEY, RESERVED_JOB, FORBIDDEN_TRIGGER, TEMPLATE_JOB_DRIFT, MIGRATION_UNSAFE); PROJECT-JOBS region is untrusted input; legacy migration copies original text slices (never re-serializes); fs confined to applyCiWorkflowMerge (temp + re-validate + atomic rename) | —| L0+L1 | —|
| `validate-surface-registry.ts` | L0+L1 | 1.1.2 | active | v1.0.0 (2026-10-01, T-20261001-018, spec docs/designs/2026-10-01-surface-registry-validator-design.md): §11.0 supported-surface registry validator (ADR-0097 follow-up) — parses the 8-row CONSTITUTION table as the single source, checks instruction files/platform dirs per family/L2 skill mirroring (mirror:false honored, SCAFFOLD_COMPOSED excluded) at L0/L1/L2, compares templates/common/docs/context.md rows verbatim (one source), renders documented gaps (docs/surface-gaps.json) as WARN with ticket id and undocumented gaps as FAIL; audit.ts gate with --strict. | —| L0+L1 | —|
| `hooks/pm-role-bootstrap.ts` | L0 | 1.1.2 | active | SessionStart hook (all sources: startup, resume, clear, compact) injecting PM bootstrap reminder to read AGENTS.md and agents/pm.md before first response — design spec docs/designs/2026-10-02-pm-role-bootstrap-design.md | —| L0+L1 | —|
| `lib/self-managed-tools.ts` | L0+L1 | 1.3.1 | active | v1.0.0 (2026-10-02, T-20261002-001, spec docs/designs/2026-10-02-self-managed-tool-surfaces-design.md): shared loader for docs/self-managed-surfaces.json — the generic self-managed tool registry. Validators consult isSelfManagedPath to skip tool-owned surfaces (graft platform mirrors + helpers transferred to tool custody); selfManagedMirrorSkills seeds verify-platform-lifecycle's VERSION_EXEMPT_PLATFORM_SKILLS. | —| L0+L1 | —|
| `dependency-audit.ts` | L0 | 1.4.1 | active | v1.0.0 (T-20261003-011, spec docs/designs/2026-10-03-dependency-audit-waiver-design.md): waiver-aware `bun audit --json` gate for the CI dependency-audit job — fails on any high/critical finding, treats empty/unparseable output as an infrastructure failure, and adds a reviewed advisory-waiver channel (`.github/dependency-waivers.toml`; strict schema: advisory GHSA id, package, version pin, scope, reason, decided_by, revisit_by). Fail-closed on malformed file, expired revisit-by date, stale waiver (advisory no longer in audit output), installed-version drift, duplicate waivers, and dev-only scope contradiction | —| L0+L1 | —|
| `normalize-registry-provenance.ts` | L0 | 1.2.2 | active | v1.1.0 (2026-10-07, co-newbiz review follow-up): explicit nonstandard-vocabulary handling — shape-valid rows whose source/layer vocabulary is a per-repo convention (co-newbiz's `co-newbiz · L3-only prose` rows, 81 at review time) are skipped AND reported instead of falling out of the parse regex silently; duplicate script keys across registry rows are reported (report-only). Motivation: the co-newbiz format review found its vocabulary truthful (zero variant-delivered scripts) and only 6 hand-deduped duplicate rows. Prior: v1.0.0 (2026-10-07, spec docs/designs/2026-10-07-registry-provenance-normalization-design.md): initial release — relabels fossil provenance stamps in inherited project scripts/SCRIPTS.md registries: L1-delivered rows untouched, variant-overlay rows whose file exists in templates/<variant>/scripts become `L2 · L2-only`, project-local rows become `L3 · L3`, rows whose file exists nowhere are reported as ghosts (--strict fails on them, no auto-edit). Idempotent; --dry and --root for reuse across the fleet; wired into upgrade-project.ts v1.66.0 as a non-fatal post-upgrade pass. Motivation: fleet inspection found 113 fossil rows across 8 projects (co-deck 60, co-safety 33, co-consult 9, co-architect 6, co-game 3, co-price 2, co-design 1, co-abap 1) — stamps inherited from the 2026-07-02 L1 sync outlived the restructure that dropped those rows from the true L0/L1 registries | —| L0+L1 | —|
| `helpers/version-bump.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-10-08, user directive): pure staged-version-bump detection (`detectVersionBumps`, `diffChangesVersion`, `hasTestUnitScript`) for dev-sync step 4.85 | —| L0+L1 | —|
| `lib/package-merge.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-10-09, T-20261009-002, design 2026-10-09-scaffold-package-merge-and-baseline-surfacing): scaffold package.json merge primitives — mergePackageJson (scalar variant-wins, object keys per-key, non-object overlay preserves generated), hasTier2Scripts, evaluateScaffoldPackageContract (VA-08 decision core) | —| L0+L1 | —|
| `lib/skill-graph-compat.ts` | L0 | 1.3.1 | active | v1.3.1 (2026-12-01, T-20261201-005): frontmatterVersion() folds lone-CR line endings to LF after CRLF->LF so lone-CR markdown resolves frontmatter version (#2287). v1.3.0 (2026-11-30, spec docs/designs/2026-11-30-skillgraph-hash-platform-independence-design.md, U-20261130-003): normalizeForHash folds lone-CR endings; exported compareCodeUnit retires ICU-dependent localeCompare from output-affecting sorts. v1.1.0 (2026-10-09, T-20261008-009): normalizeForHash strips the ADR-0033 stub `variant:` token alongside `scope:` — stub agent families stop re-appearing as E2 drift findings. Prior: v1.0.0 (2026-10-08, skill-graph v2 design): v1 -> v2 skill-graph compat loader (`loadSkillGraph`, `upgradeSkillGraph`), `capabilityOf` (fleet-convergence grouping key), `contentHash`/`normalizeForHash`, `dedupeEdges`, `findCapabilityDivergence` (E2). Shared by generate/verify-skill-graph, skill-graph-fleet-report, graph-delta-log, validate-templates | —| L0+L1 | —|
| `lib/skills-used.ts` | L0 | 1.0.1 | active | v1.0.0 (2026-10-08, skill-graph v2 E3): `## Skills Used` evidence parser (`parseSkillsUsed`) extracted from skill-session-review.ts; shared with generate-skill-graph.ts | —| L0+L1 | —|
| `helpers/commit-message.ts` | L0 | 1.2.0 | active | v1.1.0 (T-20261012-011): the count is always present in fallback subjects — even the zero-classifiable case carries \"(N files)\". v1.0.0 (2026-10-11, U-20261008-001, spec docs/designs/2026-10-11-backlog-batch-2-design.md): pure commit-message composition for dev-sync step 1 (`isWeakCommitMessage`, `deriveCommitMessage`, `composeCommitMessage`) — weak caller shapes replaced by a task-staged-set summary, 72-char budget, spec-id citation | —| L0+L1 | —|
| `helpers/ignored-tooling.ts` | L0+L1 | 1.0.0 | active | v1.0.0 (2026-10-11, T-20261011-014): selectIgnoredToolingArtifacts — picks machine-local tooling artifacts (extensionless executables, binary extensions) out of a git ls-files --others --ignored listing, skipping dep/cache/build trees and OS junk; consumed by upgrade-project's pre-upgrade stash inventory warning. | —| L0+L1 | —|
| `helpers/local-patch-scan.ts` | L0+L1 | 1.1.1 | active | v1.0.1 (2026-10-13, U-20261012-001): dropped @l2-propagate:false — upgrade-project imports this helper, so scaffolds must deliver it; the header made the delivery derivation skip it while the scaffold copied it (Test 26 drift) and projects failed typecheck TS2307. v1.0.0 (2026-10-02, T-20261002-015): pure LOCAL-PATCH marker scanner for the upgrade report — finds LOCAL-PATCH(upstream-request: id or pending) across text files, skipping dependency and non-text trees; consumed by upgrade-project pre-delivery. | — | L0+L1 | — |
| `helpers/substitute-placeholders.ts` | L0+L1 | 1.3.0 | active | v1.3.0: exported pure `applySubstitutions`/`substituteFiles` (strict-UTF-8 guard, explicit file list) for adopt's scoped substitution; CLI flow guarded by import.meta.main, behavior unchanged | —| L0+L1 | —|
| `lib/env-sample.ts` | L0+L1 | 1.0.0 | active | —| —| L0+L1 | —|
| `lib/managed-block-merge.ts` | L0+L1 | 1.9.0 | active | v1.4.0 (2026-09-29): hyphenated WORKSPACE-MANAGED keys matched (tier-model-mapping now reaches projects); repeated keys pair by occurrence; missing later occurrence inserted after its predecessor. Prior: v1.3.0 (spec docs/designs/2026-09-27-hermes-merge-marker-design.md): COMMON-HERMES joins MANAGED_PATTERNS (after its COMMON-CODEX twin) — the HERMES.md MERGE delivery to existing L2 projects activates (ADR-0093 shipped the file L0/L1 but the pattern gap made the MERGE pass skip it); engine untouched (pattern-generic positional path). Previous: v1.2.0 (T-20260924-010) COMMON-CODEX joins MANAGED_PATTERNS — the CODEX.md MERGE pass union-merge activates | —| L0+L1 | —|
| `lib/model-literal-patterns.ts` | L0 | 1.2.0 | active | v1.0.0 (2026-10-11, T-20261011-015): shared model-ID literal detection for skill-lifecycle-audit Check MM and sync-model-registry.ts — versioned claude-/gemini-/gpt-5.* regex set + pure findModelLiterals; registry model IDs live only in docs/workspace-schema.json (models.*) and the CLAUDE.md §6 / AGENTS.md §3.6 managed prose, never in skills | —| L0+L1 | —|
| `co-abap/vsp-audit.ts` | L2 | 1.2.0 | active | Variant-delivered script (auto-registered at upgrade, T-20261012-001) | —| L2-only | —|
| `co-abap/scratch-cleanup.ts` | L2 | 1.1.0 | active | Variant-delivered script (auto-registered at upgrade, T-20261012-001) | —| L2-only | —|
| `co-abap/install-vsp.ts` | L2 | 1.2.0 | active | Variant-delivered script (auto-registered at upgrade, T-20261012-001); v1.2.0 post-install credential guidance uses .env (chmod 600) or OS keychain — never export SAP_PASSWORD (U-20261028-015, template-side fix) | —| L2-only | —|
| `co-abap/setup.ts` | L2 | 1.1.0 | active | Variant-delivered script (auto-registered at upgrade, T-20261012-001) | —| L2-only | —|
| `co-abap/install-bun.ts` | L2 | 1.0.1 | active | Variant-delivered script (auto-registered at upgrade, T-20261012-001) | —| L2-only | —|
| `co-abap/vsp-publish.ts` | L2 | 1.1.1 | active | Variant-delivered script (auto-registered at upgrade, T-20261012-001) | —| L2-only | —|
| `co-abap/vsp-task.ts` | L2 | 1.0.1 | active | Variant-delivered script (auto-registered at upgrade, T-20261012-001) | —| L2-only | —|
| `helpers/gitleaks-merge.ts` | L0+L1 | 1.1.0 | active | v1.0.0 (2026-10-13, T-20261013-010): extracted mergeGitleaksToml + extractGitleaksArray from upgrade-project — unit-testable gitleaks.toml merge that preserves project-only allowlist entries; replacer-function merge keeps `$''`-anchored entries literal. | — | L0+L1 | — |
| `helpers/registry-append.ts` | L0+L1 | 1.2.0 | active | v1.0.0 (2026-10-13, T-20261013-001): shared ## Registry-table row-append mechanics (new-project §6.6 + upgrade-project VARIANT SCRIPTS SYNC dedupe). | — | L0+L1 | — |
| `hooks/codex-user-prompt-gate.ts` | L0 | 1.0.0 | active | UserPromptSubmit (Codex CLI/Desktop App/IDE extension) identity gate enforcing the PM Gateway single-point-of-entry rule (AGENTS.md §3.1): a slash-style prompt invoking a rostered specialist (agents/*.md minus pm.md) from a session without a fresh pm-role-bootstrap marker gets `{"decision":"block"}` with a PM Gateway reason (documented Codex UserPromptSubmit block shape); prose mentions are not gated; fail-open. Wired via .codex/hooks.json (SessionStart reuses pm-role-bootstrap unchanged + UserPromptSubmit gate), mirrored to templates/common/.codex/ via the codex-hooks propagation domain; variant (L2) wiring out of scope — variants carry no .codex config layer; Codex trust-gating (hash-pinned /hooks review, skipped-until-trusted) documented in CODEX.md §1. Spec: docs/designs/2026-10-18-codex-user-prompt-gate-design.md | —| L0+L1 | —|
| `hooks/pm-dispatch-gate.ts` | L0 | 1.3.1 | active | PreToolUse (Claude `Agent`) / BeforeTool (Gemini `invoke_subagent`) identity gate enforcing the PM Gateway single-point-of-entry rule (AGENTS.md §3.1): a rostered specialist dispatch (agents/*.md minus pm.md) from a session without a fresh pm-role-bootstrap marker gets `ask` (Claude) or `deny`-with-reason (Gemini); fail-open. Delivery surface (2026-10-17; gate script itself verbatim at v1.0.0 per design §2.2): gate mirrored into templates/common/scripts/hooks/ (startup wiring) and delivered to the 13 variant platform settings via the propagation chain — sync-variant-settings.ts v1.1.0 (MANAGED_SUBSTRINGS + `.claude` PreToolUse / `.gemini` BeforeTool rows + sameFamily stale-replace), new-project/upgrade-project/adopt-project/project-to-variant post-scaffold wiring (lib/upgrade-policy.ts SYNC claim), post-scaffold check A/Sync covered by verify. Spec: docs/designs/2026-10-17-pm-dispatch-gate-design.md; audit.ts ::1793-1802 wording generalized to managed-hook drift | —| L0+L1 | —|
| `helpers/variant-context.ts` | L0+L1 | 1.0.0 | active | v1.0.0 (2026-10-26, U-20261026-002): pure variant-context placement guard — variant.json name -> docs/<variant>.context.md convention-path check with skip/pass/fail finding (fail carries the return-or-register remediation); fs injected for fixtures; consumed by audit.ts v2.55.0 placement gate. | — | L0+L1 | — |
| `lib/platform-skeleton-merge.ts` | L0 | 1.2.1 | active | v1.0.0 (spec docs/designs/2026-10-25-managed-platform-skeleton-design.md, ADR-0101): canonical-section registry (MANAGED_SKELETON_SECTIONS v1: CLAUDE §2/§3/§4.5/§5/§6, GEMINI §5) + mergeSkeletonSections() — the upgrade MERGE pass (upgrade-project mergeWorkspaceManaged) runs it strictly AFTER mergeManagedBlocks for CLAUDE.md/GEMINI.md. Missing registered sections insert at template-relative anchors (before/afterZoneContaining); drifted bodies replace only under guards G1 (no project-only heading/comment in the span — keeps co-abap's LOCAL-PATCH GEMINI §5) and G2 (≤120-line cap), with the number-collision guard logging SKELETON DRIFT for occupied numbers. Pure, import-safe, never throws; replaces push snapshots[] for the caller's fail-closed <file>.pre-skeleton.bak (T-20260917-010 pattern); byte-equal present sections are a silent no-op (idempotent). validateSkeletonRegistry() backs the validate-templates skeleton-registry arm (SK-01); section content always read from templates/common/<rel> at merge time | —| L0+L1 | —|
| `helpers/design-lint-roots.ts` | L0+L1 | 1.1.0 | active | v1.0.0 (2026-10-26, U-20261026-006): pure design-lint scan-root resolver — configured designLint.scanRoots filtered by existence; when none exist, falls back to the design-lint.ts conventional uiSourceRoots default (./playground/src, ./src) so audit.ts and the standalone lint agree on the same schema; skip verdict names both the configured roots and the conventional candidates; fs injected for fixtures; consumed by audit.ts v2.56.0 design-lint gate. | — | L0+L1 | — |
| `helpers/pre-commit-script-gate.ts` | L0 | 1.2.0 | active | v1.1.0 (2026-10-27, T-20261027-010): parseCheckAErrorsDetailed — Check A extraction from AuditResult.errors that PRESERVES the fixData payload so pre-commit check 6c keeps its actionable "→ Fix:" output while finally reading the real wire shape; parseCheckAErrors delegates to it so the two extractions cannot drift. v1.0.0 (2026-10-27, T-20261027-009): import-safe merge-aware SCRIPTS.md gate for pre-commit check 6 — gate decision (pass / proxy-fail / merge-verify), Check A error parsing from `lifecycle-sync-audit.ts --json` (AuditResult.errors, level==error), exit-code content gate with an injectable audit-runner seam so unit tests target the module (pre-commit.ts itself runs main() at import) | —| L0+L1 | —|
| `helpers/theme-token-policy.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-10-27, U-20261027-005): DESIGN-R2 theme-invariance key classification — theme presets in tokens.json may override only color/shadow tokens (typography/spacing/borderRadius/target-size are theme-invariant); shared by compile-tokens.ts v1.3.0 (hard compile error) and design-lint.ts v2.3.0 (themes sub-check) so the two enforcement points cannot drift; kebab-normalized membership test | —| L0+L1 | —|
| `sync-agent-mirrors.ts` | L0 | 1.4.1 | active | v1.2.0 (2026-10-28, T-20261029-008): CHECK-mode out-of-root degrade — a standalone CI checkout has no workspace ancestor, so extends-stub discovery hard-threw inside the SSOT parse and the audit gate blocked every real-CI project PR (co-abap #227, co-safety #220); when no templates root is discoverable AND generated mirrors exist, --check returns green with an explicit WARN (parity cannot be verified out-of-root — run inside a workspace checkout or pass --templates-root), write mode keeps the hard error (deliberate write, never auto-repair); discovery extracted to the exported pure discoverTemplatesRoot({root, searched}) reused by resolveTemplatesRoot (same bounded walk, same error text). Prior: v1.1.0 (2026-10-28, canary finding on Projects/co-newbiz — design §4.2 flagged ASSUMPTION verified with a real gap): extends-stub L1 bodies are sourced via templates-root DISCOVERY — the first ancestor of the target root carrying templates/common/agents (bounded 8-level walk), with an explicit `--templates-root <workspace>/templates` override (validated against the common/agents shape before any per-file work) taking precedence; not-found is a hard error naming every searched ancestor, never a silent fallback. In-project runs previously resolved the stub source against <project>/templates, which never exists in a delivered project. Mirror OUTPUT bytes unchanged — only where the stub body is sourced from; new-project/adopt-project wiring passes the workspace templates/ explicitly. Prior: v1.0.0 v1.0.0 (2026-10-28, spec docs/designs/2026-10-28-platform-agent-mirror-design.md, DEC-20261028-06, PR-1 root scope): initial — one template-managed generator projecting the platform-neutral agents/*.md SSOT (scalar `tier:` only, NO `model:` field) into the mirror directory of every registry-marked agents-capable platform (docs/workspace-schema.json platform_surfaces; v1 = Claude Code only). Idempotent compare-then-write with atomic writes, provenance manifest (.sync-agent-mirrors-managed.json) so user-added mirrors are never removed and no/corrupt manifest removes nothing, PID-stamped advisory lock with stale-lock recovery (sync-skills T-20260912-017 pattern), extends-stubs project as self-contained resolved personas via the scaffold-time composer (helpers/resolve-pm-stub.ts composeResolvedAgentContent — import-verified pure), exported resolvePlatformModel ports the agent-model-gate v1.2.0 claude-<alias>-<ver> → <alias> rule, and the B-PGW-pattern registry↔adapter coverage guard fails loud before any per-file work. Mirrors are project-scoped: a root without variant.json is a green no-op (design §12). `--check` is the blocking parity gate consumed by the audit arm (spawn-if-exists, the validate-model-registry precedent) and dev-sync step 4.61. CLI: `--check`, `--dir <path>`. | — | L0+L1 | — |
| `helpers/changelog-duplicates.ts` | L0+L1 | 1.1.0 | active | v1.0.0 (2026-10-29, U-20261028-013 — spec docs/designs/2026-10-29-delivery-bookkeeping-engine-design.md §3.A4): CHANGELOG structural-duplicate detection (`changelogGateFindings`) for dev-sync step 3b — duplicate `### <Category>` headings within one `## [...]` release section and duplicate `[Unreleased]` sections (`^## [Unreleased]` prefix match); pure, CRLF-safe, preamble ignored; each finding names the merge action. | —| L0+L1 | —|
| `helpers/spec-header-consistency.ts` | L0+L1 | 1.0.0 | active | v1.0.0 (2026-10-29, T-20261029-002 — spec docs/designs/2026-10-29-retro-records-registration-design.md §6): pure registry-vs-design-header status parsing — extractStatusHeaderValue finds the house-style `- **Status**:` list line; parseStatusHeaderValue returns the FIRST status-vocabulary word in the value (earliest position, word-bounded, case-insensitive — "implemented (registry SSOT; retro-marked from draft ...)" parses as implemented, not draft); classifySpecHeader yields match/mismatch/unparseable verdicts; consumed by audit.ts v2.59.0 spec-check Check 6 (mismatch FAIL, header-less docs aggregated WARN); unit-pinned by tests/unit/spec-header-consistency.test.ts | —| L0+L1 | —|
| `route-audit-scan.ts` | L0 | 1.0.1 | active | v1.0.0 (2026-10-29, T-20261029-005 — spec docs/designs/2026-10-29-route-audit-scan-fleet-design.md): fleet-general write-route audit tripwire generalized from Projects/co-newbiz/scripts/co-newbiz/route-audit-scan.ts (co-newbiz PR #742, FR-SEC-07 — swept 226 write routes to 0 unaudited). Every route.ts exporting POST/PUT/PATCH/DELETE must reach an auditTokenPatterns match within its local import graph (depth-3) or carry a reason-mandatory (>= 10 chars), wildcard-rejected, stale-checked allowlist entry; no-API-surface targets are a SKIP (exit 0, design-lint skip convention). ONE config mechanism: docs/workspace-schema.json `routeAudit` block (auditTokenPatterns + optional allowlist/sharedInfra; designLint/platform_surfaces block precedent) — script constants carry the co-newbiz defaults verbatim; a present-but-malformed block is a hard error. Unit-pinned by tests/unit/route-audit-scan.test.ts. NOT wired into audit.ts/dev-sync — wiring is a deliberate follow-up once a host project adopts the routeAudit block | —| L0+L1 | —|
| `changelog-normalize.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-10-31, T-20261031-003 — spec docs/designs/2026-10-31-changelog-normalize-design.md): CHANGELOG structural normalizer — the gate-carried migration path for the dev-sync step 3b duplicate gate. Consumes `changelogGateFindings` (helpers/changelog-duplicates.ts) as the findings source so healer and detector cannot disagree. Structure-only repair: duplicate `### <Category>` blocks collapse into the first occurrence's position (entries appended in original relative order), and all `[Unreleased]`-family sections (`## [Unreleased]`, dated variants) merge into ONE canonical `## [Unreleased]` at the position of the first. Entry lines never edited; frontmatter (`lang: ko` / `lang_reason: legal`) and preamble byte-identical; idempotent; zero findings = byte-untouched; CRLF-safe. Modes: write (default), `--dry-run` (unified diff to stdout), `--check` (exit 0 when zero findings). Consumed by dev-sync step 3b fail-then-heal; unit-pinned by tests/unit/changelog-normalize.test.ts. | —| L0+L1 | —|
| `lib/generator-manifest.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-10-31, U-20261029-004 — spec docs/designs/2026-10-31-variant-generators-design.md §6.1): loader + runner for project-authored `scripts/<variant>/generators.json` generator manifests — strict parse (JSON shape, `version: 1`, `{}` = the documented empty-manifest no-op, name charset, ≤ 16 generators / ≤ 8 outputs, argv[0] must be `bun`, outputs non-empty, sources advisory), path containment (absolute paths and `..` traversal rejected; command script must exist with its realpath inside the project root — symlink escape rejected at declaration-load time; outputs/sources re-checked lexically against the concrete root), duplicate-name rejection across manifests; `runDeclaredGenerators` executes array-form Bun.spawnSync with cwd pinned to the project root (no env fabrication), verifies outputs on exit 0, stages them via array-form `git add`, and fails loudly (`[generator:<name>]` rows, last 20 lines secret-scrubbed via scrubSecretLines — key/token/secret/password/credential value assignments elided, no partial staging). Consumed by dev-sync step 3.86 and validate-templates.ts (additive arm). Unit-pinned by tests/unit/generator-manifest.test.ts | —| L0+L1 | —|
| `lib/hook-dedupe.ts` | L0 | 1.4.0 | active | v1.1.0 (2026-10-31, design docs/designs/2026-10-31-graft-trail-migration-design.md R2.4 arm (a), U-20261031-009): dropMissingPathHookEntries(template, exists) — the trail-migration JSON_MERGE guard; drops template hook entries whose command references a repo-relative path the exists predicate reports missing (shell-token path extraction: script/config extensions only, `${CLAUDE_PROJECT_DIR:-.}/` interpolation stripped, absolute/`..` tokens ignored, extensionless tokens never candidates); pure, injectable exists for fixture tests. tests/unit/graft-trail-migration.test.ts. Prior: v1.0.0 (2026-10-31, spec docs/designs/2026-10-31-template-security-hardening-design.md R2.6, U-20261031-008): hook-entry dedupe + drift analysis for .claude/settings.json — dedupeClaudeSettingsHooks (consumed by upgrade-project's JSON_MERGE pass) collapses exact (event, matcher, command) duplicates, first occurrence wins, distinct commands preserved; analyzeClaudeHookDrift (consumed by lifecycle-sync-audit Check I) flags within-event duplicate pairs and per-event entry counts exceeding the common template; dedup is within-event only (cross-event repeats are intentional) | —| L0+L1 | —|
| `helpers/hub-topology.ts` | L0+L1 | 1.2.0 | active | v1.0.1 (2026-11-01): drop stray // @l2-propagate: false header (copy-paste remnant from hub-promotion.ts) — the header made delivery derivation (scaffold-markers.ts deriveNewProjectDelivery) exclude an L0+L1 script that scaffolding delivers, failing test-new-project E2E Test 26; comment-only, no behavior change. Prior: v1.0.0 (2026-11-01, design docs/designs/2026-11-01-hub-consolidation-design.md §2.4 Phase 1): pure hub_topology registry helpers — strict semver parse/compare, registry shape validation (fail-closed), cross-variant duplicate derivation (L1-common excluded via common-contract), the three FAIL legs (unregistered-duplicates with declared-soak WARN, variant-identity clobber, consumer minimum_version), consuming-variant loader; one derivation shared by validate-templates.ts v1.70.0 hub legs, audit.ts v2.61.0 hub-resolve, and hub-promotion.ts v1.0.0. Unit-pinned by tests/unit/hub-topology-legs.test.ts | —| L0+L1 | —|
| `hooks/agent-model-gate.ts` | L0 | 1.3.1 | active | v1.3.0 (L1 promotion, 2026-11-02, Phase 4 hook-delivery wave): added to templates/common/scripts/hooks/ byte-identically — the hook was L0-only, invisible to upgrade-project's version-gated SYNC_IF_NEWER: scripts/ pass, so every fleet project/hub lacked it while the root canonical set (hub-bootstrap §4.4 hook-integrity comparison) carried it; no content change, version unchanged. Content: v1.3.0 (2026-10-26, ADR-0102 / T-20261026-018, user ruling 2): tier source moves from schema agent_tiers (removed) to each agents/<name>.md frontmatter — scalar `tier:` with uniform legacy-block fallback during transition; missing/unparseable/mixed tier WARN-and-skips per agent (same fail-open shape as the old missing-agent_tiers case); models.claude still from the schema. Prior: v1.2.0 (2026-10-26, T-20261026-009 #30): full model IDs accepted (provider/model form and any models.* registry ID); a provided-but-unrecognized value still trips but with a corrected reason that names the value instead of claiming the model param was omitted. v-fix (2026-10-02, T-20261002-013): workspace root via fileURLToPath(new URL(...)) — URL.pathname keeps a leading slash and percent-encodes spaces on Windows, producing an unusable root (same class as pm-role-bootstrap, PR #1317). Prior: — | —| L0+L1 | —|
| `external-deps.ts` | L0 | 1.2.0 | active | v1.0.0 (2026-11-07, spec docs/designs/2026-11-07-external-deps-standard-design.md §5.3, DEC-20261107-02, T-20261107-005): project-side external-deps CLI (thin wrapper over lib/external-deps.ts) — list [--json] / install [--id] (idempotent, never moves a pin, pre-install gate refuses deny-class and new off-convention entries) / verify [--manifest-only] [--json] (V1-V9; manifest-only = the offline E3 commit-time and E4 CI leg; exit 1 on FAIL) / check-updates [--json] (report only, never writes). Byte-identical L0/L1 so every delivered project verifies its own clones. Tests: tests/unit/external-deps-cli.test.ts | —| L0+L1 | —|
| `helpers/agent-mechanical-date-bump.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-04, U-20261104-003): pure decision core for dev-sync v1.38.0 step 4.87 — splitFrontmatter, isAgentMdPath (agents/ and templates/**/agents/ .md files), isMechanicalFrontmatterRewrite (HEAD-vs-worktree: body byte-identical, frontmatter differs) and bumpMechanicalLastUpdated (re-stamp via the shared bumpFrontmatterLastUpdated primitive: no injection when the key is absent, idempotent when equal, body edits and no-ops never bumped); no fs/git/clock — the caller supplies HEAD text, worktree text and the local run date; unit-pinned by tests/unit/agent-mechanical-date-bump.test.ts | —| L0+L1 | —|
| `helpers/audit-hook-sweep.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-04, U-20261104-001): extracted verbatim from audit.ts §28 — templates co-* variant.json script_manifest.local audit-variant hook collection (manifest parse, hook resolution relative to the templates root, malformed-variant.json surfacing) so the §28 sweep is unit-testable without running the full audit pipeline; consumed by audit.ts v2.62.0; unit-pinned by tests/unit/audit-hook-sweep.test.ts | —| L0+L1 | —|
| `helpers/memory-union-verify.ts` | L0+L1 | 1.10.0 | active | v1.2.0 (2026-11-06, T-20261106-007 — the gate-deadlock closure): the archive vs union-verify fight — merge e73b51057 deleted memory/2026-10-29.md (archive-memory retention, post-activation); the gate's prescribed repair (restore in the working tree) was immediately undone by step 3.8's archive move (memory/archive/), and with the file absent the repaired-at-head check could not run — permanently FATAL. Fix: the repaired-at-head check falls back to memory/archive/<basename> when the worktree file is absent — the archive is the documented end-state and its content IS the parent blocks (relocated, not destroyed). Also (T-20261106-005 item 2): git plumbing failures now WARN to stderr (an incomplete sweep is observable, no longer indistinguishable from an empty window). Prior: v1.1.1 (2026-11-06, T-20261105-002 follow-through — first post-merge sync finding): the deleted-file arm (archive-memory 7-day retention deletes a flat log; merge e73b51057 landed that deletion post-activation) pushed an unconditional FATAL "file deleted while a parent still carries session blocks" — archival deletions are the documented retention cycle, now tiered repaired-at-head (INFO) when the MEMORY.md index row for the deleted log survives (the tombstone is the positive evidence, the same positive-evidence-only posture as filterTransientCheckouts); no tombstone keeps the original tier (a genuine clobber deletion stays FATAL). Unit-pinned by the archival-deletion fixture. Prior: v1.1.0 (2026-11-05, T-20261105-002): the v1 gap closed — post-activation drop findings were unrecoverable because Arm A compared the merge commit's OWN blob, so "restore in the working tree — the repair lands forward" could never clear a finding (design §5.3's "a repaired file passes" premise did not hold; live-blocked since merge c8aba5d61). New: droppedBlocks (parent-labeled strict-missing extraction, verifyUnion refactored onto it) + repairedAtHead (every parent-owed block present in the working-tree content under the strict rules PLUS one absorption tolerance — an UN-HEADED parent block counts as restored when its trimmed text appears verbatim in the head content; headed blocks keep the strict heading+firstLine rule so containment cannot fake a heading) + unionScan re-tiers such groups 'repaired-at-head' (INFO) by reading the worktree file; unreadable worktree keeps the original tier. Consumed by dev-sync v1.41.0 step 3.88. Prior: v1.0.0 (2026-11-05, T-20261104-001 — spec docs/designs/2026-11-05-merge-integrity-design.md §5.1): memory session-block union-verify — the gate for git ort auto-merge / conflict-resolution corruption of append-only memory/YYYY-MM-DD.md session logs (2026-11-04 incidents: dropped blocks + fused heading/separator, no conflict markers, hand-repaired). Pure exported core: parseBlocks (verify-memory.ts:109 split convention), verifyUnion (every block owed by either parent must appear in the merged result — exact trimmed fingerprint first, heading+firstLine fallback for cosmetic reflows, order/dedup-tolerant; plus fuse detection: any block with >= 2 '## Session Summary' headings — and the block/separator count invariant) and verifyWellFormed (Arm B structural integrity). Thin git plumbing: listMemoryMerges (bounded 7-day/20-merge sweep, --full-history required — default history simplification prunes TREESAME-to-one-parent merges, the clean-union shape this gate must bless), showBlob, unionScan (two-tier: activationIso cutoff — post-activation merges blocking, pre-activation historical, fail-closed on undatable commits), wellFormedScan. Exemptions mirror verify-memory.ts:37-42 + memory/archive/. Consumed by dev-sync step 3.88 (BLOCKING, two-tier rollout — see the dev-sync v1.40.0 row). Shipped to templates/common/scripts/helpers byte-identical (imported by the L1 dev-sync mirror); fully armed in delivered trees — a variant repo with no memory merge commits simply passes | —| L0+L1 | —|
| `helpers/ticket-drift.ts` | L0+L1 | 1.3.2 | active | v1.0.0 (2026-11-05, T-20261104-004 item 3 — spec docs/designs/2026-11-04-project-loss-hardening-design.md §5.3b): referenced-id drift check — scans memory/*.md for `\b[TU]-\d{8}-\d{3,4}\b` citations and resolves each via resolveTicketLocation (live stores + both archives); unresolved ids returned with file+line as candidate silent-loss events (the check that would have caught the vanished original T-20261104-004 filing). Read-only, lock-free; consumed by dev-sync step 3.87 (BLOCKING) and the `ticket.ts doctor` diagnostic arm. Shipped to templates/common/scripts/helpers byte-identical (imported by the L1 dev-sync mirror); the L0-only store dependency loads through a guarded dynamic import, so a delivered tree without the store degrades the check to a documented no-op instead of dangling | —| L0+L1 | —|
| `hooks/delete-guard.ts` | L0 | 1.2.1 | active | v1.2.0 (2026-11-06, T-20261106-005 item 1): transparent-prefix bypass closed — sudo/env/nice/xargs/nohup are skipped (stacked forms and env assignments included) before verb detection, so `sudo rm -rf Projects` no longer walks past the guard; negative tests pin benign prefixed reads stay unflagged. Prior: v1.1.1 (2026-11-05, windows-latest CI + U-20261104-002 windows-sep class): containment helpers (isInsideWorkspace, isAllowlisted) normalize both operands via resolve() and case-fold on win32 before comparison — separator-agnostic (a POSIX-literal root vs path.sepped target never matched under bare startsWith) and case-insensitive (a case-mismatched in-workspace spelling must not read as outside; resolve-fallback targets get no realpath case-normalization). Allowlist segments stay case-sensitive by design. expandTilde accepts the win32 separator form. Prior: v1.1.0 (2026-11-05, L1 promotion — forced by the propagation SSOT): the gemini-settings propagation domain mirrors root .gemini BeforeTool entries into templates/common/.gemini on every sync, so the v1.0.0 wiring landed in the L1 template (commit a57dc970a) while the hook stayed L0-only — scaffolded projects would fire bun against a missing file on every shell command. Mirror delivered via propagate-to-templates (gateguard 1.3.0 precedent; the workspace-root marker string literal is functional code and survives the sanctioned comment scrub). Design §6 had deferred mirror+wiring to Phase 2 and did not account for the propagation contract — deviation flagged for PM review. Prior: v1.0.0 (2026-11-05, T-20261104-004 item 1 — design docs/designs/2026-11-04-project-loss-hardening-design.md §5.1): PreToolUse Bash (Claude, decision `ask`, exit 0) / BeforeTool run_shell_command (Gemini, decision `deny`, exit 2) recursive-delete guard. Gates `rm` with -r/-R/--recursive (any permutation, incl. combined flag bundles) and `trash`/`trash-put` whose operands resolve inside the workspace root (CLAUDE_PROJECT_DIR env, else the security-validator upward-walk markers, symlink-canonicalized); separator-split segment heuristic (double-ampersand, double-pipe, semicolon, pipe, newline) — not a shell parser. Regenerable-artifact allowlist (path-segment match, case-sensitive) with the .git-beneath depth-2 suppression of the allowlist bypass (the incident's fatal class; os.tmpdir() targets exempt from the re-check). Dry-run-list-first marker protocol (DELETE_GUARD_STATE_DIR or <tmpdir>/ai-workspace-delete-guard/<sanitized session_id>.json, 30-min TTL; ls/tree/stat/du -s/find -maxdepth listings of workspace-interior paths record {resolvedPath, at}; Claude stays `ask` with the marker softening only the reason, Gemini downgrades to allow — Manual approval supplies the confirmation, DEC-20261104-02 ruling 3). ALLOW_RECURSIVE_DELETE=1 reviewed escape (pre-push.ts precedent). Fail-open on hook-infrastructure errors (unreadable stdin/JSON/missing command), fail-closed on parsed gated commands. Header records the resolved non-firing-deny-rule finding for the .claude/settings.json `Bash(rm -rf *)` rule (matcher never invoked on the incident harness — most probable; documented wrapper/rule-scope gaps as secondary). git clean / find -delete deferred to v2 (ruling 4). L1 mirror deferred to Phase 2 (design §6). Wired: .claude/settings.json PreToolUse Bash, .gemini/settings.json BeforeTool run_shell_command. Tests: tests/unit/delete-guard.test.ts | —| L0+L1 | —|
| `lib/external-deps.ts` | L0 | 1.7.0 | active | v1.1.0 (2026-11-07, spec docs/designs/2026-11-07-external-deps-standard-design.md §5.2-§5.4 + Addendum, DEC-20261107-02, T-20261107-005): external-deps STANDARD — manifest schema v2 (required license / usage 'as-is' / adapter; optional excluded_components / license_decision; v1 dual parse, all writers emit v2); EXTERNAL_DEP_LICENSE_POLICY single source of truth (allow / review / review-standalone GPL-needs-decision / deny incl. AGPL + unknown ids; OR most permissive, AND/WITH strictest); R3 install_dir collisions are a parse error, a NEW entry off external/<id> fails (installed → WARN); preInstallGate (E5 — a gated entry is never cloned by fetchProjectExternalDeps, which also gains onlyIds); verify primitives V1-V9 (verifyProjectExternalDeps, checkAsIs, checkUpstreamLicenseFile, checkPinTag, scanExcludedComponents); migrateManifestV1ToV2. Byte-identical L0/L1. Prior: v1.0.0 (2026-11-07, spec docs/designs/2026-11-07-external-deps-machinery-design.md — implements the upstream external-dependency machinery): shared external-dependency machinery — strict external-deps.json parsing/validation (D1: unknown fields rejected, propagation enum, https-only repos without credentials, project-relative install_dir, shell-metacharacter-free command templates), install/refresh via git argv-array only (no shell anywhere — the audit's shell-injection heuristics have no surface), the D3 update core (ls-remote semver tag compare, compatibility-test runner, pin-drift tripwire), D5 gitignore coverage, D4 vendoring-guard detection + loose install_dir extraction (works on legacy/interim manifest shapes), and the D2 scaffold-fetch core fetchProjectExternalDeps (WARN posture, --strict-external-deps opt-in) shared by new-project §7.9 and the unit tests. parseExternalDepsManifest's allowLocalRepos opt-in is TEST-only (file:// fixture repos per design §4; production callers never enable it) | —| L0+L1 | —|
| `lib/fleet.ts` | L0 | 1.4.0 | active | v1.0.0 (2026-11-07, spec docs/designs/2026-11-07-fleet-membership-ssot-design.md §4/§5, DEC-20261107-01): fleet membership SSOT helpers — the SOLE code path allowed to derive fleet membership (Projects/co-* minus the docs/fleet-membership.json exclusions; enforced by tests/unit/fleet-iteration-routing.test.ts, design §9.3). loadFleetRegistry (absent file = zero exclusions, historical behavior; malformed = fail-closed detail), fleetExclusions/excludedFleetIds (throw on malformed), isFleetMember, listFleetProjects (sorted Projects/<name> paths), isFleetProjectPath (B-class path guard), exclusionForName/exclusionNotice (single-source §6.3/§6.4/§6.7 operator messages). Pure over an injected root, one-derivation discipline as helpers/hub-topology.ts; unit-pinned by tests/unit/fleet-membership.test.ts. L0-only — never propagated to templates/ or scaffolded projects, never added to any propagation map (design §11 hard rule).  DELIVERY NOTE (deviation recorded in the PR + DEC-20261107-01 condition 7): delivered L0+L1 (leaf pure-module class per the IC-01 fix policy, ADR-0073 Amendment 4) because three L0+L1 sites (audit.ts A6, validate-templates.ts A8, evidence-backport-scan.ts A3) statically import it — the design §11 'never delivered' rule is amended for the HELPER ONLY: docs/fleet-membership.json stays strictly L0-only (never propagated), and a delivered copy reads the PROJECT's own docs/fleet-membership.json (absent there → zero exclusions → historical behavior), so no workspace membership state ever reaches L1/L2. | —| L0+L1 | —|
| `lib/git-aware-scan.ts` | L0 | 1.1.0 | active | v1.0.0 (2026-11-03, T-20261103-004): git-aware discovery helpers for scripts whose output is COMMITTED — trackedFilesUnder (one cached `git ls-files -z` query, NUL-split, forward-slash-normalized), isTrackedRel (fail-open on null/non-git), checkoutBranch (`git -C <dir> branch --show-current`), isTransientCheckoutBranch (`pr/*` = transient working copy per the landing convention), filterTransientCheckouts (pure split of candidate checkouts into members vs PR copies; only positive evidence excludes). Closes two leak classes: untracked files inside tracked dirs (generate-skill-graph.ts decisions/ADR scan) and transient PR checkouts inside the wholly-gitignored Projects/ tree (skill-graph-fleet-report.ts) | —| L0+L1 | —|
| `lib/trail-block-parity.ts` | L0 | 1.1.0 | active | v1.0.0 (2026-11-08, design docs/designs/2026-11-08-trail-fleet-standard-design.md §5.4, DEC-20261108-01 R1/R3): TB-01 primitives — extractTrailBlock / countTrailBlocks / compareTrailBlock for the AGENTS.md trail marker block (trail:start/end, tool-owned; presence and bytes workspace-pinned root == common == every variant, normalized line-parity per the PM-04b contract; duplicate detection for the tool-re-append vs hand-copy collision class). Unit-pinned by tests/unit/validate-trail-block-parity.test.ts | —| L0+L1 | —|
| `generate-skill-lifecycle-records.ts` | L0 | 1.4.0 | active | v1.3.0 (2026-11-12, U-20261112-005 PR-3): exports pure recordHookVerdict for the dev-sync step 4.505 hook; scripts/skill-record-enforcement.json is now enforce:true so SLR findings are errors. Prior: v1.2.0 (2026-11-12, U-20261112-005 PR-1b): Korean text in generated records is wrapped in backticks (wrapHangulInCode) so validate-md-language.ts accepts them without a lang: ko declaration. Prior: v1.1.0 (2026-11-12, common-agents CA-1, design docs/designs/2026-11-12-common-agents-for-common-skills-design.md §7): SLR owner-agent rule is strict for common skills — the owner must exist in templates/common/agents (variant-only and L0 root agents no longer count); variant-own skills unchanged; severity still follows scripts/skill-record-enforcement.json. Prior: v1.0.0 (2026-11-12, U-20261112-005 PR-1, design docs/designs/2026-11-12-skill-lifecycle-record-delivery-design.md §4.2): lifecycle-record generator — projected records for common skills, derived records for variant-own skills, --check byte parity, --write, --project <path> for project-local skills; owner resolution (frontmatter, then scripts/data/skill-owner-map.json, else fail); SLR evaluation core consumed by validate-templates.ts. Unit-pinned by tests/unit/generate-skill-lifecycle-records.test.ts | —| L0+L1 | —|
| `lib/country-scoped-agents.ts` | L0 | 1.2.0 | active | v1.0.0 (2026-11-12, CA-3+AE-3): pure planning helpers (isPrunedForCountry, agentsToPrune, agentPrunePaths, scrubAgentReferenceLines) behind the country-scoped agent prune; unit-tested in tests/unit/country-scoped-agents.test.ts | —| L0+L1 | —|
| `lib/git-env.ts` | L0 | 1.2.0 | active | v1.2.0 (2026-11-09, P0 correctness fix): gitEnvUnset() DELETED and replaced by gitCleanEnvForShell(base?) → Record<string, string>, a full copy of base/process.env minus GIT_REDIRECT_ENV_KEYS with undefined values filtered. Rationale, verified on Bun 1.4.4: `$.env(obj)` REPLACES the whole child environment — `.env({GIT_DIR: undefined})` + `printenv PATH` prints nothing and exits 1, while `.env(process.env)` prints the full PATH — so an `{key: undefined}` map is the ENTIRE child env (incident chain: rogue commits → unset-map 'fix' → missing PATH → 26 of 268 unit files failing at dev-sync step 4.85 with `Executable not found in $PATH: "git"`). gitCleanEnv() unchanged for spawnSync callers (spawnSync merges over process.env). v1.1.0 (2026-11-09, rogue-commit incident): added gitEnvUnset() (RETRACTED in v1.2.0), used at every pipeline test spawn and by the git-aware helpers; layer raised to L0+L1 because the delivered hooks (pre-push) and the delivered helpers now import it. v1.0.0 (2026-11-09, spec docs/designs/2026-11-08-gw-tenant-loop-and-hardening-design.md): git repo-redirection environment sanitizer — gitCleanEnv(base?) copies base (or process.env) minus the nine redirection vars (GIT_DIR, GIT_WORK_TREE, GIT_INDEX_FILE, GIT_OBJECT_DIRECTORY, GIT_ALTERNATE_OBJECT_DIRECTORIES, GIT_COMMON_DIR, GIT_CEILING_DIRECTORIES, GIT_NAMESPACE, GIT_CONFIG; identity/config vars like GIT_AUTHOR_* and GIT_CONFIG_GLOBAL are kept; GIT_REDIRECT_ENV_KEYS is exported for validators). A hook context (`git push` pre-push) exports GIT_DIR aimed at the checkout's private git dir and every inheriting git spawn honors it over cwd discovery — fixture init/add/commit landed a rogue `initial` commit on the PR branch and the hygiene gate inspected the wrong repo (2026-11-09 tenant-loop QA wave; 2026-11-07 external-deps incident class). Consumers: scripts/check-workspace-hygiene.ts (L0-only gate) and the tenant-loop suites' fixture/spawn env | —| L0+L1 | —|
| `lib/hermetic-test-roots.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-11, T-20261110-012 Scope C-C): detector for cwd-derived workspace roots in test files (`const <root-like name> = process.cwd()`), consumed by audit.ts hermetic-test-roots.| —| L0+L1 | —|
| `lib/post-delivery-verify.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-11, T-20261110-012 Scope C-A, DEC-20261110-04 PR-3): sibling-test selection, pre-delivery capture (subject hashes + outcomes), changed-subject trigger, bun-test failure parsing, new-failure diff for upgrade-project.ts post-delivery verification.| —| L0+L1 | —|
| `lib/repo-integrity.ts` | L0 | 1.2.0 | active | v1.1.0 (2026-11-09, spec docs/designs/2026-11-09-repo-integrity-mode1-detector-design.md §3, T-20261109-002): corruption-MODE-1 detector + worktree-scope snapshot — ROGUE_IDENTITY_EMAIL_PATTERNS (seeded `/^test@example\.com$/i`; extending = one commented literal + census re-run, NEVER a skip env), pure filterRogueCommits over one `git log` spawn (SHA + identities + subject, \x1f record format — unit-testable without git), scanRogueCommitsInRange/scanRogueCommits (non-zero exit → ok:false, fail-closed; empty rev-args refused), resolveRogueScanBase (upstream → origin/main → refuse; 2026-11-09 census: ZERO test@example.com identities in the full history — false-positive evidence), rogueScanRefusalLines (one derivation for the dev-sync 4.88 Arm-2 gate and the pre-push pushed-range scan); snapshotRepoConfig gains worktreeEntries gated on the extensions.worktreeConfig probe (verified 2026-11-09: extension OFF → `--worktree --list` falls back to the LOCAL listing so the read is probe-gated; extension ON + no config.worktree file → exit 128 "unable to read config file … config.worktree" = an EMPTY scope, not a failure), formatRepoConfigDeltaRows for the `wt: ` rows. Unit-pinned by tests/unit/repo-integrity.test.ts v1.2.0. Prior: v1.0.0 (2026-11-09, spec docs/designs/2026-11-08-gw-tenant-loop-and-hardening-design.md §11): repository-config integrity guard — snapshotRepoConfig() serializes `git config --local --list` as sorted key=value lines plus the effective core.bare; diffRepoConfig() is the pure added/removed/changed diff (order-insensitive, multi-value aware); assertWorkTreeHealthy() returns the one-line refusal carrying the exact repair (`git config --local core.bare false`) when the tree is not usable. Closes the SECOND corruption mode of the 2026-11-09 incident — rogue commits are mode 1 — because worktrees share the main .git/config, so one redirected `git config` write is repo-wide. Callers: dev-sync.ts v1.45.0 (start-of-run invariant + blocking step 4.88 gate) and hooks/pre-push.ts v1.8.0 (snapshot/compare around the changed-path test run); every git spawn inside runs under gitCleanEnv(). No sanctioned-writer exclusion — verified 2026-11-09 that no script writes THIS repository local config during a run | —| L0+L1 | —|
| `lib/template-vintage.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-12, DEC-20261111-01, design 2026-11-11-upgrade-overwrite-protection PR-B): template-vintage provenance - blobIdOf (git hash-object parity), loadTemplateBlobHistory (one `git log --raw` per template root, horizon 2026-06-01), vintageMatch (CRLF-normalized, multi-root), readBlobTexts; consumed by upgrade-project.ts (equal-version resolver, vintage ADOPT, MERGE_DROP).| —| L0+L1 | —|
| `lib/workspace-hygiene.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-08, spec docs/designs/2026-11-08-gw-tenant-loop-and-hardening-design.md §5.1): fixture-root hygiene classifier — classifyWorkspaceHygieneResidue flags `?? <top>/` porcelain rows (porcelain collapses an entirely-untracked directory to one trailing-slash row) whose top is one of the design's eight known dirs (Projects, services, templates, tests, docs, scripts, agents, skills); tracked-dirty rows, untracked FILES and nested dirs inside tracked dirs, and unknown tops stay clean. Pure — no git/fs (unit-pinned by tests/unit/workspace-hygiene.test.ts); one derivation, two callers: scripts/check-workspace-hygiene.ts and dev-sync step 6.4 (imported by the delivered dev-sync → L0+L1, git-status.ts precedent); C-quoted rows unquoted first | —| L0+L1 | —|
| `detect-backport.ts` | L0 | 1.0.1 | active | v1.0.0 (2026-11-18, spec docs/designs/2026-11-17-sync-auto-detection-design.md §5/§6, DEC-20261117-06 — detection batch PR-B, T-20261118-001): sync-embedded detection of backport candidates and template-layer defects, run by a conditional sync-skill step (dev-sync.ts untouched — gate-off /sync stays byte-identical, AC-1). Gate: variant.json `syncDetection` block (absent key == OFF; malformed block treated as OFF + WARN, the PR-C validator owns the loud FAIL) or the `--detect-backport` one-off argument override. Diff surface `origin/main...HEAD`; evidence classes E1 LOCAL-PATCH markers (pending → file-upstream template-defect, real U-id → already-filed report-only) via helpers/local-patch-scan.ts, E2 SYNC-claim delivered edits (mechanical-file list excluded), E3 retired-token whole-word scan over delivered-content claims (JSON_MERGE included — the §4 graft worked example, AC-3), E4 new managed-surface files (skills/<name>/SKILL.md, scripts/helpers/, scripts/lib/, evidence-models/, agents/<name>.md) → reusable-asset/unsure. Report schema detect-backport-report/1 written to <git-dir>/detect-backport-report.json + console summary; state file <git-dir>/detect-backport-state.json records filed dedupe tokens (duplicate-local, never re-filed) with deterministic uid backfill from LOCAL-PATCH markers; §5.8 unresolved_template_defects summary block is warning-only, never a gate. Cap max_tickets_per_sync 1..5 default 3, allocation E1 > E2 > E3 > E4. Flags: --project, --dry-run (zero file writes), --json (stdout pure JSON, summary to stderr). Read-only on the tree. Unit-pinned by tests/unit/detect-backport.test.ts (26 tests). v1.0.0 L1 mirror published with the detection batch PR-C validator gate (variant_extensions._shared.syncDetection registration + validate-templates.ts v1.86.0 sync-detection shape check; gate SSOT parseSyncDetection reused by the validator so the check and the runtime gate cannot diverge) | —| L0+L1 | —|
| `lib/spec-landing.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-18, T-20261117-015, spec docs/designs/2026-11-18-dev-sync-hunk-staging-design.md §3): pure helpers for the dev-sync step-6.55 spec-registry dangling-reference gate — parseRegistryEntries parses a registry.json blob and throws on malformed content (fail-closed), specEntryPath derives the one-file-per-spec entry path, requiredPathsForEntry lists the entry JSON + design `file` targets, danglingSpecRefs names every required path absent from the resulting commit. Pure — no git/fs (unit-pinned by tests/unit/spec-landing.test.ts); one derivation, two callers: dev-sync step 6.55 and the unit suite (imported by the delivered dev-sync → L0+L1, workspace-hygiene.ts precedent) | —| L0+L1 | —|
| `handbook/check-generated-content.ts` | L0 | 1.0.1 | active | — | — | common | — |
| `helpers/adoption-provenance.ts` | L0+L1 | 1.0.0 | active | v1.0.0 (2026-11-20, T-20261120-001 — design docs/designs/2026-11-20-adoption-gaps-batch-design.md): source-variant adoption-residue detection for the re-base prune — loadAdoptionProvenance reads the adopt-project decisions file (.claude/adopt-project-decisions.json, the provenance carrier that survives the settling variant.json removal), isAdoptionIdentityFlipped gates on the variant.json identity, declaredSkillNames parses a variant template skill set, selectSourceVariantPruneCandidates applies the fail-safe six-way conjunction (never guesses — every filter independently blocks), listSkillDirNames resolves template/project skill sets; pure + fs-guarded, unit-pinned by tests/unit/adoption-provenance.test.ts | — | L0+L1 | — |
| `helpers/delivery-riding.ts` | L0+L1 | 1.0.0 | active | v1.0.0 (2026-11-19, T-20261119-005 residual + T-20261119-009 — spec docs/designs/2026-11-19-delivery-riding-records-design.md): pure delivery-riding helpers consumed by upgrade-project v1.112.0 — isSubRegistryGoverned (scripts/<variant>/ sub-registry governance scope), variantSubRegistryRowFor (unique bare-basename variant-sub-registry row lookup; ambiguous and absent are fail-closed upstream), buildMainRegistryRow (8-column deck-precedent main-registry row synthesis, cell-sanitized), synchronizeRecordMetadata (surgical hand-authored record Version/Owner alignment with deterministic Status/Skill/Metadata insertion anchoring, CRLF-preserving), recordBumpPlan (R1 arm decision among noop / refresh-template / derive / derive-failed / metadata-align), loadSkillOwnerMap (workspace skill-owner-map loader; generate-skill-lifecycle-records' loadOwnerMap is module-private). Unit-pinned in tests/unit/delivery-riding.test.ts (30 cases incl. the verdict-contract pins) | —| L0+L1 | —|
| `lib/audit-fail-hint.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-22, T-20261122-004 / U-20261122-010 — design docs/designs/2026-11-22-dev-sync-skill-graph-preconvergence-design.md D2): pure audit.ts FAIL-line parser for dev-sync step 3.9's failing-sub-check hint — stripAnsi (audit's colors are unconditional constants), parseAuditFailLines (stderr lines, `[FAIL] ` prefix — the stable FAIL channel by audit's construction; stdout's [PASS]/[WARN] rows are not failures), failSubCheckName (text before the first " — "/": " separator — presentation only, the full message is always printed alongside), formatSpecCheckHint (`- <name>` + indented full message per FAIL, cap 10 + `… +N more`). audit.ts's output contract is consumed as-is; if audit.ts ever changes its FAIL shape only this parser needs a follow-up. Side-effect-free, no fs/spawn; unit-pinned by tests/unit/audit-fail-hint.test.ts (delivered: imported by the L0+L1 dev-sync.ts, so the L1 mirror rides the same propagation path — one derivation, two callers) | —| L0+L1 | —|
| `lib/snapshot-freshness.ts` | L0 | 1.1.0 | active | v1.0.0 (2026-11-23, T-20261123-008 intent — spec docs/designs/2026-11-23-fleet-graph-machinery-batch-design.md §3): pure snapshot-freshness assessment behind the audit gate's new skill-graph snapshot freshness arm — assessSnapshotFreshness({dir, todayIso, warnAfterDays?, failAfterDays?}) over `snapshot-YYYY-MM-DD.json` filename dates (the fleet sweep's committed filenames — clone-stable, never mtime; malformed names ignored deterministically). Named exported thresholds: WARN_AFTER_DAYS=8 (one full missed week of the daily 03:00 sweep, +1 day grace), FAIL_AFTER_DAYS=15 (two missed weeks ≈ sustained runner failure). Boundary spelling: exactly 8 → ok, 9 → warn, exactly 15 → warn, 16 → fail. Missing dir or zero matching entries (empty dir, malformed-name-only) → fail with latest/ageDays null. Latest = lexicographic max of matching dates (ISO sorts correctly); ageDays = calendar-day difference against the INJECTED todayIso (the module never reads the clock — the audit call site passes the KST date; pure/testable). Pure fs + no clock (unit-pinned by tests/unit/snapshot-freshness.test.ts SF-T1..T10); one derivation, two callers: the audit gate + the unit suite (imported by the delivered audit → L0+L1 byte-identical pair, spec-landing.ts precedent) | —| L0+L1 | —|
| `lib/extends-resolution.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-28, U-20261128-003 — spec docs/designs/2026-11-28-sync-worktree-robustness-design.md §3): the shared canonical extends-pointer resolver for the ADR-0033 `extends: ../../../agents/<name>.md` convention. resolveExtendsTarget({stubPath, extendsRaw, projectRoot, maxAncestors?, templatesRootOverride?}) is pure (no I/O beyond existsSync) and resolves `../`-anchored pointers by stripping the `../` run and anchoring the remainder at the discovered workspace root (bounded-8 ancestor walk for templates/common/agents, duplicated from sync-agent-mirrors' discoverTemplatesRoot semantics — drift pinned by tests/unit/extends-resolution.test.ts), then falling back to the exact legacy file-dir-relative target, then the templates-convention path; non-`../` pointers keep the naive-first chain with no discovery for step 1. Returns {target, source, candidates, searchedAncestors} — call sites own the error/warn emission naming every candidate searched. Canonical wins over naive when both exist (the L0-roster intent, owner-approved 2026-11-28); identical bytes at depth 2, so canonical-layout mirrors are unchanged. Consumers: sync-agent-mirrors v1.4.0 (stub-body source), audit.ts v2.74.0 (checkVariantAgentSections, silent-skip → WARN), upgrade-project v1.127.0 (D9 stub-compose arm) | —| L0+L1 | —|
| `lib/skill-frontmatter-merge.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-28, T-20261128-004 — design docs/designs/2026-11-28-origin-l2-drift-design.md §3.1): the origin-L2 authority model as pure functions — compareVersions (numeric componentwise semver; the 1.10.0-vs-1.6.0 lexicographic trap is the T-004 bug class), mergeStaleFrontmatter (preserve variant frontmatter verbatim except stamp advance on strictly-numerically-newer + absent-key fill; protects scope/lang/lang_reason/owner/audit_exception), healSkillFile (common-authoritative body swap + body-embedded audit_exception line preservation + WS-05a legalization of the re-synced body — table rows carrying actionable L0-only tool references dropped, prose names neutralized; pinned by tests/unit/skill-frontmatter-merge.test.ts). Consumers: sync-skills-to-l2.ts v2.0.0 (heal apply lane) | —| L0+L1 | —|
| `lib/worktree-prep.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-11-28, U-20261128-005 — spec docs/designs/2026-11-28-sync-worktree-robustness-design.md §5): dev-sync self-provisioning helpers. enumerateNestedPackages(root) — depth-2 package.json scan excluding external/ (vendored trees own their install story), Projects/, node_modules interiors, and dot-dirs, returning only dirs whose node_modules is ABSENT (warm layouts enumerate to [], so repeated runs are zero-cost); pythonProvisionCommand(variantJson) — reads the optional script_manifest.provision.python manifest field (absent/malformed → null); runEnvironmentPrep(root, {exec?, dryRun?}) — the runner behind dev-sync step 3.94: no-op unless <root>/variant.json exists (workspace-root sync can never install inside Projects/*), nested `bun install` once per enumerated dir, Python provision only when .venv/bin/python3 is absent AND the hook is declared (executed as `bun <path> --soft` — stamp-idempotent, failure degrades to a warning). Nothing is mirrored (no .env, no .venv copy — provisioning replaces mirroring per the §5.4 ruling). Consumer: dev-sync v1.55.0 | —| L0+L1 | —|
| `helpers/memory-structure-fix.ts` | L0+L1 | 1.1.1 | active | v1.0.0 (2026-12-04, T-20261202-018 — design docs/designs/2026-12-04-memory-union-fused-block-design.md §3.4): mechanical fused-block separator repair and the owner-acknowledge structure baseline, as one node:fs+node:crypto helper next to memory-union-verify.ts (the design's recommended shape; verify-memory.ts v1.4.0 carries the thin CLI flags). `fixFusedSeparatorsInContent` / `fixMemoryFileStructure` split every fused block (>= 2 `## Session Summary` headings in one `/\n---\n/` segment) at its embedded line-start boundaries inserting ONLY `---` separator lines (byte diff reported, idempotent, no content synthesis); `memory/.structure-baseline.json` records `{ file, fused-signature-hash }` pairs via the explicit owner action (`--acknowledge-structure`); a matching Arm B fused-heading finding whose file+hash pair is baselined downgrades FATAL to a loud WARN (dev-sync step 3.88 consumes `unacknowledgedFusedSignatures`); any content change re-arms the FATAL, stale entries are stale-harmless, and a corrupt baseline fails toward FATAL (never disables). No environment-variable skip path. L0+L1 posture identical to memory-union-verify.ts. Pinned by FU-T7/FU-T8 in tests/unit/memory-union-verify.test.ts. | — | L0+L1 | — |
| `hooks/orca-model-gate.ts` | L0 | 1.1.1 | active | v1.0.0 (2026-12-04, T-20261204-002 — design docs/designs/2026-12-04-orca-tier-model-dispatch-design.md §3.2): PreToolUse/Bash gate enforcing explicit `--model` on `orca agent launch`, `orca orchestration worker-start`, and `orca worktree create --agent`; blocks in ask mode directing callers to `bun scripts/orca-dispatch.ts`. | —| L0+L1 | —|
| `lib/dev-sync-lock.ts` | L0 | 1.0.0 | active | — | — | L0+L1 | — |
| `lib/orca-dispatch-lib.ts` | L0 | 2.1.1 | active | v1.1.0 (2026-12-04, T-20261204-004 — design docs/designs/2026-12-04-orca-codex-unattended-launch-design.md §3.2/§3.3): Codex unattended-launch detection helpers — probeSchedule (3 worker-show probes evenly spread over ~30 s), classifyObservation / classifyWorkerShowOutput (agentWait null → clear, field absent → unknown never guessed, kind hook or prompt-text naming the hooks-review dialog → blocked, any other non-null shape → unknown with waitSeen for the loud-warning path), computeHooksHash (SHA-256 over the sorted ~/.codex/hooks.json entry set plus the ~/.codex/hooks/graft/ names-and-sizes listing — hashes only, hook contents never leave the digest) and lastTrustedHooksHash (backward evidence-JSONL scan skipping blocked and old-format lines). Unit-pinned by tests/unit/orca-dispatch.test.ts; consumer: orca-dispatch.ts v1.1.0. | —| L0+L1 | —|
| `orca-dispatch.ts` | L0 | 2.1.1 | active | v1.1.0 (2026-12-04, T-20261204-004 — design docs/designs/2026-12-04-orca-codex-unattended-launch-design.md §3.2/§3.3): post-launch blocked-launch detection — after a dispatch that yields an operationId the wrapper polls `orca orchestration worker-show --dispatch <id> --json` (3 probes spread over ~30 s); a launch parked on the Codex "Hooks need review" trust dialog exits 3 BLOCKED_NEEDS_HUMAN (new code alongside 0/1/2) with the dispatch id, parked prompt and the one-time fix (a person approves the dialog once in Orca's Codex tab; the approval persists keyed to the hook content until Orca's managed hooks change; verify with `orca agent hooks status`); unknown agentWait shapes warn loudly with the quoted evidence but keep the verdict; an absent agentWait field keeps the old behavior; `--launch-timeout-ms <ms>` makes the launch cap tunable (default 120000 unchanged) and a timeout probes worker-show BEFORE the FAIL report so a parked launch reclassifies to exit 3; the evidence JSONL line gains blocked true/false/unknown + evidenceKind + hooksHash; §3.3 pre-flight re-arm detector prints "Codex hooks changed since the last trusted launch" when the current hash differs from the last evidence line that was NOT blocked (hashes only). Env: CODEX_HOME overrides the Codex config dir for the hash inputs; ORCA_DISPATCH_PROBE_SPREAD_MS is the test hook for the probe spread. | —| L0+L1 | —|
| `helpers/sanitize-strings.ts` | L0+L1 | 1.0.0 | active | New (2026-12-05, CodeQL fleet-wide sanitization fixes): fixed-point HTML-comment/tag/script-block stripping and a backslash-then-quote string escaper, shared by agent-lifecycle-audit.ts, readme-lifecycle-audit.ts, lib/skills-used.ts, skill-session-review.ts, migrate-quality-gates.ts, and templates/common/scripts/handbook/*. | — | L0+L1 | — |
| `delegate.ts` | L0+L1 | 1.2.0 | active | v1.2.0 (2026-12-06, Windows CI): check 3 compares canonical paths (`realpathSync.native` first, `realpathSync` fallback, win32 case-fold) so an 8.3 short-name or drive-letter-cased `--root` no longer refuses a legitimate root; exact-root semantics unchanged. Prior: v1.1.0 (2026-12-06, spec docs/designs/2026-12-06-spoke-delegation-improvement-gate-design.md §4.8): approval-verify passthrough — the project is stamped from the shim and a disagreeing --project is refused with exit 2. Prior: v1.0.0 (2026-12-06): spoke-side delegation shim. v1.0.0 (2026-12-06, spec docs/designs/2026-12-06-spoke-delegation-improvement-gate-design.md §2.4): spoke-side delegation shim — three fail-closed root checks on realpath, requester stamped from its own location, refuses a set TICKET_WORKSPACE_ROOT, and execs the root ticket.ts create / change-request / status. Delivered to projects (the design's L0+L1+L2 vocabulary maps to this registry's L0+L1). | — | L0+L1 | — |
| `merge-gate.ts` | L0 | 1.7.0 | active | v1.1.1 (2026-12-07, T-20261207-007 follow-up — live observation on open runner PRs #2443/#2445): a `git merge origin/main` can place a `/sync` session block BETWEEN two pre-existing blocks. v1.1.0 required additions at the tail of the hunk, so that purely additive shape was refused. An interior block is now permitted when its last non-empty added line is its own `---` separator; an unterminated interior block still refuses (`interior_insertion_unterminated`) because it fuses two session blocks into one segment (the memory union gate's [fused-heading] defect). No other rule changed. Prior: v1.1.0 (2026-12-07, T-20261207-007 — ADR-0105 Decision 2 Amendment 2026-12-07, spec docs/designs/2026-12-07-protected-path-memory-carveout-design.md): the protected-path floor is now mechanical. The gate reads `docs/protected-paths.json` from the project, matches the PR's changed files against `protectedPaths` (gitignore-style, root-relative globs) and REFUSES with `protected_path:<glob>`. ONE carve-out keeps `/sync`'s always-appended session block mergeable: a `memory/YYYY-MM-DD.md` diff that is purely additive and carries the dev-sync marker for THIS PR's head branch plus a `## Session Summary` heading. Everything else under `memory/**` still refuses — MEMORY.md, archive, skill-review, .structure-baseline.json, deletions, edits to a pre-existing block. Fail-closed: an unreadable config refuses, and so does a carve-out candidate whose diff is unavailable. The arm runs after the author checks and before the check-rollup arms, so no protected PR can report GREEN; every pre-existing verdict arm is unchanged. Prior: v1.0.3 (2026-12-06, live billing wall shape on co-deck PR #289 — same on co-design #115, co-develop #240, co-deck #287, co-design #113, co-develop #238): the fleet `ci.yml` declares a needs-dependent `Unit Tests (os)` job that GitHub reports as SKIPPED with `runner_id: null` and zero steps. The all-jobs predicate required `runner_id === 0`, so one skipped job made `every()` false and the gate could NEVER return BILLING_WALL for any project with a needs-dependent job. A job that actually ran always carries steps, so a null/undefined runner_id on a zero-step job means "never assigned a runner" — null now reads as 0; the zero-steps requirement is unchanged, so a started-and-failed job still voids the wall. Verdict logic untouched. Prior: v1.0.2 (2026-12-06, live gh CLI): `gh pr view` does not expose `baseRepository`; request only valid fields and derive the base owner from --repo, with the head owner from `headRepositoryOwner`. The first live gate run died on the invalid field. Prior: v1.0.1 (2026-12-06, live billing wall on co-security PR #186): accept a `failure` workflow run whose jobs all carry runner_id 0 and zero steps as never-started wall evidence (GitHub does not always report `startup_failure`), and exempt those check-run names from the started-red arm. A check that actually ran still refuses. Prior: Verdict-only CI-substitute merge gate for the billing-wall exception (ADR-0105 Decision 3, re-authorized 2026-12-06; DEC-20261206-01): classifies a PR's check rollup (GREEN/RED/PENDING/EMPTY), requires never-started evidence (startup_failure run + billing annotation + runner_id 0 + zero steps) before any wall merge, then runs the compensation battery (exit codes are the verdict), optional secrets scan and external-deps verify, and enforces the author allowlist, fork refusal and per-night cap. Never runs `gh pr merge` — the caller (sync skill / batch runner) merges on exit 0 and records `test-integrity: unverified`. Fixture flags (--pr-json/--check-runs-json/--workflow-runs-json/--jobs-json/--annotations-json/--diff-file) keep it testable offline. Spec docs/designs/2026-12-06-billing-fallback-merge-gate-design.md | —| L0+L1 | —|
| `lib/spec-record-gates.ts` | L0 | 1.0.0 | active | v1.0.0 (2026-12-07, T-20261207-006, spec docs/designs/2026-12-07-record-gate-hardening-design.md): pure detectors for the record-keeping gate blind spots — findStaleUnadjudicatedSpecs (non-final status older than the 14-day window with no `review_notes`), hasEvidencePointer (PR #, commit sha containing a digit, T-/U-/DEC-/ADR pointer — the spec-register status-advance write gate), findUnregisteredDesigns (added `docs/designs/2026-*.md` with no docs/specs row, matched on the entry `file` field and never the id slug), normalizeRepoPath/isDatedDesignPath. No fs, no clock, no git. One derivation, three callers: audit.ts spec-check Checks 7/8, spec-hygiene-sweep.ts, and tests/unit/spec-record-gates.test.ts (imported by the delivered audit → L0+L1, spec-landing.ts precedent) | —| L0+L1 | —|
| `helpers/local-patch-coverage.ts` | L0+L1 | 1.0.0 | active | v1.0.0 (2026-12-09, U-20261209-006 a — design docs/designs/2026-12-09-delivery-truthfulness-local-patch-and-manifest-coverage-design.md §A): block-level LOCAL-PATCH coverage — measureLocalPatchCoverage(projectText, templateText, rel) returns markedBlocks/evolvedBlocks/evolvedLines/markedLines/unregisteredBlocks/unregisteredLines/templateAheadBlocks. A block is MARKED only when a LOCAL-PATCH marker sits inside its line range or on the two lines immediately above it; TEMPLATE_AHEAD_REGION blocks are a separate class never counted against marker compliance. Built on censusDivergentBlocks (the same LCS analysis the instruction census uses). Pure; consumed by upgrade-project's LOCAL-PATCH report and fleet-script-parity's unregistered-blocks summary. | — | L0+L1 | — |

---

## Layer Classification Framework

> **Two layer types are in use**: `L0` (workspace root only) and `L0+L1` (workspace + template snapshot). `L0+L1+L2` is reserved but unused.

| Layer | Description | Publish | Example |
|-------|-------------|---------|---------|
| L0 | Workspace infrastructure only | No | new-project.ts, remove-project.ts, propagate-to-templates.ts |
| L0+L1 | Workspace + Template snapshot | Yes, to templates/common/ | audit.ts, hooks/pre-commit.ts |
| L0+L1+L2 | Reserved for future use | Not used (Fork Model) | N/A |

**Note**: All scripts must have L0 as their source of truth (SSOT principle). L0+L1+L2 is reserved for future architectural needs but not currently implemented due to the Fork Model (L2 variants evolve independently after scaffolding).

---

## Ownership Layers

| Layer | Location | Owner | Update Policy |
|-------|----------|-------|---------------|
| **L0 —Workspace SSOT** | `scripts/` (workspace root) | workspace maintainer | Versioned via this file |
| **L1 —Template snapshot** | `templates/common/scripts/` | publish: `bun run propagate:apply` | Explicit publish from L0 via consolidated tool |
| **L2 —Variant template** | `templates/co-*/scripts/<variant>/` | variant maintainer | Variant-specific scripts, propagated from L0 |
| **L3 —Project** | `<project>/scripts/` | project team | Independent snapshot after creation, plus L1->L3 propagation via `propagate-to-templates.ts` |

**Propagation rule**: L0 is the development SSOT. Publish L0→L1 explicitly with `bun run propagate:apply`, which is a consolidated tool that also handles L1->L3 propagation. L3 projects snapshot L1 at creation time and receive subsequent updates via propagation. No automatic back-propagation from L3.

---

## Lifecycle States

| Status | Meaning | Action Required |
|--------|---------|-----------------|
| `active` | In production use | Changes require version bump in Registry |
| `deprecated` | Scheduled for removal | `removal-date` field required; L1/L2 warned on `dev-sync` |
| `experimental` | Not guaranteed stable | Not synced to L1/L2 automatically |

**Deprecation flow:**
1. Set `status: deprecated` and `removal-date: YYYY-MM-DD` (minimum 90 days notice)
2. `bun run dev-sync` warns L1/L2 consumers on every run
3. On `removal-date`, `verify-scripts.ts --verify` **hard blocks** pre-commit

**Security advisory flow:**
1. Set `security-advisory: CVE-XXXX` (status can remain `active` or become `deprecated`)
2. `bun run dev-sync` **hard blocks** in L1/L2 until the script is updated or removed
3. Unlike deprecation, security advisories take immediate effect with no grace period

---

## Guide

### Everyday Development Scripts (Tier 2 —`bun run <script>`)

#### `audit.ts`
**Purpose**: Documentation audit gate. Checks CHANGELOG.md, workspace standards, AGENTS.md,
agent frontmatter, skill health, template lifecycle validation, and variant context guidelines
section presence (VARIANT-INJECT: guidelines [REQUIRED] marker enforcement).
**Usage**: `bun run audit`
**Runs automatically**: pre-commit hook, pre-push hook, `bun run dev-sync`

#### `dev-sync.ts`
**Purpose**: Full sync pipeline — pre-flight markdown link validation gate (`bun scripts/validate-docs-links.ts`) — session log — MEMORY.md index — CHANGELOG auto-add — audit gate — sensitive file check — branch creation — commit — push — PR.
**Usage**: `bun run dev-sync "feat: description"`
**Claude Code / Gemini**: `/sync "feat: description"`
**v1.5.0**: Added pre-flight markdown link validation gate (`bun scripts/validate-docs-links.ts`) executed before git operations to ensure all documentation links resolve.

#### `test-runner.ts`
**Purpose**: Test suite execution framework supporting `unit`, `integration`, `scenarios`, and `scripts` suites. Features parallel test execution with worker pool concurrency, worker temp directory isolation (`TEST_TEMP_DIR`), automatic fallback to sequential execution on failure, and per-suite timeouts.
**Usage**:
- `bun scripts/test-runner.ts [suite] [flags]` (default suite: `integration`)
- Via `package.json` aliases: `bun run test`, `bun run test:unit`, `bun run test:e2e`, `bun run test:full`
**CLI Flags**:
- `--parallel`: Enable parallel execution across test files (default when > 1 test file)
- `--sequential`: Force sequential test file execution
- `--concurrency <n>`: Set worker pool concurrency level (default: CPU core count up to 4)
- `--timeout <ms>`: Set per-test execution timeout in milliseconds
**v1.1.0**: Documented parallel execution capabilities, worker pool temp directory isolation (`tests/.temp/worker-<id>`), automatic sequential fallback, and CLI flags (`--parallel`, `--sequential`, `--concurrency <n>`, `--timeout <ms>`).

#### `sync-md.ts`
**Purpose**: Updates `memory/MEMORY.md` index with today's session entry.
**Usage**: Called automatically by `bun run dev-sync`. Rarely invoked directly.

#### `gen-pr-body.ts`
**Purpose**: Generates a structured template PR body from commit message + file list — template fallback for `dev-sync.ts`. (AI-mode generation via `claude -p` was removed in 1.2.0; the agent writes the PR body itself per `skills/sync/SKILL.md`.)
**Usage**: Invoked automatically. Can be called standalone: `bun run gen-pr-body "msg"`

#### `generate-scripts-readme.ts`
**Purpose**: Auto-generates scripts/README.md from SCRIPTS.md registry.
**Usage**: `bun scripts/generate-scripts-readme.ts`
**Runs automatically**: `bun run dev-sync`

#### `compile-tokens.ts`
**Purpose**: Design token compiler for `co-design`. Reads `templates/co-design/tokens.json` and generates CSS custom properties (`:root { --color-primary: ... }`) and TypeScript constant types (`tokens.ts`) for design system consistency. v1.1.0: a reserved top-level `themes` object (e.g. `dark`, `high-contrast`) compiles to `[data-theme="<name>"]` CSS blocks after `:root` plus a `themes` export in the TS output; a tokens file without `themes` compiles unchanged.
**Usage**: `bun scripts/compile-tokens.ts [--input <path>] [--out-css <path>] [--out-ts <path>] [--watch] [--check]`

#### `generate-ide-rules.ts`
**Purpose**: IDE context rules generator for `.cursorrules` and `.clauderules`. Generates IDE-specific context rules dynamically based on workspace context and agent rosters.
**Usage**: `bun scripts/generate-ide-rules.ts [--check] [--force] [--dir <path>]`

#### `render-pdf-deck.ts`
**Purpose**: Playwright paged-media presentation PDF renderer. Converts HTML presentation decks into paginated PDF files respecting `@page` print rules using Playwright headless Chromium.
**Usage**: `bun scripts/render-pdf-deck.ts [--input <file>] [--output <file>] [--check]`

#### `md-to-ooxml.ts`
**Purpose**: Markdown to Microsoft Office OOXML (`.docx` / `.xlsx` / `.pptx`) compiler script for `co-work`. Compiles Markdown source files into native Microsoft Office Open XML structures. The `.pptx` writer maps each `# ` H1 heading to a slide (heading text → title placeholder) and the content up to the next H1 to the body placeholder: list items → bullet paragraphs (indentation depth → bullet level), `##`/`###` → bold lead-in bullets, paragraphs/tables/code blocks → plain-text lines (simplified).
**Usage**: `bun scripts/md-to-ooxml.ts --input <file.md> [--output <file>] [--type docx|xlsx|pptx] [--check]`

---

### Installation

> **Bun is a workspace prerequisite.** Install it once via the [official installer](https://bun.sh/docs/installation) before using any script. `install-bun.sh/ps1` have been deleted (ADR-0036).

---

### Agent Lifecycle Scripts (Bun / TypeScript)

#### `agent-create.ts`
**Purpose**: Creates a new agent file with proper frontmatter and required sections.
**Usage**: `bun scripts/agent-create.ts <name> --role "Display Name" --group <group>`

#### `agent-delete.ts`
**Purpose**: Removes an agent file and updates AGENTS.md.
**Usage**: `bun scripts/agent-delete.ts <name> [--force]`

#### `agent-list.ts`
**Purpose**: Lists all agents with their status, group, and tier.
**Usage**: `bun scripts/agent-list.ts [--group <group>] [--verbose]`

#### `agent-verify.ts`
**Purpose**: Verifies agent/AGENTS.md synchronization (files vs. registry).
**Usage**: `bun scripts/agent-verify.ts`

#### `agent-lifecycle-audit.ts`
**Purpose**: Full agent lifecycle audit —frontmatter validation, AGENTS.md consistency,
deprecated agent references, missing fields.
**Usage**: `bun scripts/agent-lifecycle-audit.ts`
**Runs automatically**: pre-commit hook when `agents/*.md` files are staged.
**L3 policy**: scans every frontmatter-bearing document in `agents/`, including
minimal `extends` stubs such as `pm.md`.

---

### Skill Lifecycle Scripts (Bun / TypeScript)

#### `skill-lifecycle-audit.ts`
**Purpose**: Full skill lifecycle audit —owner validation, orphaned skills, deprecated
skills still being modified, dependency graph, circular dependencies, `scope` field validity.
**Usage**: `bun scripts/skill-lifecycle-audit.ts`
**Runs automatically**: pre-commit hook when `skills/**` files are staged.
**v1.2.0**: `scope` validation now accepts `workspace | common | variant | <current project's own directory name>` (was previously only the literal string `variant`, which incorrectly flagged legitimate variant-name scope values like `scope: co-consult`); `docs/_examples/skills/**` excluded from scanning (illustrative documentation, not real skills). Run once per location (workspace root + each `templates/co-*/` variant + `templates/common/`) since agent/scope resolution is relative to `cwd`.
**L3 lifecycle policy**: a detached L3 project is identified by
root `template-version.txt` plus `docs/context.md` and no `templates/`. Its skill
copies inherit L0 SSOT review evidence and lifecycle records; the audit emits `[SKIP]`
for those L0-owned checks rather than treating local upgrade commits as unreviewed skill
changes. L0 authoring contexts continue to require lifecycle records.

#### `review-baseline.ts` (retired 2026-10-13)
**Status**: RETIRED — the script no longer exists. Removed at the 0.18.0 wave
(commit 78adacd, 2026-10-13) once its checks were delivered into the template
toolset; it has no Registry row (so `verify-scripts.ts --verify` does not expect
the file) and its former `**Usage**` line is void.
**Purpose (historical)**: ran the deterministic detached-L3 project-review baseline —
delivered checks only, reporting `validate-templates` and propagation drift as N/A
because they depended on the absent L0 template source tree.
**Successors**: `bun scripts/audit.ts` (delivered baseline, incl. the former
`validate-docs-links --all` leg), `bun scripts/check-project-meta.ts` (delivered at the
same wave), and the CI docs-link gate (`validate-docs-links.ts --all` in
`.github/workflows/ci.yml`). Provenance: ledger `docs/upstream-fix-list.md` UR-1.

#### `check-project-meta.ts`
**Purpose**: Deterministic project metadata checks: CHANGELOG `[Unreleased]` heading uniqueness/position, entry format (subheading + `(#PR)` for entries dated on/after 2026-10-11), and version/`last_updated` bumps for agents/skills changed since the merge-base with `origin/main` (`[SKIP]` without origin/main), plus `vsp-version-pin` (PINNED_VERSION in `scripts/co-abap/install-vsp.ts` must equal every vsp version claim in co-abap.context.md, setup-guide.md and the write-safety-gate design).
**Usage**: `bun scripts/check-project-meta.ts`
**Provenance**: L3 | L3, active.

#### `readme-lifecycle-audit.ts`
**Purpose**: Validates README.md / README_ko.md pairing in `templates/` directories.
**Usage**: `bun scripts/readme-lifecycle-audit.ts`

#### `verify-skills.ts`
**Purpose**: Cross-validates skills referenced in `docs/context.md` against actual
skill files on disk. Detects missing or orphaned skill references.
**Usage**: `bun scripts/verify-skills.ts`

#### `sync-skill-status.ts`
**Purpose**: Synchronizes skill status between SKILL.md and registry tables.
**Usage**: `bun scripts/sync-skill-status.ts`

#### `new-project.ts`
**Purpose**: Scaffolds a new project under the workspace root. Copies `templates/common/`
and an optional variant, substitutes `[Project Name]` placeholders, strips L1-B metadata
from `agents/pm.md`, flattens `docs/_common/`, and runs the post-scaffold audit.
**Usage**: `bun scripts/new-project.ts <name> <variant>`
**Breaking change from**: `bash scripts/new-project.sh` / `.\scripts\new-project.ps1` (removed 2026-06-11, ADR-0036)
**Note**: L0 script (workspace infrastructure only). Changes must be versioned in SCRIPTS.md.

#### `remove-project.ts`
**Purpose**: Safely deletes a project directory without requiring administrator privileges.
Detects running Claude Code / Antigravity processes with user confirmation before removal.
**Usage**: `bun scripts/remove-project.ts <project-name>`
**Breaking change from**: `.\scripts\remove-project.ps1` / `bash scripts/remove-project.sh` (removed 2026-06-11, ADR-0036)
**Note**: L0 script.

#### `sync-skills.ts`
**Purpose**: Distributes skills from a project's SSOT (`skills/`) to its runtime locations
(`.claude/skills/`, `.gemini/skills/`, `.agents/skills/`). Run after any change to `skills/`
to ensure Claude Code, Antigravity, and Antigravity CLI pick up the update.
**Usage**:
- `bun run sync-skills` — workspace root only (default, unchanged from prior versions)
- `bun scripts/sync-skills.ts --dir templates/co-consult` — a single project root (variant or `templates/common`)
- `bun scripts/sync-skills.ts --all-variants` — every `templates/co-*/` variant plus `templates/common/`
**v1.4.0**: added `--dir`/`--all-variants` — the workspace-root-only default was silently leaving `.agents/skills/` (Antigravity CLI) far behind `.claude/skills/`/`.gemini/skills/` in every variant (discovered during a full skill-lifecycle audit, 2026-07-19). Run `--all-variants` after any variant-level skill change.

#### `sync-template-deps.ts`
**Purpose**: Automatic dependency version sync from root package.json to templates/common/package.json + bun.lock regeneration. Root package.json is the SSOT for shared dependency versions.
**Usage**: `bun scripts/sync-template-deps.ts [--check|--apply]`
**Runs automatically**: dev-sync step 4.52 (after propagate step 4.5, before audit step 4.9)
**Sync policy**:
- Shared deps (present in both root and template): aligned to root version
- Root-only deps: NOT auto-added to template (e.g., semver, @types/js-yaml)
- Template-only deps: NOT auto-removed (manual decision required)
- engines: aligned if shared fields differ

#### `sync-skills-to-l2.ts`
**Purpose**: Synchronizes explicitly requested skills or scripts from L1 (templates/common) to L2 variants.
**Usage**: `bun scripts/sync-skills-to-l2.ts`

#### `resolve-variants.ts`
**Purpose**: L1-B Phase script that pre-resolves `extends:` skeleton references in each `templates/co-*/` variant. Writes fully-merged files in-place so that audit can validate complete content before `new-project` runs. After resolution, `new-project.ts` only needs a simple file copy — no `merge-frontmatter` step required.
**Usage**: `bun scripts/resolve-variants.ts [--force] [--variant co-develop]`
**Idempotency**: files already marked `# @resolved-from:` are skipped unless `--force` is passed.
**Note**: L0 script (workspace infrastructure only). Not copied to `templates/common/scripts/`.

#### `verify-readme-sync.ts`
**Purpose**: Validates README.md / README_ko.md hash synchronization for workspace root and templates.
Audits user-guide.md / user-guide_ko.md translated_from_hash synchronization (FAIL stage per ADR-0055 playbook after WARN soak).
**Usage**: `bun scripts/verify-readme-sync.ts [--pre-commit] [--update-hashes]`
**v1.4.0**: Promoted user-guide translated_from_hash gate from WARN to FAIL (promoted 2026-08-24 after WARN soak through PR #647 with zero warnings observed); now returns failure count and affects exit code.
**v1.3.0**: Added user-guide translated_from_hash WARN-stage audit — detects missing/stale hashes in KO guides; --update-hashes now also seeds translated_from_hash in user-guide_ko.md frontmatter.

#### `verify-memory.ts`
**Purpose**: Validates `memory/*.md` session logs for mandatory 4-section format compliance
(`## Session Summary`, `## Changes`, `## Decisions`, `## Open Issues`) and detects
orphaned files not registered in `MEMORY.md` index.
**Usage**: `bun scripts/verify-memory.ts [--verify | --report]`
**Runs automatically**: pre-commit hook when `memory/*.md` files are staged.

#### `archive-memory.ts`
**Purpose**: Archives memory markdown files older than 7 days to keep the root memory directory clean and within context limits.
**Usage**: `bun scripts/archive-memory.ts`

---

### Multi-Agent Orchestration Scripts (Bun / TypeScript)

#### `dispatch.ts`
**Purpose**: Single-agent dispatch wrapper. Spawns one agent with a given prompt and
waits for completion.
**Usage**: `bun scripts/dispatch.ts --agent <name> --prompt "task"`

#### `render-commands.ts`
**Purpose**: Single command source `config/commands/*.md` rendered to `.claude/commands/*.md`, `.codex/prompts/*.md` and `.gemini/commands/*.toml` (`$ARGUMENTS` becomes `{{args}}`). `--check` fails on drift.
**Usage**: `bun scripts/render-commands.ts [--check]`

#### `validate-platform-parity.ts`
**Purpose**: Reports `[PASS]`/`[FAIL]` for rendered commands, MCP proxy routing on every platform config, instruction-file parity sections, skills mirrors and schema model mappings.
**Usage**: `bun scripts/validate-platform-parity.ts [--root <dir>]`

#### `dispatch-parallel.ts`
**Purpose**: Parallel multi-agent dispatch. Spawns multiple agents simultaneously and
collects results when all complete.
**Usage**: `bun scripts/dispatch-parallel.ts --platform codex|gemini|claude|hermes --plan plan.json [--max-parallel 4] [--timeout 600] [--out-dir memory/dispatch/<sub>] [--kill-grace 10] [--grant-window 60] [--run-id <id>] [--wait-grant <min>] [--allow-hermes-write] [--dry-run]`
**Hardening**: children get only an allowlisted env (PATH, HOME, USER, LANG, TERM, TMPDIR + per-platform auth vars; never SAP_*) with `SAP_PROXY_MAX_CLASS=R0`; plan text is fenced as untrusted data; children are spawned detached; on timeout or dispatcher SIGINT/SIGTERM/exit the process group gets SIGTERM, then SIGKILL after `--kill-grace` seconds (Windows: `taskkill /T`, then `/T /F`); each row file records `cleanup: graceful|forced`; `--out-dir` must resolve under `<root>/memory/dispatch`; hermes rows are refused without `--allow-hermes-write` (no verified read-only mode; prompt only via argv, unverified stdin).
**Plan rows**: role, task, tier (high|medium|low), `mode` read (default) | write. Write rows require `sapScope` {packages, objects["TYPE NAME"], actions, maxClass R2|R3} (objects disjoint across rows) and may set `worktree: true` (own git worktree under memory/dispatch/<runId>/wt/, removed after the run). Write runs need a human grant: the dispatcher writes a grant request and stops; run `bun scripts/sap-approve.ts --grant <runId>`, then re-run with `--run-id <runId>` (or `--wait-grant`). Children get `SAP_DISPATCH_GRANT`/`SAP_DISPATCH_ROW` and `SAP_PROXY_MAX_CLASS`=row maxClass; the grant is revoked when the run ends. **Proxy argv**: env vars may be dropped by CLIs before reaching the MCP proxy, so each child also gets the abap proxy started as `bun <root>/scripts/sap-mcp-proxy.ts --root <canonical repo root> --dispatch-child --dispatch-mode read|write --max-class <C> [--dispatch-grant <id> --dispatch-row <row>] -- --mode hyperfocused` (the main repo root even for worktree rows). Overrides: codex `-c mcp_servers.abap.command/args`; claude generated `<row>.mcp.json` via `--mcp-config` + `--strict-mcp-config` (other MCP servers are dropped for the child); gemini generated settings file via `GEMINI_CLI_SYSTEM_SETTINGS_PATH`; hermes has no known per-invocation override (documented gap: relies on env plus the proxy's `--dispatch-child` fail-closed default). **Grant expiry** = `--grant-window` minutes for the human to sign (default 60) + run timeout + kill grace, capped below 12h. All hermes rows (read and write) are refused without `--allow-hermes-write`. Results: `memory/dispatch/<runId>/<row>.md` + `summary.json`. Read-only flags by default (codex `-s read-only`, gemini `--approval-mode plan`, claude `--permission-mode plan`; hermes has no verified read-only flag). `antigravity-cli` errors: adapter pending verification.

#### `dispatch-serial.ts`
**Purpose**: Serial multi-agent dispatch. Chains agents sequentially, passing each
agent's output as input to the next.
**Usage**: `bun scripts/dispatch-serial.ts --agents agent1,agent2 --prompt "task"`

#### `retry-handler.ts`
**Purpose**: Wraps any dispatch call with retry logic (configurable attempts, backoff).
**Usage**: `import { withRetry } from './retry-handler.ts'` (library module)

---

### Platform Parity Scripts (Bun / TypeScript)

#### `test-platform-parity.ts`
**Purpose**: Validates platform parity between L0 workspace files and their L1/L2 counterparts per ADR-0033.
Compares CLAUDE.md, GEMINI.md, and agents/pm.md across workspace root, templates/common/, and all L2 variants.
**Usage**: `bun scripts/test-platform-parity.ts [--verbose]`
**Runs automatically**: As part of audit.ts (non-lifecycle-only mode)
**Exit codes**: 0 (pass), 1 (errors), 2 (warnings)
**See also**: `docs/platform-parity-rules.md` for detailed parity rules

#### `validate-pm-extends.ts`
**Purpose**: Validates pm.md extends chains for correctness and compliance per ADR-0033.
Checks 6 validation rules: syntax, circular references, depth limits, file existence, override validity, and platform parity.
**Usage**: `bun scripts/validate-pm-extends.ts [options] [files...]`
**Options**:
  - `--fix` - Auto-fix simple issues (optional)
  - `--verbose` - Detailed output
  - `--json` - JSON output format
  - `--max-depth N` - Set custom max depth (default: 3)
**Exit codes**: 0 (all valid), 1 (errors found)
**Examples**:
  - `bun scripts/validate-pm-extends.ts` (validate all pm.md files)
  - `bun scripts/validate-pm-extends.ts agents/pm.md` (validate specific file)
  - `bun scripts/validate-pm-extends.ts --json` (CI/CD friendly output)

---

### Propagation Scripts (Bun / TypeScript)

#### `propagate-to-templates.ts`
**Purpose**: Publishes L0 workspace scripts and governance docs to L1 (`templates/common/`) and propagates L1 changes to L2 variant templates. This is the consolidated propagation tool invoked via `bun run propagate:apply`.
**Usage**: `bun scripts/propagate-to-templates.ts [flags]`
**Layer**: L0 (workspace infrastructure only — not copied to templates/common/, templates/co-*/, or L3 projects)
**Aliases**: `bun run propagate:apply` (--apply), `bun run propagate:dry-run` (--dry-run)

**Flag → Layer/Phase Mapping**:

| Flag | Layer Operation | Phase Context |
|------|----------------|---------------|
| `--apply` | L0 → L1(common) sync | Phase A: install scripts into common template |
| `--dry-run` | Print planned output (agent/skill counts, files would-write) without writing |
| `--governance-l1` | L0 governance → L1(common) | Phase A: deploy CLAUDE.md/GEMINI.md/AGENTS.md to L1 |
| `--docs` | L1(common) → L1(variants) COMMON marker injection | Phase B: prepare variant-specific governance docs |
| `--prune` | L1(common) cleanup | Maintenance: remove L0-only orphan files from L1 |
| `--check-drift` | L1 vs L2 drift report | Any phase: verify L2 variants not diverged from L1 |
| `--include-disabled` | Opt-in override | Include domains marked `disabled: true` (e.g. `docs`) in the dry-run report only — combining with `--apply` is a hard error (exit 1), not a silent write |

**Typical workflow**:
```bash
bun scripts/propagate-to-templates.ts --dry-run          # preview L0→L1 changes
bun scripts/propagate-to-templates.ts --apply            # publish scripts L0→L1
bun scripts/propagate-to-templates.ts --governance-l1    # publish governance docs L0→L1
bun scripts/propagate-to-templates.ts --docs             # inject COMMON markers into variants (Phase B)
bun scripts/propagate-to-templates.ts --prune            # remove orphan files from L1
bun scripts/propagate-to-templates.ts --check-drift      # report L1 vs L2 drift
bun scripts/propagate-to-templates.ts --domain docs --include-disabled --dry-run  # inspect a disabled domain
```

**Disabled domains**: a domain entry may carry `"disabled": true` in `propagation-map.json` to declare it *intentionally* inactive (as opposed to silently never having worked — see the `docs` domain's `note` field for the concrete incident this guards against). Default runs skip it and print why; `--include-disabled` is a read/inspect escape hatch, not a way to reactivate it — flip the flag in `propagation-map.json` itself once the underlying policy question is resolved.

### L3 Variant Tooling (Bun / TypeScript)

#### `generate-l3-readme.ts`
**Purpose**: Regenerates `README.md`/`README_ko.md` for a Phase A L3 project (`Projects/<name>/`) from the workspace README Standard template (`templates/common/docs/README.template.md`), reading the live agent roster and skills via `scanL3Project()`. This is the Phase A self-service complement to `l3-to-variant-pipeline.ts`'s Phase B README generation — both call the same rendering engine (`helpers/generate-variant.ts`'s `generateReadme`/`generateReadmeKo`), so Phase A and Phase B READMEs can never drift structurally. Phase A is self-service only (no CI gate, consistent with the L3 Design Gate exemption); Phase B's `templates/co-*/` README standard stays hard-enforced by `WS-08` in `validate-templates.ts`. `create-l3-scaffold.ts` also calls this renderer directly at scaffold time, so even a same-day scaffold ships the real 7-section structure instead of a stub.
**Usage**: `bun scripts/generate-l3-readme.ts [--l3-path <path>] [--dry-run] [--locale en|ko|both]`
**Layer**: L0 (workspace infrastructure — not copied to templates/common/ or L3 projects)

**Flags**:

| Flag | Behavior |
|------|----------|
| `--l3-path <path>` | Target L3 project (defaults to `process.cwd()` — works bare from inside the project) |
| `--dry-run` | Print planned output (agent/skill counts, files would-write) without writing |
| `--locale en\|ko\|both` | Which README(s) to regenerate (default: `both`) |

**Typical workflow**:
```bash
bun scripts/generate-l3-readme.ts --l3-path Projects/co-journalist --dry-run  # preview
bun scripts/generate-l3-readme.ts --l3-path Projects/co-journalist            # write both
cd Projects/co-journalist && bun scripts/generate-l3-readme.ts                # bare form (cwd)
```

#### `harness-metrics.ts`
**Purpose**: Read-only harness KPI report (first-pass success, defect escape proxy, traceability, human intervention proxy, cost n/a, unsafe action rate) from `memory/audit/sap-actions-*.jsonl`, `memory/audit/sap-evidence.json` and git history; missing inputs report "no data". Reference-only counters are labelled non-KPI. Design: `docs/designs/2026-10-10-sap-write-safety-gate-design.md` section 8.
**Usage**: `bun scripts/harness-metrics.ts [--json] [--root <dir>] [--month YYYY-MM] [--minutes-per-event N] [--out <path>]` (alias: `bun run metrics`)
**Layer**: L3

---

## Version Bump Policy

When modifying a script:
1. Increment `version` in the Registry row (semver: patch for bugfix, minor for feature)
2. Update the Guide section if the interface or behavior changes
3. If the change is breaking, set `status: deprecated` on the old version entry and
   add a new row for the replacement

---

*SCRIPTS.md maintained by: workspace maintainer (L0 SSOT)*
*Last updated: 2026-08-24 — Version bump for md-to-ooxml v1.2.0 (PR15: .pptx presentation writer per backlog §8 co-work row 4 — new `compileToPresentationML()` completes the Office trio by emitting the full OOXML presentation package in the same single-file form as the docx/xlsx writers (Flat OPC `pkg:package` embedding `[Content_Types].xml`, `_rels/.rels`, `ppt/presentation.xml` + rels, slideMaster1 + rels, slideLayout1 + rels, theme1, and per-slide `slideN.xml` + rels); markdown mapping: each `# ` H1 starts a slide (heading text → title placeholder), list items → bullets (indent depth → `lvl`), `##`/`###` → bold lead-ins, paragraphs/tables/code blocks → plain-text body lines; `--type pptx`, `.pptx` extension inference, `--check` parity, plus unsupported-type guard; new `tests/md-to-ooxml-pptx.test.ts`); previous: 2026-08-24 — Version bump for verify-readme-sync v1.4.0 (PR10: user-guide translated_from_hash gate promoted WARN → FAIL per ADR-0055 playbook after soak — runUserGuideHashAudit() returns the failure count and increments totalErrors; missing/stale hashes now exit 1; soak evidence: zero warnings from PR #646 seeding through #647; tests assert FAIL behavior); previous: 2026-08-24 — Version bump for verify-readme-sync v1.3.0 (PR8: user-guide translated_from_hash WARN-stage audit per ADR-0055 playbook — detects missing/stale hashes in KO guides; --update-hashes now also seeds translated_from_hash in user-guide_ko.md frontmatter; preserves CRLF/LF line endings and UTF-8-no-BOM; WARN does not affect exit code); previous: 2026-08-24 — Version bumps for validate-templates v1.13.0 (country-profile lifecycle enforcement per docs/country-profiles.md "Profile Freshness & Ownership": profile frontmatter `status` must be one of active/draft/stale — hard FAIL on anything else; auto-stale WARN when an `active` profile's `last_verified` passes the 12-month line, recommending `status: stale`; new cross-variant Check B-05 WARN when the same `<CC>.md` carries divergent `last_verified` dates across variants; renumbered the duplicate per-variant skill-lifecycle check ID B-05 → B-09), validate-md-language v1.6.1 (L0+L1: removed the hardcoded 15-locale fallback — the locale list now comes solely from docs/workspace-schema.json `i18n.locale_codes`, degrading to ko-only with a warning when the schema is absent), and create-l3-scaffold v1.12.1 (writes `.claude/template-version.txt` at scaffold time — variant/version/platform/country/created, mirroring new-project.ts §5.6 — so L3 drafts carry country provenance from day one); previous: 2026-08-24 — Version bumps for upgrade-project v1.10.1 (country-profile awareness on the upgrade path: registry-driven prune of country-scoped skills after all skill-copy passes with an isLocallyModified conflict guard for legacy forks + dry-run parity; preserves `country=` in .claude/template-version.txt instead of erasing it) and l3-to-variant-pipeline v1.12.1 (new Phase 2.5: country-scoped skill exclusion — drops country_scoped_assets.skills entries from keepInVariant and the variant.json skill manifest so a --country KR draft cannot fork k-* skills into templates/<variant>/skills/); previous: 2026-08-23 — Version bump for validate-templates v1.10.0 (new Checks WS-11: bilingual user-guide pair per variant — hard FAIL, not common-satisfiable; WS-12: variant index coverage across the 6 README index files — EN/KO FAIL, es/ja WARN); previous: 2026-08-15 — Renamed the 4 scripts whose `l2`-prefixed names/flags predated the L3 layer terminology: `create-l2-scaffold.ts`→`create-l3-scaffold.ts` (v1.9.2), `generate-l2-readme.ts`→`generate-l3-readme.ts` (v1.0.3, `--l2-path`→`--l3-path`), `l2-to-variant-pipeline.ts`→`l3-to-variant-pipeline.ts` (v1.10.5, `executeL2ToVariantPipeline()`→`executeL3ToVariantPipeline()`, `PipelineConfig.l2ProjectPath`→`l3ProjectPath`), `test-l2-promotion.ts`→`test-l3-to-variant-promotion.ts` (v1.0.2); also renamed the `simulate-l2-promotion` skill to `simulate-l3-to-variant-promotion`. Historical ADRs, dated design docs, and memory archives were left unchanged (they document what was true at the time); previous: Version bumps for generate-l2-readme (new v1.0.0: self-service Phase A README regeneration sharing the generate-variant.ts renderer), create-l2-scaffold v1.9.0 (render README.md/README_ko.md from the standard template instead of hardcoded heredocs; _ORIGIN.md checklist + printSummary now point at generate-l2-readme.ts), generate-variant v1.10.0 (export generateReadme/generateReadmeKo/buildReadmeSubstitutions; relocate extractAgentRoster/extractSkills/normalizeRelPath here from l2-to-variant-pipeline.ts), l2-to-variant-pipeline v1.10.2 (import the three relocated functions from generate-variant.ts instead of defining them locally); previous: Version bumps for validate-templates v1.5.17 (new Check WS-08: README standard conformance, policy-driven WARN via variantValidationPolicy.warningOnly), generate-variant v1.9.0 (render README.md/README_ko.md from templates/common/docs/README.template.md via applyTemplate; readmeNarrative? override; deleted Generated/MVP footer), template-utils v1.1.0 (extracted generic applyTemplate(); applyContextTemplate delegates to it), readme-lifecycle-audit v1.0.3 (ownership comment: WS-08 is sole templates/ README standard enforcer); previous: Version bumps for validate-templates v1.5.16 (new Check WS-07: variants must not carry local docs/context.md), generate-variant v1.8.1 (fix Windows path-separator so SKIP_IN_COPY actually excludes docs/context.md during promotion), new-project v1.5.3 (defense-in-depth: variant overlay skips docs/context.md); previous: Version bump for l2-to-variant-pipeline v1.10.1 (Issue Set A fixes: consolidated SKIP_AGENT_FILES, fixed missingOptionalSections JSON field, removed process.exit(1) from executeL2ToVariantPipeline, registry-driven canonicalExtensionSource for lecture type, deleted dead VariantPlugin.goldenReference()); previous: Version bumps for l2-to-variant-pipeline v1.10.0, generate-variant v1.8.0, pm-md-parser v1.1.0, create-l2-scaffold v1.8.0, reconcile-with-l0-l1 v1.2.2, golden-reference-loader v1.1.0, capability-registry v1.0.2, consulting-plugin v1.1.0, agent-verify v1.0.2 (feature + bugfix changes: scan L1-match classification, lean variant templates, ADR-0048 pm.md).*
