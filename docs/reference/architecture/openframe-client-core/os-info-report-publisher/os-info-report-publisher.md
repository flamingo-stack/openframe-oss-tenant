# Os Info Report Publisher

## Overview

The **Os Info Report Publisher** is a Rust service in the OpenFrame client runtime. It collects the host operating system version, associates that information with the enrolled machine identifier, and publishes an `OsInfoReportMessage` to NATS for downstream processing.

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and runs as part of this repository's OpenFrame client service. Its source is available in [the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/os_info_report_publisher.rs).

The module has a deliberately narrow responsibility:

- Resolve the current operating-system information.
- Stop without publishing when an OS version cannot be determined.
- Read the machine identifier from the agent configuration service.
- Build a machine-scoped NATS subject.
- Publish the OS version and optional build information.
- Log successful publication and contain failures at the service boundary.

## Runtime Context

OpenFrame OSS Tenant consumes the OpenFrame OSS Library's `openframe_agent_lib` artifact at version `v0.0.5`. The Os Info Report Publisher is part of the library's `openframe-client` implementation rather than tenant-specific application code. The tenant supplies the runtime environment and client deployment in which the publisher executes.

The publisher depends directly on two client services and one data model:

| Dependency | Responsibility in this module |
| --- | --- |
| `os_version::current` | Detects the current host operating-system version and build information. |
| `AgentConfigurationService` | Provides the enrolled machine identifier. |
| `NatsMessagePublisher` | Serializes and sends the report to the selected NATS subject. |
| `OsInfoReportMessage` | Carries the OS version and OS build fields. |

The module does not itself define scheduling, machine registration, NATS connection management, retry persistence, or downstream storage. Those concerns belong to the surrounding client services and the server-side consumers.

## Architecture

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Publisher["Os Info Report Publisher"]
    Publisher --> OsVersion["OS Version Provider"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Message["Os Info Report Message"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Subject["machine.<machine_id>.os-info"]
    Subject --> Consumers["Downstream OpenFrame Consumers"]
```

The publisher is constructed with already-initialized collaborators. This keeps environment detection, identity lookup, and transport concerns outside the publisher while allowing the service to coordinate the complete report operation.

## Components

### `OsInfoReportPublisher`

`OsInfoReportPublisher` is a cloneable service object containing:

- A `NatsMessagePublisher` used to send the report.
- An `AgentConfigurationService` used to retrieve the machine identifier.

The type exposes a constructor and an asynchronous public publishing method. The lower-level operation is private, so callers receive a stable fire-and-log interface rather than transport or configuration errors directly.

### `new`

`new` accepts a NATS publisher and an agent configuration service, stores both dependencies, and returns an initialized `OsInfoReportPublisher`.

Construction does not perform OS detection, read configuration, connect to NATS, or publish a message. Those actions are deferred until `publish` is called.

### `publish`

`publish` is the public asynchronous entry point. It invokes the internal publication workflow and logs a warning if any step returns an error.

Its error-handling behavior is important: the method does not return a `Result`. A failure to read the machine identifier or a failure to publish through NATS is converted into a warning containing the error details. This makes the publisher suitable for background client workflows where a reporting failure should not terminate the caller.

### `try_publish`

`try_publish` contains the actual workflow and returns `anyhow::Result<()>` internally. It performs the following operations in order:

1. Calls `os_version::current()`.
2. Clones the detected OS version.
3. Skips the report if the version is absent.
4. Reads the machine identifier through `config_service.get_machine_id()`.
5. Creates the subject `machine.<machine_id>.os-info`.
6. Constructs an `OsInfoReportMessage` with the OS version and detected build.
7. Publishes the message through `nats_publisher.publish`.
8. Logs the published message and subject at info level.

## Publication Flow

```mermaid
flowchart TD
    Start["publish called"] --> Detect["Read current OS information"]
    Detect --> HasVersion{"OS version available?"}
    HasVersion -->|"No"| Skip["Warn and skip report"]
    HasVersion -->|"Yes"| Machine["Read machine identifier"]
    Machine --> Subject["Build machine-scoped subject"]
    Subject --> Build["Create OsInfoReportMessage"]
    Build --> Send["Publish through NATS"]
    Send --> Sent["Log successful report"]
    Machine -->|"Error"| Failure["Warn and finish"]
    Send -->|"Error"| Failure
    Skip --> Finish["Return to caller"]
    Sent --> Finish
    Failure --> Finish
```

## Message Construction

The report contains the values obtained during the current invocation:

| Message field | Source | Behavior |
| --- | --- | --- |
| `os_version` | `os_version::current().version` | Required for publication. If absent, no message is sent. |
| `os_build` | `os_version::current().build` | Passed through as the detected build value; the code does not independently validate or normalize it. |

The machine identifier is not placed in the message shown by this implementation. Instead, it scopes the NATS subject, allowing consumers to associate the payload with a particular enrolled machine.

## NATS Subject Convention

The subject is generated with the following pattern:

```text
machine.<machine_id>.os-info
```

For example, a machine identifier such as `abc123` produces the subject `machine.abc123.os-info`. The implementation obtains the identifier from `AgentConfigurationService` and interpolates it directly into the subject string.

Because the subject is machine-specific, downstream subscribers can consume OS reports by machine identity or by an appropriate broader NATS subject pattern. The broader subscription behavior is outside the supplied module.

## Error and Edge-Case Behavior

### OS Version Is Unavailable

When `os_version::current()` does not provide a version, the publisher logs a warning and returns successfully from the internal workflow. This is treated as a non-publication condition rather than an operational error:

- No machine identifier is requested.
- No NATS subject is built.
- No message is sent.
- The public `publish` method does not emit an additional failure warning because the internal operation completed successfully.

### Machine Identifier Lookup Fails

If `get_machine_id()` returns an error, the internal workflow stops and propagates the error to `publish`. The public method logs `Failed to publish OS info report` with the error details and then returns.

### NATS Publication Fails

If the NATS publisher returns an error, the same boundary behavior applies: the error is propagated internally, logged by `publish`, and not returned to the caller.

### Successful Publication

After the NATS publisher accepts the message, the module logs the message and its subject at info level. This log confirms that the publisher completed its send operation; it does not establish how or when a downstream service processes the report.

## Interaction With Surrounding Client Services

The module fits into the larger client service layer as a reporting component:

```mermaid
sequenceDiagram
    participant Runtime as OpenFrame Client Runtime
    participant Publisher as Os Info Report Publisher
    participant OS as OS Version Provider
    participant Config as Agent Configuration Service
    participant NATS as NATS Message Publisher
    participant Server as Downstream Consumer
    Runtime->>Publisher: publish()
    Publisher->>OS: current()
    OS-->>Publisher: version and build
    Publisher->>Config: get_machine_id()
    Config-->>Publisher: machine identifier
    Publisher->>NATS: publish(subject, message)
    NATS-->>Server: machine-scoped OS report
    Publisher-->>Runtime: complete, including contained failures
```

The surrounding services shown in the module tree provide related capabilities, but they are not called directly by the supplied implementation. In particular, the OS version provider supplies local platform data, the configuration service supplies persistent client identity, and the NATS publisher abstracts message transport and serialization.

## Lifecycle and Operational Characteristics

- **Instantiation:** Dependency injection through `new`.
- **Execution:** Asynchronous, because NATS publication is asynchronous.
- **State:** The publisher stores collaborators but does not maintain report history or deduplication state.
- **Persistence:** No local report persistence is performed in this module.
- **Retry behavior:** No retry loop or backoff is implemented here. Any retry policy must be provided by the caller, the NATS publisher, or a surrounding run manager.
- **Logging:** Warnings cover missing OS version and failed publication; successful sends are logged at info level.
- **Concurrency:** The type is cloneable, allowing the surrounding runtime to retain or pass copies. The supplied code does not impose its own synchronization policy.

## Security and Data Scope

The payload is limited to the detected OS version and build. The machine identifier is used to construct the routing subject. The implementation does not collect user credentials, command output, installed software, or arbitrary host files.

Subject construction and message publication rely on the configuration and NATS abstractions supplied to the service. Authentication, TLS, connection lifecycle, authorization, and server-side access control are therefore responsibilities of the configured client runtime and transport layer rather than this module.

## Maintenance Guidance

When changing this module, preserve the following behavioral contracts unless the surrounding protocol is changed at the same time:

1. Do not publish a report without a resolvable OS version.
2. Keep the machine-specific subject format compatible with existing consumers.
3. Keep machine identity lookup separate from OS detection.
4. Preserve the non-panicking public boundary for background reporting.
5. Update the `OsInfoReportMessage` contract and downstream consumers together if fields change.
6. Keep source-level changes aligned with the OpenFrame OSS Library implementation because this tenant runs the library artifact rather than a local copy of the service.

## Summary

The Os Info Report Publisher is a small integration service that turns local platform metadata into a machine-scoped NATS event. Its core workflow is intentionally linear: detect the OS, verify that a version exists, obtain the machine identity, construct the report, and publish it. Missing OS data is skipped gracefully, while configuration and transport failures are logged at the public boundary so background client operation can continue.
