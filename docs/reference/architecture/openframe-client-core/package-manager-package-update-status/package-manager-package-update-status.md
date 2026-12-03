# Package Manager Package Update Status

The Package Manager Package Update Status module reports terminal outcomes for package-update requests handled by the OpenFrame client. It converts rejected or superseded package-update orders into `PackageUpdateStatusMessage` events, records those events through the package-update status outbox, and publishes them on the machine-specific NATS subject used by the backend.

The implementation belongs to the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client in this repository. The source file is [`status.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/status.rs).

## Purpose And Scope

The Package Manager Package Update Status module provides the status-reporting boundary for package-update execution. Its responsibilities are deliberately narrow:

- Construct status events with request, machine, package, source, version, and timestamp metadata.
- Represent waiting, successful, and failed outcomes in the wire model.
- Explain why a request was rejected before execution.
- Explain when a pending request was superseded by a newer request for the same package.
- Serialize events and hand them to the durable status outbox.
- Route events to the machine-specific package-update status subject.
- Provide an in-memory sink for tests.

It does not select a package manager, execute an operating-system package command, decide whether an update is allowed, or directly manage NATS connection recovery. Those concerns belong to the surrounding package-manager update and messaging services.

## Module Position In The Client

The module sits between package-update orchestration and the result-delivery infrastructure. The package-update run manager and order store determine what happened to an order; `StatusReporter` turns that outcome into a status event. `StatusOutbox` then handles publication through `NatsMessagePublisher` and persistence or retry support through `ResultStore`.

```mermaid
flowchart LR
    Request["Package Update Request"] --> Orders["Package Update Orders"]
    Orders --> RunManager["Package Update Run Manager"]
    RunManager --> Reporter["StatusReporter"]
    Reporter --> Builder["Status Event Builder"]
    Builder --> Outbox["StatusOutbox"]
    Outbox --> Store["ResultStore"]
    Outbox --> Publisher["NatsMessagePublisher"]
    Publisher --> Subject["Machine Package Update Status Subject"]
    Subject --> Backend["OpenFrame Backend"]
```

The module is part of the `openframe-client-core` package-manager service area. Its closest collaborators in the supplied module tree are:

- **Package Manager Package Update**: coordinates update runs and exposes restart-related signals.
- **Package Manager Package Update Orders**: tracks submitted, installing, pending, and completed orders.
- **Package Manager Core**: supplies package-manager identity and package presence abstractions.
- **Result Store**: provides durable result handling used by the status outbox.
- **NATS Message Publisher**: provides the client-side message publication mechanism.
- **Package Update Status Model**: defines `PackageUpdateStatusMessage`, `UpdateStatus`, `Waiting`, `Done`, `Failed`, and failure reasons.

## Architecture Overview

`StatusReporter` uses a small sink abstraction. Production instances use `Sink::Outbox`; test instances use `Sink::Memory`. This keeps event construction and reporting behavior testable without requiring a live NATS connection or a result-store journal.

```mermaid
flowchart TD
    Reporter["StatusReporter"] --> Sink["Sink"]
    Sink --> OutboxSink["Production Outbox Sink"]
    Sink --> MemorySink["Test Memory Sink"]
    OutboxSink --> StatusOutbox["StatusOutbox"]
    StatusOutbox --> Serialize["JSON Serialization"]
    StatusOutbox --> ResultStore["ResultStore"]
    StatusOutbox --> NatsPublisher["NatsMessagePublisher"]
    MemorySink --> Events["In-Memory Event Vector"]
```

### Production Sink

`StatusReporter::new` accepts three dependencies:

- `NatsMessagePublisher`, used by `StatusOutbox` to publish the event.
- `Arc<ResultStore>`, used to support durable result handling.
- `Arc<Notify>`, used to signal or coordinate outbox flushing.

The constructor wraps these dependencies in `StatusOutbox` and stores it behind an `Arc`. Because `StatusReporter` and its sink are cloneable, multiple package-update components can share the same reporting destination without duplicating the outbox.

### Test Sink

The test-only `in_memory` constructor returns both a reporter and an `Arc<Mutex<Vec<PackageUpdateStatusMessage>>>`. Calls to `report` append events to this vector. This allows tests to assert the complete serialized-model input before any transport or persistence behavior is involved.

## Event Construction

The private `build` function creates the common event envelope. Every event receives:

| Field | Value | Purpose |
| --- | --- | --- |
| `event_id` | A new UUID | Uniquely identifies the status event. |
| `request_id` | Copied from the update request or order | Correlates the status with the originating request. |
| `machine_id` | Copied from the reporting client | Identifies the machine whose package state changed. |
| `at` | Current UTC time in RFC 3339 with millisecond precision | Records when the client produced the event. |
| `source` | Cloned from the request or order | Preserves the update source. |
| `package` | Cloned from the request or order | Identifies the affected package. |
| `installed_version` | Optional supplied value | Records the installed version when known. |
| `available_version` | Optional supplied value | Records the candidate version when known. |
| `state` | `Waiting` initially, then changed for terminal outcomes | Gives consumers a top-level status discriminator. |
| `waiting`, `done`, `failed` | Exactly the relevant payload is populated | Carries state-specific details. |

The builder supports three internal report variants:

- `Report::Waiting(Waiting)` leaves the top-level state as `UpdateStatus::Waiting` and sets the waiting payload.
- `Report::Done(Done)` changes the state to `UpdateStatus::Done` and sets the done payload.
- `Report::Failed(Failed)` changes the state to `UpdateStatus::Failed` and sets the failed payload.

The current public reporting methods in this module use the failed variant because they describe terminal rejection and supersession. The waiting and done variants are available to the surrounding package-update implementation through the module's internal builder boundary.

## Reporting Flow

The normal production flow is asynchronous and preserves the event as a serialized outbox record before publication is attempted.

```mermaid
sequenceDiagram
    participant Order as Package Update Order
    participant Reporter as StatusReporter
    participant Builder as Event Builder
    participant Outbox as StatusOutbox
    participant Store as ResultStore
    participant Nats as NATS Publisher
    Order->>Reporter: report_rejected or report_superseded
    Reporter->>Builder: Build failed status event
    Builder-->>Reporter: PackageUpdateStatusMessage
    Reporter->>Reporter: Log request, state, and payload
    Reporter->>Outbox: Serialize and publish event
    Outbox->>Store: Record durable outbox entry
    Outbox->>Nats: Publish on machine status subject
    Nats-->>Outbox: Publication result
```

### Generic Report Path

`report` is the central asynchronous method. It performs the following steps:

1. Logs the request identifier, state, and state-specific payload at informational level.
2. Selects the configured sink.
3. For the production sink, derives a subject using `package_update_status_subject(&event.machine_id)`.
4. Serializes the event with `serde_json::to_vec`.
5. Passes the outbox kind, subject, event identifier, and serialized bytes to `StatusOutbox::publish`.
6. Logs a serialization error if JSON encoding fails.
7. For the test sink, appends the event to the shared in-memory vector.

The outbox kind is the stable string `package-update-status`. It distinguishes these events from other result categories handled by the broader client.

## Terminal Reporting Operations

### Reporting A Rejected Request

`report_rejected` is used when an incoming `PackageUpdateMessage` is refused before the order is taken in for execution. It accepts:

- `machine_id`: the client machine identifier.
- `message`: the original package-update request.
- `reason`: a typed `FailReason`.
- `detail`: a human-readable explanation.

The method creates a `Failed` payload with the supplied reason, no exit code, and the supplied detail. It then builds and reports a failed event using the request identifier, source, and package from the original message.

Because the order was never executed, `exit_code` is intentionally `None`. The status communicates admission failure rather than a package-manager process failure.

### Reporting A Superseded Request

`report_superseded` is used when a pending order is replaced by a newer request for the same package. It accepts the machine identifier and the existing `Order`.

The method creates a `Failed` payload with:

- `FailReason::Superseded` as the typed reason.
- No exit code, because no package command necessarily ran.
- The detail `replaced by a newer request for the same package`.

It then reports the event using the order's request identifier, source, and package. This ensures that the backend receives a terminal status for the old request instead of observing an unexplained disappearance.

```mermaid
flowchart TD
    Incoming["Incoming Package Update"] --> Accepted{{"Accepted Into Orders?"}}
    Accepted -->|"No"| Rejected["Build Failed Status With Rejection Reason"]
    Accepted -->|"Yes"| Pending["Pending Order"]
    Pending --> Newer{{"Newer Request For Same Package?"}}
    Newer -->|"Yes"| Superseded["Build Failed Status With Superseded Reason"]
    Newer -->|"No"| Execute["Continue Package Update"]
    Rejected --> Report["Report Through StatusReporter"]
    Superseded --> Report
    Report --> Outbox["Status Outbox"]
```

## Message Routing And Delivery

The reporter does not use a globally shared subject. It derives the destination from the event's `machine_id` by calling `package_update_status_subject`. This preserves machine-level routing and allows backend consumers to associate a status event with the correct client.

The event is handed to the outbox with four pieces of delivery metadata:

| Delivery Input | Value |
| --- | --- |
| Outbox kind | `package-update-status` |
| Subject | Result of `package_update_status_subject(machine_id)` |
| Entry identifier | Event UUID in `event_id` |
| Payload | JSON representation of `PackageUpdateStatusMessage` |

The status reporter itself does not implement retry loops, journal recovery, or connection management. Those behaviors are delegated to `StatusOutbox`, `ResultStore`, and `NatsMessagePublisher`. This separation lets reporting remain focused on event semantics while delivery remains durable and transport-aware.

## Time Formatting

The module contains an internal `rfc3339` helper for converting Unix seconds into an RFC 3339 timestamp with second precision. Invalid or unrepresentable timestamps produce an empty string through `unwrap_or_default`.

The common `build` path instead uses the current UTC time and emits millisecond precision. Consumers should therefore treat the `at` field as an RFC 3339 timestamp and not assume that all producers use the same fractional-second precision.

## Error Handling And Observability

The reporter handles two local failure categories:

- **Serialization failure**: JSON encoding failure is logged with the event context available to the logging call. The event is not sent to the outbox when serialization fails.
- **Outbox or publication failure**: the asynchronous result from `StatusOutbox::publish` is returned through the awaited call path. Durable storage and transport-specific handling remain the responsibility of the outbox and publisher layers.

Every attempted report emits an informational log containing the request ID, top-level state, and optional waiting, done, and failed payloads. This provides enough context to correlate client logs with backend status records without requiring a second event shape.

## State And Payload Invariants

The builder establishes these invariants for events it creates:

- A waiting report has `state = Waiting` and a populated `waiting` field.
- A done report has `state = Done` and a populated `done` field.
- A failed report has `state = Failed` and a populated `failed` field.
- The non-selected state payloads remain empty.
- Rejection and supersession events have no exit code because they represent pre-execution or replacement outcomes.
- Every event has a fresh event ID, even when multiple events refer to the same request.
- Request and machine identifiers are copied rather than regenerated, preserving correlation across the update lifecycle.

These invariants are important for backend consumers that use `state` as the discriminator and inspect only the matching payload field.

## Concurrency And Ownership

`StatusReporter` is cloneable because the underlying sink is cloneable and production state is reference counted. The outbox is shared through `Arc`, while the test event collection is protected by a mutex.

The reporting methods take `&self` and are asynchronous, so callers do not need exclusive ownership of the reporter. This fits the surrounding client architecture, where package-update execution, order management, and delivery coordination may run in separate asynchronous tasks.

## Testing Considerations

The test-only memory sink is the primary seam for unit tests of status semantics. A test can:

1. Create a reporter with `StatusReporter::in_memory`.
2. Call `report_rejected` or `report_superseded`.
3. Await completion.
4. Inspect the shared event vector.
5. Assert the request ID, machine ID, package, source, failure reason, detail, state, and absence of an exit code.

Tests for the private `build` and `rfc3339` helpers are colocated through the `status_tests.rs` module declaration. Integration tests that cover delivery should exercise the outbox, result store, and NATS publisher separately so that event-shape failures can be distinguished from transport failures.

## Operational Guidance

When diagnosing a missing package-update status:

1. Confirm that the order reached either the rejection or supersession path.
2. Check the client log for the request ID and the `Package update status` message.
3. Verify that JSON serialization completed without an error.
4. Check the package-update status outbox for the `package-update-status` kind.
5. Confirm that the subject was derived from the expected machine ID.
6. Inspect result-store recovery and NATS publication logs if the event was accepted by the outbox but not observed by the backend.

A missing status does not necessarily mean that package execution failed. It may indicate rejection before admission, replacement by a newer request, serialization failure, pending outbox delivery, or a transport problem.

## Summary

The Package Manager Package Update Status module is the event boundary for package-update outcomes in the OpenFrame client. It standardizes terminal status messages, preserves request and machine correlation, distinguishes rejection from supersession, and delegates durable delivery to the status outbox. Its small sink abstraction supports both production delivery and deterministic unit testing while keeping package execution and transport concerns outside the reporter itself.
