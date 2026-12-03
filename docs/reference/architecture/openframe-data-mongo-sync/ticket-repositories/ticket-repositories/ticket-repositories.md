# Ticket Repositories

## Overview

The Ticket Repositories sub-module defines the custom persistence contract and MongoDB implementation for tenant-isolated ticket documents. Both components are supplied by the OpenFrame OSS Library in the `com.openframe.oss:openframe-data-mongo-sync` artifact, version `7.0.11`.

- [`CustomTicketRepository.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepository.java) defines the application-facing contract.
- [`CustomTicketRepositoryImpl.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepositoryImpl.java) implements query, pagination, aggregation, and targeted update behavior.

## Repository Contract

`CustomTicketRepository` exposes query construction, cursor pagination, statistics, status transitions, denormalized-field repair, and targeted activity updates.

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

Text search trims input and performs literal, case-insensitive matching against `title`, `deviceHostname`, `organizationName`, and `assignedName`. Digit-only input is additionally parsed as an exact integer `ticketNumber` search when possible. The search value is quoted before it becomes a regular expression, preventing user input from being interpreted as a pattern.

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
- Pending-approval updates use a zero version increment so a derived flag does not conflict with a concurrent user edit.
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

The repository does not define HTTP routes. MongoDB connectivity, indexes, outbox beans, and tenant context are supplied by the surrounding application configuration.

## Maintenance Guidance

When adding a filter, update the filter contract and query builder together, define behavior for null and legacy fields, and review indexes for common combinations. When adding a sortable field, update the allow-list, cursor serialization, value conversion, null ordering, and both pagination directions. When adding a targeted write, decide explicitly whether it should update `updatedAt`, participate in optimistic versioning, return the changed document, and publish through the outbox.
