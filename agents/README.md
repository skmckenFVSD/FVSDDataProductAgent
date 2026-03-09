# Agent Instructions

This folder is the **canonical home** for all agent instruction files in the FVSD Data Product Agent system. All links in the documentation point to these files as the maintained versions.

---

## Source of truth

| Location | Role |
|---|---|
| `agents/<category>/` | **Maintained, canonical versions** — edit these when updating an agent |
| Root-level `.md` files | Original Copilot Studio exports — retained for reference only |

When updating an agent's instructions: edit the file in `agents/`, then re-paste the updated content into the corresponding Copilot Studio agent.

---

## Current files

| Agent | Canonical file | Copilot Studio ID |
|---|---|---|
| 🧠 Data Product Agent (Orchestrator) | [`00-orchestrator/FVSD Data Product Agent.md`](00-orchestrator/FVSD%20Data%20Product%20Agent.md) | — |
| 📖 Documentation Agent (A2A) | [`10-connected-tools-a2a/MS Fabric - Documentation Agent (A2A).md`](10-connected-tools-a2a/MS%20Fabric%20-%20Documentation%20Agent%20(A2A).md) | — |
| ✅ Validation Agent | [`20-registration/Dataverse Validation Agent (Child Agent).md`](20-registration/Dataverse%20Validation%20Agent%20(Child%20Agent).md) | `Agent` |
| 🔧 Payload Agent | [`20-registration/Dataverse Payload Agent (Child Agent).md`](20-registration/Dataverse%20Payload%20Agent%20(Child%20Agent).md) | `Agent_OL_` |
| 💾 Upsert Agent | [`20-registration/Dataverse Upsert Agent (Child Agent).md`](20-registration/Dataverse%20Upsert%20Agent%20(Child%20Agent).md) | `Agent_U1P` |
| 📢 Notification Agent | [`20-registration/Notification Agent (Child Agent).md`](20-registration/Notification%20Agent%20(Child%20Agent).md) | `Agent_MYS` |
| 🔗 Intent Statements | [`90-shared/Agent Intent Statements.md`](90-shared/Agent%20Intent%20Statements.md) | — |

---

## Category folders

| Folder | Contents |
|---|---|
| `00-orchestrator/` | FVSD Data Product Agent |
| `10-connected-tools-a2a/` | Fabric Documentation Agent (A2A) |
| `20-registration/` | Validation, Payload, Upsert, and Notification agents |
| `30-discovery-analysis/` | Data Catalog Agent *(instruction file pending)* |
| `40-publishing-cataloging/` | Power BI Publishing + Enterprise Catalog *(instruction files pending)* |
| `90-shared/` | Agent Intent Statements |
