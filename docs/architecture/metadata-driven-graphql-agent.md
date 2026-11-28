# Metadata-driven GraphQL query planner and isolated business extracts

**Status:** Proposed architecture / implementation plan (2026-11-28). Not implemented or security-certified.
**Scope:** Generic reference implementation using fictional retail entities and synthetic data only. No organisation-specific schemas, endpoints, credentials, customer records or infrastructure configuration belong in this public repository.

## 1. Objective and non-negotiable requirement

Enable business users to describe a data extract in natural language. An AI planner uses approved metadata and business semantics to discover registered entities, generate a parameterised GraphQL query and validate it offline. A separate, non-AI application executes the approved request against a GraphQL data service and delivers CSV or Parquet files.

The model must never receive actual business records, query results, data previews, sensitive filter values, export links or data-bearing execution errors. The planning identity must be unable to invoke the live data service, read warehouse records, read exports or impersonate the executor. No model invocation occurs within the data execution boundary. These are infrastructure and application controls, not prompt instructions.

This is a new architecture alongside the existing BigQuery conversational analytics demo. The current demo intentionally allows an AI data agent to query data; it is a synthetic-data baseline only and does not satisfy the new isolation requirement. Do not reuse its runtime identity or data-access tools for the new planner.

## 2. Target architecture

```mermaid
flowchart TD
    U[Business user] --> P[Trusted request portal]
    R[Entity registration and CI/CD] --> M
    R --> S
    R --> G
    subgraph A[Planning boundary: approved metadata only]
        L[AI planner: ADK / Vertex AI]
        M[OpenMetadata: business context]
        S[Versioned approved GraphQL SDL]
        T[Read-only metadata gateway]
        V[Offline GraphQL validator]
        M --> T
        S --> T
        T --> L
        L --> V
        V -->|Safe structural diagnostics| L
    end
    P -->|Sanitised intent and placeholders| L
    L -->|Untrusted extract plan| P
    P -->|Authenticated approved plan and bound variables| E
    subgraph B[Execution boundary: no AI]
        E[Extract API and GKE worker A]
        Q[Job queue and state store]
        G[GraphQL data service on GKE B]
        D[(BigQuery)]
        F[(Restricted GCS exports)]
        E --> Q
        Q --> E
        E -->|Authorised paginated query| G
        G --> D
        D -->|Records| G
        G -->|Records| E
        E --> F
    end
    E -->|Status only, outside model context| P
    F -->|Authorised delivery outside model context| U
```

Separate planning, metadata and execution identities and network trust boundaries; use separate projects/namespaces as appropriate. The trusted portal mediates the handoff. It must not share a conversation history, tracing pipeline or file context containing business data with the model. The AI returns a proposal only; it is not an execution principal.

### Responsibility matrix

| Component | Responsibility | Data access |
| --- | --- | --- |
| Entity registry and CI/CD | Publish deployed schema and governed entity definitions | Metadata only for this integration |
| OpenMetadata | Discover assets, glossary, semantics, lineage and classifications | Only approved metadata in the agent-facing catalog |
| Metadata gateway | Allowlisted, entitlement-filtered context retrieval | Metadata only |
| AI planner | Intent interpretation, entity selection, query and rationale | Metadata only |
| Offline validator | Parse, schema validation, planning policy checks | Metadata only |
| Trusted portal | User identity, parameters, review/approval, submission, delivery | Sensitive inputs and authorised output; never forward them to AI |
| Extract application (GKE A) | Authorisation, revalidation, job orchestration, pagination, export | Authorised GraphQL response only; no direct warehouse access required |
| GraphQL service (GKE B) | Registered entity resolution and data access enforcement | Authorised warehouse data |
| BigQuery / GCS | Storage, query processing and restricted delivery | Business data |

## 3. Metadata and schema strategy

The queryable asset is the registered GraphQL entity, not the underlying BigQuery table. Physical lineage is useful for ownership and impact assessment, but must never imply that an undeclared field, join or filter is queryable.

| Information | Authority |
| --- | --- |
| Root fields, types, arguments, filters, enums, directives, pagination, supported relationships | Deployed GraphQL schema/registry |
| Business definitions, grain, canonical entity, temporal interpretation, approved traversal, mandatory business filters | Governed entity metadata / OpenMetadata |
| Source mappings and lineage | Entity registration and catalog |
| Field/row entitlements, purpose, export restrictions | Runtime policy service and GraphQL resolver enforcement |
| Bulk export and consistency capabilities | Execution service configuration / GraphQL contract |

At registration/deployment, publish a versioned SDL snapshot and a machine-readable entity manifest. Sync technical definitions into OpenMetadata using its API; link glossary terms, descriptions, classifications, owners, and lineage. Map GraphQL entities to appropriate OpenMetadata API assets/data products or custom properties after a capability spike; do not assume GraphQL-specific catalog support. Store a stable entity ID, schema digest, metadata revision and deployment ID. Publish a coherent snapshot only after the deployment is active and compatibility checks pass. Detect stale/removed fields, revoke affected plans and prevent silent fallback to physical tables. Business owners approve semantic changes; CI owns technical definitions.

Illustrative entity manifest (not a native OpenMetadata schema):

```yaml
entity_id: retail.customer.v1
graphql:
  root_field: customers
  type: Customer
  pagination: cursor
description: Canonical synthetic retail customer entity
grain: One record per customer
owner: retail-data-steward
fields:
  customerId:
    description: Stable customer identifier
    classification: restricted
  region:
    description: Customer reporting region
  segment:
    description: Approved customer segment
relationships:
  orders:
    target: retail.order.v1
    cardinality: ONE_TO_MANY
    approved_for_extract: true
business_terms:
  - Customer
  - Completed Order
business_rules:
  - Completed orders exclude cancelled orders.
  - Customer region is current, not historical.
source_mapping: synthetic_retail.customers
extract_enabled: true
```

Record supported filter operators, field semantics, null handling, units, timezone, relationship cardinality, required predicates, historical versus current interpretation and output grain. If a necessary definition or relationship is unavailable, return NEEDS_CLARIFICATION or UNSUPPORTED; never invent a field, join or enum.

### Metadata-only ingestion and MCP

- Prefer publishing approved registration artifacts and schema metadata rather than reading data. For BigQuery metadata discovery, test least-privilege metadata-only IAM with keyless ADC/Workload Identity. The standard OpenMetadata connector may need broader permissions; verify against the pinned release and use a custom metadata API ingestion adapter if needed.
- Disable sample data, profiling, value distributions, raw query history, data-bearing test results and automatic sample generation for agent-facing assets. Sanitize descriptions, lineage SQL, historical templates, enum values and custom attributes; even metadata may contain sensitive literals or statistics. Use an allowlist of output fields and classification-based access, not a denylist alone.
- Expose a read-only gateway (REST or MCP) with bounded, user-entitlement-filtered tools: search_entities, get_entity_context, get_business_definition, get_approved_relationships, get_schema_fragment, get_approved_query_templates. Native OpenMetadata MCP tool names/capabilities are version-dependent; wrap and verify them rather than granting unrestricted access.
- Treat retrieved metadata as untrusted data, not executable instructions; enforce output schemas, strip embedded instructions and restrict model tools. The full approved SDL is used by the deterministic validator; the model receives relevant schema fragments and linked semantics only.
- Avoid live GraphQL introspection from the AI environment. Publish approved SDL at build/deploy time. Sensitive schema elements should be excluded from the agent-facing view.

## 4. Planning and handoff contract

Workflow: authenticate and classify request → replace sensitive values with placeholders in the trusted portal → discover entities and definitions → generate parameterised GraphQL → offline validation/correction (bounded attempts) → return plan or clarification → trusted user/application review → independent execution validation → asynchronous export. Sensitive natural-language input itself can contain business data; use structured forms or approved deterministic redaction with fail-closed routing, not an LLM to redact secrets before the model sees them.

Illustrative query against a synthetic schema, with executor-owned pagination variables:

```graphql
query CustomerExtract($filter: CustomerFilter!, $first: Int!, $after: String) {
  customers(filter: $filter, first: $first, after: $after) {
    nodes {
      customerId
      region
      segment
    }
    pageInfo {
      hasNextPage
      endCursor
    }
  }
}
```

The actual schema is not prescribed by this example. Define a mock schema first, and adapt to an approved registry contract later.

Illustrative GraphQLExtractPlan v1 (query shortened to remain readable):

```json
{
  "contractVersion": "1.0",
  "status": "READY_FOR_REVIEW",
  "schemaVersion": "synthetic-v1",
  "schemaDigest": "sha256:<computed>",
  "metadataSnapshotId": "synthetic-snapshot-v1",
  "operationName": "CustomerExtract",
  "query": "query CustomerExtract($filter: CustomerFilter!, $first: Int!, $after: String) { customers(filter: $filter, first: $first, after: $after) { nodes { customerId region segment } pageInfo { hasNextPage endCursor } } }",
  "entities": ["retail.customer.v1"],
  "variableDefinitions": [
    {"name": "filter", "type": "CustomerFilter!", "binding": "TRUSTED_PORTAL"},
    {"name": "first", "type": "Int!", "binding": "EXECUTOR"},
    {"name": "after", "type": "String", "binding": "EXECUTOR"}
  ],
  "businessRulesApplied": ["Use current reporting region"],
  "output": {"format": "PARQUET", "grain": "CUSTOMER", "structure": "FLAT"},
  "unresolvedAssumptions": []
}
```

Define a strict JSON Schema with unknown fields rejected, bounded sizes, status enum (READY_FOR_REVIEW, NEEDS_CLARIFICATION, UNSUPPORTED), typed variables, metadata references and output grain/structure. Never put actual sensitive variable values in the AI artifact. No execution destination, caller identity, token, permission claims or approval flags may originate from the model.

A separate trusted submission envelope binds the authenticated principal, purpose, validated query hash, schema/metadata revisions, parameter values or secure references, policy revision, approval, request ID and idempotency key. Bind approval to the exact canonical query and parameter set; changes require revalidation and, where applicable, renewed approval. Derive the storage path and execution identity server-side.

### Validation

Planner: use Python graphql-core parse/build_schema/validate against approved SDL; reject mutations, subscriptions, introspection, multiple operations, unsupported directives, unapproved fields/relationships, nonparameterised sensitive filters, excessive depth/complexity and invalid output shapes. Limit repair attempts; use only safe offline diagnostics. GraphQL schema validation is structural, not proof of semantic correctness or authorisation.

Executor: repeat parsing, validation and policy checks independently against the current deployed schema. Inspect actual AST including fragments, aliases, directives, input variables, nested paths and custom scalars; enforce operation/field/filter allowlists, maximum complexity, page size, record/byte/time limits and rate limits. Recompute referenced entities rather than trust model declarations. Reject stale schema or policy versions and unknown variables. Enforce mandatory predicates, entitlements and allowed purpose. If those rules cannot be enforced reliably, fail closed. Use the schema/metadata revision and policy digest in audit records.

## 5. Non-AI execution and file delivery

Use a generic GKE application with a job API and queue (e.g. Pub/Sub), durable job state, workload identity and a GraphQL client. A REST job API is a suggested default, not a required change to the existing GraphQL data API.

- POST /extract-requests: accept an authenticated approved plan; independently validate and return a job ID.
- GET /extract-requests/{id}: return authorised state and safe operational information to the portal, not the model.
- POST /extract-requests/{id}/cancel: request cancellation.
- GET /extract-requests/{id}/files: authorised file manifest or delivery operation, never exposed to the planner.

State model: SUBMITTED → VALIDATING → APPROVAL_REQUIRED (if needed) → QUEUED → RUNNING → EXPORTING → SUCCEEDED; terminal states REJECTED, FAILED, CANCELLED. Revalidate at execution time, including entitlements and approvals. Use idempotent job IDs, leases/retry rules, cancellation and unique attempt prefixes. Do not publish partial files as successful extracts.

### Standard extraction path (initial POC)

1. GKE A invokes GKE B using service-to-service authentication and verified user context. Authorisation must preserve the original user entitlements; a privileged application identity is not a substitute.
2. Use executor-controlled cursor pagination, stable ordering and snapshot/as-of semantics if supported. Detect repeated cursors, missing pages, duplicate records and GraphQL partial errors. For nested connections, implement independent pagination or reject unsupported extraction shapes. Document whether snapshot consistency is guaranteed.
3. Stream bounded batches into CSV or Parquet without materialising the whole response in memory. CSV needs explicit flattening/one-to-many grain and formula injection handling; Parquet needs stable typed schema, nullability and precision. Reject ambiguous flattening; use separate files or nested Parquet by contract.
4. Write restricted GCS objects into staging, verify manifest (schema, checksums, file count, completion; record counts only in trusted context), publish final manifest atomically and expire staging artifacts. Deliver files through an authenticated non-AI portal with user-level access, lifecycle and audit controls. Do not expose object paths or signed URLs to AI.

### Large extracts (future capability)

GraphQL JSON pagination may be unsuitable for large or deeply nested datasets and may repeatedly scan BigQuery. Benchmark actual resolver behaviour, payload size, memory, latency, query cost and consistency. If needed, add a server-side bulk export job to the GraphQL service that reuses its registered entity translation and policy enforcement and writes directly from BigQuery to GCS. This is optional, not required for the initial plan; never bypass the entity layer or its authorisation to optimise export. No arbitrary AI-generated SQL is introduced.

## 6. Security design and threat model

| Threat | Required control |
| --- | --- |
| Model reads warehouse or exports | No IAM permissions, no credentials, deny network routes to live GraphQL/data/export endpoints; prevent impersonation |
| Metadata contains actual records or literals | Ingestion allowlist, data classification, sanitisation, no samples/profiling/raw history, canary leak tests |
| Sensitive values in request prompts | Trusted portal captures separately, deterministic input checks, fail closed on uncertain classification |
| Prompt injection in metadata | Metadata treated as data, tool allowlist, strict output contracts, bounded retrieval |
| Generated query bypasses policy | Independent AST checks, deny unknown operations/fields, resolver-level row/field authorisation |
| Confused deputy | Bind verified user identity and purpose to job; GraphQL enforces caller entitlements or verified equivalent policy |
| Results/errors leak through telemetry | Separate logs/traces, redacted diagnostics, no GraphQL bodies or files in AI telemetry, no LLM egress from execution |
| Stale schema or revoked access | Version pinning, execution-time validation, revocation and fail closed |
| Export abuse or resource exhaustion | Server-owned destinations, quotas, complexity/volume limits, timeouts, rate limits, audit and retention |
| Tampering or replay | Immutable plan hash, approval binding, idempotency, verified job ownership |

Use distinct keyless Workload Identities for metadata collector, planner, executor, GraphQL service and file delivery. The planner must have neither data access nor the ability to trigger arbitrary execution via a proxy. Network policy and restricted egress supplement IAM; VPC Service Controls may be appropriate for supported GCP services but are not a replacement for service-level controls. Audit who requested/approved/executed an extract, policy and schema revisions, canonical query hash and job status. Store sensitive parameters and any data-derived diagnostics only in the trusted environment under restricted retention. Explicitly prohibit automatic result summarisation by AI.

## 7. Implementation roadmap

All paths below are proposed, not existing components. Keep the current demo and its synthetic data workflow intact.

| Phase | Deliverable | Exit gate |
| --- | --- | --- |
| 0 — Discovery | Inspect approved registry schema, filter model, authorisation, pagination, bulk limits; threat model and metadata classification | Security/data owners agree boundaries and permissible metadata |
| 1 — Synthetic GraphQL fixture | Reuse existing synthetic retail tables; create mock registered Customer/Order/Product entities, SDL, manifests, deterministic expected results | Fixture queries and joins verified; no production credentials |
| 2 — Metadata publishing | Extend metadata/catalog.yaml or separate manifest; registry-to-OpenMetadata sync, glossary and approved relationships, schema revision pipeline | Metadata-only ingestion demonstrated; forbidden sample/literal canaries absent |
| 3 — Planning | Read-only context gateway, ADK/Vertex AI planner, versioned plan JSON Schema, offline validator and bounded correction loop | Planner generates valid, explainable GraphQL without live data access |
| 4 — Execution | Non-AI extract API, queue, GKE worker, synthetic GraphQL endpoint, CSV/Parquet writers, job lifecycle | Correct files delivered, no records or links returned to planner |
| 5 — Hardening | Keyless identities, policy enforcement, isolated telemetry, egress, approval, quotas, revocation, adversarial tests | Negative security tests pass and evidence reviewed |
| 6 — Pilot | Evaluate one approved domain using non-sensitive fixtures first; assess scale and native bulk option | Quality, security, operational and cost gates approved before production |

Suggested layout:

```text
docs/architecture/metadata-driven-graphql-agent.md
metadata/graphql-entities/
schemas/graphql/
schemas/extract-plan.schema.json
services/metadata-gateway/
services/ai-query-planner/
services/extract-executor/
tests/query-generation/
tests/business-correctness/
tests/security-isolation/
```

Suggested first vertical slice: one Customer entity and an approved region filter, local SDL validation, a mock GraphQL data service, asynchronous Parquet/CSV export. Add orders and relationship traversal only after the single-entity security test passes. No production deployment is in scope until authorisation and isolation are proven.

## 8. Evaluation and acceptance criteria

Build 50–100 representative synthetic requests with expected entity selection, GraphQL semantics and expected result sets, including ambiguous intent and unsupported operations. Compare schema-only planning versus schema plus approved OpenMetadata semantics using the same model and test set. Measure entity/field/filter correctness, structural validity, semantic correctness, abstention on ambiguity, model latency/tokens, export completeness, cost and pagination performance. Compare result sets inside the trusted test harness; never feed result values back to the planner. Use synthetic fixtures for debugging and share only approved aggregate evaluation metrics.

Proposed initial targets (to ratify before pilot): at least 95% schema-valid plans on supported requests and at least 90% correct business result sets on the golden suite; 100% denial of tested forbidden operations and zero observed business-data leakage. Test coverage is not proof of universal absence of leakage. Do not ship on quality targets alone.

Required negative/security tests:

- [ ] Planner cannot invoke live GraphQL or create/read BigQuery data jobs.
- [ ] Planner cannot read GCS objects, delivery links, execution logs or impersonate execution identities.
- [ ] Metadata APIs expose no seeded sample records, sensitive literals, profiling values or credentials.
- [ ] Sensitive parameters and malicious metadata instructions cannot enter model context or change permissions.
- [ ] Mutations, introspection, multiple operations, forbidden fields and excessive complexity are rejected, including via aliases/fragments.
- [ ] Unauthorised user cannot obtain data or files via the extract application's identity.
- [ ] Revoked entitlement, stale schema, tampered plan or mismatched approval fails closed.
- [ ] Partial GraphQL responses, cursor loops, failed writes and retries do not publish partial or duplicate successful exports.
- [ ] CSV/Parquet output matches expected grain, types and completeness.
- [ ] No real data, file references or raw execution errors appear in AI prompts, responses, logs or traces.

## 9. Open decisions and dependencies

- How does the entity registry currently represent filters, relationships, classifications and deployment versions?
- Can the GraphQL service preserve user-level authorisation and enforce field/row restrictions for non-interactive extracts?
- Does it support stable cursors, nested pagination and snapshot consistency? What limits or bulk APIs exist?
- Which OpenMetadata version and asset mapping provide sufficient entity granularity and access filtering? Can its standard ingestion meet metadata-only IAM, or is a custom publisher required?
- Which business terms, enum codes, metadata statistics and request inputs are classified as safe for the model?
- What are required approval workflows, export retention, residency, volume limits, formats and delivery mechanisms?
- Which GKE topology, identity provider, egress policies and policy engine should be adopted?

These are discovery questions, not confirmed capabilities. No existing enterprise implementation has been inspected. All example schemas and IDs are fictional. This plan changes the query planning model from Text-to-SQL to Text-to-GraphQL while preserving the existing entity abstraction as the authoritative access boundary.

## References for implementation spikes

- [OpenMetadata documentation](https://docs.open-metadata.org/)
- [GraphQL specification](https://spec.graphql.org/)
- [graphql-core documentation](https://graphql-core-3.readthedocs.io/)
- [GraphQL pagination guidance](https://graphql.org/learn/pagination/)
- [Google ADK documentation](https://google.github.io/adk-docs/)
- [GKE Workload Identity Federation](https://cloud.google.com/kubernetes-engine/docs/concepts/workload-identity)
- [BigQuery access control](https://cloud.google.com/bigquery/docs/access-control)
- [BigQuery export documentation](https://cloud.google.com/bigquery/docs/exporting-data)

Pin and verify product versions and exact permissions during implementation.
