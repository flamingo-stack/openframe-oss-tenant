# Device Publishing Repositories

## Purpose

The Device Publishing Repositories module contains the MongoDB publishing event and ticket projection views used to propagate machine changes into ticket read models. It is supplied by the upstream `com.openframe.oss:openframe-data-mongo-sync` library at version `7.0.11`, consumed by this repository.

The module has two responsibilities:

- Publish a compact `MachineEvent` with machine identity, display fields, and organization context.
- Keep ticket projections synchronized by updating copied device names and archiving tickets opened under a previous customer.

The implementation lives in OpenFrame OSS Library. This tenant receives it through its pinned Maven dependency rather than defining a local implementation.

## Scope And Boundaries

The module does not own the canonical machine or ticket aggregates. It coordinates existing repository abstractions:

- `MachineRepository` supplies current machine state during reconciliation.
- `TicketProjectionRepository` updates ticket projections, counts pending changes, and resolves machine ownership and ticket statuses.
- The publishing framework supplies `PublishedRecord`, `Projection`, `ReconciliationResult`, and tenant-scoped identifiers.

Both projections are Spring components. Each consumes a published `MachineEvent` and reads a deliberately narrow ticket view containing only the fields needed for projection and repair.

## Architecture Overview

```mermaid
flowchart LR
    MachineEvent["Machine Event"] --> NameProjection["Machine On Tickets Projection"]
    MachineEvent --> OwnerProjection["Machine On Client Tickets Projection"]
    NameProjection --> TicketRepo["Ticket Projection Repository"]
    OwnerProjection --> TicketRepo
    NameProjection --> MachineRepo["Machine Repository"]
    OwnerProjection --> MachineRepo
    TicketRepo --> TicketReadModel["Ticket Read Model"]
    MachineRepo --> MachineStore["Machine Store"]
```

A machine publication can therefore trigger two independent ticket-side effects:

1. The device name stored on tickets is refreshed from the event's preferred name.
2. Tickets opened by the device for a former organization are moved to the tenant's archived status, when that status exists.

## Components

### Machine Event

[`MachineEvent`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineEvent.java) is the published machine payload and implements `PublishedEvent`. Its fields are:

- `machineId`: the business machine identifier referenced by tickets and insights, not the MongoDB document identifier.
- `hostname`: the machine hostname.
- `nickname`: the optional friendly name.
- `organizationId`: the organization associated with the publication.

`preferredName()` delegates to `MachineName.preferred(nickname, hostname)`, giving consumers one consistent display-name rule: use the nickname when available, otherwise use the hostname.

### Machine On Tickets Projection

[`MachineOnTicketsProjection`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnTicketsProjection.java) is registered under the name `machine-on-tickets` and projects `MachineEvent` onto `TicketDeviceView`.

#### Apply Behavior

For a published record, the projection extracts the tenant and machine identifiers, calculates `event.preferredName()`, and calls `TicketProjectionRepository.updateDeviceHostname(...)`. The copied `deviceHostname` field is updated for matching tickets.

#### Batch Behavior

The projection supports the publishing framework's incremental processing contract:

- `countChanges(...)` counts tickets whose copied device name differs from the event-derived name.
- `applyBatch(...)` updates a bounded batch and returns the continuation identifier.
- `projectedClass()` identifies `Ticket` as the source aggregate.
- `projectedViewClass()` identifies `TicketDeviceView` as the lightweight reconciliation view.

#### Reconciliation

Reconciliation ignores tickets without a device identifier and loads all relevant machines in one repository query. A ticket is a mismatch only when its source machine still exists and its stored `deviceHostname` differs from `Machine.preferredName()`. If the machine has been deleted, the ticket copy is retained without producing a mismatch.

### Machine On Client Tickets Projection

[`MachineOnClientTicketsProjection`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnClientTicketsProjection.java) is registered under the name `machine-on-client-tickets` and projects `MachineEvent` onto `TicketClientOwnerView`.

#### Apply Behavior

The projection resolves the machine's current organization from the ticket projection repository, rather than trusting the organization carried by the event. It then resolves the tenant's `ARCHIVED` status. If either value is unavailable, no tickets are changed. Otherwise, client tickets for the machine whose owner organization differs from the machine's current organization are archived.

Using current machine state prevents a delayed event from archiving tickets belonging to the machine's new customer.

#### Batch Behavior

The projection provides the same incremental contract as the name projection:

- `countChanges(...)` counts repairable client tickets up to the requested limit.
- `applyBatch(...)` archives a bounded batch and returns its continuation identifier.
- `projectedClass()` identifies `Ticket` as the source aggregate.
- `projectedViewClass()` identifies `TicketClientOwnerView` as the reconciliation view.

#### Reconciliation

The reconciliation process considers non-archived client tickets that include both a machine identifier and an owner organization. It only repairs tenants that have an `ARCHIVED` status. Machines are loaded in bulk using tenant and machine identifiers. A mismatch is reported when the machine still exists, has an organization, and that organization differs from the ticket owner's organization.

A missing machine, a machine without an organization, an already archived ticket, or a tenant without an archived status does not produce a mismatch.

### Ticket Device View

[`TicketDeviceView`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketDeviceView.java) is a lightweight view of ticket fields used by `MachineOnTicketsProjection`:

- `id`: the ticket identifier.
- `tenantId`: the tenant boundary.
- `deviceId`: the referenced business machine identifier.
- `deviceHostname`: the denormalized machine name stored on the ticket.

### Ticket Client Owner View

[`TicketClientOwnerView`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketClientOwnerView.java) contains the fields needed to determine whether a client ticket belongs to a former machine customer:

- `id`: the ticket identifier.
- `tenantId`: the tenant boundary.
- `statusKind`: the ticket status category.
- `owner`: the polymorphic `TicketOwner`, including the machine and organization identifiers for client-owned tickets.

Both views use the ticket identifier as their Spring Data `@Id`, allowing reconciliation to report precise ticket-level mismatches.

## Processing Flow

```mermaid
sequenceDiagram
    participant Publisher as "Machine Publisher"
    participant Projection as "Projection Runner"
    participant Repository as "Ticket Projection Repository"
    participant Machine as "Machine Repository"
    participant Tickets as "Ticket Read Model"

    Publisher->>Projection: Publish MachineEvent with tenant and machine IDs
    Projection->>Repository: Update ticket device name
    Repository-->>Tickets: Store preferred machine name
    Projection->>Repository: Resolve current organization and archived status
    Projection->>Machine: Load current machine state for reconciliation
    Repository-->>Projection: Return affected ticket count or continuation ID
    Machine-->>Projection: Return current machine records
    Projection->>Tickets: Archive tickets opened under a former organization
```

## Consistency And Safety Rules

- **Tenant isolation:** Every update and lookup carries the published tenant identifier or a tenant-scoped key.
- **Current-state ownership:** Client-ticket archival compares against the machine's current organization, not only the event payload.
- **Safe absence handling:** Missing machines, missing organizations, and missing archived statuses cause a no-op rather than an unsafe update.
- **Bounded repair:** Batch methods accept a continuation identifier and batch size so large projections can be repaired incrementally.
- **Bulk reconciliation:** Reconciliation gathers tenant and machine identifiers, loads machines in one query, and compares in memory.
- **Deleted-source tolerance:** A ticket copy whose machine no longer exists is preserved and is not treated as a mismatch by the name projection.

## Runtime Integration

OpenFrame OSS Tenant consumes the module through `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. The published machine event and projection framework are used by the tenant's service applications that assemble the OpenFrame management, API, and related runtime capabilities.

The module has no separately listed child sub-modules in the supplied module tree. Its five core components are documented above, with implementation details linked to the verified OpenFrame OSS Library source files.
