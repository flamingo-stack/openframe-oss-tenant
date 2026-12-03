# Machine Delivery Repository Impl

## Overview

The Machine Delivery Repository Impl module is the tenant-aware MongoDB persistence implementation for machine delivery records. It stores and advances `MachineDelivery` documents while coordinating dispatch attempts, acknowledgements, completion, cancellation, failure, payload replacement, and reruns.

The implementation is provided by the OpenFrame OSS Library's `openframe-data-mongo-sync` artifact, pinned by OpenFrame OSS Tenant at version `7.0.11`. The source file is [CustomMachineDeliveryRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/CustomMachineDeliveryRepositoryImpl.java).

This module is deliberately conservative about concurrency:

- Queries that select due work or immediately inspect a delivery use the MongoDB primary.
- State-changing operations include the delivery identity, an allowed source status, and the dispatch or run identity they are expected to modify.
- Newer delivery decisions cannot be overwritten by older sequences.
- Updates modify individual fields rather than replacing a complete document, preserving tenant scoping and concurrent changes.

## Architectural Role

`CustomMachineDeliveryRepositoryImpl` extends `TenantAwareRepositorySupport` and implements `CustomMachineDeliveryRepository`. It receives a `TenantAwareMongoTemplate`, which supplies MongoDB access within the current tenant context.

The class is activated only when `openframe.tenant-isolation.enabled` is `true`. When active, every pending upsert explicitly writes the current tenant identifier and all repository operations use the tenant-aware template inherited from the support layer.

```mermaid
flowchart LR
    Caller["Delivery service or worker"] --> Contract["CustomMachineDeliveryRepository"]
    Contract --> Impl["CustomMachineDeliveryRepositoryImpl"]
    Impl --> Support["TenantAwareRepositorySupport"]
    Support --> Template["TenantAwareMongoTemplate"]
    Template --> Mongo["MongoDB MachineDelivery collection"]
    Impl --> Model["MachineDelivery and delivery value objects"]
    Impl --> Criteria["Status, dispatch, sequence, and run predicates"]
    Criteria --> Template
```

### Activation And Dependencies

| Concern | Implementation detail |
| --- | --- |
| Runtime condition | Bean is enabled by `openframe.tenant-isolation.enabled=true`. |
| Persistence abstraction | `TenantAwareMongoTemplate` performs reads, upserts, and updates. |
| Repository contract | `CustomMachineDeliveryRepository` defines the delivery-specific operations implemented here. |
| Stored aggregate | `MachineDelivery`. |
| Delivery concepts | `DeliveryStatus`, `DeliveryType`, `DeliveryFailure`, `PayloadReplacement`, and `RerunPublication`. |
| MongoDB update model | Spring Data `Query`, `Criteria`, and `Update`. |
| Concurrency signal | `UpdateResult.getModifiedCount()` or, for duplicate-key recovery, `getMatchedCount()`. |

## Data Model And Invariants

The repository addresses a delivery by its MongoDB identifier, stored in `_id`. The following fields control delivery scheduling and concurrency:

| Field | Purpose |
| --- | --- |
| `_id` | Stable delivery identity used by all targeted operations. |
| `tenantId` | Tenant scope written during a pending upsert. |
| `status` | Current lifecycle state, such as `PENDING`, `ACKED`, `DONE`, `CANCELLED`, or `FAILED`. |
| `type` | Delivery type used to include or exclude classes of work during due scans. |
| `sequence` | Monotonic ordering value used to prevent an older decision from replacing a newer one. |
| `dispatchId` | Identity of the dispatch currently associated with the row. |
| `attempts` | Number of published attempts for the current or rerun cycle. |
| `errors` | Count of postponements caused by errors. |
| `reruns` | Number of scheduled rerun cycles. |
| `payloadId` and `payloadJson` | Payload identity and materialized payload data. Payload JSON is cleared when the row is closed or replaced. |
| `dueAt` | Time before which the delivery is not eligible for another due scan. |
| `dispatchedAt` | Timestamp identifying the dispatch observed by a caller. |
| `ackedAt` | Timestamp recorded when the machine acknowledges a dispatch. |
| `finishedAt` and `expiresAt` | Completion and retention-related timestamps for terminal states. |
| `failure` and `error` | Structured and textual failure details. |
| `offlineBehavior` and `reconnectWindowSeconds` | Optional behavior values applied during payload replacement. |

The implementation assumes that a delivery row is the coordination record for a particular machine operation. A caller must provide enough identity information to prove that it is updating the run it previously read; otherwise the update matches no row and returns `false`.

## Due Work Selection

Three public methods select work whose `dueAt` is earlier than a supplied instant:

- `findDue(status, before, limit)` selects one status.
- `findDue(status, types, before, limit)` additionally restricts results to the supplied delivery types.
- `findDueExcept(status, types, before, limit)` excludes the supplied delivery types.

All three delegate to one private query builder. Results are sorted by `dueAt` ascending and limited before being read from the primary. Reading the primary prevents a lagging secondary from returning a row that a worker has already republished.

```mermaid
flowchart TD
    Start["Due-work request"] --> Build["Build status and dueAt criteria"]
    Build --> TypeCheck{"Type filter supplied?"}
    TypeCheck -->|"Include"| Include["Add type in criteria"]
    TypeCheck -->|"Exclude"| Exclude["Add type not-in criteria"]
    TypeCheck -->|"No"| Base["Keep status and dueAt criteria"]
    Include --> Sort["Sort by dueAt ascending"]
    Exclude --> Sort
    Base --> Sort
    Sort --> Primary["Read from MongoDB primary"]
    Primary --> Limit["Apply result limit"]
    Limit --> Result["Return MachineDelivery list"]
```

`findByIdOnPrimary` follows the same consistency rule for a single delivery lookup. It reads by `_id` with `ReadPreference.primary()` and wraps the result in `Optional`.

## Pending Upsert And Sequence Protection

`upsertPending` converts the incoming `MachineDelivery` through the MongoDB converter, then creates a field-level update. The update always sets the current tenant identifier and explicitly unsets stale dispatch outcome fields:

- `payloadJson`
- `ackedAt`
- `finishedAt`
- `failure`
- `error`

Every converted field except `_id` is then applied with `$set`. This avoids replacement-document semantics, which could create a row without the tenant field or remove fields that another operation intentionally preserved.

The upsert filter accepts the incoming delivery only when the row has no sequence or has a lower sequence. Consequently, a newer decision wins. If a concurrent insert causes `DuplicateKeyException`, the implementation retries with `updateFirst` using the same filter. The fallback returns `true` only when the existing row still matches the non-outranked condition.

```mermaid
flowchart TD
    Input["Incoming pending delivery"] --> Convert["Convert delivery to BSON fields"]
    Convert --> Update["Build tenant-scoped field update"]
    Update --> Filter["Match same id with missing or lower sequence"]
    Filter --> Upsert["MongoDB upsert"]
    Upsert -->|"Matched or inserted"| Accepted["Return true"]
    Upsert -->|"Duplicate key"| Retry["Retry updateFirst with same filter"]
    Retry -->|"Row still matches"| Accepted
    Retry -->|"Newer row owns delivery"| Rejected["Return false"]
```

## Dispatch And Delivery State Changes

Each state-changing method creates a conditional update and delegates to `updateOne`. The helper issues `updateFirst` and returns `true` only when MongoDB reports a modified document. A stale caller, a caller using the wrong dispatch, or a caller using a disallowed source state therefore receives `false` without changing the row.

### Dispatch Matching Predicates

The implementation composes three predicate forms:

| Predicate | Matching rule | Typical use |
| --- | --- | --- |
| `stillIn` | Same `_id` and current status belongs to `from`. | Base guard for a state transition. |
| `sameDispatch` | `stillIn` plus matching `dispatchedAt`. | Worker operations that observed a dispatch timestamp. |
| `thisDispatch` | `stillIn` plus matching `dispatchId`. | Agent reports and operations tied to a dispatch key. |
| `publishedDispatch` | `thisDispatch` plus either first-run semantics or `attempts > 0`. | Reports that must refer to a dispatch actually published to the agent. |

### Operation Matrix

| Operation | Guard | Main update |
| --- | --- | --- |
| `markRepublished` | Same dispatch and expected attempt count. | Increment `attempts` and set the next `dueAt`. |
| `postpone` | Same dispatch. | Set `dueAt`. |
| `postponeAfterError` | Same dispatch. | Increment `errors` and set `dueAt`. |
| `markAcked` | Same dispatch ID. | Set status to `ACKED`, record `ackedAt`, and set `dueAt`. |
| `markDone` | Same dispatch ID. | Close as `DONE`, set finish and expiry timestamps, and clear payload JSON. |
| `markCancelled` | Same dispatch timestamp. | Close as `CANCELLED`, set finish and expiry timestamps, and clear payload JSON. |
| `markFailed` with timestamp | Same dispatch timestamp. | Close as `FAILED` and store structured failure information. |
| `markFailed` with dispatch ID | Published dispatch. | Close as `FAILED`, store structured failure information, and store the textual error. |

Closing a row is implemented by the shared `closed` update builder. It sets the terminal status, `finishedAt`, and `expiresAt`, then unsets `payloadJson` so a terminal delivery does not retain the materialized payload.

## Rerun Processing

A rerun returns a delivery to a schedulable state while preserving enough dispatch information for late reports to be handled safely.

`scheduleRerun` has two forms: one matches the dispatch timestamp, and the other matches a dispatch ID that was published. Both additionally validate the expected rerun number through `runNumber`.

The shared rerun update:

1. Sets `status` to `PENDING`.
2. Resets `attempts` and `errors` to zero.
3. Increments `reruns`.
4. Sets the new `dueAt`.
5. Clears acknowledgement, completion, and failure fields.

The existing `dispatchId` is intentionally retained until the rerun is published. This permits a late completion report from the prior run to close the row instead of being associated with an unrelated dispatch.

`markRerunPublished` then requires `attempts` to still be zero, assigns the new dispatch ID and publication timestamp, sets the first attempt to one, and records the next due time.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> PUBLISHED: dispatch is published
    PUBLISHED --> ACKED: matching agent acknowledgement
    PUBLISHED --> DONE: matching completion
    PUBLISHED --> FAILED: matching published failure
    PUBLISHED --> PENDING: schedule rerun
    ACKED --> DONE: matching completion
    ACKED --> FAILED: matching failure
    ACKED --> PENDING: schedule rerun
    PENDING --> PUBLISHED: rerun publication
    PUBLISHED --> PUBLISHED: postpone or republish
    PUBLISHED --> CANCELLED: matching cancellation
    DONE --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

The diagram represents the repository's guarded transitions rather than an unrestricted state machine. Every transition is constrained by an allowed source status and a dispatch or run predicate.

## Payload Replacement

`replacePayload` changes the payload associated with the delivery only when the caller's dispatch ID still owns the row in an allowed source state. It then:

- Sets `payloadId` to the replacement payload.
- Replaces `dispatchId` with the next dispatch ID.
- Sets the next `dueAt`.
- Unsets `payloadJson` so the new payload can be materialized later.
- Optionally updates `offlineBehavior`.
- Optionally updates `reconnectWindowSeconds`.

The dispatch guard makes concurrent replacements last-writer-safe from the caller's perspective: a caller holding an older dispatch cannot overwrite a replacement already applied by a later caller.

## Consistency And Failure Behavior

### Primary Reads

Due scans and immediate ID lookups use the primary intentionally. The delivery workflow can write a row and then receive a machine report milliseconds later. A secondary that has not caught up could otherwise cause a duplicate resend or hide a newly written row.

### Conditional Writes

The repository uses compare-and-update semantics rather than application-side read-then-write sequences. The conditions encode the caller's observation, including status, dispatch identity, timestamp, attempt count, or rerun number.

### Return Values

A `true` result means the operation changed or accepted the targeted row according to the method's write path. A `false` result commonly means one of the following:

- The row does not belong to the active tenant or cannot be found through the tenant-aware template.
- The row is no longer in an allowed source status.
- A newer dispatch or sequence has taken ownership.
- Another worker already advanced the attempt or rerun count.
- The caller supplied an outdated dispatch ID or timestamp.

The duplicate-key recovery path is slightly different: it checks `matchedCount` after retrying because the row may already contain equivalent values and therefore report no modification, while still proving that the non-outranked row exists.

## Operational Guidance

When integrating with this repository implementation:

1. Treat `false` as a concurrency or lifecycle rejection, not as permission to retry the same stale command indefinitely.
2. Preserve the dispatch ID or dispatch timestamp returned to the worker and pass it back to completion, acknowledgement, failure, and postponement operations.
3. Use the supplied `before` instant and bounded `limit` for due scans.
4. Keep delivery sequence values monotonic for a given delivery ID so forced or newer decisions cannot be replaced by rollout data.
5. Ensure tenant isolation is enabled when this implementation is expected to be active.
6. Expect terminal transitions to clear `payloadJson`; code that needs payload contents should read them before closing or use the payload identity.

## Summary

Machine Delivery Repository Impl is the persistence and concurrency boundary for machine delivery lifecycle records. Its essential design choices are tenant-aware field updates, primary-consistent reads, sequence-aware pending upserts, dispatch-scoped compare-and-update predicates, and explicit rerun bookkeeping. Together these choices prevent stale workers, delayed MongoDB replicas, duplicate inserts, and late agent reports from corrupting delivery state.
