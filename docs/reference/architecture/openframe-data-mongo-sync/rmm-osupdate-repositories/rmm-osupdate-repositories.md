# Rmm Osupdate Repositories

## Overview

The Rmm Osupdate Repositories module provides the MongoDB persistence boundary for remote-management operating-system update data. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact, pinned by this repository at version `7.0.11`.

The module contains four repository contracts, four MongoDB-backed implementations, and one keyset-cursor value object. Together, they support:

- Aggregating device operating-system versions and related build or product-name counts.
- Reading per-device operating-system update history in newest-first pages.
- Listing devices targeted by a particular operating-system update with status, organization, sorting, and cursor filters.
- Listing and counting operating-system update catalog entries, including classification and severity facets.
- Selecting catalog entries whose enrichment is missing or stale for refresh processing.
- Stable, validated keyset pagination using timestamps and MongoDB `ObjectId` values.

The implementation is tenant-aware: repository queries include the tenant identifier wherever the persisted model requires tenant isolation.

## Module Location and Ownership

The source files are owned by the OpenFrame OSS Library rather than this repository. They are consumed from the pinned Maven dependency shown below.

| Artifact | Version | Responsibility |
|---|---:|---|
| `com.openframe.oss:openframe-data-mongo-sync` | `7.0.11` | MongoDB documents, repository contracts, custom query implementations, and persistence infrastructure |

The source definitions are available in the library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`:

- [CustomDeviceOsStateRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsStateRepository.java)
- [CustomDeviceOsStateRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsStateRepositoryImpl.java)
- [CustomDeviceOsUpdateHistoryRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsUpdateHistoryRepository.java)
- [CustomDeviceOsUpdateHistoryRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomDeviceOsUpdateHistoryRepositoryImpl.java)
- [CustomOsUpdateDeviceRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepository.java)
- [CustomOsUpdateDeviceRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepositoryImpl.java)
- [CustomOsUpdateRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateRepository.java)
- [CustomOsUpdateRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateRepositoryImpl.java)
- [OsUpdateKeysetCursor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/OsUpdateKeysetCursor.java)

## Architecture Overview

The contracts expose domain-specific operations while the implementations translate those operations into Spring Data MongoDB queries and aggregation pipelines. The surrounding services provide filters, sort settings, update documents, and tenant context.

```mermaid
flowchart LR
    Caller["RMM service or API caller"] --> Contracts["Repository contracts"]
    Contracts --> State["Device OS state repository"]
    Contracts --> History["OS update history repository"]
    Contracts --> Devices["OS update device repository"]
    Contracts --> Catalog["OS update catalog repository"]
    State --> Mongo["MongoTemplate"]
    History --> Mongo
    Devices --> Mongo
    Catalog --> Mongo
    Mongo --> Database["MongoDB OS update collections"]
    Cursor["OsUpdateKeysetCursor"] --> Devices
    Cursor --> Catalog
```

## Repository Responsibilities

### Device OS State Repository

`CustomDeviceOsStateRepository` exposes `findOsVersionPage`. Its implementation, `CustomDeviceOsStateRepositoryImpl`, produces a page of operating-system version aggregates for a tenant and platform.

The query behavior is:

1. Match the tenant and `OsPlatform`.
2. Require a non-null operating-system version.
3. Optionally restrict results to a supplied collection of machine identifiers.
4. If a cursor is present, keep versions lexically below that cursor.
5. Group first by operating-system version, build, and product name to count devices.
6. Group again by operating-system version and collect build and product-name count entries.
7. Sort by operating-system version descending and apply the requested limit.

A null `machineIds` value means all devices for the tenant and platform. The result is intended for operating-system inventory or fleet-distribution views rather than individual-device pagination.

```mermaid
flowchart TD
    Request["OS version page request"] --> Match["Match tenant, platform, and optional machines"]
    Match --> Version["Require non-null OS version"]
    Version --> GroupDetails["Group by version, build, and product name"]
    GroupDetails --> GroupVersion["Group by OS version"]
    GroupVersion --> Sort["Sort versions descending"]
    Sort --> Page["Return limited aggregate page"]
```

### Device OS Update History Repository

`CustomDeviceOsUpdateHistoryRepository` reads the installation history for one tenant and machine. `CustomDeviceOsUpdateHistoryRepositoryImpl` uses a compound keyset consisting of `installedAt` and MongoDB `_id`.

The default order is newest installation first, using descending `installedAt` followed by descending `_id`. The cursor format is:

```text
<installed-at-epoch-milliseconds>|<mongo-object-id>
```

When a cursor is supplied, the implementation returns records that are older than the cursor timestamp, or records with the same timestamp and a lower `_id`. This prevents duplicates and skipped entries when multiple history records share an installation timestamp.

Malformed cursors produce a `BadRequestException` when they have no separator, contain invalid epoch milliseconds, or contain an invalid MongoDB `ObjectId`.

### OS Update Device Repository

`CustomOsUpdateDeviceRepository` manages the devices associated with one `OsUpdate`. Its implementation, `CustomOsUpdateDeviceRepositoryImpl`, supports:

- Tenant, platform, and update-identifier matching.
- Optional status filtering.
- Optional organization filtering.
- Sorting by `pendingSince` or `installedAt`.
- A default sort of newest pending time first.
- Stable pagination across rows where the selected sort field is populated and rows where it is null.

Rows with a value in the selected sort field always precede rows without a value. Within the populated group, records are ordered by the requested direction and `_id` as a tie-breaker. Null-valued rows are ordered by `_id` in the same direction.

The cursor is parsed using `OsUpdateKeysetCursor`. It contains an optional timestamp and a key. A cursor with a timestamp continues through populated rows. A cursor with an empty timestamp identifies a position among rows without a value and uses the key as the `_id` boundary.

```mermaid
flowchart TD
    DeviceRequest["OS update device page"] --> MatchDevice["Match tenant, platform, and identifier"]
    MatchDevice --> Filters["Apply status and organization filters"]
    Filters --> HasValue["Fetch rows with sort value"]
    HasValue --> Missing["Fill remaining limit"]
    Missing --> NoValue["Fetch rows without sort value"]
    NoValue --> Result["Return ordered device page"]
```

### OS Update Catalog Repository

`CustomOsUpdateRepository` and `CustomOsUpdateRepositoryImpl` provide persistence operations for the operating-system update catalog.

#### Catalog paging and filtering

`findPage` supports tenant-scoped filtering by:

- Platform.
- Classification.
- Severity.
- Explicitly including updates without a severity.
- Search text.
- A collection of update identifiers.

Search text is treated as literal text, not as a regular-expression pattern. The implementation quotes the input and performs a case-insensitive contains match against display names, knowledge-base article identifiers, and CVE identifiers.

Only `firstSeenAt` and `publishedAt` are sortable. The default is newest `firstSeenAt`. As with device paging, records with a populated sort field precede records without one, and `_id` provides deterministic ordering for ties and null-valued rows.

#### Counts and facets

The repository exposes:

- `count`, which returns the number of catalog updates matching the complete filter.
- `countByClassification`, which removes the classification filter before grouping so that each classification facet reflects the other active filters.
- `countBySeverity`, which removes severity restrictions, including the without-severity flag, before grouping.

These methods use MongoDB aggregation for option counts and are suitable for filter controls that need both result totals and facet totals.

#### Enrichment refresh selection

`findEnrichedBefore` selects catalog entries for enrichment work when `enrichedAt` is null or earlier than the supplied threshold. Results are scoped to a tenant, ordered by `_id` ascending, and paged with an optional `afterId`. This gives refresh workers a deterministic scan without relying on a mutable display sort.

## Keyset Pagination

The module favors keyset pagination over offset pagination. This keeps page traversal stable and avoids the increasing scan cost associated with large offsets.

### Cursor Encoding

`OsUpdateKeysetCursor` stores two values:

- `instant`: the timestamp used by the selected sort field, or null when the row has no sort value.
- `key`: the secondary ordering key, normally a MongoDB `ObjectId` represented as text.

Encoding uses an empty timestamp for null values:

```text
<epoch-milliseconds>|<key>
```

Parsing validates the separator and key. `parse` requires a timestamp, while `parseWithOptionalInstant` permits the null-timestamp form used to transition into the group of rows without sort values.

### Ordering Guarantees

The implementations use a timestamp-or-domain-field plus `_id` ordering pair:

- Timestamp descending or ascending according to the requested sort.
- `_id` in the same direction for equal timestamps.
- Null sort values after all non-null values.
- `_id` ordering within the null-value group.

This ordering makes the last row of a page sufficient to resume the next page without repeating or losing records.

## Tenant Isolation and Query Safety

Tenant identifiers are included directly in repository criteria for device OS state, history, catalog updates, and update-device associations. Callers must supply the tenant identifier associated with the authenticated request or processing context.

Cursor input is treated as untrusted input. The implementations reject malformed timestamps, missing separators, missing keys, and invalid `ObjectId` values with `BadRequestException` rather than silently changing the page boundary.

Catalog search input is quoted before it is compiled as a regular expression. This ensures that user-entered characters are interpreted literally instead of becoming regular-expression operators.

## Data Flow Through the Module

```mermaid
sequenceDiagram
    participant Caller as "RMM service"
    participant Repo as "Repository implementation"
    participant Cursor as "Cursor parser"
    participant Mongo as "MongoTemplate"
    participant DB as "MongoDB"

    Caller->>Repo: Request page with filters, sort, and cursor
    Repo->>Cursor: Parse cursor when present
    Cursor-->>Repo: Validated timestamp and key
    Repo->>Mongo: Build criteria, sort, and limit
    Mongo->>DB: Execute query or aggregation
    DB-->>Mongo: Matching documents or grouped results
    Mongo-->>Repo: Mapped domain results
    Repo-->>Caller: Page and cursor-ready last row
```

## Operational Considerations

- MongoDB indexes should support tenant and primary filter fields, followed by the fields used for sorting and keyset continuation.
- Aggregation workloads for device OS state and facet counts should be evaluated against expected fleet size and cardinality.
- Consumers should preserve the returned cursor exactly rather than reconstructing it from display fields.
- Consumers should treat a `BadRequestException` for a cursor as a client or worker-state error and restart from a valid earlier boundary.
- Enrichment workers should use the `afterId` continuation from `findEnrichedBefore` to make refresh scans resumable.

## Component Inventory

| Component | Role |
|---|---|
| `CustomDeviceOsStateRepository` | Contract for OS-version aggregate pages |
| `CustomDeviceOsStateRepositoryImpl` | MongoDB aggregation for OS-version, build, and product-name counts |
| `CustomDeviceOsUpdateHistoryRepository` | Contract for per-device OS update history pages |
| `CustomDeviceOsUpdateHistoryRepositoryImpl` | Newest-first history query and timestamp/ObjectId cursor encoding |
| `CustomOsUpdateDeviceRepository` | Contract for devices associated with one OS update |
| `CustomOsUpdateDeviceRepositoryImpl` | Filtered, sortable device query with null-aware keyset pagination |
| `CustomOsUpdateRepository` | Contract for OS update catalog paging, counts, facets, and enrichment scans |
| `CustomOsUpdateRepositoryImpl` | Catalog query, literal search, aggregation counts, and enrichment selection |
| `OsUpdateKeysetCursor` | Shared timestamp-and-key cursor value object for catalog and device pagination |

## Summary

Rmm Osupdate Repositories is the persistence layer for operating-system update inventory, catalog data, device targeting, and installation history. Its custom MongoDB implementations combine tenant-aware criteria, aggregation, literal search, null-aware sorting, and validated keyset cursors. The result is a repository boundary that supports both interactive RMM views and resumable background processing while keeping pagination deterministic across changing and incomplete update data.
