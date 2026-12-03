# User Publishing Repositories

## Purpose

The User Publishing Repositories module publishes user changes as tenant-scoped events and keeps denormalized user names on ticket records synchronized. It is implemented by the OpenFrame OSS Library `openframe-data-mongo-sync` artifact and consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module has two responsibilities:

- Define the `users` aggregate event and its publication metadata.
- Project user-name changes onto ticket copies and reconcile those copies with current user records.

The implementation belongs to the OpenFrame OSS Library. The verified source files are [TicketUserView.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/TicketUserView.java), [UserAggregateSpec.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserAggregateSpec.java), [UserEvent.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserEvent.java), [UserFullNames.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserFullNames.java), and [UserOnTicketsProjection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserOnTicketsProjection.java).

## Architecture Overview

`UserAggregateSpec` converts a persisted `User` into a `UserEvent`. The aggregate type is `users`, and the aggregate registers `UserOnTicketsProjection` as its projection. The projection updates the `assignedName` and `resolvedByName` copies stored on tickets while preserving tenant isolation.

```mermaid
flowchart LR
    Source["User record"] --> Aggregate["UserAggregateSpec"]
    Aggregate --> Event["UserEvent"]
    Event --> Projection["UserOnTicketsProjection"]
    Projection --> TicketRepo["TicketProjectionRepository"]
    TicketRepo --> Tickets["Ticket name copies"]
    Projection --> UserRepo["UserRepository"]
    UserRepo --> Reconcile["ReconciliationResult"]
```

## Core Components

### User Aggregate Specification

`UserAggregateSpec` is a Spring component implementing `AggregateSpec<User, UserEvent>`. It:

- Publishes users under the fixed type `users`.
- Maps the user identifier, first name, and last name into `UserEvent`.
- Registers `UserOnTicketsProjection` as the projection for the aggregate.
- Applies to `AuthUser` records as well because `AuthUser` extends `User`.

### User Event

`UserEvent` is the published contract and implements `PublishedEvent`. Its payload fields are `userId`, `firstName`, and `lastName`. The `fullName()` helper is intentionally not a JavaBean getter, so it is used for projection logic but is not included as a payload property.

Name construction is deterministic:

1. Ignore null or blank name parts.
2. Trim each remaining part.
3. Join the remaining parts with one space.

Consequently, missing first or last names are supported without producing extra whitespace.

### User On Tickets Projection

`UserOnTicketsProjection` is a `Projection<UserEvent, TicketUserView>` named `user-on-tickets`. It projects a user event onto `Ticket` records through `TicketProjectionRepository`.

For a non-empty full name, it supports three publication operations:

- `apply` updates matching ticket name copies immediately.
- `countChanges` counts records whose copied name differs, bounded by a caller-provided limit.
- `applyBatch` updates records incrementally using a last-record identifier and batch size.

The projection updates both ticket relationships represented by the view: the assignee and the resolver. A user with no name is deliberately ignored because an existing copied value may be an email or another display value that should be retained.

### Ticket User View

`TicketUserView` is the compact projection view used by reconciliation. It contains:

- Ticket identity: `id`.
- Tenant identity: `tenantId`.
- Assignee relationship and copied name: `assignedTo`, `assignedName`.
- Resolver relationship and copied name: `resolvedById`, `resolvedByName`.

The view reads only the ticket fields needed to compare copied names with their source users.

### User Full Names

`UserFullNames` builds a lookup from `TenantScopedId` to normalized full name for a batch of users. Including the tenant in the key prevents a user identifier from being resolved across tenant boundaries.

## Publication and Projection Flow

```mermaid
sequenceDiagram
    participant Store as User store
    participant Spec as Aggregate specification
    participant Bus as Publication pipeline
    participant Projection as Ticket projection
    participant Tickets as Ticket repository

    Store->>Spec: Read changed user
    Spec->>Bus: Publish UserEvent for users
    Bus->>Projection: Deliver tenant-scoped event
    Projection->>Projection: Build normalized full name
    Projection->>Tickets: Update assigned and resolved name copies
    Tickets-->>Projection: Return updated count or next cursor
```

## Reconciliation Behavior

Reconciliation receives a list of `TicketUserView` records and follows this process:

1. Ignore tickets with neither an assignee nor a resolver.
2. Collect tenant identifiers and referenced user identifiers.
3. Load users through `UserRepository.findByTenantIdInAndIdIn`.
4. Build normalized names with `UserFullNames.buildByTenantAndId`.
5. Check the assignee copy first.
6. If the assignee matches, check the resolver copy.
7. Return a `Mismatch` when a source user exists and its normalized name differs from the copied name.

A missing source user does not produce a mismatch. This preserves copied values when the source user has been deleted. An empty source name also produces no mismatch because the projection intentionally leaves existing ticket copies unchanged in that case.

```mermaid
flowchart TD
    Start["Ticket projection view"] --> HasRelation{"Has assignee or resolver?"}
    HasRelation -->|"No"| Match["All match"]
    HasRelation -->|"Yes"| Load["Load users by tenant and identifier"]
    Load --> SourceExists{"Source user exists?"}
    SourceExists -->|"No"| Match
    SourceExists -->|"Yes"| NameAvailable{"Source name is non-empty?"}
    NameAvailable -->|"No"| Match
    NameAvailable -->|"Yes"| Compare["Compare copied and source names"]
    Compare --> Equal{"Names equal?"}
    Equal -->|"Yes"| Match
    Equal -->|"No"| Mismatch["Return mismatch"]
```

## Data and Tenant Boundaries

Every event is evaluated with its `tenantId`. Ticket updates pass that tenant identifier to the repository, and reconciliation uses `TenantScopedId` for source-name lookup. This prevents a user identifier from one tenant from being matched to a ticket in another tenant.

The public event contains only the user identity and name fields. Ticket-specific copied fields remain in `TicketUserView` and are not part of the user event payload.

## Operational Considerations

- Empty names are not destructive: existing ticket copies are retained.
- Projection updates can run in batches, allowing large ticket populations to be processed incrementally.
- Reconciliation reports only actionable drift where the source user still exists and has a non-empty name.
- Assignee mismatches take precedence over resolver mismatches when both copies are inconsistent, so reconciliation returns at most one mismatch for each ticket view.
- The event fields are described in the source as a proposal pending stabilization of the publication contract; consumers should treat additions or contract changes as compatibility-sensitive.

## Dependency Context

OpenFrame OSS Tenant consumes the OpenFrame OSS Library publishing and Mongo synchronization artifacts at version `7.0.11`. The User Publishing Repositories module relies on the library's publishing abstractions, user and ticket documents, repository interfaces, and tenant-scoped identifiers. This module does not define a separate application endpoint; it participates in the persistence publication pipeline at runtime.
