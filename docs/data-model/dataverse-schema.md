# 🗄️ Dataverse Schema — `fvsd_dataproduct`

[🏠 Home](../../README.md) › [🗄️ Data Model](README.md) › Dataverse Schema

The `fvsd_dataproduct` table in Microsoft Dataverse is the FVSD Data Products Catalog — the authoritative registry for all registered data products. This page documents the table schema, field semantics, status reason values, and access patterns.

---

## 📋 Table Overview

| Property | Value |
|---|---|
| **Table name** | `fvsd_dataproduct` |
| **Display name** | FVSD Data Product |
| **System** | Microsoft Dataverse |
| **Organization** | Fort Vermilion School Division |
| **Primary key** | System-generated GUID |
| **Accessed by** | Dataverse Payload Agent, Dataverse Upsert Agent, Data Catalog Agent, Enterprise Catalog Agent |

---

## Field Reference

### Identity Fields

| Logical Name | Display Name | Type | Description |
|---|---|---|---|
| `fvsd_dataproductid` | Data Product ID | GUID (PK) | System-generated primary key; returned by Upsert Agent on success |
| `fvsd_name` | Name | String | Canonical object name — matches `Catalog.Name` from the Documentation Agent |

### Classification Fields

| Logical Name | Display Name | Type | Description |
|---|---|---|---|
| `fvsd_dataproducttype` | Data Product Type | OptionSet | Object type — mapped from `canonical_object_type` in the Fabric contract |
| `fvsd_sensitivity` | Sensitivity | String / Label | Sensitivity classification — sourced from `metadata.sensitivity` in the Fabric contract |
| `fvsd_category` | Category | String | Classification category — sourced from `metadata.category` in the Fabric contract |
| `fvsd_entities` | Entities | String | Related data entities — sourced from `metadata.entities` in the Fabric contract |

### Documentation Fields

| Logical Name | Display Name | Type | Description |
|---|---|---|---|
| `fvsd_purpose` | Purpose | Text | Business purpose of the data product — sourced from `metadata.purpose` in the Fabric contract |
| `fvsd_expression` | Expression | Text | Surfaced DAX expression or column formula — sourced from `canonical_expression` in the Fabric contract |
| `fvsd_copilothint` | Copilot Hint | Text | Rendering guidance for Copilot surfaces — sourced from `metadata.copilot_hint` |
| `fvsd_rlsdependency` | RLS Dependency | Text | Row-level security dependency notes — sourced from `metadata.rls_dependency` |
| `fvsd_lastreviewed` | Last Reviewed | DateTime | Date of last governance review — sourced from `metadata.last_reviewed` |

### Governance Role Fields

All role fields are lookup fields referencing the `systemuser` table. Resolved by the Dataverse Payload Agent via `read_query` against `systemuser` before payload assembly.

| Logical Name | Display Name | Type | Role |
|---|---|---|---|
| `fvsd_businessowner` | Business Owner | Lookup → `systemuser` | Confirms data product purpose and business alignment |
| `fvsd_technicalowner` | Technical Owner | Lookup → `systemuser` | Reviews model structure and technical implementation |
| `fvsd_datasteward` | Data Steward | Lookup → `systemuser` | Validates metadata, sensitivity labels, and FOIP alignment |

### System Fields

| Logical Name | Display Name | Type | Description |
|---|---|---|---|
| `statuscode` | Status Reason | OptionSet | Lifecycle state of the data product — managed by Upsert Agent |
| `statecode` | State | OptionSet | Active / Inactive — managed by Dataverse |
| `createdon` | Created On | DateTime | Auto-populated by Dataverse on creation |
| `modifiedon` | Modified On | DateTime | Auto-populated by Dataverse on update |

---

## Status Reason Values (`statuscode`)

The lifecycle state of a data product is tracked via `statuscode`. The Dataverse Upsert Agent sets and enforces the status reason based on the operation type.

| Code | Label | Set By | Trigger |
|---|---|---|---|
| `1` | **Draft** | Dataverse Upsert Agent | `create` operations — all new data products start as Draft |
| `102370001` | **In Review** | Dataverse Upsert Agent | `update` operations — triggers governance review workflow |
| `102370002` | **Reviewed** | Governance workflow | After Data Steward or Technical Owner review |
| `102370003` | **Deployed** | Governance workflow | After promotion to Power BI or Enterprise Catalog |

**Rules:**
- No other `statuscode` values are permitted
- If `statuscode` is present with a value outside this list, the Upsert Agent emits a structured failure
- Status transitions beyond `Draft` → `In Review` are managed by the governance review process, not directly by agents

---

## 🔄 Data Product Lifecycle States

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Draft : 💾 create_row\n(Upsert Agent)\nstatuscode = 1

    Draft --> InReview : 💾 update_row\n(Upsert Agent)\nstatuscode = 102370001

    InReview --> Reviewed : 👤 Governance review\ncomplete\nstatuscode = 102370002

    Reviewed --> Deployed : 🚀 Deployment\napproved\nstatuscode = 102370003

    Deployed --> [*]

    Draft : 📝 Draft
    InReview : 🔍 In Review
    Reviewed : ✅ Reviewed
    Deployed : 🚀 Deployed
```

---

## 🔧 `compiled_payload` Field Mapping

The Dataverse Payload Agent maps fields from the `fabric_response` to `fvsd_dataproduct` fields in the `compiled_payload`:

| `fabric_response` Source | `fvsd_dataproduct` Target |
|---|---|
| `canonical_object` | `fvsd_name` |
| `canonical_object_type` | `fvsd_dataproducttype` |
| `canonical_expression` | `fvsd_expression` |
| `metadata.purpose` | `fvsd_purpose` |
| `metadata.sensitivity` | `fvsd_sensitivity` |
| `metadata.category` | `fvsd_category` |
| `metadata.entities` | `fvsd_entities` |
| `metadata.copilot_hint` | `fvsd_copilothint` |
| `metadata.rls_dependency` | `fvsd_rlsdependency` |
| `metadata.last_reviewed` | `fvsd_lastreviewed` |
| Resolved via `systemuser` | `fvsd_businessowner` |
| Resolved via `systemuser` | `fvsd_technicalowner` |
| Resolved via `systemuser` | `fvsd_datasteward` |
| Set by Upsert Agent | `statuscode` |

---

## 👤 `systemuser` Table Access

The Payload Agent and Data Catalog Agent use `read_query` against `systemuser` to resolve governance role names to lookup objects.

**Purpose:** Translate user-provided names (Business Owner, Technical Owner, Data Steward) into Dataverse `systemuser` GUIDs for the lookup fields in `fvsd_dataproduct`.

**Access:** Read-only (`read_query` / SELECT only). No write operations to `systemuser`.

---

## 🔐 Access Control

| Agent | Access Type | Tables |
|---|---|---|
| Dataverse Payload Agent | `read_query` (SELECT) | `fvsd_dataproduct`, `systemuser` |
| Dataverse Upsert Agent | `create_row`, `update_row` | `fvsd_dataproduct` only |
| Data Catalog Agent | `read_query` (SELECT) | `fvsd_dataproduct`, `systemuser` |
| Enterprise Catalog Agent | `read_query` (SELECT) | `fvsd_dataproduct` |
| Data Product Agent (orchestrator) | None | — |

---

## Deep Link Structure

The Dataverse Upsert Agent and Notification Agent construct deep links to `fvsd_dataproduct` records:

**With `appId`:**
```
{baseUrl}/main.aspx?appid={appId}&pagetype=entityrecord&etn=fvsd_dataproduct&id={id}
```

**Without `appId`:**
```
{baseUrl}/main.aspx?pagetype=entityrecord&etn=fvsd_dataproduct&id={id}
```

Where `baseUrl` is the Dataverse environment URL (e.g., `https://org.crm.dynamics.com`).

---

## See Also

- [Data Model Overview](README.md) — All data stores
- [Fabric Lakehouse Schema](fabric-lakehouse-schema.md) — Catalog and Lineage table schemas
- [Contracts — compiled_payload](../contracts/README.md#compiled_payload) — Payload structure that writes to this table
- [Agent Registry — Payload Agent](../architecture/agent-registry.md#dataverse-payload-agent) — Role resolution and payload assembly
