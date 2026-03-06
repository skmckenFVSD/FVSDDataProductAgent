# 🏭 Fabric Lakehouse Schema

[🏠 Home](../../README.md) › [🗄️ Data Model](README.md) › Fabric Lakehouse Schema

The **FVSDAnalyticDocumentation Lakehouse** contains two tables — **Catalog** and **Lineage** — that serve as the authoritative source for all semantic model documentation in the FVSD system. The Documentation Agent reads exclusively from these tables.

---

## 🗺️ Lakehouse Overview

| Property | Value |
|---|---|
| **Lakehouse name** | FVSDAnalyticDocumentation Lakehouse |
| **System** | Microsoft Fabric |
| **Accessed by** | FVSD Analytics Documentation Agent (read via Fabric MCP) |
| **Tables** | Catalog, Lineage |
| **ASD enforcement** | Values are surfaced exactly as stored — never fabricated, inferred, or recomputed |

---

## 💡 Why the Schema Is Designed This Way

The structure of the FVSDAnalyticDocumentation Lakehouse — two tables, extracted from the semantic model, populated by a Gen2 Dataflow — is not an implementation detail. It is the result of a deliberate choice documented in *Stop Writing Documentation. Start Extracting It.*:

> *Documentation has always been treated as something separate from the system it describes. It is written after the model is built. It lives in a different tool. It is maintained by a different person on a different schedule. This is why it drifts. Not because anyone intends it to drift — but because the gap between artifact and description is always growing.*

### 🔄 Extraction, Not Authorship

The Catalog and Lineage tables are not written by humans. They are extracted from the semantic model using two mechanisms:

**`INFO.CALCDEPENDENCY()`** — a DAX system function that returns the full dependency graph of every calculated object in the model. Run via Gen2 Dataflow, it populates the Lineage table with every reference relationship: which measures reference which other measures, which columns, which tables. This is not inferred or reconstructed — it is read directly from the model's internal dependency tree.

**Structured comment blocks** — metadata embedded directly inside DAX expressions. When a measure's expression contains a structured block beginning with `/* Measure Name:`, the Documentation Agent extracts the fields exactly as written. `Purpose`, `Category`, `Sensitivity`, `RLS Dependency`, `Copilot Hint`, `Last Reviewed` — these are not authored separately. They are maintained inside the artifact they describe.

```
Documentation written inside the expression
cannot drift from the expression.
It is the expression.
```

### 📄 The Payload as Living Documentation

When the Documentation Agent reads the Catalog and Lineage tables and assembles the `fabric_response`, it is producing documentation — not as a deliverable, but as a contract. The `fabric_response` is the structured, validated, machine-readable form of the semantic model's meaning at the moment of query.

> *The payload becomes the contract. The contract is the documentation.*

This is why the Authoritative Source Doctrine (ASD) prohibits fabrication and inference: values must be surfaced exactly as stored because the tables are the source of truth. The moment an agent infers a value not present in the tables, the chain from model to contract is broken — and documentation drift begins again, this time inside the agent layer.

### 🚫 Why `null` Is the Right Answer

When a metadata field is not present in the surfaced expression, its contract value is `null`. This is not a failure state. It is an honest representation of what the model contains.

A system that fills missing metadata with estimates, defaults, or inferences creates the same problem that structured comment blocks were designed to solve: a gap between what the documentation says and what the model contains. `null` is the signal that the documentation work is not yet complete — and it is more useful than a confident wrong answer.

---

## 📐 Entity Relationship — Catalog & Lineage

```mermaid
erDiagram
    CATALOG {
        string Source "Lakehouse or dataset name"
        string Name PK "Authoritative object identifier"
        string Type "Measure | Column | Hierarchy | Table"
        string Table "Containing table"
        string Expression "DAX formula or null"
    }

    LINEAGE {
        string Source "Lakehouse or dataset name"
        string Name FK "Source object (references Catalog.Name)"
        string Type "Type of source object"
        string Table "Containing table of source"
        string Expression "Expression of source (if surfaced)"
        string ReferencedName FK "Target object (may reference Catalog.Name)"
        string ReferencedType "Type of referenced object"
        string ReferencedTable "Containing table of referenced object"
        string ReferencedExpression "Expression of referenced object"
        string Query "Extraction query (optional)"
    }

    CATALOG ||--o{ LINEAGE : "Name = outgoing edges"
    CATALOG ||--o{ LINEAGE : "ReferencedName = incoming edges"
```

> **Lineage direction:** `Lineage.Name` references `Lineage.ReferencedName`. An object may appear as a source (`Name`), a target (`ReferencedName`), both, or neither.

---

## 📘 Catalog Table

The Catalog table stores identity and expression metadata for all documented objects in the FVSD semantic model.

### Catalog Table Schema

| Column Name | Type | Description |
|---|---|---|
| `Source` | String | Name of the lakehouse or dataset where the object resides |
| `Name` | String | Identity of the documented object — the authoritative identifier for all resolution |
| `Type` | String | Object type: `Measure`, `Column`, `Hierarchy`, `Table` |
| `Table` | String | The table that contains the object |
| `Expression` | String / null | Full surfaced expression (DAX formula, column expression, etc.) — `null` if not applicable |

### Object Resolution

Object identity is resolved exclusively from `Catalog.Name`:

1. Normalize the identifier (trim whitespace, case-insensitive match)
2. If `Catalog.Name` contains an exact case-insensitive match → object is valid (`FOUND`)
3. If no match exists → object is not found (`NOT_FOUND`)
4. An object with zero lineage edges is still valid if it appears in `Catalog.Name`

### Catalog → Contract Mapping

| Catalog Column | `fabric_response` Field |
|---|---|
| `Name` | `canonical_object` |
| `Type` | `canonical_object_type` |
| `Table` | `canonical_table` |
| `Expression` | `canonical_expression` |

---

## Lineage Table

The Lineage table stores directional dependency edges — which objects reference which other objects within the semantic model.

### Lineage Table Schema

| Column Name | Type | Description |
|---|---|---|
| `Source` | String | Name of the lakehouse or dataset where the lineage was extracted |
| `Name` | String | Source object — whose expression references other objects |
| `Type` | String | Type of the source object |
| `Table` | String | Table containing the source object |
| `Expression` | String / null | Expression of the source object (if surfaced) |
| `ReferencedName` | String | Target object — the object being referenced |
| `ReferencedType` | String | Type of the referenced object |
| `ReferencedTable` | String | Table containing the referenced object |
| `ReferencedExpression` | String / null | Expression of the referenced object (if surfaced) |
| `Query` | String / null | Optional extraction query used during lineage evaluation |

### Lineage Semantics

Lineage is modeled as a **directional edge list**:

```
Name ──────references──────► ReferencedName
(source object)               (target object)
```

| Direction | Lineage.Column | Meaning |
|---|---|---|
| **Outgoing** | `Lineage.Name = canonical_object` | Objects that `canonical_object` references |
| **Incoming** | `Lineage.ReferencedName = canonical_object` | Objects that reference `canonical_object` |

**Important rules:**
- Empty arrays are valid — not all objects have lineage edges
- Lineage is surfaced only, never inferred or reconstructed
- The presence or absence of lineage rows does not determine whether an object exists (Catalog.Name is authoritative)
- If no edges exist, diagrams show a single node with no connections

### Lineage Edge Example

A measure `Assessment (Median Score – Difference)` that references `Assessment (Median Score)`:

```
Lineage Row:
  Name:              "Assessment (Median Score – Difference)"
  Type:              "Measure"
  Table:             "Measure"
  ReferencedName:    "Assessment (Median Score)"
  ReferencedType:    "Measure"
  ReferencedTable:   "Measure"
```

For `Assessment (Median Score)`:
- **Outgoing lineage** — rows where `Lineage.Name = "Assessment (Median Score)"` (what it references)
- **Incoming lineage** — rows where `Lineage.ReferencedName = "Assessment (Median Score)"` (what references it — including this row)

---

## Structured Metadata Extraction

When structured comment blocks exist within `Expression` or `ReferencedExpression` fields, the Documentation Agent may extract metadata. The following fields are extracted **exactly as written** — no inference or modification:

| Metadata Field | Contract Mapping | Example Value |
|---|---|---|
| `Measure Name` | (informational) | `"Assessment (Median Score)"` |
| `Purpose` | `metadata.purpose` | `"Returns the median assessment score for the selected filter context"` |
| `Entities` | `metadata.entities` | `"Assessments"` |
| `Category` | `metadata.category` | `"Scoring"` |
| `Copilot Hint` | `metadata.copilot_hint` | `"Use for all median score queries across assessment types"` |
| `Sensitivity` | `metadata.sensitivity` | `"Aggregate Only"` |
| `RLS Dependency` | `metadata.rls_dependency` | `"School, Grade, Year"` |
| `Last Reviewed` | `metadata.last_reviewed` | `"2025-09-01"` |

If a field is not present in the surfaced expression, its contract value remains `null`.

### Example Structured Comment Block

```dax
/* Measure Name: Assessment (Median Score)
   Purpose: Returns the median assessment score for the selected filter context
   Entities: Assessments
   Category: Scoring
   Copilot Hint: Use for all median score queries across assessment types
   Sensitivity: Aggregate Only
   RLS Dependency: School, Grade, Year
   Last Reviewed: 2025-09-01 */
MEDIANX( FILTER( Assessments, [Exempt] = FALSE ), [Standard Score] )
```

---

## FVSDAnalytics Semantic Model

The Analytics Agent uses a separate semantic model — **FVSDAnalytics** — in the Assessment Screening workspace. This is distinct from the Documentation Lakehouse.

### Tables in Scope

| Table | Grain | Key Filter Fields |
|---|---|---|
| `Assessments` | One row per student assessment event | `[Grade at Assessment]`, `[School at Assessment]`, `[School Year]`, `[Period]` |
| `Interventions` | One row per student intervention instance | `[Grade at Intervention]`, `[School at Intervention]`, `[School Year]`, `[Period]` |
| `Measure` | All 67 pre-defined analytical Measures | `[Measure Name]` |

### Measure Table

The `Measure` table contains all authorized analytical Measures. The Analytics Agent may only use named Measures from this table — no runtime DAX construction.

**Key Measure categories:**

| Category | Examples |
|---|---|
| Participation | `Submitted`, `Submitted %`, `Submitted (Growth)` |
| Scoring | `Assessment (Median Score)`, Average, Min, Max, Percentile variants |
| Intervention impact | `Assessment (Median Score – Intervention Only)`, `– No Intervention`, `– Difference` |
| Growth | `Assessment (Growth – Period)`, `(Growth – Year)`, `(Growth – Label)` |
| Trends | `Trend (Current/Previous/Year)`, Upper/Lower Bound, Labels |
| Statistical significance | `Hedges G`, `Paired T-Test` |
| Classroom complexity | `Student (Complexity Weighting)`, `Teacher (Complexity Weighting)`, `STR KPI` |

### Score Field Selection by Assessment Group

| Assessment Group | Score Field | Notes |
|---|---|---|
| PNSA | `[Raw Score]` | Include `[PNSA Question No] = 0` unless question-level in scope |
| LeNS, ADLOF | `[Raw Score]` | Standard |
| WRAT-5, TOWRE, all others | `[Standard Score]` | Standard |

### Equity Filters

Equity fields exist in both `Assessments` and `Interventions`. Apply from whichever table is in context.

| Domain | Filter | Column |
|---|---|---|
| FNMI | `[FNMI Category] = "Coded"` | `Assessments` or `Interventions` |
| ESL | `[ESL Category] = "Coded"` | `Assessments` or `Interventions` |
| SPED | `[SPED Category] = "Coded"` | `Assessments` or `Interventions` |
| General Population | All three = `"Not Coded"` | `Assessments` or `Interventions` |

---

## See Also

- [Data Model Overview](README.md) — All data stores
- [Dataverse Schema](dataverse-schema.md) — `fvsd_dataproduct` table reference
- [Fabric Output Contract](../contracts/fabric-output-contract.md) — How Catalog and Lineage data is surfaced in the `fabric_response`
- [Agent Registry — Documentation Agent](../architecture/agent-registry.md#fvsd-analytics-documentation-agent) — Documentation Agent behavior
