# Delivery Repositories

## Purpose

The Delivery Repositories module provides the tenant-aware MongoDB persistence layer for machine delivery operations. It stores delivery payloads, tracks delivery state and dispatch attempts, coordinates rollout progress, and allocates monotonic delivery sequence numbers.

The module is supplied at runtime by the `com.openframe.oss:openframe-data-mongo-sync` artifact from OpenFrame OSS Library, pinned by this repository to version `7.0.11`. The implementation is therefore part of the shared library rather than a local application package.

The repositories are designed for concurrent service instances. They use tenant-scoped persistence, primary reads where replica lag could cause duplicate work, conditional updates for state transitions, and atomic MongoDB operations for sequence and rollout accounting.

## Architecture Overview

The module contains five repository components:

- `MachineDeliveryPayloadRepository` stores delivery bodies separately from delivery state.
- `MachineDeliveryRepository` exposes the standard MongoDB repository and custom delivery lifecycle operations.
- `MachineDeliveryRolloutRepository` stores rollout-level cursors, status, and dispatch counts.
- `CustomMachineDeliveryRepositoryImpl` implements due-item selection, dispatch lifecycle transitions, retries, reruns, and payload replacement.
- `MachineDeliverySequenceRepositoryImpl` allocates the next tenant-local delivery sequence atomically.

```mermaid
flowchart LR
    Producer["Delivery producer"] --> DeliveryRepo["Machine delivery repository"]
    Producer --> RolloutRepo["Machine delivery rollout repository"]
    DeliveryRepo --> CustomImpl["Custom delivery operations"]
    CustomImpl --> DeliveryState[("MachineDelivery documents")]
    PayloadRepo["Payload repository"] --> PayloadState[("MachineDeliveryPayload documents")]
    SequenceRepo["Sequence repository"] --> SequenceState[("Tenant sequence document")]
    RolloutRepo --> RolloutState[("MachineDeliveryRollout documents")]
    TenantSupport["Tenant-aware Mongo support"] -.-> DeliveryState
    TenantSupport -.-> PayloadState
    TenantSupport -.-> SequenceState
    TenantSupport -.-> RolloutState
```

All four persistence areas are tenant-scoped through `@TenantAwareRepository` or `TenantAwareRepositorySupport`. The custom implementations are enabled when `openframe.tenant-isolation.enabled` is `true`.

## Repository Responsibilities

### Machine Delivery Payload Repository

Source: [MachineDeliveryPayloadRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryPayloadRepository.java)

`MachineDeliveryPayloadRepository` extends Spring Data MongoDB's `MongoRepository<MachineDeliveryPayload, String>` and is marked with `@Repository` and `@TenantAwareRepository`.

Its specialized operation is `findHeldById(String id)`. The query explicitly uses the MongoDB primary through `@ReadPreference("primary")`. This is intentional: a delivery sweep may read a payload immediately after another service instance writes it, and a lagging secondary could incorrectly make the payload appear absent.

### Machine Delivery Repository

Source: [MachineDeliveryRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryRepository.java)

`MachineDeliveryRepository` combines the standard `MongoRepository<MachineDelivery, String>` contract with `CustomMachineDeliveryRepository`. It also exposes `existsByIdAndDispatchId(String id, String dispatchId)` for checking whether a particular dispatch is still associated with a delivery record.

The custom contract is implemented by `CustomMachineDeliveryRepositoryImpl`. This separation keeps ordinary CRUD and derived Spring Data queries alongside explicit, guarded lifecycle operations.

### Machine Delivery Rollout Repository

Source: [MachineDeliveryRolloutRepository.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/MachineDeliveryRolloutRepository.java)

`MachineDeliveryRolloutRepository` persists rollout records and provides three operations:

- `findByStatus(DeliveryRolloutStatus status)` finds rollouts in a particular state.
- `advance(String id, int sequence, String cursor, int dispatched)` updates the cursor and increments the dispatched count only when both the rollout identifier and sequence match.
- `finish(String id, int sequence, int dispatched)` marks the matching rollout as `DONE` and increments its dispatched count.

The sequence predicate prevents an older batch from advancing a newer rollout that reused the same identifier. This makes the rollout cursor belong to the exact rollout version that produced the batch.

### Custom Machine Delivery Repository Implementation

Source: [CustomMachineDeliveryRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/CustomMachineDeliveryRepositoryImpl.java)

`CustomMachineDeliveryRepositoryImpl` extends `TenantAwareRepositorySupport` and operates through `TenantAwareMongoTemplate`. It is active only when tenant isolation is enabled.

The implementation uses conditional MongoDB updates rather than unguarded read-then-write transitions. A transition generally matches the delivery identifier, an allowed source status, and either the dispatch timestamp or dispatch identifier. The method returns `true` only when the expected row was modified, allowing callers to treat a stale or duplicate event as a no-op.

#### Due Delivery Selection

The implementation supports three due-item queries:

- `findDue(status, before, limit)` selects records with the requested status and a due time before the cutoff.
- `findDue(status, types, before, limit)` restricts selection to a set of delivery types.
- `findDueExcept(status, types, before, limit)` excludes a set of delivery types.

Results are ordered oldest-due-first and limited to the requested batch size. The private query helper reads from the primary to avoid a stale secondary showing a row as due after another instance has already re-sent it.

`findByIdOnPrimary(String id)` also forces a primary read when a receiver reports a delivery shortly after the row was written.

#### Pending Upsert And Ordering

`upsertPending(MachineDelivery delivery)` writes delivery fields individually with `$set` operations. It explicitly sets the current tenant, clears fields belonging to a prior dispatch, and does not replace the entire document. This preserves tenant scoping and allows stale fields such as payload JSON, acknowledgement time, completion time, failure, and error to be removed.

The upsert filter accepts a row only when it has no sequence or has an older sequence. Consequently, a newer decision cannot be overwritten by an older delivery request. If a concurrent insert causes a duplicate-key error, the implementation retries with a conditional update and reports whether the row still matched the ordering predicate.

#### Dispatch State Transitions

The implementation supports these guarded transitions:

- `markRepublished` increments attempts and assigns a new due time for the same dispatch.
- `postpone` changes the due time without changing status.
- `postponeAfterError` increments the error count and changes the due time.
- `markAcked` records acknowledgement time and moves the row to `ACKED`.
- `markDone` closes a matching dispatch with `DONE`, completion time, and expiration time.
- `markCancelled` closes a matching dispatch with `CANCELLED`.
- `markFailed` closes a matching dispatch with `FAILED`, failure metadata, and optionally an error string.

Closed transitions remove the embedded payload JSON. This keeps completed records from retaining a delivery body unnecessarily.

#### Reruns And Payload Replacement

`scheduleRerun` returns a delivery to `PENDING`, resets attempts and errors, increments the rerun counter, assigns a new due time, and clears terminal metadata. The existing dispatch identifier remains until the rerun is published, so a late result from the current run can still be correlated correctly.

`markRerunPublished` assigns the new dispatch identifier only when the rerun has not already been published. It counts the first publication as attempt one.

`replacePayload` updates the payload identifier and next dispatch identifier only for the dispatch observed by the caller. It clears embedded payload JSON and optionally updates offline behavior and reconnect-window settings. This prevents an older caller from replacing a payload after a newer concurrent replacement has taken ownership of the row.

### Machine Delivery Sequence Repository

Source: [MachineDeliverySequenceRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/MachineDeliverySequenceRepositoryImpl.java)

`MachineDeliverySequenceRepositoryImpl` extends `TenantAwareRepositorySupport` and implements `MachineDeliverySequenceRepository`. Its `next()` method performs one atomic `findAndModify` operation against the current tenant's sequence document.

The operation uses `upsert(true)` and `returnNew(true)`, so the first request creates the tenant sequence and each later request increments it. MongoDB's atomic increment ensures that concurrent dispatches do not receive the same number and that sequence values do not move backward.

## Delivery Lifecycle

The following flow shows how a delivery is ordered, persisted, dispatched, acknowledged, and eventually closed or retried.

```mermaid
flowchart TD
    Start["Delivery requested"] --> Sequence["Allocate tenant sequence"]
    Sequence --> Pending["Conditionally upsert pending delivery"]
    Pending --> Due["Select due delivery from primary"]
    Due --> Publish["Publish dispatch"]
    Publish --> Response{"Agent response"}
    Response -->|"acknowledged"| Acked["Mark ACKED and schedule next due time"]
    Response -->|"completed"| Done["Mark DONE and set expiry"]
    Response -->|"failed"| Failed["Mark FAILED with failure metadata"]
    Response -->|"temporary error"| Retry["Postpone or increment error count"]
    Retry --> Due
    Failed --> Rerun{"Rerun requested"}
    Rerun -->|"yes"| Schedule["Reset state and schedule rerun"]
    Rerun -->|"no"| Closed["Retain terminal state"]
    Schedule --> Republish["Publish rerun with new dispatch"]
    Republish --> Due
    Acked --> Due
```

## Concurrency And Consistency Rules

### Tenant Isolation

Repository interfaces that use Spring Data are annotated with `@TenantAwareRepository`. Custom implementations inherit tenant-aware behavior from `TenantAwareRepositorySupport` and obtain the tenant identifier through `tenantId()`.

The pending upsert explicitly sets the tenant identifier. This is important because a replacement-style write could create a document that does not carry the tenant field required by scoped queries.

### Primary Reads At Race Boundaries

Primary reads are used where replica lag could cause duplicate dispatch or incorrect absence:

- payload lookup immediately after a payload write;
- delivery lookup immediately after dispatch activity;
- due-item sweeps that must not rediscover a row another instance just processed.

### Compare-And-Set Lifecycle Updates

State-changing methods include the expected status and dispatch identity in their update filter. A late result, duplicate callback, or stale worker therefore cannot close or mutate a newer dispatch accidentally.

### Sequence And Rollout Versioning

Delivery sequence allocation is atomic per tenant. Rollout updates additionally require the rollout sequence, ensuring that a batch from an older rollout cannot move the cursor or status of a newer rollout with the same identifier.

### Duplicate Insert Recovery

The pending upsert handles the race where two instances both observe no eligible row and attempt to insert. A duplicate-key exception is converted into a conditional update, preserving the newer-sequence ordering rule.

## Data And State Model

The repositories coordinate four document categories:

| Document | Repository | Main Responsibility |
|---|---|---|
| `MachineDelivery` | `MachineDeliveryRepository` and `CustomMachineDeliveryRepositoryImpl` | Delivery identity, dispatch state, attempts, due times, results, failures, reruns, and payload references |
| `MachineDeliveryPayload` | `MachineDeliveryPayloadRepository` | Delivery body stored independently from the lifecycle row |
| `MachineDeliveryRollout` | `MachineDeliveryRolloutRepository` | Rollout status, sequence, cursor, and dispatched count |
| `MachineDeliverySequence` | `MachineDeliverySequenceRepositoryImpl` | Tenant-local monotonic sequence allocation |

A delivery commonly progresses through `PENDING`, `ACKED`, and a terminal state such as `DONE`, `FAILED`, or `CANCELLED`. Reruns return the row to `PENDING` while incrementing the rerun counter and resetting attempt-specific state.

## Operational Considerations

- Configure tenant isolation consistently across application instances so the custom implementations and tenant-scoped repository behavior are activated together.
- Preserve primary-read behavior when changing payload or due-item access. Replacing those reads with default secondary-preferred access can cause duplicate sends under replication lag.
- Treat boolean results from lifecycle methods as optimistic-concurrency outcomes. `false` can mean that the row no longer has the expected status or dispatch identity, not necessarily that MongoDB is unavailable.
- Keep rollout sequence checks intact when changing cursor or completion updates. The sequence is the protection against an older batch updating a newer rollout.
- Avoid replacing `MachineDelivery` documents wholesale during pending upserts. Field-level updates preserve tenant metadata and deliberately clear stale dispatch fields.

## Dependency And Ownership

Delivery Repositories is implemented by the OpenFrame OSS Library and consumed by this OpenFrame OSS Tenant service through the pinned Maven dependency `com.openframe.oss:openframe-data-mongo-sync:7.0.11`. The source links in this document point to the exact library revision represented by the provided component definitions.

The module does not define HTTP endpoints or user-facing routes. It is an infrastructure boundary used by higher-level delivery, rollout, dispatch, and result-processing services.
