# Conductor Stack Wiki

> **Federated `pstack` Flow** — An enterprise-grade, multi-agent engineering architecture combining **Lauren Tan's (`@poteto`) `pstack` Tactical Core** with an **Executive System Layer** (`/hub`, `/federated-flow`, and 12+ automation engines).

- **Repository:** [Reneilrp/conductor-stack](https://github.com/Reneilrp/conductor-stack)
- **Current Release:** `v1.1.0` (`2026-11-24`)
- **License:** MIT

---

## Navigation

| Page | Purpose |
|---|---|
| **[Roadmap](Roadmap)** | High-level project timeline: shipped releases (`v1.0.0`–`v1.1.0`) and proposed milestones (`v1.2.0`–`v2.0.0`). |
| **[Milestones and Backlog](Milestones-and-Backlog)** | Actionable work items, acceptance criteria, and target modules for upcoming milestones. |
| **[Shipped Capabilities](Shipped-Capabilities)** | Complete inventory of the Executive Layer engines, bundled Python/TS scripts, and `pstack` Tactical Core. |
| **[Architecture and Workflows](Architecture-and-Workflows)** | Visual reference for `/hub` 5-Tier Routing, the 5-Phase `pstack` Flow, and Federated Wave Execution. |

---

## Project Snapshot (`v1.1.0`)

```mermaid
flowchart LR
    V10["<b>v1.0.0</b><br/>Core pstack + Federated Flow<br/>(Initial Commit)"] --> V11["<b>v1.1.0 (Current)</b><br/>6 Production Automation Engines<br/>+ Hub 5-Tier Matrix"]
    V11 --> V12["<b>v1.2.0 (Proposed)</b><br/>Engine Test Suite, CI/CD<br/>& Cross-Platform Parity"]
    V12 --> V13["<b>v1.3.0 (Proposed)</b><br/>CLI Installer, Skill Registry<br/>& Framework Packs"]
    V13 --> V20["<b>v2.0.0 (Proposed)</b><br/>MCP Server Bridge, Cross-IDE<br/>Sync & Wave Observability"]
```

---

## Upstream Attribution

- **`pstack` Tactical Core:** Created by [Lauren Tan (@poteto)](https://github.com/cursor/plugins/tree/main/pstack) — provides `poteto-mode`, 23 engineering playbooks, 24 `principle-*` skills, `/architect`, `/tdd`, `/arena`, `/swarm`, `/interrogate`, `/how`, `/why`, `/unslop`, and `/no-comments`.
- **Conductor Stack Executive Layer:** Adds `/hub`, `/federated-flow` (`federated-orchestrator`), `design-tokens-generator`, `api-mock-factory`, `dev-stack-orchestrator`, `doc-craft-engine`, `project-profiler`, `journey-craft`, `incident-triage`, `flight-recorder`, `env-sentinel`, `app-shield`, and `til-vault`.
