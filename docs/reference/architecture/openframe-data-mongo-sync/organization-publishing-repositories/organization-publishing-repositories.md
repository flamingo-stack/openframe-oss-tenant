# Organization Publishing Repositories

## Purpose

The Organization Publishing Repositories module defines the event and projection boundary for organization changes in the OpenFrame data layer. It is supplied at runtime by the `com.openframe.oss:openframe-data-mongo-sync` library from OpenFrame OSS Library, pinned by this repository at version `7.0.11`.

The module converts an organization document into a published organization event and maintains the denormalized organization name stored on tickets. It also provides the read model and reconciliation logic required to detect projection drift.

All four components documented here come from the upstream library:

- [OrganizationAggregateSpec](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationAggregateSpec.java)
- [OrganizationEvent](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationEvent.java)
- [OrganizationOnTicketsProjection](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationOnTicketsProjection.java)
- [TicketOrganizationView](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/TicketOrganizationView.java)

## Module Role in the System

An organization is the source aggregate. Its published representation is an `OrganizationEvent` with a stable aggregate type of `organizations`. The event is consumed by the `OrganizationOnTicketsProjection`, which copies the organization name into matching ticket records within the same tenant.

The projection supports both incremental event handling and bounded batch repair. Reconciliation compares ticket copies with their current organization sources and reports mismatches without treating deleted source organizations as errors.

```mermaid
flowchart LR
    Organization["Organization document"] --> Aggregate["OrganizationAggregateSpec"]
    Aggregate --> Event["OrganizationEvent"]
    Event --> Projection["OrganizationOnTicketsProjection"]
    Projection --> TicketStore["Ticket projection repository"]
    TicketStore --> TicketView["TicketOrganizationView"]
    TicketView --> Reconcile["Reconciliation result"]
    Organization --> SourceRepository["Organization repository"]
    SourceRepository --> Reconcile
```

## Architecture Overview

The module has four responsibilities distributed across four components:

| Component | Responsibility |
| --- | --- |
| `OrganizationAggregateSpec` | Registers the aggregate type, maps an organization document to its public event, and declares the organization-to-ticket projection. |
| `OrganizationEvent` | Defines the serialized event contract visible to consumers of the `events.organizations` stream. |
| `OrganizationOnTicketsProjection` | Applies organization-name changes to tickets, estimates pending changes, performs batch updates, and reconciles copied values. |
| `TicketOrganizationView` | Supplies the minimal ticket fields needed by projection reconciliation. |

The implementation is Spring-managed. The aggregate specification and projection are components, and constructor injection supplies the organization and ticket repository dependencies.

## Event Publication

### Organization Aggregate Specification

`OrganizationAggregateSpec` implements `AggregateSpec<Organization, OrganizationEvent>` and exposes the aggregate type `organizations` through its `TYPE` constant. Its `toEvent` method maps the following source fields:

- `organizationId` becomes the event organization identifier.
- `name` becomes the organization name copied to tickets.
- `isDefault` is normalized to a non-null Boolean. A null source value is published as `false`.
- `status` preserves the source `OrganizationStatus` value.

The specification declares exactly one projection, `OrganizationOnTicketsProjection`. This means organization events have a defined downstream repair target rather than being limited to transport-only publication.

### Organization Event Contract

`OrganizationEvent` implements `PublishedEvent` and is a Lombok-backed data transfer object with builder, no-argument, and all-argument construction support. Its fields are:

| Field | Meaning |
| --- | --- |
| `organizationId` | Organization identity within the tenant. |
| `name` | Current organization name. |
| `isDefault` | Whether the organization is the tenant default. It is explicitly modeled as `Boolean` so serialized payloads retain the `isDefault` property name. |
| `status` | Current organization status. |

The event class comment identifies the payload as a proposal while the public field set is being finalized. Consumers should therefore treat event schema changes as a compatibility concern.

```mermaid
sequenceDiagram
    participant Source as "Organization source"
    participant Spec as "Aggregate specification"
    participant Stream as "Organization event stream"
    participant Projection as "Ticket projection"

    Source->>Spec: Organization changed
    Spec->>Spec: Map source fields
    Spec->>Stream: Publish OrganizationEvent
    Stream->>Projection: Deliver tenant-scoped event
    Projection->>Projection: Update copied ticket names
```

## Ticket Name Projection

### Incremental Application

`OrganizationOnTicketsProjection.apply` reads the tenant identifier and organization event from a `PublishedRecord`. It calls `TicketProjectionRepository.updateOrganizationName` with the tenant, organization identifier, and event name. The update is tenant-scoped and returns the number of tickets changed, which is written to debug logs.

The projection updates the denormalized `organizationName` value on tickets. The source organization remains authoritative; ticket records hold a copy for query and access efficiency.

### Change Counting

`countChanges` uses the same tenant, organization identifier, and name values as `apply`, but calls `countTicketsToUpdateOrganizationName`. The caller supplies a limit so the system can estimate or gate repair work without scanning an unbounded result set.

### Batch Application

`applyBatch` calls `updateOrganizationNameBatch` with a caller-provided `lastId` and `batchSize`. It returns the repository-provided continuation identifier, allowing large projection repairs to progress through deterministic batches instead of requiring one large write operation.

```mermaid
flowchart TD
    Start["Organization event received"] --> Count["Count tickets needing the new name"]
    Count --> Decision{{"Changes within processing policy?"}}
    Decision -->|"yes"| Apply["Apply tenant-scoped update"]
    Decision -->|"no"| Batch["Apply bounded batches"]
    Batch --> Cursor["Return next ticket cursor"]
    Cursor --> Batch
    Apply --> Complete["Projection update complete"]
    Batch --> Complete
```

## Reconciliation

### Reconciliation Inputs

`TicketOrganizationView` is a deliberately narrow read model. It contains only the fields required to compare a ticket's copied organization name with its source:

- `id`: ticket identifier and MongoDB document identifier.
- `tenantId`: tenant boundary used for every comparison.
- `organizationId`: referenced organization identifier.
- `organizationName`: copied organization name stored on the ticket.

`OrganizationOnTicketsProjection` declares `Ticket` as the projected class and `TicketOrganizationView` as the projected view class. The reconciliation job can therefore read only the relevant ticket fields rather than loading complete ticket documents.

### Comparison Algorithm

The reconciliation process follows these steps:

1. Ignore ticket views without an `organizationId`; they have no organization reference to compare.
2. Return an all-match result when no referenced tickets remain.
3. Collect the distinct tenant and organization identifiers from the batch.
4. Load source organizations in one repository query using both identifier sets.
5. Index the sources by `TenantScopedId`, preventing an organization from one tenant being compared with a same-named identifier in another tenant.
6. Compare each ticket's copied name with its source organization's current name.
7. Emit a `Mismatch` when the names differ.
8. Ignore a missing source organization. The implementation intentionally treats a retained ticket copy as valid when its source organization has been deleted.

Each mismatch includes the tenant, ticket identifier, source organization document identifier, and a human-readable difference message.

```mermaid
flowchart TD
    Views["Ticket organization views"] --> Filter["Keep views with organization IDs"]
    Filter --> Empty{{"Any referenced tickets?"}}
    Empty -->|"no"| Match["Return all match"]
    Empty -->|"yes"| Load["Load organizations by tenant and organization ID"]
    Load --> Index["Index sources by TenantScopedId"]
    Index --> Compare["Compare source and copied names"]
    Compare --> Missing{{"Source organization exists?"}}
    Missing -->|"no"| Ignore["Ignore deleted source"]
    Missing -->|"yes"| Equal{{"Names equal?"}}
    Equal -->|"yes"| Ignore
    Equal -->|"no"| Mismatch["Record mismatch"]
```

## Tenant Isolation and Data Consistency

Tenant identity is carried from the published record into update operations and reconciliation. Source organizations are indexed with `TenantScopedId`, combining `tenantId` and `organizationId`. This prevents cross-tenant collisions when organization identifiers are not globally unique.

The projection uses two consistency modes:

- **Eventual update:** published events update ticket copies after an organization change.
- **Repair and verification:** change counting, batch updates, and reconciliation detect and correct stale copies.

The source organization is authoritative for the name. A ticket copy that points to a deleted organization is not reported as a mismatch because the implementation preserves that copy by design.

## Dependency Collaboration

The module collaborates with the following abstractions supplied by the same upstream data library or its publishing API:

- `OrganizationRepository` loads source organizations for reconciliation.
- `TicketProjectionRepository` updates and counts denormalized ticket organization names.
- `AggregateSpec` defines the aggregate-to-event mapping contract.
- `Projection` defines incremental application, batching, projected view metadata, and reconciliation.
- `PublishedRecord` supplies tenant context and the organization event.
- `TenantScopedId` provides tenant-aware source lookup keys.
- `ReconciliationResult` and `Mismatch` communicate projection drift.

This repository consumes the implementation through the pinned `com.openframe.oss:openframe-data-mongo-sync:7.0.11` artifact; the source links above identify the upstream implementation rather than a duplicate local copy.

## Operational Considerations

- **Event schema:** Changes to `OrganizationEvent` affect consumers of the `events.organizations` payload and should be reviewed as public contract changes.
- **Null default flag:** A missing source `isDefault` value becomes `false` in the event.
- **Large tenants:** Use `countChanges` and `applyBatch` to bound work for organizations referenced by many tickets.
- **Logging:** Incremental application emits debug-level counts and tenant context, which helps diagnose propagation without introducing an application-level success response.
- **Deletion behavior:** Reconciliation does not flag tickets whose source organization no longer exists.
- **Repository atomicity:** The module delegates update semantics, pagination, and query behavior to the organization and ticket repository abstractions.

## Summary

The Organization Publishing Repositories module connects organization changes to ticket read models. `OrganizationAggregateSpec` defines the `organizations` aggregate and maps source documents into `OrganizationEvent` payloads. `OrganizationOnTicketsProjection` propagates names within tenant boundaries and supplies bounded repair and reconciliation operations. `TicketOrganizationView` keeps reconciliation efficient by exposing only the ticket fields required for consistency checks.
