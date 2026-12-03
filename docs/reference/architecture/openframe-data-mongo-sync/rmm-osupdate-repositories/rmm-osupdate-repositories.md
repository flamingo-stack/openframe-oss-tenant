# Rmm Osupdate Repositories

## Purpose

The Rmm Osupdate Repositories module provides the MongoDB persistence boundary for operating-system update data in OpenFrame. It is delivered by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, pinned by this service at version `7.0.11`. The module exposes custom Spring Data repository contracts and MongoTemplate-backed implementations for OS update catalog entries, device eligibility and status, per-device OS state, and update history.

The repository layer is intentionally responsible for query semantics rather than orchestration. It applies tenant and platform isolation, translates filters into MongoDB criteria, performs aggregations for reporting, and implements stable keyset pagination for large result sets.

## Module Location and Ownership

- **Runtime artifact:** `com.openframe.oss:openframe-data-mongo-sync:7.0.11`
- **Package:** `com.openframe.data.repository.rmm.osupdate`
- **Source repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b)
- **Persistence technology:** Spring Data MongoDB through `MongoTemplate`
- **Primary domain:** OS update catalog, update-device relationships, device OS state, and installation history

The source files documented here are library code assembled into the OpenFrame OSS Tenant runtime. They are not local implementations in this repository.

## Architecture Overview

```mermaid
flowchart LR
    Callers["OS update services and APIs"] --> Contracts["Custom repository contracts"]
    Contracts --> Implementations["MongoTemplate repository implementations"]
    Implementations --> Criteria["Tenant, platform, filter, and cursor criteria"]
    Implementations --> Aggregations["MongoDB queries and aggregations"]
    Criteria --> Mongo["MongoDB OS update collections"]
    Aggregations --> Mongo
    Cursor["OsUpdateKeysetCursor"] --> Implementations
```

Detailed responsibilities are documented in the generated child pages:

- [Os Update Catalog](os_update_catalog.md)
- [Os Update Devices](os_update_devices.md)
- [Device Os State](device_os_state.md)
- [Device Os Update History](device_os_update_history.md)

The four repository areas share a common design:

1. A small interface defines the query capability needed by service code.
2. A `@Repository` implementation constructs typed queries or aggregation pipelines.
3. Tenant identifiers are included in query predicates wherever the stored model is tenant-scoped.
4. Cursor values preserve the complete sort key so pages remain deterministic when multiple records share a timestamp.
5. Invalid cursor syntax is rejected with `BadRequestException` rather than silently producing an inconsistent page.

## Repository Responsibilities

### OS Update Catalog

`CustomOsUpdateRepository` and `CustomOsUpdateRepositoryImpl` query the tenant's available OS updates. The implementation supports:

- Filtered, sorted pages using `firstSeenAt` or `publishedAt`.
- A default newest-first sort by `firstSeenAt`.
- Stable keyset pagination using a timestamp and MongoDB object identifier.
- Counting matching updates.
- Facet-like counts by classification and severity while excluding the selected facet from its own count calculation.
- Search across display names, knowledge-base article identifiers, and CVE identifiers using literal, case-insensitive substring matching.
- Selection of updates needing enrichment because `enrichedAt` is absent or older than a supplied threshold.

Rows with no value for the selected sort field are deliberately placed after rows with values. Within the missing-value group, the object identifier provides deterministic ordering.

Source: [CustomOsUpdateRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateRepository.java) and [CustomOsUpdateRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateRepositoryImpl.java).

### OS Update Devices

`CustomOsUpdateDeviceRepository` and `CustomOsUpdateDeviceRepositoryImpl` retrieve devices associated with a particular `OsUpdate`. The query first matches the update's tenant, platform, and identifier, then optionally narrows by device status or organization.

Supported sort fields are `pendingSince` and `installedAt`. The default is newest pending time first. The implementation handles both populated and missing sort values as separate ranges, ensuring missing timestamps always follow populated timestamps regardless of direction. Cursors contain the timestamp when present and the object identifier as the tie-breaker.

Source: [CustomOsUpdateDeviceRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepository.java) and [CustomOsUpdateDeviceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepositoryImpl.java).

### Device OS State

`CustomDeviceOsStateRepository` exposes a page of OS-version aggregates for a platform. Its implementation scopes records by tenant and platform, optionally restricts them to a collection of machine identifiers, excludes records without an OS version, and applies a cursor to continue from an earlier version.

The aggregation has two grouping stages:

1. Group by OS version, build, and product name to count devices.
2. Group by OS version to collect build-level and product-name-level counts.

Results are sorted by descending OS version and limited to the requested page size. This shape supports fleet-level OS distribution views without requiring callers to scan every device record.

Source: [CustomDeviceOsStateRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsStateRepository.java) and [CustomDeviceOsStateRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsStateRepositoryImpl.java).

### Device OS Update History

`CustomDeviceOsUpdateHistoryRepository` and `CustomDeviceOsUpdateHistoryRepositoryImpl` provide newest-first history for one tenant and machine. History is ordered by `installedAt` descending and `_id` descending, with the pair encoded as a cursor.

The cursor format is `epoch-milliseconds|object-id`. On the next request, the implementation selects entries with an older installation time, or entries with the same time and a lower object identifier. Missing separators, invalid epoch values, and malformed object identifiers produce `BadRequestException`.

Source: [CustomDeviceOsUpdateHistoryRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsUpdateHistoryRepository.java) and [CustomDeviceOsUpdateHistoryRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsUpdateHistoryRepositoryImpl.java).

## Pagination and Cursor Semantics

The catalog and device repositories use `OsUpdateKeysetCursor`, a value object containing an optional `Instant` and a string key. It serializes as `milliseconds|key`. An empty timestamp means the row belongs to the missing-sort-value range and therefore sorts after every row with a timestamp.

```mermaid
flowchart TD
    Request["Page request"] --> Parse["Parse cursor"]
    Parse --> Valid{"Cursor valid?"}
    Valid -->|"No"| Reject["Raise BadRequestException"]
    Valid -->|"Yes"| HasTime{"Cursor has sort time?"}
    HasTime -->|"Yes"| Valued["Query rows with sort value"]
    HasTime -->|"No"| Missing["Query rows without sort value"]
    Valued --> Tie["Use timestamp and object identifier"]
    Missing --> Id["Use object identifier"]
    Tie --> Page["Return bounded page"]
    Id --> Page
```

This approach avoids offset-based pagination. It remains stable as records are added before or after the current page and gives records sharing a timestamp a deterministic position.

## Data Isolation and Validation

Every catalog, device, state, and history query carries the relevant tenant predicate. Device queries additionally bind results to the OS update's platform and identifier, while state queries bind to platform and optionally machine identifiers.

Cursor parsing is part of the repository boundary. Implementations validate separators, epoch milliseconds, and MongoDB object identifiers before constructing a query. Search input is quoted before conversion to a regular expression, so user text is treated as literal search text rather than an arbitrary regular expression.

## Operational Flow

```mermaid
sequenceDiagram
    participant Service as "OS update service"
    participant Repo as "Repository implementation"
    participant Mongo as "MongoDB"
    Service->>Repo: Request filtered page with cursor
    Repo->>Repo: Validate cursor and build tenant criteria
    Repo->>Mongo: Execute sorted query or aggregation
    Mongo-->>Repo: Return documents or aggregate rows
    Repo->>Repo: Map results and encode next cursor
    Repo-->>Service: Page and pagination metadata
```

## Extension and Maintenance Notes

- Add new sortable fields only after defining their null-ordering behavior, cursor encoding, and validation rules.
- Preserve the timestamp-plus-identifier tie-breaker when changing sort direction or query predicates.
- Keep tenant criteria in the base predicate; facet counts should remove only the facet currently being counted.
- Treat cursor formats as API contracts. Changes require coordinated updates to encoding, parsing, and callers.
- Prefer MongoDB aggregation for fleet summaries such as OS-version counts rather than loading all device state into application memory.

## Dependency and Delivery Context

The Rmm Osupdate Repositories module is one persistence slice of the OpenFrame OSS Library's MongoDB synchronization layer. The OpenFrame OSS Tenant consumes that library at version `7.0.11`; the repository code documented here supplies data access to higher-level OS update services, API components, and reporting flows. The module does not publish a separate artifact or define an independent deployment process.
