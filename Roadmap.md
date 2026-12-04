# Project Roadmap

This roadmap tracks the evolution of **Conductor Stack** (`Reneilrp/conductor-stack`), from its shipped foundation (`v1.0.0` and `v1.1.0`) through proposed milestones (`v1.2.0` to `v2.0.0`).

> **Note:** `v1.0.0` and `v1.1.0` reflect verified commits on `main`. Milestones `v1.2.0` through `v2.0.0` are **proposed** roadmap targets derived from current repository gaps (automated testing for bundled Python scripts, CI/CD, packaging, and cross-tool integration).

---

## Release Timeline

| Version | Status | Date / Target | Theme | Key Deliverables |
|---|---|---|---|---|
| **`v1.0.0`** | Shipped (`2bb2ec4`) | `2026-11-23` | **Foundation & Federated Core** | `pstack` Tactical Core (23 playbooks, 24 principles), `/hub`, `federated-orchestrator`, `design-tokens-generator`, `api-mock-factory`, `dev-stack-orchestrator`, `doc-craft-engine`, `project-profiler`. |
| **`v1.1.0`** | Shipped (`9fb0036`) | `2026-11-24` | **Production Automation Engines** | `journey-craft`, `incident-triage`, `flight-recorder`, `env-sentinel`, `til-vault`, `app-shield`, `scripts/dev.ps1` & `scripts/dev.sh`, expanded `/hub` 5-Tier Matrix, `CHANGELOG.md`, `DECISIONS.md`. |
| **`v1.2.0`** | Proposed | Near-Term | **Verification, Testing & CI Hardening** | `pytest` suite for all bundled Python engines, GitHub Actions CI, `SKILL.md` schema linting, cross-platform `py -3`/`python3` runner alignment. |
| **`v1.3.0`** | Proposed | Mid-Term | **Packaging, Installer CLI & Stack Packs** | One-command CLI installer/updater, skill manifest separating upstream `pstack` from Executive skills, curated framework packs in `project-profiler`. |
| **`v2.0.0`** | Proposed | Long-Term | **MCP Bridge, Cross-IDE Sync & Observability** | Native MCP Server wrapping Conductor Python engines, unified adapter compiler (Antigravity / Cursor / Claude Code), Wave 1–3 telemetry & `/arena` benchmarks. |

---

## Roadmap Dependency Flow

```mermaid
flowchart TD
    subgraph Shipped["Shipped Baseline"]
        A["v1.0.0: Tactical Core + Dual-Spine Orchestration"]
        B["v1.1.0: 6 Automation Engines + Persistent Memory"]
        A --> B
    end

    subgraph Near["v1.2.0: Quality & CI Gate"]
        C1["Unit & Integration Tests for 10 Python Scripts"]
        C2["GitHub Actions CI + Secret/Env Guard"]
        C3["SKILL.md Frontmatter & Link Validator"]
    end

    subgraph Mid["v1.3.0: Distribution & Developer UX"]
        D1["Cross-Platform Installer & Upgrade CLI"]
        D2["Upstream pstack vs Executive Manifest"]
        D3["Framework Profiler Packs (Next.js, FastAPI, Laravel)"]
    end

    subgraph Long["v2.0.0: Platform & Ecosystem"]
        E1["Conductor MCP Server (Structured Tool Calls)"]
        E2["Cross-IDE Config Sync (Antigravity, Cursor, Claude)"]
        E3["Federated Wave Execution Telemetry"]
    end

    B --> C1 & C2 & C3
    C1 & C2 & C3 --> D1 & D2 & D3
    D1 & D2 --> E1 & E2
    D3 --> E3
```

---

## Milestone Highlights

### 1. Shipped: `v1.0.0` — Foundation & Federated Core
- Integrated Lauren Tan's `pstack` Tactical Core (`poteto-mode`, 23 playbooks, 24 `principle-*` constraints, `watch-pr` TypeScript automation).
- Introduced the Executive System Layer: `/hub` router, `federated-orchestrator` (4-stage lifecycle with Wave 1–3 isolation), `design-tokens-generator` (60-30-10 color tokens + `DESIGN.md`), `api-mock-factory`, `dev-stack-orchestrator`, `doc-craft-engine` (`.docx`/`.pptx`/`.pdf`), and `project-profiler` (`ARCHITECTURE.md`).
- Established `AGENTS.md` (5-Phase Flow + Federated Flow) and `.cursor/rules/pstack-models.mdc`.

### 2. Shipped: `v1.1.0` — Production Automation Suite
- Added 6 specialized Python-backed engines in `.agents/skills/`:
  - `journey-craft` (`craft_journey.py`) — Playwright E2E + WCAG AA/AAA contrast suite generation.
  - `incident-triage` (`triage_log.py`) — Stack trace forensics + `git blame` + repro test scaffolding.
  - `flight-recorder` (`record_flight.py`) — SemVer impact, blast-radius score (1–5), `CHANGELOG.md`, `PULL_REQUEST.md`.
  - `env-sentinel` (`audit_env.py`) — `.env` / `.env.example` drift & secret leak scanning.
  - `til-vault` (`vault_cli.py`) — Persistent JSON memory (`.agents/memory/vault.json`) compiled to `DECISIONS.md`.
  - `app-shield` (`shield_engine.py`) — XSS/CSRF/CORS/header audit & 404/500 resilience scaffolding.
- Expanded `/hub` to a 6-level (Levels 0–5) routing matrix and added `scripts/dev.ps1` and `scripts/dev.sh`.

### 3. Proposed: `v1.2.0` — Verification, Testing & CI Hardening
- **Why next:** Currently `watch-pr` has TypeScript unit tests (`*.test.ts`), while the 10 Python scripts across `.agents/skills/*/scripts/` have no automated test suite or CI runner yet.
- **Focus:** Add deterministic fixture-based tests, GitHub Actions CI workflows, `SKILL.md` schema checks, and a unified Python launcher wrapper addressing Windows quirk `qui-001` (`py -3` vs `python3`).

### 4. Proposed: `v1.3.0` — Packaging, Installer CLI & Stack Packs
- **Why next:** Installation currently relies on manual folder copying (`cp -r .agents/skills/* ~/.agents/skills/` or `Copy-Item`).
- **Focus:** Build an idempotent install/update/diff CLI, separate upstream `pstack` files from Conductor Executive extensions in a manifest for clean upstream merges, and ship verified `dev-stack` / `project-profiler` templates.

### 5. Proposed: `v2.0.0` — MCP Bridge, Cross-IDE Sync & Wave Observability
- **Why next:** Unlocks native tool integration without ad-hoc shell invocation and aligns rules across Antigravity, Cursor, and Claude Code.
- **Focus:** Expose Conductor engines over an MCP server, compile `.cursor/rules`, `AGENTS.md`, and skill directories from one source of truth, and record Wave 1–3 execution metrics.

See **[Milestones and Backlog](Milestones-and-Backlog)** for detailed task checklists and acceptance criteria.
