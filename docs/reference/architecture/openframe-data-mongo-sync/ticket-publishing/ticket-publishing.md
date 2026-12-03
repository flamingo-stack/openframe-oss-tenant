# Ticket Publishing

## Purpose

The Ticket Publishing module provides the event and projection model used to propagate ticket title changes into time-entry documents. It is implemented in the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module has two responsibilities:

- Define the public ticket event payload published to the ticket event stream.
- Maintain the denormalized ticket title stored on time entries, both incrementally when an event arrives and through reconciliation when the projection must be checked or repaired.

The module is intentionally narrow. It does not own ticket persistence or time-entry persistence. Instead, it coordinates the ticket and time-entry projection repositories supplied by the surrounding data layer.

## Architecture Overview

Ticket data is treated as the source of truth. A `TicketEvent` carries the ticket identifier and its current title. `TicketOnTimeEntriesProjection` consumes that event and updates the copied title on all matching time entries within the event's tenant. `TimeEntryTicketView` supplies the small read model needed when reconciliation compares copied values with current ticket values.

```mermaid
flowchart LR
    TicketStore["Ticket projection repository"] --> TicketEvent["Ticket event"]
    TicketEvent --> Projection["Ticket-on-time-entries projection"]
    Projection --> TimeEntryStore["Time-entry projection repository"]
    TimeEntryStore --> View["Time-entry ticket view"]
    View --> Reconcile["Reconciliation"]
    TicketStore --> Reconcile
    Reconcile --> Result["Reconciliation result"]
```

The projection is tenant-aware at every update and reconciliation boundary. The tenant identifier comes from the published record during event processing and from the projected view during reconciliation, preventing a ticket identifier that is reused across tenants from updating another tenant's time entries.

## Runtime Flow

### Event Application

When a published ticket record is delivered, the projection performs the following steps:

1. Read the tenant identifier from `PublishedRecord`.
2. Read the ticket identifier and title from `TicketEvent`.
3. Ask `TimeEntryProjectionRepository` to update the copied title for matching time entries.
4. Log the number of affected time entries at debug level.

The update is scoped by tenant and ticket identifier. The event handler does not query each time entry individually, which keeps normal event processing suitable for bulk propagation.

```mermaid
sequenceDiagram
    participant Bus as "Published event stream"
    participant Projection as "Ticket-on-time-entries projection"
    participant Entries as "Time-entry projection repository"

    Bus->>Projection: Published ticket event
    Projection->>Projection: Read tenant, ticket ID, and title
    Projection->>Entries: Update matching ticket titles
    Entries-->>Projection: Number of updated entries
    Projection-->>Bus: Event application complete
```

### Large Projection Changes

The projection exposes bounded-change operations for cases where a ticket affects many time entries:

- `countChanges(record, limit)` counts entries whose copied title needs an update, subject to a caller-provided limit.
- `applyBatch(record, lastId, batchSize)` updates a bounded batch and returns the continuation identifier.

These methods allow an external projection runner to process large changes incrementally rather than requiring one unbounded write.

### Reconciliation

Reconciliation verifies whether the denormalized `ticketTitle` on each `TimeEntryTicketView` matches the current title in the ticket repository.

The algorithm is:

1. Ignore time-entry views without a ticket identifier.
2. Return an all-match result when there are no ticket-linked views.
3. Collect the distinct tenant and ticket identifiers in the batch.
4. Fetch current ticket titles in one repository query.
5. Compare each copied title with its tenant-scoped source title.
6. Emit a mismatch for every differing copy.

A time entry whose source ticket has been deleted is not reported as a mismatch. The copied record is deliberately retained in that case, so reconciliation treats the missing source as an accepted state rather than as evidence of corruption.

```mermaid
flowchart TD
    Start["Projected time-entry batch"] --> Filter["Keep entries with a ticket ID"]
    Filter --> Empty{"Entries remain?"}
    Empty -->|"No"| Match["Return all-match result"]
    Empty -->|"Yes"| Keys["Collect tenant and ticket keys"]
    Keys --> Fetch["Fetch current ticket titles in one query"]
    Fetch --> Compare["Compare source and copied titles"]
    Compare --> SourceMissing{"Source ticket exists?"}
    SourceMissing -->|"No"| Ignore["Ignore retained copy"]
    SourceMissing -->|"Yes"| Same{"Titles match?"}
    Same -->|"Yes"| Ignore
    Same -->|"No"| Mismatch["Record reconciliation mismatch"]
    Ignore --> Finish["Return reconciliation result"]
    Mismatch --> Finish
```

## Components

### Ticket Event

[`TicketEvent`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TicketEvent.java) is the published ticket payload. It implements `PublishedEvent` and contains:

- `ticketId`: the ticket identifier used to locate dependent time entries.
- `title`: the current ticket title copied into dependent time entries.

Lombok supplies the builder, constructors, accessors, mutators, equality, and string representation. The source describes the payload as a provisional public event contract, so consumers should avoid assuming fields beyond the currently defined identifier and title.

### Ticket-on-time-entries Projection

[`TicketOnTimeEntriesProjection`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TicketOnTimeEntriesProjection.java) is a Spring component implementing `Projection<TicketEvent, TimeEntryTicketView>`.

Its projection name is `ticket-on-time-entries`. The component depends on:

- `TimeEntryProjectionRepository` for title updates, change counts, and batched updates.
- `TicketProjectionRepository` for current source titles during reconciliation.

The projection declares `TimeEntry` as its projected source class and `TimeEntryTicketView` as its compact projected view class. It uses `TenantScopedId` when indexing source titles, ensuring that comparisons are tenant-specific even when ticket identifiers are equal in different tenants.

### Time Entry Ticket View

[`TimeEntryTicketView`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TimeEntryTicketView.java) is the reconciliation read model. It contains only the fields required by the projection runner:

- `id`: the time-entry identifier and document identifier.
- `tenantId`: the owning tenant.
- `ticketId`: the source ticket identifier.
- `ticketTitle`: the copied ticket title stored on the time entry.

The view intentionally excludes unrelated time-entry fields, reducing the amount of data needed for consistency checks.

## Data Consistency Model

The module maintains a denormalized value rather than resolving the ticket title every time a time entry is read. This creates a source-and-copy relationship:

| Value | Role |
| --- | --- |
| `Ticket.title` | Source of truth |
| `TimeEntry.ticketTitle` | Denormalized copy |
| `TicketEvent.title` | Event-time source value used to update the copy |

Normal updates are event-driven. Reconciliation provides a second consistency path for missed, delayed, or partially applied events. Because reconciliation reads current ticket titles in bulk and returns structured mismatches, a separate projection process can decide how and when to repair discrepancies.

## Tenant Isolation

Tenant isolation is a central invariant:

- Event application uses the tenant identifier carried by `PublishedRecord`.
- Reconciliation groups and indexes titles using `TenantScopedId`.
- Repository calls receive tenant-aware identifiers or tenant sets.
- A ticket ID alone is never treated as globally unique.

This design prevents cross-tenant title propagation and ensures that a matching ticket in another tenant cannot satisfy a reconciliation comparison accidentally.

## Operational Considerations

### Throughput

The single-record `apply` operation delegates the bulk update to the time-entry repository. For large fan-out changes, the count and batch methods support bounded work and continuation through `lastId`.

### Observability

Successful event application logs the projection name, ticket identifier, number of updated time entries, and tenant identifier at debug level. This is useful for targeted diagnosis without making routine propagation noisy at higher log levels.

### Missing Source Tickets

A missing source ticket is handled explicitly during reconciliation. Existing time-entry copies are retained and omitted from mismatch results. This behavior avoids treating historical time entries as invalid solely because their source ticket is no longer present.

### Contract Evolution

`TicketEvent` is marked in its source as a proposal pending stabilization of the public event fields. Changes to its fields can affect event producers, projection consumers, and any external subscribers to the ticket event stream. The event contract should therefore be evolved deliberately and with compatibility considered.

## Dependency Context

The Ticket Publishing module comes from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned by OpenFrame OSS Tenant at version `7.0.11`. It relies on shared publishing abstractions such as `PublishedEvent`, `PublishedRecord`, `Projection`, `PublishedRecord`, `TenantScopedId`, and `ReconciliationResult`, as well as the ticket and time-entry projection repositories from the same data layer.

The module publishes no standalone service endpoint. Its observable behavior is the propagation of ticket title events into time-entry projections and the production of reconciliation results for the projection framework.

## Source Files

- [`TicketEvent.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TicketEvent.java)
- [`TicketOnTimeEntriesProjection.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TicketOnTimeEntriesProjection.java)
- [`TimeEntryTicketView.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TimeEntryTicketView.java)
