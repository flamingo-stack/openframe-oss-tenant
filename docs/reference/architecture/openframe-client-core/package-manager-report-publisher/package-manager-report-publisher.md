# Package Manager Report Publisher

The Package Manager Report Publisher reports the package-manager state of an OpenFrame client machine to the OpenFrame backend. It is implemented in the OpenFrame OSS Library and executed by this repository's OpenFrame client through the `openframe_agent_lib` artifact.

The publisher gathers the availability of every supported package manager, optionally gathers the state of known package dependencies, and sends the resulting JSON-compatible report over NATS. The report is addressed to a machine-specific subject so the backend can associate the inventory with one client machine.

Implementation source: [Package Manager Report Publisher source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/report_publisher.rs)

## Purpose And Scope

Package Manager Report Publisher is the reporting boundary for package-manager discovery. It does not install, update, or adopt packages. Those operations are handled by the package-manager adoption and package-update services. Instead, it converts local discovery results into a stable outbound report.

Its responsibilities are to:

- Resolve the current machine identity.
- Determine whether a console user is present.
- Inspect all package managers represented by `ManagerId::ALL`.
- Optionally inspect dependencies represented by `Dependency::ALL`.
- Normalize dependency presence into report-level states.
- Publish the report to the machine-specific `package-managers` NATS subject.
- Return publishing or configuration errors to the caller.

## Architectural Context

The module belongs to the package-manager services within the OpenFrame client. The surrounding package-manager modules provide the domain types and discovery behavior used by the publisher:

- Package Manager Core defines `ManagerId`, `Dependency`, `Presence`, and the `ManagerState` value returned by discovery.
- Package Manager State supplies `state_of`, which evaluates a package manager for the current machine context.
- Package Manager Report Run Manager controls when reporting runs and can wake or schedule the publisher.
- NATS Message Publisher provides the transport abstraction used to send the report.
- Agent Configuration Service provides the persisted machine identifier.
- Package Manager Adopt and Package Manager Package Update use related package-manager state but perform operational changes rather than inventory reporting.

The implementation is part of the OpenFrame OSS Library at version `7.0.11` as consumed by OpenFrame OSS Tenant. The source file itself is supplied by the `openframe_agent_lib` artifact.

```mermaid
flowchart LR
    RunManager["Package Manager Report Run Manager"] --> Publisher["Package Manager Report Publisher"]
    Publisher --> Config["Agent Configuration Service"]
    Publisher --> State["Package Manager State"]
    State --> Core["Package Manager Core"]
    Publisher --> Nats["NATS Message Publisher"]
    Nats --> Backend["OpenFrame Backend"]
    Core --> Managers["Local Package Managers"]
```

## Component Structure

### Package Manager Report Publisher

`PackageManagerReportPublisher` is a cloneable service object with three fields:

- `nats_publisher`: the NATS transport used to publish the report.
- `config_service`: the configuration service used to retrieve the machine ID.
- `report_dependencies`: a feature switch that determines whether dependency entries are included.

The service exposes two operations:

| Component | Role |
| --- | --- |
| `new` | Constructs a publisher from transport, configuration, and dependency-reporting settings. |
| `publish` | Collects package-manager state, builds a report, and publishes it asynchronously. |

### Report Models

The report models are private to the implementation and are serialized with Serde.

`PackageManagerReport` contains:

- `package_managers`: a `BTreeMap<ManagerId, ManagerState>` containing one state for each supported manager.
- `dependencies`: a list of dependency reports. The list is empty when dependency reporting is disabled or when no dependency is eligible for reporting.

`DependencyReport` contains:

- `manager`: the package manager that owns the dependency.
- `name`: the dependency identifier.
- `state`: the normalized dependency state.

The top-level field names use camelCase during serialization. The dependency fields retain their Rust field names because the dependency report does not apply a camelCase Serde rename rule.

## Data Flow

```mermaid
flowchart TD
    Start["Publish request"] --> Machine["Read machine ID"]
    Machine --> Subject["Build machine subject"]
    Subject --> Console["Detect console user"]
    Console --> Managers["Evaluate all package managers"]
    Managers --> ManagerMap["Build manager state map"]
    ManagerMap --> DependencyGate{"Report dependencies?"}
    DependencyGate -->|"No"| Empty["Use empty dependency list"]
    DependencyGate -->|"Yes"| Eligible["Keep dependencies whose manager is present"]
    Eligible --> Presence["Map dependency presence to report state"]
    Presence --> Report["Create serialized report"]
    Empty --> Report
    Report --> Publish["Publish through NATS"]
    Publish --> Finish["Return result"]
```

## Construction

`new` accepts three values:

```rust
pub fn new(
    nats_publisher: NatsMessagePublisher,
    config_service: AgentConfigurationService,
    report_dependencies: bool,
) -> Self
```

Construction is deliberately lightweight. It stores the supplied collaborators and feature switch without performing I/O or package-manager discovery. This allows a run manager or application composition layer to create the publisher during client startup and invoke discovery only when a report is due.

## Publication Workflow

`publish` is asynchronous and returns `anyhow::Result<()>`. Its workflow is ordered as follows.

### Resolve The Machine Subject

The publisher calls `AgentConfigurationService::get_machine_id`. If the machine ID cannot be read, the operation stops before discovery or publication and returns the configuration error.

The subject is built as:

```text
machine.<machine-id>.package-managers
```

The fixed suffix is defined by `PACKAGE_MANAGERS_SUBJECT` with the value `package-managers`.

### Determine Console-User Context

The publisher calls the client executor's asynchronous console-user check. The result is passed to `state_of` for every package manager. This lets manager discovery account for environments where package-manager availability depends on an interactive user session.

### Evaluate Package Managers

For every entry in `ManagerId::ALL`, the publisher calls `state_of`. The result is inserted into a `BTreeMap` keyed by the manager ID.

The use of a sorted map gives the serialized report deterministic manager ordering. Every supported manager is represented, including managers that are missing or whose state cannot be determined.

### Select Dependencies

Dependencies are considered only when `report_dependencies` is true. A dependency is included only when its owning manager has the state `ManagerState::Present`.

This filtering prevents dependency-level claims for a manager that is not available. It also means that a dependency is not reported when its manager is missing, even if the dependency's own presence check could otherwise return a value.

### Normalize Dependency Presence

The package-manager domain uses `Presence`, while the outbound report uses `ManagerState`. The publisher maps values as follows:

| Dependency presence | Report state |
| --- | --- |
| `Presence::Present` | `ManagerState::Present` |
| `Presence::Absent` | `ManagerState::Missing` |
| `Presence::Unknown` | `ManagerState::Unknown` |

The dependency's manager and name are copied into each `DependencyReport`.

### Log And Publish

Before publishing, the publisher emits an informational tracing event containing:

- The package-manager state map.
- The dependency report list.
- Whether a console user was present.

It then calls `NatsMessagePublisher::publish` with the machine-specific subject and the report value. Transport or serialization failures are returned to the caller.

## Interaction Sequence

```mermaid
sequenceDiagram
    participant Scheduler as Package Manager Report Run Manager
    participant Publisher as Package Manager Report Publisher
    participant Config as Agent Configuration Service
    participant Executor as Client Executor
    participant State as Package Manager State
    participant Nats as NATS Message Publisher
    participant Backend as OpenFrame Backend
    Scheduler->>Publisher: publish()
    Publisher->>Config: get_machine_id()
    Config-->>Publisher: machine ID
    Publisher->>Executor: console_user_present()
    Executor-->>Publisher: console-user status
    loop Each supported manager
        Publisher->>State: state_of(manager, console-user status)
        State-->>Publisher: ManagerState
    end
    opt Dependency reporting enabled
        Publisher->>State: inspect eligible dependencies
        State-->>Publisher: dependency presence values
    end
    Publisher->>Nats: publish(machine subject, report)
    Nats->>Backend: package-manager report
    Backend-->>Nats: transport result
    Nats-->>Publisher: Result
    Publisher-->>Scheduler: Result
```

## Report Semantics

A successful report describes two related inventories.

### Package-Manager Inventory

`package_managers` contains the complete supported-manager set. Its entries distinguish at least the following outcomes through `ManagerState`:

- Present: the package manager is available.
- Missing: the package manager is not available.
- Unknown: discovery could not establish the state.

The exact manager identifiers and discovery rules are defined by Package Manager Core and Package Manager State in the OpenFrame OSS Library.

### Dependency Inventory

`dependencies` is an optional, filtered inventory. It is not a complete list of all dependencies when the feature switch is disabled. When enabled, it includes only dependencies belonging to a present package manager. Each included dependency carries a normalized state of present, missing, or unknown.

Consequently:

- An empty dependency list can mean dependency reporting is disabled.
- An empty dependency list can mean no supported manager was present.
- A missing dependency entry does not necessarily mean the dependency is absent; it may have been filtered because its manager was absent.

## Error And Retry Boundaries

The publisher does not implement its own retry loop. Errors can arise from several boundaries:

1. Machine-ID retrieval can fail in Agent Configuration Service.
2. Package-manager discovery can fail or produce an unknown state.
3. NATS publication can fail because of connection, payload, or transport conditions.

The `publish` method propagates errors through `anyhow::Result<()>`. Retry timing, wake-up behavior, and repeated execution belong to Package Manager Report Run Manager and the client service composition layer.

Discovery results that are represented as `ManagerState::Unknown` are part of a successful report; they are data, not necessarily method failures.

## Relationship To Package Operations

Package Manager Report Publisher is read-oriented and should be kept separate from package mutation workflows.

```mermaid
flowchart LR
    Report["Package Manager Report Publisher"] -->|"reads state"| State["Package Manager State"]
    Adopt["Package Manager Adopt"] -->|"adopts packages"| Operations["Package Operations"]
    Update["Package Manager Package Update"] -->|"updates packages"| Operations
    Operations --> State
    Report -->|"publishes inventory"| Transport["NATS Message Publisher"]
```

- Package Manager Adopt handles adoption requests and reports adoption outcomes.
- Package Manager Package Update coordinates update runs, restart signals, and order state.
- Package Manager Report Run Manager schedules inventory publication.
- Package Manager Report Publisher emits the current snapshot without changing local package state.

## Operational Considerations

### Deterministic Payloads

The `BTreeMap` makes manager ordering stable. This is useful for logs, tests, serialized comparisons, and backend processing that benefits from repeatable payloads.

### Feature-Gated Dependency Detail

Set `report_dependencies` according to the client deployment's reporting policy. Disabling it reduces report detail while preserving the complete package-manager inventory.

### Machine-Scoped Routing

The machine ID is part of the NATS subject rather than only the payload. Correct and stable machine identity persistence is therefore required for the backend to route and associate reports correctly.

### Console Sessions

Because the console-user result is supplied to every manager-state check, changes in session context can affect reports even when package-manager installations have not changed.

### Logging

The informational tracing event records the discovered manager map and dependency list. Operators should use the client logging configuration to collect this event when diagnosing unexpected inventory results. Sensitive transport or configuration details should be governed by the broader client logging policy.

## Testing Focus

The source file declares a dedicated test module at `report_publisher_tests.rs`. Tests for this module should validate behavior at the publisher boundary, including:

- The machine-specific subject format.
- Inclusion of every supported manager.
- Dependency filtering when dependency reporting is disabled.
- Dependency filtering when the owning manager is missing.
- Mapping of present, absent, and unknown dependency presence.
- Propagation of machine-ID and NATS publication failures.
- Successful completion after a report is published.

The test module is part of the OpenFrame OSS Library source linked above; it is not a file generated in this documentation run.

## Extension Guidance

Changes to this module should preserve the boundary between discovery and mutation. When adding a manager or dependency:

1. Add its domain definition to Package Manager Core.
2. Ensure Package Manager State can determine its state.
3. Include it in the appropriate `ALL` collection.
4. Confirm the serialized report remains compatible with backend consumers.
5. Extend publisher tests for filtering and state normalization.

When changing the NATS subject or report schema, coordinate the corresponding backend subscriber and contract processing. The publisher currently relies on the stable `machine.<machine-id>.package-managers` subject and the `packageManagers` and `dependencies` report fields.

## Summary

Package Manager Report Publisher is a small, focused reporting service with a broad integration boundary. It combines machine identity, console-session context, package-manager discovery, optional dependency inspection, and NATS delivery into one asynchronous operation. Its output is a machine-scoped snapshot, while scheduling, retries, package mutation, and backend persistence remain responsibilities of neighboring components.
