# 📢 Notification Payloads

[🏠 Home](../../README.md) › [📋 Contracts](README.md) › Notification Payloads

The **Notification Agent** (`Agent_MYS`) accepts four structured payload types from upstream agents. This page documents each schema, routing behavior, and example payloads.

## Contents

- [Payload Routing Overview](#-payload-routing-overview)
- [Payload Types](#-payload-types)
- [`notification_payload`](#notification_payload)
- [`fallback_payload`](#fallback_payload)
- [`review_request`](#review_request)
- [`audit_event`](#audit_event)
- [`delivery_result`](#delivery_result)
- [Delivery Rules Reference](#delivery-rules-reference)
- [See Also](#-see-also)

---

## 🚦 Payload Routing Overview

```mermaid
flowchart TD
    IN["📦 Incoming Payload"]

    IN --> TYPE{"🏷️ type?"}

    TYPE -->|"notification"| NS{"📊 status?"}
    NS -->|"success / info"| DM1["💬 Teams DM\n✅ Standard Template"]
    NS -->|"warning / failure"| DM2["💬 Teams DM\nor Inline Chat\n⚠️ Escalated Template"]

    TYPE -->|"fallback"| DM3["💬 Teams DM\nor Inline Chat\n❌ Fallback Template"]

    TYPE -->|"review_request"| DM4["💬 Teams DM\nor Inline Chat\n📝 Narrative Only"]

    TYPE -->|"audit_event"| IC["💬 Inline Chat\nAudit record\n(Teams if requested)"]

    TYPE -->|"unknown"| FAIL["❌ delivery_result\nstatus=failed"]

    DM1 --> DR["✅ delivery_result"]
    DM2 --> DR
    DM3 --> DR
    DM4 --> DR
    IC --> DR
    FAIL --> DR

    classDef input fill:#1a3a5c,stroke:#4a9eff,color:#fff
    classDef decision fill:#5c3d1a,stroke:#ffaa4a,color:#fff
    classDef teams fill:#0078d4,stroke:#005a9e,color:#fff
    classDef inline fill:#2d2d2d,stroke:#888,color:#fff
    classDef out fill:#1e5c1a,stroke:#4aff6a,color:#fff
    classDef err fill:#5c1a1a,stroke:#ff4a4a,color:#fff

    class IN input
    class TYPE,NS decision
    class DM1,DM2,DM3,DM4 teams
    class IC inline
    class DR out
    class FAIL err
```

> ℹ️ **Power Apps review tasks** are created by the **Dataverse Upsert Agent** via `log_for_review` after a successful upsert — not by the Notification Agent. The Notification Agent delivers narrative messages only.

## 📋 Payload Types

| Type | 🎯 Trigger | 📡 Primary Channel | ➕ Secondary |
|---|---|---|---|
| `notification` | Any child agent success, info, warning, or failure | 💬 Teams DM | 💬 Inline chat (if no Teams target) |
| `fallback` | Validation failure, illegal state, missing fields | 💬 Teams DM | 💬 Inline chat (if no Teams target) |
| `review_request` | Human review narrative notification | 💬 Teams DM or inline chat | — |
| `audit_event` | Audit record notification | 💬 Inline chat | 💬 Teams (if explicitly requested) |

> ℹ️ **Power Apps review task creation** (`log_for_review`) is performed by the **Dataverse Upsert Agent** after a successful upsert — not by the Notification Agent.

**Common required fields for all types:** `timestamp` (ISO 8601 UTC), `agent` (emitting agent name), `correlationId` (GUID or unique string)

---

## `notification_payload`

**Required fields:** `type`, `status`, `severity`, `title`, `message`, `timestamp`, `agent`, `correlationId`

### Schema

```json
{
  "type": "notification",
  "status": "success | info | warning | failure",
  "severity": "low | medium | high | critical",
  "title": "<short heading>",
  "message": "<human-friendly summary>",
  "entity": "fvsd_dataproduct",
  "id": "<guid or null>",
  "operation": "create | update | other",
  "context": { "step": "...", "details": {} },
  "delivery": "bot_dm | dm | channel",
  "initiator": {
    "teamsUserId": "<id>",
    "upn": "user@fvsd.ca",
    "displayName": "<name>"
  },
  "recipients": {
    "teamsUserId": "<id>",
    "upn": "user@fvsd.ca",
    "teamsChannelId": "<id>"
  },
  "links": {
    "recordUrl": "https://org.crm.dynamics.com/..."
  },
  "attachments": [{ "type": "link | json", "content": {} }],
  "timestamp": "2026-02-17T15:30:00Z",
  "agent": "Dataverse Upsert Agent",
  "correlationId": "<guid>"
}
```

### Field Reference

| Field | Required | Default | Description |
|---|---|---|---|
| `type` | Yes | — | Must be `"notification"` |
| `status` | Yes | — | `"success"`, `"info"`, `"warning"`, or `"failure"` |
| `severity` | Yes | — | `"low"`, `"medium"`, `"high"`, or `"critical"` |
| `title` | Yes | — | Short heading displayed in Teams message |
| `message` | Yes | — | Human-friendly summary — never raw JSON |
| `entity` | No | — | Dataverse entity name (e.g., `"fvsd_dataproduct"`) |
| `id` | No | — | GUID of the affected record, or `null` |
| `operation` | No | `"other"` | `"create"`, `"update"`, or `"other"` |
| `context` | No | — | Step and error detail for internal routing |
| `delivery` | No | `"bot_dm"` | `"bot_dm"` (default), `"dm"` (alias), or `"channel"` |
| `initiator` | No | — | Identity of the user who triggered the workflow |
| `recipients` | No | — | Override recipients for delivery routing |
| `links` | No | — | Deep links (record URL) for Teams message |
| `attachments` | No | — | Optional structured attachments |
| `timestamp` | Yes | — | ISO 8601 UTC |
| `agent` | Yes | — | Name of the emitting agent |
| `correlationId` | Yes | — | GUID for idempotency and audit chaining |

### Routing by Status

| `status` | Teams Template |
|---|---|
| `success` or `info` | `"✅ [title]"` → `"[message]"` → `"Operation: [operation] on [entity]"` |
| `warning` | `"⚠️ [title]"` → `"[message]"` → `"Action: Review details or contact support/data steward."` |
| `failure` | `"❌ [title]"` → `"[message]"` → `"Action: Review details or contact support/data steward."` |

**Auto Power Apps trigger:** If `status in {warning, failure}` and `severity in {high, critical}`, the Notification Agent automatically calls `log_for_review`.

**Auto Upsert trigger:** If `agent = "Dataverse Upsert Agent"`, `log_for_review` is called regardless of status.

### Example — Success

```json
{
  "type": "notification",
  "status": "success",
  "severity": "low",
  "title": "Data Product created",
  "message": "Assessment (Median Score) was created successfully in the FVSD Data Products Catalog.",
  "entity": "fvsd_dataproduct",
  "id": "7f8b1a34-0000-0000-0000-000000000001",
  "operation": "create",
  "delivery": "bot_dm",
  "initiator": { "teamsUserId": "29:1AbC...", "upn": "jdoe@fvsd.ca" },
  "links": { "recordUrl": "https://org.crm.dynamics.com/main.aspx?pagetype=entityrecord&etn=fvsd_dataproduct&id=7f8b1a34-0000-0000-0000-000000000001" },
  "timestamp": "2026-02-17T16:00:00Z",
  "agent": "Dataverse Upsert Agent",
  "correlationId": "b9b9b9b9-0000-0000-0000-000000000001"
}
```

---

## `fallback_payload`

**Required fields:** `type`, `reason`, `timestamp`, `agent`, `correlationId`

Emitted when an agent cannot complete its workflow. Forces `status = failure` and `severity = high` (or `critical` if provided) in the Notification Agent. Always routes to Teams bot chat DM.

### Schema

```json
{
  "type": "fallback",
  "reason": "<short reason>",
  "context": {
    "step": "<step name or number>",
    "error_type": "<error classification>",
    "missing_fields": ["<field1>", "<field2>"]
  },
  "severity": "high | critical",
  "recipients": {
    "teamsUserId": "<id>",
    "upn": "user@fvsd.ca"
  },
  "timestamp": "2026-02-17T15:31:00Z",
  "agent": "Dataverse Payload Agent",
  "correlationId": "<guid>"
}
```

### Teams Template for Fallback

```
❌ Process stopped
Reason: [reason]
Context: [context.step if available]
```

### Fallback Triggers

| Trigger | Description |
|---|---|
| Invalid or missing required fields | `compiled_payload` failed validation |
| Unsupported operation or table | Non-whitelisted operation attempted |
| ID mismatch or malformed | GUID format violation |
| Dataverse returned null ID | Write appeared to succeed but no ID returned |
| Illegal state detection | Prerequisite flags not set before terminal step |
| Internal exception | Unhandled error during agent execution |

### Example — Missing Fields

```json
{
  "type": "fallback",
  "reason": "Missing required fields",
  "context": {
    "step": "5 - Assemble Payload",
    "error_type": "validation_failure",
    "missing_fields": ["fvsd_expression"]
  },
  "severity": "high",
  "recipients": { "upn": "jdoe@fvsd.ca" },
  "timestamp": "2026-02-17T16:02:00Z",
  "agent": "Dataverse Payload Agent",
  "correlationId": "c0c0c0c0-0000-0000-0000-000000000001"
}
```

---

## `review_request`

**Required fields:** `type`, `request_type`, `target_role`, `summary`, `timestamp`, `agent`, `correlationId`

Delivers a human-readable review notification via Teams DM or inline chat. The Notification Agent does **not** create Power Apps review tasks — `log_for_review` is called directly by the Upsert Agent after a successful upsert.

### Schema

```json
{
  "type": "review_request",
  "request_type": "governance | data_quality | deployment | other",
  "target_role": "Business Owner | Technical Owner | Data Steward | Administrator",
  "summary": "<task purpose>",
  "due_date": "2026-03-01",
  "links": [{ "title": "Source Record", "url": "https://..." }],
  "timestamp": "2026-02-17T15:32:00Z",
  "agent": "Model Validator Agent",
  "correlationId": "<guid>"
}
```

### `request_type` Values

| Value | Use Case |
|---|---|
| `governance` | Governance review — metadata completeness, role assignments |
| `data_quality` | Data quality issues — missing or invalid fields |
| `deployment` | Pre-deployment review before Power BI publish or Purview catalog update |
| `other` | Catch-all for unclassified review needs |

### `target_role` Values

| Value | Responsibility |
|---|---|
| `Business Owner` | Confirms data product purpose and business alignment |
| `Technical Owner` | Reviews model structure, naming, and technical governance |
| `Data Steward` | Validates metadata completeness, sensitivity labels, and FOIP alignment |
| `Administrator` | Handles system-level escalations and policy violations |

### Teams / Inline Chat Template

```
📝 Review required
[summary]
Due: [due_date]
```

### Example

```json
{
  "type": "review_request",
  "request_type": "governance",
  "target_role": "Data Steward",
  "summary": "Please validate metadata completeness for Assessment (Median Score) before deployment",
  "due_date": "2026-02-24",
  "links": [{ "title": "Data Product Record", "url": "https://org.crm.dynamics.com/main.aspx?pagetype=entityrecord&etn=fvsd_dataproduct&id=7f8b1a34-..." }],
  "timestamp": "2026-02-17T16:03:00Z",
  "agent": "Dataverse Upsert Agent",
  "correlationId": "d1d1d1d1-0000-0000-0000-000000000001"
}
```

---

## `audit_event`

**Required fields:** `type`, `operation`, `timestamp`, `agent`, `correlationId`

Routes to Agent Feed only. Never delivered to Teams or Power Apps. Forms the immutable audit trail for all agent operations.

### Schema

```json
{
  "type": "audit_event",
  "operation": "payload_emitted | upsert_executed | validation_failed | fallback_triggered",
  "details": {
    "entity": "fvsd_dataproduct",
    "id": "<guid | null>",
    "note": "<additional context>"
  },
  "timestamp": "2026-02-17T15:33:00Z",
  "agent": "<any agent>",
  "correlationId": "<guid>"
}
```

### `operation` Values

| Value | Emitted By | Meaning |
|---|---|---|
| `validation_result_emitted` | Dataverse Validation Agent | `dataverse_validation_result` was successfully assembled |
| `payload_emitted` | Dataverse Payload Agent | `compiled_payload` was successfully assembled |
| `upsert_executed` | Dataverse Upsert Agent | `invoke_data_entry` was called on `fvsd_dataproduct` |
| `review_logged` | Dataverse Upsert Agent | `log_for_review` was successfully called |
| `validation_failed` | Any agent | An agent's validation step detected an error |
| `fallback_triggered` | Any agent | A `fallback_payload` was emitted |

---

## `delivery_result`

**Producer:** Notification Agent
**Consumer:** Upstream agents

Machine output only — never shown verbatim to end users.

```json
{
  "delivery_result": {
    "status": "delivered | failed",
    "type": "notification | fallback | review_request | audit_event",
    "channel": "teams | inline_chat",
    "messageId": "<teams message id | null>",
    "error": null,
    "timestamp": "2026-02-17T15:33:30Z",
    "agent": "Notification Agent",
    "correlationId": "<correlation-id-or-conversation-id>"
  }
}
```

**Channel values:**
- `teams` — delivered via Teams DM or Teams channel
- `inline_chat` — delivered via the current chat window

On failure: `status = "failed"` and `error` contains structured details including the MCP error and attempted target.

> ℹ️ `reviewId` has been removed. Power Apps review task creation is handled by the **Dataverse Upsert Agent** (`log_for_review`), not by the Notification Agent.

---

## Delivery Rules Reference

| Condition | Action |
|---|---|
| `delivery` omitted | Default to `teams_dm` |
| `delivery = teams_dm` or `dm` | Teams 1:1 DM to resolved recipient |
| `delivery = teams_channel` + explicit channel provided | Post to `recipients.teamsChannelId` |
| No Teams target resolvable | Fall back to `inline_chat` |
| `type = fallback` | Teams DM or inline chat — no channel broadcast |
| `type = audit_event` | Inline chat by default; Teams if explicitly requested |
| `type = review_request` | Teams DM or inline chat — narrative message only (no Power Apps task) |

**Idempotency:** If `correlationId` + `type` already delivered in the last N minutes, the payload is dropped or compressed.

**Message length limit:** 3,500 characters per Teams message. Oversized messages are compressed, then truncated, then chunked (max 3 chunks). If still too large, `delivery_result.status = failed`.

---

## See Also

- [Contracts Overview](README.md) — All payload contracts
- [Agent Registry — Notification Agent](../architecture/agent-registry.md#notification-agent) — Full agent detail
- [JSON Schemas](../../schemas/) — Machine-readable Draft 2020-12 schema files
