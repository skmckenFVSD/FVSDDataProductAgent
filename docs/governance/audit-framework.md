# 📝 Audit Framework

[🏠 Home](../../README.md) › [🛡️ Governance](README.md) › Audit Framework

The FVSD Data Product Agent system maintains a comprehensive, immutable audit trail for all agent operations. This page documents the audit architecture, event types, chaining mechanism, and storage sinks.

---

## 🎯 Audit Design Goals

| Goal | Implementation |
|---|---|
| 🔍 **Full traceability** | Every agent operation emits a structured event with `correlationId`, `timestamp`, and `agent` |
| 🔒 **Immutability** | Audit events are appended to Agent Feed — no modification or deletion |
| 🎯 **Determinism** | Every terminal path (success, failure, fallback) is required to emit an event |
| 🔗 **Chain integrity** | A single `correlationId` chains all events across a multi-agent workflow |
| 🛡️ **Governance alignment** | Audit events are FOIP-compliant — no PII beyond required context |

---

## 🔗 `correlationId` — The Chain Key

Every payload and audit event carries a `correlationId` — a GUID that identifies a single user-initiated workflow across all agent boundaries.

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant DPA as 🧠 Orchestrator
    participant PAY as 🔧 Payload Agent
    participant UPS as 💾 Upsert Agent
    participant NOT as 📢 Notification Agent
    participant AF as 📝 Agent Feed

    Note over U,AF: correlationId = "b9b9b9b9-..." (shared across ALL events)

    U->>DPA: Register intent
    DPA->>PAY: Delegate + correlationId
    PAY->>NOT: audit_event · payload_emitted · correlationId
    NOT->>AF: 🔒 Append (immutable)

    PAY->>UPS: compiled_payload · correlationId
    UPS->>NOT: audit_event · upsert_executed · correlationId
    NOT->>AF: 🔒 Append (immutable)

    UPS->>NOT: notification_payload · correlationId
    NOT->>U: Teams DM
    NOT->>NOT: log_for_review (Power Apps)
    NOT->>AF: 🔒 delivery_result · correlationId

    Note over AF: Full workflow reconstructible by correlationId
```

---

## 🗒️ Audit Event Types

All audit events are `audit_event` payloads routed to Agent Feed via the Notification Agent.

| `operation` | 🏭 Emitted By | 🎯 Trigger |
|---|---|---|
| `payload_emitted` | 🔧 Dataverse Payload Agent | `compiled_payload` successfully assembled |
| `upsert_executed` | 💾 Dataverse Upsert Agent | `create_row` or `update_row` was called in Dataverse |
| `validation_failed` | Any agent | Any agent's validation step detected an error |
| `fallback_triggered` | Any agent | A `fallback_payload` was emitted |

### Audit Event Schema

```json
{
  "type": "audit_event",
  "operation": "payload_emitted | upsert_executed | validation_failed | fallback_triggered",
  "details": {
    "entity": "fvsd_dataproduct",
    "id": "<guid | null>",
    "note": "<additional context>"
  },
  "timestamp": "<ISO 8601 UTC>",
  "agent": "<emitting agent name>",
  "correlationId": "<guid>"
}
```

---

## 🗄️ Audit Sinks

| Sink | 📦 Contents | 🔑 Access |
|---|---|---|
| 📝 **Agent Feed** | All `audit_event` payloads — immutable append-only log | Governance roles · Technical Owner · Administrator |
| 💬 **Teams DM / Channel** | User-facing notifications — `notification_payload` outcomes | Initiating user · designated recipients |
| ⚡ **Power Apps** | Human review tasks — `review_request` and auto-review from Upsert Agent | Business Owner · Technical Owner · Data Steward · Administrator |

---

## ✅ Mandatory Audit Points

The following events **must** be logged on every execution path. Absence is treated as an illegal state.

### 📋 Registration Workflow (Payload → Upsert → Notification)

```mermaid
flowchart TD
    P1["🔧 Payload Agent\nassembles compiled_payload"]
    A1["📝 audit_event\npayload_emitted"]
    P2["💾 Upsert Agent\nexecutes create_row / update_row"]
    A2["📝 audit_event\nupsert_executed"]
    P3["📢 Notification Agent\nnotification_dispatched = true"]
    A3["✅ delivery_result\ndelivered | failed"]

    P1 --> A1 --> P2 --> A2 --> P3 --> A3

    style P1 fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    style P2 fill:#1a3a5c,stroke:#4a9eff,color:#fff
    style P3 fill:#5c1a5c,stroke:#ff4aff,color:#fff
    style A1,A2 fill:#2d2d2d,stroke:#888,color:#fff
    style A3 fill:#1e5c1a,stroke:#4aff6a,color:#fff
```

### ❌ Failure Paths

| Failure Type | Required Event |
|---|---|
| Payload validation failure | `validation_failed` audit event + `fallback_payload` |
| Upsert operation failure | `upsert_executed` audit event (status = failure) + `notification_payload` |
| Notification Agent failure | `audit_event` with error details; failure in `delivery_result.error` |
| Illegal state detection | `fallback_payload` with reason; immediate halt |

---

## 🏳️ Anti-Skip Enforcement

The Dataverse Upsert Agent tracks three mandatory flags to prevent illegal state:

```mermaid
flowchart TD
    START["📥 compiled_payload received"]

    F1{"🏳️ upsert_executed\n= true?"}
    F2{"🏳️ result_validated\n= true?"}
    F3{"🏳️ notification_dispatched\n= true?"}

    EXEC["⚙️ Execute\ncreate_row / update_row"]
    VALID["✅ Validate returned GUID"]
    NOTIF["📢 Invoke Notification Agent"]
    DONE["AGENT_COMPLETE\nTerminal Signal"]
    ILLEGAL["❌ Emit fallback_payload\n'Illegal state: prerequisite flags unset'\nHalt immediately"]

    START --> EXEC --> F1
    F1 -->|No| ILLEGAL
    F1 -->|Yes| VALID --> F2
    F2 -->|No| ILLEGAL
    F2 -->|Yes| NOTIF --> F3
    F3 -->|No| ILLEGAL
    F3 -->|Yes| DONE

    style ILLEGAL fill:#5c1a1a,stroke:#ff4a4a,color:#fff
    style DONE fill:#1e5c1a,stroke:#4aff6a,color:#fff
    style EXEC,VALID,NOTIF fill:#1a3a5c,stroke:#4a9eff,color:#fff
    style F1,F2,F3 fill:#5c3d1a,stroke:#ffaa4a,color:#fff
```

---

## 📝 Agent Feed

The Agent Feed is the conceptual immutable audit sink for all `audit_event` payloads:

- 🔒 **Append-only** — events cannot be modified or deleted after logging
- 🔗 **Sequenced by** `correlationId` and `timestamp`
- 🔑 **Scoped to** governance roles — not accessible to general users
- 🔍 **Used for** post-incident investigation, compliance review, and governance audit

---

## ⚡ Power Apps Review Task Audit

When the Notification Agent calls `log_for_review`, Power Apps creates a traceable task:

| Field | Value |
|---|---|
| `request_type` | Classifies the review need (`governance`, `data_quality`, `deployment`, `other`) |
| `target_role` | Routes to the correct governance role |
| `summary` | Human-readable description of the review need |
| `due_date` | SLA date — `now + POWERAPPS_REVIEW_SLA_DAYS` (default: 7 days) |
| `links` | Deep link to the Dataverse record or correlation ID |
| `correlationId` | Chains the review task to the originating workflow |

---

## 🔄 Automatic Review Triggers

| Trigger Condition | 📋 Action |
|---|---|
| `agent = "Dataverse Upsert Agent"` | Create review task — `request_type = "deployment"`, `target_role` from config |
| `status in {warning, failure}` AND `severity in {high, critical}` | Create review task |
| Explicit `type = "review_request"` payload | Create review task with provided fields |

---

## 🔁 Idempotency

- If a `correlationId` + `type` combination was already delivered within the deduplication window → drop or compress
- Deduplication applies to Teams DM and Power Apps
- Agent Feed is append-only and does not deduplicate

---

## 🔍 Audit Reconstruction Example

Given `correlationId = "b9b9b9b9-..."`, a complete workflow audit trail:

```
[2026-02-17T16:00:00Z]  agent=Dataverse Payload Agent  operation=payload_emitted      correlationId=b9b9b9b9-...
[2026-02-17T16:00:01Z]  agent=Dataverse Upsert Agent   operation=upsert_executed      correlationId=b9b9b9b9-...
[2026-02-17T16:00:02Z]  agent=Notification Agent        type=notification status=success  correlationId=b9b9b9b9-...
[2026-02-17T16:00:02Z]  agent=Notification Agent        type=review_request (auto)       correlationId=b9b9b9b9-...
[2026-02-17T16:00:03Z]  agent=Notification Agent        delivery_result=delivered        correlationId=b9b9b9b9-...
```

---

## 🔗 See Also

- [🛡️ Governance Framework](README.md) — Full governance principles
- [🔐 FOIP Compliance](foip-compliance.md) — Privacy controls
- [📢 Notification Payloads](../contracts/notification-payloads.md) — `audit_event` schema
- [🗺️ Agent Registry — Notification Agent](../architecture/agent-registry.md#notification-agent) — Notification routing rules
