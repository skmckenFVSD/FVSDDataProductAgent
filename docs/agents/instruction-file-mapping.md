# Agent Instruction File Mapping (Planned)

This document maps the **current instruction source files** (currently stored at repository root) to a **planned category-first folder structure** under `agents/`.

Purpose:
- Make the future file move mechanical and low-risk
- Avoid link churn across `README.md`, `docs/agents/README.md`, and `docs/architecture/agent-registry.md`

> Status: First pass. Update as agent instruction sets are finalized.

---

## Planned folder structure (category-first)

- `agents/00-orchestrator/`
- `agents/10-connected-tools-a2a/`
- `agents/20-registration/`
- `agents/30-discovery-analysis/`
- `agents/40-publishing-cataloging/`
- `agents/50-quality-governance/`
- `agents/90-shared/`

---

## Mapping table

| Current file (repo root) | Agent category | Planned destination folder | Planned canonical filename (suggested) |
|---|---|---|---|
| `FVSD Data Product Agent (Copilot).md` | Orchestrator | `agents/00-orchestrator/` | `fvsd-data-product-agent.instructions.md` |
| `MS Fabric - Documentation Agent (A2A).md` | Connected Tool (A2A) | `agents/10-connected-tools-a2a/` | `fabric-documentation-agent.instructions.md` |
| `MS Fabric - Analytics Agent (A2A).md` | Connected Tool (A2A) | `agents/10-connected-tools-a2a/` | `fabric-analytics-agent.instructions.md` |
| `Dataverse Payload Agent (Copilot - Child Agent).md` | Registration | `agents/20-registration/` | `dataverse-payload-agent.instructions.md` |
| `Dataverse Upsert Agent (Copilot - Child Agent).md` | Registration | `agents/20-registration/` | `dataverse-upsert-agent.instructions.md` |
| `Notification Agent (Copilot - Child Agent).md` | Registration | `agents/20-registration/` | `notification-agent.instructions.md` |
| `Agent Intent Statements (Copilot - Child Agents).md` | Shared | `agents/90-shared/` | `agent-intent-statements.md` |

---

## Notes / conventions

- **Option 1 (least churn):** Move files into the planned folders but keep the *current filenames*.
- **Option 2 (cleanest long-term):** Move + rename to the suggested canonical filenames above.

If you choose Option 2, do the rename in one dedicated PR and update links in:
- `README.md`
- `docs/agents/README.md`
- `docs/architecture/agent-registry.md`
- `CONTRIBUTING.md`

Suggested naming convention for canonical instruction files:
- Suffix: `.instructions.md`
- Kebab-case
- One canonical instruction file per agent
