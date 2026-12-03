# Device Publishing Repositories

## Purpose

The Device Publishing Repositories module is the device-oriented publishing and projection layer in the `openframe-data-mongo-sync` library. It turns machine changes into consistent ticket-side data by applying published `MachineEvent` records to ticket projections stored in MongoDB.

The module addresses two related consistency requirements:

- Ticket records should retain the machine's current preferred name, using the nickname when present and the hostname otherwise.
- Tickets opened by a device while it belonged to an earlier customer should be archived after the device moves to a different customer.

The module is supplied by the OpenFrame OSS Library and consumed by this repository at the pinned Maven version `7.0.11` of `com.openframe.oss:openframe-data-mongo-sync`. The implementation source lives in the upstream repository rather than this repository.

## Module Boundaries

The module contains five core components:

| Component | Responsibility |
| --- | --- |
| `MachineEvent` | Defines the published machine payload and its preferred display-name rule. |
| `MachineOnTicketsProjection` | Copies the machine's preferred name into ticket device fields and reconciles stale copies. |
| `MachineOnClientTicketsProjection` | Archives client-owned tickets that belong to a previous machine customer and reconciles missed archives. |
| `TicketDeviceView` | Minimal ticket projection used when checking device-name consistency. |
| `TicketClientOwnerView` | Minimal ticket projection used when checking customer ownership and archive consistency. |

These classes are Spring-managed projection components or projection view models. They depend on broader device and ticket repository abstractions, but they do not define those repositories themselves.

## Architecture Overview

A machine event carries the tenant and business machine identifier through `PublishedRecord`. Each projection uses that event to query or update ticket data. The projection views limit reconciliation reads to the fields required for consistency checks.

```mermaid
flowchart LR
    Machine["Machine Change"] --> Event["MachineEvent"]
    Event --> Record["PublishedRecord<MachineEvent>"]
    Record --> NameProjection["MachineOnTicketsProjection"]
    Record --> OwnerProjection["MachineOnClientTicketsProjection"]
    NameProjection --> TicketRepository["TicketProjectionRepository"]
    OwnerProjection --> TicketRepository
    NameProjection --> MachineRepository["MachineRepository"]
    OwnerProjection --> MachineRepository
    TicketRepository --> TicketData["Ticket Documents"]
    MachineRepository --> MachineData["Machine Documents"]
    TicketData --> DeviceView["TicketDeviceView"]
    TicketData --> OwnerView["TicketClientOwnerView"]
```

## Event Contract

### Machine Event

`MachineEvent` is the public event payload for machine publishing. It contains:

- `machineId`: the business identifier used by tickets and insights, not the MongoDB document identifier.
- `hostname`: the machine hostname.
- `nickname`: the optional human-friendly machine name.
- `organizationId`: the organization associated with the machine event.

The `preferredName()` method delegates to the shared `MachineName.preferred` rule. This keeps event consumers aligned with the naming behavior used by machine records: nickname first, hostname as fallback.

The class is a Lombok data and builder object and implements `PublishedEvent`, allowing it to travel through the publishing framework as a typed event.

Source: [MachineEvent.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineEvent.java)

## Ticket Name Projection

### Apply Path

`MachineOnTicketsProjection` registers as `machine-on-tickets` and implements `Projection<MachineEvent, TicketDeviceView>`.

For each published machine record, it:

1. Reads the tenant identifier from the published record.
2. Reads the business machine identifier from the event.
3. Computes the event's preferred machine name.
4. Updates the device name on all matching tickets through `TicketProjectionRepository.updateDeviceHostname`.
5. Logs the number of updated tickets.

The update is tenant-scoped and machine-scoped. This is important because the same machine identifier must not be applied across tenants.

### Batch Path

Large ticket sets can be processed incrementally. The projection provides:

- `countChanges(record, limit)`, which counts tickets whose copied device name differs from the event's preferred name.
- `applyBatch(record, lastId, batchSize)`, which updates a bounded batch and returns the next cursor identifier.

The cursor-based API avoids requiring one large write operation for every machine event.

### Reconciliation Path

Reconciliation checks tickets that have a non-null `deviceId`. It loads the source machines in a combined tenant-and-machine query, then compares each ticket's copied `deviceHostname` with the source machine's current preferred name.

A mismatch is reported when:

- The source machine still exists.
- The copied ticket name differs from the machine's preferred name.

A missing source machine is not treated as a mismatch because ticket copies are intentionally retained after source deletion. A mismatch carries the tenant ID, ticket ID, source machine document ID, and a human-readable explanation so the publishing framework can repair or report it.

```mermaid
flowchart TD
    NameRecord["Machine Event Record"] --> NameApply["Compute Preferred Name"]
    NameApply --> NameWrite["Update Ticket Device Names"]
    NameWrite --> NameBatch["Optional Cursor Batch"]
    NameWrite --> NameCheck["Reconciliation Check"]
    NameCheck --> NameLookup["Load Source Machines"]
    NameLookup --> NameCompare["Compare Copied and Current Names"]
    NameCompare --> NameMismatch["Emit Mismatch When Source Exists"]
```

Source: [MachineOnTicketsProjection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnTicketsProjection.java)

## Client Ticket Ownership Projection

### Purpose

`MachineOnClientTicketsProjection` registers as `machine-on-client-tickets` and implements `Projection<MachineEvent, TicketClientOwnerView>`.

It protects tenant ticket history when a device changes customers. A client ticket records the organization that owned the device when the ticket was opened. If the device now belongs to another organization, the old customer's open ticket must be moved to the tenant's `ARCHIVED` status.

### Archive Target Resolution

The projection deliberately uses the machine's current organization from the ticket projection repository rather than trusting the organization in the event. This protects against delayed event processing:

- A stale event must not archive tickets belonging to the device's new customer.
- A missing machine organization causes the operation to skip.
- A tenant without an `ARCHIVED` ticket status causes the operation to skip and emits a warning.

The resolved archive target consists of the current organization ID and the tenant's archived status ID.

### Apply Path

For a published machine record, the projection:

1. Resolves the current organization and archived status.
2. Stops without writing if either value is unavailable.
3. Archives client tickets for the machine that were opened under another organization.
4. Logs the number of archived tickets.

The repository performs the organization comparison and update, keeping the projection focused on event coordination and safety checks.

### Batch Path

The projection supports bounded archival with `countChanges` and `applyBatch`. Only tickets that qualify for the current machine and organization are counted or archived. The `lastId` and `batchSize` parameters support resumable processing for tenants with many tickets.

### Reconciliation Path

Reconciliation examines open client tickets with a machine ID and opening organization. It then:

1. Restricts candidates to tenants that have an `ARCHIVED` status.
2. Loads all relevant machines in one query.
3. Compares the ticket's original organization with the machine's current organization.
4. Reports a mismatch when the machine still exists, has an organization, the organizations differ, and the ticket is not archived.

A deleted machine does not produce a mismatch. A tenant without an archived status is also treated as matching because the apply path cannot repair that tenant under the same condition.

```mermaid
flowchart TD
    OwnerRecord["Machine Event Record"] --> CurrentOwner["Resolve Current Machine Organization"]
    CurrentOwner --> ArchivedStatus["Resolve ARCHIVED Status"]
    ArchivedStatus --> ArchiveDecision{"Archive Target Available?"}
    ArchiveDecision -->|"No"| SkipArchive["Skip Safely"]
    ArchiveDecision -->|"Yes"| ArchiveTickets["Archive Tickets Owned by Previous Organizations"]
    ArchiveTickets --> ArchiveBatch["Optional Cursor Batch"]
    OwnerRecord --> OwnerCheck["Reconciliation Check"]
    OwnerCheck --> OwnerLookup["Load Machines and Ticket Owners"]
    OwnerLookup --> OwnerCompare["Compare Original and Current Organizations"]
    OwnerCompare --> OwnerMismatch["Emit Unarchived Ownership Mismatch"]
```

Source: [MachineOnClientTicketsProjection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnClientTicketsProjection.java)

## Reconciliation Views

### Ticket Device View

`TicketDeviceView` is a minimal Mongo projection containing:

- `id`: the ticket document ID.
- `tenantId`: the tenant owning the ticket.
- `deviceId`: the business machine identifier referenced by the ticket.
- `deviceHostname`: the copied device name stored on the ticket.

It is intentionally smaller than a full ticket document because `MachineOnTicketsProjection` only needs these fields to compare ticket state with the source machine.

Source: [TicketDeviceView.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketDeviceView.java)

### Ticket Client Owner View

`TicketClientOwnerView` is a minimal Mongo projection containing:

- `id`: the ticket document ID.
- `tenantId`: the tenant owning the ticket.
- `statusKind`: the ticket status category.
- `owner`: the polymorphic ticket owner, including the machine and organization identifiers needed for client-ticket checks.

The client-owner projection filters this view to non-archived tickets whose owner is a `ClientTicketOwner` with both machine and organization IDs.

Source: [TicketClientOwnerView.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketClientOwnerView.java)

## Data Consistency Rules

The module encodes several safeguards:

- **Tenant isolation:** all reads and writes carry a tenant identifier.
- **Business identity:** machine relationships use `machineId`, while reconciliation mismatch references can include the Mongo document ID.
- **Consistent naming:** ticket device names use the same preferred-name rule as machine data.
- **Current-owner authority:** client-ticket archival uses the machine's current organization, not a possibly stale event organization.
- **Safe deletion behavior:** retained ticket copies do not become mismatches when their source machine is gone.
- **Status availability guard:** archival is skipped when a tenant has no `ARCHIVED` status.
- **Bounded repair:** both projections support counting and cursor-based batch application.
- **Repair observability:** reconciliation returns structured mismatches with tenant, record, source, and explanation data.

## Runtime Relationships

The module is part of the upstream `openframe-data-mongo-sync` artifact. In this repository's dependency graph, that artifact is pinned to version `7.0.11` and is supplied by [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib).

At runtime, the projections sit between the publishing framework and MongoDB repositories:

```mermaid
flowchart LR
    Publisher["Publishing Framework"] --> PublishedRecord["Published Machine Record"]
    PublishedRecord --> Projections["Device Publishing Projections"]
    Projections --> RepositoryAPI["Machine and Ticket Repository APIs"]
    RepositoryAPI --> MongoDB["MongoDB Tenant Data"]
    Projections --> Reconciliation["Reconciliation Results"]
```

The module does not define an HTTP endpoint, command-line interface, or deployment route. Its observable behavior is the event-driven update and reconciliation of ticket projections.

## Operational Considerations

When diagnosing a device publishing issue, inspect the following behavior in order:

1. Confirm that the machine event contains the expected tenant and business machine ID.
2. Confirm that `preferredName()` produces the expected nickname-or-hostname value.
3. For ticket naming, verify that the ticket's machine ID is tenant-scoped and that the batch cursor advances.
4. For ownership archival, verify the machine's current organization and the tenant's `ARCHIVED` status.
5. If reconciliation reports a mismatch, distinguish a stale copied field from a missing source machine. Missing sources are intentionally ignored.
6. Use the projection names `machine-on-tickets` and `machine-on-client-tickets` when correlating framework logs or reconciliation activity.

## Summary

Device Publishing Repositories provides the persistence-side consistency rules for machine data copied into tickets. `MachineEvent` defines the event contract, the two projection components perform immediate and batched repairs, and the two view models make reconciliation efficient. Together they keep ticket device names current and preserve customer ownership history when machines move between organizations.
