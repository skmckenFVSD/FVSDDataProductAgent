# Contributing to FVSD Data Product Agent Documentation

This repository contains the canonical instruction sets, architecture documentation, and payload schemas for the FVSD Data Product Agent system. All contributions must respect the FVSD Educational Governance Framework.

---

## Who Maintains This Repository

| Role | Responsibility |
|---|---|
| **Technical Owner** | Approves changes to agent instruction files and payload schemas |
| **Data Steward** | Reviews governance documentation for FOIP and audit compliance |
| **Business Owner** | Reviews intent routing, agent registry, and user-facing descriptions |

All changes to agent instruction files must be reviewed by the Technical Owner before deployment.

---

## Repository Layout

```
agents/                 ← Canonical agent instruction files (source of truth for deployed agents)
docs/                   ← Human-readable documentation and architecture reference
schemas/                ← JSON Schema definitions for all payload contracts
README.md               ← Project landing page
CONTRIBUTING.md         ← This file
```

> **Important:** Files in `agents/` are the **deployed instruction sets**. Edits here directly affect live agent behavior. Always test in a non-production Copilot environment before updating.

---

## Making Changes

### Agent Instruction Files (`agents/`)

1. Create a feature branch or working copy before editing
2. Update the instruction file with your changes
3. Update the corresponding documentation in `docs/agents/` or `docs/architecture/`
4. Submit for Technical Owner review
5. After approval, update the deployed agent in the Copilot Studio environment
6. Note the change in a `CHANGELOG.md` entry (if maintained)

### Documentation Files (`docs/`)

- Follow the existing Markdown structure and heading hierarchy
- Use Mermaid for any new flow diagrams (GitHub renders these natively)
- Tables must use standard GitHub-flavored Markdown pipe syntax
- Code blocks must specify the language for syntax highlighting (` ```json `, ` ```mermaid `, etc.)
- Do not add speculative content — document only what is implemented and confirmed

### Schema Files (`schemas/`)

- JSON Schema files use Draft 2020-12 (`$schema` field required)
- Schema changes must be reflected in the corresponding `docs/contracts/` page
- Never remove required fields from a schema without a deprecation period
- Validate schemas with a JSON Schema linter before committing

---

## Naming Conventions

### Agent IDs

Agent IDs are assigned in Copilot Studio and must not be changed arbitrarily.

**Active agents:**

| Agent | ID |
|---|---|
| Dataverse Validation Agent | `Agent` |
| Dataverse Payload Agent | `Agent_OL_` |
| Dataverse Upsert Agent | `Agent_U1P` |
| Notification Agent | `Agent_MYS` |
| Power BI Model Publishing Agent | `Agent_PlM` |
| Enterprise Catalog Agent | `Agent_vOu` |
| Data Catalog Agent | `Agent_6Ss` |

> The Orchestrator and FVSD Analytics Documentation Agent (A2A connected tool) do not carry Copilot Studio agent IDs in the same way — they are not invocable child agents.

**Retired agent IDs — do not reuse:**

| Agent | ID | Notes |
|---|---|---|
| Lineage Explorer Agent | `Agent_71H` | Retired — queries now handled by FVSD Analytics Documentation Agent |
| Analytics Coach | `Agent_bnh` | Retired — queries now handled by FVSD Analytics Documentation Agent |
| Model Validator Agent | `Agent_pvh` | Retired — queries now handled by FVSD Analytics Documentation Agent |

### File Names

- Use kebab-case for new documentation files: `dataverse-payload-agent.md`
- JSON schema files use snake_case with `.schema.json` suffix: `notification_payload.schema.json`
- Agent instruction files retain their original descriptive names

### Payload Field Names

- Dataverse fields use the `fvsd_` prefix: `fvsd_dataproduct`, `fvsd_name`
- Contract fields use `snake_case`: `canonical_object`, `compiled_payload`, `upsert_result`
- Status values are lowercase strings: `"success"`, `"failure"`, `"warning"`

---

## Governance Requirements for Changes

Any change that affects the following areas requires **Data Steward review in addition to Technical Owner approval**:

- FOIP redaction or RLS enforcement logic in agent instructions
- Notification routing or recipient resolution rules
- Power Apps `log_for_review` trigger conditions
- Audit event emission requirements
- Sensitivity label handling

Any change that affects the following requires **Business Owner review**:

- Intent routing patterns and disambiguation logic
- User-facing response structures and formatting
- Agent availability on M365 surfaces
- School or grade-band data constraints in the Analytics Agent

---

## Testing Guidelines

Before updating a deployed agent instruction:

1. **Copy the current instruction** to a backup file
2. **Deploy the updated instruction** to a test agent in Copilot Studio (non-production)
3. **Run representative prompts** covering all intent patterns listed in the agent's routing table
4. **Verify orchestration flow** — confirm child agent handoffs, contract passing, and notification delivery
5. **Review audit events** in Power Apps for correct `correlationId` and lineage
6. **Get sign-off** from Technical Owner before promoting to production

---

## Style Guide

### Markdown

- Use `##` and `###` headings — avoid `#` (reserved for the document title)
- Use fenced code blocks with language identifiers
- Tables must have header separators (`|---|---|`)
- Use `**bold**` for agent names, field names, and key terms on first use
- Use `> blockquotes` for important notices and warnings

### Tone

- Write in present tense: "The agent validates..." not "The agent will validate..."
- Write for a technical audience (BI developers, data stewards, system architects)
- Avoid jargon without definition
- Do not speculate — if behavior is not confirmed, mark it `[TBD]`

---

*Exclusive to: Fort Vermilion School Division*
