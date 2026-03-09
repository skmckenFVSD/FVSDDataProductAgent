# 📋 Contracts Reference

[🏠 Home](../../README.md) › Contracts Reference

All agent-to-agent communication in the FVSD Data Product Agent system uses structured JSON payload contracts. This page provides an overview of every contract type, its producer, consumer, and purpose.

---

## 🎯 Contract Design Principles

| Principle | Description |
|---|---|
| 📐 **Schema-first** | Every contract has a JSON Schema definition in [`/schemas/`](../../schemas/) |
| 🎯 **Deterministic** | No optional fields are inferred; missing required fields trigger fallback |
| 🔒 **Immutable in transit** | Contract payloads pass between agents without modification |
| 📝 **Audit-traceable** | Every contract includes `timestamp`, `agent`, and `correlationId` |
| 🚫 **No narrative output** | Contracts are machine-to-machine; narrative is a rendering concern |

---

## 🔄 Contract Transformation Chain

```mermaid
flowchart LR
    FAB[("🏭 Fabric\nLakehouse")]

    subgraph DOC_OUT ["📖 Documentation Agent"]
        FR["fabric_response\nstatus · canonical_object\nexpression · lineage\nmetadata"]
    end

    subgraph DVA_OUT ["✅ Validation Agent"]
        VR["dataverse_validation_result\naction · recordId\nexistence_check · bindings\nresolved_users"]
    end

    subgraph PAY_OUT ["🔧 Payload Agent"]
        CP["compiled_payload\ntable · action · recordId\nfvsd_ fields · @odata.bind\nnarratives · semanticmodel"]
    end

    subgraph UPS_OUT ["💾 Upsert Agent"]
        UR["upsert_result\nentity · id · action\nstatus · review_logging_status"]
        NP["notification_payload\nstatus · message\nentity · recordId"]
    end

    subgraph NOT_OUT ["📢 Notification Agent"]
        DR["delivery_result\nstatus · channel\nmessageId"]
    end

    FAB -->|"Fabric MCP\nCatalog + Lineage"| FR
    FR -->|"existence check\nrole resolution"| VR
    VR -->|"compile fields\nmap types"| CP
    CP -->|"invoke_data_entry\n+ log_for_review"| UR
    UR -->|"construct\nfor routing"| NP
    NP -->|"Teams DM\ninline chat"| DR

    classDef store fill:#2d2d2d,stroke:#888,color:#fff
    classDef doc fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef pay fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    classDef ups fill:#1a3a5c,stroke:#4a9eff,color:#fff
    classDef not fill:#5c1a5c,stroke:#ff4aff,color:#fff

    class FAB store
    class FR doc
    class CP pay
    class UR,NP ups
    class DR not
```

---

## 📦 Contract Inventory

| Contract | 🏭 Producer | 🎯 Consumer | Purpose |
|---|---|---|---|
| [`fabric_response`](#fabric_response) | 📖 Documentation Agent | Orchestrator, Validation Agent | Canonical semantic model documentation |
| [`dataverse_validation_result`](#dataverse_validation_result) | ✅ Validation Agent | 🔧 Payload Agent | Dataverse existence check + resolved governance bindings |
| [`compiled_payload`](#compiled_payload) | 🔧 Payload Agent | 💾 Upsert Agent | Validated Dataverse write payload |
| [`upsert_result`](#upsert_result) | 💾 Upsert Agent | 📢 Notification Agent | Dataverse operation outcome |
| [`notification_payload`](#notification_payload) | 💾 Upsert Agent, any child | 📢 Notification Agent | Standard notification routing |
| [`fallback_payload`](#fallback_payload) | Any child agent | 📢 Notification Agent | Workflow failure escalation |
| [`review_request`](#review_request) | Any child agent | 📢 Notification Agent | Human review narrative notification |
| [`audit_event`](#audit_event) | Any child agent | 📢 Notification Agent → inline chat | Audit record notification |
| [`delivery_result`](#delivery_result) | 📢 Notification Agent | Upstream agents | Notification delivery confirmation |

---

## 📐 Contract Schemas

### 📖 `fabric_response`

**Producer:** FVSD Analytics Documentation Agent
**Consumers:** Data Product Agent (orchestrator), Dataverse Payload Agent, Lineage Explorer, Analytics Coach, Model Validator

The canonical output of the Documentation Agent. All downstream workflows are grounded in this contract — it is the authoritative source for object identity, expressions, and directional lineage.

```json
{
  "status": "FOUND | NOT_FOUND",
  "canonical_object": "",
  "canonical_object_type": "",
  "canonical_table": "",
  "canonical_expression": "",
  "lineage": {
    "outgoing": [],
    "incoming": []
  },
  "metadata": {
    "purpose": null,
    "entities": null,
    "category": null,
    "copilot_hint": null,
    "sensitivity": null,
    "rls_dependency": null,
    "last_reviewed": null
  },
  "source": "FVSDAnalyticDocumentation Lakehouse (Catalog and Lineage Tables)",
  "values_as_of": ""
}
```

**Contract rules:**
- `status = FOUND` when `canonical_object` matches `Catalog.Name`
- `status = NOT_FOUND` when no match exists
- `canonical_expression` is `Catalog.Expression` exactly as surfaced; `null` if not present
- No inferred values — missing metadata fields remain `null`
- Lineage reflects surfaced directional edges only

**JSON Schema:** [`/schemas/fabric_response.schema.json`](../../schemas/fabric_response.schema.json)
**Full documentation:** [fabric-output-contract.md](fabric-output-contract.md)

---

### ✅ `dataverse_validation_result`

**Producer:** Dataverse Validation Agent (`Agent`)
**Consumer:** Dataverse Payload Agent (`Agent_OL_`)

The outcome of the Validation Agent's existence check and governance role resolution. Contains the final `@odata.bind` strings for all three governance roles. The Payload Agent must not proceed without a valid instance of this contract.

```json
{
  "type": "dataverse_validation_result",
  "conversationId": "<conversation-id>",
  "table": "fvsd_dataproduct",
  "action": "create | update",
  "recordId": "<existing-guid-or-null>",
  "existence_check_completed": true,
  "governance_resolution_completed": true,
  "update_confirmation": "not_required | approved",
  "role_decision": "not_required | keep_all | change_some",
  "role_assignment_mode": "not_required | assign_all_roles | assign_roles_individually",
  "bindings": {
    "fvsd_businessowner@odata.bind": "/fvsd_businessowners(<GUID>)",
    "fvsd_technicalowner@odata.bind": "/fvsd_technicalowners(<GUID>)",
    "fvsd_datasteward@odata.bind": "/fvsd_datastewards(<GUID>)"
  },
  "resolved_users": {
    "businessOwnerName": "<fullname>",
    "technicalOwnerName": "<fullname>",
    "dataStewardName": "<fullname>"
  }
}
```

**Key rules:**
- `action` is determined by querying `fvsd_dataproduct` — never inferred
- `recordId` is `null` for `create`, valid GUID for `update`
- Binding values are plain `@odata.bind` strings — never raw governance objects
- Placeholder or synthetic GUIDs are forbidden
- User confirmation is mandatory on update paths before emission

**JSON Schema:** [`/schemas/dataverse_validation_result.schema.json`](../../schemas/dataverse_validation_result.schema.json)

---

### 🔧 `compiled_payload`

**Producer:** Dataverse Payload Agent (`Agent_OL_`)
**Consumer:** Dataverse Upsert Agent (`Agent_U1P`)

The validated payload ready for Dataverse write. Compiled from the `fabric_response` and `dataverse_validation_result`. The Payload Agent has no MCP access — all role resolution and existence checking was completed upstream by the Validation Agent.

```json
{
  "type": "compiled_payload",
  "conversationId": "<conversation-id>",
  "table": "fvsd_dataproduct",
  "action": "create | update",
  "recordId": "<existing-guid-or-null>",
  "data": {
    "fvsd_name": "",
    "fvsd_dataproducttype": 7,
    "statuscode": 1,
    "fvsd_semanticmodel": "",
    "fvsd_expression": "",
    "fvsd_purpose": "",
    "fvsd_entities": "",
    "fvsd_category": "",
    "fvsd_sensitivity": "",
    "fvsd_rlsdependency": "",
    "fvsd_copilothint": "",
    "fvsd_lastreviewed": "",
    "fvsd_enduserdescription": "",
    "fvsd_technicaldescription": "",
    "fvsd_businessowner@odata.bind": "/fvsd_businessowners(<GUID>)",
    "fvsd_technicalowner@odata.bind": "/fvsd_technicalowners(<GUID>)",
    "fvsd_datasteward@odata.bind": "/fvsd_datastewards(<GUID>)"
  }
}
```

**Key rules:**
- `action` and `recordId` come from the Validation Agent result — never set by the Payload Agent
- `statuscode`: `create` → `1` (Draft); `update` → `102370001` (In Review)
- Only approved `fvsd_` fields permitted — no system-managed fields (`createdby`, `statecode`, etc.)
- `fvsd_enduserdescription` and `fvsd_technicaldescription` are generated narratives from `fvsd_purpose`
- `fvsd_semanticmodel` is extracted from the `#### Source` block in the Documentation Agent output

**JSON Schema:** [`/schemas/compiled_payload.schema.json`](../../schemas/compiled_payload.schema.json)

---

### 💾 `upsert_result`

**Producer:** Dataverse Upsert Agent (`Agent_U1P`)
**Consumer:** Emitted alongside `notification_payload` — orchestrator reference only

Structured outcome of the Power Apps `invoke_data_entry` operation.

```json
{
  "type": "upsert_result",
  "conversationId": "<conversation-id>",
  "table": "fvsd_dataproduct",
  "action": "create | update",
  "recordId": "<valid-guid | null>",
  "status": "success | failure",
  "review_logging_status": "logged | not_requested | failed"
}
```

**On success:** `recordId` is a non-null, valid GUID; `review_logging_status` reflects `log_for_review` outcome
**On failure:** `recordId` is `null`; paired `notification_payload` carries the error detail

**JSON Schema:** [`/schemas/upsert_result.schema.json`](../../schemas/upsert_result.schema.json)

---

### 📢 `notification_payload`

**Producer:** Dataverse Upsert Agent, any child agent
**Consumer:** Notification Agent (`Agent_MYS`)

The primary notification routing contract. Supports success, info, warning, and failure status values.

**Required fields:** `type`, `status`, `severity`, `title`, `message`, `timestamp`, `agent`, `correlationId`

**Full schema and routing rules:** [notification-payloads.md](notification-payloads.md)

---

### ❌ `fallback_payload`

**Producer:** Dataverse Payload Agent, any child agent on validation failure
**Consumer:** Notification Agent (`Agent_MYS`)

Emitted when an agent cannot complete its workflow — validation failure, missing fields, or illegal state detection.

**Required fields:** `type` (= `"fallback"`), `reason`, `timestamp`, `agent`, `correlationId`

**Full schema:** [notification-payloads.md](notification-payloads.md) | [`/schemas/fallback_payload.schema.json`](../../schemas/fallback_payload.schema.json)

---

### 📝 `review_request`

**Producer:** Any child agent
**Consumer:** Notification Agent (`Agent_MYS`) → Power Apps `log_for_review`

Triggers human review task creation in Power Apps. Routes to Business Owner, Technical Owner, Data Steward, or Administrator.

**Required fields:** `type` (= `"review_request"`), `request_type`, `target_role`, `summary`, `timestamp`, `agent`, `correlationId`

**Full schema:** [notification-payloads.md](notification-payloads.md) | [`/schemas/review_request.schema.json`](../../schemas/review_request.schema.json)

---

### 🗒️ `audit_event`

**Producer:** Any child agent
**Consumer:** Notification Agent (`Agent_MYS`) → Agent Feed

Immutable audit record. Routed exclusively to Agent Feed — not to Teams or Power Apps.

**Required fields:** `type` (= `"audit_event"`), `operation`, `timestamp`, `agent`, `correlationId`

**Operations:**

| Value | Meaning |
|---|---|
| `payload_emitted` | Payload Agent assembled a `compiled_payload` |
| `upsert_executed` | Upsert Agent performed a Dataverse write |
| `validation_failed` | An agent's validation step failed |
| `fallback_triggered` | A fallback payload was emitted |

**Full schema:** [`/schemas/audit_event.schema.json`](../../schemas/audit_event.schema.json)

---

### ✅ `delivery_result`

**Producer:** Notification Agent (`Agent_MYS`)
**Consumer:** Upstream agents (chaining)

Machine output confirming notification delivery. Must not be posted verbatim to end users.

```json
{
  "status": "delivered | failed",
  "type": "notification | fallback | review_request | audit_event",
  "channel": "teams | inline_chat",
  "messageId": "<teams message id | null>",
  "error": null,
  "timestamp": "",
  "agent": "Notification Agent",
  "correlationId": "<correlation-id-or-conversation-id>"
}
```

**Key rules:**
- `channel` is either `teams` (DM or channel) or `inline_chat` — no `powerapps` or `agent_feed` channel
- `review_request` payloads are delivered as narrative messages — the Notification Agent does not create Power Apps review tasks
- `log_for_review` (Power Apps review task creation) is performed by the **Upsert Agent**, not the Notification Agent

**Full schema:** [`/schemas/delivery_result.schema.json`](../../schemas/delivery_result.schema.json)

---

## 🔗 See Also

- [📖 Fabric Output Contract](fabric-output-contract.md) — Full Documentation Agent contract reference
- [📢 Notification Payloads](notification-payloads.md) — All Notification Agent input schemas
- [📋 End-to-End Registration Trace](example-trace.md) — All five contracts in sequence with illustrative values
- [📐 JSON Schemas](../../schemas/) — Machine-readable Draft 2020-12 schema files
- [🗺️ Agent Registry](../architecture/agent-registry.md) — Which agent produces and consumes each contract
