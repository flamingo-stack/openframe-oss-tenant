# Machine Delivery Repository Implementation

## Purpose

The Machine Delivery Repository Implementation is the tenant-aware MongoDB adapter for `MachineDelivery` records. It is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync:7.0.11`.

Source: [CustomMachineDeliveryRepositoryImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/delivery/impl/CustomMachineDeliveryRepositoryImpl.java)

## Responsibilities

- Select due deliveries by status, type, and due time, oldest first.
- Read current delivery state from the MongoDB primary when replica lag could cause duplicate work.
- Upsert pending deliveries only when their sequence is newer than the stored sequence.
- Apply guarded transitions for acknowledgement, completion, cancellation, failure, postponement, and republishing.
- Schedule and publish reruns while retaining dispatch identity long enough to handle late reports.
- Replace payload metadata only when the caller still owns the expected dispatch.

## Concurrency Model

Every transition is a conditional `updateFirst` operation. Predicates include the delivery identifier, allowed source statuses, and a dispatch timestamp or dispatch identifier. Attempt and rerun counters further protect against duplicate workers. A `false` result means the row no longer satisfies the caller's observed condition.

Pending upserts use field-level updates rather than replacement documents. The current tenant identifier is written explicitly, while stale payload and terminal fields are unset. A duplicate-key retry handles a concurrent insert without allowing an older sequence to overwrite a newer decision.

```mermaid
flowchart TD
    Request["Delivery state request"] --> Guard["Match tenant, status, and dispatch identity"]
    Guard --> Update["Apply targeted MongoDB update"]
    Update --> Changed{{"Document changed?"}}
    Changed -->|"Yes"| Accepted["Return true"]
    Changed -->|"No"| Rejected["Return false"]
```

## Lifecycle Operations

`findDue` variants select records whose `dueAt` is before the requested instant and optionally include or exclude delivery types. `markAcked`, `markDone`, `markCancelled`, and `markFailed` advance the lifecycle. `scheduleRerun` resets the row to `PENDING`, clears outcome fields, increments `reruns`, and preserves the old dispatch identifier until `markRerunPublished` installs the new dispatch.

Terminal updates clear `payloadJson`; payload replacement clears it as well so materialized data cannot be mistaken for the active payload.

## Activation

The implementation is available only when `openframe.tenant-isolation.enabled=true`. It receives a `TenantAwareMongoTemplate` and extends `TenantAwareRepositorySupport`, so tenant scope is supplied by the persistence infrastructure rather than by public method arguments.