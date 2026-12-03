# User Publishing Repositories

## Purpose

The User Publishing Repositories module publishes user changes as tenant-scoped events and keeps denormalized user names on ticket records synchronized. It is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, pinned by OpenFrame OSS Tenant at version `7.0.11`.

The module is a persistence and publishing integration layer rather than a standalone HTTP endpoint. It connects user documents, the publishing event model, and ticket projections:

- `UserAggregateSpec` defines the published aggregate type and converts a `User` into a `UserEvent`.
- `UserEvent` is the public event payload and provides the canonical full-name formatting function.
- `UserOnTicketsProjection` applies user events to ticket copies and reconciles those copies against current users.
- `TicketUserView` is the minimal ticket projection view required for reconciliation.
- `UserFullNames` builds tenant-aware lookup data used during reconciliation.

## Ownership and Artifact Boundary

These classes are implemented in the OpenFrame OSS Library and consumed at runtime by this repository. They are not defined in the tenant repository itself. The implementation source is available in the library at the following verified locations:

- [TicketUserView](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/TicketUserView.java)
- [UserAggregateSpec](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserAggregateSpec.java)
- [UserEvent](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserEvent.java)
- [UserFullNames](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserFullNames.java)
- [UserOnTicketsProjection](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserOnTicketsProjection.java)

## Architecture Overview

The aggregate specification is the entry point for publishing. It emits a `UserEvent` with the user identifier and name fields, then registers `UserOnTicketsProjection` as the projection for that event. The projection uses ticket repository operations for incremental updates and user repository queries for reconciliation.

```mermaid
flowchart LR
    UserDoc["User document"] --> Aggregate["UserAggregateSpec"]
    Aggregate --> Event["UserEvent"]
    Event --> Projection["UserOnTicketsProjection"]
    Projection --> TicketRepo["TicketProjectionRepository"]
    TicketRepo --> TicketCopy["Ticket user-name copies"]
    Projection --> UserRepo["UserRepository"]
    UserRepo --> Names["UserFullNames"]
    Names --> Reconcile["ReconciliationResult"]
    TicketView["TicketUserView"] --> Reconcile
```

## Publishing Contract

### Aggregate Type

`UserAggregateSpec` implements `AggregateSpec<User, UserEvent>` and registers the aggregate under the stable type name `users`. Because authentication users extend the base `User` model, the same specification can also publish users handled through the authentication-user repository.

For each source user, `toEvent` copies:

- `id` to `userId`
- `firstName` to `firstName`
- `lastName` to `lastName`

The specification also returns the `UserOnTicketsProjection` instance from `projections()`, making ticket-name synchronization part of the user event's projection lifecycle.

### Event Payload

`UserEvent` implements `PublishedEvent`. Its serialized data fields are:

| Field | Meaning |
| --- | --- |
| `userId` | Identifier of the source user. |
| `firstName` | User's first name, when present. |
| `lastName` | User's last name, when present. |

The `fullName()` method is deliberately not a JavaBean getter, so it is a derived helper rather than an additional serialized payload property. `fullName(firstName, lastName)` removes null or blank parts, trims the remaining parts, and joins them with one space. This produces predictable values for partial names such as a missing first name or last name.

## Ticket Projection Behavior

`UserOnTicketsProjection` is named `user-on-tickets` and projects `UserEvent` records onto `Ticket` records. It maintains the `assignedName` and `resolvedByName` copies associated with the user identifiers stored on tickets.

### Event Application

When a user event is applied, the projection:

1. Reads the event tenant and user identifier.
2. Computes the canonical full name.
3. Does nothing when the user has no usable name. This preserves an existing ticket copy, which may contain a display value such as an email address.
4. Calls `TicketProjectionRepository.updateUserNames` to update matching ticket copies for the tenant and user.

The tenant identifier is always passed to the repository operation, preventing a user identifier from updating ticket records belonging to another tenant.

### Change Counting and Batching

The projection supports bounded reconciliation or migration work through two methods:

- `countChanges(record, limit)` counts ticket copies whose stored name differs from the event's full name, up to the supplied limit.
- `applyBatch(record, lastId, batchSize)` updates a bounded batch after the supplied cursor and returns the next cursor value.

Both methods return no work for an event whose full name is empty. This matches the event-application rule and avoids overwriting a meaningful copied display value with an empty string.

```mermaid
flowchart TD
    Start["User event received"] --> Name["Compute full name"]
    Name --> HasName{"Name is usable?"}
    HasName -->|"No"| Keep["Keep existing ticket copies"]
    HasName -->|"Yes"| Count["Count changed ticket copies"]
    Count --> Batch["Update ticket names in bounded batches"]
    Batch --> Complete["Projection complete"]
    Keep --> Complete
```

## Reconciliation Model

The projection's `reconcile` method checks whether denormalized ticket names still match their source users.

### Input View

`TicketUserView` contains only the fields needed by reconciliation:

| Field | Purpose |
| --- | --- |
| `id` | Ticket identifier used in mismatch reporting. |
| `tenantId` | Tenant scope for both ticket and user lookup. |
| `assignedTo` | User identifier for the assignee copy. |
| `assignedName` | Name copied for the assignee. |
| `resolvedById` | User identifier for the resolver copy. |
| `resolvedByName` | Name copied for the resolver. |

The class is a Spring Data Mongo view with `id` as its identifier. Its comment documents an important contract: the view fields correspond to the ticket properties reconciled by the projection.

### Reconciliation Steps

1. Ignore tickets with neither an assignee nor a resolver.
2. Collect the distinct tenant identifiers and user identifiers referenced by the remaining ticket views.
3. Load users in one repository call with `findByTenantIdInAndIdIn`.
4. Build a map keyed by `TenantScopedId`, combining tenant ID and user ID.
5. Check the assignee copy first, then the resolver copy.
6. Return a mismatch only when the source user exists, has a non-empty full name, and the copied name differs.

A missing source user is treated as a non-mismatch. This preserves copies when a source user has been deleted. If both ticket copies are valid, reconciliation returns an all-match result.

```mermaid
sequenceDiagram
    participant Publisher as "User publisher"
    participant Projection as "UserOnTicketsProjection"
    participant Tickets as "TicketProjectionRepository"
    participant Users as "UserRepository"
    participant Result as "ReconciliationResult"

    Publisher->>Projection: UserEvent with tenant and user name
    Projection->>Tickets: Update matching ticket name copies
    Projection->>Tickets: Load TicketUserView records for reconciliation
    Projection->>Users: Find users by tenant IDs and user IDs
    Users-->>Projection: User records
    Projection->>Projection: Build tenant-scoped full-name map
    Projection->>Result: Return mismatches or all-match result
```

## Tenant Isolation and Data Consistency

Tenant isolation is enforced in two complementary ways:

- Incremental updates pass the event's `tenantId` and `userId` together to ticket repository methods.
- Reconciliation uses `TenantScopedId(tenantId, userId)` rather than a user ID alone.

This is essential because user identifiers may only be unique within a tenant. It also ensures that a same-valued identifier in two tenants cannot cause a cross-tenant name comparison or update.

The projection intentionally supports stale copied values in specific cases. A blank source name does not erase a copy, and a deleted source user does not produce a mismatch. These rules preserve useful historical or display data while still detecting differences when a current, non-empty source name is available.

## Component Responsibilities

### `UserAggregateSpec`

Spring-managed aggregate specification that declares the `users` type, maps users to events, and registers the ticket projection.

### `UserEvent`

Published event model containing the user identifier and source name fields. It centralizes full-name normalization for both event handling and reconciliation.

### `UserOnTicketsProjection`

Projection implementation that updates ticket name copies, supports bounded change processing, identifies the projected classes, and computes reconciliation mismatches.

### `TicketUserView`

Minimal persisted view of ticket fields needed to compare assignee and resolver names with current users.

### `UserFullNames`

Stateless utility that converts a batch of users into a tenant-aware map of canonical full names.

## Runtime Dependencies

The module depends on the following collaborating abstractions from the OpenFrame data and publishing layers:

- `User` and `Ticket` domain documents provide source and projected types.
- `UserRepository` loads source users during reconciliation.
- `TicketProjectionRepository` performs ticket copy updates and supplies projection views.
- `AggregateSpec`, `Projection`, and `PublishedEvent` define publishing contracts.
- `PublishedRecord`, `TenantScopedId`, and `ReconciliationResult` carry tenant-scoped event and reconciliation data.

In OpenFrame OSS Tenant, the library dependency is consumed through the Maven artifact `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. The module participates in the tenant service's Mongo-backed data flow; its event transport and application lifecycle are provided by the surrounding publishing and data infrastructure.

## Operational Considerations

- **Name changes:** A non-empty name update propagates to both ticket name-copy fields where the user is referenced.
- **Partial names:** Full-name formatting remains stable when either name component is missing or padded with whitespace.
- **Empty names:** Empty full names do not overwrite existing ticket copies.
- **Deleted users:** Missing users do not generate mismatches, preserving historical copies.
- **Large datasets:** Counting and cursor-based batch application allow bounded processing instead of requiring one unbounded update.
- **Reconciliation scope:** Only tickets with an assignee or resolver are queried for user comparison.
- **Tenant safety:** All update and lookup paths retain tenant context.

## Summary

The User Publishing Repositories module is the user-to-ticket consistency bridge in the Mongo synchronization layer. It defines the `users` published aggregate, standardizes user name representation, updates denormalized ticket fields, and detects drift without destroying useful values for unnamed or deleted users. Its implementation comes from the OpenFrame OSS Library and is used by OpenFrame OSS Tenant through the pinned `openframe-data-mongo-sync` dependency.
