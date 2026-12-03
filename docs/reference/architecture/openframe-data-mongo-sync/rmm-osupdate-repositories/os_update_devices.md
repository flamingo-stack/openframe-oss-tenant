# Os Update Devices

The Os Update Devices module is the device-association persistence boundary for operating-system update data in OpenFrame. It belongs to the `openframe-data-mongo-sync` repository layer and retrieves managed devices associated with a particular operating-system update.

The module does not execute updates, schedule endpoint work, or publish commands. Instead, it provides a tenant- and platform-scoped MongoDB query boundary for higher-level OS update services and API flows. Its primary read path supports filtering, deterministic sorting, and keyset pagination.

## Module Placement

Os Update Devices is one of four persistence concerns within the RMM operating-system update repository group:

```mermaid
flowchart TD
    Root["OpenFrame Data Mongo Sync"] --> Group["RMM OS Update Repositories"]
    Group --> Catalog["Os Update Catalog"]
    Group --> Devices["Os Update Devices"]
    Group --> State["Device Os State"]
    Group --> History["Device Os Update History"]
```

The neighboring boundaries have different responsibilities:

- [Os Update Catalog](os_update_catalog.md) stores reusable update definitions.
- **Os Update Devices** retrieves device records associated with one update.
- **Device Os State** provides current operating-system version aggregates and state-oriented queries.
- **Device Os Update History** provides historical installation records for a device.

The parent repository documentation, [RMM Osupdate Repositories](rmm-osupdate-repositories.md), describes the shared repository conventions and the other persistence slices in more detail.

## Runtime Ownership

The implementation is supplied by the OpenFrame OSS Library and assembled into the OpenFrame OSS Tenant runtime. It is not a local service implementation in this repository.

| Concern | Verified value |
| --- | --- |
| Runtime artifact | `com.openframe.oss:openframe-data-mongo-sync:7.0.11` |
| Repository package | `com.openframe.data.repository.rmm.osupdate` |
| Persistence technology | Spring Data MongoDB through `MongoTemplate` |
| Repository contract | `CustomOsUpdateDeviceRepository` |
| Repository implementation | `CustomOsUpdateDeviceRepositoryImpl` |
| Primary data | Device associations for an `OsUpdate` |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |

The source files are available in the pinned library revision documented by the parent module:

- [`CustomOsUpdateDeviceRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepository.java)
- [`CustomOsUpdateDeviceRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/rmm/osupdate/CustomOsUpdateDeviceRepositoryImpl.java)

## Responsibilities

The module has a deliberately narrow persistence responsibility:

1. Identify the tenant, platform, and update identifier that scope a device query.
2. Retrieve devices associated with a particular `OsUpdate`.
3. Optionally restrict results by device status.
4. Optionally restrict results by organization.
5. Sort results by `pendingSince` or `installedAt`.
6. Apply a stable keyset cursor to continue a result set.
7. Return a bounded page to the calling service.

The module does not own the decision to approve an update, the endpoint operation that installs it, or the publication of an update result. Those concerns belong to higher-level service, client, and API components.

## Architecture Overview

```mermaid
flowchart LR
    Caller["OS Update Service or API"] --> Contract["Custom Os Update Device Repository"]
    Contract --> Implementation["Custom Os Update Device Repository Implementation"]
    Implementation --> Scope["Tenant, Platform, and Update Scope"]
    Implementation --> Filters["Status and Organization Filters"]
    Implementation --> Sort["Pending or Installed Sort"]
    Scope --> Mongo["MongoDB"]
    Filters --> Mongo
    Sort --> Mongo
    Mongo --> Page["Device Page and Next Cursor"]
    Page --> Caller
```

The contract separates the query capability required by callers from the MongoDB-specific implementation. The implementation constructs the query, applies the repository's scoping and ordering rules, maps the result, and exposes pagination metadata to the caller.

## Query Scope And Isolation

A device query is first bound to the update context. The verified query behavior matches the update's:

- Tenant
- Platform
- Identifier

This prevents a device association from another tenant or platform from being returned merely because it shares an update identifier. Optional organization and status criteria narrow the already-scoped result rather than replacing the base scope.

```mermaid
flowchart TD
    Request["Device Page Request"] --> Tenant["Match Tenant"]
    Tenant --> Platform["Match Platform"]
    Platform --> Update["Match Update Identifier"]
    Update --> Optional["Apply Optional Status or Organization Filter"]
    Optional --> Sort["Apply Sort and Cursor"]
    Sort --> Result["Return Device Page"]
```

Tenant isolation is therefore part of the repository query predicate, not an assumption made by the caller. Authorization and user-facing access checks still belong to the API or service layer that invokes the repository.

## Filtering Behavior

The module supports the following optional narrowing operations:

### Device Status

A caller can restrict the page to devices in a requested status. The module applies this filter after the update's tenant, platform, and identifier have established the association scope.

The exact status values and their lifecycle transitions are defined by the persisted domain model and are not duplicated here. Callers should use the shared domain types rather than passing ad hoc strings.

### Organization

A caller can restrict results to a particular organization. This supports organization-level views while retaining the tenant and platform constraints of the update association.

The repository is responsible for applying the organization criterion to the database query. It is not responsible for deciding whether the requesting principal may view that organization; that authorization decision remains outside the persistence boundary.

## Sorting and Keyset Pagination

Supported sort fields are:

- `pendingSince`, which is the default sort field.
- `installedAt`.

The default ordering is newest pending time first. The implementation handles records with populated and missing sort values as separate ranges. Missing timestamps are placed after records with populated timestamps regardless of sort direction.

The cursor uses the selected timestamp when it is present and the MongoDB object identifier as a tie-breaker. This makes records with equal timestamps deterministic and allows the next page to continue from an exact position.

```mermaid
flowchart TD
    PageRequest["Page Request"] --> CursorCheck["Read Optional Cursor"]
    CursorCheck --> HasTime{"Cursor Has Timestamp?"}
    HasTime -->|"Yes"| Timed["Continue From Timestamp"]
    HasTime -->|"No"| Missing["Continue In Missing-Time Range"]
    Timed --> TieBreak["Use Object Identifier Tie-Breaker"]
    Missing --> MissingId["Use Object Identifier Ordering"]
    TieBreak --> Limit["Apply Page Limit"]
    MissingId --> Limit
    Limit --> Next["Encode Next Cursor"]
```

Keyset pagination is preferable to offset pagination for this data because new device associations can be inserted while a caller is walking through a result set. The timestamp-plus-identifier ordering preserves a stable continuation point without scanning and skipping an increasingly large number of records.

### Cursor Invariants

When extending the query or changing sort behavior, preserve these invariants:

1. The cursor must represent the complete ordering key.
2. The object identifier must remain the tie-breaker for equal timestamps.
3. Missing timestamp values must remain in a deterministic range.
4. Cursor interpretation must match the selected sort field and direction.
5. Invalid cursor values must be rejected rather than silently restarting pagination.

The shared repository conventions document cursor validation and `BadRequestException` handling in [RMM Osupdate Repositories](rmm-osupdate-repositories.md).

## Request and Response Flow

The following sequence describes the verified repository-level interaction. It intentionally avoids inventing a public HTTP route or an unverified method signature.

```mermaid
sequenceDiagram
    participant Service as "OS Update Service"
    participant Contract as "Repository Contract"
    participant Repository as "Mongo Repository"
    participant Mongo as "MongoDB"
    Service->>Contract: Request update devices with filters and cursor
    Contract->>Repository: Delegate device query
    Repository->>Repository: Build tenant, platform, and update criteria
    Repository->>Repository: Add status, organization, sort, and cursor criteria
    Repository->>Mongo: Execute bounded sorted query
    Mongo-->>Repository: Return matching device documents
    Repository->>Repository: Map page and encode continuation cursor
    Repository-->>Contract: Return device page
    Contract-->>Service: Return device page and pagination state
```

The caller can use the page to render an update's affected-device view, calculate operational summaries, or continue reading results. It should not interpret the repository page as proof that an update was installed; installation state and history are separate concerns.

## Relationship to Other OS Update Data

The module represents the association between an update and devices. It should be interpreted alongside, but not merged with, the other OS update stores:

```mermaid
flowchart LR
    Update["Os Update"] --> DeviceAssociation["Os Update Devices"]
    DeviceAssociation --> DeviceView["Affected Device View"]
    Update --> Catalog["Os Update Catalog"]
    Catalog --> Definition["Update Definition"]
    DeviceView --> State["Device Os State"]
    State --> Current["Current OS Distribution"]
    DeviceView --> History["Device Os Update History"]
    History --> Events["Installation History"]
```

A device association can identify an affected or tracked device without being the authoritative source for the device's current OS version or complete installation history. Higher-level workflows should query the appropriate sibling repository when they need current state or historical events.

## Failure Handling and Validation

The repository boundary is responsible for validating pagination input and constructing safe query criteria. Based on the shared repository behavior, maintainers should preserve the following failure semantics:

- Reject malformed cursor values with the established bad-request exception rather than silently returning the first page.
- Reject invalid timestamp or identifier portions of a cursor before constructing MongoDB criteria.
- Keep user-provided search or filter values as data, not executable query expressions, when adding future query capabilities.
- Preserve tenant and platform predicates on every query path, including paths introduced for counts or alternate sorting.
- Allow database failures to propagate through the repository's established persistence error handling instead of masking them as empty results.

Exact exception mappings, logging fields, and retry behavior should follow the surrounding `openframe-data-mongo-sync` conventions. The device repository should not log complete tenant-sensitive device documents in routine failures.

## Performance Considerations

Device pages are expected to be bounded and cursor-driven. For maintainers, the main performance considerations are:

- Keep the base tenant, platform, and update predicates selective.
- Preserve the sort and tie-breaker relationship required by keyset pagination.
- Avoid replacing cursor pagination with an offset query for large device populations.
- Add indexes only after checking the persisted document shape and the query patterns used by the library.
- Ensure optional organization and status filters do not accidentally bypass the primary update scope.

The exact MongoDB collection and index names are implementation details of the pinned OpenFrame OSS Library and should be confirmed from the source before operational tuning.

## Testing Strategy

Tests for this module should focus on repository contracts and query semantics:

1. **Scope tests** verify that tenant, platform, and update identifier are all required for a match.
2. **Status filter tests** verify both filtered and unfiltered pages.
3. **Organization filter tests** verify that organization narrowing is applied within the update scope.
4. **Sort tests** cover `pendingSince`, `installedAt`, ascending and descending behavior, and missing timestamps.
5. **Cursor tests** verify timestamp continuation, object-identifier tie-breaking, and malformed cursor rejection.
6. **Boundary tests** verify empty pages, page limits, and the final page without a next cursor.
7. **Isolation tests** verify that identical update identifiers in another tenant or platform are excluded.
8. **Integration tests** verify the generated MongoDB query against the supported persistence configuration.

No local test component was supplied in the module input. Test class names, fixtures, collection names, and exact result types therefore require confirmation from the upstream source and its test suite.

## Extension Guidance

Before changing this module:

1. Inspect the upstream repository contract and implementation at the pinned revision.
2. Confirm whether the requested field belongs to device association, catalog definition, current OS state, or history.
3. Preserve the tenant, platform, and update identity predicates.
4. Define null ordering and cursor encoding before adding a sortable field.
5. Retain the object identifier as a deterministic tie-breaker.
6. Add tests for every new filter, sort field, and cursor branch.
7. Check API and service callers before changing the repository contract.
8. Coordinate any persisted-document or index migration with the library release that supplies this module.

Avoid adding endpoint execution, update scheduling, package download logic, or authorization policy to this repository module. Those behaviors would blur the boundary between persistence and orchestration.

## Source Coverage Note

The supplied module tree identifies Os Update Devices as a child of `openframe-data-mongo-sync`, but its `CORE_COMPONENT_CODES` section is empty. The concrete behavior documented here is limited to the verified parent-module description and the pinned upstream repository links. The following details are not asserted because they were not supplied directly for this module: exact method signatures, document field definitions beyond the verified sort fields, MongoDB collection names, index declarations, serialization classes, and concrete callers.
