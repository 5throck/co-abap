---
translated_from_hash: 92b448344077d0e0f9a442a6ab28f255e315b8c5bf5c124b75efb229840f0916
lang: ko
lang_reason: source-material
---
# SAP ABAP를 위한 Harness Engineering

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-green)](https://modelcontextprotocol.io)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Ready-blue)](https://claude.com/claude-code)

## 프로젝트 미션

이 프로젝트는 Harness Engineering의 **핵심 참조 구현체(Reference Implementation)**입니다. 강력한 **Harness Engineering** 프레임워크를 구축하여 SAP ABAP 개발 방식을 혁신하는 것을 목표로 합니다. AI 에이전트를 활용해 비즈니스 요구사항 분석부터 시스템 배포까지 전체 개발 라이프사이클을 자동화, 표준화, 최적화합니다.

## Harness Engineering 개념

**Harness Engineering**은 전문화된 AI 에이전트들이 엄격하게 구조화된 "하네스(환경)" 내에서 협업하는 방법론입니다. 이 접근 방식은 AI 기반 개발이 예측 가능하고, 전문적이며, 고도로 효율적으로 이루어지도록 보장합니다.

주요 원칙:
- **문서 우선 접근법**: 모든 아키텍처 결정, 워크플로우, 비즈니스 규칙은 코드 작성 전에 문서화됩니다.
- **역할 기반 협업**: PM, 분석가, 개발자, 아키텍트 등 전문 에이전트에게 작업이 위임되며, 인간 소프트웨어 엔지니어링 팀처럼 통합 거버넌스 모델 하에 운영됩니다.
- **저장소를 두뇌로**: ABAP 소스 코드는 SAP 시스템 내에 직접 존재하지만, 이 저장소는 AI 에이전트가 SAP 환경을 관리하는 데 사용하는 **지능, 로직, 아키텍처 프레임워크**(하네스)를 추적합니다.

## 🎥 영상 워크스루

[![SAP ABAP Vibe Coding via Harness Engineering — 영상 워크스루](https://i.ytimg.com/vi/3p8HRN-YhiQ/hqdefault.jpg)](https://www.youtube.com/watch?v=3p8HRN-YhiQ)

[SungHyuk Park](https://www.youtube.com/@SungHyukPark1997)이 소개하는 **SAP ABAP Vibe Coding via Harness Engineering** 영상 워크스루입니다.

## 새 소식 (2026-11)

- **템플릿 플랫폼 업그레이드 물결**: v0.27.0 → 0.30.0 → 0.31.0 → 0.32.2 순으로 반영됐습니다(최신: 2026-11-28 야간 동기화, 핵심 스크립트와 공용 스킬 미러).
- **CI 안정화**: 변형 해시 판독이 체크아웃 자체의 `variant.json`에서 이뤄져 단독 체크아웃 PR 감사가 고쳐졌습니다.
- **묻어버려져 사라졌던 공용 스킬 문서 6건 복원**(업그레이드 물결 tombstone 게이트 해소, #251).
- **`.mcp.json` graft 항목 정리**: `abap` / `abap-docs` / `sap-docs` / `trail`은 동등성 게이트 아래 그대로 남았습니다.
- **`/meeting` 명령 잔여 스텁 제거**(명령은 2026-09-26 은퇴).

---

## 🚀 빠른 시작

1. **[선행 조건 설치](docs/platform-setup/setup-guide.md)** - MCP 서버, SAP ADT 접근, abapGit
2. **vsp 설치와 `.env` 설정** - `bun scripts/co-abap/install-vsp.ts` 실행 후 `.env.sample`을 `.env`로 복사하고 `chmod 600 .env`
3. **SAP 안전 정책 봉인(사람이, 한 번만)** - 본인 터미널에서 `bun scripts/sap-integrity.ts init`을 실행합니다. 확인 문구가 나오면 사용자 이름이 아니라 낱말 `sign`을 그대로 입력하고 Enter를 누릅니다. `init` 한 번으로 승인 키 만들기와 첫 서명이 함께 끝나며, `bun scripts/sap-integrity.ts verify`로 확인할 수 있습니다. 서명 전에는 SAP 접근이 읽기 전용(R0)입니다. 그 뒤 정책, 집행 스크립트, `package.json`, `bunfig.toml`이 바뀐 것을 검토했다면(예: 그런 PR을 받은 뒤) `bun scripts/sap-integrity.ts sign`을 실행하고 같은 방법으로 확인합니다.
4. **[AGENTS.md](AGENTS.md) 탐색** - 에이전트 역할 및 워크플로우 이해
5. **`/triage` 실행** - 자동 에이전트 디스패치로 첫 번째 태스크 시작

---

## 시스템 아키텍처 및 운영 원칙

이 시스템은 현대적인 AI 인터페이스와 SAP 환경 사이의 브리지 역할을 합니다:

1. **에이전트 계층**: AI 에이전트([지원 플랫폼](#지원-플랫폼) 참조)가 사전 정의된 Harness 역할에 따라 작업을 조율하는 "두뇌" 역할을 합니다.
2. **프로토콜 계층**: MCP(Model Context Protocol)와 같은 표준화된 프로토콜을 사용하여 SAP ADT(ABAP Development Tools) 기능을 에이전트에게 안전하게 노출합니다.
3. **SAP 계층**: REST API와 WebSocket을 통해 SAP 시스템과 직접 상호작용하며, 디버깅, 쿼리 실행, 객체 관리 등 상태 기반 작업을 수행합니다.

## 지원 플랫폼

여덟 가지 환경을 지원합니다. 모두 `abap` MCP 서버를 같은 집행 지점인 `bun scripts/sap-mcp-proxy.ts`로 연결하며, `./vsp`를 직접 부르지 않습니다.

| 플랫폼 | `abap` MCP 설정 |
|--------|-----------------|
| Claude Code CLI / 데스크톱 앱 | `.mcp.json` |
| Codex CLI / IDE | `.codex/config.toml` |
| Gemini CLI | `.gemini/settings.json` |
| Antigravity IDE / CLI | `.agents/mcp.json` ([설정](docs/platform-setup/antigravity.md), CLI는 실기기 확인 대기 중) |
| Hermes Agent | `~/.hermes/config.yaml` (사용자 수준, 견본 `config/platforms/hermes-mcp.example.yaml`, [설정](docs/platform-setup/hermes.md)) |

슬래시 명령은 `.claude/commands/*.md` 한 곳에서 관리하며(모듈별 `/sap-sd` … `/sap-le` 진입점을 포함해 19개), `bun scripts/render-commands.ts`로 플랫폼별 사본을 다시 만듭니다. 연결과 동등성은 `bun scripts/validate-abap-platform-parity.ts`로 확인합니다. 전체 표: [docs/tooling-matrix.md](docs/tooling-matrix.md).

## SAP 안전과 승인

- 프록시는 SAP 호출마다 허용, 확인 요청, 거부를 가르고 해시로 이어진 감사 기록과 QA 증거를 남깁니다. 트랜스포트 릴리스에는 통과한 QA 증거가 필요합니다.
- 승인이 필요하면 에이전트는 `APPROVAL_REQUIRED id=<id>`를 받고 멈춥니다. **사람이** 자기 터미널에서 `bun scripts/sap-approve.ts <id>`를 실행해 id의 앞 6글자를 입력합니다. 승인은 한 번만 쓸 수 있고, 해당 호출과 클라이언트에 묶이며, 15분 뒤 만료됩니다. 저장 위치는 저장소 밖 `~/.config/co-abap`입니다. 에이전트는 절대 승인하면 안 됩니다.
- 각 플랫폼은 `config/platforms/protected-paths.json`에 적힌 보호 경로와 명령에 대한 셸 접근도 막습니다. 같은 OS 사용자로 도는 셸은 남은 위험이며, 일부 플랫폼은 실기기 확인이 아직 남아 있습니다. [SECURITY.md](SECURITY.md#agent-shell-hardening-all-platforms)를 보세요.

## 병렬 디스패치

세션 안에서는 기본 제공 서브에이전트 기능을 씁니다. 실제 CLI 프로세스로 나누어 실행하려면 다음을 사용합니다.

```bash
bun scripts/dispatch-parallel.ts --platform <claude|codex|gemini|antigravity-cli|hermes> --plan <plan-file> [--dry-run]
```

계획 행마다 `mode: read` 또는 `mode: write`를 지정합니다. 쓰기 행은 `sapScope {packages, objects, actions, maxClass}`를 선언하며 git 작업 트리에서 실행됩니다. 디스패처는 권한 요청을 기록하고 멈추며, 사람이 `bun scripts/sap-approve.ts --grant <runId>`를 실행한 뒤 `--run-id <runId>`로 다시 실행합니다(또는 `--wait-grant <분>`으로 시작). 그 밖의 옵션: `--max-parallel`, `--timeout`, `--kill-grace`, `--grant-window`, `--out-dir`. Hermes 행은 `--allow-hermes-write`를 주지 않으면 거부됩니다. [docs/dispatch-parallel.md](docs/dispatch-parallel.md) 참조.

## 데이터 접근 규칙

S/4HANA의 새 데이터 읽기는 CDS 우선입니다(공개 표준 CDS, 맞춤 CDS, Open SQL, AMDP 순). 규칙 DA-1~DA-8은 [docs/co-abap.context.md](docs/co-abap.context.md)에 있습니다.

## 에이전트 프레임워크 (AGENTS.md)

AI 에이전트는 **PM 주도 거버넌스** 모델 하에 두 가지 전략 그룹으로 운영됩니다:

- **🏢 비즈니스 그룹**: PM과 모듈 분석가(SD, MM, FI, CO, PP, LE)로 구성되며, 비즈니스 요구사항을 기술 요구사항으로 전환합니다.
- **🛠️ 기술 그룹**: 아키텍트, 개발자, DBA, QA, 전문가(Fiori, Forms, GUI, 인터페이스)로 구성되며, 솔루션을 구현하고 검증합니다.

### 에이전트 역할

| 에이전트 | 그룹 | 단계 | 병렬 실행 |
|---------|------|------|:---------:|
| pm | 비즈니스 | 1 | 직렬 |
| sd/mm/fi/co/pp/le-analyst | 비즈니스 | 1 | 병렬 |
| sap-investigator | 기술 | 1 | 병렬 |
| read-only-analyst | 기술 | 1 | 병렬 |
| schema-inspector | 기술 | 1 | 병렬 |
| architect | 기술 | 2 | 직렬 |
| dba | 기술 | 2 | 병렬 |
| interface-expert | 기술 | 2 | 병렬 |
| code-writer | 기술 | 2 | 직렬 |
| fiori-developer | 기술 | 2 | 디자인 병렬 / 쓰기 직렬 |
| form-expert | 기술 | 2 | 디자인 병렬 / 쓰기 직렬 |
| gui-scripter | 기술 | 2 | 직렬 |
| test-runner | 기술 | 3 | 쓰기 후 직렬 |
| devops-admin | 기술 | 4 | 직렬 |
| security-monitor | 기술 | 0, 5 | 직렬 |
| i18n-specialist | 지원 | — | 직렬 |

역할, 트리거 키워드, 핸드오프 프로토콜에 대한 자세한 내용은 [AGENTS.md](AGENTS.md)를 참조하세요.

## 역량 (스킬)

스킬 50개가 설치되어 있습니다. 한 줄 설명이 붙은 자동 생성 색인은 [skills/SKILLS.md](skills/SKILLS.md)에 있습니다. 주요 묶음:

| 묶음 | 스킬 | 용도 |
| :--- | :--- | :--- |
| SAP 모듈 분석 | `sap-sd`, `sap-mm`, `sap-fi`, `sap-co`, `sap-pp`, `sap-le` | 여섯 모듈 분석가와 `/sap-*` 명령을 떠받치는 모듈별 프로세스 지식. |
| ABAP 핵심 흐름 | `abap-dev`, `abap-code-review`, `post-write-chain`, `fiori-rap-dev` | 개발 워크플로우와 QA 체인, 코드 리뷰, 쓰기 후 필수 검증 체인, Fiori/RAP 개발. |
| SAP 운영 | `performance-tuning`, `dump-monitor`, `accessibility-audit` | Trace/SQL 추적 성능 분석, ABAP 덤프 점검, Fiori 접근성 검사. |
| 프로세스와 거버넌스 | `sync`, `project-review`, `ci-triage`, `gateguard`, `security-scan`, `decision-record`, `evidence-ledger`, `meeting-facilitation`, `team-builder` | 전달 파이프라인, 리뷰, 게이트 분류, 보안 검사, 결정·증거 기록. |
| 문서와 다국어 | `translate`, `i18n-audit`, `i18n-formatting`, `i18n-layout`, `i18n-locale-config`, `documentation-writing`, `api-documentation`, `explain-me` | 한영 병렬 문서, 현지화 감사, 보고서 생성. |

## 핵심 문서

| 파일 | 목적 |
| :--- | :--- |
| **[AGENTS.md](AGENTS.md)** | 역할, 협업 워크플로우, 서브에이전트 디스패치 프로토콜 |
| **[docs/context.md](docs/context.md)** | **공유** 프로젝트 컨텍스트: 빌드 명령어, 코드베이스 맵, 개발 규칙 |
| **[skills/abap-dev/SKILL.md](skills/abap-dev/SKILL.md)** | 전문 AI 스킬(BAPI 탐색기, 메모리 인텔리전스) 및 QA 체인 |
| **[docs/platform-setup/setup-guide.md](docs/platform-setup/setup-guide.md)** | 단계별 환경 설정(MCP, SAP, abapGit) |
| **[docs/user-guide.md](docs/user-guide.md)** | 태스크 단위 가이드 — SAP 업무를 에이전트 팀에 맡기는 방법(한국어: [user-guide_ko.md](docs/user-guide_ko.md)) |
| **[deliverables/index.md](deliverables/index.md)** | 요구사항 추적 매트릭스(RTM) — 모든 요구사항의 Stage 1–5 추적 |
| **[SECURITY.md](SECURITY.md)** | 취약점 신고 절차 및 MCP 기반 SAP 접근 위협 모델 |
| **[docs/tooling-matrix.md](docs/tooling-matrix.md)** | 8개 플랫폼 표: 설정, 디스패치, 훅, 거부 규칙 |
| **[skills/SKILLS.md](skills/SKILLS.md)** | 설치된 스킬 50개의 자동 생성 색인 |
| **[scripts/SCRIPTS.md](scripts/SCRIPTS.md)** + **[scripts/co-abap/SCRIPTS.md](scripts/co-abap/SCRIPTS.md)** | 등록된 스크립트 목록(공용 + 변형 로컬), 버전과 계층 포함 |
| **[memory/MEMORY.md](memory/MEMORY.md)** | 개발 이력 및 아키텍처 결정 인덱스 |

## 운영 워크플로우

이 프로젝트는 표준화된 **6단계 Harness Engineering 워크플로우**를 따릅니다:

1. **트리아지 & 리서치** → 2. **비즈니스 분석** → 3. **거버넌스 승인** → 4. **기술 설계** → 5. **구현 & 검증** → 6. **최종화**

상세한 실행 순서는 [AGENTS.md § 협업 워크플로우](AGENTS.md#agent-coordination-workflow-harness-advanced)를 참조하세요.

### 워크플로우 예시

```bash
# 트리아지로 시작 - 모듈 자동 감지 및 에이전트 디스패치
/triage Fix the SD billing report for customer 1000

# 에이전트 단계별 협업:
# Phase 1: sap-investigator + read-only-analyst + schema-inspector (병렬)
# Phase 2: architect 설계 → code-writer 구현
# Phase 3: test-runner 검증 (구문 검사 → 단위 테스트 → 커버리지 → ATC; 도구 이름은 [vsp Tool Reference](docs/co-abap.context.md#upstream-vsp-reference-build--test) 참조)
# Phase 4: 트랜스포트 릴리즈 + git 동기화
```

새로운 기능 범위는 자동으로 정식 요구사항 추적 매트릭스(RTM) 항목으로 등록됩니다:

```bash
bun scripts/co-abap/new-requirement.ts "새 가격 규칙" --module SD --owner "SD Analyst"
# deliverables/REQ-NNN-slug/를 스캐폴딩합니다(01_srs.md, 05_unit_test_plan.md, 06_release_report.md)
# 그리고 RTM 행을 등록합니다 (Stage 1 / Draft)
```

---

> [!TIP]
> **이 프로젝트가 처음이신가요?** [docs/platform-setup/setup-guide.md](docs/platform-setup/setup-guide.md)에서 시작하세요 — MCP 연결, abapGit, AI 에이전트 설정을 포함한 단계별 환경 구성 가이드입니다.

---

## 스크립팅 (Bun / TypeScript)

모든 프로젝트 스크립트는 **TypeScript(`.ts`)**로 구현되며 **Bun**을 통해 실행됩니다 — 셸 스크립트 페어링이나 크로스 플랫폼 래퍼가 필요하지 않습니다.

자세한 내용은 `scripts/README.md`를 참조하세요.

### 에이전트 오케스트레이션을 위한 사전 요구사항

**Windows:**
```powershell
powershell -c "irm bun.sh/install.ps1"
```

**macOS / Linux:**
```bash
curl -fsSL https://bun.sh/install | bash
```

### 사용법

```bash
# 프로젝트 스크립트 (Bun 필요)
bun scripts/dev-sync.ts "feat: description"
bun scripts/audit.ts
bun scripts/dispatch.ts parallel
bun scripts/verify-skills.ts
bun run typecheck   # scripts/ 전체에 대한 tsc --noEmit
bun run test        # bun test scripts/
```

---

## 테스트와 CI

CI는 `.github/workflows/ci.yml`에서 실행됩니다(자동 병합·브랜치 정리 워크플로가 PR 마무리를 담당). CI는 Bun `1.4.x` 마이너 라인에 고정됩니다. 전체 게이트 표(로컬 명령과 CI 잡, `Unit Tests (os)` 매트릭스 레그 포함)는 아래 [품질 게이트](#품질-게이트)에 있습니다. 주요 진입점:

- `bun scripts/test-runner.ts all` — 전체 스크립트 테스트 스위트 (CI `Unit Tests` 잡과 windows/macos OS 레그가 호출하는 러너)
- `bun run typecheck` — `scripts/` 전체에 대한 `tsc --noEmit`
- `bun scripts/ci-triage.ts` — CI 레그 실패 시 triage 도우미
- SAP 측 검증은 [Post-Write Mandatory Chain](skills/post-write-chain/SKILL.md)을 따릅니다: 구문 검사 → 단위 테스트 → 커버리지(신규 객체 ≥70%) → ATC(Priority-1 제로)

## 문서 지도

| 영역 | 위치 |
| :--- | :--- |
| 프로젝트 컨텍스트·규칙 | [docs/context.md](docs/context.md) (공용) · [docs/co-abap.context.md](docs/co-abap.context.md) (변형 전용) |
| 작업 단위 사용법 | [docs/user-guide.md](docs/user-guide.md) ([한국어](docs/user-guide_ko.md)) |
| 환경 설정 | [docs/platform-setup/setup-guide.md](docs/platform-setup/setup-guide.md) (MCP, SAP, abapGit) · [docs/mcp_usage.md](docs/mcp_usage.md) |
| ABAP 실무 | [docs/clean-abap-checklist.md](docs/clean-abap-checklist.md) · [docs/transport-release-checklist.md](docs/transport-release-checklist.md) · [docs/sap-globalization-checklist.md](docs/sap-globalization-checklist.md) |
| 워크플로·디스패치 | [docs/phase-definitions.md](docs/phase-definitions.md) · [docs/dispatch-parallel.md](docs/dispatch-parallel.md) / [docs/dispatch-serial.md](docs/dispatch-serial.md) · [docs/handoff-spec.md](docs/handoff-spec.md) ([한국어](docs/handoff-spec_ko.md)) |
| 거버넌스·기록 | [docs/adr/](docs/adr/) · [docs/decisions/](docs/decisions/) · [docs/governance/](docs/governance/) · [docs/lifecycle/](docs/lifecycle/) · [docs/security.md](docs/security.md) |
| 국가·표준 | [docs/countries/](docs/countries/) + [docs/country-profiles.md](docs/country-profiles.md) · [docs/standards/](docs/standards/) |
| 레지스트리·프로젝션 | [skills/SKILLS.md](skills/SKILLS.md) · [scripts/SCRIPTS.md](scripts/SCRIPTS.md) + [scripts/co-abap/SCRIPTS.md](scripts/co-abap/SCRIPTS.md) · [docs/VERSION_MANIFEST.md](docs/VERSION_MANIFEST.md) · [docs/skill-graph.md](docs/skill-graph.md) |

---

## 품질 게이트

결정적 로컬 종료 기준선은 다음과 같이 실행합니다:

```bash
bun run typecheck
bun scripts/test-runner.ts all
bun scripts/audit.ts
bun scripts/validate-docs-links.ts --all
bun scripts/validate-abap-platform-parity.ts
gitleaks git --no-banner
git diff --check
```

| 게이트 | 로컬 명령 | CI 작업 |
| :--- | :--- | :--- |
| 타입 검사 | `bun run typecheck` | `Typecheck`(문서 링크·ABAP 동등성 검증도 함께 실행) |
| 스크립트 테스트 | `bun scripts/test-runner.ts all` | `Unit Tests` + `Unit Tests (os)` 매트릭스(windows/macos 구간) |
| 문서 감사 | `bun scripts/audit.ts` | `Documentation Audit` 작업 |
| 링크 검증 | `bun scripts/validate-docs-links.ts --all` | `Typecheck` 작업 단계 |
| ABAP 플랫폼 동등성 | `bun scripts/validate-abap-platform-parity.ts` | `Typecheck` 작업 단계 |
| 의존성 감사 | `bun scripts/dependency-audit.ts` | `Dependency Audit` 작업 |
| 시크릿 스캔 | `gitleaks git --no-banner` | `Secret Scan` 작업(다이제스트 고정 gitleaks 이미지) |

CI는 Bun `1.4.x` 마이너 라인에 고정되어 있습니다. 이 표는 구성된 게이트를 설명하며
GitHub Actions 실행이 이미 관찰되었음을 주장하지 않습니다.

SAP 측에서는 모든 소스 쓰기(`SAP(action=edit)`/`SAP(action=create)`) 이후 [Post-Write Mandatory
Chain](skills/post-write-chain/SKILL.md)을 통해 동일한 규율이 적용됩니다:
구문 검사(`SAP(action=analyze, type=syntax_check)`) → 단위 테스트(`SAP(action=test)`) → 커버리지(`with_coverage=true`, 신규 객체 70% 이상) →
ATC(`SAP(action=test, type=atc)`, Priority-1 발견 0건).

---

## 커뮤니티

- 🐛 [이슈 신고](https://github.com/5throck/co-abap/issues)
- 💡 [기능 요청](https://github.com/5throck/co-abap/discussions)

---

## 관련 문서

- [플러그인 배포판](https://github.com/5throck/co-abap_plugin) - 즉시 사용 가능한 Claude Code 플러그인
- [에이전트 역할](AGENTS.md) - 전체 에이전트 카탈로그 및 워크플로우
- [설치 가이드](docs/platform-setup/setup-guide.md) - 환경 설정
- [변경 로그](CHANGELOG.md) - 버전 기록

---

## 라이선스

이 프로젝트는 **GNU Affero General Public License v3.0 (AGPL v3)** 라이선스를 적용합니다.
자세한 내용은 [LICENSE](LICENSE)를 참조하세요.

---

*Harness Engineering 팀이 유지 관리 | 최근 업데이트: 2026-12-06*

<!-- COMMON-DISCLAIMER:START sha256=f8cbf02cb27e -->
### 책임과 면책 안내

여기에서 사용하는 워크스페이스 템플릿은 도구입니다. 결과물은 의사 결정을 돕는 자료이며, 전문 자문이 아닙니다.

다음 사항의 책임은 템플릿을 도입한 개인이나 회사에 있습니다.

- 템플릿과 결과물을 사용하는 방식
- 데이터의 수집, 보관, 처리, 공유
- 적용되는 법령과 규정의 준수
- 활동에 필요한 인허가
- 결과물을 참고했는지와 관계없이 내리는 모든 결정

보증과 책임 조건은 LICENSE 파일에 있습니다.
<!-- COMMON-DISCLAIMER:END -->
