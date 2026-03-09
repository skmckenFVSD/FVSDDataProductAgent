# Agent Instruction File Mapping

[🏠 Home](../../README.md) › [🤖 Agent Catalog](README.md) › Instruction File Mapping

> **Status: Migration complete.** All instruction files have been organized into `agents/` category folders. Root-level files are retained as the original Copilot Studio exports.

This document maps original Copilot Studio instruction file names to their current canonical locations in the `agents/` folder structure.

---

## Current file locations

| Copilot Studio agent | Canonical file in `agents/` | Original root-level export |
|---|---|---|
| FVSD Data Product Agent | [`agents/00-orchestrator/FVSD Data Product Agent.md`](../../agents/00-orchestrator/FVSD%20Data%20Product%20Agent.md) | `FVSD Data Product Agent.md` |
| FVSD Analytics Documentation Agent (A2A) | [`agents/10-connected-tools-a2a/MS Fabric - Documentation Agent (A2A).md`](../../agents/10-connected-tools-a2a/MS%20Fabric%20-%20Documentation%20Agent%20(A2A).md) | `MS Fabric - Documentation Agent (A2A).md` |
| Agent (Validation) | [`agents/20-registration/Dataverse Validation Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Validation%20Agent%20(Child%20Agent).md) | `Dataverse Validation Agent (Child Agent).md` |
| Agent_OL_ (Payload) | [`agents/20-registration/Dataverse Payload Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Payload%20Agent%20(Child%20Agent).md) | `Dataverse Payload Agent (Child Agent).md` |
| Agent_U1P (Upsert) | [`agents/20-registration/Dataverse Upsert Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Upsert%20Agent%20(Child%20Agent).md) | `Dataverse Upsert Agent (Child Agent).md` |
| Agent_MYS (Notification) | [`agents/20-registration/Notification Agent (Child Agent).md`](../../agents/20-registration/Notification%20Agent%20(Child%20Agent).md) | `Notification Agent (Child Agent).md` |
| — (shared) | [`agents/90-shared/Agent Intent Statements.md`](../../agents/90-shared/Agent%20Intent%20Statements.md) | `Agent Intent Statements.md` |

**Rule:** When updating agent instructions, always edit the `agents/` file and re-paste into Copilot Studio. The root-level files are not updated.

---

## See Also

- [agents/README.md](../../agents/README.md) — Canonical agents folder index
- [Agent Catalog](README.md) — Agent comparison and selection guide
