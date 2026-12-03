# Delivery Repositories

## Overview

The Delivery Repositories module provides the tenant-aware MongoDB persistence boundary for machine delivery work. It is supplied by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact and consumed by this repository's services at runtime through the pinned `com.openframe.oss:openframe-data-mongo-sync` dependency, version `7.0.11`.

The module persists three related concepts:

- **Machine delivery payloads**: stored delivery bodies that may need to be read immediately after another pod writes them.
- **Machine deliveries**: delivery records associated with a machine and dispatch identifier.
- **Machine delivery rollouts**: rollout-level state, including status, sequence, cursor, and dispatched-item counts.

All three repositories are tenant-aware. This keeps delivery data within the tenant context established by the shared MongoDB data layer rather than exposing an unscoped persistence interface.

## Architecture Overview

The module is a small adapter layer over Spring Data MongoDB. Each repository extends `MongoRepository` for its document type and identifier type. The interfaces add delivery-specific queries where the workflow needs stronger consistency or atomic state transitions.

```mermaid
flowchart LR
    Service["Delivery Workflow Services"] --> Repositories["Delivery Repositories"]
    Repositories --> PayloadRepo["Machine Delivery Payload Repository"]
    Repositories --> DeliveryRepo["Machine Delivery Repository"]
    Repositories --> RolloutRepo["Machine Delivery Rollout Repository"]
    PayloadRepo --> Mongo["Tenant-Aware MongoDB"]
    DeliveryRepo --> Mongo
    RolloutRepo --> Mongo
    Library["OpenFrame OSS Library"] -.-> Repositories
```

The implementation is intentionally interface-driven. Spring Data generates the basic CRUD operations, while repository method declarations express the delivery workflow's required lookup and update semantics.

## Repository Components

### Machine Delivery Payload Repository

`MachineDeliveryPayloadRepository` manages `MachineDeliveryPayload` documents using a string identifier. In addition to the standard `MongoRepository` operations, it defines `findHeldById(String id)`.

The lookup is explicitly annotated with MongoDB read preference `primary`. The delivery sweep can read a payload milliseconds after another pod has written it, so reading from the primary avoids observing a stale secondary replica. The method returns `Optional<MachineDeliveryPayload>`, allowing callers to handle a missing payload without relying on null values.

Source: [MachineDeliveryPayloadRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryPayloadRepository.java)

### Machine Delivery Repository

`MachineDeliveryRepository` manages `MachineDelivery` documents with string identifiers. It combines standard MongoDB repository operations with the custom delivery repository contract through `CustomMachineDeliveryRepository`.

The repository also defines `existsByIdAndDispatchId(String id, String dispatchId)`. Spring Data derives this existence query from the method name, allowing the workflow to verify that a delivery record belongs to the expected dispatch without loading the complete document.

Source: [MachineDeliveryRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryRepository.java)

### Machine Delivery Rollout Repository

`MachineDeliveryRolloutRepository` manages `MachineDeliveryRollout` documents and exposes rollout-state operations in addition to standard CRUD behavior.

The repository provides three workflow-specific operations:

- `findByStatus(DeliveryRolloutStatus status)` finds all rollouts in a given lifecycle state.
- `advance(String id, int sequence, String cursor, int dispatched)` updates the cursor and increments the dispatched count for the rollout identified by both its ID and sequence.
- `finish(String id, int sequence, int dispatched)` marks the matching rollout as `DONE` and increments its dispatched count.

Both mutation methods use an `_id` and `sequence` predicate. This prevents a batch read from an older rollout sequence from updating a newer rollout that happens to reuse the same identifier. The updates are expressed with MongoDB's `$set` and `$inc` operators and return the number of affected documents, allowing the caller to detect whether the expected rollout version was updated.

Source: [MachineDeliveryRolloutRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryRolloutRepository.java)

## Data Flow

A typical rollout interaction separates payload retrieval from rollout cursor advancement. Payload reads use the primary when immediate read-after-write behavior is required. Rollout progress is advanced using a sequence-qualified atomic update, which protects the cursor from concurrent or stale workers.

```mermaid
sequenceDiagram
    participant Worker as "Delivery Worker"
    participant Payload as "Payload Repository"
    participant Rollout as "Rollout Repository"
    participant Mongo as "MongoDB Primary"

    Worker->>Payload: Read held payload by ID
    Payload->>Mongo: Primary-preference lookup
    Mongo-->>Payload: Optional payload
    Payload-->>Worker: Payload or empty result
    Worker->>Rollout: Advance rollout ID and sequence
    Rollout->>Mongo: Set cursor and increment dispatched count
    Mongo-->>Rollout: Updated document count
    Rollout-->>Worker: Update result
    Worker->>Rollout: Finish rollout ID and sequence
    Rollout->>Mongo: Set status to DONE and increment count
    Mongo-->>Rollout: Updated document count
```

## Consistency and Concurrency Semantics

### Tenant Isolation

Each repository is marked with the shared tenant-aware repository annotation. The annotation integrates these interfaces with the data layer's tenant isolation behavior. Repository consumers should therefore execute within the correct tenant context and should not treat the repository as a global cross-tenant store.

### Primary Read for Held Payloads

`findHeldById` uses the primary read preference deliberately. This is a targeted consistency choice rather than a general requirement for every repository operation: the payload sweep needs the body written by another pod to be visible immediately.

### Sequence-Qualified Rollout Updates

Rollout updates require both the rollout ID and sequence. The sequence acts as a version boundary between rollout instances. If the predicate does not match, the returned update count can indicate that the worker's previously read rollout is no longer current.

### Atomic Counters and State Changes

`advance` combines cursor replacement with a dispatched-count increment in one MongoDB update. `finish` combines the terminal `DONE` status with the final dispatched-count increment. Using `$set` and `$inc` avoids a read-modify-write cycle in the repository interface and reduces the opportunity for concurrent workers to overwrite one another's progress.

## Integration Boundaries

The module depends on shared library infrastructure rather than defining document classes or tenant resolution itself. Its direct boundaries are:

- **Delivery document model**: `MachineDeliveryPayload`, `MachineDelivery`, `MachineDeliveryRollout`, and `DeliveryRolloutStatus` provide the persisted types and rollout status values.
- **Tenant-aware persistence**: `TenantAwareRepository` and the `@TenantAwareRepository` annotation establish the repository's tenant-scoped behavior.
- **Spring Data MongoDB**: `MongoRepository`, `@Query`, `@Update`, `@ReadPreference`, and derived-query conventions provide CRUD, lookup, and atomic update execution.
- **Custom delivery persistence**: `MachineDeliveryRepository` extends `CustomMachineDeliveryRepository`, allowing the delivery aggregate to expose additional custom behavior implemented elsewhere in the data module.

The repository interfaces do not define transport endpoints, scheduling, rollout policy, or payload generation. Those responsibilities belong to the services that call them and to the delivery document and workflow layers assembled by the OpenFrame OSS Library.

## Operational Considerations

- Use the tenant context expected by the shared data layer before invoking any repository method.
- Treat an empty result from `findHeldById` as a normal missing-payload outcome that requires workflow-specific handling.
- Check the affected-document count from `advance` and `finish` when the caller must distinguish a successful sequence-qualified update from a stale or missing rollout.
- Preserve the sequence predicate when adding rollout mutations. Updating by ID alone could allow an older worker to modify a newer rollout.
- Keep the primary read preference on immediate post-write payload lookups unless the consistency requirement has been deliberately changed.

## Dependency and Delivery Context

The repositories are part of the service's OpenFrame OSS Library integration. The library artifact is consumed at version `7.0.11`, while this repository publishes the service components and deploys them through its tenant platform manifests. The repository layer itself does not publish an independent runtime endpoint; it is packaged into the applications that perform delivery processing.

For the broader deployment topology, refer to the platform's deployment documentation. This module's verified source implementation is maintained in the OpenFrame OSS Library at the links included in each component section.
