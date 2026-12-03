# Ticket Repositories

## Purpose

The Ticket Repositories module provides the tenant-aware MongoDB persistence boundary for ticket records. It combines query construction, cursor-based pagination, ticket metrics, status transitions, denormalized-name maintenance, activity stamping, and optional event publication behind the `CustomTicketRepository` contract.

The module is implemented by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned by this service at version `7.0.11`. The implementation is therefore library code assembled into the tenant service rather than code defined in this repository.

## Source Components

| Component | Responsibility | Source |
|---|---|---|
| `CustomTicketRepository` | Declares the ticket query, pagination, aggregation, transition, update, and sorting operations. | [CustomTicketRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepository.java) |
| `CustomTicketRepositoryImpl` | Implements the contract with `TenantAwareMongoTemplate`, MongoDB criteria, aggregations, targeted updates, and optional outbox publication. | [CustomTicketRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepositoryImpl.java) |

## Architecture Overview

The repository sits between application services and tenant-isolated MongoDB storage. Callers construct a domain filter and pagination request, while the implementation adds tenant and, where applicable, device-owner constraints before executing the query.

```mermaid
flowchart LR
    Caller["Ticket service or API caller"] --> Contract["CustomTicketRepository"]
    Contract --> Impl["CustomTicketRepositoryImpl"]
    Impl --> Scope["Tenant and owner scope"]
    Scope --> Query["MongoDB Query and Aggregation"]
    Query --> Mongo["TenantAwareMongoTemplate"]
    Mongo --> Tickets["Ticket documents"]
    Impl --> Publisher["Optional OutboxPublisher"]
    Publisher --> Projections["Ticket aggregate projections"]
```

`CustomTicketRepositoryImpl` is enabled only when `openframe.tenant-isolation.enabled` is `true`. It extends tenant-aware repository support, so aggregate counts and total counts are constrained by the current tenant context. Owner-scoped queries add a device and organization boundary for agent principals.

## Query Construction

`buildTicketQuery` composes independent criteria into a Spring Data MongoDB `Query`. It supports the following filter dimensions:

- Ticket numbers, status identifiers, status kinds, organization identifiers, assignee identifiers, device identifiers, and creation sources.
- Created-at ranges, using an inclusive lower bound and exclusive upper bound.
- Escalation and pending-approval flags. A false flag matches both explicit `false` and documents where the field is absent, preserving compatibility with older records.
- A restriction to an explicit set of ticket identifiers.
- Owner scope, requiring the ticket owner machine to match and allowing either the current organization or a missing organization snapshot.
- Activity states: stale, active, and awaiting external input.

When an owner scope contains an organization assignment time, that timestamp becomes an additional lower bound for `createdAt`. The effective lower bound is the later of the caller's requested start and the assignment cutoff, preventing an agent from seeing tickets created before the device became associated with the organization.

### Text Search

Text search trims the input and performs a case-insensitive, literal regular-expression match against:

- `title`
- `deviceHostname`
- `organizationName`
- `assignedName`

A search value containing only digits is also parsed as an integer and compared with `ticketNumber`. The text is quoted before building regular expressions, so user input is treated as literal search text rather than a regular-expression program.

### Activity Filtering

Activity criteria are translated into threshold clauses. Status-specific stale cutoffs are grouped by equal timestamp to reduce repeated predicates. Tickets without `lastActivityAt` fall back to `createdAt`, which keeps older documents and records created before activity tracking meaningful. Awaiting-external filtering checks for a non-null `awaitingClientSince` value.

```mermaid
flowchart TD
    Filter["TicketQueryFilter"] --> Basic["Basic field criteria"]
    Filter --> Activity["Activity criteria"]
    Filter --> Scope["ClientOwnerScope"]
    Search["Optional search text"] --> SearchFields["Title, device, organization, assignee"]
    Basic --> Combined["Combined MongoDB query"]
    Activity --> Combined
    Scope --> Combined
    SearchFields --> Combined
    Combined --> Execute["Tenant-scoped execution"]
```

## Cursor Pagination and Sorting

The module uses keyset pagination rather than skip-and-limit offsets. `findTicketsWithCursor` accepts a `CursorPosition`, direction, limit, and sort field. The implementation:

1. Converts the requested direction into an effective fetch direction, reversing it for backward navigation.
2. Validates an existing `KeysetCursor` against the requested field and direction.
3. Converts a row identifier into an anchor by loading the row when the selected sort field is not `_id`.
4. Adds a cursor bound to the existing query.
5. Sorts by the requested field and then `_id` as a deterministic tie-breaker.
6. Applies the requested limit.

The default sort field is `_id`. Supported sortable fields are `_id`, `ticketNumber`, `statusKind`, `organizationName`, `assignedName`, `deviceHostname`, `createdAt`, `updatedAt`, `resolvedAt`, `lastActivityAt`, and `order`.

The cursor logic explicitly handles null sort values. In descending scans, null values are included after the non-null values; in ascending scans, the cursor predicate includes the remaining non-null values when the anchor is inside the null group. Invalid object identifiers, unrecognized cursor positions, incompatible sort metadata, and malformed ticket-number cursor values produce `InvalidCursorException`.

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Repo as "Ticket repository"
    participant Mongo as "MongoDB"
    Caller->>Repo: Request page with filters and cursor
    Repo->>Repo: Validate sort and derive keyset anchor
    Repo->>Mongo: Execute query with cursor bound and tie-breaker
    Mongo-->>Repo: Ordered ticket page
    Repo->>Repo: Build cursor from final ticket
    Repo-->>Caller: Tickets and next cursor
```

## Counts and Resolution Metrics

The repository exposes both filtered and tenant-wide statistics:

- `countTickets(Query)` counts documents matching a caller-built query.
- `countTicketsByStatusKind()` groups tenant tickets by `statusKind` and converts known values to `TicketStatusKind`.
- `countTicketsByStatusId()` groups tenant tickets by `statusId`.
- `getTotalCount()` counts all tickets in the current tenant.
- `getAverageResolutionTimeMs()` averages `resolvedAt - createdAt` for tickets with both timestamps and returns an empty optional when no qualifying result exists.

Unknown status-kind strings are ignored and logged as warnings instead of failing the entire aggregation result.

## Status Transitions and Audit Reads

`reassignTicketsToStatus` performs a bulk update for every ticket currently in a source status. `moveFromStatus` performs a conditional single-ticket transition, requiring both the ticket identifier and expected source status. Both operations update `statusId`, `statusKind`, and `updatedAt`.

`findAuditFieldsByStatusId` reads a compact projection containing title, ticket number, organization, device, and status fields. It uses the primary read preference so audit and transition-related reads observe the latest primary state.

These operations are direct repository mutations. Callers that require broader aggregate publication should use the surrounding application workflow or a normal aggregate save path.

## Targeted Updates and Denormalized Data

The implementation updates copied display fields in place when a referenced entity is renamed:

| Method | Source identity | Copied field |
|---|---|---|
| `updateAssignedName` | `assignedTo` | `assignedName` |
| `updateResolvedByName` | `resolvedById` | `resolvedByName` |
| `updateOrganizationName` | `organizationId` | `organizationName` |
| `updateDeviceHostname` | `deviceId` | `deviceHostname` |

Each operation updates only documents whose copied value differs from the new value and returns the modified count. Passing `Ticket.class` to the Mongo template preserves optimistic-locking behavior for these updates, so stale ticket copies cannot silently overwrite a concurrently renamed record.

`updatePendingApproval` changes the derived pending-approval flag while incrementing the version by zero. This deliberately avoids creating a version conflict with a concurrent full ticket save.

## Title Updates and Event Publication

`updateTitle` uses `findAndModify` to set the title and `updatedAt`, returning the new document. If both an `OutboxPublisher` and `TicketAggregateSpec` are available, the write is executed through the publisher so ticket projections receive the change like a normal aggregate save.

If an optimistic-locking conflict occurs after a concurrent ticket save, the implementation retries the plain title assignment. The retry is safe because the operation is a targeted `$set` rather than a replacement of the full ticket document. If publication dependencies are unavailable, the method performs the write directly.

## Activity and Client-Wait State

The repository provides two targeted activity operations:

- `updateLastActivityAt` stamps `lastActivityAt`.
- `updateActivityAndAwaiting` stamps `lastActivityAt` and either sets or removes `awaitingClientSince`.

Both return the updated ticket document when it exists. They never perform a full save and do not alter `updatedAt`, because `updatedAt` represents a ticket status or record change to clients rather than an ordinary conversation message. Both operations apply an increment of zero to the version to avoid introducing optimistic-lock conflicts for activity-only writes.

```mermaid
flowchart TD
    Message["Ticket activity message"] --> Stamp["Targeted activity update"]
    Stamp --> Awaiting{"Client awaiting state supplied?"}
    Awaiting -->|"Yes"| SetWait["Set awaitingClientSince"]
    Awaiting -->|"No"| ClearWait["Unset awaitingClientSince"]
    SetWait --> Return["Return updated ticket"]
    ClearWait --> Return
    Return --> Broadcast["Caller may broadcast consistent state"]
```

## Tenant Isolation and Consistency Rules

The module's most important invariants are:

- The implementation is conditional on tenant isolation being enabled.
- Aggregate statistics use `tenantCriteria()` and therefore do not cross tenant boundaries.
- Agent owner scope requires the matching owner machine and applies the organization assignment cutoff.
- Cursor pagination always includes `_id` as a tie-breaker unless `_id` is already the selected field.
- Targeted activity and pending-approval updates preserve the ticket version.
- Title changes can participate in outbox publication and are retried after an optimistic-lock conflict.
- Status transition writes update `updatedAt`, while message activity writes intentionally do not.

## Operational Considerations

When adding a new sortable field, update the sortable-field allowlist, cursor serialization, cursor value conversion, and cursor predicate generation together. A field is not safely pageable merely because MongoDB can sort it.

When adding a new query filter, preserve the composition behavior of existing `$or` and `$and` clauses. Cursor bounds are merged manually under `$and` because adding another criterion for keys already used by search or other query tags can produce invalid or conflicting MongoDB query structures.

When changing denormalized ticket fields, use targeted update methods where possible. Full document saves can trigger optimistic locking and can unintentionally modify audit timestamps or unrelated fields.

## Related Library Boundary

Ticket persistence is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` module. The tenant service consumes that library at version `7.0.11`; the source links above point to the exact library revision represented by the documented components.
