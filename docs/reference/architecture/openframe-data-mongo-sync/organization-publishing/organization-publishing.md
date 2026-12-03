# Organization Publishing

## Purpose

The Organization Publishing module defines how organization changes are represented as published events and propagated to denormalized ticket data. It is supplied by the `openframe-data-mongo-sync` artifact from OpenFrame OSS Library and is consumed by this tenant service at version `7.0.11`.

The module has four core components:

- `OrganizationAggregateSpec` adapts an organization document to the published aggregate contract.
- `OrganizationEvent` is the event payload exposed on the `organizations` aggregate stream.
- `OrganizationOnTicketsProjection` copies organization names into ticket records and supports reconciliation.
- `TicketOrganizationView` is the minimal ticket projection used during reconciliation.

Component behavior is summarized in this document, with authoritative source links provided in the architecture section.


For the component-level reference, see [Organization Publishing Components](organization-publishing/organization-publishing.md).

## Architecture Overview

Organization Publishing separates the source organization document from the ticket-side read model. The aggregate specification creates an event from the source organization, while the projection updates tickets that retain a copied organization name.

```mermaid
flowchart LR
    Organization["Organization document"] --> Aggregate["OrganizationAggregateSpec"]
    Aggregate --> Event["OrganizationEvent"]
    Event --> Stream["organizations event stream"]
    Stream --> Projection["OrganizationOnTicketsProjection"]
    Projection --> Tickets["Ticket projection repository"]
    Tickets --> TicketView["TicketOrganizationView"]
    TicketView --> Reconcile["Reconciliation result"]
    Organization --> Reconcile
```

The implementation is part of the upstream OpenFrame OSS Library rather than source-local application code. The authoritative source files are:

- [OrganizationAggregateSpec.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationAggregateSpec.java)
- [OrganizationEvent.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationEvent.java)
- [OrganizationOnTicketsProjection.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/OrganizationOnTicketsProjection.java)
- [TicketOrganizationView.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/organization/publishing/TicketOrganizationView.java)

## Event Publication

`OrganizationAggregateSpec` is a Spring component implementing `AggregateSpec<Organization, OrganizationEvent>`. Its aggregate type is the constant `organizations`. For each organization, it publishes:

- `organizationId`, identifying the organization in the tenant scope.
- `name`, the value copied to related tickets.
- `isDefault`, normalized to a non-null Boolean.
- `status`, preserving the source organization status.

The event implements `PublishedEvent`, so it can travel through the common publishing infrastructure. The explicit Boolean representation preserves the JSON field name `isDefault`; using a primitive boolean would risk Jackson exposing the property as `default`.

## Ticket Projection Flow

The `OrganizationOnTicketsProjection` is registered under the name `organization-on-tickets`. It receives a tenant-scoped published event and uses the organization identifier and name to update ticket records.

```mermaid
sequenceDiagram
    participant Source as "Organization source"
    participant Aggregate as "Aggregate specification"
    participant Publisher as "Publishing infrastructure"
    participant Projection as "Ticket projection"
    participant Tickets as "Ticket repository"

    Source->>Aggregate: Organization changed
    Aggregate->>Publisher: OrganizationEvent
    Publisher->>Projection: PublishedRecord with tenant
    Projection->>Tickets: Update organization name
    Tickets-->>Projection: Number of updated tickets
    Projection-->>Publisher: Projection applied
```

The projection supports three operational modes:

1. **Single-record application** updates matching tickets immediately.
2. **Change counting** counts tickets whose copied name differs, up to a supplied limit.
3. **Batch application** updates tickets incrementally using a last identifier and batch size.

These operations delegate persistence to `TicketProjectionRepository`, keeping query and update details outside the projection itself.

## Reconciliation

Reconciliation checks whether ticket-side organization names still match the current organization source. `TicketOrganizationView` deliberately contains only the fields required by the reconciliation job: ticket ID, tenant ID, organization ID, and copied organization name.

The reconciliation algorithm is:

1. Ignore ticket views without an organization ID.
2. Load organizations for all tenant and organization IDs in the batch.
3. Match each ticket to its organization with a `TenantScopedId` pair.
4. Return no mismatch when the source organization is absent, because the copied value is intentionally retained after source deletion.
5. Return no mismatch when source and copied names are equal.
6. Emit a mismatch when the names differ, identifying the tenant, ticket, and source organization.

```mermaid
flowchart TD
    Start["Projected ticket views"] --> Filter["Keep views with organization ID"]
    Filter --> Load["Load organizations by tenant and organization IDs"]
    Load --> Match["Match by TenantScopedId"]
    Match --> Exists{"Source exists?"}
    Exists -->|"No"| Ignore["Ignore deleted source"]
    Exists -->|"Yes"| Compare["Compare source and copied names"]
    Compare --> Equal{"Names equal?"}
    Equal -->|"Yes"| Valid["No mismatch"]
    Equal -->|"No"| Report["Create mismatch"]
```

## Data Ownership and Boundaries

The organization document remains the source of truth for organization identity, name, default status, and status. Tickets retain a copied organization name for query and display scenarios. The projection therefore provides eventual consistency between the two representations rather than replacing the organization source.

Tenant isolation is enforced by carrying the tenant ID from `PublishedRecord` into updates and by using tenant-plus-organization pairs during reconciliation. This prevents an organization identifier reused in another tenant from being treated as the same source.

## Integration Notes

The module depends on shared publishing contracts from the OpenFrame OSS Library, including aggregate specifications, published events, projections, published records, reconciliation results, and tenant-scoped identifiers. It also integrates with the organization repository for source reads and the ticket projection repository for ticket updates.

The module does not define HTTP endpoints, command-line behavior, or deployment resources. Its runtime role is persistence-side event publication and read-model maintenance within the MongoDB synchronization layer.

## Operational Considerations

### Performance

- Ticket updates are delegated to repository operations rather than performed in application memory.
- Change counting accepts a limit so callers can determine whether bounded work remains.
- Batch application uses a last identifier and batch size, allowing large updates to proceed incrementally.
- Reconciliation loads organizations for a batch in one query and indexes them by `TenantScopedId`.
- `TicketOrganizationView` contains only the four fields required for reconciliation.

### Logging

After a single-record projection update, the projection writes a debug message containing the projection name, organization identifier, number of tickets updated, and tenant identifier. The event payload itself is not logged by this component.

### Failure And Delivery Boundaries

The module does not define event transport, retries, transactions, or scheduling. Those behaviors belong to the shared publishing infrastructure and repository implementations. This module supplies the aggregate contract, event payload, projection operations, and reconciliation rules used by that infrastructure.

## Maintenance Invariants

When changing Organization Publishing, preserve these invariants:

1. Keep the aggregate type `organizations` stable unless all consumers are migrated together.
2. Include the tenant identifier in every ticket update and reconciliation key.
3. Keep `isDefault` as a `Boolean` when the serialized field must remain `isDefault`.
4. Update `TicketOrganizationView` and the corresponding repository queries together when reconciliation fields change.
5. Preserve cursor semantics for batch updates.
6. Treat a missing source organization as non-mismatching unless deletion semantics are intentionally changed.
7. Add new event fields to both the organization-to-event mapping and the event contract.

## Summary

Organization Publishing is the event and denormalized-ticket consistency layer for organizations. It maps organization documents to tenant-scoped events, propagates organization names to tickets, supports bounded batch processing, and detects source-versus-copy drift without treating deleted organizations as mismatches.
