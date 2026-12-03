# Services Package Manager Report Publisher

## Overview

The Services Package Manager Report Publisher module reports the package-manager and package-dependency state of an OpenFrame client machine. It is implemented in the `openframe_agent_lib` client library and runs as part of the OpenFrame client included by OpenFrame OSS Tenant.

The publisher gathers the state of every package manager represented by `ManagerId::ALL`, optionally gathers dependency state, and publishes one serialized report to NATS. The report is addressed to a machine-specific subject in the form `machine.<machine-id>.package-managers`.

The implementation is provided by the [package manager report publisher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/report_publisher.rs) in OpenFrame OSS Library.

## Responsibilities

The Services Package Manager Report Publisher module has three responsibilities:

1. Store the collaborators and reporting policy required to publish a report.
2. Resolve the current machine identity and package-manager state.
3. Serialize and publish package-manager and optional dependency results through NATS.

It does not install, update, adopt, or remove packages. Those operations are separate concerns in the package-manager service family. This module observes their resulting local state and emits a report.

## Module Boundary

The module is a small asynchronous publisher. Its public surface consists of the `PackageManagerReportPublisher` type and two methods:

- `new`: constructs a publisher from a NATS publisher, an agent configuration service, and a dependency-reporting flag.
- `publish`: collects state and publishes the report, returning an error if machine identity resolution or NATS publication fails.

The implementation depends on the package-manager core types `Dependency`, `ManagerId`, and `Presence`, plus the state resolver `state_of`. These types define the inventory and the meaning of each observed state; the publisher only maps them into its wire report.

## Architecture Overview

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Publisher["Package Manager Report Publisher"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> State["Package Manager State Resolver"]
    State --> Managers["Manager Identifiers"]
    State --> Console["Console User Detection"]
    Publisher --> Dependencies["Dependency Presence Resolver"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Subject["machine.<machine-id>.package-managers"]
```

The publisher is an adapter between local package-manager inspection and the client messaging layer:

- The agent configuration service supplies the machine ID used to address the report.
- Console-user detection supplies context to `state_of`, which resolves each manager's `ManagerState`.
- `Dependency::ALL` supplies the dependency inventory when dependency reporting is enabled.
- The NATS message publisher transports the serialized `PackageManagerReport`.

## Construction And Configuration

`PackageManagerReportPublisher::new` receives three values:

| Input | Role |
| --- | --- |
| `NatsMessagePublisher` | Publishes the completed report to the machine-specific NATS subject. |
| `AgentConfigurationService` | Resolves the persisted machine ID. |
| `report_dependencies` | Controls whether dependency records are included. |

The publisher stores these values and is cloneable. Construction performs no state inspection and does not publish a message.

## Report Model

The internal report is serialized with camel-case field names:

- `package_managers`: a `BTreeMap<ManagerId, ManagerState>` containing one state for every manager in `ManagerId::ALL`.
- `dependencies`: a list of dependency records. The list is empty when dependency reporting is disabled or when no dependency belongs to a present package manager.

Each dependency record contains:

| Field | Meaning |
| --- | --- |
| `manager` | The package manager that owns the dependency. |
| `name` | The dependency identifier. |
| `state` | The dependency's normalized state. |

The use of a `BTreeMap` gives the manager portion of the report a stable key ordering during serialization. The dependency vector follows the iteration order of `Dependency::ALL` after filtering.

## State Collection Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Publisher as Report Publisher
    participant Config as Agent Configuration Service
    participant Executor as Console User Detector
    participant Resolver as State Resolver
    participant Nats as NATS Publisher

    Caller->>Publisher: publish()
    Publisher->>Config: get_machine_id()
    Config-->>Publisher: machine ID
    Publisher->>Executor: console_user_present()
    Executor-->>Publisher: console user state
    loop Each manager in ManagerId::ALL
        Publisher->>Resolver: state_of(manager, console user state)
        Resolver-->>Publisher: ManagerState
    end
    Publisher->>Nats: publish(machine subject, report)
    Nats-->>Publisher: publication result
    Publisher-->>Caller: Result
```

The collection sequence is deterministic at the orchestration level:

1. Resolve the machine ID.
2. Build the subject using the machine ID and the `package-managers` suffix.
3. Detect whether a console user is present.
4. Resolve one `ManagerState` for every manager identifier.
5. Optionally resolve dependency presence and map it to report states.
6. Log the collected values.
7. Publish the report asynchronously.

## Dependency Reporting

Dependency reporting is controlled by the `report_dependencies` constructor flag. The publisher applies two conditions before producing a dependency record:

1. Dependency reporting must be enabled.
2. The dependency's owning package manager must have state `ManagerState::Present`.

This prevents dependency records from being emitted for package managers that are not available on the machine. Dependencies associated with missing or unknown managers are omitted rather than reported as dependency failures.

For eligible dependencies, `Presence` is normalized as follows:

| Dependency Presence | Reported Manager State |
| --- | --- |
| `Presence::Present` | `ManagerState::Present` |
| `Presence::Absent` | `ManagerState::Missing` |
| `Presence::Unknown` | `ManagerState::Unknown` |

The manager's own state is copied into `package_managers`; the dependency state is emitted separately in `dependencies`.

## Publication Contract

The subject is created by combining the machine ID from `AgentConfigurationService::get_machine_id()` with the constant `package-managers` suffix:

```text
machine.<machine-id>.package-managers
```

The message body is the serialized `PackageManagerReport`. The publisher delegates transport and serialization to `NatsMessagePublisher::publish`, so connection management, NATS delivery behavior, and transport errors remain outside this module.

No HTTP endpoint is introduced by this module. Consumers receive the report through the NATS subject rather than through a request-response route.

## Error And Observability Behavior

`publish` returns `anyhow::Result<()>`. Errors can occur while resolving the machine ID or while publishing through NATS. The method does not convert failures into a successful empty report.

Before publication, the module writes an informational tracing event named `Reporting package manager state`. The event includes:

- the package-manager state map,
- the dependency report list, and
- whether a console user was detected.

The event is useful for diagnosing why a manager or dependency was classified in a particular way. Sensitive configuration values are not directly logged by this module; the machine ID is used to construct the subject but is not included as an explicit field in the tracing event.

## Integration With The Package Manager Service Family

The Services Package Manager Report Publisher module is the reporting edge of the package-manager subsystem. The surrounding package-manager components provide the state vocabulary and operational lifecycle, while this module provides the outbound observation message.

```mermaid
flowchart TD
    Core["Package Manager Core Types"] --> Resolver["State Resolver"]
    Adopt["Package Adoption Flow"] --> LocalState["Local Package State"]
    Update["Package Update Flow"] --> LocalState
    LocalState --> Resolver
    Resolver --> Publisher["Services Package Manager Report Publisher"]
    Publisher --> Report["Package Manager Report"]
    Report --> Nats["NATS Package Manager Subject"]
```

The publisher should therefore be treated as a read-and-report component. Changes to package installation or update behavior should not be duplicated here; they should be reflected through the state resolver and the package-manager model types used by this module.

## Operational Process

```mermaid
flowchart TD
    Start["Start Publish"] --> Machine["Resolve Machine ID"]
    Machine --> Subject["Build Machine Subject"]
    Subject --> Console["Detect Console User"]
    Console --> Managers["Resolve All Package Managers"]
    Managers --> DependencyGate{{"Report Dependencies?"}}
    DependencyGate -->|"No"| Empty["Use Empty Dependency List"]
    DependencyGate -->|"Yes"| Filter["Keep Dependencies For Present Managers"]
    Filter --> Map["Map Presence To Manager State"]
    Empty --> Log["Log Report Contents"]
    Map --> Log
    Log --> Publish["Publish Through NATS"]
    Publish --> Result["Return Publication Result"]
```

## Compatibility And Maintenance Notes

- Keep the `package-managers` subject suffix stable unless all report consumers are updated together.
- Preserve the machine-specific subject format because it provides the routing scope for a single client machine.
- Add new package managers through `ManagerId::ALL` and the associated state logic rather than hard-coding them in the publisher.
- Add new dependency types through `Dependency::ALL`; the publisher already applies the common manager-presence filter and state mapping.
- Keep dependency reporting optional because the constructor flag is the module's explicit payload-size and privacy control.
- Preserve the asynchronous publication path so NATS transport does not block the client with synchronous network work.

## Source And Ownership

The implementation belongs to the OpenFrame OSS Library client source and is consumed at runtime by the OpenFrame client in OpenFrame OSS Tenant. The relevant source file is:

- [report_publisher.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/report_publisher.rs)

The OpenFrame OSS Tenant repository consumes the `openframe_agent_lib` Rust artifact from OpenFrame OSS Library. This documentation describes the library component as it operates within that client runtime; it does not imply that the module exposes a standalone service or independent deployment unit.
