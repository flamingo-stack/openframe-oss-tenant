# Services Package Manager Update Status

## Overview

The Services Package Manager Update Status module reports the terminal outcomes of package-update requests handled by the OpenFrame client. It is implemented in the OpenFrame OSS Library and executed by this repository's client service through the `openframe_agent_lib` artifact.

The module has two responsibilities:

- Convert rejected or superseded package-update requests into a normalized `PackageUpdateStatusMessage`.
- Deliver status events through the package-update status outbox so that the backend can learn how a request ended, including requests that never reached package installation.

The implementation is intentionally small. Package-update execution produces the detailed outcome, while this module supplies the reporting boundary, event construction, logging, serialization, and outbox handoff.

Source: [status.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/status.rs)

## Position In The Package Update Pipeline

The module belongs to the package-manager update service family in the OpenFrame client. A run manager and order store decide which request is current. The status reporter then describes requests that are rejected before execution or superseded by a newer request for the same package.

The module receives these runtime dependencies when it is constructed:

| Dependency | Role |
| --- | --- |
| `NatsMessagePublisher` | Publishes the serialized status event to the client messaging layer. |
| `ResultStore` | Supplies the durable result/outbox storage used by `StatusOutbox`. |
| `Notify` | Signals the result or outbox processing loop that work is ready to flush. |
| `Order` or `PackageUpdateMessage` | Supplies request, package, and source identity for an outcome. |

The package-update status model is defined separately from the reporter. It contains the event identity, request identity, machine identity, timestamp, update source, package reference, optional version information, a high-level state, and one optional state-specific payload.

```mermaid
flowchart LR
    Request["Package Update Request"] --> Orders["Package Update Orders"]
    Orders --> Decision["Update Run Manager"]
    Decision -->|"Rejected"| Reporter["Status Reporter"]
    Decision -->|"Superseded"| Reporter
    Reporter --> Outbox["Status Outbox"]
    Outbox --> Store["Result Store"]
    Outbox --> Publisher["NATS Message Publisher"]
    Publisher --> Backend["Backend Package Status Consumer"]
```

## Core Types And Functions

### `StatusReporter`

`StatusReporter` is the public, cloneable reporting façade. Its production sink is an `Arc<StatusOutbox>`, allowing multiple package-update tasks or managers to share the same reporting destination safely.

The constructor is:

```rust
pub fn new(
    publisher: NatsMessagePublisher,
    store: Arc<ResultStore>,
    flush: Arc<Notify>,
) -> Self
```

Construction creates a `StatusOutbox` and wraps it in the reporter's production sink. The outbox kind is fixed to `package-update-status` when events are published.

For tests, the module provides an in-memory sink behind conditional compilation. The `in_memory` helper returns both a reporter and the shared vector that receives emitted `PackageUpdateStatusMessage` values. This keeps tests independent of NATS and persistent result storage without changing production behavior.

### `report`

`report` is the internal common path for all status events. It performs four operations:

1. Logs the request ID and the available state payloads at the informational level.
2. Selects the package-update status subject using the event's machine ID.
3. Serializes the complete event to JSON.
4. Sends the serialized bytes to the outbox using the event ID as the event key.

If JSON serialization fails, the reporter logs an error and does not hand bytes to the outbox. The normal status model consists of serializable fields, so this branch is defensive handling around the serialization boundary.

### `report_superseded`

`report_superseded` reports that a pending order was replaced by a newer request for the same package. It creates a failed outcome with:

- `FailReason::Superseded`
- no exit code
- the message `replaced by a newer request for the same package`

The order supplies the original request ID, update source, and package reference. This ensures that the backend can close the earlier request rather than treating it as silently lost.

```rust
pub async fn report_superseded(&self, machine_id: &str, order: &Order)
```

### `report_rejected`

`report_rejected` reports an order refused before it was taken in by the update runner. The caller supplies the failure reason and a detail string, while the incoming `PackageUpdateMessage` supplies the request, source, and package identity.

The resulting failed outcome has no process exit code because no package-update process necessarily ran.

```rust
pub async fn report_rejected(
    &self,
    machine_id: &str,
    message: &PackageUpdateMessage,
    reason: FailReason,
    detail: String,
)
```

### `build`

`build` is the internal event factory. It creates a new UUID event ID and records the current UTC time in RFC 3339 format with millisecond precision. It copies request and package identity into the event and initializes the event as waiting.

The supplied report variant then determines the final payload:

| Report variant | Event state | Populated payload |
| --- | --- | --- |
| `Report::Waiting` | `UpdateStatus::Waiting` | `waiting` |
| `Report::Done` | `UpdateStatus::Done` | `done` |
| `Report::Failed` | `UpdateStatus::Failed` | `failed` |

Although the exposed methods in this module currently cover rejected and superseded outcomes, the common builder also supports waiting and successful completion. This allows the surrounding package-update implementation to use the same event shape for the full lifecycle.

### `rfc3339`

`rfc3339` converts Unix seconds to an RFC 3339 timestamp with second precision. Invalid or unrepresentable timestamps produce an empty string. This helper is separate from `build`, which uses the current UTC time with millisecond precision for newly generated status events.

## Event Construction And Delivery

The event ID and request ID serve different purposes. The event ID identifies one emitted status record and is passed to the outbox as its key. The request ID identifies the package-update operation that the status describes. A single request can therefore be correlated across multiple status events without confusing event identity with request identity.

The machine ID determines the subject used for publication. The status body also carries the machine ID, allowing consumers to validate or route the event using the payload as well as the messaging subject.

```mermaid
sequenceDiagram
    participant Manager as Update Manager
    participant Reporter as Status Reporter
    participant Outbox as Status Outbox
    participant Store as Result Store
    participant Nats as NATS Publisher
    participant Backend as Backend
    Manager->>Reporter: report_rejected or report_superseded
    Reporter->>Reporter: Build failed status event
    Reporter->>Reporter: Log request and state
    Reporter->>Reporter: Serialize event as JSON
    Reporter->>Outbox: Publish kind, subject, event ID, bytes
    Outbox->>Store: Persist pending status
    Outbox->>Nats: Publish status message
    Nats-->>Backend: Package update status
```

The exact persistence and retry policy belongs to `StatusOutbox` and the result-store subsystem rather than this module. This module's contract is to create the event and submit it to that delivery boundary.

## Status Lifecycle

The status payload is modeled as a discriminated lifecycle. A waiting event can describe a request that has been accepted but is not yet complete. A done event carries a successful result. A failed event carries a `FailReason`, an optional exit code, and an optional explanatory message.

The rejected and superseded paths both terminate in the failed state, but they represent different operational causes:

- Rejected means the request was refused before the runner accepted it.
- Superseded means the request was replaced by a newer request for the same package.

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Done: update completes
    Waiting --> Failed: update rejected
    Waiting --> Failed: newer request supersedes order
    Done --> [*]
    Failed --> [*]
```

The module does not itself decide whether an order should be rejected or superseded. Those decisions are made by the package-update orchestration and order-management components. The reporter preserves the decision as a backend-visible event.

## Ordering And Correlation

The `Order` input contains the request ID, sequence, source, package, update mode, countdown, receipt time, revision, and delivery references. The status reporter uses the request ID, source, and package fields when reporting a superseded order. It does not modify the order or manage its delivery list.

For a rejected `PackageUpdateMessage`, the reporter likewise copies only the identity fields needed to produce a status event. This separation keeps order state and status publication independent:

```mermaid
flowchart TD
    Order["Pending Order"] -->|"Replaced"| Superseded["Failed: Superseded"]
    Message["Incoming Update Message"] -->|"Refused"| Rejected["Failed: Rejected Reason"]
    Superseded --> Build["Build Status Event"]
    Rejected --> Build
    Build --> Key["Event ID and Request ID"]
    Key --> Durable["Durable Outbox Handoff"]
```

The generated UUID makes each status event distinct. The request ID remains stable for correlation with the originating package-update request. The event timestamp records when the status was built, not when the original request was received.

## Failure And Recovery Considerations

### Serialization Failure

Serialization is performed before the outbox call. If it fails, the module writes an error log containing the serialization error and returns from `report`. No outbox record is created by this code path.

### Delivery Durability

In production, the reporter uses `StatusOutbox` rather than publishing directly through NATS. The outbox receives the serialized event, the fixed kind `package-update-status`, the machine-derived subject, and the event ID. The supplied `ResultStore` and flush notification allow the broader result-delivery system to persist and process pending work.

### Concurrent Use

`StatusReporter` is cloneable. Its production sink holds the outbox in an `Arc`, so cloned reporters address the same delivery mechanism. The test sink uses a mutex-protected vector to make concurrent test writes safe.

### Observability

Every report logs the request ID, high-level state, and optional waiting, done, and failed payloads before delivery. Operational logs can therefore distinguish an event-construction problem from later outbox or messaging behavior. The event itself includes a machine ID, request ID, event ID, source, package, and timestamp for backend correlation.

## Testing Strategy

The conditional in-memory sink is the primary test seam exposed by this module. A test can:

1. Create a reporter with `StatusReporter::in_memory()`.
2. Call a reporting method.
3. Inspect the returned shared vector.
4. Assert the event state, failure reason, message, request ID, machine ID, source, and package.

This approach tests event construction and reporting decisions without requiring a NATS server, a result database, or an asynchronous outbox worker. Production tests for persistence and publication belong at the `StatusOutbox` and result-store boundaries.

## Integration Boundaries

The module should be understood together with the neighboring package-manager responsibilities:

- The package-update run manager determines when an order is started, rejected, or superseded.
- The order store tracks pending and active order state.
- Package-update status models define the wire representation and state-specific payloads.
- The NATS message publisher provides the messaging connection used by the outbox.
- The result store and outbox provide durable handoff and later flushing.

This module does not execute package-manager commands, select a package manager, resolve dependencies, install packages, or decide update policy. Its boundary is status publication after an orchestration decision has been made.

## Summary

Services Package Manager Update Status is the package-update reporting adapter for the OpenFrame client. It turns rejected and superseded requests into failed status events, supports the shared waiting and done event model, adds stable correlation and timing metadata, and sends serialized events through a durable status outbox. By reporting even requests that never enter execution, it prevents backend state from remaining indefinitely open and preserves a consistent package-update lifecycle across the client and backend.
