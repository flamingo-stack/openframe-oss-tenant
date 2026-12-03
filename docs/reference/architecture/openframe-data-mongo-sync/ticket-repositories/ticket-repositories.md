# Ticket Repositories

## Introduction

The Ticket Repositories module provides the MongoDB persistence boundary for tenant-scoped ticket data. It is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by the OpenFrame OSS Tenant service at version `7.0.11`.

The module has two core components:

- `CustomTicketRepository`, the repository contract used by application services.
- `CustomTicketRepositoryImpl`, the tenant-aware MongoDB implementation that builds queries, performs cursor-based reads, calculates ticket statistics, applies targeted updates, and optionally publishes ticket changes through the outbox.

The implementation is enabled only when `openframe.tenant-isolation.enabled` is set to `true`. This makes tenant isolation an activation boundary rather than an incidental behavior of individual callers.

For a concise component-level reference (responsibility boundary, source links, and the runtime constraint in one place), see [Ticket Repositories](ticket-repositories/ticket-repositories.md).

## Module Location And Ownership

The source is maintained in the OpenFrame OSS Library and assembled into the tenant service through the pinned Maven dependency `com.openframe.oss:openframe-data-mongo-sync:7.0.11`.

- [CustomTicketRepository source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepository.java)
- [CustomTicketRepositoryImpl source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepositoryImpl.java)

The repository operates on the `Ticket` document model supplied by the library's Mongo common data module. Its persistence operations use a `TenantAwareMongoTemplate` through `TenantAwareRepositorySupport`, so tenant criteria are applied consistently to tenant-level aggregation and count operations.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Ticket application services"] --> Contract["CustomTicketRepository"]
    Contract --> Impl["CustomTicketRepositoryImpl"]
    Impl --> Support["TenantAwareRepositorySupport"]
    Support --> Mongo["TenantAwareMongoTemplate"]
    Mongo --> Tickets["Ticket documents"]
    Impl -.-> Publisher["Optional OutboxPublisher"]
    Publisher -.-> Projection["Ticket aggregate and projections"]
```

`CustomTicketRepositoryImpl` is deliberately more than a CRUD adapter. It centralizes query semantics, pagination rules, tenant restrictions, status transitions, denormalized-name maintenance, activity stamping, and ticket-level statistics. This keeps callers from reimplementing Mongo criteria and cursor behavior differently across APIs and services.

## Core Components

### CustomTicketRepository

`CustomTicketRepository` defines the ticket-specific persistence contract. Its methods fall into five groups:

1. **Query construction and pagination**
   - Builds a `Query` from `TicketQueryFilter`, free-text search, an optional ticket-ID restriction, and an optional `ClientOwnerScope`.
   - Reads pages with a cursor and supports forward or backward traversal.
   - Creates a `KeysetCursor` for the selected sort field and direction.
   - Validates sortable fields and exposes `_id` as the default sort field.

2. **Counts and statistics**
   - Counts an arbitrary query.
   - Counts tickets by `TicketStatusKind` and status ID.
   - Returns the tenant's total ticket count.
   - Calculates average resolution time in milliseconds for resolved tickets.

3. **Status and lifecycle writes**
   - Reassigns all tickets from one status to another.
   - Moves one ticket conditionally from an expected source status.
   - Retrieves a reduced set of ticket fields for audit-related processing.

4. **Denormalized field maintenance**
   - Updates titles.
   - Refreshes copied assignee, resolver, organization, and device-hostname fields when their source identifiers match.
   - Updates the pending-approval flag.

5. **Activity writes**
   - Stamps `lastActivityAt`.
   - Stamps activity and sets or clears `awaitingClientSince` in the same write.

### CustomTicketRepositoryImpl

`CustomTicketRepositoryImpl` implements the contract with Spring Data MongoDB primitives. It extends `TenantAwareRepositorySupport` and receives three collaborators through its constructor:

- `TenantAwareMongoTemplate` for MongoDB access.
- An optional `OutboxPublisher` for publishing changed-ticket events.
- An optional `TicketAggregateSpec` describing the ticket aggregate used by the publisher.

The class is annotated with `@ConditionalOnProperty(name = "openframe.tenant-isolation.enabled", havingValue = "true")`. It is therefore created only in a tenant-isolated runtime configuration.

## Query Construction

The repository composes a Mongo query from independent criteria. Empty filter collections are ignored, while populated collections become `$in` constraints. Supported filter dimensions include:

- Ticket numbers.
- Status IDs and status kinds.
- Organization IDs.
- Assignee IDs.
- Device IDs.
- Creation sources.
- Activity state.
- Escalation state.
- Pending-approval state.
- Creation-time range.

A caller can also restrict results to specific ticket IDs. The implementation applies the owner scope, creation-time range, and free-text search after the structured filters.

### Client Owner Scope

A non-null `ClientOwnerScope` limits results to tickets owned by the scope's machine ID. If the scope contains an organization ID, tickets are accepted when their organization snapshot matches that ID or is null. The null case preserves visibility for tickets written before the organization snapshot was backfilled.

The scope also establishes a lower bound for `createdAt` using the organization's assignment time. When both the requested lower bound and assignment cutoff exist, the later instant wins. This prevents an agent from reading tickets created before the device became associated with the organization.

```mermaid
flowchart TD
    Start["Build ticket query"] --> Filters["Apply structured filters"]
    Filters --> Restriction["Apply ticket ID restriction"]
    Restriction --> Owner["Apply machine and organization owner scope"]
    Owner --> Created["Apply created-at range and assignment cutoff"]
    Created --> Search["Apply text or ticket-number search"]
    Search --> Query["Return Mongo Query"]
```

### Free-Text Search

Search input is trimmed and matched case-insensitively against these fields:

- `title`
- `deviceHostname`
- `organizationName`
- `assignedName`

The search text is quoted as a regular-expression literal, preventing user input from becoming an unintended regular expression. If the trimmed input contains only digits and fits in an integer, it is also compared to `ticketNumber`.

### Activity Filters

Activity criteria can select stale tickets, active tickets, or tickets awaiting an external response. Stale and active checks support status-specific cutoffs and a fallback cutoff. When `lastActivityAt` is missing, `createdAt` is used for the comparison, preserving meaningful behavior for older documents.

The awaiting-external condition is represented by a non-null `awaitingClientSince` value. Boolean flags such as escalation and pending approval treat a missing field as false when the requested value is false. This accommodates documents created before those fields existed.

## Cursor-Based Pagination

`findTicketsWithCursor` uses keyset pagination rather than offset pagination. The selected sort field is paired with `_id` as a deterministic tie-breaker. This avoids duplicate or skipped rows when multiple tickets share the same sort value.

Supported sortable fields are:

- `_id`
- `ticketNumber`
- `statusKind`
- `organizationName`
- `assignedName`
- `deviceHostname`
- `createdAt`
- `updatedAt`
- `resolvedAt`
- `lastActivityAt`
- `order`

The default sort field is `_id`. Sort direction is ascending unless the caller supplies `DESC`. Forward and backward navigation change the comparison direction used for the cursor anchor.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Repo as Ticket Repository
    participant Mongo as MongoDB
    Caller->>Repo: Request page with cursor and sort
    Repo->>Repo: Validate cursor sort and direction
    Repo->>Repo: Build value plus _id keyset bound
    Repo->>Mongo: Query with bound, sort, and limit
    Mongo-->>Repo: Ticket page
    Repo-->>Caller: Tickets and next keyset cursor
```

The implementation handles several cursor edge cases:

- A missing cursor starts from the beginning of the requested ordering.
- A `KeysetCursor` must match the requested field and direction.
- A row-ID cursor is resolved to a ticket when the sort field is not `_id`.
- Missing or malformed Mongo object IDs produce `InvalidCursorException`.
- Null sort values are treated as a distinct group and ordered consistently with the selected direction.
- If the anchor row is gone, a `createdAt` cursor can fall back to the row ID; unsupported recovery cases remain invalid.

To avoid conflicting top-level Mongo keys, the cursor bound is merged into an explicit `$and` structure instead of being appended through `Query.addCriteria`. This matters when the base query already contains an `_id` condition or a search `$or` condition.

## Statistics And Aggregation

All tenant-wide statistics use `tenantCriteria()` before aggregation or counting:

- `countTicketsByStatusKind` groups by `statusKind` and maps recognized values to `TicketStatusKind`.
- Unknown status-kind values are logged and skipped rather than failing the entire aggregation.
- `countTicketsByStatusId` groups by `statusId`.
- `getTotalCount` counts all tickets visible to the current tenant.
- `getAverageResolutionTimeMs` considers only documents with both `createdAt` and `resolvedAt`, computes the elapsed duration, and returns an empty `Optional` when no qualifying ticket exists.

The average is returned as a whole number of milliseconds. This makes the repository suitable for dashboard statistics without requiring callers to understand Mongo aggregation details.

## Status Operations

### Bulk Reassignment

`reassignTicketsToStatus` updates every ticket whose `statusId` matches the source status. It sets:

- `statusId` to the destination status.
- `statusKind` to the destination kind.
- `updatedAt` to the current instant.

The method returns the number of modified documents and logs the destination status and kind.

### Conditional Single-Ticket Move

`moveFromStatus` matches both the ticket ID and the expected source status. It returns the modified ticket projection only when the expected state still holds. This supports optimistic lifecycle transitions: a concurrent status change causes the operation to return an empty `Optional` rather than overwriting the newer state.

### Audit-Focused Read

`findAuditFieldsByStatusId` reads from the primary and projects only title, ticket number, organization ID, device ID, status ID, and status kind. The reduced projection limits the data needed for status-related audit processing and avoids reading a complete ticket document.

## Targeted Updates And Concurrency

The implementation uses targeted Mongo updates where a full document save would be unsafe or semantically misleading.

### Title Updates And Outbox Publishing

`updateTitle` changes the title and `updatedAt` with `findAndModify`, returning the new document internally. If both optional publishing collaborators are available, the write is passed to `OutboxPublisher.publishChanged` with `TicketAggregateSpec`. This allows the title change to reach ticket projections in the same publishing path as a normal aggregate save.

If an optimistic-locking conflict occurs during publication, the implementation retries. The title operation is a plain `$set`, so repeating it is safe after a concurrent ticket save has committed. If the publisher or aggregate specification is unavailable, the repository performs the direct write without publishing.

```mermaid
flowchart TD
    Title["Update ticket title"] --> PublisherCheck{{"Outbox collaborators available?"}}
    PublisherCheck -->|"No"| Direct["Write title and updatedAt"]
    PublisherCheck -->|"Yes"| Publish["Publish changed aggregate around write"]
    Publish --> Conflict{{"Optimistic-lock conflict?"}}
    Conflict -->|"No"| Done["Complete"]
    Conflict -->|"Yes"| Retry["Retry safe title set"]
    Retry --> Done
    Direct --> Done
```

### Copied Relationship Fields

The repository maintains denormalized names for efficient ticket reads:

- Assignee ID to assignee name.
- Resolver ID to resolver name.
- Organization ID to organization name.
- Device ID to device hostname.

Each update targets only documents whose source identifier matches and whose copied value differs. Passing `Ticket.class` to the template preserves Spring's version-aware behavior, so a stale full-ticket save cannot silently overwrite a renamed ticket.

### Activity And Awaiting State

`updateLastActivityAt` changes only `lastActivityAt`. `updateActivityAndAwaiting` changes activity and either sets or unsets `awaitingClientSince` in one operation. Both methods return the newly stamped ticket.

These methods intentionally do not perform a full save. The update includes `$inc` by zero on `version`, preventing Spring from adding a version increment. As a result, chat or activity messages do not conflict with an unrelated user edit, and `updatedAt` is not accidentally changed to represent a status transition.

### Pending Approval

`updatePendingApproval` changes only `hasPendingApproval` and also increments `version` by zero. The flag is derived during saves, so changing it directly must not create a false optimistic-lock conflict with a concurrent ticket edit.

## Data Flow Summary

```mermaid
flowchart LR
    Input["Ticket filters or lifecycle request"] --> Criteria["Mongo Criteria builder"]
    Criteria --> Tenant["Tenant and owner restrictions"]
    Tenant --> Read["Cursor read or aggregation"]
    Read --> Result["Ticket page, count, or statistic"]
    Input --> Write["Targeted ticket update"]
    Write --> Version["Preserve version semantics"]
    Version --> Event{{"Aggregate publication configured?"}}
    Event -->|"Yes"| Outbox["Outbox change publication"]
    Event -->|"No"| Stored["Mongo document stored"]
    Outbox --> Stored
```

## Configuration And Runtime Preconditions

The following runtime conditions are material to this module:

- `openframe.tenant-isolation.enabled=true` is required for `CustomTicketRepositoryImpl` to be instantiated.
- A tenant-aware Mongo template must be available because tenant criteria are used by aggregate and count operations.
- `OutboxPublisher` and `TicketAggregateSpec` are optional. Their absence disables aggregate publication for title changes but does not disable direct persistence.
- Ticket documents must use the field names expected by the implementation, including status, ownership, activity, denormalized-name, and timestamp fields.

The module does not define deployment routes or service endpoints. Higher-level API and lifecycle services call this persistence contract and are responsible for authorization, request validation, and translating repository results into external responses.

## Operational Considerations

- Prefer the repository's keyset cursor methods for large ticket lists; offset pagination is not part of this contract.
- Keep the requested sort field within the allowlist returned by `isSortableField`.
- Treat an empty `Optional` from `moveFromStatus` or activity stamping as a not-found or state-changed result, not as a successful update.
- Preserve the owner-scope cutoff behavior when adding new ticket visibility filters.
- Use targeted update methods for activity and derived flags instead of loading and saving a complete ticket.
- Monitor warnings for unknown persisted `statusKind` values because those records are excluded from status-kind statistics.
- Be aware that tenant-wide counts and aggregations rely on the current tenant context supplied by the tenant-aware repository infrastructure.

## Design Summary

Ticket Repositories centralizes the consistency rules for ticket persistence in a multi-tenant MongoDB system. Its main guarantees are:

1. Ticket reads and statistics are tenant-aware.
2. Agent visibility can be restricted by machine, organization, and assignment time.
3. Search and activity filtering are composed with structured filters without exposing raw regular-expression behavior.
4. Cursor pagination remains deterministic through a sort-field and `_id` tie-breaker.
5. Lifecycle transitions can be conditional and concurrency-safe.
6. Derived fields and activity metadata can be updated without rewriting full documents.
7. Title changes can participate in aggregate publication when the outbox infrastructure is configured.

Together, these behaviors make the repository a domain-aware persistence component rather than a generic MongoDB data-access object.
