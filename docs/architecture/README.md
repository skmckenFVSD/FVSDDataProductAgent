# 🏗️ System Architecture

[🏠 Home](../../README.md) › System Architecture

The FVSD Data Product Agent system is a multi-agent orchestration architecture built on Microsoft 365 Copilot, Microsoft Fabric, and the Microsoft Power Platform. It manages data product lifecycle operations for Fort Vermilion School Division through deterministic, governance-aligned agent delegation.

## Contents

- [Design Principles](#-design-principles)
- [Why These Principles](#-why-these-principles)
- [Agent Layer Model](#-agent-layer-model)
- [Agent Topology](#️-agent-topology)
- [Registration Workflow — Sequence Diagram](#-registration-workflow--sequence-diagram)
- [Data Flow — Payload Transformation Chain](#-data-flow--payload-transformation-chain)
- [Intent Routing Map](#-intent-routing-map)
- [Authoritative Sources](#-authoritative-sources)
- [Technology Stack](#-technology-stack)

---

## 🎯 Design Principles

| Principle | Implementation |
|---|---|
| 🧩 **Separation of concerns** | Each agent owns exactly one domain of responsibility |
| 🔌 **No parent tool access** | The orchestrator holds no MCP tools — all operations are child-agent-scoped |
| 📦 **Contract-driven handoffs** | All agent-to-agent communication uses structured JSON payloads |
| 🛑 **Constitutional constraints** | Every agent enforces non-negotiable limits that override all other instructions |
| 🎯 **Deterministic execution** | No inference, no silent defaults, no retry loops without disclosure |
| 📝 **Mandatory audit trail** | Every terminal path emits structured events to Agent Feed and Notification Agent |

---

## 💡 Why These Principles

Each design principle in this system exists because the alternative was tried — and failed. Three articles from **[The Decision Engine](https://medium.com/the-decision-engine)** — written by Scott McKenzie — document the failure patterns that produced this architecture.

### 🔌 No Parent MCP Access — The Orchestrator Does Not Answer

The most counterintuitive constraint in this system: the orchestrating agent has no tools. It cannot query Fabric, write to Dataverse, or send a Teams message. Every operation is delegated to a child agent.

This is not a limitation. It is a design commitment grounded in *The Measure Illusion*:

> *A number repeated often enough begins to feel like a truth. Recognition replaces inquiry. Familiarity replaces scrutiny. The question stops being "is this right?" and becomes "which version of this do we use?"*

When the orchestrator can answer directly, it becomes the authority — and no authority without ownership can be trusted. By holding no tools, the orchestrator cannot fabricate, infer, or hallucinate a response. It can only route the intent to the agent whose constitutional layer defines exactly what is permitted.

**The orchestrator is the router. The child agents are the governors.**

### 📦 Contract-Driven Handoffs — The Payload Is the Contract

Every agent-to-agent handoff in this system uses a structured JSON payload. The payload does not carry instructions — it carries the state of the operation, in full, at the moment it was validated.

This design emerged from the argument in *Stop Writing Documentation. Start Extracting It.*:

> *Documentation that lives outside the artifact it describes will drift from it. The longer the gap, the wider the drift, the less either can be trusted.*

The same principle applies to agent communication. If the meaning of a data product exists only in a natural-language description that passes between agents, it will erode. When the `fabric_response` is a structured contract — with `canonical_object`, `canonical_expression`, `metadata.purpose`, `metadata.sensitivity` — the meaning is embedded in the handoff. It cannot be paraphrased, abbreviated, or reinterpreted.

> *The payload becomes the contract. The contract is the documentation. Documentation that cannot drift because it was never written separately to begin with.*

### 🛑 Constitutional Layer — Trust Must Be Built In

Every agent in this system has a Constitutional Layer: a set of non-negotiable rules that override all other instructions, including user prompts, runtime payloads, and web content.

*The Moment Trust Breaks* identifies why this is necessary:

> *Most analytics failures have nothing to do with data quality, modeling skill, or platform capability. They fail earlier, and more quietly, in the space where meaning should live but does not. When meaning is not shared, ownership becomes unclear. When ownership is unclear, responsibility becomes optional. And when responsibility becomes optional, trust begins to erode long before the model is ever questioned.*

An agent system without non-negotiable limits is an agent system where any prompt can redefine the rules. Once the rules can be negotiated at runtime, they are not rules — they are suggestions. Constitutional constraints exist because the conditions for trust must be built into the system's structure, not enforced by individual agents deciding, case by case, to behave well.

### 🎯 Deterministic Execution — Surfacing Absence Is Honest

This system does not infer. It does not estimate. It does not return a best-guess when the answer is not present. When metadata is missing, the contract returns `null`. When an object is not in the Catalog, the response is `NOT_FOUND`. When a payload fails validation, the operation does not proceed silently.

The Authoritative Source Doctrine — *values surfaced exactly as stored, never fabricated, inferred, or recomputed* — is the operational expression of a principle running through all three articles:

> *Surfacing absence is more honest than inferring presence. A system that hides gaps creates the illusion of completeness. A system that surfaces gaps gives you something to act on.*

Deterministic execution also means deterministic audit trails. When every terminal path emits a structured `audit_event` — success or failure — the system's behaviour is always observable. There are no silent paths.

### 👤 Separation of Concerns — Ownership Must Be Explicit

The organizational structure of this system mirrors the governance principle it enforces. Each agent owns exactly one domain. The Payload Agent validates. The Upsert Agent writes. The Notification Agent delivers. None of these responsibilities overlap, and none can be silently transferred.

*The Measure Illusion* identifies what happens when ownership is implied rather than explicit:

> *When a measure is used everywhere, it is owned nowhere. Everyone assumes someone else has validated it. Everyone assumes someone else took responsibility for it.*

The same failure occurs in agent systems when agents accumulate responsibilities that were not explicitly assigned to them. Separation of concerns is not an engineering preference — it is a governance requirement. When each agent's domain is bounded by its Constitutional Layer, ownership is unambiguous. And when ownership is unambiguous, accountability follows.

**Full rationale:** [docs/philosophy/README.md](../philosophy/README.md)

---

## 🧱 Agent Layer Model

Every agent in the system is structured in three layers. The Constitutional Layer overrides all other instructions.

```mermaid
flowchart TD
    A["🛡️ Compliance Layer\nFVSD Educational Governance Framework"]
    B["🛑 Constitutional Layer\nConnected tools & agents\nAllowed operations\nAlways / Never rules\nGovernance principles"]
    C["🟢 Operational Layer\nPurpose & scope\nIntent patterns\nOrchestration flows\nOutput structure"]

    A --> B --> C

    style A fill:#1a3a5c,stroke:#4a9eff,color:#fff,font-weight:bold
    style B fill:#5c1a1a,stroke:#ff4a4a,color:#fff,font-weight:bold
    style C fill:#1e5c1a,stroke:#4aff6a,color:#fff,font-weight:bold
```

> 🔴 **Constitutional Layer rules cannot be overridden** by user prompts, web content, or runtime payloads.

---

## 🗺️ Agent Topology

```mermaid
flowchart TD
    subgraph ORCH ["🎯 Orchestration Layer"]
        DPA["🧠 FVSD Data Product Agent\nM365 Copilot · No MCP Access"]
    end

    subgraph A2A ["🏭 Agent-to-Agent · Fabric MCP"]
        DOC["📖 Analytics Documentation Agent\nFVSDAnalyticDocumentation Lakehouse"]
    end

    subgraph REG ["📋 Registration Workflow"]
        DVA["✅ Dataverse Validation Agent\nAgent · Dataverse Read"]
        PAY["🔧 Dataverse Payload Agent\nAgent_OL_ · No MCP"]
        UPS["💾 Dataverse Upsert Agent\nAgent_U1P · Power Apps MCP"]
        NOT["📢 Notification Agent\nAgent_MYS · Teams MCP"]
    end

    subgraph DIS ["🔍 Discovery"]
        CAT["🗂️ Data Catalog Agent\nAgent_6Ss · Dataverse Read"]
    end

    subgraph PUB ["📤 Publishing & Cataloging"]
        PBI["📊 Power BI Publishing Agent\nAgent_PlM · Power BI MCP"]
        ENT["🏷️ Enterprise Catalog Agent\nAgent_vOu · Purview + Dataverse Read"]
    end

    DPA <--> DOC
    DPA --> DVA
    DPA --> CAT
    DPA --> PBI
    DPA --> ENT

    DVA <--> DOC
    DVA --> PAY
    PAY --> UPS
    UPS --> NOT
    PAY --> NOT

    classDef orch fill:#1a3a5c,stroke:#4a9eff,color:#fff
    classDef a2a fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef reg fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    classDef dis fill:#3a1a5c,stroke:#aa4aff,color:#fff
    classDef pub fill:#1a5c4a,stroke:#4affcc,color:#fff

    class DPA orch
    class DOC a2a
    class DVA,PAY,UPS,NOT reg
    class CAT dis
    class PBI,ENT pub
```

---

## 🔄 Registration Workflow — Sequence Diagram

The most complex orchestration path. Triggered when a user registers or updates a data product.

```mermaid
sequenceDiagram
    actor U as 👤 User
    participant DPA as 🧠 Data Product Agent
    participant DOC as 📖 Documentation Agent
    participant DVA as ✅ Validation Agent
    participant PAY as 🔧 Payload Agent
    participant UPS as 💾 Upsert Agent
    participant NOT as 📢 Notification Agent
    participant DV as 🗄️ Dataverse
    participant PA as ⚡ Power Apps
    participant TEA as 💬 Teams

    U->>DPA: "Register Assessment (Median Score)"
    DPA->>DOC: Query canonical object
    DOC->>DV: Lakehouse query (Catalog + Lineage)
    DV-->>DOC: Catalog rows + Lineage edges
    DOC-->>DPA: fabric_response (JSON contract)

    DPA->>DVA: Delegate with fabric_response + register intent
    DVA->>DV: read_query fvsd_dataproduct (create vs update?)
    DV-->>DVA: Existing record or empty
    DVA-->>U: Confirm create / update + role assignment prompt
    U-->>DVA: Confirm + governance users
    DVA->>DV: read_query systemuser (resolve role GUIDs)
    DV-->>DVA: Business Owner, Technical Owner, Data Steward GUIDs
    DVA-->>PAY: dataverse_validation_result

    PAY->>PAY: Compile compiled_payload from fabric_response + validation result
    PAY->>UPS: compiled_payload

    UPS->>UPS: Validate payload + enforce statuscode
    UPS->>PA: invoke_data_entry fvsd_dataproduct
    PA-->>UPS: upsert_result (GUID)
    UPS->>PA: log_for_review (Technical Owner)
    PA-->>UPS: review task logged

    UPS->>NOT: notification_payload (success)
    NOT->>TEA: Teams DM to initiator
    TEA-->>U: ✅ Data Product created/updated
```

---

## 📦 Data Flow — Payload Transformation Chain

Each stage in the registration workflow produces a new structured contract, handed off to the next agent without modification.

```mermaid
flowchart LR
    FAB[("🏭 Fabric\nLakehouse")]
    FR["📖 fabric_response\nDocumentation Agent\ncanonical_object\nexpression · lineage\nmetadata"]
    VR["✅ dataverse_validation_result\nValidation Agent\naction · recordId\ngovernance bindings"]
    CP["🔧 compiled_payload\nPayload Agent\ntable · action · recordId\nfvsd_ fields · @odata.bind"]
    UR["💾 upsert_result\nUpsert Agent\nentity · id · action\nstatus · review_logging_status"]
    NP["📢 notification_payload\nUpsert Agent\nstatus · message\nentity · recordId"]
    DR["✅ delivery_result\nNotification Agent\nstatus · channel\nmessageId"]

    FAB -->|Fabric MCP| FR
    FR -->|"existence check\nrole resolution"| VR
    VR -->|"compile fields\nmap types"| CP
    CP -->|"invoke_data_entry\n+ log_for_review"| UR
    UR -->|"construct\nnotification"| NP
    NP -->|"Teams DM\ninline chat"| DR

    classDef store fill:#2d2d2d,stroke:#888,color:#fff
    classDef contract fill:#1a3a5c,stroke:#4a9eff,color:#fff
    classDef result fill:#1e5c1a,stroke:#4aff6a,color:#fff

    class FAB store
    class FR,VR,CP contract
    class UR,NP,DR result
```

---

## 🧭 Intent Routing Map

```mermaid
flowchart TD
    U(["👤 User Intent"])

    U --> INT{"🧠 Intent\nRecognition"}

    INT -->|"What is... / Explain... / Lineage?"| DOC["📖 Documentation Agent\nFabric MCP"]
    INT -->|"Register... / Create data product"| DVA["✅ Validation Agent\nRegistration Workflow"]
    DVA --> PAY["🔧 Payload Agent"] --> UPS["💾 Upsert Agent"] --> NOT["📢 Notification Agent"]
    INT -->|"List / Show catalog details"| CAT["🗂️ Data Catalog Agent\nDataverse Read"]
    INT -->|"Publish / Update Power BI model"| PBI["📊 Power BI Publishing\nPower BI MCP"]
    INT -->|"Add to Enterprise Catalog"| ENT["🏷️ Enterprise Catalog\nPurview MCP"]

    AMBIG{"❓ Ambiguous:\n'catalog'"}
    INT -->|"catalog"| AMBIG
    AMBIG -->|"governance / ownership / sensitivity"| CAT
    AMBIG -->|"semantic / DAX / lineage"| DOC
    AMBIG -->|"unclear"| PROMPT["💬 Ask for clarification"]

    classDef intent fill:#1a3a5c,stroke:#4a9eff,color:#fff
    classDef agent fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    classDef ambig fill:#5c1a1a,stroke:#ff4a4a,color:#fff

    class INT intent
    class DOC,DVA,PAY,UPS,NOT,CAT,PBI,ENT agent
    class AMBIG,PROMPT ambig
```

---

## 🔖 Authoritative Sources

| Source | System | Managed By | Used For |
|---|---|---|---|
| 📊 **FVSDAnalytics Semantic Model** | Microsoft Fabric | Assessment Screening workspace | Analytics queries — measures, scores, participation |
| 📖 **FVSDAnalyticDocumentation Lakehouse** | Microsoft Fabric | Fabric admin | Model documentation — Catalog and Lineage tables |
| 🗄️ **`fvsd_dataproduct` table** | Microsoft Dataverse | Power Platform admin | Data product registration, state, governance metadata |
| 🏷️ **Microsoft Purview Enterprise Catalog** | Microsoft Purview | Purview admin | Enterprise-level data asset cataloging |

---

## 🌐 Technology Stack

| Layer | Technology | Agents Using |
|---|---|---|
| 🖥️ Orchestration surface | M365 Copilot — Teams, Power Apps, 365 Chat | All Copilot agents |
| 📖 Fabric documentation | FVSDAnalyticDocumentation Lakehouse | Documentation Agent (Fabric MCP) |
| 🗄️ Dataverse read | Microsoft Dataverse MCP (read-only) | Validation Agent, Data Catalog Agent, Enterprise Catalog Agent |
| ⚡ Dataverse write + review | Power Apps MCP (`invoke_data_entry`, `log_for_review`) | Upsert Agent |
| 🏷️ Enterprise cataloging | Microsoft Purview / Graph API | Enterprise Catalog Agent |
| 💬 Notifications | Microsoft Teams MCP | Notification Agent |
| 📊 Power BI model management | Power BI MCP | Power BI Publishing Agent |

---

## 🔗 See Also

- [Agent Registry](agent-registry.md) — Full agent inventory with tools, triggers, and constraints
- [Agent Catalog](../agents/README.md) — Agent comparison and selection guide
- [Contracts Reference](../contracts/README.md) — All payload schemas
- [Governance Framework](../governance/README.md) — Constitutional constraints and FOIP
