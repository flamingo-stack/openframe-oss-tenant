# Rmm Osupdate Repositories

## Purpose

The Rmm Osupdate Repositories module provides the MongoDB persistence boundary for remote-management operating-system update data. It is delivered by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by the tenant services at runtime through the pinned `com.openframe.oss:openframe-data-mongo-sync:7.0.11` dependency.

The module supports four related responsibilities:

- Aggregating device operating-system state by platform and OS version.
- Listing a device's OS update history in newest-first pages.
- Listing devices associated with a particular OS update, with filtering and configurable sorting.
- Listing and counting OS update records, including enrichment work queues and filter option counts.

The repositories use Spring Data MongoDB's `MongoTemplate` for explicit queries and aggregation pipelines rather than relying only on generated repository methods.

## Module Scope

The module contains five public repository contracts, four MongoDB implementations, and one cursor value object:

| Component | Responsibility |
| --- | --- |
| `CustomDeviceOsStateRepository` | Contract for OS-version aggregation across devices. |
| `CustomDeviceOsStateRepositoryImpl` | Applies tenant, platform, device, cursor, and page-size constraints, then aggregates device counts. |
| `CustomDeviceOsUpdateHistoryRepository` | Contract for per-device update-history pagination and cursor encoding. |
| `CustomDeviceOsUpdateHistoryRepositoryImpl` | Reads history newest-first using an installation timestamp and MongoDB identifier keyset. |
| `CustomOsUpdateDeviceRepository` | Contract for update-to-device queries, sorting, filtering, and cursor encoding. |
| `CustomOsUpdateDeviceRepositoryImpl` | Retrieves devices for one update while placing null sort values after populated values. |
| `CustomOsUpdateRepository` | Contract for OS-update listing, counts, facet counts, and enrichment queues. |
| `CustomOsUpdateRepositoryImpl` | Implements update filtering, search, keyset pagination, aggregation counts, and stale-enrichment selection. |
| `OsUpdateKeysetCursor` | Encodes and validates the timestamp-plus-key cursor used by OS-update queries. |

All implementation classes are Spring repositories with constructor injection supplied by Lombok's `@RequiredArgsConstructor`.

## Architecture Overview

The module sits between OS-update application services and the MongoDB collections represented by the OpenFrame data documents. Repository interfaces keep callers independent of query construction, while implementations centralize tenant isolation, filtering, ordering, cursor parsing, and aggregation behavior.

```mermaid
flowchart LR
    service["OS Update Services"] --> contracts["Repository Contracts"]
    contracts --> state["Device OS State Repository"]
    contracts --> history["OS Update History Repository"]
    contracts --> devices["OS Update Device Repository"]
    contracts --> updates["OS Update Repository"]
    state --> mongo["MongoTemplate"]
    history --> mongo
    devices --> mongo
    updates --> mongo
    mongo --> collections["OS Update Mongo Collections"]
    cursor["OsUpdateKeysetCursor"] --> devices
    cursor --> updates
```

The source files are part of the upstream OpenFrame OSS Library. Their verified source locations are linked in the component sections below.

## Data Access Patterns

### Tenant Isolation

Every query that spans tenant-owned data includes `tenantId` in its matching criteria. Device-state queries additionally constrain `platform`; update-device queries constrain the update's tenant, platform, and identifier; update-history queries constrain both tenant and machine ID.

This makes tenant and device scope part of the repository query itself rather than an assumption made by the caller.

### Keyset Pagination

The repositories use keyset pagination to avoid offset-based scans and to keep page boundaries stable when records are inserted or updated.

- OS update pages use a timestamp sort value followed by MongoDB `_id` as the tie-breaker.
- OS update device pages use the selected timestamp field followed by `_id`.
- Rows whose selected sort field is null are emitted after rows with values, regardless of sort direction, and then ordered by `_id`.
- History pages use `installedAt` followed by `_id`, both descending.
- OS-version state pages use descending OS version and a cursor that excludes versions lower than the supplied value.

```mermaid
flowchart TD
    request["Page Request"] --> parse["Parse Cursor"]
    parse --> valid{"Cursor Valid?"}
    valid -->|"No"| error["BadRequestException"]
    valid -->|"Yes"| criteria["Build Tenant and Filter Criteria"]
    criteria --> values["Query Rows With Sort Value"]
    values --> nulls["Query Rows Without Sort Value"]
    nulls --> page["Return Stable Page"]
```

### Cursor Validation

`OsUpdateKeysetCursor` represents a cursor as `epochMillis|key`. The timestamp may be empty when the last row had a null sort value, but the key must be present. Invalid separators, blank keys, invalid epoch milliseconds, and invalid MongoDB object identifiers are rejected with `BadRequestException`.

The history repository uses a related `epochMillis|objectId` format and validates each part independently. Cursors are opaque to callers and should be returned unchanged for the next request.

## Repository Responsibilities

### Device OS State Repository

`CustomDeviceOsStateRepository` exposes `findOsVersionPage` for OS inventory summaries. The implementation:

1. Matches the requested tenant and `OsPlatform`.
2. Requires a non-null OS version.
3. Optionally restricts results to a collection of machine IDs.
4. Applies the cursor as an OS-version lower bound when present.
5. Groups first by OS version, build, and product name to count devices.
6. Regroups by OS version to collect build and product-name count details.
7. Sorts OS versions descending and limits the result page.

The result is an `OsVersionDeviceCounts` projection containing per-version device totals and nested build and product-name counts.

Source: [CustomDeviceOsStateRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsStateRepository.java) and [CustomDeviceOsStateRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsStateRepositoryImpl.java).

### Device OS Update History Repository

`CustomDeviceOsUpdateHistoryRepository` provides a device-scoped history feed:

- `findPage` restricts records to one tenant and machine, sorts by newest `installedAt` first, and applies the timestamp-plus-ID keyset boundary.
- `encodeCursor` serializes the last returned history entry for the next request.

The implementation distinguishes two records with the same installation time by comparing their MongoDB object identifiers. This gives deterministic ordering without relying on offsets.

Malformed cursors produce specific bad-request errors for a missing separator, invalid epoch milliseconds, or invalid object ID.

Source: [CustomDeviceOsUpdateHistoryRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsUpdateHistoryRepository.java) and [CustomDeviceOsUpdateHistoryRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsUpdateHistoryRepositoryImpl.java).

### OS Update Device Repository

`CustomOsUpdateDeviceRepository` reads devices associated with one `OsUpdate`. Supported filters include:

- Device status.
- Organization IDs.

The supported sort fields are `pendingSince` and `installedAt`. The default is newest pending time first. For either sort field, records with a value are returned before records without a value. Within each group, the selected sort direction and `_id` tie-breaker produce stable pages.

The implementation also exposes `isSortableField`, allowing an API or service layer to reject unsupported sort requests before querying. Cursor parsing accepts an optional timestamp because a page can end in the null-sort-value group.

Source: [CustomOsUpdateDeviceRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepository.java) and [CustomOsUpdateDeviceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepositoryImpl.java).

### OS Update Repository

`CustomOsUpdateRepository` is the primary query boundary for update catalog data. It supports:

- Filtered, sorted, paginated update listing.
- Total matching-update counts.
- Classification facet counts that ignore the active classification filter.
- Severity facet counts that ignore the active severity filter and the no-severity flag.
- Selection of updates that were never enriched or were enriched before a supplied time.

The implementation filters by tenant, platform, classifications, severities, missing severity, update IDs, and text search. Search is literal and case-insensitive: the input is quoted before it is used as a regular expression, and matching is performed against display names, KB article IDs, and CVE IDs.

The default ordering is newest `firstSeenAt` first. `publishedAt` is also sortable. As with update-device queries, null sort values are placed after populated values and then ordered by ID.

The enrichment query scans in ascending ID order and selects records with a null `enrichedAt` or an `enrichedAt` before the supplied threshold. This supports repeatable worker batches through an `afterId` boundary.

Source: [CustomOsUpdateRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateRepository.java) and [CustomOsUpdateRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateRepositoryImpl.java).

### OS Update Keyset Cursor

`OsUpdateKeysetCursor` is a small immutable value object with two fields:

- `instant`: the selected sort timestamp, or null when the row has no timestamp.
- `key`: the MongoDB identifier used as a deterministic tie-breaker.

`parse` requires a timestamp, while `parseWithOptionalInstant` permits the null-sort-value form. The latter is required when a page transitions from populated sort values to null values.

Source: [OsUpdateKeysetCursor.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/OsUpdateKeysetCursor.java).

## Query and Pagination Flow

```mermaid
sequenceDiagram
    participant Caller as "OS Update Service"
    participant Repo as "Repository Implementation"
    participant Cursor as "Cursor Value Object"
    participant Mongo as "MongoTemplate"
    participant Store as "MongoDB"

    Caller->>Repo: Request page with filters and cursor
    Repo->>Cursor: Parse cursor
    Cursor-->>Repo: Sort value and tie-breaker
    Repo->>Mongo: Build tenant-scoped query
    Mongo->>Store: Execute find or aggregation
    Store-->>Mongo: Ordered records
    Mongo-->>Repo: Map records or projections
    Repo->>Cursor: Encode final row
    Repo-->>Caller: Page and next cursor
```

## Error Handling and Operational Notes

- Invalid cursor syntax is treated as a client error through `BadRequestException`.
- MongoDB object IDs are parsed explicitly before they are placed into criteria.
- Search text is quoted before regex construction, preventing user input from becoming an unintended pattern.
- Page limits are passed to MongoDB queries or aggregation pipelines, keeping result sizes bounded.
- Aggregation projections depend on the document fields used by the OS update model, including tenant, platform, version, build, product name, classification, severity, and enrichment timestamps.
- Callers should use the repository's cursor encoder rather than constructing cursor strings themselves.

## Dependency and Delivery Context

The module is part of the `openframe-data-mongo-sync` library published by the OpenFrame OSS Library and consumed by OpenFrame OSS Tenant at version `7.0.11`. The repository implementation is therefore library code assembled into tenant services rather than a standalone executable.

At runtime, the surrounding tenant deployment supplies MongoDB as the persistence backend. The module itself does not define HTTP routes, message topics, or deployment manifests; those concerns belong to the services that call these repositories.

## Maintenance Guidance

When changing these repositories, preserve the following invariants:

1. Keep tenant criteria in every tenant-owned query.
2. Keep sort fields and cursor encoding aligned. A new sortable field requires both query ordering and cursor extraction support.
3. Preserve the `_id` tie-breaker for deterministic pages.
4. Preserve the populated-value-before-null-value behavior for nullable sort fields.
5. Validate externally supplied cursor components before constructing MongoDB criteria.
6. Keep facet counts independent of the facet currently being calculated so filter controls remain useful.
7. Keep literal search behavior unless the API contract explicitly changes to support patterns.
