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

## 👥 Who This Is For

**Primary audience:** Architects and data leaders exploring governance-aligned agent orchestration in Microsoft 365 ecosystems.

**Secondary audience:** Practitioners looking for patterns they can adapt — even outside education. The constitutional instruction model, contract-first handoffs, and the strict separation between deciding and writing are applicable to any Copilot Studio multi-agent system.

> If you work with Fabric, Dataverse, or Copilot Studio and care about audit trails, FOIP-like constraints, or governed self-service — this repo is for you.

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

> Every agent has a single, narrow responsibility and a stable identifier. No agent both decides and writes.

| Agent | ID | Type | Platform | Primary Role |
|---|---|---|---|---|
| 🧠 **FVSD Data Product Agent** | — | Orchestrator | M365 Copilot | Routes user intent and delegates to child agents |
| 📖 **FVSD Analytics Documentation Agent** | — | Connected Tool | Fabric MCP (A2A) | Supplies authoritative Fabric semantic model documentation |
| ✅ **Dataverse Validation Agent** | `Agent` | Child | Copilot | Determines create vs. update; resolves governance roles via Dataverse read |
| 🔧 **Dataverse Payload Agent** | `Agent_OL_` | Child | Copilot | Compiles validated Fabric contract into `compiled_payload` for Dataverse write |
| 💾 **Dataverse Upsert Agent** | `Agent_U1P` | Child | Copilot | Executes `create` / `update` on `fvsd_dataproduct` via Power Apps MCP |
| 📢 **Notification Agent** | `Agent_MYS` | Child | Copilot | Delivers Teams notifications; routes to DM or inline chat |
| 📊 **Power BI Model Publishing Agent** | `Agent_PlM` | Child | Copilot | Publishes and promotes Power BI semantic models |
| 🏷️ **Enterprise Catalog Agent** | `Agent_vOu` | Child | Copilot | Views, adds, and updates Purview Enterprise Catalog entries |
| 🗂️ **Data Catalog Agent** | `Agent_6Ss` | Child | Copilot | Browses and searches the FVSD Data Products Catalog (read-only) |

> 🚫 **Retired:** Lineage Explorer Agent, Analytics Coach, and Model Validator Agent have been retired. Documentation, lineage, and validation queries now route through the **FVSD Analytics Documentation Agent**.
> 📊 **FVSD Analytics Agent** is documented separately — it operates as a standalone A2A agent and is not part of the Data Product Agent workflow.

---

## 🔗 How a Registration Works — An Example

A governance-aligned registration follows a strict contract chain. No agent invents data — each one processes only what the previous agent produced.

| Step | Agent | Produces | Reference |
|---|---|---|---|
| 1 | 📖 Documentation Agent | `fabric_response` — authoritative Fabric metadata | [Contract →](docs/contracts/fabric-output-contract.md) |
| 2 | ✅ Validation Agent | `dataverse_validation_result` — create vs. update decision + resolved governance bindings | [Contracts →](docs/contracts/README.md) |
| 3 | 🔧 Payload Agent | `compiled_payload` — deterministic Dataverse write package | [Contracts →](docs/contracts/README.md) |
| 4 | 💾 Upsert Agent | `upsert_result` + `notification_payload` — confirmed write + notification trigger | [Schema →](schemas/notification_payload.schema.json) |
| 5 | 📢 Notification Agent | `delivery_result` — Teams DM or inline chat confirmation | [Schema →](schemas/delivery_result.schema.json) |

If any step cannot produce a valid output, it emits a [`fallback_payload`](schemas/fallback_payload.schema.json) and routes directly to the Notification Agent — skipping all remaining steps.

> Full payload schemas live in [`schemas/`](schemas/) and narrative contract references live in [`docs/contracts/`](docs/contracts/).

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
│   │   ├── notification-payloads.md           ← All notification payload schemas
│   │   └── example-trace.md                   ← End-to-end registration trace with illustrative payloads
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
│   ├── fabric_response.schema.json
│   ├── dataverse_validation_result.schema.json
│   ├── compiled_payload.schema.json
│   ├── upsert_result.schema.json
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
| 🔍 End-to-end registration trace | [docs/contracts/example-trace.md](docs/contracts/example-trace.md) |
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

**These articles connect to this repo in a direct line:**

- **"The Measure Illusion"** → why `fvsd_dataproduct` exists as a governed catalog table, not a reporting-layer artifact
- **"Stop Writing Documentation. Start Extracting It."** → why the FVSD Analytics Documentation Agent queries Fabric directly as an A2A connected tool, rather than maintaining a separate knowledge base
- **"The Moment Trust Breaks"** → why FOIP alignment and audit traceability are encoded as constitutional agent constraints, not policy slides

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

## 🧩 Portable Patterns

This repo is built for FVSD, but the patterns here are not. If you are building governed agentic systems in any Microsoft 365 environment, these are worth adapting:

- **Orchestrator with no tool access** — the parent agent only routes; it cannot query, write, or act. All capability lives in scoped child agents.
- **Documentation agent as semantic source of truth** — one authoritative agent queries the system of record; nothing downstream invents or re-interprets data.
- **Contract-first handoffs** — every agent-to-agent transition is a typed, schema-validated payload. No free-form instructions cross agent boundaries.
- **Constitutional instructions** — non-negotiable rules are declared in a dedicated layer that overrides all other agent instructions, including user prompts.
- **JSON Schema for payload validation** — notification and delivery contracts are published as Draft 2020-12 schemas, keeping tooling and documentation in sync.

---

## 🗺️ Roadmap

This repository is a living system. Planned for future iterations:

- Complete instruction files for the Data Catalog Agent and Power BI Publishing Agent (currently placeholders in `agents/30-discovery-analysis/` and `agents/40-publishing-cataloging/`)
- Expand example payloads and an end-to-end trace — from user prompt through `delivery_result`
- Add failure-path narratives: what happens when validation fails, when the upsert is rejected, or when notification delivery falls back to inline chat

> Feedback and questions are welcome. This repo supports **[The Decision Engine](https://medium.com/the-decision-engine)** — a publication about governance-aligned data product architecture.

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
