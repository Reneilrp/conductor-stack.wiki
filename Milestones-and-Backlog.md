# Milestones and Backlog

Detailed work breakdown and acceptance criteria for proposed milestones **`v1.2.0`**, **`v1.3.0`**, and **`v2.0.0`**.

---

## Milestone `v1.2.0` — Verification, Testing & CI Hardening

**Goal:** Ensure every automation engine in `.agents/skills/` has deterministic test coverage and runs cleanly in CI across Windows, macOS, and Linux.

| Area | Proposed Deliverable | Target Files / Scope | Acceptance Criteria |
|---|---|---|---|
| **Python Engine Tests** | `pytest` unit & CLI smoke tests using temporary fixture repos | `app-shield`, `env-sentinel`, `flight-recorder`, `incident-triage`, `journey-craft`, `project-profiler`, `til-vault`, `doc-craft-engine` | 100% of bundled `.py` scripts tested against synthetic pass/fail fixtures; exit codes & generated outputs asserted. |
| **TypeScript Tests in CI** | Run `poteto-mode/scripts/watch-pr` test suite in CI | `.agents/skills/poteto-mode/scripts/watch-pr/*.test.ts` | `cli.test.ts`, `github.test.ts`, and `policy.test.ts` execute on every PR. |
| **Skill Schema Linter** | Validate YAML frontmatter (`name`, `description`) and relative script paths in every `SKILL.md` | `.agents/skills/*/SKILL.md` | CI fails if any `SKILL.md` lacks valid frontmatter or references a missing script path. |
| **Self-Dogfooding CI** | GitHub Actions workflow running `env-sentinel` (`audit_env.py`) and `app-shield` checks on the repo itself | `.github/workflows/ci.yml` | Zero secret leaks, zero `.env.example` drift, green matrix across `ubuntu-latest` and `windows-latest`. |
| **Python Launcher Shim** | Cross-platform wrapper resolving `py -3` on Windows vs `python3` on POSIX (per `qui-001`) | `scripts/` + `SKILL.md` docs | Uniform command invocation without OS-specific trial and error. |

---

## Milestone `v1.3.0` — Packaging, Installer CLI & Stack Packs

**Goal:** Eliminate manual copy-paste installation and make upstream `pstack` updates safe and repeatable.

| Area | Proposed Deliverable | Target Files / Scope | Acceptance Criteria |
|---|---|---|---|
| **Installer & Sync CLI** | Idempotent install, diff, and update commands (`install`, `sync`, `doctor`) | `scripts/` or dedicated CLI package | Installs `.agents/skills` to global (`~/.agents/skills`) or project scope without overwriting user customizations without prompt/flag. |
| **Skill Registry Manifest** | `skills-manifest.json` distinguishing `upstream-pstack` vs `conductor-executive` skills | Root manifest + docs | Automated script can check upstream `@poteto/pstack` changes cleanly without clobbering Conductor extensions. |
| **Framework Profiler Packs** | Tested detection rules & `dev-stack` profiles for Next.js, Vite+React, Laravel, FastAPI, Go, and Rust | `.agents/skills/project-profiler/`, `.agents/skills/dev-stack-orchestrator/` | `detect_stack.py` accurately classifies sample projects and outputs valid `ARCHITECTURE.md` and `dev.ps1`/`dev.sh`. |
| **Vault & ADR Workflows** | Auto-query `til-vault` during Phase 1 (`AGENTS.md`) and auto-prompt ADR capture at Phase 5 | `.agents/skills/til-vault/`, `.agents/skills/hub/` | Recorded quirks/ADRs surface automatically when matching tags appear in `/hub` prompts. |

---

## Milestone `v2.0.0` — MCP Bridge, Cross-IDE Sync & Wave Observability

**Goal:** Upgrade Conductor Stack from prompt+script skills into a structured, observable multi-IDE engineering platform.

| Area | Proposed Deliverable | Target Files / Scope | Acceptance Criteria |
|---|---|---|---|
| **Conductor MCP Server** | Local MCP server exposing `project-profiler`, `env-sentinel`, `app-shield`, `incident-triage`, `til-vault`, and `flight-recorder` as typed tools | New `mcp/` package | Agents invoke structured JSON tools instead of parsing terminal output; schemas validated at runtime. |
| **Cross-IDE Adapter Compiler** | Single source of truth generating configs for Antigravity (`.agents/`), Cursor (`.cursor/rules/`), Claude Code, and GitHub Copilot | Compiler script + templates | One command regenerates IDE-specific rule files with zero drift. |
| **Federated Wave Telemetry** | Structured run logs for `federated-orchestrator` Wave 1–3 (contract hashes, worktree status, E2E pass/fail, WCAG audit results) | `.agents/memory/` / artifact generator | Post-run report summarizes time, wave gates, and verification evidence per feature branch. |
| **Arena Benchmark Harness** | Standardized scoring rubrics for `/arena` competing candidates using `journey-craft` + `app-shield` + test pass metrics | `.agents/skills/arena/`, `.agents/skills/benchmark-checklist/` | Reproducible candidate comparison scorecard saved as an artifact. |
