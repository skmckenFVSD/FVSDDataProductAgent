# 🤖 Agent Catalog

[🏠 Home](../../README.md) › Agent Catalog

Overview and comparison of all agents in the FVSD Data Product Agent system. Use this page to identify which agent handles a given user need and how agents relate to each other.

## Contents

- [Agent Categories](#️-agent-categories)
- [Choosing the Right Agent](#-choosing-the-right-agent)
- [Orchestrator](#️-orchestrator)
- [Connected Tools — Agent-to-Agent (A2A)](#-connected-tools--agent-to-agent-a2a)
- [Registration Workflow](#-registration-workflow)
  - [Dataverse Validation Agent](#-dataverse-validation-agent)
  - [Dataverse Payload Agent](#-dataverse-payload-agent)
  - [Dataverse Upsert Agent](#-dataverse-upsert-agent)
  - [Notification Agent](#-notification-agent)
- [Publishing & Cataloging](#-publishing--cataloging)
- [Discovery](#-discovery)

---

## 🗂️ Agent Categories

```mermaid
mindmap
  root(("🧠 FVSD Data\nProduct Agent"))
    Orchestrator
      FVSD Data Product Agent
        No MCP Access
        Intent Routing Only
    Connected Tools A2A
      Analytics Documentation Agent
        Fabric MCP
        fabric_response contract
    Registration Workflow
      Validation Agent
        Dataverse Read Only
        dataverse_validation_result
      Payload Agent OL_
        No MCP
        compiled_payload
      Upsert Agent U1P
        Power Apps MCP
        invoke_data_entry + log_for_review
      Notification Agent MYS
        Teams MCP
        delivery_result
    Discovery
      Data Catalog Agent 6Ss
        Dataverse Read Only
    Publishing and Cataloging
      Power BI Publishing Agent PlM
        Power BI MCP
      Enterprise Catalog Agent vOu
        Purview MCP
```

---

## 🎯 Choosing the Right Agent

| You want to... | 🤖 Use this agent |
|---|---|
| Get a semantic definition, DAX expression, or lineage | 📖 Documentation Agent (via Data Product Agent) |
| Register a new data product | 🧠 Data Product Agent → Registration workflow |
| Browse data products in the catalog | 🗂️ Data Catalog Agent |
| Publish to Power BI | 📊 Power BI Model Publishing Agent |
| Add to the Purview catalog | 🏷️ Enterprise Catalog Agent |
| Receive a notification | 📢 Notification Agent (not user-invoked) |

> 🚫 **Retired:** Lineage Explorer Agent, Analytics Coach, and Model Validator Agent have been retired. Documentation, lineage, and model-quality queries are all handled by the **FVSD Analytics Documentation Agent**.

---

## 🏛️ Orchestrator

### 🧠 FVSD Data Product Agent

**Type:** Orchestrator | **Platform:** M365 Copilot | **MCP Access:** None

The central orchestration controller. Holds no direct tool access and performs no operational work. Its entire function is to:

1. Recognize user intent from conversational input
2. Route to the correct child agent or connected Fabric tool
3. Pass contract payloads between agents without modification
4. Surface child agent responses and errors

**Source file:** [`agents/00-orchestrator/FVSD Data Product Agent.md`](../../agents/00-orchestrator/FVSD%20Data%20Product%20Agent.md)

---

## 🏭 Connected Tools — Agent-to-Agent (A2A)

### 📖 FVSD Analytics Documentation Agent

**Type:** Connected Tool (A2A) | **Platform:** Fabric MCP | **MCP Access:** Fabric

The authoritative source for all semantic model documentation. Called by the Data Product Agent and the Validation Agent. Queries the FVSDAnalyticDocumentation Lakehouse and returns a structured `fabric_response` JSON contract that serves as the foundation for all downstream agent operations.

Handles all documentation, lineage, and interpretation requests — including work previously delegated to the retired Lineage Explorer Agent, Analytics Coach, and Model Validator Agent.

**Source file:** [`agents/10-connected-tools-a2a/MS Fabric - Documentation Agent (A2A).md`](../../agents/10-connected-tools-a2a/MS%20Fabric%20-%20Documentation%20Agent%20(A2A).md)

---

## 📋 Registration Workflow

The registration workflow is a five-agent sequence. The Orchestrator delegates to the Validation Agent first; subsequent steps follow automatically.

```mermaid
flowchart LR
    U(["👤 User\nRegister intent"])
    DPA["🧠 Orchestrator"]
    DOC["📖 Documentation\nAgent"]
    DVA["✅ Validation\nAgent"]
    PAY["🔧 Payload\nAgent"]
    UPS["💾 Upsert\nAgent"]
    NOT["📢 Notification\nAgent"]

    U --> DPA
    DPA -->|"fabric_response"| DOC
    DOC -->|"contract"| DVA
    DVA -->|"dataverse_validation_result"| PAY
    PAY -->|"compiled_payload"| UPS
    UPS -->|"notification_payload"| NOT
    PAY -->|"fallback_payload\non error"| NOT
    NOT -->|"Teams DM"| U

    classDef orch fill:#1a3a5c,stroke:#4a9eff,color:#fff
    classDef a2a fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef reg fill:#5c3d1a,stroke:#ffaa4a,color:#fff

    class DPA orch
    class DOC a2a
    class DVA,PAY,UPS,NOT reg
```

---

### ✅ Dataverse Validation Agent

**Type:** Child | **ID:** `Agent` | **MCP Access:** Dataverse MCP (read-only)

The first step in the registration workflow. Validates the Documentation Agent contract for Dataverse readiness:

1. Queries `fvsd_dataproduct` to determine create vs. update
2. Presents the outcome to the user and requires explicit confirmation on update paths
3. Resolves Business Owner, Technical Owner, and Data Steward to Dataverse GUIDs via `systemuser` queries
4. Emits `dataverse_validation_result` with exact `@odata.bind` strings for the Payload Agent

**Source file:** [`agents/20-registration/Dataverse Validation Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Validation%20Agent%20(Child%20Agent).md)

---

### 🔧 Dataverse Payload Agent

**Type:** Child | **ID:** `Agent_OL_` | **MCP Access:** None

A pure compiler — no tool access. Takes the `fabric_response` and the `dataverse_validation_result` and assembles a deterministic `compiled_payload`. Responsible for:

- Field mapping from `fabric_response` content to `fvsd_` Dataverse fields
- Generating `fvsd_enduserdescription` and `fvsd_technicaldescription` narratives
- DAX expression sanitization into `fvsd_expression`
- Semantic model source normalization into `fvsd_semanticmodel`
- Enforcing `statuscode` from the validated action

Does **not** perform existence checks, role resolution, or Dataverse queries — those are owned by the Validation Agent.

**Source file:** [`agents/20-registration/Dataverse Payload Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Payload%20Agent%20(Child%20Agent).md)

---

### 💾 Dataverse Upsert Agent

**Type:** Child | **ID:** `Agent_U1P` | **MCP Access:** Power Apps MCP

Executes the actual write using `invoke_data_entry` via Power Apps MCP against `fvsd_dataproduct`. After a successful upsert, calls `log_for_review` — using the Technical Owner from the payload as `logged_by` — to create a review task in the agent feed. Emits `upsert_result` and `notification_payload` on every terminal path.

| 🛠️ Operation | When |
|---|---|
| `invoke_data_entry` | Every execution — create or update |
| `log_for_review` | After successful upsert, when review is requested |

**Source file:** [`agents/20-registration/Dataverse Upsert Agent (Child Agent).md`](../../agents/20-registration/Dataverse%20Upsert%20Agent%20(Child%20Agent).md)

---

### 📢 Notification Agent

**Type:** Child | **ID:** `Agent_MYS` | **MCP Access:** Teams MCP

The notification sink for all child agent outputs. Accepts four payload types and routes each to Teams DM or inline chat. Does **not** create Power Apps review tasks — that responsibility now belongs to the Upsert Agent via `log_for_review`.

```mermaid
flowchart LR
    NP["📦 Incoming\nPayload"]

    NP --> T{"🚦 Type\nRouting"}
    T -->|"notification"| ST{"Status"}
    ST -->|"success / info"| DM1["💬 Teams DM\n✅ Standard"]
    ST -->|"warning / failure"| DM2["💬 Teams DM\n⚠️ Escalated"]
    T -->|"fallback"| DM3["💬 Teams DM\nor Inline Chat\n❌ Fallback"]
    T -->|"review_request"| DM4["💬 Teams DM\nor Inline Chat\n📝 Narrative"]
    T -->|"audit_event"| IC["💬 Inline Chat\nAudit record"]

    DM1 --> DR["✅ delivery_result"]
    DM2 --> DR
    DM3 --> DR
    DM4 --> DR
    IC --> DR

    classDef input fill:#1a3a5c,stroke:#4a9eff,color:#fff
    classDef route fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    classDef sink fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef output fill:#2d2d2d,stroke:#888,color:#fff

    class NP input
    class T,ST route
    class DM1,DM2,DM3,DM4,IC sink
    class DR output
```

**Source file:** [`agents/20-registration/Notification Agent (Child Agent).md`](../../agents/20-registration/Notification%20Agent%20(Child%20Agent).md)

---

## 📤 Publishing & Cataloging

### 📊 Power BI Model Publishing Agent

**Type:** Child | **ID:** `Agent_PlM` | **MCP Access:** Power BI MCP

Manages controlled deployment and promotion of Power BI semantic models. Activated only after the Data Catalog Agent provides validated Data Products details. Uses Dataverse metadata — not Fabric queries — to confirm readiness before deployment.

---

### 🏷️ Enterprise Catalog Agent

**Type:** Child | **ID:** `Agent_vOu` | **MCP Access:** Purview MCP / Graph API, Dataverse MCP (read-only)

Manages the Microsoft Purview Enterprise Catalog. Supports browsing, creating new Purview items from validated Data Products records, and updating Purview items using Data Products metadata. Disambiguates when user language could refer to the FVSD Data Products Catalog (Dataverse) vs. the Enterprise Catalog (Purview).

---

## 🔍 Discovery

### 🗂️ Data Catalog Agent

**Type:** Child | **ID:** `Agent_6Ss` | **MCP Access:** Dataverse MCP (read-only)

Read-only discovery agent for the FVSD Data Products Catalog. Supports listing, filtering, and retrieving governance attributes. Disambiguates when user language could mean the Enterprise Catalog (Purview).

**Allowed tables:** `fvsd_dataproduct`, `systemuser`

---

## 🔗 See Also

- [Agent Registry](../architecture/agent-registry.md) — Full inventory with MCP tools and constitutional limits
- [System Architecture](../architecture/README.md) — Topology diagrams and orchestration flows
- [Contracts Reference](../contracts/README.md) — All payload schemas
