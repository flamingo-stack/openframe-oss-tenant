# Services Hostname Report Publisher

The Services Hostname Report Publisher module reports the client machine's current hostname to the OpenFrame backend. It runs once during each client startup, obtains the hostname and machine identifier from client services, builds a `HostnameReportMessage`, and publishes it over core NATS.

The publisher is implemented in the OpenFrame OSS Library and consumed at runtime by the `openframe-client` in this repository. Its implementation is available in the upstream source file [hostname_report_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/hostname_report_publisher.rs).

## Purpose And Scope

The module keeps the backend's hostname view synchronized with the device without maintaining local hostname state. This is useful when a device is renamed after installation: the next client startup sends the new value, and the backend can compare it with the previously stored hostname.

The publisher deliberately has these characteristics:

- **Startup-oriented:** It is intended to publish once per client startup.
- **Stateless:** It does not persist the previous hostname or perform old-versus-new comparison.
- **Best effort:** A failure is logged rather than propagated from the public `publish` method.
- **Self-healing:** A lost report can be retried on the next startup.
- **Non-acknowledged transport:** It uses the regular NATS publish path; the source comments identify plain core NATS as sufficient for this report.

## Architecture Overview

`HostnameReportPublisher` coordinates three collaborators. `DeviceDataFetcher` supplies the current hostname, `AgentConfigurationService` supplies the machine identifier, and `NatsMessagePublisher` sends the serialized message to a machine-specific subject.

```mermaid
flowchart LR
    Startup["Client Startup"] --> Publisher["HostnameReportPublisher"]
    Publisher --> Fetcher["DeviceDataFetcher"]
    Publisher --> Config["AgentConfigurationService"]
    Publisher --> Message["HostnameReportMessage"]
    Publisher --> Nats["NatsMessagePublisher"]
    Nats --> Subject["machine.{machine_id}.hostname"]
    Subject --> Backend["OpenFrame Backend"]
```

The implementation belongs to the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library. The tenant repository runs the client that assembles and invokes this library component; the publisher itself is not a Java service or an HTTP endpoint.

## Component Responsibilities

### HostnameReportPublisher

`HostnameReportPublisher` is a cloneable coordinator containing three service dependencies:

- `nats_publisher: NatsMessagePublisher` sends the report.
- `config_service: AgentConfigurationService` provides the machine identifier.
- `device_data_fetcher: DeviceDataFetcher` resolves the local hostname.

Its constructor, `new`, only stores these dependencies. It does not perform I/O or publish a message.

### Device Data Fetcher

`DeviceDataFetcher::get_hostname` resolves the machine's current hostname. The publisher treats the result as optional. If no hostname is available, it logs a warning and skips publication without treating the condition as a fatal error.

### Agent Configuration Service

`AgentConfigurationService::get_machine_id` provides the stable machine identifier used to route the report. The identifier is read through the client configuration service and can fail, so the error is handled by the publisher's failure boundary.

### Hostname Report Message

`HostnameReportMessage` is the payload model. Its relevant shape is a single public string field:

```rust
pub struct HostnameReportMessage {
    pub hostname: String,
}
```

The publisher copies the resolved hostname into this message before sending it.

### NATS Message Publisher

`NatsMessagePublisher::publish` sends the payload to the computed subject. The publisher does not request an acknowledgement and does not implement a local retry queue. Startup repetition provides the recovery behavior for a missed report.

## Data Flow

The normal path is short and deterministic:

1. The client startup flow invokes `HostnameReportPublisher::publish`.
2. The publisher calls `DeviceDataFetcher::get_hostname`.
3. If a hostname is present, it calls `AgentConfigurationService::get_machine_id`.
4. It constructs `HostnameReportMessage { hostname }`.
5. It formats the subject as `machine.<machine_id>.hostname`.
6. It calls `NatsMessagePublisher::publish` with the subject and payload.
7. It logs a successful report.

```mermaid
sequenceDiagram
    participant Startup as Client Startup
    participant Publisher as HostnameReportPublisher
    participant Device as DeviceDataFetcher
    participant Config as AgentConfigurationService
    participant Nats as NatsMessagePublisher
    participant Backend as OpenFrame Backend

    Startup->>Publisher: publish()
    Publisher->>Device: get_hostname()
    Device-->>Publisher: Optional hostname
    alt hostname unavailable
        Publisher-->>Publisher: Log warning and skip
    else hostname available
        Publisher->>Config: get_machine_id()
        Config-->>Publisher: machine_id or error
        Publisher->>Nats: publish(machine subject, HostnameReportMessage)
        Nats->>Backend: Core NATS message
        Backend-->>Nats: Publish result
        Publisher-->>Publisher: Log successful report
    end
```

## Subject And Payload Contract

The subject is generated locally from the machine identifier:

```text
machine.<machine_id>.hostname
```

For example, if the machine identifier is `abc123`, the subject is `machine.abc123.hostname`. The payload contains the current hostname as a string. The subject is not configurable in the shown implementation, and the code does not add timestamps, client versions, or historical hostname values.

The backend is responsible for consuming the subject and deciding whether the hostname differs from its stored value. This separation keeps the client stateless and avoids a local migration or comparison mechanism.

## Processing And Failure Behavior

The public `publish` method does not return a `Result`. It awaits an internal `try_publish` operation and logs any error at warning level:

```rust
pub async fn publish(&self) {
    if let Err(e) = self.try_publish().await {
        warn!("Failed to publish hostname report: {:#}", e);
    }
}
```

The internal processing behavior is as follows:

| Condition | Behavior | Effect on the client |
| --- | --- | --- |
| Hostname resolves and machine ID is available | Build and publish the report | Logs the hostname and subject at info level |
| Hostname cannot be resolved | Log a warning and return success from the internal operation | Skips this startup's report |
| Machine ID lookup fails | Propagate the error to `publish` | Logs a warning and does not publish |
| NATS publication fails | Propagate the error to `publish` | Logs a warning; no client crash is caused by this method |
| Report is lost after publication | No local replay in this component | The next client startup reports again |

The distinction between an unavailable hostname and an operational error is intentional. A missing hostname is handled as a normal skip, while configuration and transport failures are surfaced to the public method's logging boundary.

## Lifecycle And Concurrency

The publisher is asynchronous because it awaits NATS publication. Its `Clone` implementation allows the owning client service graph to retain or pass the publisher where needed, while the shown module does not maintain mutable report state.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> ResolvingHostname: publish()
    ResolvingHostname --> Skipped: hostname unavailable
    ResolvingHostname --> ResolvingMachineId: hostname available
    ResolvingMachineId --> Failed: machine ID error
    ResolvingMachineId --> Publishing: machine ID available
    Publishing --> Reported: NATS publish succeeds
    Publishing --> Failed: NATS publish fails
    Skipped --> [*]
    Reported --> [*]
    Failed --> [*]
```

The state diagram describes one invocation rather than persistent object state. After completion, the publisher retains no hostname, subject, or delivery record.

## Integration Boundaries

The module depends on the following client capabilities:

- **Device inspection:** Local hostname resolution through `DeviceDataFetcher`.
- **Identity configuration:** Machine ID retrieval through `AgentConfigurationService`.
- **Messaging:** NATS connectivity and serialization through `NatsMessagePublisher`.
- **Backend reconciliation:** A backend consumer that interprets `machine.<machine_id>.hostname`.

The implementation does not directly access files, databases, HTTP routes, Redis, Kafka, or a delivery outbox. It also does not own hostname persistence. Those concerns belong to the surrounding client and backend components.

## Operational Considerations

### Renamed Devices

A hostname change is detected indirectly. The client reports the current hostname on the next startup, and the backend owns comparison with its existing record. No reinstall is required.

### Missed Publications

Because the report uses a non-acknowledged core NATS publish path and has no local journal, a transient connection failure can cause the current attempt to be lost. The documented recovery mechanism is the next startup report. Operators should therefore consider client startup cadence when diagnosing stale hostname data.

### Observability

Successful reports produce an info-level message containing the hostname and subject. Missing hostnames and publication or configuration failures produce warning-level messages. The component does not expose metrics or a result object in the shown API.

### Sensitive Data

The hostname and machine-specific subject are included in logs on successful publication. Log retention and access controls should be appropriate for device-identifying information.

## Testing Guidance

Tests for this module should verify the externally observable behavior of the three branches:

1. A valid hostname and machine ID produce a `HostnameReportMessage` on `machine.<machine_id>.hostname`.
2. An unavailable hostname does not request a machine ID or publish a message.
3. Configuration and NATS errors are contained by `publish` and result in warning-level logging rather than a propagated failure.
4. Repeated invocations do not depend on state from earlier invocations.
5. A changed hostname is sent exactly as returned by the device data service.

Because the provided implementation delegates all external work, test doubles or equivalent controlled collaborators are useful for asserting subject construction, payload contents, and call ordering.

## Public API Summary

| Item | Role |
| --- | --- |
| `HostnameReportPublisher::new` | Constructs a publisher from NATS, configuration, and device-data services |
| `HostnameReportPublisher::publish` | Performs one best-effort asynchronous report and logs failures |
| `HostnameReportMessage` | Payload containing the current hostname |
| `DeviceDataFetcher::get_hostname` | Resolves the local hostname |
| `AgentConfigurationService::get_machine_id` | Supplies the machine identifier for subject routing |
| `NatsMessagePublisher::publish` | Publishes the report to NATS |

## Summary

Services Hostname Report Publisher is a small, stateless synchronization component in the OpenFrame client. It converts local hostname data into a machine-scoped NATS message, delegates reconciliation to the backend, and isolates reporting failures from the rest of the client startup path. Its simplicity is deliberate: startup repetition provides recovery, while the backend remains the authority for stored device identity.