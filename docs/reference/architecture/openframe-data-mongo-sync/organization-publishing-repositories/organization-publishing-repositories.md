# Organization Publishing Repositories

## Purpose

The Organization Publishing Repositories module publishes organization changes as tenant-scoped aggregate events and keeps denormalized organization names on ticket records synchronized. It is implemented by the `openframe-data-mongo-sync` artifact from the OpenFrame OSS Library, which the OpenFrame OSS Tenant service pins at version `7.0.11`.

The module has two responsibilities:

- Convert an `Organization` document into the public `OrganizationEvent` representation used by the publishing framework.
- Project organization-name changes onto tickets, with incremental updates, batch updates, and reconciliation support.

The module does not define the organization persistence model or the ticket persistence model. It coordinates those existing data and repository abstractions through the publishing framework.

## Module Position

The module is located under `openframe-data-mongo-sync` in the OpenFrame OSS Library:

- Artifact: `com.openframe.oss:openframe-data-mongo-sync`
- Pinned version consumed by OpenFrame OSS Tenant: `7.0.11`
- Java package: `com.openframe.data.repository.organization.publishing`
- Aggregate type: `organizations`
- Projection name: `organization-on-tickets`

The source implementation is supplied by the library rather than defined in the tenant repository:

- [OrganizationAggregateSpec](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationAggregateSpec.java)
- [OrganizationEvent](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationEvent.java)
- [OrganizationOnTicketsProjection](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationOnTicketsProjection.java)
- [TicketOrganizationView](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/TicketOrganizationView.java)

## Architecture Overview

```mermaid
flowchart LR
    Organization["Organization document"] --> Aggregate["OrganizationAggregateSpec"]
    Aggregate --> Event["OrganizationEvent"]
    Event --> Publisher["Publishing framework"]
    Publisher --> Projection["OrganizationOnTicketsProjection"]
    Projection --> TicketRepository["TicketProjectionRepository"]
    TicketRepository --> Ticket["Ticket organizationName field"]
    Projection --> TicketView["TicketOrganizationView"]
    TicketView --> Reconcile["Reconciliation result"]
    Reconcile --> OrganizationRepository["OrganizationRepository"]
```

`OrganizationAggregateSpec` is the aggregate boundary. It declares the aggregate type, maps source documents to events, and registers the ticket projection. The publishing framework delivers the resulting event to `OrganizationOnTicketsProjection`. The projection updates ticket denormalized state and can later compare that state with the organization source of truth.

## Components

### Organization Aggregate Specification

`OrganizationAggregateSpec` implements `AggregateSpec<Organization, OrganizationEvent>` and is registered as a Spring component. It provides the publishing framework with the organization aggregate contract.

Its behavior is:

1. Return `organizations` from `getType()` as the aggregate type.
2. Convert an `Organization` document into an `OrganizationEvent` in `toEvent(...)`.
3. Register `OrganizationOnTicketsProjection` from `projections()`.

The event mapping copies the following fields:

| Source field | Event field | Notes |
| --- | --- | --- |
| `organizationId` | `organizationId` | Preserves the organization business identifier. |
| `name` | `name` | Used to update the denormalized ticket name. |
| `isDefault` | `isDefault` | Normalized to a non-null Boolean value. |
| `status` | `status` | Preserves the source organization status. |

The source `isDefault` value is read with `Boolean.TRUE.equals(...)`. Consequently, both `false` and a missing source value produce `false` in the event, while `true` produces `true`.

### Organization Event

`OrganizationEvent` implements `PublishedEvent` and is the payload exposed to consumers of the `events.organizations` aggregate stream. It is a Lombok data and builder object with no persistence behavior.

Its public fields are:

- `organizationId`: organization business identifier.
- `name`: current organization name.
- `isDefault`: Boolean flag indicating whether the organization is the default organization.
- `status`: the source `OrganizationStatus` value.

The field is deliberately declared as `Boolean`, not primitive `boolean`. This preserves the serialized property name `isDefault`; a primitive getter could otherwise be interpreted by Jackson as a property named `default`.

The class comment describes the event shape as a proposal while the public event contract is being finalized. Consumers should therefore treat field additions and contract stabilization as compatibility-sensitive changes.

### Organization-on-Tickets Projection

`OrganizationOnTicketsProjection` implements `Projection<OrganizationEvent, TicketOrganizationView>`. It is responsible for copying the organization name into tickets and validating the copy.

The projection uses two collaborators:

- `OrganizationRepository` to read organization source records during reconciliation.
- `TicketProjectionRepository` to update, count, and batch-update ticket projections.

The projection declares:

- Name: `organization-on-tickets`
- Source event: `OrganizationEvent`
- Projected class: `Ticket`
- Projected view class: `TicketOrganizationView`

#### Single-Record Application

`apply(...)` reads the tenant ID and organization ID from the published record, then calls `TicketProjectionRepository.updateOrganizationName(...)` with the new organization name. It logs the number of updated tickets together with the tenant and organization identifiers.

This operation is tenant-scoped. The tenant ID is taken from the published record rather than from the event payload, preventing the event DTO from being the sole source of tenancy context.

#### Change Counting

`countChanges(...)` calls `countTicketsToUpdateOrganizationName(...)` with the tenant, organization, current name, and caller-provided limit. This allows the publishing framework to determine whether work remains without applying the update first.

#### Batch Application

`applyBatch(...)` calls `updateOrganizationNameBatch(...)` with a `lastId` cursor and `batchSize`. It returns the repository-provided next cursor, allowing large tenant data sets to be processed incrementally instead of in one unbounded operation.

#### Reconciliation

`reconcile(...)` checks whether ticket copies agree with their organization source records:

1. Ignore ticket views without an `organizationId`.
2. Return an all-match result when no ticket has an organization reference.
3. Collect tenant IDs and organization IDs from the remaining ticket views.
4. Load matching organizations in one repository query.
5. Compare each ticket's `organizationName` with the source organization's `name`.
6. Return a `Mismatch` for each differing copy.

The reconciliation key is `TenantScopedId(tenantId, organizationId)`, which prevents organizations with the same business identifier in different tenants from being mixed. A missing source organization is not reported as a mismatch because the copied ticket value is intentionally retained when its source is deleted.

### Ticket Organization View

`TicketOrganizationView` is a narrow read model used by reconciliation. It contains only the ticket fields needed for comparison:

- `id`: ticket identifier.
- `tenantId`: tenant scope.
- `organizationId`: associated organization identifier.
- `organizationName`: denormalized organization name stored on the ticket.

The view is annotated with Spring Data's `@Id` on `id`. It is not the complete ticket document and should not be used as a replacement for the ticket domain model.

## Event And Projection Flow

```mermaid
sequenceDiagram
    participant Source as "Organization source"
    participant Spec as "OrganizationAggregateSpec"
    participant Bus as "Publishing framework"
    participant Projection as "OrganizationOnTicketsProjection"
    participant Tickets as "TicketProjectionRepository"

    Source->>Spec: Organization changes
    Spec->>Spec: Map document to OrganizationEvent
    Spec->>Bus: Publish organizations event
    Bus->>Projection: Deliver tenant-scoped record
    Projection->>Tickets: Update matching ticket names
    Tickets-->>Projection: Return updated count
    Projection-->>Bus: Complete projection
```

The event contains the organization identity and current name. The tenant scope travels with the published record, while the projection uses the event's organization ID and name to identify and update ticket copies.

## Reconciliation Flow

```mermaid
flowchart TD
    Start["Published ticket views"] --> Filter["Keep views with organizationId"]
    Filter --> Empty{"Any views remain?"}
    Empty -->|"No"| Match["Return all-match result"]
    Empty -->|"Yes"| Keys["Collect tenant and organization IDs"]
    Keys --> Load["Load organizations in one query"]
    Load --> Compare["Compare source names with copied names"]
    Compare --> Missing["Source organization missing"]
    Compare --> Same["Names equal"]
    Compare --> Different["Names differ"]
    Missing --> Ignore["Ignore deleted source"]
    Same --> Ignore
    Different --> Mismatch["Create reconciliation mismatch"]
```

Reconciliation is intentionally asymmetric: it repairs or reports stale copies when the source exists, but it does not flag a ticket merely because its source organization was deleted.

## Data And Consistency Model

The module maintains a denormalized field rather than replacing ticket organization references. The organization record remains the source of truth for the organization name. Tickets retain a copied `organizationName` value for efficient ticket reads.

This produces two consistency paths:

- **Forward propagation:** organization events update ticket copies through `apply(...)` or `applyBatch(...)`.
- **Verification:** reconciliation compares ticket copies with organization records and reports differences through `ReconciliationResult`.

The projection's batch API and change-count API support bounded work. The reconciliation query also batches source lookup by tenant and organization identifiers, avoiding one organization query per ticket.

## Failure And Edge Cases

- A null organization `isDefault` value becomes `false` in the published event.
- Tickets without an organization ID are excluded from reconciliation.
- A deleted organization does not create a mismatch for retained ticket copies.
- Duplicate organization IDs across tenants remain isolated through `TenantScopedId`.
- A name mismatch produces a `Mismatch` containing the tenant ID, ticket ID, source organization database ID, and a human-readable difference message.
- The module logs update counts at debug level, so operational visibility depends on the application's logging configuration.

## Extension And Maintenance Guidance

Changes to this module should preserve the boundaries between the event contract, projection mechanics, and reconciliation view:

- Add public event fields only with awareness that `OrganizationEvent` is consumed from an event stream.
- Keep tenant context explicit in projection repository calls.
- Preserve cursor semantics in `applyBatch(...)`; callers rely on the returned `lastId` value to continue processing.
- Keep reconciliation queries tenant-aware and bulk-oriented.
- Update both the projection and `TicketOrganizationView` if the denormalized ticket field changes.
- Treat serialization behavior of `isDefault` as part of the event contract.

## Summary

Organization Publishing Repositories is a focused publishing and projection module. It transforms organization documents into `organizations` events, propagates organization names to ticket records, and detects stale denormalized values without treating deleted source organizations as mismatches. Its four components form one cohesive pipeline: aggregate specification, event payload, ticket projection, and reconciliation read model.