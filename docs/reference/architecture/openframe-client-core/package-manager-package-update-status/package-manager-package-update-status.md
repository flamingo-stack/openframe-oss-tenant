# Package Manager Package Update Status

The Package Manager Package Update Status module publishes the outcome of package-update requests from the OpenFrame client. It converts update decisions and terminal outcomes into `PackageUpdateStatusMessage` events, records them through the status outbox, and delivers them to the machine-specific NATS subject. The module also reports requests that never enter execution, including requests rejected before intake and pending requests superseded by a newer request.

The implementation is supplied by the `openframe_agent_lib` artifact from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/status.rs). This repository consumes the library at version `v0.0.5` for the Rust client path.

## Purpose and Scope

Package Manager Package Update Status is the reporting boundary for package updates. It does not install packages or decide whether a package manager can perform an update. Those responsibilities belong to the surrounding package-update services. Instead, this module makes the result of those decisions observable and durable enough for asynchronous publication.

Its responsibilities are:

- Construct status events with request, machine, source, package, version, and timestamp metadata.
- Represent waiting, successful, and failed update states.
- Publish serialized events through `StatusOutbox` using the `package-update-status` outbox kind.
- Route events to the subject returned by `package_update_status_subject(machine_id)`.
- Report rejected requests with their supplied failure reason and detail.
- Report a pending order as superseded when a newer request replaces it.
- Provide an in-memory sink for tests without changing production publication behavior.

## Position in the Package Update Pipeline

The module is a child of the package manager's package-update area. The package-update run manager and order store coordinate work, while Package Manager Package Update Status communicates what happened to the backend. The package-update message and status model define the request and event contracts; the outbox and result store provide reliable asynchronous delivery.

```mermaid
flowchart LR
    Request["Package Update Request"] --> Orders["Order Store"]
    Orders --> Runner["Package Update Run Manager"]
    Runner --> Reporter["Status Reporter"]
    Reporter --> Event["Package Update Status Message"]
    Event --> Outbox["Status Outbox"]
    Outbox --> Nats["NATS Machine Subject"]
    Outbox --> Results["Result Store"]
    Results --> Publisher["Result Publication"]
```

The source implementation is part of OpenFrame OSS Library rather than a Java service in this repository. The library assembles the client-side package-management behavior used by the OpenFrame client application.

## Core Components

### `StatusReporter`

`StatusReporter` is the public reporting façade. It is cheaply cloneable because it contains a cloneable sink, allowing update-processing tasks to share the reporter without sharing mutable reporter state directly.

Production construction is performed by `StatusReporter::new`:

```rust
pub fn new(
    publisher: NatsMessagePublisher,
    store: Arc<ResultStore>,
    flush: Arc<Notify>,
) -> Self
```

The constructor creates a production `StatusOutbox` from the NATS publisher, result store, and flush notification. The reporter therefore depends on three delivery concerns:

- `NatsMessagePublisher` supplies the transport-facing publisher.
- `ResultStore` supports the outbox's result and recovery workflow.
- `Notify` lets the surrounding delivery loop know that work is available for flushing.

### `report`

`report` is the internal common path for all status events. It performs four steps:

1. Logs the request identifier and the populated status payload fields.
2. Computes the machine-specific status subject.
3. Serializes the event to JSON.
4. Publishes the bytes to the status outbox using the event identifier as the deduplication or event key.

Serialization errors are logged and are not sent to the outbox. The method is asynchronous because publication is asynchronous.

### `report_rejected`

`report_rejected` creates a failed status for a `PackageUpdateMessage` that was refused before it was accepted by the order-processing path. It preserves the original request identifier, update source, and package reference, then records the caller-provided `FailReason` and detail text.

This path is important for lifecycle completeness: a request can receive a terminal status even when no order was created or executed.

### `report_superseded`

`report_superseded` reports that an existing pending `Order` was replaced by a newer request for the same package. It emits a failed status with:

- `FailReason::Superseded`;
- no exit code;
- the message `replaced by a newer request for the same package`.

The order's request identifier, source, and package reference are retained so the backend can associate the terminal event with the request that was displaced.

## Event Contract

`PackageUpdateStatusMessage` contains the common envelope and one state-specific payload:

| Field | Meaning |
| --- | --- |
| `event_id` | New UUID generated for each status event. |
| `request_id` | Identifier of the package-update request. |
| `machine_id` | Client machine associated with the request. |
| `at` | Event creation time in RFC 3339 format with millisecond precision. |
| `source` | The update source copied from the request or order. |
| `package` | The package reference being updated. |
| `installed_version` | Optional version observed before or during the update. |
| `available_version` | Optional version available from the package manager. |
| `state` | `Waiting`, `Done`, or `Failed`. |
| `waiting` | Optional waiting details. |
| `done` | Optional successful completion details. |
| `failed` | Optional failure details. |

The builder initializes the state to `Waiting` and then attaches the payload appropriate to the `Report` variant. `Done` changes the top-level state to `Done`; `Failed` changes it to `Failed`. The state-specific optional fields prevent unrelated payloads from being populated for a terminal state.

```mermaid
classDiagram
    class StatusReporter {
        +new(publisher, store, flush)
        +report_rejected(machine_id, message, reason, detail)
        +report_superseded(machine_id, order)
        -report(event)
    }
    class PackageUpdateStatusMessage {
        +event_id
        +request_id
        +machine_id
        +at
        +source
        +package
        +installed_version
        +available_version
        +state
        +waiting
        +done
        +failed
    }
    class Waiting {
        +reason
        +phase
        +holders
        +closes_at
    }
    class Done {
        +result
        +reboot_required
        +relaunched
    }
    class Failed {
        +reason
        +exit_code
        +message
    }
    StatusReporter --> PackageUpdateStatusMessage : publishes
    PackageUpdateStatusMessage --> Waiting : optional
    PackageUpdateStatusMessage --> Done : optional
    PackageUpdateStatusMessage --> Failed : optional
```

### Waiting Details

A `Waiting` payload identifies why an update is not yet complete and which phase is active. It can also include holder information and an optional closing timestamp. The holder list supports reporting contention or other resources that keep an update pending without treating the request as failed.

### Completion Details

A `Done` payload records the update result and two operational consequences:

- `reboot_required` indicates whether the machine needs a restart.
- `relaunched` indicates whether the client or related process was relaunched as part of completion.

### Failure Details

The status model defines failure categories including manager errors, missing managers, close failures, timeouts, unsupported operations, supersession, missing packages, and packages that cannot be upgraded. `report_rejected` and `report_superseded` use this same failure contract rather than introducing a separate rejection event type.

## Status Publication Flow

```mermaid
sequenceDiagram
    participant Runner as Package Update Run Manager
    participant Reporter as Status Reporter
    participant Builder as Status Event Builder
    participant Outbox as Status Outbox
    participant Store as Result Store
    participant NATS as NATS
    Runner->>Reporter: report status outcome
    Reporter->>Builder: create event envelope
    Builder-->>Reporter: Package Update Status Message
    Reporter->>Reporter: log request and state
    Reporter->>Reporter: compute machine subject
    Reporter->>Reporter: serialize event as JSON
    Reporter->>Outbox: publish kind, subject, event id, bytes
    Outbox->>Store: persist delivery work
    Outbox->>NATS: publish when flushed
```

The exact publication timing is intentionally delegated to the outbox. Calling code can report an event without coupling its update logic to the transport acknowledgement path. The result store and flush notification are supplied when the reporter is constructed so the outbox can participate in the client's broader durable-delivery workflow.

## Rejection and Supersession Flows

```mermaid
flowchart TD
    Incoming["Incoming Package Update"] --> Accepted{{"Accepted for execution?"}}
    Accepted -->|"No"| Rejected["Build failed status from request"]
    Accepted -->|"Yes"| Pending["Pending order"]
    Pending --> Newer{{"Newer request replaces it?"}}
    Newer -->|"Yes"| Superseded["Build Superseded failure"]
    Newer -->|"No"| Processing["Continue package update processing"]
    Rejected --> Report["Report through Status Reporter"]
    Superseded --> Report
    Processing --> Report
    Report --> Delivery["Status Outbox and NATS"]
```

A rejection uses data from `PackageUpdateMessage`. A supersession uses data from `Order`. Both paths intentionally omit installed and available versions because the request did not produce a completed package-manager observation in these code paths.

## Time and Identity Semantics

The event builder generates a fresh UUID for every event and uses the current UTC time. Normal events use RFC 3339 with millisecond precision and an explicit UTC designator. The helper `rfc3339` converts a Unix timestamp to RFC 3339 with second precision and returns an empty string if the timestamp cannot be represented. This helper is available to package-update status logic that needs to turn persisted or externally supplied Unix times into wire-format timestamps.

The request identifier is not regenerated. It is copied from the original message or order, which allows consumers to correlate waiting and terminal events for one update request. The event identifier is distinct and identifies one publication event.

## Delivery and Failure Behavior

The reporter logs each event before attempting delivery. If JSON serialization fails, it logs an error and does not call the outbox. If serialization succeeds, the event is handed to the outbox with:

- outbox kind: `package-update-status`;
- subject: the machine-specific result of `package_update_status_subject(machine_id)`;
- event key: `event_id`;
- payload: serialized `PackageUpdateStatusMessage` bytes.

Transport retries and durable flushing are responsibilities of `StatusOutbox`, `ResultStore`, and the surrounding result-delivery services. The reporter itself does not expose a retry loop or a transport acknowledgement API.

## Testing Strategy

Production reporters use `Sink::Outbox`. Test builds additionally provide `Sink::Memory`, created by `StatusReporter::in_memory`. The test constructor returns both the reporter and an `Arc<Mutex<Vec<PackageUpdateStatusMessage>>>`, allowing tests to inspect events without starting NATS or the durable result path.

This design supports focused tests for:

- event construction and state selection;
- rejection reason and detail propagation;
- supersession reporting;
- request and machine correlation;
- optional state payload population;
- event ordering in the in-memory sink.

The implementation's unit tests are declared in `status_tests.rs` beside the production module in OpenFrame OSS Library.

## Related Package Update Responsibilities

The surrounding module tree separates concerns as follows:

- Package Manager Package Update Orders owns pending order state and order transitions.
- Package Manager Package Update coordinates execution and restart signals.
- Package Manager Package Update Status owns status-event construction and publication.
- Package Manager Report Publisher publishes package-manager reports produced for broader inventory or reporting use cases.
- Package Manager State represents package-manager state and presence independently of one update request.

These boundaries keep package installation and scheduling logic independent from the event-delivery mechanism. For the complete implementation and neighboring source files, refer to the [OpenFrame OSS Library package manager implementation](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager).

## Operational Considerations

When diagnosing a missing package-update status, inspect the flow in this order:

1. Confirm that the update path reached a reporting call, including rejection and supersession paths.
2. Confirm that event serialization succeeded.
3. Confirm the machine identifier used to derive the NATS subject.
4. Inspect the status outbox and result-store delivery state.
5. Verify that the NATS consumer is subscribed to the machine-specific package-update status subject.

A missing event does not necessarily mean that package execution failed. It can indicate an early rejection, a serialization error, an outbox or result-store problem, or a transport and subscription issue.

## Source Reference

- [Package Update Status Implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/package_update/status.rs)
