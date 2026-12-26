---
content_hash: 92b448344077d0e0f9a442a6ab28f255e315b8c5bf5c124b75efb229840f0916
---
# Harness Engineering for SAP ABAP

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-green)](https://modelcontextprotocol.io)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Ready-blue)](https://claude.com/claude-code)

## Project Mission

This project is the core **Reference Implementation** of Harness Engineering. It aims to revolutionize SAP ABAP development by establishing a robust **Harness Engineering** framework. It leverages AI agents to automate, standardize, and optimize the entire development lifecycle - from business requirements analysis to system deployment.

## Harness Engineering Concept

**Harness Engineering** is a methodology where specialized AI agents collaborate within a strictly structured "harness" (environment). This approach ensures that AI-driven development is predictable, professional, and highly efficient.

Key principles of Harness Engineering include:
- **Document-First Approach**: All architectural decisions, workflows, and business rules are documented before any code is written.
- **Role-Based Collaboration**: Tasks are delegated to specialized agents (PM, Analysts, Developers, Architects) operating under a unified governance model, much like a human software engineering team.
- **Repository as a Brain**: While ABAP source code resides directly within the SAP system, this repository tracks the **intelligence, logic, and architectural framework** (the Harness) used by AI agents to manage the SAP environment.

## 🎥 Video Walkthrough

[![SAP ABAP Vibe Coding via Harness Engineering — video walkthrough](https://i.ytimg.com/vi/3p8HRN-YhiQ/hqdefault.jpg)](https://www.youtube.com/watch?v=3p8HRN-YhiQ)

A walkthrough by [SungHyuk Park](https://www.youtube.com/@SungHyukPark1997): **SAP ABAP Vibe Coding via Harness Engineering**.

## What's New (2026-11)

- **Template platform upgrades landed in-wave**: v0.27.0 → 0.30.0 → 0.31.0 → 0.32.2 (latest: 2026-11-28 nightly sync of core scripts and common skill mirrors).
- **CI stability**: variant-hash resolution now derives from the checkout's own `variant.json`, fixing standalone-checkout PR audits.
- **6 phantom-deleted common skill docs restored** (upgrade-wave tombstone gate resolution, #251).
- **`.mcp.json` graft entry retired**; `abap` / `abap-docs` / `sap-docs` / `trail` preserved under the parity gate.
- **Stale `/meeting` command stubs removed** (command retired 2026-09-26).

---

## 🚀 Quick Start

1. **[Install prerequisites](docs/platform-setup/setup-guide.md)** - MCP server, SAP ADT access, abapGit
2. **Install vsp and configure `.env`** - `bun scripts/co-abap/install-vsp.ts`, then copy `.env.sample` to `.env` and `chmod 600 .env`
3. **Seal the SAP safety policy (human, once)** - run `bun scripts/sap-integrity.ts init` in your own terminal. At the prompt, type the literal word `sign` (not your user name) and press Enter. `init` creates the approval key and signs the manifest in one step; check with `bun scripts/sap-integrity.ts verify`. Until signed, SAP access is read-only (R0). Later, after you review changes to the policy, the enforcement scripts, `package.json` or `bunfig.toml` (for example after pulling such a PR), run `bun scripts/sap-integrity.ts sign` and confirm the same way.
4. **Explore [AGENTS.md](AGENTS.md)** - Understand agent roles and workflows
5. **Run `/triage`** - Start your first task with automatic agent dispatch

---

## System Architecture & Operating Principles

The system operates as a bridge between modern AI interfaces and SAP environments:

1. **Agent Tier**: AI agents (see [Supported Platforms](#supported-platforms)) act as the "brain," orchestrating tasks based on predefined Harness roles.
2. **Protocol Tier**: Standardized protocols (such as Model Context Protocol) are used to safely expose SAP ADT (ABAP Development Tools) capabilities to the agents.
3. **SAP Tier**: Direct interaction with SAP systems via REST APIs and WebSockets for stateful operations like debugging, query execution, and object management.

## Supported Platforms

Eight surfaces are supported. Every one routes the `abap` MCP server through the same enforcement point, `bun scripts/sap-mcp-proxy.ts`, never through `./vsp` directly.

| Platform | `abap` MCP config |
|----------|-------------------|
| Claude Code CLI / Desktop App | `.mcp.json` |
| Codex CLI / IDE | `.codex/config.toml` |
| Gemini CLI | `.gemini/settings.json` |
| Antigravity IDE / CLI | `.agents/mcp.json` ([setup](docs/platform-setup/antigravity.md); CLI pending on-device verification) |
| Hermes Agent | `~/.hermes/config.yaml` (user-level; template `config/platforms/hermes-mcp.example.yaml`, [setup](docs/platform-setup/hermes.md)) |

Slash commands have one source, `.claude/commands/*.md` (19 commands, including per-module `/sap-sd` … `/sap-le` entry points); run `bun scripts/render-commands.ts` to regenerate the per-platform copies. Verify routing and parity with `bun scripts/validate-abap-platform-parity.ts`. Full matrix: [docs/tooling-matrix.md](docs/tooling-matrix.md).

## SAP Safety and Approvals

- The proxy classifies each SAP call as allow, ask or deny, and records a hash-chained audit and QA evidence. Transport release needs passed QA evidence.
- When a call needs approval, the agent receives `APPROVAL_REQUIRED id=<id>` and stops. A **human** runs `bun scripts/sap-approve.ts <id>` in their own terminal and types the first 6 characters of the id. Approvals are single-use, bound to the exact call and client, and expire after 15 minutes. They are stored outside the repo in `~/.config/co-abap`. Agents must never approve.
- Each platform also denies shell access to the protected paths and commands listed in `config/platforms/protected-paths.json`. A shell running as the same OS user remains a residual risk, and on-device verification of some platforms is still pending; see [SECURITY.md](SECURITY.md#agent-shell-hardening-all-platforms).

## Parallel Dispatch

Inside a session, use the native sub-agent mechanism. To fan out real CLI processes instead:

```bash
bun scripts/dispatch-parallel.ts --platform <claude|codex|gemini|antigravity-cli|hermes> --plan <plan-file> [--dry-run]
```

Each plan row sets `mode: read` or `mode: write`. Write rows declare `sapScope {packages, objects, actions, maxClass}` and run in git worktrees. The dispatcher then writes a grant request and stops; a human runs `bun scripts/sap-approve.ts --grant <runId>`, and the dispatcher is re-run with `--run-id <runId>` (or started with `--wait-grant <minutes>`). Other flags: `--max-parallel`, `--timeout`, `--kill-grace`, `--grant-window`, `--out-dir`. Hermes rows are refused unless you pass `--allow-hermes-write`. See [docs/dispatch-parallel.md](docs/dispatch-parallel.md).

## Data Access Rules

New data reads on S/4HANA are CDS-first (released standard CDS, then custom CDS, then Open SQL, then AMDP). The rules DA-1 to DA-8 live in [docs/co-abap.context.md](docs/co-abap.context.md).

## Agent Framework (AGENTS.md)

AI agents operate under a **PM-led Governance** model, categorized into two strategic groups:

- **🏢 Business Group**: PM and Module Analysts (SD, MM, FI, CO, PP, LE) who translate business needs into technical requirements.
- **🛠️ Technical Group**: Architects, Developers, DBA, QA, and specialized experts (Fiori, Forms, GUI, Interfaces) who implement and verify the solution.

### Agent Roles

| Agent | Group | Phase | Parallelizable |
|-------|-------|-------|:--------------:|
| pm | Business | 1 | Serial |
| sd/mm/fi/co/pp/le-analyst | Business | 1 | Parallel |
| sap-investigator | Technical | 1 | Parallel |
| read-only-analyst | Technical | 1 | Parallel |
| schema-inspector | Technical | 1 | Parallel |
| architect | Technical | 2 | Serial |
| dba | Technical | 2 | Parallel |
| interface-expert | Technical | 2 | Parallel |
| code-writer | Technical | 2 | Serial |
| fiori-developer | Technical | 2 | Design parallel / write serial |
| form-expert | Technical | 2 | Design parallel / write serial |
| gui-scripter | Technical | 2 | Serial |
| test-runner | Technical | 3 | Serial after write |
| devops-admin | Technical | 4 | Serial |
| security-monitor | Technical | 0, 5 | Serial |
| i18n-specialist | Support | — | Serial |

For detailed roles, trigger keywords, and handoff protocols, see [AGENTS.md](AGENTS.md).

## Capabilities (Skills)

50 skills are installed; the auto-generated index with one-line descriptions is [skills/SKILLS.md](skills/SKILLS.md). Highlights:

| Group | Skills | Purpose |
| :--- | :--- | :--- |
| SAP module analysts | `sap-sd`, `sap-mm`, `sap-fi`, `sap-co`, `sap-pp`, `sap-le` | Per-module process knowledge backing the six module analysts and `/sap-*` commands. |
| ABAP core workflow | `abap-dev`, `abap-code-review`, `post-write-chain`, `fiori-rap-dev` | Development workflow and QA chains, review, the mandatory post-write verification chain, and Fiori/RAP development. |
| SAP operations | `performance-tuning`, `dump-monitor`, `accessibility-audit` | Trace/SQL-trace performance analysis, ABAP dump health checks, Fiori accessibility testing. |
| Process and governance | `sync`, `project-review`, `ci-triage`, `gateguard`, `security-scan`, `decision-record`, `evidence-ledger`, `meeting-facilitation`, `team-builder` | Delivery pipeline, reviews, gate triage, security scanning, decision and evidence records. |
| Content and i18n | `translate`, `i18n-audit`, `i18n-formatting`, `i18n-layout`, `i18n-locale-config`, `documentation-writing`, `api-documentation`, `explain-me` | Bilingual docs (EN/KO), localization audits, and report generation. |

## Core Documentation

| File | Purpose |
| :--- | :--- |
| **[AGENTS.md](AGENTS.md)** | Roles, collaborative workflow, and subagent dispatch protocols. |
| **[docs/context.md](docs/context.md)** | **Shared** project context: build commands, codebase map, and development rules. |
| **[skills/abap-dev/SKILL.md](skills/abap-dev/SKILL.md)** | Specialized AI skills (BAPI explorer, memory intelligence) and QA chains. |
| **[docs/platform-setup/setup-guide.md](docs/platform-setup/setup-guide.md)** | Step-by-step environment setup (MCP, SAP, abapGit). |
| **[docs/user-guide.md](docs/user-guide.md)** | Task-level guide — how to hand SAP work to the agent team ([한국어](docs/user-guide_ko.md)). |
| **[deliverables/index.md](deliverables/index.md)** | Requirements Traceability Matrix (RTM) — Stage 1–5 tracking for every requirement. |
| **[SECURITY.md](SECURITY.md)** | Vulnerability reporting and the MCP-driven SAP access threat model. |
| **[docs/tooling-matrix.md](docs/tooling-matrix.md)** | 8-platform matrix: configs, dispatch, hooks, deny rules. |
| **[skills/SKILLS.md](skills/SKILLS.md)** | Auto-generated index of all 50 installed skills. |
| **[scripts/SCRIPTS.md](scripts/SCRIPTS.md)** + **[scripts/co-abap/SCRIPTS.md](scripts/co-abap/SCRIPTS.md)** | Registered script fleet (common + variant-local) with versions and layers. |
| **[memory/MEMORY.md](memory/MEMORY.md)** | Index of development history and architectural decisions. |

## Operational Workflow

The project follows a standardized **6-step Harness Engineering workflow**:

1. **Triage & Research** → 2. **Business Analysis** → 3. **Governance Approval** → 4. **Technical Design** → 5. **Implementation & Verification** → 6. **Finalization**

For the detailed execution sequence, see [AGENTS.md § Collaborative Workflow](AGENTS.md#agent-coordination-workflow-harness-advanced).

### Example Workflow

```bash
# Start with triage - automatically detects module and dispatches agents
/triage Fix the SD billing report for customer 1000

# Agents collaborate in phases:
# Phase 1: sap-investigator + read-only-analyst + schema-inspector (parallel)
# Phase 2: architect designs → code-writer implements
# Phase 3: test-runner verifies (syntax check → unit tests → coverage → ATC; tool names per [vsp Tool Reference](docs/co-abap.context.md#upstream-vsp-reference-build--test))
# Phase 4: transport release + git sync
```

New functional scope gets a formal Requirements Traceability Matrix entry automatically:

```bash
bun scripts/co-abap/new-requirement.ts "New Pricing Rule" --module SD --owner "SD Analyst"
# Scaffolds deliverables/REQ-NNN-slug/ (01_srs.md, 05_unit_test_plan.md, 06_release_report.md)
# and registers the RTM row (Stage 1 / Draft)
```

---

> [!TIP]
> **New to this project?** Start with [docs/platform-setup/setup-guide.md](docs/platform-setup/setup-guide.md) - step-by-step environment setup (includes MCP connectivity, abapGit, and AI agent configuration).

---

## Scripting (Bun / TypeScript)

All project scripts are implemented in **TypeScript (`.ts`)** and executed via **Bun** — no shell script pairing or cross-platform wrappers needed.

See `scripts/README.md` for complete documentation.

### Prerequisites for Agent Orchestration

**Windows:**
```powershell
powershell -c "irm bun.sh/install.ps1"
```

**macOS / Linux:**
```bash
curl -fsSL https://bun.sh/install | bash
```

### Usage

```bash
# Project Scripts (Requires Bun)
bun scripts/dev-sync.ts "feat: description"
bun scripts/audit.ts
bun scripts/dispatch.ts parallel
bun scripts/verify-skills.ts
bun run typecheck   # tsc --noEmit over scripts/
bun run test        # bun test scripts/
```

---

## Testing and CI

CI runs from `.github/workflows/ci.yml` (auto-merge and branch-cleanup workflows handle PR close-out); CI pins Bun to the `1.4.x` minor line. The full gate table — local commands and their CI jobs, including the `Unit Tests (os)` matrix legs — lives in [Quality Gates](#quality-gates) below. Entry points:

- `bun scripts/test-runner.ts all` — full script test suite (the same runner the CI `Unit Tests` job and the windows/macos OS legs invoke)
- `bun run typecheck` — `tsc --noEmit` over `scripts/`
- `bun scripts/ci-triage.ts` — triage helper when a CI leg fails
- SAP-side verification follows the [Post-Write Mandatory Chain](skills/post-write-chain/SKILL.md): syntax check → unit tests → coverage (≥70% on new objects) → ATC (zero Priority-1 findings)

## Documentation Map

| Area | Where |
| :--- | :--- |
| Project context & rules | [docs/context.md](docs/context.md) (shared) · [docs/co-abap.context.md](docs/co-abap.context.md) (variant-specific) |
| Task-level usage | [docs/user-guide.md](docs/user-guide.md) ([한국어](docs/user-guide_ko.md)) |
| Environment setup | [docs/platform-setup/setup-guide.md](docs/platform-setup/setup-guide.md) (MCP, SAP, abapGit) · [docs/mcp_usage.md](docs/mcp_usage.md) |
| ABAP practice | [docs/clean-abap-checklist.md](docs/clean-abap-checklist.md) · [docs/transport-release-checklist.md](docs/transport-release-checklist.md) · [docs/sap-globalization-checklist.md](docs/sap-globalization-checklist.md) |
| Workflow & dispatch | [docs/phase-definitions.md](docs/phase-definitions.md) · [docs/dispatch-parallel.md](docs/dispatch-parallel.md) / [docs/dispatch-serial.md](docs/dispatch-serial.md) · [docs/handoff-spec.md](docs/handoff-spec.md) ([한국어](docs/handoff-spec_ko.md)) |
| Governance & records | [docs/adr/](docs/adr/) · [docs/decisions/](docs/decisions/) · [docs/governance/](docs/governance/) · [docs/lifecycle/](docs/lifecycle/) · [docs/security.md](docs/security.md) |
| Countries & standards | [docs/countries/](docs/countries/) + [docs/country-profiles.md](docs/country-profiles.md) · [docs/standards/](docs/standards/) |
| Registries & projections | [skills/SKILLS.md](skills/SKILLS.md) · [scripts/SCRIPTS.md](scripts/SCRIPTS.md) + [scripts/co-abap/SCRIPTS.md](scripts/co-abap/SCRIPTS.md) · [docs/VERSION_MANIFEST.md](docs/VERSION_MANIFEST.md) · [docs/skill-graph.md](docs/skill-graph.md) |

---

## Quality Gates

Run this deterministic local closeout baseline:

```bash
bun run typecheck
bun scripts/test-runner.ts all
bun scripts/audit.ts
bun scripts/validate-docs-links.ts --all
bun scripts/validate-abap-platform-parity.ts
gitleaks git --no-banner
git diff --check
```

| Gate | Local command | CI job |
| :--- | :--- | :--- |
| Typecheck | `bun run typecheck` | `Typecheck` (also runs docs-link and ABAP parity validation) |
| Script tests | `bun scripts/test-runner.ts all` | `Unit Tests` + `Unit Tests (os)` matrix (windows/macos legs) |
| Documentation audit | `bun scripts/audit.ts` | `Documentation Audit` |
| Link validation | `bun scripts/validate-docs-links.ts --all` | `Typecheck` job step |
| ABAP platform parity | `bun scripts/validate-abap-platform-parity.ts` | `Typecheck` job step |
| Dependency audit | `bun scripts/dependency-audit.ts` | `Dependency Audit` |
| Secret scan | `gitleaks git --no-banner` | `Secret Scan` (digest-pinned gitleaks image) |

CI pins Bun to the `1.4.x` minor line. The table describes configured gates and does not
assert that a GitHub Actions run has been observed.

SAP-side, the same discipline applies after every source write (`SAP(action=edit)`/`SAP(action=create)`) via the
[Post-Write Mandatory Chain](skills/post-write-chain/SKILL.md): syntax check (`SAP(action=analyze, type=syntax_check)`) → unit tests (`SAP(action=test)`) →
coverage (`with_coverage=true`, ≥70% on new objects) → ATC (`SAP(action=test, type=atc)`, zero Priority-1 findings).

---

## Community

- 🐛 [Report Issues](https://github.com/5throck/co-abap/issues)
- 💡 [Feature Requests](https://github.com/5throck/co-abap/discussions)

---

## Related Documentation

- [Plugin Distribution](https://github.com/5throck/co-abap_plugin) - Ready-to-use Claude Code plugin
- [Agent Roles](AGENTS.md) - Complete agent catalog and workflows
- [Setup Guide](docs/platform-setup/setup-guide.md) - Environment configuration
- [Changelog](CHANGELOG.md) - Version history

---

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL v3)**.
See [LICENSE](LICENSE) for details.

---

*Maintained by the Harness Engineering Team | Last Updated: 2026-12-27*

<!-- COMMON-DISCLAIMER:START sha256=e6f3ca246d9f -->
### Responsibility and Disclaimer

The workspace template used here is a tool. Its outputs support decisions. They are not professional advice.

The individual or company that adopts the template is responsible for:

- how the template and its outputs are used
- how data is collected, stored, processed and shared
- compliance with applicable laws and regulations
- the permits and licenses that its activities need
- every decision made with or without its outputs

Warranty and liability terms are in the LICENSE file.
<!-- COMMON-DISCLAIMER:END -->
