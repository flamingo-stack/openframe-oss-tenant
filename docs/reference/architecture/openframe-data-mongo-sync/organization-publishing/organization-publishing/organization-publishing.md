# Organization Publishing

## Component Reference

Organization Publishing is implemented in the upstream `openframe-data-mongo-sync` artifact from OpenFrame OSS Library. The four components below form one publication and projection pipeline.

## Organization Aggregate Specification

`OrganizationAggregateSpec` is a Spring component implementing `AggregateSpec<Organization, OrganizationEvent>`. It registers the aggregate type as `organizations` and converts an organization document into an `OrganizationEvent`.

The mapping copies the organization ID, name, and status. It normalizes a nullable source default flag to a non-null Boolean. The Boolean type is intentional: it preserves the serialized property name `isDefault` instead of allowing JavaBean naming to expose `default`.

The specification also returns `OrganizationOnTicketsProjection` as its projection list, connecting event publication to ticket read-model maintenance.

Source: [OrganizationAggregateSpec.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationAggregateSpec.java).

## Organization Event

`OrganizationEvent` implements `PublishedEvent` and is the public payload for the `organizations` aggregate stream. Its fields are:

| Field | Meaning |
| --- | --- |
| `organizationId` | Organization identifier within the tenant context. |
| `name` | Organization name copied to related tickets. |
| `isDefault` | Whether the organization is the tenant default. |
| `status` | Current `OrganizationStatus` value. |

The class provides builder, getter, setter, no-argument, and all-argument support through Lombok annotations. Because the event is a published contract, field names and serialized types should be treated as compatibility-sensitive.

Source: [OrganizationEvent.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationEvent.java).

## Organization-on-Tickets Projection

`OrganizationOnTicketsProjection` implements `Projection<OrganizationEvent, TicketOrganizationView>` and is registered as `organization-on-tickets`. It coordinates two repositories:

- `OrganizationRepository` reads current source organizations during reconciliation.
- `TicketProjectionRepository` updates and counts copied organization names on tickets.

### Apply Operations

The projection extracts tenant ID, organization ID, and organization name from each `PublishedRecord`. It supports:

- `apply`, which updates all matching tickets in one repository operation.
- `countChanges`, which counts tickets needing an update, bounded by a caller-provided limit.
- `applyBatch`, which performs cursor-style work using `lastId` and `batchSize`.

The single-record path logs the projection name, organization ID, updated ticket count, and tenant ID at debug level.

### Reconciliation Algorithm

Reconciliation ignores ticket views without an organization ID. For the remaining views, it gathers distinct tenant and organization IDs and performs one source lookup. The results are indexed by `TenantScopedId`, preventing same-named organization IDs in different tenants from colliding.

A source and copied name that are equal produce no mismatch. A differing name produces a `Mismatch` containing the tenant ID, ticket ID, source organization database ID, and a diagnostic message. If the source organization no longer exists, the view also produces no mismatch because the copied ticket value is retained after source deletion.

Source: [OrganizationOnTicketsProjection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationOnTicketsProjection.java).

## Ticket Organization View

`TicketOrganizationView` is a small read model used by reconciliation. It contains:

- `id`, the ticket identifier.
- `tenantId`, the tenant boundary.
- `organizationId`, the source organization identifier.
- `organizationName`, the copied value stored on the ticket.

It is annotated with `@Id` on the ticket ID and uses Lombok data and constructor annotations. Keeping this view narrow reduces the amount of ticket data read by reconciliation jobs.

Source: [TicketOrganizationView.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/TicketOrganizationView.java).

## Component Interaction

```mermaid
flowchart TD
    Spec["OrganizationAggregateSpec"] --> Event["OrganizationEvent"]
    Event --> Projection["OrganizationOnTicketsProjection"]
    Projection --> Update["TicketProjectionRepository updates"]
    Projection --> Source["OrganizationRepository lookup"]
    Source --> View["TicketOrganizationView comparison"]
    View --> Result["ReconciliationResult"]
```

## Compatibility Invariants

- Keep the aggregate type `organizations` stable.
- Preserve the `isDefault` serialized field name.
- Keep tenant ID in update and reconciliation operations.
- Change the ticket view and repository projections together.
- Preserve batch cursor semantics.
- Treat deleted source organizations as non-mismatches unless deletion policy changes.
