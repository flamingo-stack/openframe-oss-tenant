# Ticket Publishing Repositories

## Purpose

The Ticket Publishing Repositories module provides the event and projection types used to propagate ticket-title changes into time-entry records. It belongs to the `openframe-data-mongo-sync` artifact from the OpenFrame OSS Library and is consumed by OpenFrame OSS Tenant at the pinned library version `7.0.11`.

The module defines three complementary responsibilities:

- `TicketEvent` is the published contract for a ticket change.
- `TicketOnTimeEntriesProjection` applies ticket events to denormalized time-entry data and verifies that the copied title remains consistent with its source ticket.
- `TimeEntryTicketView` is the small reconciliation view read by projection tooling.

The implementation is source-backed by the OpenFrame OSS Library rather than defined directly in this tenant repository:

- [`TicketEvent.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TicketEvent.java)
- [`TicketOnTimeEntriesProjection.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TicketOnTimeEntriesProjection.java)
- [`TimeEntryTicketView.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/publishing/TimeEntryTicketView.java)

## Architecture Overview

Ticket data is the source of truth. A published `TicketEvent` carries the tenant-scoped ticket identifier and its current title. The projection uses that event to update the copied title stored on matching time entries. Reconciliation later compares the copied value with the current ticket value and reports mismatches.

```mermaid
flowchart LR
    TicketSource["Ticket repository"] -->|"publishes TicketEvent"| Projection["TicketOnTimeEntriesProjection"]
    Projection -->|"updates copied title"| TimeEntries["Time-entry projection repository"]
    TimeEntries -->|"reads TimeEntryTicketView"| Reconcile["Reconciliation"]
    Reconcile -->|"loads current titles"| TicketSource
    Reconcile -->|"returns mismatches"| Result["ReconciliationResult"]
```

The design keeps the denormalized `ticketTitle` on time entries so time-entry consumers can access the title without joining the ticket collection for every read. The projection is responsible for keeping that copy current while the system operates in event mode.

## Core Components

### Ticket Event

`TicketEvent` implements `PublishedEvent` and contains the public event payload:

- `ticketId`: identifies the changed ticket.
- `title`: the title that should be copied to related time entries.

The class uses Lombok for generated accessors, constructors, a builder, equality, and representation. Its source comment describes the payload as a proposal while the public event fields are still settling, so consumers should treat the field set as an evolving contract.

### Ticket On Time Entries Projection

`TicketOnTimeEntriesProjection` is a Spring component implementing `Projection<TicketEvent, TimeEntryTicketView>`. Its projection name is `ticket-on-time-entries`.

It injects two repository abstractions:

- `TimeEntryProjectionRepository` updates and counts time entries whose copied ticket title must change.
- `TicketProjectionRepository` supplies current ticket titles during reconciliation.

#### Single-record application

`apply` extracts the tenant identifier and event payload, then calls `updateTicketTitle(tenantId, ticketId, title)`. The returned count is written to debug logs, making the operation observable without changing the event contract.

#### Change counting

`countChanges` delegates to `countTimeEntriesToUpdateTicketTitle`. The method accepts a limit, allowing projection orchestration to estimate bounded work before applying it.

#### Batch application

`applyBatch` delegates to `updateTicketTitleBatch` and passes the last processed identifier and batch size. The returned identifier becomes the continuation point for the next batch.

#### Projection types

The projection declares:

- Projected source class: `TimeEntry`.
- Projected view class: `TimeEntryTicketView`.

This separates the domain document from the minimal data required for reconciliation.

#### Reconciliation

`reconcile` performs the following steps:

1. Ignores projected rows without a `ticketId`.
2. Returns an all-match result when no rows contain a ticket reference.
3. Collects the tenant and ticket identifiers from the remaining rows.
4. Loads current ticket titles in a repository call through `TicketProjectionRepository.findTitles`.
5. Compares each copied `ticketTitle` with the source ticket title.
6. Produces a `Mismatch` for each differing copy.

Tenant identity is preserved with `TenantScopedId`, which prevents a ticket identifier from one tenant being matched with a ticket identifier from another tenant. A missing source ticket is not reported as a mismatch: the implementation explicitly preserves the copied record when its source has been deleted.

### Time Entry Ticket View

`TimeEntryTicketView` is the reconciliation projection view. It contains only the fields used by `TicketOnTimeEntriesProjection`:

- `id`: the time-entry identifier.
- `tenantId`: the owning tenant.
- `ticketId`: the source ticket identifier.
- `ticketTitle`: the denormalized title copied from the source ticket.

The `id` field is marked with Spring Data's `@Id`, allowing the view to be addressed as a persisted projection record. The field names intentionally correspond to `TimeEntry` properties, as noted by the source implementation.

## Ticket Title Update Flow

```mermaid
sequenceDiagram
    participant Publisher as "Ticket event publisher"
    participant Projection as "TicketOnTimeEntriesProjection"
    participant TimeRepo as "Time-entry projection repository"
    participant TicketRepo as "Ticket projection repository"
    participant Checker as "Reconciliation runner"

    Publisher->>Projection: Publish tenant, ticketId, title
    Projection->>TimeRepo: Update copied title for matching time entries
    TimeRepo-->>Projection: Updated row count
    Projection-->>Publisher: Projection application completes
    Checker->>Projection: Reconcile projected views
    Projection->>TicketRepo: Load current titles by tenant and ticket IDs
    TicketRepo-->>Projection: Current ticket titles
    Projection-->>Checker: ReconciliationResult with mismatches
```

## Consistency and Failure Semantics

The module uses an eventually consistent projection model:

- A ticket event supplies the value to copy; it does not rewrite the source ticket.
- Updates can be applied one record at a time or in batches.
- Reconciliation checks the persisted copy against the current source state.
- Missing source tickets do not create mismatch records because the implementation allows the copied time-entry record to remain.
- Mismatches identify the tenant, time-entry record, ticket identifier, and the differing source and copied titles.

The implementation does not define retry, transaction, scheduling, or transport behavior. Those concerns belong to the surrounding publishing and projection infrastructure supplied by the OpenFrame OSS Library and the consuming service.

## Data Boundaries

The module crosses three data boundaries:

1. **Published event boundary** — `TicketEvent` carries only the ticket identifier and title.
2. **Projection storage boundary** — `TimeEntryTicketView` represents the denormalized fields stored or read for time-entry reconciliation.
3. **Source lookup boundary** — `TicketProjectionRepository` provides authoritative current titles for comparison.

The tenant identifier is carried by `PublishedRecord` and by the view, rather than being embedded in `TicketEvent`. This keeps the event payload focused on ticket changes while preserving tenant isolation at projection and reconciliation time.

## Integration Notes

The module is part of the Maven artifact `com.openframe.oss:openframe-data-mongo-sync`, pinned by OpenFrame OSS Tenant to version `7.0.11`. The relevant repository interfaces and publishing infrastructure are external to the three components documented here. When changing the event fields or projection name, update all event producers, projection registration, and reconciliation consumers that depend on this contract.

For implementation-level details, consult the linked OpenFrame OSS Library source files above. For deployment and runtime configuration, refer to the platform documentation rather than assuming configuration belongs to this module.
