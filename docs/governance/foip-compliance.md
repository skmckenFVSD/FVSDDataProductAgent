# 🔐 FOIP Compliance

[🏠 Home](../../README.md) › [🛡️ Governance](README.md) › FOIP Compliance

The FVSD Data Product Agent system is designed for full compliance with the **Freedom of Information and Protection of Privacy Act (FOIP)** of Alberta. This page documents how FOIP requirements are enforced across every layer of the agent system.

---

## Overview

FOIP governs how Alberta public bodies — including school divisions — collect, use, disclose, and protect personal information. For the FVSD agent system, the key obligations are:

1. **Purpose limitation** — personal information is used only for the purpose it was collected
2. **Need-to-know access** — disclosure is limited to authorized roles and required contexts
3. **Protection of personal information** — student data is never exposed beyond authorized parties
4. **Accuracy** — data is sourced from authoritative systems; no fabrication
5. **Accountability** — all data handling is traceable and auditable

---

## Student Data Protection

Student data is the most sensitive category in the FVSD system. The following controls are enforced at every layer:

### No Unaggregated Student Records

The Analytics Agent and Documentation Agent never surface individual student-level rows. Every data value returned by the Analytics Agent comes from a pre-defined aggregate Measure in the FVSDAnalytics semantic model.

### Small Group Suppression

When the underlying student count for a result is ≤ 5:

- The result is reported as *"suppressed — small group size"*
- The underlying count is not disclosed
- In comparative queries, **both** results are suppressed if the unsuppressed value could enable re-identification by difference (e.g., total known + one group suppressed → other group calculable)

### RLS Enforcement

Row-level security (RLS) is enforced at the **FVSDAnalytics semantic model** level — not by the agent. The agent:

- Never bypasses RLS for any reason
- Advises the user when their role scope limits the result
- Never infers or substitutes values for RLS-restricted data
- Never discloses which specific records are excluded by RLS

---

## Data Sensitivity Labels

All data products registered in the FVSD system carry a sensitivity label aligned with the FVSDAnalytics model classification:

| Label | Meaning | Access |
|---|---|---|
| **Aggregate Only** | Data is safe only as an aggregate (n > 5) | Authorized school and division roles |
| **School Level** | School-level summaries; no student-level detail | School administrators and above |
| **Division Level** | Division-wide aggregates | Division-level roles only |
| **Restricted** | Highly sensitive — governance roles only | Technical Owner, Data Steward, Administrator |

Sensitivity labels are:
- Sourced from the `fabric_response` contract (`metadata.sensitivity`)
- Stored in the `fvsd_dataproduct` Dataverse record
- Enforced by the Notification Agent (redacts content beyond intended recipients)
- Validated by the Model Validator Agent (checks consistency with model-level classification)

---

## Equity Domain Handling

Equity fields (`[FNMI Category]`, `[ESL Category]`, `[SPED Category]`) are used for authorized equity analysis. FOIP controls:

- These fields use coded indicators (`"Coded"` / `"Not Coded"`) — no individual student identifiers
- Intersectional analysis (e.g., FNMI + SPED) is supported but limited to two dimensions per query
- Results with n ≤ 5 are suppressed regardless of equity domain
- If a domain returns zero rows, the agent reports `Submitted = 0` with disclosure — never infers "no data in the system"

---

## Notification and Communication Controls

The Notification Agent enforces FOIP-aligned communication:

### Redaction

- PII is redacted before delivery beyond intended recipients
- Student identifiers, individual scores, and personal details are never included in notification messages
- Notification content is limited to governance metadata (data product name, operation type, status)

### Delivery Scope

- Default delivery is 1:1 Teams bot chat DM to the initiating user
- Channel delivery is disabled by default (`NOTIFY_TEAMS_ALLOW_CHANNEL = false`)
- Channel delivery requires explicit `delivery = channel` in the payload AND policy flag enabled
- No cross-role or cross-school disclosure in notification content

### End-User Presentation

- All end-user notifications are narrative text — no raw data, no JSON, no field dumps
- Governance metadata is disclosed only at the level appropriate for the recipient's role

---

## Catalog Metadata and FOIP

Data product catalog records (`fvsd_dataproduct`) contain governance metadata — not student data. However, FOIP still applies to:

- **Business Owner, Technical Owner, Data Steward identity** — `systemuser` lookups are read-only and scoped to authorized Dataverse roles
- **Data product purpose descriptions** — must accurately describe the data product's use without disclosing restricted details
- **Sensitivity classification** — must be accurate and consistent with the source semantic model

---

## Agent-Specific FOIP Controls

### Documentation Agent

| Control | Implementation |
|---|---|
| Never fabricates metadata | `status = NOT_FOUND` when object not in Catalog |
| Never infers sensitivity | `metadata.sensitivity = null` when not in surfaced expression |
| Distinguishes surfaced data from interpretation | Interpretation Boundaries section in all documentation |

### Analytics Agent

| Control | Implementation |
|---|---|
| Pre-defined Measures only | No runtime DAX; all aggregation in model |
| Small group suppression | n ≤ 5 → `"suppressed — small group size"` |
| RLS enforcement | Model-level; agent never bypasses |
| No individual records | Measures table only; no raw row access |
| Explicit filter disclosure | Every response names all filters applied |

### Notification Agent

| Control | Implementation |
|---|---|
| PII redaction | Strips PII beyond intended recipients |
| Narrative-only output | No raw JSON, no field dumps to end users |
| Delivery scope enforcement | Default 1:1 DM; channel requires explicit config |
| Idempotent delivery | `correlationId` prevents duplicate disclosures |

### Dataverse Payload and Upsert Agents

| Control | Implementation |
|---|---|
| Whitelist table access | Only `fvsd_dataproduct` and `systemuser` |
| Read-only operations for Payload Agent | `read_query` only — no writes |
| Structured audit logging | All operations emitted to Notification Agent for Agent Feed |

---

## Incident Response

If a FOIP-related concern is identified during agent operation:

1. The affected agent emits a `fallback_payload` with `reason` describing the concern
2. The Notification Agent routes to the appropriate governance role via `review_request` (`target_role = "Data Steward"` or `"Administrator"`)
3. An `audit_event` is logged to Agent Feed with full context
4. No further processing occurs until the human review task is resolved

---

## See Also

- [Governance Framework](README.md) — Full governance principles
- [Audit Framework](audit-framework.md) — Audit event architecture
- [Agent Registry](../architecture/agent-registry.md) — Constitutional limits per agent
