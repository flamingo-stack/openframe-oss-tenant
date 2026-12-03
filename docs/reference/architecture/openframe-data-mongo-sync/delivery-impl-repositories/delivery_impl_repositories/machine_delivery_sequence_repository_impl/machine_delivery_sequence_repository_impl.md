# Machine Delivery Sequence Repository Implementation

## Purpose

The Machine Delivery Sequence Repository Implementation allocates monotonically increasing delivery sequence numbers per tenant. It is supplied by `com.openframe.oss:openframe-data-mongo-sync:7.0.11` in the OpenFrame OSS Library.

Source: [MachineDeliverySequenceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/MachineDeliverySequenceRepositoryImpl.java)

## Allocation Algorithm

The `next()` operation obtains the active tenant identifier from `TenantAwareRepositorySupport`, matches the sequence document by `_id`, and atomically increments its `value` field with MongoDB `findAndModify`. Upsert creates the document for a tenant's first allocation, and `returnNew` returns the incremented value.

```mermaid
sequenceDiagram
    participant Caller as Delivery Caller
    participant Repo as Sequence Repository
    participant Mongo as Tenant-Aware Mongo Template
    Caller->>Repo: next()
    Repo->>Mongo: Atomic findAndModify by tenant id
    Mongo-->>Repo: Updated sequence document
    Repo-->>Caller: New sequence value
```

## Guarantees and Boundaries

Concurrent callers for one tenant receive distinct values because the increment is a single MongoDB operation. Tenants use independent documents and therefore independent sequences. The implementation does not make sequence allocation transactional with a subsequent delivery write, so gaps are possible if a caller fails after allocation.

## Activation and Dependencies

The Spring repository is registered only when `openframe.tenant-isolation.enabled=true`. It depends on `TenantAwareMongoTemplate`, `TenantAwareRepositorySupport`, `MachineDeliverySequence`, and the `MachineDeliverySequenceRepository` contract. MongoDB connection, collection mapping, and tenant context configuration are provided by the surrounding application.