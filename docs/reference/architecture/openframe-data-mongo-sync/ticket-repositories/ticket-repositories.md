# Ticket Repositories

## Purpose

The Ticket Repositories module provides the MongoDB persistence boundary for tenant-isolated ticket data. It is supplied by the OpenFrame OSS Library through the `com.openframe.oss:openframe-data-mongo-sync` artifact at version `7.0.11`, and is consumed by the OpenFrame service layer as a custom repository contract plus its conditional implementation.

The module is deliberately focused on persistence concerns rather than ticket workflow orchestration. It builds filtered and tenant-scoped queries, supports stable cursor pagination, calculates ticket metrics, performs targeted status and denormalized-name updates, and stamps activity fields without turning every event into a full ticket save.

## Module Location And Ownership

The implementation belongs to the upstream OpenFrame OSS Library rather than this repository. The source files documented here are:

- [`CustomTicketRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepository.java)
- [`CustomTicketRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepositoryImpl.java)

The implementation is enabled only when `openframe.tenant-isolation.enabled` is set to `true`. It extends tenant-aware repository support and uses the tenant-aware MongoDB template, so callers do not need to repeat the tenant predicate for aggregate operations.

## Architecture Overview

The repository has a narrow contract and a MongoDB-specific implementation. Query construction remains separate from pagination and mutation logic, while optional outbox integration allows title changes to be published to ticket projections when the publishing infrastructure is available.

```mermaid
flowchart LR
    Caller["Ticket Service or API Caller"] --> Contract["Custom Ticket Repository"]
    Contract --> Implementation["Custom Ticket Repository Implementation"]
    Implementation --> TenantSupport["Tenant Aware Repository Support"]
    TenantSupport --> Mongo["Tenant Aware Mongo Template"]
    Mongo --> Tickets[("Ticket Documents")]
    Implementation -.-> Outbox["Optional Outbox Publisher"]
    Outbox -.-> Projections["Ticket Aggregate Projections"]
```

## Responsibilities

- **Querying:** Combine ticket filters, text search, status and activity criteria, owner scope, ID restrictions, and creation-time bounds into MongoDB queries.
- **Tenant isolation:** Apply tenant criteria to counts and aggregate queries, and apply device and organization ownership constraints for restricted agent views.
- **Pagination:** Provide forward and backward keyset pagination with a stable `_id` tie-breaker and validation for malformed or incompatible cursors.
- **Metrics:** Count tickets by status kind and status ID, return tenant totals, and calculate average resolution time for resolved tickets.
- **Workflow mutations:** Move one ticket between statuses or reassign all tickets from one status to another.
- **Denormalized data maintenance:** Refresh copied assignee, resolver, organization, and device-hostname fields after their source entities change.
- **Activity tracking:** Update last-activity and client-wait timestamps using targeted writes that preserve ticket version semantics.
- **Event publication:** Publish title changes through the optional outbox publisher and ticket aggregate specification when those beans are present.

## Component Documentation

The detailed contract, query behavior, pagination rules, metrics, targeted updates, and maintenance guidance are documented in [Ticket Repositories](ticket-repositories/ticket-repositories.md).

## Data And Dependency Flow

Ticket queries are assembled from caller-provided filters and tenant context. The implementation then executes ordinary finds, counts, aggregations, or targeted updates against the ticket collection. Owner-scoped queries additionally enforce the device and organization snapshot captured on the ticket.

```mermaid
flowchart TD
    Request["Ticket Query Request"] --> Filters["Ticket Filters and Search"]
    Filters --> Scope["Tenant and Owner Scope"]
    Scope --> Query["MongoDB Query"]
    Query --> Page["Keyset Pagination"]
    Query --> Count["Counts and Resolution Metrics"]
    Query --> Mutation["Status, Name, Title, or Activity Update"]
    Page --> Result["Ticket Results"]
    Count --> Metrics["Ticket Metrics"]
    Mutation --> Document["Updated Ticket Document"]
```

## Operational Characteristics

### Consistency And Concurrency

Status moves use conditional matching for single-ticket transitions and targeted multi-document updates for bulk reassignment. Copied-name updates only touch documents whose stored copy is outdated. Activity and pending-approval writes increment the version by zero so background messages do not conflict with concurrent user edits.

Title updates use a returned-document write. If the optional outbox publisher reports an optimistic-locking conflict, the implementation retries the plain title write because the operation is idempotent with respect to the title field.

### Search And Sort

Text search is case-insensitive and matches title, device hostname, organization name, or assignee name. A search containing only digits is also interpreted as a ticket number when it fits an integer. Supported sort fields are explicitly allow-listed, and `_id` is the default and final tie-breaker.

### Failure Boundaries

Invalid cursor values, incompatible cursor sort metadata, and malformed MongoDB object IDs result in an invalid-cursor failure rather than silently returning an incorrect page. Unknown status-kind values encountered during aggregation are skipped with a warning.

## Integration Notes

The module consumes ticket documents, status-kind values, activity filters, ownership scope, cursor types, tenant-aware MongoDB infrastructure, and optional outbox publishing types from the OpenFrame OSS Library. The tenant application packages these capabilities into its service and API applications; this module itself does not expose an HTTP route.

For deployment and runtime configuration, refer to the platform configuration that enables tenant isolation and supplies the MongoDB connection. No additional local route or endpoint is defined by this repository module.


## Repository Contract

`CustomTicketRepository` exposes query construction, cursor pagination, statistics, status transitions, denormalized-field repair, and targeted activity updates. Its main operations are:

| Area | Operations |
| --- | --- |
| Querying | `buildTicketQuery`, `countTickets`, `findTicketsWithCursor` |
| Cursors | `keysetCursor`, `isSortableField`, `getDefaultSortField` |
| Metrics | `countTicketsByStatusKind`, `countTicketsByStatusId`, `getTotalCount`, `getAverageResolutionTimeMs` |
| Status | `reassignTicketsToStatus`, `moveFromStatus`, `findAuditFieldsByStatusId` |
| Copied fields | `updateAssignedName`, `updateResolvedByName`, `updateOrganizationName`, `updateDeviceHostname` |
| Ticket state | `updateTitle`, `updatePendingApproval`, `updateLastActivityAt`, `updateActivityAndAwaiting` |

## Query Construction

`buildTicketQuery` converts non-empty filter collections into MongoDB `$in` criteria for ticket numbers, status IDs, status kinds, organizations, assignees, devices, and creation sources. It also supports creation-time ranges, escalation and pending-approval flags, activity criteria, explicit ticket-ID restrictions, free-text search, and owner scope.

Text search trims input and performs literal, case-insensitive matching against `title`, `deviceHostname`, `organizationName`, and `assignedName`. Digit-only input is additionally parsed as an exact integer `ticketNumber` search when possible. The search value is quoted before being used as a regular expression, preventing user input from becoming a regular expression pattern.

Owner scope restricts results to the scoped machine and, when present, the scoped organization. Tickets with a null organization snapshot remain visible for compatibility with pre-backfill records. The lower `createdAt` bound is clamped to the organization's assignment time, preventing an agent from seeing earlier tickets.

Activity filtering supports stale, active, and awaiting-external states. Per-status stale cutoffs are grouped efficiently, with a default cutoff for unmapped statuses. If `lastActivityAt` is absent, `createdAt` is used as the activity fallback. A false boolean filter matches missing legacy fields as well as explicit false values.

## Keyset Pagination Details

The implementation supports ascending and descending pagination and adds `_id` as a deterministic tie-breaker for every sort field other than `_id`. Supported fields are `_id`, `ticketNumber`, `statusKind`, `organizationName`, `assignedName`, `deviceHostname`, `createdAt`, `updatedAt`, `resolvedAt`, `lastActivityAt`, and `order`.

`KeysetCursor` records the sort value, direction, and document ID. `CursorPosition.RowId` can derive an anchor by reading the referenced ticket. An unrecognized cursor, invalid object ID, or cursor whose sort metadata does not match the request raises `InvalidCursorException`. Null sort values have explicit continuation rules so pagination does not skip records with missing denormalized fields.

```mermaid
sequenceDiagram
    participant Client as Client
    participant Repository as Ticket Repository
    participant Mongo as MongoDB
    Client->>Repository: Request page with cursor, sort, and direction
    Repository->>Repository: Validate cursor and derive keyset anchor
    Repository->>Mongo: Query after anchor with stable _id tie-breaker
    Mongo-->>Repository: Return limited ticket page
    Repository-->>Client: Tickets and cursor for next page
```

## Statistics And Status Changes

Tenant-aware aggregation calculates counts by `TicketStatusKind`, counts by status ID, total ticket count, and average resolution time. Average resolution uses only documents with both `createdAt` and `resolvedAt`, calculating the difference in milliseconds. Unknown persisted status-kind strings are logged and omitted rather than failing the entire aggregation.

`reassignTicketsToStatus` applies a bulk update to all tickets with a source status. `moveFromStatus` requires the ticket ID and expected source status, making a single-ticket move conditional and safe against stale callers. Both transitions set the target status fields and `updatedAt`. Audit reads use primary read preference and project only the fields needed for status-change auditing.

## Targeted Updates And Publishing

The repository intentionally avoids full ticket saves for derived or event-driven changes:

- Title updates set `title` and `updatedAt`. When `OutboxPublisher` and `TicketAggregateSpec` are available, the write is published so ticket projections can observe it. An optimistic-lock conflict is retried because the title assignment is a safe direct set.
- Copied-name methods update only records whose source identifier matches and whose copied value is stale.
- Pending approval updates use a zero version increment so a derived flag does not conflict with a concurrent user edit.
- Activity updates set `lastActivityAt` and optionally set or clear `awaitingClientSince` in one operation. They return the newly stamped ticket and do not change `updatedAt`.

```mermaid
flowchart TD
    Event["Ticket or client event"] --> Update["Targeted MongoDB update"]
    Update --> Activity["Activity timestamp"]
    Update --> Waiting["Awaiting-client timestamp"]
    Update --> Derived["Approval or copied display field"]
    Update --> Returned["Returned Ticket document"]
    Returned --> Broadcast["Caller can broadcast consistent state"]
```

## Tenant Isolation And Configuration

The implementation is conditional on `openframe.tenant-isolation.enabled=true` and relies on `TenantAwareRepositorySupport` plus `TenantAwareMongoTemplate`. Callers must execute it within the configured tenant context. Aggregate statistics explicitly apply tenant criteria; owner-scoped reads add machine and organization visibility rules on top of tenant isolation.

```yaml
openframe:
  tenant-isolation:
    enabled: true
```

The repository does not define HTTP routes. It is a persistence component used by higher-level OpenFrame services and APIs. MongoDB connectivity, indexes, outbox beans, and tenant context are supplied by the surrounding application configuration.

## Maintenance Guidance

When adding a filter, update the filter contract and query builder together, define behavior for null and legacy fields, and review indexes for common combinations. When adding a sortable field, update the allow-list, cursor serialization, value conversion, null ordering, and both pagination directions. When adding a targeted write, decide explicitly whether it should update `updatedAt`, participate in optimistic versioning, return the changed document, and publish through the outbox.

Changes to this module should be reviewed against the pinned `com.openframe.oss:openframe-data-mongo-sync` dependency at version `7.0.11`, because the implementation is supplied by the OpenFrame OSS Library rather than defined locally in the tenant repository.