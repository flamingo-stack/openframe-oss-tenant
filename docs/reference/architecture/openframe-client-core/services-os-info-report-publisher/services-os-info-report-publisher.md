# Services Os Info Report Publisher

The Services Os Info Report Publisher module is a small asynchronous reporting service from the `openframe_agent_lib` artifact used by the OpenFrame client. It reads the client machine's current operating-system version, combines that value with the locally configured machine identity, and publishes an `OsInfoReportMessage` to NATS.

The module is implemented in the OpenFrame OSS Library and is assembled into the OpenFrame OSS Tenant through the `openframe_client` Cargo artifact, pinned at version `0.0.5` in the repository ecosystem. The implementation source is [os_info_report_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_info_report_publisher.rs).

## Purpose

The Services Os Info Report Publisher keeps the server-side device record informed about the operating system running on an OpenFrame client. Its responsibilities are deliberately narrow:

- Resolve the current operating-system version through the platform abstraction.
- Obtain the machine identifier from the agent configuration service.
- Build the machine-specific NATS subject.
- Publish an `OsInfoReportMessage` containing the OS version and optional build information.
- Log successful publication or warn when reporting cannot be completed.

It does not discover the machine identifier, persist OS data, schedule recurring execution, or interpret the report on the server. Those concerns belong to the client configuration, platform, runtime orchestration, messaging, and server-side consumer layers respectively.

## Module Context

This module belongs to the `openframe-client-core` portion of the OpenFrame client. The repository consumes the implementation from the OpenFrame OSS Library rather than defining the Rust service locally.

At runtime, the publisher collaborates with two injected services:

- `AgentConfigurationService`, which supplies the configured machine identifier.
- `NatsMessagePublisher`, which serializes and sends the report to NATS.

It also uses the platform OS-version abstraction and the `OsInfoReportMessage` model from the client library.

```mermaid
flowchart LR
    Platform["Platform OS Version"] --> Publisher["OsInfoReportPublisher"]
    Config["AgentConfigurationService"] --> Publisher
    Publisher --> Message["OsInfoReportMessage"]
    Publisher --> Nats["NatsMessagePublisher"]
    Nats --> Broker["NATS Broker"]
    Broker --> Server["OpenFrame Server Consumers"]
```

## Architecture Overview

`OsInfoReportPublisher` is a stateless, cloneable façade around two runtime dependencies. The struct stores the dependencies and exposes a public `publish` method. The actual work is isolated in a private `try_publish` method so that operational failures are converted into a warning at the public boundary.

```mermaid
classDiagram
    class OsInfoReportPublisher {
        -NatsMessagePublisher nats_publisher
        -AgentConfigurationService config_service
        +new(nats_publisher, config_service) OsInfoReportPublisher
        +publish() async
        -try_publish() async Result
    }
    class AgentConfigurationService {
        +get_machine_id() Result
    }
    class NatsMessagePublisher {
        +publish(subject, message) async Result
    }
    class OsInfoReportMessage {
        +os_version
        +os_build
    }
    class PlatformOsVersion {
        +current() OsVersion
    }
    OsInfoReportPublisher --> AgentConfigurationService : reads machine ID
    OsInfoReportPublisher --> NatsMessagePublisher : publishes message
    OsInfoReportPublisher ..> PlatformOsVersion : reads current OS
    OsInfoReportPublisher ..> OsInfoReportMessage : constructs
```

## Core Components

### OsInfoReportPublisher

`OsInfoReportPublisher` owns the dependencies required to report OS information:

- `nats_publisher: NatsMessagePublisher`
- `config_service: AgentConfigurationService`

The type derives `Clone`, allowing the client runtime to copy the service handle when building tasks or passing it into asynchronous orchestration. The type does not contain mutable report state or a local queue.

### new

`new` constructs a publisher from an existing NATS publisher and agent configuration service. Dependency injection keeps transport and configuration concerns outside the reporting logic and makes the component compatible with the client service graph.

Conceptually, construction follows this contract:

```text
OsInfoReportPublisher = {
  nats_publisher: injected NatsMessagePublisher,
  config_service: injected AgentConfigurationService
}
```

### publish

`publish` is the public asynchronous entry point. It calls `try_publish` and catches any returned error. Failures are logged with a warning rather than propagated to the caller:

```text
publish()
  -> try_publish()
  -> on error: warn("Failed to publish OS info report")
```

This boundary makes OS reporting best effort. A failure to report inventory does not directly fail the broader client service or terminate the client process.

### try_publish

`try_publish` performs the report pipeline and returns `Result<()>`:

1. Calls `os_version::current()`.
2. Clones the resolved OS version.
3. If no OS version is available, logs a warning and returns success without publishing.
4. Reads the machine ID using `config_service.get_machine_id()`.
5. Builds the subject `machine.{machine_id}.os-info`.
6. Creates an `OsInfoReportMessage` with `os_version` and `os_build`.
7. Publishes the message asynchronously through `NatsMessagePublisher`.
8. Logs the message and subject after successful publication.

## Data Flow

The report contains the OS version and OS build returned by the platform abstraction. The machine ID is not placed in the payload in this implementation; it is encoded into the NATS subject.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Publisher as OsInfoReportPublisher
    participant OS as Platform OS Version
    participant Config as Agent Configuration Service
    participant NATS as NATS Message Publisher
    participant Broker as NATS Broker

    Runtime->>Publisher: publish()
    Publisher->>OS: current()
    OS-->>Publisher: OS version and optional build
    alt OS version unavailable
        Publisher-->>Runtime: warning, no report
    else OS version available
        Publisher->>Config: get_machine_id()
        Config-->>Publisher: machine ID
        Publisher->>Publisher: Build subject and message
        Publisher->>NATS: publish(subject, message)
        NATS->>Broker: Send serialized report
        Broker-->>NATS: Publish result
        NATS-->>Publisher: Success or error
        Publisher-->>Runtime: Log result and return
    end
```

## Message Contract

The publisher constructs `OsInfoReportMessage` with two values:

| Field | Source | Meaning |
| --- | --- | --- |
| `os_version` | `os.version` from `os_version::current()` | The resolved operating-system version. |
| `os_build` | `os.build` from `os_version::current()` | The operating-system build identifier, when available. |

The implementation requires `os_version` to be present. An absent version is treated as a non-error condition: the publisher warns and skips the report. The build value is copied as-is and may be absent according to the platform result.

## NATS Subject Routing

The subject is generated with the following format:

```text
machine.{machine_id}.os-info
```

For example, a machine ID of `abc123` produces:

```text
machine.abc123.os-info
```

The subject provides device-level routing without adding the machine ID to the message body. Consumers should subscribe to the machine-specific subject or to an appropriate NATS wildcard established by the surrounding OpenFrame messaging contract.

The publisher itself does not configure the broker, retry a failed publish, or acknowledge a downstream consumer. Those behaviors are delegated to `NatsMessagePublisher` and the broader client messaging runtime.

## Processing States

```mermaid
stateDiagram-v2
    [*] --> ResolvingOs
    ResolvingOs --> Skipped: Version missing
    ResolvingOs --> ReadingMachineId: Version available
    ReadingMachineId --> BuildingReport: Machine ID read
    ReadingMachineId --> Failed: Configuration error
    BuildingReport --> Publishing: Subject and message built
    Publishing --> Reported: NATS publish succeeds
    Publishing --> Failed: NATS publish fails
    Skipped --> [*]
    Reported --> [*]
    Failed --> Warned
    Warned --> [*]
```

The public `publish` method turns both configuration and NATS errors into the `Warned` terminal behavior. The missing-version path returns normally after logging because it is an expected inability to produce a complete report rather than an operational exception.

## Error Handling And Resilience

The implementation has three relevant outcomes:

### Successful Report

When the OS version exists, the machine ID can be read, and NATS accepts the publication, the service logs an informational message containing the report and subject.

### Skipped Report

When `os_version::current()` does not provide a version, the service logs that it could not resolve the OS version and returns without attempting to read the machine ID or contact NATS.

### Failed Report

When reading the machine ID fails or the NATS publisher returns an error, `try_publish` returns the error. The public `publish` method catches it and emits a warning containing the error context. No local retry, persistent outbox write, or backoff is implemented in this module.

This design prevents a telemetry or inventory report problem from becoming a fatal client lifecycle error, while retaining an operational signal in logs.

## Lifecycle And Invocation

The supplied component exposes no scheduler or background loop. It is intended to be invoked by another client service or run manager at the point where the client should report its current OS information. The caller controls frequency and lifecycle.

A typical invocation relationship is:

```mermaid
flowchart TD
    Start["Client Lifecycle Event"] --> Invoke["Invoke publish()"]
    Invoke --> Resolve["Resolve current OS"]
    Resolve --> Identity["Read machine ID"]
    Identity --> Build["Build machine subject and report"]
    Build --> Send["Publish through NATS"]
    Send --> Observe["Write informational log"]
```

Because the publisher reads current platform data on each call, repeated invocations can reflect OS changes after an upgrade or reinstallation. The module does not compare the new value with a previously reported value.

## Dependency Responsibilities

| Dependency | Responsibility in this module |
| --- | --- |
| Platform OS-version abstraction | Supplies the current OS version and optional build. |
| `AgentConfigurationService` | Supplies the configured machine ID. |
| `OsInfoReportMessage` | Defines the report payload shape. |
| `NatsMessagePublisher` | Sends the payload asynchronously to the generated subject. |
| NATS infrastructure | Transports the report to server-side consumers. |

The OpenFrame OSS Tenant provides the runtime environment and client configuration used by the assembled service. The implementation itself comes from the OpenFrame OSS Library artifact `openframe_agent_lib`.

## Observability

The module uses tracing logs at two levels:

- `warn`: emitted when the OS version is unavailable or when the complete publish operation fails.
- `info`: emitted after a successful publish and includes the report and destination subject.

These logs are the only observability emitted directly by the module. Metrics, structured delivery tracking, retries, and durable recovery must be supplied by surrounding client services if required.

## Testing Boundary

The source file declares a test module at `os_info_report_publisher_tests.rs`, but the test implementation is not included in the supplied component excerpt. Based on the public behavior, tests should verify:

- `new` stores the injected dependencies.
- A resolved OS version produces the expected `machine.{machine_id}.os-info` subject.
- The payload contains the OS version and optional build.
- A missing OS version skips publication.
- A configuration failure is logged by `publish` rather than propagated.
- A NATS publication failure is logged by `publish` rather than propagated.

Tests should avoid assuming that the publisher retries or persists failed reports, because neither behavior is implemented by this module.

## Operational Considerations

- The machine ID becomes part of the NATS subject, so it must be compatible with the subject naming rules used by the messaging layer.
- A missing OS version is silent from a transport perspective: no message is sent and no retry is scheduled here.
- Reporting is best effort and depends on the availability of local configuration and NATS connectivity.
- The publisher does not own authentication or connection establishment; those are responsibilities of the injected services and client runtime.
- The publisher does not expose a result to its caller through `publish`; callers can observe failures through tracing output.

## Summary

Services Os Info Report Publisher is a focused adapter between local platform inventory and OpenFrame messaging. It obtains the current OS details, routes them to a machine-specific NATS subject, and isolates reporting failures from the main client lifecycle. Its small surface area makes it easy to compose, while its lack of scheduling, persistence, and retry logic keeps those policies in the services that orchestrate it.
