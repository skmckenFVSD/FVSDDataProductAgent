# 📋 End-to-End Registration Trace

[🏠 Home](../../README.md) › [📋 Contracts](README.md) › Registration Trace

A complete walkthrough of a data product registration from user prompt through delivery confirmation. All values are illustrative — agent names, GUIDs, and payloads reflect the actual contract shapes.

> **Path:** Create (new record). The update path follows the same chain with `action: "update"`, a non-null `recordId`, `statuscode: 102370001`, and a mandatory user confirmation step before the Validation Agent emits.

---

## Scenario

> **User:** "Can you register the Grad Rate measure for me?"

```
correlationId:    7f3a9c12-4d8e-4b2f-a1f3-9e8c7d6b5a4e
conversationId:   conv_20240315_142301
```

---

## Step 1 — Documentation Agent → `fabric_response`

The Orchestrator calls the FVSD Analytics Documentation Agent. The agent queries the FVSDAnalyticDocumentation Lakehouse and returns:

```json
{
  "status": "FOUND",
  "canonical_object": "Grad Rate",
  "canonical_object_type": "Measure",
  "canonical_table": "Outcomes",
  "canonical_expression": "DIVIDE([Students Graduated], [Students Enrolled], 0)",
  "lineage": {
    "outgoing": ["Grad Rate YoY", "Division Summary Card"],
    "incoming": ["Students Graduated", "Students Enrolled"]
  },
  "metadata": {
    "purpose": "Tracks the percentage of enrolled students who graduate within the standard program duration.",
    "entities": "Grade 12 cohort",
    "category": "Outcomes",
    "copilot_hint": "Use this measure for graduation tracking. Do not use 'Completion Rate' — that is a different measure.",
    "sensitivity": "Aggregated only",
    "rls_dependency": "School RLS",
    "last_reviewed": "2024-02-01"
  },
  "source": "FVSDAnalyticDocumentation Lakehouse (Catalog and Lineage Tables)",
  "values_as_of": "2024-03-15T14:23:05Z"
}
```

**Key rules enforced:** No values inferred. Missing metadata fields would be `null`. Expression is surfaced exactly as stored — not paraphrased.

---

## Step 2 — Validation Agent → `dataverse_validation_result`

The Validation Agent queries `fvsd_dataproduct` for an existing record named "Grad Rate" and resolves governance roles via `systemuser`.

**Existence check:** No record found → `action: "create"`.

The Validation Agent presents to the user before emitting:

> No existing record found for "Grad Rate". This will create a new data product entry.
>
> Governance roles confirmed:
> - Business Owner: **Sarah Chen**
> - Technical Owner: **James Redcloud**
> - Data Steward: **Maria Santos**
>
> ✅ User confirms — proceeding.

```json
{
  "type": "dataverse_validation_result",
  "conversationId": "conv_20240315_142301",
  "table": "fvsd_dataproduct",
  "action": "create",
  "recordId": null,
  "existence_check_completed": true,
  "governance_resolution_completed": true,
  "update_confirmation": "not_required",
  "role_decision": "not_required",
  "role_assignment_mode": "assign_all_roles",
  "bindings": {
    "fvsd_businessowner@odata.bind":  "/fvsd_businessowners(a3f1c2d4-7b8e-4a9f-b2c1-d4e5f6a7b8c9)",
    "fvsd_technicalowner@odata.bind": "/fvsd_technicalowners(b4e2d3c1-8c9f-4b0a-c3d2-e5f6a7b8c9d0)",
    "fvsd_datasteward@odata.bind":    "/fvsd_datastewards(c5f3e4d2-9d0a-4c1b-d4e3-f6a7b8c9d0e1)"
  },
  "resolved_users": {
    "businessOwnerName": "Sarah Chen",
    "technicalOwnerName": "James Redcloud",
    "dataStewardName": "Maria Santos"
  }
}
```

**Key rules enforced:** Action determined by Dataverse query — never inferred. GUIDs resolved from `systemuser` — never guessed. Repeated-digit GUIDs (`11111111-...`) would be rejected.

---

## Step 3 — Payload Agent → `compiled_payload`

The Payload Agent compiles `fabric_response` + `dataverse_validation_result`. It has no MCP access — all values come from the upstream contracts.

```json
{
  "type": "compiled_payload",
  "conversationId": "conv_20240315_142301",
  "table": "fvsd_dataproduct",
  "action": "create",
  "recordId": null,
  "data": {
    "fvsd_name": "Grad Rate",
    "fvsd_dataproducttype": 7,
    "statuscode": 1,
    "fvsd_semanticmodel": "FVSDAnalytics",
    "fvsd_expression": "DIVIDE([Students Graduated], [Students Enrolled], 0)",
    "fvsd_purpose": "Tracks the percentage of enrolled students who graduate within the standard program duration.",
    "fvsd_entities": "Grade 12 cohort",
    "fvsd_category": "Outcomes",
    "fvsd_sensitivity": "Aggregated only",
    "fvsd_rlsdependency": "School RLS",
    "fvsd_copilothint": "Use this measure for graduation tracking. Do not use 'Completion Rate' — that is a different measure.",
    "fvsd_lastreviewed": "2024-02-01",
    "fvsd_enduserdescription": "Grad Rate measures the percentage of Grade 12 students who graduate within the standard program duration. Use this measure when reporting on student outcomes across schools. Aggregated values only — School RLS applies.",
    "fvsd_technicaldescription": "Calculated as DIVIDE([Students Graduated], [Students Enrolled], 0) in the Outcomes table of the FVSDAnalytics semantic model. Depends on Students Graduated and Students Enrolled. Referenced by Grad Rate YoY and Division Summary Card.",
    "fvsd_businessowner@odata.bind":  "/fvsd_businessowners(a3f1c2d4-7b8e-4a9f-b2c1-d4e5f6a7b8c9)",
    "fvsd_technicalowner@odata.bind": "/fvsd_technicalowners(b4e2d3c1-8c9f-4b0a-c3d2-e5f6a7b8c9d0)",
    "fvsd_datasteward@odata.bind":    "/fvsd_datastewards(c5f3e4d2-9d0a-4c1b-d4e3-f6a7b8c9d0e1)"
  }
}
```

**Key rules enforced:** `statuscode: 1` (Draft) because this is a `create`. No system-managed fields (`createdby`, `statecode`). Narratives generated from `fvsd_purpose` and lineage data — not copied verbatim. No MCP calls made.

---

## Step 4 — Upsert Agent → `upsert_result` + `notification_payload`

The Upsert Agent calls `invoke_data_entry` via Power Apps MCP. Dataverse returns a new GUID. The agent then calls `log_for_review` using the Technical Owner identity.

**`upsert_result`:**

```json
{
  "type": "upsert_result",
  "conversationId": "conv_20240315_142301",
  "table": "fvsd_dataproduct",
  "action": "create",
  "recordId": "e7d8f9a0-1b2c-4d3e-a4f5-b6c7d8e9f0a1",
  "status": "success",
  "review_logging_status": "logged"
}
```

**`notification_payload`:**

```json
{
  "type": "notification_payload",
  "status": "success",
  "severity": "info",
  "title": "Data Product Registered — Grad Rate",
  "message": "Grad Rate has been registered as a new data product (Draft). A review task has been assigned to James Redcloud.",
  "entity": "fvsd_dataproduct",
  "recordId": "e7d8f9a0-1b2c-4d3e-a4f5-b6c7d8e9f0a1",
  "timestamp": "2024-03-15T14:23:41Z",
  "agent": "Dataverse Upsert Agent",
  "correlationId": "7f3a9c12-4d8e-4b2f-a1f3-9e8c7d6b5a4e"
}
```

**Key rules enforced:** `recordId` is a real GUID returned by Dataverse — success cannot be emitted without it. `log_for_review` uses the Technical Owner identity (`/systemusers(<GUID>)` form). Both `upsert_result` and `notification_payload` are emitted on every terminal path.

---

## Step 5 — Notification Agent → `delivery_result`

The Notification Agent formats a Teams message and delivers it via DM.

**Teams message delivered to user:**

> ✅ **Grad Rate registered**
>
> Your data product has been registered as a Draft. James Redcloud has been assigned as Technical Owner and a review task has been created.
>
> Record: `e7d8f9a0` · Status: 📝 Draft

**`delivery_result`:**

```json
{
  "status": "delivered",
  "type": "notification_payload",
  "channel": "teams",
  "messageId": "1710509021.123456",
  "error": null,
  "timestamp": "2024-03-15T14:23:43Z",
  "agent": "Notification Agent",
  "correlationId": "7f3a9c12-4d8e-4b2f-a1f3-9e8c7d6b5a4e"
}
```

**Key rules enforced:** Raw JSON not exposed to end users — delivery is a formatted narrative. `correlationId` carried through from Step 1, enabling full audit traceability. `delivery_result` emitted on every terminal path (success or failure).

---

## Fallback path

If any step fails, the failing agent emits a `fallback_payload` and routes directly to the Notification Agent — skipping all remaining steps.

**Example:** Validation Agent finds multiple records named "Grad Rate":

```json
{
  "type": "fallback",
  "reason": "Existence check failed — multiple records found for 'Grad Rate'. Manual disambiguation required.",
  "timestamp": "2024-03-15T14:23:15Z",
  "agent": "Dataverse Validation Agent",
  "correlationId": "7f3a9c12-4d8e-4b2f-a1f3-9e8c7d6b5a4e"
}
```

The Notification Agent delivers a failure DM with the reason. The workflow stops.

---

## See Also

- [Contracts Reference](README.md) — All contract shapes and design principles
- [Notification Payloads](notification-payloads.md) — Full notification contract schemas
- [JSON Schemas](../../schemas/) — Machine-readable Draft 2020-12 schema files
