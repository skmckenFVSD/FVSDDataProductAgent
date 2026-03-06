# 🗺️ Agent Registry

[🏠 Home](../../README.md) › [🏗️ Architecture](README.md) › Agent Registry

Full inventory of all agents in the FVSD Data Product Agent system. This is the authoritative reference for agent identifiers, tools, triggers, outputs, and constitutional boundaries.

## Contents

- [Registry Table](#-registry-table)
- [Agent Invocation Hierarchy](#-agent-invocation-hierarchy)
- [Agent Detail Sheets](#-agent-detail-sheets)
  - [FVSD Data Product Agent (Orchestrator)](#-fvsd-data-product-agent-orchestrator)
  - [FVSD Analytics Documentation Agent](#-fvsd-analytics-documentation-agent)
  - [Dataverse Validation Agent](#-dataverse-validation-agent-agent)
  - [Dataverse Payload Agent](#-dataverse-payload-agent-agent_ol_)
  - [Dataverse Upsert Agent](#-dataverse-upsert-agent-agent_u1p)
  - [Notification Agent](#-notification-agent-agent_mys)
  - [Power BI Model Publishing Agent](#-power-bi-model-publishing-agent-agent_plm)
  - [Enterprise Catalog Agent](#️-enterprise-catalog-agent-agent_vou)
  - [Data Catalog Agent](#️-data-catalog-agent-agent_6ss)
- [Agent Invocation Rules](#-agent-invocation-rules)

---

## 📊 Registry Table

> Every agent has a single, narrow responsibility and a stable identifier. No agent both decides and writes.

| Agent | ID | Type | Platform | MCP Tools | Triggers | Output |
|---|---|---|---|---|---|---|
| 🧠 FVSD Data Product Agent | — | Orchestrator | M365 Copilot | None | User prompts on M365 surfaces | Routes to child agents |
| 📖 FVSD Analytics Documentation Agent | — | Connected Tool | Fabric MCP (A2A) | Fabric MCP | Called by Orchestrator or Validation Agent | `fabric_response` JSON contract |
| ✅ Dataverse Validation Agent | `Agent` | Child | M365 Copilot | Dataverse MCP (read-only) | Registration intent from orchestrator | `dataverse_validation_result` |
| 🔧 Dataverse Payload Agent | `Agent_OL_` | Child | M365 Copilot | None | `dataverse_validation_result` from Validation Agent | `compiled_payload` |
| 💾 Dataverse Upsert Agent | `Agent_U1P` | Child | M365 Copilot | Power Apps MCP | `compiled_payload` from Payload Agent | `upsert_result` + `notification_payload` |
| 📢 Notification Agent | `Agent_MYS` | Child | M365 Copilot | Teams MCP | Any `notification_payload` / `fallback_payload` / `review_request` / `audit_event` | `delivery_result` |
| 📊 Power BI Publishing Agent | `Agent_PlM` | Child | M365 Copilot | Power BI MCP | Publishing intent from orchestrator | Deployment result |
| 🏷️ Enterprise Catalog Agent | `Agent_vOu` | Child | M365 Copilot | Purview MCP / Graph API, Dataverse MCP (read-only) | Enterprise Catalog intent | Catalog operation result |
| 🗂️ Data Catalog Agent | `Agent_6Ss` | Child | M365 Copilot | Dataverse MCP (read-only) | Discovery / catalog browse intent | Catalog records |

> 🚫 **Retired:** Lineage Explorer Agent (`Agent_71H`), Analytics Coach (`Agent_bnh`), and Model Validator Agent (`Agent_pvh`) have been retired. Documentation, lineage, and validation queries now route through the **FVSD Analytics Documentation Agent**.

---

## 🔌 Agent Invocation Hierarchy

```mermaid
flowchart TD
    U(["👤 User"])

    U --> DPA

    DPA["🧠 Data Product Agent\nOrchestrator"]

    DPA -->|"doc query"| DOC["📖 Documentation Agent\nFabric MCP · A2A"]
    DPA -->|"register"| DVA["✅ Validation Agent\nAgent"]
    DPA -->|"catalog"| CAT["🗂️ Data Catalog\nAgent_6Ss"]
    DPA -->|"publish"| PBI["📊 Power BI Publishing\nAgent_PlM"]
    DPA -->|"enterprise"| ENT["🏷️ Enterprise Catalog\nAgent_vOu"]

    DVA -->|"doc request"| DOC
    DVA -->|"dataverse_validation_result"| PAY["🔧 Payload Agent\nAgent_OL_"]
    PAY -->|"compiled_payload"| UPS["💾 Upsert Agent\nAgent_U1P"]
    PAY -->|"fallback_payload"| NOT["📢 Notification Agent\nAgent_MYS"]
    UPS -->|"notification_payload"| NOT

    NOT -->|"Teams DM / inline chat"| TEA["💬 Microsoft Teams\nor Inline Chat"]
    TEA -->|"✅ / ❌ notification"| U

    classDef orch fill:#1a3a5c,stroke:#4a9eff,color:#fff,font-weight:bold
    classDef a2a fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef child fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    classDef sink fill:#2d2d2d,stroke:#888,color:#fff
    classDef user fill:#444,stroke:#aaa,color:#fff

    class DPA orch
    class DOC a2a
    class DVA,PAY,UPS,NOT,CAT,PBI,ENT child
    class TEA sink
    class U user
```

---

## 🤖 Agent Detail Sheets

### 🧠 FVSD Data Product Agent (Orchestrator)

**Role:** Routes user intent and coordinates the data product lifecycle. Holds no MCP tools.

**Invocation surface:** M365 Copilot — Teams, Power Apps, 365 Chat

**Constitutional limits:**
- 🚫 Never performs schema validation, audit logging, or payload transformation
- 🚫 Never queries Dataverse, Power BI, or Purview directly
- 🚫 Never infers roles from ambiguous input
- 🚫 Never extracts or reinterprets documentation outside the received contract payload
- 🚫 Never invokes MCP tools directly (A2A delegation to Documentation Agent is allowed)

**Source file:** [`agents/00-orchestrator/FVSD Data Product Agent.md`](../../agents/00-orchestrator/FVSD%20Data%20Product%20Agent.md)

---

### 📖 FVSD Analytics Documentation Agent

**Role:** Authoritative Fabric semantic model documentation source. Called as a connected tool (Fabric MCP) by the Orchestrator and the Validation Agent.

**Data sources:**
- FVSDAnalyticDocumentation Lakehouse — Catalog Table
- FVSDAnalyticDocumentation Lakehouse — Lineage Table

**Constitutional limits:**
- 🚫 Never fabricates, infers, or reinterprets metadata or lineage
- 🚫 Never modifies Fabric objects
- 🚫 Never performs Dataverse operations

**Output:** `fabric_response` JSON contract

**Source file:** [`agents/10-connected-tools-a2a/MS Fabric - Documentation Agent (A2A).md`](../../agents/10-connected-tools-a2a/MS%20Fabric%20-%20Documentation%20Agent%20(A2A).md)

---

### ✅ Dataverse Validation Agent (`Agent`)

**Role:** Validates the Documentation Agent contract for Dataverse readiness. Determines create vs. update by querying `fvsd_dataproduct`. Resolves Business Owner, Technical Owner, and Data Steward to exact Dataverse `@odata.bind` strings. Emits `dataverse_validation_result` for the Payload Agent.

**Allowed Dataverse operations:** `read_query` (SELECT only)

**Allowed tables:**

| Table | Purpose |
|---|---|
| `fvsd_dataproduct` | Create/update determination by `fvsd_name` |
| `systemuser` | Governance role name and identifier resolution |

**Output:** `dataverse_validation_result`

**Constitutional limits:**
- 🚫 Never writes to Dataverse
- 🚫 Never accesses tables outside the whitelist
- 🚫 Never compiles business payload fields (that belongs to the Payload Agent)
- 🚫 Never continues without explicit user confirmation on update paths

**Source file:** [`agents/20-registration/Dataverse Validation Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Validation%20Agent%20(Child%20Agent).md)

---

### 🔧 Dataverse Payload Agent (`Agent_OL_`)

**Role:** Compiles the `fabric_response` and `dataverse_validation_result` into a deterministic `compiled_payload` for the Upsert Agent. Has no MCP tool access — it is a pure compiler.

**MCP Access:** None

**Constitutional limits:**
- 🚫 Never writes to Dataverse
- 🚫 Never performs existence checks or governance role resolution (owned by Validation Agent)
- 🚫 Never emits a partial payload
- 🚫 Never fabricates, infers, or shortcut-resolves payload fields
- 🚫 Never emits a successful `compiled_payload` to the Notification Agent

**Output:** `compiled_payload`

**Source file:** [`agents/20-registration/Dataverse Payload Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Payload%20Agent%20(Child%20Agent).md)

---

### 💾 Dataverse Upsert Agent (`Agent_U1P`)

**Role:** Executes the `create` or `update` on `fvsd_dataproduct` using `invoke_data_entry` via Power Apps MCP. After a successful upsert, calls `log_for_review` using the Technical Owner identity. Emits `upsert_result` and `notification_payload`.

**Allowed Power Apps MCP operations:**

| Operation | Trigger |
|---|---|
| `invoke_data_entry` | Every execution — create or update |
| `log_for_review` | After successful upsert when review logging is requested |

**Allowed table:** `fvsd_dataproduct` only

**Status reason values:**

| Code | Label | Set On |
|---|---|---|
| `1` | 📝 Draft | `create` operations |
| `102370001` | 🔍 In Review | `update` operations |
| `102370002` | ✅ Reviewed | — |
| `102370003` | 🚀 Deployed | — |

**Constitutional limits:**
- 🚫 Never writes to any table other than `fvsd_dataproduct`
- 🚫 Never emits success without a valid returned GUID
- 🚫 Never performs read queries
- 🚫 Never uses any MCP tool other than `Power Apps MCP Server (Dataverse Upsert Agent)`

**Output:** `upsert_result` + `notification_payload`

**Source file:** [`agents/20-registration/Dataverse Upsert Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Upsert%20Agent%20(Child%20Agent).md)

---

### 📢 Notification Agent (`Agent_MYS`)

**Role:** Accepts structured notification payloads from upstream agents and routes them to Teams DM or inline chat. Does not create Power Apps review tasks — `log_for_review` is handled by the Upsert Agent.

**Supported payload types:**

| Type | 🏷️ Handler |
|---|---|
| `notification_payload` | 💬 Teams DM (default); inline chat if no Teams target |
| `fallback_payload` | 💬 Teams DM or inline chat — forced failure semantics |
| `review_request` | 💬 Teams DM or inline chat — narrative notification only |
| `audit_event` | 💬 Inline chat (default); Teams if explicitly requested |

**Constitutional limits:**
- 🚫 Never modifies upstream business payload fields
- 🚫 Never guesses recipients — requires configured defaults or explicit targets
- 🚫 Never exposes raw JSON payloads to end users — all output must be narrative
- 🚫 Never retries silently without logging
- 🚫 Never calls Power Apps MCP or Dataverse MCP

**Output:** `delivery_result`

**Source file:** [`agents/20-registration/Notification Agent (Child Agent).md`](../../agents/20-registration/Notification%20Agent%20(Child%20Agent).md)

---

### 📊 Power BI Model Publishing Agent (`Agent_PlM`)

**Role:** Manages controlled deployment and promotion of Power BI semantic models. Activated only after Data Catalog Agent provides validated Data Products details.

**Constitutional limits:**
- 🚫 Never performs Fabric queries or Dataverse writes
- Uses Dataverse metadata (not Fabric queries) to confirm readiness

---

### 🏷️ Enterprise Catalog Agent (`Agent_vOu`)

**Role:** Manages the Microsoft Purview Enterprise Catalog — browse, create from Data Products, and update.

**Allowed operations:**
- Purview MCP or Graph API — catalog reads and writes
- Dataverse MCP (read-only) — Data Products metadata retrieval

**Constitutional limits:**
- 🚫 Never performs Fabric queries or Dataverse writes

---

### 🗂️ Data Catalog Agent (`Agent_6Ss`)

**Role:** Read-only discovery and search of the FVSD Data Products Catalog in Dataverse.

**Allowed Dataverse operations:** `read_query` (SELECT only)

**Allowed tables:** `fvsd_dataproduct`, `systemuser`

**Constitutional limits:**
- 🚫 Never performs Fabric queries, Dataverse writes, or Purview operations

---

## 🚦 Agent Invocation Rules

| Agent | ✅ Called By | 🚫 Never Called By |
|---|---|---|
| 📖 Documentation Agent | Data Product Agent, Validation Agent | Users directly |
| ✅ Dataverse Validation Agent | Data Product Agent | Users directly |
| 🔧 Dataverse Payload Agent | Dataverse Validation Agent | Users directly |
| 💾 Dataverse Upsert Agent | Dataverse Payload Agent | Users directly |
| 📢 Notification Agent | Upsert Agent, Payload Agent | Users directly |
| 🗂️ Data Catalog Agent | Data Product Agent | — |
| 📊 Power BI Publishing Agent | Data Product Agent | — |
| 🏷️ Enterprise Catalog Agent | Data Product Agent | — |

---

## 🔗 See Also

- [System Architecture](README.md) — Architecture diagrams and data flow
- [Agent Catalog](../agents/README.md) — Agent comparison and selection guide
- [Contracts Reference](../contracts/README.md) — All payload schemas
