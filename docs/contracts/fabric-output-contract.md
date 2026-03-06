# 📄 Fabric Output Contract

[🏠 Home](../../README.md) › [📋 Contracts](README.md) › Fabric Output Contract

The **FVSD Analytics Documentation Agent** produces a structured `fabric_response` JSON contract for every documentation query. This contract is the authoritative source for all downstream agent operations in the Data Product lifecycle.

---

## Purpose

The `fabric_response` contract serves as the single ground truth for:

- Object identity and type (Measure, Column, Hierarchy, Table)
- Surfaced DAX expressions and structured metadata
- Directional lineage edges (outgoing and incoming dependencies)
- Downstream payload assembly by the Dataverse Payload Agent
- Lineage exploration by the Lineage Explorer Agent
- Validation checks by the Model Validator Agent
- Analytical coaching by the Analytics Coach

All downstream agents must use the received `fabric_response` without modification or re-interpretation.

---

## Contract Schema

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

---

## Field Reference

### Root Fields

| Field | Type | Description |
|---|---|---|
| `status` | `string` | `"FOUND"` when `canonical_object` matches `Catalog.Name`; `"NOT_FOUND"` otherwise |
| `canonical_object` | `string` | Identity of the documented object — maps to `Catalog.Name` |
| `canonical_object_type` | `string` | Object type — maps to `Catalog.Type` (e.g., `Measure`, `Column`, `Hierarchy`, `Table`) |
| `canonical_table` | `string` | Table containing the object — maps to `Catalog.Table` |
| `canonical_expression` | `string \| null` | Full surfaced expression — maps to `Catalog.Expression`; `null` if not present |
| `source` | `string` | Always `"FVSDAnalyticDocumentation Lakehouse (Catalog and Lineage Tables)"` |
| `values_as_of` | `string` | Timestamp of the Lakehouse data used |

### `lineage` Object

Lineage is modeled as a directional edge list. Each item in `outgoing` and `incoming` represents one surfaced dependency row from the Lineage table.

| Field | Type | Description |
|---|---|---|
| `lineage.outgoing` | `array` | Rows where `Lineage.Name = canonical_object` — objects that `canonical_object` references |
| `lineage.incoming` | `array` | Rows where `Lineage.ReferencedName = canonical_object` — objects that reference `canonical_object` |

**Lineage edge item structure:**

```json
{
  "name": "",
  "type": "",
  "table": "",
  "expression": null,
  "referenced_name": "",
  "referenced_type": "",
  "referenced_table": "",
  "referenced_expression": null
}
```

**Important:**
- Empty arrays (`[]`) are valid — not all objects have lineage edges
- Lineage is surfaced only, never inferred or reconstructed
- If no edges exist, lineage must show a single node with no connections

### `metadata` Object

Extracted from structured comment blocks within `Expression` or `ReferencedExpression` fields, when present.

| Field | Type | Description |
|---|---|---|
| `purpose` | `string \| null` | Business purpose of the object |
| `entities` | `string \| null` | Data entities the object relates to |
| `category` | `string \| null` | Classification category |
| `copilot_hint` | `string \| null` | Guidance for Copilot surface rendering |
| `sensitivity` | `string \| null` | Data sensitivity label |
| `rls_dependency` | `string \| null` | Row-level security dependency notes |
| `last_reviewed` | `string \| null` | Date of last governance review |

All metadata fields default to `null` when not present in the surfaced expression. No inference or fabrication is permitted.

---

## Object Resolution Rules

Object identity is resolved exclusively from the Catalog table using a deterministic algorithm:

1. **Normalize the identifier**
   - Trim whitespace
   - Match case-insensitively
   - Preserve original casing in all outputs

2. **Resolve identity**
   - If `Catalog.Name` contains an exact case-insensitive match → `status = "FOUND"`
   - If no match exists → `status = "NOT_FOUND"`

3. **No lineage-based resolution**
   - The presence or absence of lineage rows never determines whether an object exists
   - An object with zero outgoing or incoming lineage edges is still valid if it appears in `Catalog.Name`

---

## Invocation Routing

The Documentation Agent adapts its output based on the calling surface:

| Caller | Output Format |
|---|---|
| User-facing (365Chat, Fabric Copilot) | Structured Markdown — human-readable documentation |
| Agent-to-agent (Data Products Agent) | JSON contract (this schema) |
| Override (`contract=true` or "show contract") | JSON contract regardless of caller |

When called by the Data Product Agent, the agent always returns the JSON contract. Markdown rendering is handled by the orchestrator for user-facing surfaces.

---

## Rendering Modes

When rendering for user-facing surfaces, the Documentation Agent produces four rendering modes:

| Mode | Contents |
|---|---|
| `summary` | Plain-language purpose, use, and key metadata |
| `technical` | Surfaced expressions, lineage context, governance notes |
| `audit` | Full contract fields for governance review |
| `minimal` | Identity and purpose only |

Rendering mode never affects the underlying contract values.

---

## Example Contract — Measure Found

```json
{
  "status": "FOUND",
  "canonical_object": "Assessment (Median Score)",
  "canonical_object_type": "Measure",
  "canonical_table": "Measure",
  "canonical_expression": "/* Measure Name: Assessment (Median Score)\n   Purpose: Returns the median assessment score for the selected filter context\n   Entities: Assessments\n   Category: Scoring\n   Sensitivity: Aggregate Only\n   RLS Dependency: School, Grade, Year\n   Last Reviewed: 2025-09-01 */\nMEDIANX( FILTER( Assessments, ... ), [Standard Score] )",
  "lineage": {
    "outgoing": [
      {
        "name": "Assessment (Median Score)",
        "type": "Measure",
        "table": "Measure",
        "expression": null,
        "referenced_name": "Standard Score",
        "referenced_type": "Column",
        "referenced_table": "Assessments",
        "referenced_expression": null
      }
    ],
    "incoming": [
      {
        "name": "Assessment (Median Score – Difference)",
        "type": "Measure",
        "table": "Measure",
        "expression": null,
        "referenced_name": "Assessment (Median Score)",
        "referenced_type": "Measure",
        "referenced_table": "Measure",
        "referenced_expression": null
      }
    ]
  },
  "metadata": {
    "purpose": "Returns the median assessment score for the selected filter context",
    "entities": "Assessments",
    "category": "Scoring",
    "copilot_hint": null,
    "sensitivity": "Aggregate Only",
    "rls_dependency": "School, Grade, Year",
    "last_reviewed": "2025-09-01"
  },
  "source": "FVSDAnalyticDocumentation Lakehouse (Catalog and Lineage Tables)",
  "values_as_of": "2026-03-05T09:00:00Z"
}
```

## Example Contract — Object Not Found

```json
{
  "status": "NOT_FOUND",
  "canonical_object": "Assessment (Unknown Measure)",
  "canonical_object_type": null,
  "canonical_table": null,
  "canonical_expression": null,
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
  "values_as_of": "2026-03-05T09:00:00Z"
}
```

---

## Data Sources

| Table | Role | Key Columns |
|---|---|---|
| Catalog | Identity and expression metadata | `Source`, `Name`, `Type`, `Table`, `Expression` |
| Lineage | Directional dependency edges | `Name`, `Type`, `Table`, `Expression`, `ReferencedName`, `ReferencedType`, `ReferencedTable`, `ReferencedExpression`, `Query` |

**Full schema reference:** [Fabric Lakehouse Schema](../data-model/fabric-lakehouse-schema.md)

---

## See Also

- [Contracts Overview](README.md) — All payload contracts
- [Agent Registry — Documentation Agent](../architecture/agent-registry.md#fvsd-analytics-documentation-agent) — Authoritative agent detail
- [Fabric Lakehouse Schema](../data-model/fabric-lakehouse-schema.md) — Catalog and Lineage table column reference
