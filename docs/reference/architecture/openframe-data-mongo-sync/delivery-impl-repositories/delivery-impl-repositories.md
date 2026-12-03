# Delivery Impl Repositories

## Purpose

The Delivery Impl Repositories module provides the tenant-aware MongoDB persistence implementation for machine delivery state and delivery sequence allocation. It is supplied at runtime by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync:7.0.11`, rather than being implemented in this repository directly.

The module has two responsibilities:

- Persist and transition `MachineDelivery` records through pending, dispatched, acknowledged, completed, cancelled, failed, and rerun states.
- Allocate monotonically increasing delivery sequence numbers independently for each tenant.

## Architecture Overview

```mermaid
flowchart LR
    Service["Delivery Service"] --> DeliveryRepo["Custom Machine Delivery Repository"]
    Service --> SequenceRepo["Machine Delivery Sequence Repository"]
    DeliveryRepo --> TenantTemplate["Tenant-Aware Mongo Template"]
    SequenceRepo --> TenantTemplate
    TenantTemplate --> Mongo["MongoDB"]
    DeliveryRepo --> DeliveryCollection["Machine Delivery Documents"]
    SequenceRepo --> SequenceCollection["Tenant Sequence Documents"]
    DeliveryCollection --> Mongo
    SequenceCollection --> Mongo
```

Both implementations extend tenant-aware repository support and are enabled only when `openframe.tenant-isolation.enabled` is set to `true`. The tenant-aware template scopes persistence operations to the active tenant. The delivery repository additionally uses MongoDB primary reads for due-item sweeps and immediate status lookups, preventing replica lag from causing duplicate sends or stale acknowledgements.

## Components

The implementation is divided into the following focused components:

- [Machine Delivery Repository Implementation](delivery_impl_repositories/machine_delivery_repository_impl/machine_delivery_repository_impl.md) — performs tenant-scoped delivery queries, optimistic state transitions, rerun scheduling, and payload replacement.
- [Machine Delivery Sequence Repository Implementation](delivery_impl_repositories/machine_delivery_sequence_repository_impl/machine_delivery_sequence_repository_impl.md) — atomically increments a tenant-specific sequence document and returns the new value.

## Delivery Lifecycle

A delivery row is updated through guarded MongoDB operations. Each transition includes the expected status and either the dispatch timestamp or dispatch identifier, so a stale worker cannot overwrite a newer dispatch. Updates return success only when a document was modified.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Dispatched: publish
    Dispatched --> Acked: agent acknowledgement
    Dispatched --> Done: completion
    Acked --> Done: completion
    Dispatched --> Failed: failure
    Acked --> Failed: failure
    Pending --> Cancelled: cancellation
    Dispatched --> Cancelled: cancellation
    Acked --> Cancelled: cancellation
    Failed --> Pending: scheduled rerun
    Done --> Pending: scheduled rerun
    Cancelled --> Pending: scheduled rerun
```

A rerun resets attempt and error counters, increments the rerun count, clears terminal metadata, and returns the row to `PENDING`. The existing dispatch identifier is retained until the rerun is published, allowing late results from the prior run to be handled safely.

## Tenant Isolation and Consistency

The implementations are conditional components. They are active only when tenant isolation is enabled, which ensures that the repository behavior is aligned with the tenant-aware MongoDB infrastructure.

The delivery implementation favors correctness under concurrent workers:

- Due queries filter by status, delivery type, and due time, then sort oldest due items first.
- Due queries and immediate identifier lookups explicitly read from the primary to avoid secondary replication lag.
- Pending upserts use field-level `$set` operations and explicitly unset fields that must not survive a new dispatch.
- Sequence allocation uses one atomic increment with upsert and returns the incremented document.
- Dispatch identity, attempt count, and rerun number are included in transition predicates to reject stale updates.

## Runtime Dependencies

The module uses the following library-provided abstractions:

- `TenantAwareMongoTemplate` for MongoDB access within the active tenant scope.
- `TenantAwareRepositorySupport` for shared tenant context behavior.
- Delivery contracts such as `CustomMachineDeliveryRepository`, `MachineDeliverySequenceRepository`, `MachineDelivery`, `DeliveryStatus`, and `DeliveryType`.
- Spring Data MongoDB query and update APIs for atomic, targeted mutations.

The implementations are sourced from the OpenFrame OSS Library:

- [CustomMachineDeliveryRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/CustomMachineDeliveryRepositoryImpl.java)
- [MachineDeliverySequenceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/MachineDeliverySequenceRepositoryImpl.java)

## Operational Considerations

The delivery repository is designed for polling and asynchronous agent reporting. Callers should treat a `false` result from a transition method as a rejected or already-applied transition and reload the current row before deciding what to do next. Sequence values are tenant-local and should not be interpreted as globally unique across tenants.

For deployment and datasource configuration, refer to the platform configuration that enables tenant isolation and supplies MongoDB connectivity.