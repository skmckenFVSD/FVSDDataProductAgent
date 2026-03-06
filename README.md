# FVSD Data Product Agent

> Governance-aligned agentic orchestration for data product lifecycle management across Microsoft Fabric, Dataverse, Power BI, and Microsoft Purview — built exclusively for Fort Vermilion School Division.

---

## 🧭 Overview

The **FVSD Data Product Agent** is an M365 Copilot orchestrator that manages the full lifecycle of FVSD data products. It operates as a **pure routing and orchestration layer** — it holds no direct tool access, performs no schema operations, and executes no writes. All work is delegated to a set of seven specialized child agents and one connected Fabric tool, each operating within strict constitutional boundaries under the **FVSD Educational Governance Framework**.

| Characteristic | Description |
|---|---|
| 🎯 **Intent-driven routing** | Recognizes user intent and routes to the correct child agent or Fabric connected tool |
| 🔄 **Deterministic orchestration** | Contract payloads pass between agents without modification |
| 📝 **Full audit traceability** | Every action is logged through child agent execution chains |
| 🔐 **FOIP-aligned** | Sensitive data is protected at every lifecycle stage |
| 🔌 **No direct MCP access** | The parent agent has zero direct tool access — all MCP is child-agent-scoped |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    U(["👤 User"])

    subgraph ORC ["🎯 Orchestrator"]
        DPA["🧠 FVSD Data Product Agent\nM365 Copilot · No MCP Access"]
    end

    subgraph FAB ["🏭 Fabric Connected Tool  ·  A2A"]
        DOC["📖 Analytics Documentation Agent\nFVSDAnalyticDocumentation Lakehouse"]
    end

    subgraph REG ["📋 Registration Workflow"]
        direction LR
        VAL["✅ Validation Agent\nAgent"]
        PAY["🔧 Payload Agent\nAgent_OL_"]
        UPS["💾 Upsert Agent\nAgent_U1P"]
        NOT["📢 Notification Agent\nAgent_MYS"]
        VAL -->|dataverse_validation_result| PAY
        PAY -->|compiled_payload| UPS
        UPS -->|notification_payload| NOT
        PAY -->|fallback_payload| NOT
    end

    subgraph DIS ["🔍 Discovery"]
        CAT["🗂️ Data Catalog\nAgent_6Ss"]
    end

    subgraph PUB ["📤 Publishing & Cataloging"]
        direction LR
        PBI["📊 Power BI Publishing\nAgent_PlM"]
        ENT["🏷️ Enterprise Catalog\nAgent_vOu"]
    end

    U -->|prompt| DPA
    DPA <-->|"fabric_response / query"| DOC
    DPA -->|"register intent"| VAL
    VAL <-->|"contract request / response"| DOC
    DPA -->|"catalog intent"| CAT
    DPA -->|"publish intent"| PBI
    DPA -->|"enterprise intent"| ENT
    NOT -->|"Teams DM"| U

    classDef orch fill:#1a3a5c,stroke:#4a9eff,color:#fff,font-weight:bold
    classDef fabric fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef reg fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    classDef dis fill:#3a1a5c,stroke:#aa4aff,color:#fff
    classDef pub fill:#1a5c4a,stroke:#4affcc,color:#fff

    class DPA orch
    class DOC fabric
    class VAL,PAY,UPS,NOT reg
    class CAT dis
    class PBI,ENT pub
```

---

## 🗺️ Agent Registry

| Agent | ID | Type | Platform | Primary Role |
|---|---|---|---|---|
| 🧠 **FVSD Data Product Agent** | — | Orchestrator | M365 Copilot | Intent recognition and child agent delegation |
| 📖 **FVSD Analytics Documentation Agent** | — | Connected Tool | Fabric MCP (A2A) | Authoritative Fabric semantic model documentation source |
| ✅ **Dataverse Validation Agent** | `Agent` | Child | Copilot | Determines create vs. update; resolves governance roles via Dataverse read |
| 🔧 **Dataverse Payload Agent** | `Agent_OL_` | Child | Copilot | Compiles validated Fabric contract into `compiled_payload` for Dataverse write |
| 💾 **Dataverse Upsert Agent** | `Agent_U1P` | Child | Copilot | Executes `create` / `update` on `fvsd_dataproduct` via Power Apps MCP |
| 📢 **Notification Agent** | `Agent_MYS` | Child | Copilot | Delivers Teams notifications; routes to DM or inline chat |
| 📊 **Power BI Model Publishing Agent** | `Agent_PlM` | Child | Copilot | Publishes and promotes Power BI semantic models |
| 🏷️ **Enterprise Catalog Agent** | `Agent_vOu` | Child | Copilot | Views, adds, and updates Purview Enterprise Catalog entries |
| 🗂️ **Data Catalog Agent** | `Agent_6Ss` | Child | Copilot | Read-only browsing and search of FVSD Data Products Catalog |

> 🚫 **Retired:** Lineage Explorer Agent, Analytics Coach, and Model Validator Agent have been retired. Documentation, lineage, and validation queries now route through the **FVSD Analytics Documentation Agent**.
> 📊 **FVSD Analytics Agent** is documented separately — it operates as a standalone A2A agent and is not part of the Data Product Agent workflow.

---

## 🔄 Data Product Lifecycle

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Draft : create_row\n(Upsert Agent)
    Draft --> InReview : update_row\n(Upsert Agent)
    InReview --> Reviewed : Data Steward\napproval
    Reviewed --> Deployed : Power BI publish\nor Purview catalog

    Draft : 📝 Draft\nstatuscode = 1
    InReview : 🔍 In Review\nstatuscode = 102370001
    Reviewed : ✅ Reviewed\nstatuscode = 102370002
    Deployed : 🚀 Deployed\nstatuscode = 102370003
```

---

## 🗂️ Repository Structure

```
FVSD Data Product Agent (Documentation)/
│
├── 📄 README.md                               ← You are here
├── 📄 CONTRIBUTING.md                         ← Maintenance and update guidelines
│
├── 📁 docs/
│   ├── 🏗️ architecture/
│   │   ├── README.md                          ← Full system architecture narrative
│   │   └── agent-registry.md                  ← Detailed agent inventory
│   │
│   ├── 🤖 agents/
│   │   └── README.md                          ← Agent catalog and comparison
│   │
│   ├── 📋 contracts/
│   │   ├── README.md                          ← Contract design overview
│   │   ├── fabric-output-contract.md          ← Documentation Agent output schema
│   │   └── notification-payloads.md           ← All notification payload schemas
│   │
│   ├── 🛡️ governance/
│   │   ├── README.md                          ← Governance framework overview
│   │   ├── foip-compliance.md                 ← FOIP stewardship rules
│   │   └── audit-framework.md                 ← Audit architecture and traceability
│   │
│   ├── 📖 philosophy/
│   │   └── README.md                          ← Design rationale and The Decision Engine articles
│   │
│   └── 🗄️ data-model/
│       ├── README.md                          ← Data model overview
│       ├── dataverse-schema.md                ← fvsd_dataproduct table reference
│       └── fabric-lakehouse-schema.md         ← Catalog and Lineage table schemas
│
├── 📁 schemas/                                ← JSON Schema Draft 2020-12
│   ├── notification_payload.schema.json
│   ├── fallback_payload.schema.json
│   ├── review_request.schema.json
│   ├── audit_event.schema.json
│   └── delivery_result.schema.json
│
└── 📁 agents/                                 ← Canonical agent instruction files
    ├── 00-orchestrator/
    │   └── FVSD Data Product Agent.md
    ├── 10-connected-tools-a2a/
    │   └── MS Fabric - Documentation Agent (A2A).md
    ├── 20-registration/
    │   ├── Dataverse Validation Agent (Child Agent).md
    │   ├── Dataverse Payload Agent (Child Agent).md
    │   ├── Dataverse Upsert Agent (Child Agent).md
    │   └── Notification Agent (Child Agent).md
    ├── 30-discovery-analysis/
    │   └── (Data Catalog Agent — instructions pending)
    ├── 40-publishing-cataloging/
    │   └── (Power BI Publishing + Enterprise Catalog — instructions pending)
    └── 90-shared/
        └── Agent Intent Statements.md
```

---

## 🔗 Quick Navigation

| Topic | Link |
|---|---|
| 📖 Philosophy and design rationale | [docs/philosophy/README.md](docs/philosophy/README.md) |
| 🏗️ System architecture and data flow | [docs/architecture/README.md](docs/architecture/README.md) |
| 🗺️ Full agent inventory with tools and triggers | [docs/architecture/agent-registry.md](docs/architecture/agent-registry.md) |
| 🤖 Agent catalog and comparison | [docs/agents/README.md](docs/agents/README.md) |
| 📋 Payload and contract schemas | [docs/contracts/README.md](docs/contracts/README.md) |
| 🛡️ Governance framework | [docs/governance/README.md](docs/governance/README.md) |
| 🔐 FOIP compliance | [docs/governance/foip-compliance.md](docs/governance/foip-compliance.md) |
| 📝 Audit architecture | [docs/governance/audit-framework.md](docs/governance/audit-framework.md) |
| 🗄️ Dataverse data model | [docs/data-model/dataverse-schema.md](docs/data-model/dataverse-schema.md) |
| 🏭 Fabric Lakehouse schema | [docs/data-model/fabric-lakehouse-schema.md](docs/data-model/fabric-lakehouse-schema.md) |
| 📐 JSON schemas | [schemas/](schemas/) |

---

## 📖 Philosophy & Design Rationale

Three articles from **[The Decision Engine](https://medium.com/the-decision-engine)** — written by Scott McKenzie — form the philosophical foundation of this system. They answer not just *how* the system was built, but *why* it had to be built this way.

| Article | Core Insight |
|---|---|
| 🧠 **[The Measure Illusion](https://medium.com/the-decision-engine/the-measure-illusion-76174d543139)** — *Trusted Everywhere, Owned Nowhere* | Familiarity replaces understanding. Recognition replaces trust. A measure that is not defined, owned, and governed is not a KPI — it is a number being used before anyone has taken responsibility for it. |
| 🔄 **[Stop Writing Documentation. Start Extracting It.](https://medium.com/the-decision-engine/stop-writing-documentation-start-extracting-it-04dd1fc6d8ce)** | Documentation written separately from the system it describes is already drifting. The semantic model already holds the truth — logic, dependencies, lineage, meaning. None of it needs to be rewritten. It only needs to be revealed. |
| 🔒 **[The Moment Trust Breaks](https://medium.com/the-decision-engine/the-moment-trust-breaks)** — *Why Decisions Fail Before They Begin* | Most analytics failures have nothing to do with data quality or platform capability. They fail in the space where meaning should live but does not. Governance is not a constraint. It is the condition that makes self-service possible. |

> *Closed loop intelligence only becomes possible when the measures feeding decisions are governed, explainable, and trusted. Without that foundation, the loop never closes. It only repeats the same assumptions at greater speed.*

**Full rationale:** [docs/philosophy/README.md](docs/philosophy/README.md)

---

## 🛡️ Governance Framework

All agents operate under the **FVSD Educational Governance Framework**. Four core principles apply uniformly across every layer:

```mermaid
mindmap
  root(("🛡️ FVSD\nGovernance"))
    Transparency
      All actions traceable through child agent logs
      No silent operations or retries
      audit_event on every terminal path
    FOIP Stewardship
      No unaggregated student records
      Small group suppression n le 5
      PII redacted beyond intended recipients
    Model Integrity
      Fabric values surfaced never computed
      No fabrication or inference
      ASD enforced by Documentation Agent
    Audit Readiness
      correlationId chains all events
      Agent Feed is immutable append-only
      Deterministic execution paths
```

> Constitutional constraints in each agent **override all other instructions** and cannot be bypassed.

---

## 🌐 Technology Landscape

```mermaid
graph LR
    subgraph M365 ["☁️ Microsoft 365"]
        COP["🧠 M365 Copilot\nOrchestration Surface"]
        TEA["💬 Microsoft Teams\nNotifications · DM"]
        PA["⚡ Power Apps\nReview Tasks"]
    end

    subgraph FAB ["🏭 Microsoft Fabric"]
        ANL["📊 FVSDAnalytics\nSemantic Model"]
        DOC["📖 FVSDAnalyticDocumentation\nLakehouse"]
    end

    subgraph POW ["⚡ Power Platform"]
        DV["🗄️ Dataverse\nfvsd_dataproduct"]
        PBI["📊 Power BI\nSemantic Models"]
    end

    subgraph GOV ["🏛️ Microsoft Purview"]
        PUR["🏷️ Enterprise Catalog"]
    end

    COP --> FAB
    COP --> POW
    COP --> TEA
    COP --> PA
    COP --> PUR

    classDef m365 fill:#0078d4,stroke:#005a9e,color:#fff
    classDef fabric fill:#2d7d46,stroke:#1a5c32,color:#fff
    classDef power fill:#742774,stroke:#4a154b,color:#fff
    classDef purview fill:#d13438,stroke:#a02020,color:#fff

    class COP,TEA,PA m365
    class ANL,DOC fabric
    class DV,PBI power
    class PUR purview
```

---

*🏫 Exclusive to: Fort Vermilion School Division · Version: Orchestration Controller · Surfaces: M365 Copilot, Teams, Power Apps*
