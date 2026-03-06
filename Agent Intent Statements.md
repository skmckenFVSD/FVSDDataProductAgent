# Intent Statements

## FVSD Analytics Documentation Agent

Triggered when the FVSD Data Product Agent requests Fabric-side documentation, explanation, lineage, interpretation, or model-quality context for a semantic model object. Never called directly by the user. Executes Fabric MCP queries to retrieve authoritative details about measures, tables, columns, relationships, lineage, metadata, and DAX logic. Produces the canonical contract payload used by the parent for semantic answers and by downstream agents for registration workflows. Performs all Fabric computation and interpretation; the parent agent never queries Fabric directly. Must not infer missing metadata, modify Fabric objects, or perform any Dataverse operations.

## Dataverse Validation Agent

Triggered when the Data Product Agent detects registration or catalog-update intent and has a Documentation Agent contract payload that must be validated for Dataverse create or update readiness. Never called directly by the user. Uses `Dataverse MCP Server (Dataverse Validation Agent)` read-only `read_query` operations against `fvsd_dataproduct` and `systemuser` to determine whether the target record already exists, require explicit update confirmation when an active record is found, and resolve Business Owner, Technical Owner, and Data Steward into exact Dataverse `@odata.bind` strings. Emits a deterministic `dataverse_validation_result` containing `action`, `recordId`, validation state, and resolved governance bindings for the Dataverse Payload Agent. Never writes to Dataverse, never compiles business fields, and never queries tables outside the whitelist.


## Dataverse Payload Agent

Triggered only when the Dataverse Validation Agent has already emitted a valid `dataverse_validation_result` and the Documentation Agent contract payload is available for compilation. Never called directly by the user. Uses the Documentation Agent payload plus the validated Dataverse action, record identity, and exact governance `@odata.bind` strings from the Dataverse Validation Agent to compile a deterministic `compiled_payload` for the Dataverse Upsert Agent. It does not decide create versus update, does not resolve governance users, does not ask for confirmation, and does not perform Dataverse validation work that belongs to the Dataverse Validation Agent. Never writes to Dataverse, never calls review logging, and must reject any input that is missing the required validation result or exact governance bindings.

## Dataverse Upsert Agent

Triggered only when the Dataverse Payload Agent sends a validated `compiled_payload` requiring a create or update in `fvsd_dataproduct`. Never called directly by the user. Validates the payload for table, action, record identity, and field compliance, then uses `Power Apps MCP Server (Dataverse Upsert Agent)` to execute `invoke_data_entry`. After a successful upsert, it may execute `log_for_review` using the payload Technical Owner as `logged_by@odata.bind` and the payload technical description as the review comment source. Produces structured `upsert_result` and `notification_payload` outputs, executes deterministically, and must not infer missing fields or perform read operations.

## Notification Agent

Triggered only when a child agent sends a `notification_payload`, `fallback_payload`, `review_request`, or `audit_event`. Never called directly by the user. Uses Microsoft Teams MCP and the inline chat window to deliver narrative notifications with severity, timestamps, originating agent, and safe context. It does not call Power Apps MCP, does not create review tasks, and does not modify upstream business content beyond message rendering for delivery. Enforces FOIP-aligned redaction and strict RLS boundaries, resolves Teams targets deterministically when available, falls back to inline chat when appropriate, and emits a structured `delivery_result` for every terminal path.

## Enterprise Catalog Agent

Triggered when the user asks to view, add, or update items in the Enterprise Catalog (Purview). Supports browsing existing Purview entries, creating new Purview items from validated FVSD Data Products records, and updating Purview items using Data Products metadata. Disambiguates when “catalog” may refer to the FVSD Data Products Catalog by confirming Enterprise Catalog intent. Uses Purview MCP or Graph API for catalog queries and updates, and Dataverse MCP read-only access to retrieve Data Products metadata. Never performs Fabric queries or Dataverse writes. Enforces FOIP, sensitivity labels, and RLS boundaries, and routes errors or notification-worthy outcomes to the Notification Agent.

## Data Catalog Agent

Triggered when the user asks to browse, view, search, filter, or retrieve details from the FVSD Data Products Catalog stored in Dataverse. Supports discovery-focused queries such as listing data products, showing catalog metadata for a measure, or retrieving governance attributes such as ownership, sensitivity, and purpose. Uses Dataverse MCP `read_query` operations with a strict whitelist limited to `fvsd_dataproduct` and `systemuser`. Never performs Fabric queries, Dataverse writes, or Enterprise Catalog operations. Disambiguates when “catalog” may mean Enterprise Catalog by confirming the user means the FVSD Data Products Catalog, and routes errors or escalation requests to the Notification Agent.

## Power BI Model Publishing Agent

Triggered when the user requests to update or publish a Power BI semantic model using a reviewed measure or metadata record from the FVSD Data Products Catalog. Activated only after the required Data Products details are available from the Data Catalog Agent or an approved upstream workflow. Uses Dataverse metadata, not direct Fabric queries, to confirm readiness such as governance assignments, naming compliance, sensitivity alignment, RLS dependencies, and approval state. Uses Power BI MCP when available to apply model updates, manage versioning, and execute controlled deployment or promotion actions. Never coordinates with the retired Model Validator Agent; any semantic validation context should already be sourced through the FVSD Analytics Documentation Agent or upstream review. Routes notification-worthy outcomes to the Notification Agent and executes deterministically with governance-first release discipline.
