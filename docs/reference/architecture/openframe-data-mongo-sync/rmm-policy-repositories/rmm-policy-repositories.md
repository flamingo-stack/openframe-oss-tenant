# Rmm Policy Repositories

The Rmm Policy Repositories module is the MongoDB persistence boundary for remote monitoring and management (RMM) policy, script, schedule, execution, and software-action data. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact and is consumed by tenant-facing RMM services.

The module combines Spring Data repository contracts with `MongoTemplate` implementations. This is important because the RMM read paths require tenant-aware predicates, keyset pagination, aggregation pipelines, conditional state transitions, and bulk updates that are not adequately expressed by derived repository methods alone.

## Scope and Responsibilities

Rmm Policy Repositories provides five related persistence capabilities:

- **Package auto-update policies**: enable, update, disable, and discover package policies for machines and software.
- **Script catalog and schedules**: list, count, search, filter, facet, and paginate scripts and their schedules.
- **Script execution history**: persist execution leaf rows and query script or schedule execution history.
- **Package update state and software actions**: complete an in-progress device update atomically and roll up device-level execution rows into software-action summaries.
- **Schedule-run history**: paginate schedule fires and aggregate distinct devices that have responded.

All repository operations shown here are tenant-scoped where the underlying contract requires a tenant identifier. The implementations use `MongoTemplate` against RMM documents such as `Script`, `ScriptExecution`, `ScheduleScript`, `ScheduleScriptExecution`, `PackageAutoUpdatePolicy`, and `PackageUpdateDeviceState`.

## Architecture Overview

```mermaid
flowchart LR
    Service["RMM Services"] --> Contracts["Repository Contracts"]
    Contracts --> Implementations["MongoTemplate Implementations"]
    Implementations --> MongoDB[("MongoDB")]
    Implementations --> Aggregations["RMM Aggregation Pipelines"]
    Aggregations --> MongoDB
    Implementations --> BulkWrites["Bulk and Conditional Writes"]
    BulkWrites --> MongoDB
    OSS["OpenFrame OSS Library 7.0.11"] --> Contracts
```

The module is part of the `openframe-data-mongo-sync` library published by `flamingo-stack/openframe-oss-lib`, not a repository-local implementation. The source code for each component is linked from the detailed documentation pages below.

## Sub-Modules

### Package Auto-Update Policies

[Package Auto-Update Policies](package-auto-update-policies.md) documents the policy repository pair. It covers machine-level upserts, settings updates, software-wide disable operations, one-policy-per-software behavior, and tenant-scoped software discovery.

### Script Execution History

[Script Execution History](script-execution-history.md) documents script and schedule execution persistence. It covers queued and running leaf creation, owner-scoped filtering, search, facets, cursor pagination, status counts, schedule-run pages, and responded-device aggregation.

### Script Catalog and Scheduling

[Script Catalog and Scheduling](script-catalog-and-scheduling.md) documents the script and schedule repositories. It covers soft-delete shielding, tag and platform filtering, author facets, schedule assignment counts, trigger-aware ordering, and compound keyset cursors.

### Package Update State and Action Rollups

[Package Update State and Action Rollups](package-update-state-and-action-rollups.md) documents conditional package-update completion and the software-action aggregation pipeline. It explains how leaf execution states are reconciled into action status and device progress counts.

## Data Flow

```mermaid
flowchart TD
    Request["RMM Request"] --> TenantScope["Apply Tenant Scope"]
    TenantScope --> Filter["Apply Filter and Search"]
    Filter --> QueryType{"Read or Write?"}
    QueryType -->|"Read page"| Cursor["Apply Keyset Cursor"]
    Cursor --> Sort["Sort with Stable Tie Breaker"]
    Sort --> Result["Return Page and Count or Facets"]
    QueryType -->|"Aggregate"| Pipeline["Match, Lookup, Group, Project"]
    Pipeline --> Result
    QueryType -->|"Write"| Conditional["Bulk Upsert or Conditional Update"]
    Conditional --> Outcome["Return Mutation Count or Boolean"]
```

## Query and Consistency Patterns

### Tenant Isolation

The repository implementations add `tenantId` to base criteria before applying optional filters. This keeps list, count, facet, and aggregation operations aligned and prevents a caller from accidentally reading another tenant's RMM records through a shared collection.

### Keyset Pagination

The list repositories prefer keyset pagination over offset pagination. The default cursor is generally the MongoDB `_id`; non-`_id` sorts add `_id` as a tie breaker. Compound cursors encode the sort value and boundary identifier, allowing the next query to use strict greater-than or less-than predicates without skipping rows that share the same sort value.

Invalid cursor values are rejected with `InvalidCursorException` rather than silently falling back to the first page. Backward pagination reverses the scan direction, and callers can reverse the returned page for display order.

### Facets and Counts

List pages, full filtered counts, and facet counts share the same base predicates. A facet omits its own filter arm so that the UI can continue to display alternative values. Array facets use an aggregation `unwind` before grouping. Null facet keys are omitted from returned option maps.

### Bulk and Conditional Writes

Policy enablement uses unordered bulk upserts and de-duplicates machine identifiers. Package-update completion updates only a row still in `IN_PROGRESS`, making the boolean result a compare-and-set signal. These patterns reduce round trips and prevent a late result from overwriting a state already finalized by another worker.

## Component Inventory

| Repository capability | Contract and implementation | Main persistence behavior |
| --- | --- | --- |
| Package policy | `CustomPackageAutoUpdatePolicyRepository` and `CustomPackageAutoUpdatePolicyRepositoryImpl` | Bulk upsert, multi-update, disable, and distinct software queries |
| Package update state | `CustomPackageUpdateDeviceStateRepository` and `CustomPackageUpdateDeviceStateRepositoryImpl` | Conditional `IN_PROGRESS` to terminal-state transition |
| Script execution | `CustomScriptExecutionRepository` and `CustomScriptExecutionRepositoryImpl` | Leaf insertion, owner-scoped history, facets, counts, and status summaries |
| Schedule execution | `CustomScheduleScriptExecutionRepository` and `CustomScheduleScriptExecutionRepositoryImpl` | Schedule-fire pagination, filters, facets, and responded-device counts |
| Script catalog | `CustomScriptRepository` and `CustomScriptRepositoryImpl` | Tenant list, soft-delete exclusion, tags, platform and author facets |
| Script schedules | `CustomScriptScheduleRepository` and `CustomScriptScheduleRepositoryImpl` | Schedule list, platform and author facets, assignment-aware sorting |
| Software actions | `SoftwareActionAggregationRepositoryImpl` | Lookup and reconciliation of `script_executions` into action summaries |

## Operational Considerations

- Use the repository's allowed sort fields rather than passing arbitrary MongoDB field names.
- Treat cursors as opaque values. They encode implementation-specific sort values and MongoDB identifiers.
- Preserve tenant scope on every service-to-repository call, including aggregation lookups.
- Use the returned mutation count or boolean from conditional writes to detect races and duplicate completion messages.
- Keep count and facet requests aligned with the page filter so UI totals and options remain consistent.
- Expect software-action status to be derived from execution leaves when leaves exist. Waiting devices take precedence over in-progress, failed, and completed states according to the aggregation rules.

## Source and Version

The documented implementation is part of `com.openframe.oss:openframe-data-mongo-sync` version `7.0.11`, consumed by OpenFrame OSS Tenant. Source files are maintained in the OpenFrame OSS Library:

- [RMM repository package](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm)
- [OpenFrame OSS Library repository](https://github.com/flamingo-stack/openframe-oss-lib)

This module does not publish a separate repository-local implementation; it assembles the library artifact into the tenant services.
