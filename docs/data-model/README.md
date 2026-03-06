# 🗄️ Data Model

[🏠 Home](../../README.md) › Data Model

The FVSD Data Product Agent system interacts with three primary data stores: Microsoft Dataverse, Microsoft Fabric Lakehouse, and the FVSDAnalytics semantic model in Fabric. This section documents the schemas, access patterns, and governance constraints for each.

---

## Data Store Overview

| Store | System | Purpose | Agent Access |
|---|---|---|---|
| **`fvsd_dataproduct` table** | Microsoft Dataverse | Data product registration, state, and governance metadata | Payload Agent (read), Upsert Agent (write), Data Catalog Agent (read), Enterprise Catalog Agent (read) |
| **FVSDAnalyticDocumentation Lakehouse** | Microsoft Fabric | Semantic model documentation — Catalog and Lineage tables | Documentation Agent (read via Fabric MCP) |
| **FVSDAnalytics Semantic Model** | Microsoft Fabric | Assessment and intervention analytics | Analytics Agent (read via data tool) |

---

## Access Patterns by Agent

| Agent | Store | Operation | Tables |
|---|---|---|---|
| Dataverse Payload Agent | Dataverse | `read_query` | `fvsd_dataproduct`, `systemuser` |
| Dataverse Upsert Agent | Dataverse | `create_row`, `update_row` | `fvsd_dataproduct` |
| Data Catalog Agent | Dataverse | `read_query` | `fvsd_dataproduct`, `systemuser` |
| Enterprise Catalog Agent | Dataverse | `read_query` | `fvsd_dataproduct` (metadata retrieval) |
| Documentation Agent | Fabric Lakehouse | Read (Fabric MCP) | Catalog, Lineage |
| Analytics Agent | Fabric Semantic Model | Query (data tool) | Assessments, Interventions, Measure |

---

## Governance Constraints

| Constraint | Applies To |
|---|---|
| No writes outside `fvsd_dataproduct` | Dataverse Upsert Agent |
| Read-only access to `systemuser` | Payload Agent, Data Catalog Agent |
| Whitelist table enforcement | All Dataverse-accessing agents |
| No raw row exposure | Analytics Agent (aggregate Measures only) |
| ASD (Authoritative Source Doctrine) | Documentation Agent (Catalog and Lineage tables only) |
| RLS enforcement | Analytics Agent (enforced at model level) |

---

## See Also

- [Dataverse Schema](dataverse-schema.md) — `fvsd_dataproduct` table field reference
- [Fabric Lakehouse Schema](fabric-lakehouse-schema.md) — Catalog and Lineage table column reference
- [Agent Registry](../architecture/agent-registry.md) — Which agent accesses which data store
- [Contracts Reference](../contracts/README.md) — Payload schemas that carry data model values
