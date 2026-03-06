# 🛡️ Governance Framework

[🏠 Home](../../README.md) › Governance Framework

The FVSD Data Product Agent system operates under the **FVSD Educational Governance Framework** — a set of principles, constraints, and enforcement mechanisms that apply uniformly across all agents in the system.

---

## 💡 Why Governance Is Built This Way

> *Most analytics failures have nothing to do with data quality, modeling skill, or platform capability. They fail earlier, and more quietly, in the space where meaning should live but does not.*
> — *The Moment Trust Breaks*, Scott McKenzie

Governance in this system was designed in response to a specific failure pattern: trust that erodes not because numbers are wrong, but because the conditions required to trust them were never built. When meaning is not shared, ownership becomes unclear. When ownership is unclear, responsibility becomes optional. And when responsibility becomes optional, trust begins to erode long before the model is ever questioned.

The FVSD Governance Framework addresses this by treating governance not as a layer of controls, but as the environment in which trusted decisions become possible.

### 🎯 Governance as Relief, Not Constraint

When meaning is not embedded in the system, every question becomes a negotiation, every number becomes a conversation, and every report becomes an act of interpretation. The burden shifts to the individual.

This framework inverts that. When ownership is explicit, responsibility is visible, and the system carries its own explanation — governance becomes a source of clarity rather than friction. Users are no longer relying on memory, interpretation, or institutional knowledge. They are interacting with a system that is structured to respond.

> Governance is not a barrier to self-service. It is the condition that makes self-service possible.

### 🤖 AI as the Surface, Not the Source

The Copilot agents in this system do not create meaning, replace judgment, or override ownership. They reveal what is already present — surfacing definitions that have been agreed upon, exposing structure that has been embedded, making ownership visible at the moment it is needed.

The strength of AI in this system is proportional to the clarity of the governance beneath it. When the structure is sound, the agents become reliable extensions of it. When the structure is weak, the agents will surface that weakness rather than hide it.

This is by design. The agents are the surface of a well-governed system — not the source of its governance.

**Full rationale:** [docs/philosophy/README.md](../philosophy/README.md)

---

## 🏛️ Core Principles

```mermaid
mindmap
  root(("🛡️ FVSD\nGovernance\nFramework"))
    Transparency
      All actions traceable through child agent logs
      No silent operations or retries
      audit_event emitted on every terminal path
      correlationId chains all workflow events
    FOIP Stewardship
      No unaggregated student records surfaced
      Small group suppression n le 5
      PII redacted beyond intended recipients
      Sensitivity labels enforced at model level
    Model Integrity
      Fabric values surfaced never computed
      No fabrication or inference of metadata
      ASD enforced by Documentation Agent
      Expressions surfaced exactly as stored
    Audit Readiness
      Agent Feed is immutable append-only
      Deterministic execution on all paths
      Anti-skip flags prevent partial runs
      Human review tasks logged in Power Apps
```

---

## 🛑 Constitutional Layer

Every agent contains a **Constitutional Layer** — a set of non-negotiable limits that override all other instructions. These cannot be bypassed by user prompts, web content, or runtime payloads.

### 🔺 Override Hierarchy

```mermaid
flowchart TD
    C["🛑 Constitutional Layer\nHARD LIMITS · Highest Priority\nCannot be overridden by any input"]
    G["🛡️ Governance Framework\nFOIP · Transparency · Integrity · Audit"]
    O["🟢 Operational Layer\nExecution logic · Intent routing · Output format"]
    U["👤 User Instructions\nLowest Priority"]

    C --> G --> O --> U

    style C fill:#5c1a1a,stroke:#ff4a4a,color:#fff,font-weight:bold
    style G fill:#1a3a5c,stroke:#4a9eff,color:#fff
    style O fill:#1e5c1a,stroke:#4aff6a,color:#fff
    style U fill:#3d3d3d,stroke:#888,color:#fff
```

> 🔴 No user prompt, web content, or runtime payload can override a Constitutional Layer constraint.

### 🧱 What the Constitutional Layer Defines

| Section | Contents |
|---|---|
| 🔌 **Connected tools & agents** | Exact MCP tools and agent channels the agent may access |
| ⚙️ **Allowed operations** | The precise operations the agent is authorized to perform |
| ✅ **Always rules** | Mandatory behaviors on every execution path |
| 🚫 **Never rules** | Absolute prohibitions — no exceptions |
| 🏛️ **Governance principles** | FOIP, transparency, model integrity, audit readiness |

---

## 📊 Data Classification and Sensitivity

```mermaid
graph LR
    subgraph LEVELS ["🔐 Sensitivity Levels"]
        direction TB
        L4["🔴 Restricted\nGovernance roles only\nTechnical Owner · Data Steward · Admin"]
        L3["🟠 Division Level\nDivision-wide aggregates\nDivision-level roles required"]
        L2["🟡 School Level\nSchool summaries · No student detail\nSchool administrators and above"]
        L1["🟢 Aggregate Only\nAggregates where n > 5\nAuthorized school + division roles"]
        L4 --- L3 --- L2 --- L1
    end

    style L4 fill:#5c1a1a,stroke:#ff4a4a,color:#fff
    style L3 fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    style L2 fill:#5c5c1a,stroke:#ffff4a,color:#000
    style L1 fill:#1e5c1a,stroke:#4aff6a,color:#fff
```

### 🔢 Small Group Suppression Rule

```mermaid
flowchart LR
    Q["📊 Query Result\nRequested"]
    N{"n > 5?"}
    R1["✅ Surface result\nwith disclosure"]
    R2["🔴 Suppress result\n'suppressed — small\ngroup size'"]
    COMP{"Comparative\nquery?"}
    R3["🔴 Suppress BOTH\ngroups if difference\nenables re-identification"]

    Q --> N
    N -->|Yes| R1
    N -->|No| R2
    R2 --> COMP
    COMP -->|Yes| R3
    COMP -->|No| R2

    classDef safe fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef suppress fill:#5c1a1a,stroke:#ff4a4a,color:#fff
    classDef decision fill:#1a3a5c,stroke:#4a9eff,color:#fff

    class R1 safe
    class R2,R3 suppress
    class N,Q,COMP decision
```

---

## 🔐 FOIP Alignment

**FOIP** — the Freedom of Information and Protection of Privacy Act (Alberta) — governs all data handling in the FVSD system.

| Rule | Enforcement Point |
|---|---|
| 🚫 No unaggregated student-level records | Analytics Agent — pre-defined Measures only |
| 🚫 No PII beyond intended recipients | Notification Agent — redaction before delivery |
| 🚫 No speculation beyond model output | Analytics Agent — never fabricates values |
| 🏷️ Sensitivity label consistency | Model Validator Agent — checks alignment with source model |
| 👤 Role-aware disclosure | All agents adapt to the prompting user's authorized role |

**Full FOIP reference:** [foip-compliance.md](foip-compliance.md)

---

## 📝 Audit Architecture

The system maintains a full, immutable audit trail through three mechanisms:

```mermaid
flowchart LR
    AE["🗒️ audit_event\n(from any agent)"]
    NOT["📢 Notification Agent"]

    AE --> NOT

    NOT --> AF["📝 Agent Feed\nImmutable · Append-only\nAll audit_event payloads"]
    NOT --> TEA["💬 Teams DM / Channel\nUser-facing notifications\nWorkflow outcomes"]
    NOT --> PA["⚡ Power Apps\nHuman review tasks\nlog_for_review"]

    style AF fill:#2d2d2d,stroke:#888,color:#fff
    style TEA fill:#0078d4,stroke:#005a9e,color:#fff
    style PA fill:#742774,stroke:#4a154b,color:#fff
    style NOT fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    style AE fill:#1a3a5c,stroke:#4a9eff,color:#fff
```

| Sink | Contents | Retention |
|---|---|---|
| 📝 **Agent Feed** | All `audit_event` payloads | Immutable — no modification or deletion |
| 💬 **Teams DM / Channel** | User-facing notifications for workflow outcomes | Standard Teams retention policy |
| ⚡ **Power Apps Review Tasks** | Human review tasks via `log_for_review` | Power Apps record retention |

**Full audit reference:** [audit-framework.md](audit-framework.md)

---

## 🚫 System-Wide Prohibitions

| Prohibition | 🎯 Applies To |
|---|---|
| Query Dataverse directly | 🧠 Data Product Agent (orchestrator) |
| Write to any table other than `fvsd_dataproduct` | 💾 Dataverse Upsert Agent |
| Access Dataverse tables outside the whitelist | 🔧 Payload Agent, 🗂️ Data Catalog Agent |
| Write DAX expressions | 📊 Analytics Agent |
| Reference unconnected Fabric tables | 📊 Analytics Agent |
| Infer or fabricate metadata not in the Catalog | 📖 Documentation Agent and all downstream agents |
| Modify contract payloads in transit | All agents |
| Expose raw JSON to end users | 📢 Notification Agent |
| Expose unaggregated student records | 📊 Analytics Agent |
| Bypass RLS | 📊 Analytics Agent |
| Skip Notification Agent invocation | 💾 Dataverse Upsert Agent |
| Generate output after `AGENT_COMPLETE` | 💾 Dataverse Upsert Agent |

---

## 👥 Governance Roles

| Role | 🎯 Responsibility | 📋 Review Types |
|---|---|---|
| **Business Owner** | Confirms data product purpose, business value, and use case alignment | Governance |
| **Technical Owner** | Reviews model structure, naming conventions, and technical implementation | Deployment |
| **Data Steward** | Validates metadata completeness, sensitivity labels, FOIP alignment, and catalog quality | Data quality · Governance |
| **Administrator** | Handles system-level escalations, policy violations, and cross-agent issues | All types |

---

## 🌐 Governance Enforcement Surfaces

| Surface | 🛡️ Governance Mechanisms |
|---|---|
| 🖥️ M365 Copilot | Constitutional limits in all agent instructions |
| 💬 Microsoft Teams | Notification Agent enforces narrative-only output, PII redaction, size limits |
| ⚡ Power Apps | `log_for_review` tasks route to correct governance role with SLA tracking |
| 🏭 Microsoft Fabric | RLS enforced at model level; ASD enforced in Documentation Agent |
| 🗄️ Microsoft Dataverse | Whitelist table access; GUID-validated writes only |

---

## 🔗 See Also

- [🔐 FOIP Compliance](foip-compliance.md) — Detailed FOIP rules and data handling
- [📝 Audit Framework](audit-framework.md) — Audit event architecture and traceability
- [🗺️ Agent Registry](../architecture/agent-registry.md) — Constitutional limits per agent
- [📋 Contracts Reference](../contracts/README.md) — Payload schemas with required governance fields
