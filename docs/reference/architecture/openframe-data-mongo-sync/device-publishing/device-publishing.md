# Device Publishing

## Purpose

The Device Publishing module defines the device-driven projections that keep ticket data consistent with the current state of a machine. It is implemented by five Java components from the `com.openframe.oss:openframe-data-mongo-sync` artifact, consumed by this repository at version `7.0.11`.

The module has two complementary responsibilities:

- Publish a stable machine event payload containing the business identity and display name of a device.
- Project machine changes into ticket documents by updating copied device names and archiving client tickets that belong to a previous customer.

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Architecture Overview

A `MachineEvent` is delivered as a tenant-scoped published record to two projections. Each projection delegates persistence work to the ticket and machine repositories, and each projection supports both incremental application and reconciliation.

```mermaid
flowchart LR
    Machine["Machine aggregate"] --> Event["MachineEvent"]
    Event --> Record["PublishedRecord<MachineEvent>"]
    Record --> Names["MachineOnTicketsProjection"]
    Record --> Ownership["MachineOnClientTicketsProjection"]
    Names --> TicketRepo["TicketProjectionRepository"]
    Ownership --> TicketRepo
    Names --> MachineRepo["MachineRepository"]
    Ownership --> MachineRepo
    TicketRepo --> Tickets["Ticket documents"]
    MachineRepo --> MachineData["Current machine data"]
```

The event carries the machine business identifier rather than the MongoDB `_id`. Tenant identity is carried by `PublishedRecord`, so all projection operations remain tenant-scoped.

## Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `MachineEvent` | Event DTO for the `events.machines` stream. Carries machine identity, hostname, nickname, and organization identity. |
| `MachineOnTicketsProjection` | Copies the machine's preferred display name into the `deviceHostname` field of related tickets. |
| `MachineOnClientTicketsProjection` | Archives client tickets opened under a former organization when the machine has since moved to another organization. |
| `TicketDeviceView` | Minimal ticket read model used to reconcile copied device names. |
| `TicketClientOwnerView` | Minimal ticket read model used to reconcile ownership-sensitive ticket state. |

## Machine Event Contract

`MachineEvent` implements the upstream `PublishedEvent` contract and is a Lombok data and builder DTO. Its fields are:

- `machineId`: the business device identifier referenced by tickets and insights.
- `hostname`: the machine hostname.
- `nickname`: the optional user-facing machine name.
- `organizationId`: the organization associated with the event's machine state.

The `preferredName()` method uses the shared `MachineName.preferred` policy, selecting the nickname when available and otherwise the hostname. Both ticket projections use this same naming policy, which prevents different consumers from displaying conflicting device names.

Source: [MachineEvent.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineEvent.java)

## Ticket Name Projection

`MachineOnTicketsProjection` is registered as a Spring component under the projection name `machine-on-tickets`. It implements `Projection<MachineEvent, TicketDeviceView>` and operates on `Ticket` documents.

### Apply Path

For each machine event, the projection:

1. Reads the tenant identifier from the published record.
2. Reads the machine identifier and computes the preferred device name from the event.
3. Calls `TicketProjectionRepository.updateDeviceHostname` to update matching tickets.
4. Logs the number of updated ticket records.

The projection also exposes a bounded change count through `countChanges` and cursor-based batch processing through `applyBatch`. The batch method passes `lastId` and `batchSize` to the repository and returns the repository's next cursor value.

```mermaid
flowchart TD
    Start["Machine event received"] --> Name["Resolve preferred machine name"]
    Name --> Count["Count tickets needing an update"]
    Count --> Batch["Update tickets in batches"]
    Batch --> Cursor["Return next ticket cursor"]
    Cursor --> Done["Projection complete"]
```

### Reconciliation

Reconciliation reads only the fields represented by `TicketDeviceView`: ticket ID, tenant ID, device ID, and copied device hostname.

Tickets without a device ID are ignored. For the remaining tickets, the projection loads machines in a combined tenant-and-machine query and compares each ticket's copied name with `Machine.preferredName()`.

A mismatch is reported when:

- The source machine still exists, and
- The ticket's copied device name differs from the machine's current preferred name.

If the source machine has been deleted, the copied value is retained and no mismatch is reported. A mismatch identifies the ticket and source machine so the projection framework can republish or repair the affected record.

Source: [MachineOnTicketsProjection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnTicketsProjection.java)

## Client Ticket Ownership Projection

`MachineOnClientTicketsProjection` is registered under the projection name `machine-on-client-tickets`. It implements `Projection<MachineEvent, TicketClientOwnerView>` and operates on `Ticket` documents.

Its purpose is to protect tenant history when a device changes customers. A client ticket retains the organization that owned the device when the ticket was opened. If the device now belongs to a different organization, the old customer's ticket must be archived rather than remaining active under the new customer.

### Apply Path

For a published machine event, the projection determines its archive target from current database state, not from the organization in the event:

1. Look up the machine's current organization using the tenant and machine business ID.
2. Look up the tenant's `ARCHIVED` ticket status.
3. If either value is unavailable, perform no update.
4. Archive client tickets for the machine whose stored owner organization differs from the current machine organization.

Using the current machine record is deliberate. An event can be processed after a device has moved again, and the event's organization must not cause tickets belonging to the new customer to be archived.

```mermaid
flowchart TD
    Event["Machine event"] --> Current["Load current machine organization"]
    Current --> Exists{{"Machine and organization found?"}}
    Exists -->|"No"| Skip["Skip archive"]
    Exists -->|"Yes"| Status["Find tenant ARCHIVED status"]
    Status --> Archived{{"Archived status found?"}}
    Archived -->|"No"| Skip
    Archived -->|"Yes"| Archive["Archive client tickets owned by another organization"]
    Archive --> Complete["Log affected ticket count"]
```

The projection provides the same bounded count and cursor-based batch methods as the name projection. Batch operations use repository methods dedicated to archiving client tickets and pass the current machine organization and archived status ID as explicit targets.

### Reconciliation

`TicketClientOwnerView` contains only the ticket fields required by the reconciliation job: ticket ID, tenant ID, status kind, and polymorphic owner.

The reconciliation process:

1. Selects non-archived tickets whose owner is a `ClientTicketOwner` with both a machine ID and organization ID.
2. Excludes tenants that do not have an `ARCHIVED` status, because the apply path cannot repair those tenants either.
3. Loads all candidate machines in one repository query.
4. Reports a mismatch when the machine exists, has an organization, and that organization differs from the ticket owner's organization.
5. Ignores deleted machines and tickets that already belong to the current organization.

This makes reconciliation consistent with application behavior: it identifies only records that the projection can safely repair.

Source: [MachineOnClientTicketsProjection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnClientTicketsProjection.java)

## Projection Read Models

### Ticket Device View

`TicketDeviceView` is a compact read model with four fields:

- `id`
- `tenantId`
- `deviceId`
- `deviceHostname`

It is used only by `MachineOnTicketsProjection.reconcile`. Keeping the view narrow reduces the amount of ticket data loaded during repair checks.

Source: [TicketDeviceView.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketDeviceView.java)

### Ticket Client Owner View

`TicketClientOwnerView` is the read model for ownership reconciliation. It contains:

- `id`
- `tenantId`
- `statusKind`
- `owner`

The owner is represented by the shared `TicketOwner` abstraction. The projection narrows it to `ClientTicketOwner` before reading the machine and organization identifiers.

Source: [TicketClientOwnerView.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketClientOwnerView.java)

## Data Consistency Rules

The module encodes several important invariants:

- **Tenant isolation:** Every ticket and machine lookup includes tenant context, either directly or through `TenantScopedId`.
- **Business identity:** Machine projections use `machineId`, not the MongoDB document ID, to correlate tickets and events.
- **Consistent naming:** Ticket device names are derived from the same nickname-then-hostname policy as the machine model.
- **Safe deletion behavior:** A deleted machine does not create a reconciliation mismatch for an existing copied ticket.
- **Current ownership wins:** Client-ticket archival compares against the machine's current organization, not merely the event payload.
- **Missing archive status is non-actionable:** A tenant without an `ARCHIVED` status is skipped and is not reported as repairable.
- **Bounded repair:** Count and batch methods allow projection jobs to process large ticket sets without requiring one unbounded update.

## Runtime Integration

The module is part of the `openframe-data-mongo-sync` library assembled by OpenFrame OSS Tenant. The projections rely on the upstream event-publishing abstraction and MongoDB repository implementations supplied by the OpenFrame OSS Library. At runtime, a machine publication is routed to both projections, while the projection framework supplies published-record metadata and reconciliation orchestration.

The repository ecosystem records the following relevant dependency:

- `com.openframe.oss:openframe-data-mongo-sync:7.0.11`

The tenant service publishes its own application artifacts, but this module's five implementation components originate in the upstream library. No additional local source files were provided for this module, so operational details beyond these projection contracts should be verified against the upstream library and the repository's configured projection runner.

## Source Components

- [MachineEvent](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineEvent.java)
- [MachineOnTicketsProjection](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnTicketsProjection.java)
- [MachineOnClientTicketsProjection](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/MachineOnClientTicketsProjection.java)
- [TicketDeviceView](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketDeviceView.java)
- [TicketClientOwnerView](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/device/publishing/TicketClientOwnerView.java)
