# Package Manager Report Publisher

The Package Manager Report Publisher reports the package-manager inventory of an OpenFrame client machine. It is implemented in the OpenFrame OSS Library and executed by the OpenFrame client supplied by OpenFrame OSS Tenant. The publisher discovers the state of every known package manager, optionally inspects package-manager dependencies, serializes the result, and publishes it through NATS.

The implementation is provided by the `openframe_agent_lib` artifact. In this repository's ecosystem facts, that Cargo dependency is pinned to version `v0.0.5`.

## Module Scope

Package Manager Report Publisher is a focused reporting service within the package-manager service area. It does not install, update, adopt, or remove packages. Those operations are handled by neighboring package-manager services. Its responsibility is to create and deliver a point-in-time state report.

The module has three public components:

- `PackageManagerReportPublisher`, the clonable publisher service.
- `new`, the constructor that supplies messaging, configuration, and reporting policy dependencies.
- `publish`, the asynchronous operation that gathers state and sends the report.

The implementation source is available in [the OpenFrame OSS Library report publisher](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/report_publisher.rs).

## Architectural Role

The publisher sits between local package-manager detection and the client's NATS messaging layer. It obtains the machine identity from `AgentConfigurationService`, uses package-manager domain functions to determine state, and delegates transport to `NatsMessagePublisher`.

```mermaid
flowchart LR
    RunManager["Package Manager Report Run Manager"] --> Publisher["Package Manager Report Publisher"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> Detection["Package Manager State Detection"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Subject["machine.<machineId>.package-managers"]
    Detection --> Report["Package Manager Report"]
    Config --> Report
    Report --> Nats
```

The report publisher is part of the `openframe-client-core` package-manager service group. Its direct implementation dependencies are:

| Dependency | Role |
| --- | --- |
| `AgentConfigurationService` | Supplies the machine identifier used to address the report. |
| `NatsMessagePublisher` | Serializes and publishes the report to NATS. |
| `ManagerId` | Enumerates the supported package managers. |
| `ManagerState` | Represents the detected state of a package manager or dependency. |
| `state_of` | Performs asynchronous package-manager state detection. |
| `Dependency` | Enumerates known package-manager dependencies and identifies their manager. |
| `Presence` | Converts dependency presence into report-facing state. |
| `console_user_present` | Supplies whether a console user is currently present to state detection. |

## Construction And Lifecycle

`PackageManagerReportPublisher::new` stores three values:

- A `NatsMessagePublisher` for outbound messaging.
- An `AgentConfigurationService` for machine identity lookup.
- A `report_dependencies` Boolean that controls whether dependency entries are included.

The publisher is `Clone`, allowing a run manager or service container to retain and pass the publisher to asynchronous execution contexts without rebuilding its dependencies.

```mermaid
flowchart TD
    Construct["Construct publisher"] --> Store["Store NATS publisher"]
    Store --> StoreConfig["Store configuration service"]
    StoreConfig --> StorePolicy["Store dependency reporting policy"]
    StorePolicy --> Ready["Publisher ready"]
    Ready --> Invoke["Invoke publish"]
```

The constructor does not perform I/O, discover package managers, or validate the machine configuration. Those activities begin when `publish` is called.

## Publish Flow

The `publish` operation follows a deterministic sequence:

1. Read the machine identifier from `AgentConfigurationService`.
2. Build the NATS subject as `machine.<machine_id>.package-managers`.
3. Determine whether a console user is present.
4. Iterate through every identifier in `ManagerId::ALL`.
5. Call `state_of` for each manager, passing the console-user status.
6. Store the results in a `BTreeMap`, keyed by `ManagerId`.
7. Select dependency entries only when dependency reporting is enabled and the owning manager is present.
8. Convert dependency presence into report state.
9. Log the manager and dependency report at info level.
10. Publish the assembled `PackageManagerReport` through NATS.

```mermaid
sequenceDiagram
    participant Run as Report Run Manager
    participant Pub as Package Manager Report Publisher
    participant Config as Agent Configuration Service
    participant Exec as Console User Detection
    participant State as Package Manager State Detection
    participant Nats as NATS Message Publisher

    Run->>Pub: publish()
    Pub->>Config: get_machine_id()
    Config-->>Pub: machine identifier
    Pub->>Exec: console_user_present()
    Exec-->>Pub: console-user status
    loop Each ManagerId in ALL
        Pub->>State: state_of(manager, console-user status)
        State-->>Pub: ManagerState
    end
    Pub->>Pub: Build dependency reports when enabled and manager is present
    Pub->>Nats: publish(subject, report)
    Nats-->>Pub: Result
    Pub-->>Run: Result
```

## Report Contract

The internal report type is serialized with `serde` and uses camel-case field names. It contains two fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `packageManagers` | Map of `ManagerId` to `ManagerState` | State of every manager in `ManagerId::ALL`. |
| `dependencies` | List of dependency reports | Optional dependency-level state entries. |

Each dependency entry contains:

| Field | Type | Meaning |
| --- | --- | --- |
| `manager` | `ManagerId` | Package manager associated with the dependency. |
| `name` | `Dependency` | The known dependency being reported. |
| `state` | `ManagerState` | Normalized dependency state. |

The manager map is a `BTreeMap`, so its serialized ordering is deterministic according to the ordering of `ManagerId`. The dependency list follows the order of `Dependency::ALL` after filtering.

## State Semantics

Manager state is obtained directly from `state_of`. Dependency state is translated from `Presence` as follows:

| Dependency presence | Reported dependency state |
| --- | --- |
| `Presence::Present` | `ManagerState::Present` |
| `Presence::Absent` | `ManagerState::Missing` |
| `Presence::Unknown` | `ManagerState::Unknown` |

Dependency entries are subject to two conditions:

- `report_dependencies` must be `true`.
- The dependency's owning manager must have `ManagerState::Present` in the manager map.

Consequently, a missing or unknown package manager suppresses dependency entries for that manager. This prevents dependency-level results from being reported when the corresponding package-manager runtime is unavailable.

```mermaid
flowchart TD
    Start["Evaluate dependency"] --> Enabled{"Dependency reporting enabled?"}
    Enabled -->|"No"| Skip["Exclude dependency"]
    Enabled -->|"Yes"| Manager["Read owning manager state"]
    Manager --> Present{"Manager present?"}
    Present -->|"No"| Skip
    Present -->|"Yes"| Presence["Read dependency presence"]
    Presence --> Map["Map Present, Absent, or Unknown to ManagerState"]
    Map --> Include["Include dependency report"]
```

## NATS Addressing

The publisher uses the constant subject suffix `package-managers`. The complete subject is created at runtime from the configured machine identifier:

```text
machine.<machine_id>.package-managers
```

The machine identifier is not hard-coded and is not accepted as an argument to `publish`; it is retrieved from `AgentConfigurationService`. If that lookup fails, `publish` returns the error and does not proceed to state collection.

The publisher also returns the result of `NatsMessagePublisher::publish`. Transport, serialization, and downstream acknowledgement behavior therefore remain the responsibility of the shared NATS publisher rather than this module.

## Error And Retry Boundaries

`publish` returns `anyhow::Result<()>`. The visible implementation has two direct fallible boundaries:

- Machine identity retrieval through `get_machine_id()`.
- NATS publication through `NatsMessagePublisher::publish`.

The state-detection calls and console-user check are asynchronous, but their exact error behavior is encapsulated by the package-manager and executor APIs. This module does not define a retry loop, persistence queue, or local outbox. Scheduling and retry policy belong to the caller, such as the Package Manager Report Run Manager or the broader client service lifecycle.

## Relationship To Neighboring Package-Manager Components

The module tree places Package Manager Report Publisher alongside the following responsibilities:

- **Package Manager Core** defines `ManagerId`, `ManagerState`, `Dependency`, `Presence`, and the manager/dependency domain vocabulary consumed by this module.
- **Package Manager State** exposes state lookup helpers used to determine manager availability.
- **Package Manager Report Run Manager** owns recurring or externally triggered report execution and is the likely lifecycle boundary for calling `publish`.
- **Package Manager Adopt** handles adoption workflows rather than inventory reporting.
- **Package Manager Package Update** coordinates package update runs and restart signals.
- **Package Manager Package Update Orders** persists and tracks update orders.
- **Package Manager Package Update Status** reports update status transitions.
- **Package Manager Update Gate Core** and **Package Manager Update Gate Decide** determine whether package changes may proceed.
- **Package Manager Support** determines whether package-manager functionality is supported on the current platform.

These components are referenced by name here to clarify boundaries; their implementation details are not duplicated in this document.

## Operational Characteristics

### Deterministic Report Assembly

All managers are visited through `ManagerId::ALL`, ensuring that the manager report has a consistent coverage set. The use of `BTreeMap` gives stable key ordering, which is useful for diagnostics, serialized comparisons, and downstream processing.

### Console-User Awareness

The publisher obtains console-user presence before manager detection and passes it to every `state_of` call. This allows manager detection to account for platform conditions that depend on an interactive user session.

### Optional Dependency Detail

The `report_dependencies` flag provides a payload-size and privacy/control boundary. When disabled, the report still contains the full package-manager state map but contains an empty dependency list. When enabled, dependency reporting remains constrained to dependencies whose package manager is detected as present.

### No Mutation Of Local Package State

The implementation only reads configuration and package-manager state, then emits a message. It does not modify installed packages, manager configuration, update orders, or client state.

## End-To-End Process

```mermaid
flowchart LR
    Trigger["Report trigger"] --> RunManager["Package Manager Report Run Manager"]
    RunManager --> Machine["Read machine ID"]
    Machine --> User["Detect console-user presence"]
    User --> Managers["Detect all package-manager states"]
    Managers --> Dependencies["Optionally detect dependency states"]
    Dependencies --> Assemble["Assemble serialized report"]
    Assemble --> Log["Write info log"]
    Log --> Publish["Publish through NATS"]
    Publish --> Consumers["Downstream package-manager reporting consumers"]
```

The final consumer set is outside this module's implementation boundary. This repository's ecosystem facts record the NATS-backed client and service delivery topology, but do not record a specific downstream consumer for this published report.

## Testing Considerations

The source file includes a test module through `report_publisher_tests.rs`. Tests for this module should preserve the following behavioral contract:

- The subject includes the configured machine identifier and the `package-managers` suffix.
- Every manager in `ManagerId::ALL` is represented in the manager map.
- Dependency entries are omitted when `report_dependencies` is `false`.
- Dependency entries are omitted when their owning manager is not present.
- `Presence` values map to the expected `ManagerState` values.
- Errors from machine identity lookup or NATS publication are returned to the caller.
- The published report contains the manager map and the filtered dependency list.

## Maintenance Guidance

When changing this module, keep the following compatibility points in mind:

1. Treat the NATS subject suffix as a wire-level contract.
2. Preserve the `packageManagers` and `dependencies` serialized field names unless all consumers are updated together.
3. Preserve the distinction between missing and unknown dependency state.
4. Do not infer dependency state when the owning package manager is absent.
5. Keep machine identity retrieval centralized in `AgentConfigurationService`.
6. Keep transport concerns in `NatsMessagePublisher` rather than adding transport logic here.
7. If report scheduling, retry, or durability requirements change, update the run-manager or result-store boundary instead of silently adding policy to `publish`.

## Summary

Package Manager Report Publisher is the read-and-publish boundary for package-manager inventory in the OpenFrame client. It combines machine identity, console-user-aware manager detection, optional dependency inspection, deterministic report assembly, structured logging, and NATS delivery. The service is intentionally side-effect limited: it observes local state and publishes a report while leaving package operations and scheduling to neighboring components.
