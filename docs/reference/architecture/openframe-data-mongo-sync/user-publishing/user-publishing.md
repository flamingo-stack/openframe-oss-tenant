# User Publishing

## Purpose

The User Publishing module is the user-to-ticket projection boundary in the OpenFrame data layer. It is implemented in the `com.openframe.oss:openframe-data-mongo-sync` library and is consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module has two responsibilities:

- Publish a compact user event under the `users` aggregate type when a user changes.
- Keep denormalized user names on ticket records synchronized, while preserving existing ticket copies when a user has no usable name or has been deleted.

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`.

## Architecture Overview

`UserAggregateSpec` adapts a `User` document into a `UserEvent`. The publishing framework then invokes the registered `UserOnTicketsProjection`, which updates the ticket-side copies of the user's display name. The same projection also supports bounded batch processing and reconciliation.

```mermaid
flowchart LR
    UserDoc["User document"] --> Aggregate["UserAggregateSpec"]
    Aggregate --> Event["UserEvent"]
    Event --> Projection["UserOnTicketsProjection"]
    Projection --> TicketRepo["TicketProjectionRepository"]
    TicketRepo --> Ticket["Ticket name copies"]
    Projection --> Reconcile["Reconciliation"]
    Reconcile --> UserRepo["UserRepository"]
    UserRepo --> Reconcile
```

### Module Components

| Component | Responsibility |
| --- | --- |
| `UserAggregateSpec` | Registers the `users` aggregate type, maps user fields to `UserEvent`, and declares the ticket projection. |
| `UserEvent` | Defines the published payload and provides normalized full-name construction. |
| `UserOnTicketsProjection` | Applies user events to ticket name copies, counts pending changes, performs batches, and reconciles drift. |
| `TicketUserView` | Restricts reconciliation input to the ticket fields needed to compare assigned and resolving users. |
| `UserFullNames` | Builds tenant-aware user-name lookup keys for reconciliation. |

## Event Contract

The aggregate type is `users`. `UserAggregateSpec` publishes these event fields:

| Field | Meaning |
| --- | --- |
| `userId` | The source user's identifier. |
| `firstName` | The user's first name, when present. |
| `lastName` | The user's last name, when present. |

`UserEvent` implements the publishing framework's `PublishedEvent` contract. Its `fullName()` helper is intentionally not a JavaBean getter, so it is a derived value used by projection logic and is not included as a serialized payload property.

The static `fullName(firstName, lastName)` function normalizes names as follows:

1. Ignore `null` and blank parts.
2. Trim each remaining part.
3. Join the remaining parts with one space.
4. Return an empty string when neither part contains usable text.

Examples:

| First name | Last name | Derived full name |
| --- | --- | --- |
| `Ada` | `Lovelace` | `Ada Lovelace` |
| ` Ada ` | `null` | `Ada` |
| `null` | `Lovelace` | `Lovelace` |
| blank | blank | empty string |

The event implementation is documented in [`UserEvent.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserEvent.java).

## Aggregate Registration and Projection Wiring

`UserAggregateSpec` is a Spring component implementing `AggregateSpec<User, UserEvent>`. It exposes the constant aggregate type `users`, maps the source user's identifier and names, and returns a singleton projection list containing `UserOnTicketsProjection`.

The specification is also applicable when an authentication user extends the regular `User` document. This allows the same publishing contract to cover both ordinary users and authentication-backed users without a second event shape.

The wiring is defined in [`UserAggregateSpec.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserAggregateSpec.java).

## Ticket Projection

### Stored Ticket View

`TicketUserView` is a small reconciliation view containing only the ticket fields relevant to user-name copies:

- `id` and `tenantId` identify the ticket and tenant.
- `assignedTo` and `assignedName` describe the assigned user and copied name.
- `resolvedById` and `resolvedByName` describe the resolving user and copied name.

The view deliberately does not model the complete `Ticket` document. This keeps reconciliation focused on the fields maintained by the projection and avoids loading unrelated ticket data.

See [`TicketUserView.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/TicketUserView.java).

### Applying an Event

When `UserOnTicketsProjection.apply` receives a published event, it extracts the tenant, user identifier, and derived full name.

- If the full name is empty, the projection does nothing. Existing copies can contain a useful fallback such as an email address, so an unnamed source must not erase them.
- Otherwise, it asks `TicketProjectionRepository` to update matching ticket copies for the tenant and user identifier.
- Both assigned-user and resolved-user name copies are eligible for update through the repository operation.

The projection logs whether it skipped an unnamed user or how many ticket copies were updated. The implementation is in [`UserOnTicketsProjection.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserOnTicketsProjection.java).

### Bounded Processing

The projection exposes the publishing framework's bounded-work methods:

- `countChanges(record, limit)` counts ticket copies whose stored name differs from the event's full name.
- `applyBatch(record, lastId, batchSize)` updates a bounded batch and returns the continuation identifier.
- Both methods return no work for an event whose derived full name is empty.

This design supports large tenants without requiring one transaction or one database operation to process every affected ticket.

## Reconciliation

Reconciliation detects drift between the source user name and denormalized ticket copies.

```mermaid
flowchart TD
    Start["Published user record"] --> Name["Build normalized full name"]
    Name --> HasName{"Has usable name?"}
    HasName -->|"No"| Keep["Keep existing ticket copies"]
    HasName -->|"Yes"| Count["Count differing ticket copies"]
    Count --> Batch["Apply bounded updates"]
    Batch --> Done["Projection current"]
    TicketView["TicketUserView batch"] --> Sources["Load users by tenant and id"]
    Sources --> Lookup["Build TenantScopedId name map"]
    Lookup --> Compare["Compare assigned and resolved copies"]
    Compare --> Mismatch["Return reconciliation mismatches"]
```

The reconciliation algorithm is tenant-aware and proceeds as follows:

1. Ignore tickets that have neither an assigned user nor a resolving user.
2. Collect the tenant identifiers and referenced user identifiers from the remaining views.
3. Load users in bulk with `UserRepository.findByTenantIdInAndIdIn`.
4. Convert the loaded users to a map keyed by `TenantScopedId(tenantId, userId)`.
5. Check the assigned-user copy first.
6. If the assigned copy matches, check the resolved-user copy.
7. Return a `Mismatch` only when the source user exists, has a non-empty normalized name, and the copied ticket name differs.

A deleted source user does not produce a mismatch. This is intentional: ticket copies are retained when their source disappears, and reconciliation must not erase or classify those historical values as repairable source drift.

### Assignment Precedence

When both ticket references are present, the assigned-user comparison has precedence. The projection returns the first mismatch it finds for the ticket rather than returning two mismatches for the same ticket. If the assigned copy matches, the resolved-by copy is evaluated.

### Tenant Isolation

User identifiers are only meaningful within a tenant. `UserFullNames` therefore uses `TenantScopedId` rather than a plain user identifier as its lookup key. This prevents a user with the same identifier in another tenant from being used to validate or repair a ticket copy.

See [`UserFullNames.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserFullNames.java).

## Data Flow and Lifecycle

```mermaid
sequenceDiagram
    participant Source as User repository
    participant Spec as User aggregate specification
    participant Bus as Publishing framework
    participant Projection as User ticket projection
    participant Tickets as Ticket projection repository

    Source->>Spec: User changes
    Spec->>Spec: Map User to UserEvent
    Spec->>Bus: Publish aggregate type users
    Bus->>Projection: Apply UserEvent
    Projection->>Projection: Derive normalized full name
    alt Usable name exists
        Projection->>Tickets: Update assigned and resolved name copies
        Tickets-->>Projection: Updated count
    else Name is empty
        Projection-->>Bus: Preserve existing ticket copies
    end
```

## Operational Behavior and Edge Cases

- **Blank names:** Blank or `null` first and last names produce an empty derived name. The projection skips updates and preserves existing ticket values.
- **Whitespace:** Non-blank names are trimmed before joining, preventing accidental leading, trailing, or repeated separator spaces.
- **Deleted users:** Reconciliation ignores references for which no source user exists. Historical ticket copies remain untouched.
- **Missing assignment or resolver:** A missing `assignedTo` or `resolvedById` reference is skipped.
- **Multiple tenants:** All update and reconciliation operations include the tenant identifier.
- **Large result sets:** Counting and applying changes support limits, batch sizes, and continuation IDs.
- **Projection drift:** Existing copied names are compared against the current source name and reported as mismatches only when a valid source name is available.

## Integration Boundaries

The module depends on the following contracts and persistence services supplied by the OpenFrame OSS Library:

- `AggregateSpec<User, UserEvent>` and `PublishedEvent` define aggregate registration and event publication.
- `Projection<UserEvent, TicketUserView>` defines event application, bounded work, projected classes, and reconciliation.
- `TicketProjectionRepository` performs the MongoDB-side ticket copy updates and queries.
- `UserRepository` loads source users for reconciliation.
- `TenantScopedId`, `PublishedRecord`, and `ReconciliationResult` provide tenant-aware event and reconciliation models.

The tenant repository consumes these library components through the pinned `com.openframe.oss:openframe-data-mongo-sync:7.0.11` dependency. No additional public HTTP route is introduced by this module; it operates as an internal persistence and event-publishing concern.

## Source Files

- [`UserAggregateSpec.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserAggregateSpec.java)
- [`UserEvent.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserEvent.java)
- [`UserFullNames.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserFullNames.java)
- [`UserOnTicketsProjection.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/UserOnTicketsProjection.java)
- [`TicketUserView.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/user/publishing/TicketUserView.java)
