# Hostname Report Publisher

The Hostname Report Publisher reports the client machine's current hostname to the OpenFrame backend once during client startup. It is a small, stateless service in the Rust OpenFrame client library and is run by this repository's `openframe-client` application.

Its main purpose is to let the backend detect and reconcile a device rename without requiring the client to be reinstalled. The publisher does not persist a previous hostname or compare values locally. Instead, it sends the current value and leaves historical comparison and device updates to the backend.

## Module Identity

| Property | Value |
| --- | --- |
| Display name | Hostname Report Publisher |
| Implementation | Rust service |
| Source repository | [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib) |
| Source file | [`hostname_report_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/hostname_report_publisher.rs) |
| Consumed artifact | `openframe_agent_lib` version `v0.0.5` |
| Runtime host | OpenFrame client |
| Transport | Core NATS publish |
| Delivery subject | `machine.<machine_id>.hostname` |

## Responsibilities

The Hostname Report Publisher has four responsibilities:

1. Resolve the current hostname through `DeviceDataFetcher`.
2. Retrieve the persisted machine identifier through `AgentConfigurationService`.
3. Construct a `HostnameReportMessage` containing the hostname.
4. Publish the message to the machine-specific NATS subject through `NatsMessagePublisher`.

It deliberately does not own scheduling, durable delivery, hostname history, or backend reconciliation. A later client startup repeats the report, allowing a missed report to self-heal without a local outbox or acknowledgement protocol.

## Architecture Overview

```mermaid
flowchart LR
    Startup["Client startup"] --> Publisher["Hostname Report Publisher"]
    Publisher --> Device["Device Data Fetcher"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Message["Hostname Report Message"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Subject["machine.<machine_id>.hostname"]
    Subject --> Backend["OpenFrame backend"]
```

The service is composed through dependency injection. `HostnameReportPublisher::new` receives the collaborators it needs and stores them by value. The publisher therefore has no global state and can be cloned with its derived `Clone` implementation.

## Component Relationships

| Component | Role in Hostname Report Publisher |
| --- | --- |
| `HostnameReportPublisher` | Coordinates hostname collection, message construction, and publication. |
| `DeviceDataFetcher` | Supplies the current hostname. |
| `AgentConfigurationService` | Supplies the machine identifier used to address the report. |
| `HostnameReportMessage` | Payload containing the resolved hostname. |
| `NatsMessagePublisher` | Serializes and sends the payload to NATS. |
| OpenFrame backend | Owns old-versus-new hostname comparison and device reconciliation. |

The service depends on the client library's device-data, configuration, model, and NATS publishing layers. It does not call the backend directly over HTTP and does not require a response from the receiving service.

## Public API

### `HostnameReportPublisher::new`

```rust
pub fn new(
    nats_publisher: NatsMessagePublisher,
    config_service: AgentConfigurationService,
    device_data_fetcher: DeviceDataFetcher,
) -> Self
```

Constructs a publisher from the NATS publisher, configuration service, and device data fetcher. Construction performs no hostname lookup and no network operation.

### `HostnameReportPublisher::publish`

```rust
pub async fn publish(&self)
```

Starts the report operation and returns unit regardless of whether the report succeeds. Errors from the internal operation are converted into a warning log entry:

```text
Failed to publish hostname report: <error>
```

This boundary is intentional for startup integration: failure to report a hostname does not abort the client startup path.

### Internal `try_publish`

```rust
async fn try_publish(&self) -> anyhow::Result<()>
```

The internal operation performs the actual validation, message construction, and NATS publication. It is not part of the public service interface.

## Report Data And Addressing

The payload is a `HostnameReportMessage` initialized with the hostname returned by `DeviceDataFetcher`:

```rust
let message = HostnameReportMessage {
    hostname: hostname.clone(),
};
```

The machine identifier is not included in the shown payload construction. It is used to form the NATS subject:

```text
machine.<machine_id>.hostname
```

This separates routing identity from the report body. The backend can route the message to the machine represented by the subject while receiving the current hostname as the payload.

## Publication Flow

```mermaid
sequenceDiagram
    participant Client as OpenFrame client
    participant Publisher as Hostname Report Publisher
    participant Device as Device Data Fetcher
    participant Config as Agent Configuration Service
    participant Nats as NATS Message Publisher
    participant Backend as OpenFrame backend
    Client->>Publisher: publish()
    Publisher->>Device: get_hostname()
    alt hostname unavailable
        Device-->>Publisher: None
        Publisher->>Publisher: Log warning and return success
    else hostname available
        Device-->>Publisher: hostname
        Publisher->>Config: get_machine_id()
        Config-->>Publisher: machine identifier or error
        Publisher->>Nats: publish(subject, HostnameReportMessage)
        Nats->>Backend: machine.<machine_id>.hostname
        Backend-->>Nats: Transport result
        Nats-->>Publisher: Success or error
    end
```

## Processing Sequence

1. The client invokes `publish` during startup.
2. `publish` calls the internal `try_publish` operation.
3. `DeviceDataFetcher::get_hostname` is queried.
4. If no hostname is available, the service logs a warning and returns without publishing.
5. If a hostname is available, `AgentConfigurationService::get_machine_id` supplies the machine identifier.
6. The service creates a `HostnameReportMessage` with the hostname.
7. The service formats `machine.<machine_id>.hostname` as the NATS subject.
8. `NatsMessagePublisher::publish` sends the message asynchronously.
9. A successful send is recorded in an informational log containing the hostname and subject.
10. Any error from machine-ID retrieval or NATS publication is caught by `publish` and logged as a warning.

## Failure Behavior

### Hostname Cannot Be Resolved

When `get_hostname` returns `None`, the service logs:

```text
Could not resolve hostname - skipping hostname report
```

It then returns `Ok(())` from the internal operation. This is treated as a non-fatal, intentionally skipped report rather than a failed startup operation.

### Machine Identifier Retrieval Fails

`get_machine_id` returns a `Result`. If it fails, the internal operation stops before message publication. The public `publish` method catches the error and emits a warning.

### NATS Publication Fails

If `NatsMessagePublisher::publish` returns an error, the public method also catches it and emits a warning. The service does not retry within this method and does not use an acknowledgement-based delivery path.

### Lost Or Missed Report

The implementation is stateless by design. A report lost during one startup is expected to be sent again at the next startup. This makes repeated startup publication the recovery mechanism and avoids local hostname snapshots or durable report state.

## State And Delivery Model

```mermaid
stateDiagram-v2
    [*] --> ResolvingHostname
    ResolvingHostname --> Skipped: hostname unavailable
    ResolvingHostname --> LoadingMachineId: hostname available
    LoadingMachineId --> Publishing: machine ID available
    LoadingMachineId --> ReportedFailure: configuration error
    Publishing --> Reported: NATS publish succeeds
    Publishing --> ReportedFailure: NATS publish fails
    Skipped --> [*]
    Reported --> [*]
    ReportedFailure --> [*]
```

The service holds only its injected collaborators. It does not retain the last hostname, publication status, retry count, or backend response. Consequently:

- A hostname change is reported naturally on the next startup.
- A report is not deduplicated by the client.
- Backend comparison and persistence remain backend responsibilities.
- A failed publication does not block the client from continuing its startup flow.

## Logging And Observability

The service uses the `tracing` crate with two levels:

| Event | Level | Meaning |
| --- | --- | --- |
| Hostname cannot be resolved | `warn` | No report was attempted. |
| Machine-ID or NATS operation fails | `warn` | The report operation failed. |
| Report successfully published | `info` | The hostname and destination subject were sent. |

The success message includes the hostname and subject. Operational logs can therefore verify both the reported value and the machine-specific routing address. The failure path includes the formatted error chain through `{:#}`.

## Operational Considerations

- The NATS connection and client configuration must already be available when startup invokes the publisher.
- The machine identifier must be available from the agent configuration service for publication to proceed.
- Hostname resolution is a prerequisite for sending a report.
- The destination subject is derived from the machine identifier and should be treated as part of the client-to-backend messaging contract.
- Because the method uses plain Core NATS publication, callers should not interpret completion of `publish` as backend acknowledgement.
- Repeated startup publication is expected and should be handled idempotently by the backend reconciliation logic.

## Scope And Non-Goals

The Hostname Report Publisher does not:

- schedule periodic hostname polling;
- persist hostname history;
- compare the current hostname with a previous value;
- rename devices locally;
- retry failed sends inside the publisher;
- wait for a backend acknowledgement;
- expose an HTTP endpoint; or
- terminate the client when reporting fails.

These boundaries keep the service focused on a single startup-time report and allow the backend to remain the source of truth for device identity reconciliation.

## Source Reference

The implementation and its authoritative comments are maintained in the OpenFrame OSS Library source file [`hostname_report_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/hostname_report_publisher.rs).