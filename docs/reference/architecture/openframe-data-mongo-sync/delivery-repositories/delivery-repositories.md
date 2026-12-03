# Delivery Repositories

## Purpose

The Delivery Repositories module is the MongoDB persistence boundary for machine-directed delivery workflows in OpenFrame. It is supplied by the `com.openframe.oss:openframe-data-mongo-sync` artifact from OpenFrame OSS Library, pinned by this repository at version `7.0.11`.

The module stores and updates four related concerns:

- Delivery records for work addressed to a machine.
- Separately stored delivery payload bodies.
- Rollout batches and their progress cursors.
- Tenant-scoped sequence values used to create ordered delivery numbers.

The repositories combine Spring Data MongoDB interfaces with tenant-aware custom implementations. State transitions are guarded by status, dispatch identity, timestamps, rerun counts, and sequence values so that delayed acknowledgements, concurrent pods, replica lag, and newer delivery decisions do not overwrite newer state.

## Source Artifact

All five core components documented here come from the OpenFrame OSS Library source artifact:

- [MachineDeliveryPayloadRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryPayloadRepository.java)
- [MachineDeliveryRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryRepository.java)
- [MachineDeliveryRolloutRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryRolloutRepository.java)
- [CustomMachineDeliveryRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/CustomMachineDeliveryRepositoryImpl.java)
- [MachineDeliverySequenceRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/MachineDeliverySequenceRepositoryImpl.java)

## Architecture Overview

The module uses standard repositories for basic persistence and custom MongoDB operations for concurrency-sensitive transitions.

```mermaid
flowchart LR
    Caller["Delivery workflow caller"] --> Delivery["Machine delivery repository"]
    Caller --> Payload["Machine delivery payload repository"]
    Caller --> Rollout["Machine delivery rollout repository"]
    Caller --> Sequence["Machine delivery sequence repository"]
    Delivery --> Custom["Custom delivery operations"]
    Custom --> Mongo["Tenant-aware MongoDB"]
    Payload --> Mongo
    Rollout --> Mongo
    Sequence --> Mongo
```

### Repository Responsibilities

| Repository | Persistence responsibility | Important behavior |
|---|---|---|
| `MachineDeliveryRepository` | Stores individual machine delivery rows | Exposes Spring Data persistence, custom delivery operations, and dispatch-identity existence checks |
| `MachineDeliveryPayloadRepository` | Stores delivery bodies separately from delivery state | Reads held payloads from the primary MongoDB node |
| `MachineDeliveryRolloutRepository` | Stores rollout-level progress | Filters by rollout status and conditionally advances or finishes a specific sequence |
| `CustomMachineDeliveryRepositoryImpl` | Implements delivery scheduling and state transitions | Uses tenant-scoped atomic updates and guards transitions against stale callers |
| `MachineDeliverySequenceRepositoryImpl` | Allocates tenant-local sequence numbers | Uses one atomic MongoDB increment with upsert and returns the new value |

## Delivery Data Model

The exact document classes are supplied by the same library artifact. The repository APIs reveal the operational fields that participate in delivery coordination:

- Identity: delivery ID, tenant ID, payload ID, dispatch ID, and rollout sequence.
- Scheduling: due time, dispatch time, acknowledgement time, finish time, and expiry time.
- State: pending, acknowledged, done, cancelled, or failed delivery status.
- Reliability counters: attempts, errors, and reruns.
- Failure information: structured failure details and an optional error message.
- Offline behavior: the machine's offline policy and reconnect window.
- Payload content: a separately persisted payload body that can be unset when a delivery closes or is replaced.

The repository implementation writes fields individually rather than replacing a complete document. This preserves tenant-scoping fields and makes explicit unsets possible when a previous dispatch left fields that no longer apply.

## Delivery State Flow

The custom repository provides guarded transitions rather than unrestricted document mutation. A transition only applies when the row still matches the caller's expected status and dispatch context.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PENDING: postpone or republish
    PENDING --> ACKED: mark acknowledged
    PENDING --> DONE: mark done
    PENDING --> CANCELLED: cancel
    PENDING --> FAILED: fail
    ACKED --> DONE: mark done
    ACKED --> FAILED: fail
    PENDING --> PENDING: schedule rerun
    DONE --> [*]
    CANCELLED --> [*]
    FAILED --> [*]
```

### Due Delivery Selection

`CustomMachineDeliveryRepositoryImpl` supports three due-item queries:

1. Due rows for one delivery status.
2. Due rows for one status and an included set of delivery types.
3. Due rows for one status while excluding a set of delivery types.

Each query filters by a due timestamp before the supplied cutoff, orders from oldest due time to newest, applies a caller-provided limit, and reads from the primary node. Primary reads are intentional: a secondary that is behind could make a row appear due after another pod has already resent it.

## Concurrency and Stale-Write Protection

### Dispatch Identity Guards

Updates such as acknowledgement, completion, cancellation, failure, postponement, and rerun scheduling include both an allowed source-status set and a dispatch discriminator. The discriminator is either the dispatch timestamp or dispatch ID, depending on the operation.

This means a delayed response from an earlier dispatch cannot close or reschedule a newer dispatch of the same delivery row. The update returns a boolean based on whether a document was modified, allowing callers to treat a non-match as a stale or already-consumed event.

### Monotonic Pending Upserts

`upsertPending` writes a pending delivery only when the existing row has no sequence or has an older sequence. A newer sequence outranks an older decision, so a rollout cannot replace a force or other newer delivery decision.

The operation:

- Adds the current tenant ID explicitly.
- Clears payload JSON and terminal fields that belong to an earlier dispatch.
- Writes the incoming delivery fields with `$set` operations.
- Uses an upsert for the normal path.
- Retries with `updateFirst` after a duplicate-key race to distinguish a newly inserted row from a newer row that must remain untouched.

### Reruns

A scheduled rerun returns a delivery to `PENDING`, resets attempts and errors, increments the rerun count, updates the due time, and clears acknowledgement, completion, and failure fields. The existing dispatch ID remains until the rerun is published. This preserves the ability to correlate a late completion from the previous run while preventing an unpublished rerun from being treated as an active dispatch.

`markRerunPublished` changes the dispatch ID only when the row still represents the expected pre-publication run and has zero attempts. The first publication of the rerun then becomes attempt one.

### Payload Replacement

`replacePayload` changes the payload ID and next dispatch ID only for the dispatch observed by the caller. It clears the materialized payload JSON so the replacement body can be loaded again, and it optionally moves offline behavior and reconnect-window settings with the new body.

## Payload Repository

`MachineDeliveryPayloadRepository` is a tenant-aware Spring Data MongoDB repository for `MachineDeliveryPayload` documents. Its `findHeldById` query explicitly uses the primary read preference.

The primary read is required because a sweep may write or hold a payload in one pod and read it milliseconds later in another pod. Reading from a lagging secondary could incorrectly report the payload as absent or stale.

## Rollout Repository

`MachineDeliveryRolloutRepository` manages rollout-level coordination:

- `findByStatus` locates rollout batches in a selected lifecycle status.
- `advance` updates the cursor and increments the dispatched count.
- `finish` sets the rollout status to `DONE` and increments the dispatched count.

Both mutation methods filter on rollout ID and sequence. The sequence is important because a newer rollout can reuse the same ID while maintaining an independent cursor. A mutation from an older batch therefore cannot advance or finish the newer batch.

```mermaid
sequenceDiagram
    participant Scheduler
    participant RolloutRepo as "Rollout repository"
    participant DeliveryRepo as "Delivery repository"
    participant Mongo as "Tenant-aware MongoDB"

    Scheduler->>RolloutRepo: Read rollout by status
    RolloutRepo->>Mongo: Find active rollout
    Mongo-->>RolloutRepo: Rollout with sequence and cursor
    Scheduler->>DeliveryRepo: Read due deliveries
    DeliveryRepo->>Mongo: Primary read ordered by due time
    Mongo-->>DeliveryRepo: Bounded delivery batch
    Scheduler->>RolloutRepo: Advance ID and sequence
    RolloutRepo->>Mongo: Set cursor and increment dispatched
    Mongo-->>RolloutRepo: Modified count
```

## Tenant Isolation

The repositories are designed for tenant-isolated MongoDB access:

- Repository interfaces are marked with the library's tenant-aware repository annotation where applicable.
- Custom implementations extend tenant-aware repository support.
- Tenant-aware MongoDB operations inject the current tenant into queries and updates for tenant-scoped document types.
- The delivery upsert explicitly sets `tenantId` because it uses a conditional filter and field-level update.
- Sequence documents use the current tenant ID as their document key, preventing sequence allocation across tenants.

The tenant-aware template also wraps Spring Data's fluent query entry point so derived repository queries receive tenant criteria. Aggregation callers must add tenant criteria explicitly because aggregation is intentionally not overridden by the template.

## Sequence Allocation

`MachineDeliverySequenceRepositoryImpl.next()` allocates the next sequence for the current tenant with one atomic `findAndModify` operation:

1. Query the sequence document by the current tenant ID.
2. Increment its `value` by one.
3. Upsert the document if it does not exist.
4. Return the updated document.

```mermaid
flowchart TD
    Start["Request next delivery sequence"] --> Tenant["Resolve current tenant ID"]
    Tenant --> Increment["Atomic increment of tenant sequence"]
    Increment --> Exists{"Sequence document exists?"}
    Exists -->|"No"| Create["Upsert sequence document"]
    Exists -->|"Yes"| Return["Return incremented value"]
    Create --> Return
```

The atomic increment guarantees that concurrent dispatches for one tenant do not receive the same number and that the sequence does not move backwards.

## Operational Invariants

Maintainers should preserve these invariants when changing the module:

- Delivery reads used by sweeps and immediate post-write reporting must continue to use the primary node where the implementation documents that requirement.
- State transitions must retain status and dispatch guards; a broad update by ID alone can apply stale agent responses to newer work.
- Rollout mutations must retain both rollout ID and sequence predicates.
- Pending upserts must not overwrite a row with a newer sequence.
- Tenant ID must remain present on tenant-scoped writes and sequence keys.
- Closing a delivery must clear payload JSON and set the appropriate terminal timestamps and failure fields.
- Rerun publication must remain distinct from rerun scheduling so an unpublished rerun is not treated as dispatched.
- Sequence allocation must remain a single atomic increment operation.

## Dependency Context

The Delivery Repositories module is part of the OpenFrame OSS Tenant service's pinned OpenFrame OSS Library dependency set. It provides persistence primitives used by higher-level delivery, machine, RMM, and service workflows; the module itself does not define HTTP endpoints or user-facing routes.

For deployment and runtime configuration, refer to the service configuration that supplies MongoDB and tenant identity settings. This documentation intentionally does not add links to unverified repository files or routes.
