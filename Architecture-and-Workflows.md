# Architecture and Workflows

Conductor Stack routes incoming engineering work through **`/hub`** into either a **5-Phase Single-Task Pipeline** (`AGENTS.md` Section 2) or a **4-Stage Federated Multi-Feature Pipeline** (`AGENTS.md` Section 3).

---

## 1. `/hub` 6-Level Dispatch Matrix

```mermaid
flowchart TD
    Prompt["/hub [user request]"] --> Triage{Complexity & Intent}

    Triage -->|Level 0: Direct| L0["<b>Direct Fast-Path</b><br/>Typos, 1-line edits, zero subagent overhead"]
    Triage -->|Level 1: Forensics| L1["<b>Forensics & Memory</b><br/>/how, /why, project-profiler,<br/>incident-triage, til-vault"]
    Triage -->|Level 2: Focused Task| L2["<b>poteto-mode (5-Phase Flow)</b><br/>Repro -> Contract -> TDD -> Proof -> Clean"]
    Triage -->|Level 3: Foundation/Tooling| L3["<b>Foundation & Tooling</b><br/>/architect, /arena, design-tokens,<br/>api-mock, dev-stack, doc-craft,<br/>journey-craft, env-sentinel, app-shield"]
    Triage -->|Level 4: Multi-Feature Epic| L4["<b>federated-orchestrator (/federated-flow)</b><br/>2+ interconnected features"]
    Triage -->|Level 5: Risk & Release| L5["<b>Verification & Release</b><br/>/interrogate (adversarial review)<br/>flight-recorder (SemVer + PR + Changelog)"]
```

---

## 2. The 5-Phase Sub-Orchestration Flow (Single Tasks)

1. **Phase 1 — Audit & Root-Cause (Read-Only):** Query `til-vault`, inspect architecture (`/how`, `/why`), triage logs (`incident-triage`), and produce a failing minimal reproduction test. *Gate: No production edits before reproduction fails.*
2. **Phase 2 — Architectural Contract & Boundary Design:** Settle types/contracts (`/architect`), make illegal states unrepresentable, prune dead code (`principle-subtract-before-you-add`). *Gate: Contract settled before logic.*
3. **Phase 3 — Surgical Implementation (TDD):** Minimal diff (`/tdd`) to turn the Phase 1 repro green; validate only at external boundaries. *Gate: Local tests pass.*
4. **Phase 4 — Adversarial Verification:** Break the diff (`/interrogate`), audit security (`app-shield`), verify env parity (`env-sentinel`), run Playwright/WCAG journeys (`journey-craft`), and log real runtime execution output (`principle-prove-it-works`).
5. **Phase 5 — Sanitization & Handoff:** Strip debug artifacts (`/unslop`, `/no-comments`), record quirks/ADRs (`til-vault`), and prepare SemVer/PR/changelog (`flight-recorder`).

---

## 3. Federated Multi-Feature Flow (2+ Interconnected Features)

1. **Dynamic Gap-Analysis:** Read `ARCHITECTURE.md` and codebase; lock user choices; surface a surgical delta interview only if unresolved architectural/design gaps remain.
2. **Master Implementation Plan (`PLAN.md`):** Define **Spine 1A** (Domain types, events, API contracts), **Spine 1B** (Typography + 60-30-10 design tokens), **Bounded Contexts** (zero file overlap), and **Done Criteria**. Halt for user alignment.
3. **Federated Wave Execution:**
   - **Wave 1:** Orchestrator writes shared schemas + delegates `design-tokens-generator` and `api-mock-factory`.
   - **Wave 2:** Parallel subagents build features in isolated Git worktrees against the shared mocks and tokens.
   - **Wave 3:** Integration Arbiter merges branches, swaps mocks for live services, runs `journey-craft` E2E + contrast audits, and prepares release via `flight-recorder`.
4. **Polish & Handoff:** Apply `/unslop` and `/no-comments` across the integrated diff.
