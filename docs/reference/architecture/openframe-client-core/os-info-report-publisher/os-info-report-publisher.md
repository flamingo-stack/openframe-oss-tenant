# Os Info Report Publisher

The Os Info Report Publisher module reports the client machine's operating-system version to the OpenFrame control plane. It is implemented in the `openframe_agent_lib` Rust artifact and runs as part of the `openframe-client` service supplied by OpenFrame OSS Library.

The publisher combines three responsibilities:

- Read the current operating-system version from the platform abstraction.
- Resolve the enrolled machine identifier from the agent configuration service.
- Publish an `OsInfoReportMessage` to NATS using a machine-specific subject.

The module is intentionally best effort. Its public `publish` method catches failures, logs a warning, and does not propagate an error to the caller.

## Source And Ownership

The implementation is maintained in OpenFrame OSS Library and consumed at runtime by this repository's client service:

- Source file: [`os_info_report_publisher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_info_report_publisher.rs)
- Artifact: `openframe_agent_lib`
- Owning service: `openframe-client`
- Primary type: `OsInfoReportPublisher`
- Main operations: `new`, `publish`, and the private `try_publish`

## Role In The Client

The publisher is a small outbound reporting adapter. It does not discover operating-system facts itself and does not persist reports locally. Instead, it delegates platform detection to `platform::os_version`, identity lookup to `AgentConfigurationService`, and message delivery to `NatsMessagePublisher`.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Publisher["Os Info Report Publisher"]
    Publisher --> OS["Platform OS Version"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Subject["machine.<machine-id>.os-info"]
    Subject --> ControlPlane["OpenFrame Control Plane"]
```

## Architecture

`OsInfoReportPublisher` owns two collaborators:

| Component | Responsibility | Use By This Module |
|---|---|---|
| `NatsMessagePublisher` | Serializes and sends messages through NATS | Publishes the report to the computed subject |
| `AgentConfigurationService` | Provides persisted agent configuration and identity | Supplies the machine identifier |
| `platform::os_version` | Platform-specific operating-system detection | Supplies the current OS version and optional build |
| `OsInfoReportMessage` | Wire-model for the report payload | Carries `os_version` and `os_build` |

The publisher is `Clone`, allowing the client runtime to retain or pass it to asynchronous tasks when required by the surrounding service lifecycle. The constructor stores the injected collaborators without performing I/O.

## Public API

### `OsInfoReportPublisher::new`

```rust
pub fn new(
    nats_publisher: NatsMessagePublisher,
    config_service: AgentConfigurationService,
) -> Self
```

Constructs a publisher from an existing NATS publisher and agent configuration service. Construction is synchronous and does not inspect the operating system, read configuration, or contact NATS.

### `OsInfoReportPublisher::publish`

```rust
pub async fn publish(&self)
```

Starts one report attempt. The method deliberately exposes no `Result` to its caller. Any error returned by the internal attempt is logged with a warning:

```text
Failed to publish OS info report: <error>
```

This boundary prevents a failure in telemetry or inventory reporting from interrupting the primary client process.

### Internal `try_publish`

```rust
async fn try_publish(&self) -> anyhow::Result<()>
```

Performs the fallible work in order: detect the OS, validate that a version exists, read the machine ID, construct the subject and payload, and publish the message.

## Report Data

The message is built as follows:

| Field | Source | Behavior |
|---|---|---|
| `os_version` | `os_version::current().version` | Required for publication; no version means the report is skipped |
| `os_build` | `os_version::current().build` | Copied into the message and may be absent according to the platform result |
| Subject machine identifier | `AgentConfigurationService::get_machine_id()` | Required to construct the NATS subject |

The subject format is:

```text
machine.<machine-id>.os-info
```

The machine ID is inserted into the subject returned by the configuration service. The code does not add a separate retry, deduplication, or persistence layer in this module.

## Publication Flow

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Publisher as Os Info Report Publisher
    participant OS as Platform OS Version
    participant Config as Agent Configuration Service
    participant NATS as NATS Message Publisher

    Runtime->>Publisher: publish()
    Publisher->>OS: current()
    OS-->>Publisher: OS version and optional build
    alt OS version is unavailable
        Publisher-->>Runtime: return after warning
    else OS version is available
        Publisher->>Config: get_machine_id()
        Config-->>Publisher: machine ID
        Publisher->>NATS: publish(subject, message)
        NATS-->>Publisher: success or error
        Publisher-->>Runtime: return, logging failures internally
    end
```

## Processing Steps

1. `publish` invokes the private asynchronous `try_publish` operation.
2. `try_publish` calls `os_version::current()` to obtain platform information.
3. If the returned version is absent, the publisher logs that the OS version could not be resolved and exits successfully without sending a message.
4. If a version is present, the publisher calls `get_machine_id()` on `AgentConfigurationService`.
5. The publisher formats the subject as `machine.<machine-id>.os-info`.
6. It creates an `OsInfoReportMessage` containing the version and build values.
7. It delegates delivery to `NatsMessagePublisher::publish`.
8. On success, it logs the message and subject at info level. On any fallible error, `publish` logs a warning and returns to its caller.

## Failure And Availability Semantics

The module distinguishes between an expected absence of data and an operational failure:

- **Missing OS version:** The publisher logs a warning and skips the report. This is treated as a successful no-op by the outer method.
- **Machine ID lookup failure:** The configuration error aborts the attempt and is logged by `publish`.
- **NATS publication failure:** The NATS error aborts the attempt and is logged by `publish`.
- **Unexpected error in the attempt:** Any `anyhow::Error` returned by `try_publish` is contained by the public method.

There is no explicit retry or backoff in the shown implementation. Repetition, scheduling, or retry behavior must therefore be supplied by the service that invokes `publish`, if applicable.

## Dependencies And Boundaries

The module depends on the following neighboring client capabilities:

- The platform OS-version provider must return a current `OsVersion` value.
- The agent configuration service must have access to the enrolled machine ID.
- The NATS publisher must be connected and able to serialize and send `OsInfoReportMessage` values.
- The receiving OpenFrame service must understand the `machine.<machine-id>.os-info` subject and the corresponding message model.

The publisher does not own connection establishment, agent registration, machine-ID creation, NATS reconnection, or server-side report processing. Those concerns remain in their respective client services and control-plane components.

## Observability

Successful publication produces an info-level event containing the message and subject:

```text
Reported OS info on machine.<machine-id>.os-info
```

Failure to publish produces a warning containing the formatted error. A missing version produces a warning explaining that the report was skipped. These logs provide the primary operational visibility exposed directly by this module.

## Concurrency And Lifecycle Considerations

`publish` is asynchronous because message delivery is asynchronous. The method borrows the publisher, so callers can retain shared ownership of the configured publisher while an individual report is in flight. The implementation itself does not maintain mutable report state, counters, timers, or an in-progress flag.

Because the method returns after handling its own error, callers should not use its return value to determine whether a report was delivered. Delivery success is observable through the module's log output or through the underlying NATS and control-plane observability mechanisms.

## Testing Considerations

The source file declares a colocated test module at `os_info_report_publisher_tests.rs`. Tests for this module should verify the observable contract rather than internal implementation details:

- A resolved OS version produces an `OsInfoReportMessage` with the expected version and build.
- The subject includes the configured machine ID in the expected `machine.<machine-id>.os-info` format.
- An unavailable OS version does not invoke message publication.
- A machine-ID lookup failure does not escape through `publish`.
- A NATS publication failure does not escape through `publish`.

Tests should also account for platform-dependent OS-version behavior, especially the possibility that the build value is optional.

## Summary

Os Info Report Publisher is the client-side bridge between local operating-system detection and OpenFrame machine inventory reporting. It performs a single best-effort publication using a machine-scoped NATS subject, safely skips incomplete OS data, and contains configuration or transport failures so that reporting cannot bring down the client runtime.
