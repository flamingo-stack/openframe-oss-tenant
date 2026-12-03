# Hostname Report Publisher

The Hostname Report Publisher reports the client machine's current hostname to the OpenFrame backend during client startup. It is a small, stateless Rust service from the `openframe_agent_lib` artifact, consumed by the OpenFrame client runtime in OpenFrame OSS Tenant.

Its design deliberately keeps comparison and reconciliation on the backend. The client only resolves the current hostname, obtains the persisted machine identity, constructs a NATS subject, and publishes a `HostnameReportMessage`.

## Purpose And Scope

The Hostname Report Publisher addresses hostname changes after installation. A device can be renamed locally without reinstalling the OpenFrame client. By publishing the current hostname on every startup, the backend receives a fresh value and can compare it with its previously recorded value.

The module is responsible for:

- Resolving the current hostname through `DeviceDataFetcher`.
- Loading the client machine ID through `AgentConfigurationService`.
- Creating a `HostnameReportMessage` containing the hostname.
- Publishing the message through `NatsMessagePublisher`.
- Logging successful publication and recoverable failures.

The module is not responsible for persisting hostname state, comparing old and new hostnames, retrying individual messages, or acknowledging a backend response.

## Source And Ownership

The implementation is supplied by OpenFrame OSS Library and runs as part of this repository's OpenFrame client:

- Source file: [`hostname_report_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/hostname_report_publisher.rs)
- Artifact: `openframe_agent_lib`
- Consumed version recorded for this repository: `v0.0.5`
- Primary type: `HostnameReportPublisher`
- Main operations: `new` and `publish`

## Architecture Overview

The service is an orchestration layer over three collaborators. It does not own any external connection or durable state.

```mermaid
flowchart LR
    ClientStartup["OpenFrame Client Startup"] --> Publisher["Hostname Report Publisher"]
    Publisher --> DeviceFetcher["Device Data Fetcher"]
    Publisher --> ConfigService["Agent Configuration Service"]
    Publisher --> NatsPublisher["NATS Message Publisher"]
    DeviceFetcher --> Hostname["Current Hostname"]
    ConfigService --> MachineId["Persisted Machine ID"]
    NatsPublisher --> Nats["Core NATS"]
    Nats --> Backend["OpenFrame Backend"]
```

### Collaborator Responsibilities

| Collaborator | Contribution to the report flow |
| --- | --- |
| `DeviceDataFetcher` | Supplies the current hostname through `get_hostname()`. |
| `AgentConfigurationService` | Supplies the machine identity through `get_machine_id()`. |
| `NatsMessagePublisher` | Publishes the serialized message to the computed subject. |
| `HostnameReportMessage` | Carries the hostname payload sent to NATS. |

These collaborators are injected into `HostnameReportPublisher`, which keeps the publisher independently testable and avoids embedding platform-specific hostname or configuration logic in the reporting service.

## Runtime Data Flow

A successful publication follows a short synchronous preparation path followed by an asynchronous NATS send.

```mermaid
flowchart TD
    Start["Startup Invokes publish"] --> Resolve["Resolve Current Hostname"]
    Resolve -->|"hostname available"| Identity["Read Machine ID"]
    Resolve -->|"hostname unavailable"| Skip["Warn and Skip Report"]
    Identity --> Build["Build Hostname Report Message"]
    Build --> Subject["Build machine dot ID dot hostname Subject"]
    Subject --> Publish["Publish Through NATS Publisher"]
    Publish -->|"success"| LogSuccess["Log Reported Hostname"]
    Publish -->|"failure"| LogFailure["Warn About Publication Failure"]
```

The subject format is:

```text
machine.<machine_id>.hostname
```

The literal subject prefix is `machine`, followed by the configured machine ID and the `hostname` suffix. The payload is a `HostnameReportMessage` whose `hostname` field contains the resolved hostname.

## Component Interaction

The following sequence describes the calls made by `publish` and its private helper.

```mermaid
sequenceDiagram
    participant Startup as Client Startup
    participant Publisher as Hostname Report Publisher
    participant Device as Device Data Fetcher
    participant Config as Agent Configuration Service
    participant Nats as NATS Message Publisher
    Startup->>Publisher: publish()
    Publisher->>Publisher: try_publish()
    Publisher->>Device: get_hostname()
    alt hostname unavailable
        Device-->>Publisher: None
        Publisher-->>Publisher: warn and return success
    else hostname available
        Device-->>Publisher: hostname
        Publisher->>Config: get_machine_id()
        Config-->>Publisher: machine ID or error
        Publisher->>Publisher: create HostnameReportMessage
        Publisher->>Nats: publish(subject, message)
        alt NATS publish succeeds
            Nats-->>Publisher: success
            Publisher-->>Publisher: info log
        else NATS publish fails
            Nats-->>Publisher: error
            Publisher-->>Publisher: warn log
        end
    end
    Publisher-->>Startup: return
```

## Core Type And Construction

`HostnameReportPublisher` is a clonable service containing these fields:

- `nats_publisher: NatsMessagePublisher`
- `config_service: AgentConfigurationService`
- `device_data_fetcher: DeviceDataFetcher`

The constructor is:

```rust
pub fn new(
    nats_publisher: NatsMessagePublisher,
    config_service: AgentConfigurationService,
    device_data_fetcher: DeviceDataFetcher,
) -> Self
```

`new` only stores the supplied collaborators. It does not resolve the hostname, read configuration, connect to NATS, or publish a message.

## Publication Behavior

### Hostname Resolution

`publish` begins by calling `DeviceDataFetcher::get_hostname`.

- When a hostname is returned, publication continues.
- When no hostname is returned, the service logs `Could not resolve hostname - skipping hostname report` and returns without attempting to read the machine ID or publish to NATS.

This makes an unavailable local hostname a controlled skip rather than a failed startup operation.

### Machine Identity

When hostname resolution succeeds, the service calls `AgentConfigurationService::get_machine_id`. This operation returns a result. An error stops the attempt and is handled by the outer `publish` method.

The machine ID is used for routing, not included as a field in the message shown by this implementation. The hostname payload is constructed as:

```rust
let message = HostnameReportMessage {
    hostname: hostname.clone(),
};
```

### NATS Subject And Payload

The publisher constructs the subject as:

```rust
let subject = format!("machine.{}.hostname", machine_id);
```

It then invokes the generic NATS publisher with the subject and `HostnameReportMessage`. The implementation uses a plain publish operation rather than an acknowledged publish. This matches the stateless startup-report design: a later client startup can send the hostname again if a previous report was lost.

### Logging

A successful send produces an informational log containing the hostname and subject:

```text
Reported hostname '<hostname>' on machine.<machine_id>.hostname
```

The outer method catches errors from machine-ID lookup or NATS publication and emits a warning:

```text
Failed to publish hostname report: <error>
```

The method does not propagate that error to its caller.

## Error And Recovery Semantics

The service has three relevant outcomes:

| Condition | Result | External effect |
| --- | --- | --- |
| Hostname cannot be resolved | Skip | Warning is logged; no NATS message is sent. |
| Machine ID lookup fails | Abort this attempt | Warning is logged by `publish`; no message is sent. |
| NATS publication fails | Abort this attempt | Warning is logged; a later startup can report again. |
| NATS publication succeeds | Complete | Informational log is emitted. |

The public `publish` method returns `()`. Consequently, report failure is isolated from the caller's startup control flow. The module relies on future client startups for self-healing rather than maintaining a local retry queue.

## State And Delivery Model

The Hostname Report Publisher is stateless between calls:

1. It does not retain the last hostname.
2. It does not store a pending report on disk.
3. It does not compare the current hostname with a previous value.
4. It does not wait for a backend acknowledgement.
5. It sends once for each invocation, normally once per client startup.

The backend owns old-versus-new hostname comparison. This separation prevents duplicated reconciliation logic in the client and means that a missed report can be corrected by the next startup.

## Operational Considerations

### Startup Ordering

The caller must provide initialized collaborators before invoking `publish`:

- `DeviceDataFetcher` must be able to inspect the local machine.
- `AgentConfigurationService` must have access to the persisted machine ID.
- `NatsMessagePublisher` must be configured with the client's NATS connection.

The implementation itself does not establish or validate those dependencies.

### Observability

Operators can use the warning and informational log entries to distinguish the main failure points:

- `Could not resolve hostname` indicates a local device-data issue.
- `Failed to publish hostname report` indicates a machine-ID or NATS-path failure.
- `Reported hostname` indicates that the publish call completed successfully.

The implementation does not expose a dedicated metric or delivery identifier for this report.

### Duplicate Reports

Repeated reports are expected. Because the service publishes on startup and does not deduplicate locally, the receiving backend must tolerate repeated hostname values for the same machine subject.

## Relationship To Nearby Client Services

The Hostname Report Publisher belongs to the OpenFrame client service layer. Its closest functional collaborators in the supplied module tree are:

- `device-data-fetcher`, which provides the local hostname.
- `agent-configuration-service`, which provides the machine ID.
- `nats-message-publisher`, which performs transport.
- `models-hostname-report`, which defines `HostnameReportMessage`.

It follows the same broad publisher pattern as the client's machine heartbeat, machine timezone, OS information, and OS updates report publishers, but this module only reports the hostname and has no periodic run manager in the supplied implementation.

## Summary

Hostname Report Publisher is a deliberately small startup-time integration point. It combines a locally resolved hostname with the persisted machine identity, publishes a `HostnameReportMessage` to `machine.<machine_id>.hostname`, and logs failures without interrupting the client. Its stateless behavior and backend-owned reconciliation provide eventual correction when a hostname changes or an individual NATS publish is lost.
