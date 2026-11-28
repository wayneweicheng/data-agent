# Configuration-driven GraphQL entity registration

**Status:** Proposed reference architecture and implementation plan — 2026-11-28.
**Related design:** [Metadata-driven GraphQL query planner and isolated business extracts](metadata-driven-graphql-agent.md).
**Scope:** Generic, synthetic retail examples only. No private organisation information, real endpoints, production credentials or business records belong in this public repository.

## 1. Objective and architecture decision

Routine entity onboarding and evolution must require only a reviewed configuration change and a CI/CD release. The GraphQL application image remains unchanged. The platform implements generic capabilities once; data owners use them declaratively for each entity.

Supported configuration-only changes should include registering existing BigQuery tables/views, exposing or deprecating fields, mapping physical columns to stable API names, enabling supported filters/sorts, defining supported relationships and fixed business predicates, updating business metadata, and configuring governed access policies. The platform team owns new connectors, operators, authentication mechanisms and expression primitives. Changes to physical tables/views still require their own data pipeline or migration; registration does not alter the database.

This pattern is independent of AI. Existing applications benefit from the same data API, while an isolated AI planner can discover approved entities and generate GraphQL without querying business data.

## 2. Control plane versus data plane

```mermaid
flowchart TD
    subgraph CP[Control plane]
        C[Entity configuration Git repo]
        S[Security policy config with separate approval]
        B[BigQuery metadata API]
        V[Validate and compile registry]
        T[Compatibility and integration tests]
        A[Signed immutable registry release]
        C --> V
        S --> V
        B --> V
        V --> T --> A
    end
    subgraph DP[Data plane - trusted GKE runtime]
        L[Registry loader]
        G[Generated GraphQL schema]
        R[Generic resolver and logical query planner]
        P[Policy enforcement]
        Q[BigQuery SQL compiler]
        D[(BigQuery governed tables/views)]
        L --> G --> R --> P --> Q --> D
    end
    A --> L
    U[Authorised GKE client] --> G
    E[Non-AI extract worker] --> G
    A --> M[Activation and metadata publisher]
    L -->|Verified active release| M
    M --> O[OpenMetadata approved business context]
    M --> H[Approved versioned GraphQL SDL]
    O --> I[Isolated AI planner]
    H --> I
```

No model is called by the data plane. The AI has no network route or identity for the live GraphQL endpoint, BigQuery business rows or exported files. Publishing a schema is not granting data access.

| Source of truth | Owner |
| --- | --- |
| Entity contract, field mappings, filters, joins and operational limits | Entity configuration repository |
| Access policies and entitlement enforcement | Security policy owners and trusted runtime |
| Physical schema and transformations | Warehouse/data product owners |
| Generated SDL and executable registry | Immutable build artifacts |
| Business glossary and separately governed definitions | OpenMetadata/data stewards |
| Active deployment version | Release controller and verified runtime |

Avoid dual editing of generated artifacts. Config references stable glossary IDs; steward-owned descriptions in OpenMetadata follow explicit ownership rules instead of being overwritten indiscriminately.

## 3. Repository and versioning model

Target production split (illustrative repositories, not yet created):

```text
graphql-platform/
  src/registry/          # typed loader, compiler, validation
  src/schema/            # SDL generation, scalars, resolver attachment
  src/resolvers/         # generic root and relationship resolvers
  src/planner/           # selection tree, logical IR, pagination
  src/policy/            # authorization and mandatory predicates
  src/connectors/        # BigQuery first
  tests/
  Dockerfile

graphql-entity-config/
  entities/retail/
    customer.yaml
    order.yaml
    product.yaml
    completed-order.yaml
  policies/
  environments/
  glossary-references/
  contracts/
  tests/queries/
  tests/expected-results/
  deployment/
  .github/workflows/
  CODEOWNERS
```

For this repository's POC, use separate directories in the same repo (e.g. services/graphql-platform and config/graphql-entities) with logically separate release pipelines. Reuse synthetic retail fixtures where compatible, or add a clearly named isolated fixture dataset. Do not modify the existing conversational agent's behaviour.

Track engine image digest, config API version, registry release digest, SDL digest and policy revision separately. Pin the compiler version and minimum supported runtime version in the manifest. Runtime must reject incompatible, unsigned or corrupted bundles.

## 4. Concrete configuration contract

Use strict typed models (Pydantic or equivalent) and a published JSON Schema. YAML is an authoring format; the compiler emits a canonical typed registry. Reject duplicate YAML keys, unknown properties, unresolved references, unsupported operators, invalid identifiers, naming collisions and inheritance cycles. Do not evaluate arbitrary code, templated SQL or YAML object constructors.

The examples below assume a **fictional** BigQuery orders table/view with order_id, customer_id, tenant_id, order_date, order_status, total_amount, currency, is_deleted and optional sales_channel. Assume a logical composite key (tenant_id, order_id); enforce/test uniqueness and non-nullability. BigQuery key declarations are not a substitute for data validation.

### entities/retail/order.yaml

```yaml
apiVersion: data-platform/v1
kind: Entity
metadata:
  name: order
  domain: retail
  owner: retail-data-team
  description: Canonical synthetic order entity
spec:
  source:
    connector: bigquery
    sourceRef: retail-orders
  graphql:
    typeName: Order
    queryName: orders
  internalFields:
    tenantId: {column: tenant_id, type: String, nullable: false}
    isDeleted: {column: is_deleted, type: Boolean, nullable: false}
  fields:
    orderId: {column: order_id, type: ID, nullable: false}
    customerId: {column: customer_id, type: ID, nullable: false}
    orderDate: {column: order_date, type: Date, nullable: false}
    status: {column: order_status, type: OrderStatus, nullable: false}
    totalAmount: {column: total_amount, type: Decimal, nullable: true}
    currency: {column: currency, type: String, nullable: true}
  enums:
    OrderStatus:
      PENDING: PENDING
      COMPLETED: COMPLETED
      CANCELLED: CANCELLED
  primaryKey: [tenantId, orderId]
  filters:
    orderId: [eq, in]
    customerId: [eq, in]
    orderDate: [eq, gte, lte]
    status: [eq, in]
    totalAmount: [gte, lte]
  sorting:
    allowedFields: [orderId, orderDate, totalAmount]
    default: [{field: orderId, direction: ASC}]
  pagination:
    strategy: cursor
    defaultPageSize: 100
    maxPageSize: 1000
  security:
    policyRef: retail-order-read
  semantics:
    grain: One order per tenant and order identifier
    glossaryRefs: [retail.completed-order]
    rules:
      - Cancelled orders are excluded from completed-order sales.
      - Monetary amounts are in the order currency; do not aggregate across currencies without conversion.
  extract:
    enabled: true
    formats: [CSV, PARQUET]
```

### environments/dev.yaml

```yaml
sources:
  retail-orders:
    connector: bigquery
    project: example-synthetic-project
    dataset: retail_fixture
    table: orders
    location: US
```

Physical mappings are deployment-owned and validated against allowlisted datasets. User inputs cannot select source project/table/column names. Internal fields are available for policies, identity-scoped joins and pagination but never exposed through ordinary GraphQL selection or filtering.

### policies/retail-order-read.yaml

```yaml
apiVersion: data-platform/v1
kind: AccessPolicy
metadata:
  name: retail-order-read
spec:
  defaultEffect: DENY
  rules:
    - effect: ALLOW
      roles: [retail-analyst]
      operations: [READ]
      allowedFields: [orderId, customerId, orderDate, status, totalAmount, currency]
      allowedFilters: [orderId, customerId, orderDate, status, totalAmount]
      allowedSorts: [orderId, orderDate, totalAmount]
      rowFilters:
        - {field: tenantId, operator: eq, valueFrom: identity.tenantId}
        - {field: isDeleted, operator: eq, value: false}
      limits:
        maxPageSize: 1000
        maximumBytesBilled: 1073741824
```

This contract is proposed, not an existing product syntax. Define exact rule-combination semantics (default deny, deny overrides, scoped grants); do not combine row access from one role with field grants from another in a way that widens access. Start with one matched grant per request or an explicitly reviewed policy composition model. Missing/invalid identity claims fail closed. Identity values are bound only from verified server-side context.

## 5. Generated SDL and reusable runtime

The registry compiler emits a complete schema. For the Order example:

```graphql
scalar Date
scalar Decimal
enum OrderStatus { PENDING COMPLETED CANCELLED }
enum SortDirection { ASC DESC }
enum OrderSortField { orderId orderDate totalAmount }

type Order {
  orderId: ID!
  customerId: ID!
  orderDate: Date!
  status: OrderStatus!
  totalAmount: Decimal
  currency: String
}

input OrderIdFilter { eq: ID, in: [ID!] }
input OrderDateFilter { eq: Date, gte: Date, lte: Date }
input OrderStatusFilter { eq: OrderStatus, in: [OrderStatus!] }
input OrderAmountFilter { gte: Decimal, lte: Decimal }
input OrderFilter {
  orderId: OrderIdFilter
  customerId: OrderIdFilter
  orderDate: OrderDateFilter
  status: OrderStatusFilter
  totalAmount: OrderAmountFilter
}
input OrderSort { field: OrderSortField!, direction: SortDirection! }
type PageInfo { hasNextPage: Boolean!, endCursor: String }
type OrderConnection { nodes: [Order!]!, pageInfo: PageInfo! }
type Query {
  orders(filter: OrderFilter, sort: [OrderSort!], first: Int = 100, after: String): OrderConnection!
}
```

The runtime constructs a schema once per release using graphql-core or an equivalent framework. Custom scalar coercion is centralised: DATE ISO format; Decimal exact string/decimal representation (no binary floating point for money); explicit handling for INT64, timestamps, arrays/structs and enum values. Reject unsupported mappings, unknown stored enum values and unsafe nullability assumptions; define stable error behaviour.

Illustrative Python skeleton (helper functions are proposed platform code, not implemented):

```python
from graphql import build_schema, assert_valid_schema

def make_resolver(entity, engine):
    async def resolve(parent, info, **arguments):
        return await engine.execute(
            entity=entity,
            selection=info,
            arguments=arguments,
            identity=info.context["verified_identity"],
        )
    return resolve

def build_runtime(registry, engine):
    schema = build_schema(registry.schema_sdl)
    register_custom_scalars(schema)
    for entity in registry.entities:
        field = schema.query_type.fields[entity.graphql.query_name]
        field.resolve = make_resolver(entity, engine)
    attach_generic_relationship_resolvers(schema, registry, engine)
    assert_valid_schema(schema)
    return schema
```

The request planner must interpret the validated GraphQL AST (including fragments, aliases, variable coercion, directives, multiple root fields and field arguments), not naïvely inspect only immediate selections. Prefer a typed intermediate representation separating GraphQL, policy enforcement and warehouse SQL rendering. Reject unsupported constructs rather than ignore them.

```text
GraphQL AST + coerced variables + verified identity
  -> resolve registered entity and selection paths
  -> check field/filter/sort/relationship entitlements
  -> typed logical plan (projection, predicates, sort, cursor, joins)
  -> inject mandatory business and security predicates
  -> enforce limits and estimate cost
  -> render parameterised warehouse SQL
  -> execute in trusted service
  -> map typed results to GraphQL shape
```

## 6. Detailed request-to-SQL example

Consumer request (synthetic values):

```graphql
query Orders($filter: OrderFilter!, $first: Int!, $after: String) {
  orders(filter: $filter, first: $first, after: $after) {
    nodes { orderId orderDate totalAmount currency }
    pageInfo { hasNextPage endCursor }
  }
}
```

```json
{
  "filter": {
    "status": {"eq": "COMPLETED"},
    "orderDate": {"gte": "2026-01-01"},
    "totalAmount": {"gte": "1000.00"}
  },
  "first": 100,
  "after": null
}
```

Illustrative logical plan after policy enforcement:

```yaml
entity: order
projection: [orderId, orderDate, totalAmount, currency]
predicates:
  all:
    - {field: status, op: eq, parameter: p1}
    - {field: orderDate, op: gte, parameter: p2}
    - {field: totalAmount, op: gte, parameter: p3}
    - {field: tenantId, op: eq, parameter: tenant_id}
    - {field: isDeleted, op: eq, value: false}
orderBy: [{field: orderId, direction: ASC}]
limit: 101
```

Compiled first-page SQL:

```sql
SELECT
  order_id AS orderId,
  order_date AS orderDate,
  total_amount AS totalAmount,
  currency AS currency
FROM `example-synthetic-project.retail_fixture.orders`
WHERE order_status = @p1
  AND order_date >= @p2
  AND total_amount >= @p3
  AND tenant_id = @tenant_id
  AND is_deleted = FALSE
ORDER BY order_id ASC
LIMIT @page_limit
```

Parameters: p1 STRING=COMPLETED, p2 DATE=2026-01-01, p3 NUMERIC=1000.00, tenant_id from verified identity, page_limit INT64=101. The extra row determines hasNextPage and is not returned. For subsequent pages, use a validated cursor and add order_id > @last_order_id for this ascending, tenant-scoped unique ordering. For arbitrary supported sorts, append missing unique tie-breakers and compile lexicographic predicates with explicit null ordering and direction. Include internal cursor fields in SQL projection if needed, never in the public response.

All user values are typed BigQuery parameters. Identifier names come exclusively from validated config and are escaped by the dialect compiler. Never interpolate user-provided SQL, field names, operators or raw expressions. Enforce explicit NULL semantics, empty IN handling, AND/OR grouping, filter size limits and partition requirements. Mandatory restrictions are always AND-ed outside user-controlled boolean trees.

Cursor must be opaque, integrity protected, bound to caller scope, entity, filter/sort digest and registry/policy version; avoid encoding readable sensitive keys in tokens. Expire invalid or stale cursors. Stable ordering does not guarantee snapshot consistency; use an approved snapshot mechanism or document/reject use cases requiring consistency.

## 7. Config-only changes: practical scenarios

| Change | Configuration action | Result |
| --- | --- | --- |
| Add a column | Add field mapping, classification and authorised field grant | Generated SDL and projection include it |
| Rename physical column | Remap physical column while preserving public field | Consumers remain compatible if semantics/types unchanged |
| Enable filters | Add supported operators and policy grants | Typed input and compiler allow them |
| Register logical subset | New entity with inherited source and fixed predicate | Separate query field with mandatory business filter |
| Register new table/view | New entity and environment mapping with approved policy | New query root and types |
| Change public API field | Add new field, deprecate old field, migrate consumers | Controlled schema evolution |

### Add salesChannel to the existing order entity

After the physical field exists:

```yaml
# additions under spec.fields and spec.filters, respectively
fields:
  salesChannel:
    column: sales_channel
    type: String
    nullable: true
    description: Order sales channel
filters:
  salesChannel: [eq, in]
```

Approve the corresponding field/filter grants separately. SDL gains salesChannel: String and a generated string filter. No resolver or image change.

### Rename a physical column

Change totalAmount.column from total_amount to gross_amount only if its semantics and type are equivalent. Use an expand/migrate/contract sequence or compatibility view so old and new registries both work during rollout and rollback.

To rename the public API field, add grossAmount with the same mapping and mark totalAmount deprecated with reason. The compiler emits the GraphQL @deprecated directive. Removing the legacy field later requires a breaking-change migration.

### Register a filtered logical entity

```yaml
apiVersion: data-platform/v1
kind: Entity
metadata:
  name: completed-order
  domain: retail
  owner: retail-data-team
spec:
  extends: order
  graphql:
    typeName: CompletedOrder
    queryName: completedOrders
  mandatoryFilters:
    - {field: status, operator: eq, value: COMPLETED}
```

The compiler resolves inheritance before generating schema. Parent policies and mandatory predicates cannot be weakened through inheritance. Input types and connection names are generated without collisions. A conflicting user filter returns no records; it must not override the fixed predicate. Keep policy changes distinct from business filters.

### Register a new table

```yaml
apiVersion: data-platform/v1
kind: Entity
metadata:
  name: product
  domain: retail
  owner: product-data-team
spec:
  source: {connector: bigquery, sourceRef: retail-products}
  graphql: {typeName: Product, queryName: products}
  fields:
    productId: {column: product_id, type: ID, nullable: false}
    productName: {column: product_name, type: String, nullable: true}
    category: {column: category, type: String, nullable: true}
  primaryKey: [productId]
  filters:
    category: [eq, in]
  sorting:
    allowedFields: [productId]
    default: [{field: productId, direction: ASC}]
  pagination: {strategy: cursor, defaultPageSize: 100, maxPageSize: 1000}
  security: {policyRef: product-read}
```

This assumes a globally unique synthetic product catalogue. Add the source mapping and an approved product-read policy before activation. If tenant-scoped, declare internal tenant key and corresponding row restriction instead. A missing policy or source blocks deployment. No default exposure of new physical columns.

## 8. Config-driven relationships and BigQuery performance

Define supported relationship kinds (initially one-to-one and one-to-many) and typed join key pairs. Example addition to a tenant-scoped customer entity:

```yaml
relationships:
  orders:
    targetEntity: order
    cardinality: ONE_TO_MANY
    join:
      - {sourceField: tenantId, targetField: tenantId}
      - {sourceField: customerId, targetField: customerId}
    pagination: {strategy: cursor, defaultPageSize: 20, maxPageSize: 100}
    description: Orders placed by this customer
```

The compiler checks compatible key types, declared cardinality, tenant isolation and approved paths. Verify uniqueness and referential assumptions with synthetic integration tests and governed data quality checks outside AI. Never rely on GraphQL type declarations as proof of data integrity. Enforce policy at both parent and child traversal, including filtering and sorting on related fields.

Generated SDL adds orders(filter: OrderFilter, first: Int = 20, after: String): OrderConnection! to Customer. A nested query may retrieve customers and their completed orders. A naive resolver could issue 101 warehouse jobs for 100 parents. Instead, batch authorised parent keys per request (or compile a single query with nested structures). For per-parent limits, use a partitioned window such as ROW_NUMBER() OVER (PARTITION BY tenant_id, customer_id ORDER BY order_id) with the approved child filters applied before ranking, then keep page_size+1 per parent. Two queries are an illustrative goal, not guaranteed for arbitrary shapes. A single global LIMIT on children is incorrect. Parent-specific cursor continuation requires explicit support; reject unsupported nested pagination/extract shapes instead of silently truncating. Cache/batch only within equivalent identity and policy scope.

BigQuery-specific considerations: project only required columns, push down predicates, require partition filters where applicable, enforce maximum bytes billed and query time limits, cap concurrency and complexity, track scan cost and avoid repeated full-table scans. Use async clients/workers appropriately. For very large extracts, consider server-side bulk export through the same authorised entity translation path; do not bypass GraphQL entitlements.

## 9. Calculated fields and expressiveness boundary

Provide a typed, allowlisted expression tree rather than arbitrary SQL. Example (assumes discount_amount exists and is explicitly registered as an approved expression input):

```yaml
fields:
  netAmount:
    type: Decimal
    nullable: true
    expression:
      function: subtract
      arguments:
        - {column: total_amount}
        - {column: discount_amount}
    description: Amount after discount
```

Compiler emits (total_amount - discount_amount) AS netAmount. Validate function signatures, column types, access/derived classification, null semantics and numeric precision. Initial functions can be add/subtract/multiply, safe divide, coalesce, approved date/string operations and casts. Aggregations require explicit grouping and grain contracts; defer to governed views in the first release. Complex transformations belong in versioned dbt/Dataform/BigQuery views. Introducing a new function or connector is a platform code change, not an entity registration change.

## 10. CI/CD and GitOps

Use PR validation, separate security approval (CODEOWNERS and protected deployment), immutable compilation, deployment verification and catalog reconciliation.

1. Validate entity/policy schemas and references using the pinned compiler.
2. Resolve environment source mappings and fetch BigQuery table metadata with keyless least-privilege access; verify fields, types, nullability and locations.
3. Compile registry and SDL deterministically. Generate canonical digests and metadata manifest. Verify runtime compatibility.
4. Compare SDL against active schema (e.g. GraphQL Inspector), and compare semantic config/policy changes: mappings, predicates, grain, joins, permissions and limits. Block breaking changes without explicit migration; require approval for security-sensitive differences.
5. Run synthetic query-to-SQL snapshots, actual fixture execution, expected-result, relationship and negative policy tests. Use separate trusted test identity; never expose test results containing business data to AI.
6. Publish the exact tested immutable signed artifact, promote by digest, not by recompilation in each environment. Environment-specific mappings must be compiled/validated for the target and recorded in the release manifest.
7. Deploy the existing engine image with a new registry digest. Readiness validates signature, engine version and schema construction; smoke-test expected schema and permitted/denied requests.
8. Activate traffic and publish only the verified active, approved schema and metadata to consumers; retry/reconcile catalog publication failures and block stale AI plans.
9. Audit deployment and retain rollback-compatible releases. Current revocations must survive rollback.

Proposed pipeline outline (entityctl is a CLI to implement, not an existing command; authentication, dependencies, artifact storage, signing and approvals need actual configuration):

```yaml
name: Entity registration
on:
  pull_request:
    paths: ['entities/**', 'policies/**', 'environments/**', 'contracts/**', 'tests/**', '.github/workflows/**']
  push:
    branches: [main]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Install pinned entityctl and configure keyless validation identity.
      - run: entityctl validate --environment dev
      - run: entityctl validate-sources --environment dev
      - run: entityctl compile --environment dev --output dist/
      - run: entityctl diff --against active
      - run: entityctl test-policies
      - run: entityctl test-queries
  release:
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    needs: validate
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      # Retrieve verified target-environment artifact from a trusted release build.
      # Configure keyless deploy identity; verify signature and digest.
      - run: entityctl deploy --artifact "$APPROVED_ARTIFACT_DIGEST"
      - run: entityctl verify-active
      - run: entityctl reconcile-metadata
```

This is deliberately a pipeline sketch, not runnable workflow YAML. A production build must validate and test the production-target config, pass the artifact digest from the trusted build, supply scoped identities, pin third-party actions, and prevent untrusted PR code from receiving privileged credentials.

## 11. Release without application image rebuild

Example release bundle:

```text
registry-release/
  registry.json
  schema.graphql
  policies.json
  metadata.json
  manifest.json
  checksums.sha256
  manifest.sig
```

Manifest contains immutable release ID, engine compatibility, config commit, target environment, schema digest, policy revision, artifact hashes and signer identity. Load and verify before readiness. Use GCS or an approved artifact store with immutable retention and least-privilege read access. For small POCs use immutable Kubernetes ConfigMaps with versioned names.

Example deployment excerpt (fictional bucket and placeholder digests):

```yaml
containers:
  - name: graphql-service
    image: graphql-engine@sha256:<engine-digest>
    env:
      - name: ENTITY_REGISTRY_URI
        value: gs://example-registry/releases/<registry-digest>/
      - name: ENTITY_REGISTRY_DIGEST
        value: sha256:<registry-digest>
```

Choose startup loading plus blue-green rollout initially. It avoids mixed SDL versions behind one endpoint during a normal rolling update. Prewarm the new runtime, validate the active release, switch traffic, drain existing requests and support rollback to a compatible registry. For long-running extracts, pin/verify release and policy context or reject stale continuation. Security revocations apply immediately according to policy requirements, independent of registry rollback. Hot reload is optional later; use an atomic immutable schema+registry swap with in-flight request isolation if implemented.

A release controller should coordinate activation and metadata publication (e.g. durable active manifest and reconciliation state). During mismatch/failure, the AI planner should use only a verified compatible snapshot or abstain; the executor revalidates the plan against active schema and policy before data access.

## 12. Compatibility and security gates

| Change | Default treatment |
| --- | --- |
| Add entity or optional field/filter | Usually additive; review classification and grants |
| Deprecate field | Compatible structural change |
| Add enum member | Potential client compatibility issue |
| Remap physical column | Verify data meaning/type and coexistence |
| Change calculation, mandatory predicate or join cardinality | Semantic change even if SDL unchanged |
| Change policy | Security review; may require immediate revocation |
| Remove/rename public field or change type | Breaking; migration and explicit approval |

Treat configuration as privileged input even though it is not executable code. Restrict who can publish sources/policies, reject unapproved datasets and dangerous operations, enforce row/column/relationship entitlements in the runtime, and use BigQuery authorised views and native row/column controls where applicable. A shared service account does not automatically inherit original caller entitlements. Verify identity propagation from GKE consumers; never trust raw headers or client-supplied tenant values.

Keep filters, sorts, counts, aggregations and error messages from becoming inference channels for inaccessible fields. Apply limits to aliases, depth, breadth, nested fan-out, inputs, page size, total bytes and execution time. Use parameter binding, strict identifier resolution and deterministic policy enforcement. No database writes or arbitrary SQL in v1. Logs must not include raw business payloads or secrets; retain approved request IDs, version digests, policy decisions and operational evidence in the trusted boundary.

## 13. OpenMetadata and the AI planner

Register once, publish to multiple consumers:

- Entity compiler creates executable registry, generated SDL and approved metadata manifest.
- OpenMetadata receives active entity definitions, safe field descriptions, grain, glossary links, approved relationships, ownership, classification and permitted lineage. Select the native API asset/data product/custom property representation after a version-specific capability spike.
- AI metadata gateway exposes only authorised, sanitised entity context and approved schema snapshots. Do not expose sample data, raw query history, data profiles, sensitive literals or actual business records. Technical/physical metadata visibility is itself governed.
- The AI uses OpenMetadata for meaning and SDL for valid query construction, then validates offline. It cannot invoke live GraphQL. New eligible entities become discoverable without model redeployment or training once the active snapshot is published.
- The non-AI extract worker executes the approved plan through the live GraphQL service and delivers CSV/Parquet outside model context.

See the [companion architecture](metadata-driven-graphql-agent.md) for the query planning contract, security boundary and extract workflow. No separate AI access path to BigQuery is introduced.

## 14. Implementation phases and acceptance criteria

| Phase | Deliverable | Exit gate |
| --- | --- | --- |
| 0 | Inspect approved existing GraphQL engine/registry; assess framework options and capabilities | Agree scope and identity model; no assumption about existing proprietary implementation |
| 1 | Strict config schema, compiler, SDL generation, immutable registry; synthetic Order and Product fixtures | Deterministic registry and valid SDL; no entity-specific resolver |
| 2 | Generic root resolver, typed IR, BigQuery connector, scalar mapping, filter/sort/cursor support | Golden SQL and fixture result tests pass |
| 3 | Policy engine, tenant isolation, field/filter/sort permissions and resource limits | Negative authorisation tests pass; no unsafe default grants |
| 4 | CI/CD, signed artifact release and same-image deployment | Add entity/column/filter/remap via config alone; verify rollback |
| 5 | Supported relationships and batched queries | Correct per-parent pagination and cross-tenant denial; benchmark scans |
| 6 | Metadata publication and approved SDL snapshots | Active release/catalog match; agent can discover new entity without seeing records |
| 7 | Optional derived fields, bulk exports and additional connectors | Capability-specific tests and approval |

Security primitives and default-deny behaviour must be present before connecting to any non-synthetic data. Phase 3 is hardening, not permission to deploy an insecure earlier phase.

### Definition of done for the first vertical slice

- [ ] New entity is registered by YAML, source mapping and approved policy only; engine digest unchanged.
- [ ] Adding salesChannel and its authorised filters changes generated SDL/SQL without changing runtime code.
- [ ] Remapping a physical column preserves public field name and verified semantics.
- [ ] Invalid source, type, mapping, unknown operator, duplicate name and missing policy block the release.
- [ ] Fixed and tenant predicates cannot be bypassed via OR, aliases, fragments, nested queries or conflicting filters.
- [ ] Tenant join isolation, sort/filter permission checks and cursor tamper/replay protections pass.
- [ ] Stable keyset pagination yields no skipped/duplicate fixture records; consistency limitations explicitly documented.
- [ ] BigQuery cost limits, query complexity limits and error sanitisation verified.
- [ ] Schema/semantic compatibility checks and rollback with current revocations verified.
- [ ] New active entity and SDL published to OpenMetadata; no data rows reach AI.
- [ ] Existing synthetic conversational analytics demo remains functional and separate.

## 15. Build versus adopt

Hasura is a useful reference for metadata-driven APIs, permissions and connector-based schema generation. Validate its exact BigQuery connector, filtering, relationship, identity, deployment and licensing capabilities against requirements before choosing it. Python graphql-core, GraphQL.js and Java GraphQL are possible runtime foundations for a custom engine. Prefer extending a functioning existing GraphQL platform if its architecture allows generic resolvers; avoid a rewrite without a capability-gap assessment.

Open decisions: actual registration format and language, existing filter/relationship semantics, user identity propagation, source schema migration process, consistent snapshot support, maximum extract size, policy evaluation model, config release cadence, metadata classification and OpenMetadata entity mapping. All examples above are illustrative; no enterprise implementation has been inspected or deployed.

## References

- [GraphQL specification](https://spec.graphql.org/)
- [graphql-core](https://graphql-core-3.readthedocs.io/)
- [GraphQL pagination](https://graphql.org/learn/pagination/)
- [GraphQL Inspector](https://the-guild.dev/graphql/inspector)
- [Hasura documentation](https://hasura.io/docs/)
- [BigQuery parameterised queries](https://cloud.google.com/bigquery/docs/parameterized-queries)
- [BigQuery access control](https://cloud.google.com/bigquery/docs/access-control)
- [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [OpenMetadata documentation](https://docs.open-metadata.org/)

Pin versions and verify exact product capabilities during implementation.
