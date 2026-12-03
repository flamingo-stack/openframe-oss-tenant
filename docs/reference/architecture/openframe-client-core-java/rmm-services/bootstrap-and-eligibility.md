# Bootstrap And Eligibility

The Bootstrap And Eligibility module coordinates package-manager bootstrap execution for managed devices and defines the common predicate for deciding whether a device can receive a dispatch. It is implemented in the OpenFrame OSS Library's `openframe-client-core` artifact and runs as part of this repository's `openframe/services/openframe-client` service.

The module has two complementary responsibilities:

- **Package manager bootstrap:** resolve a tenant-scoped system script, suppress duplicate or overly frequent dispatches, record an execution, decrypt script environment variables, and publish the bootstrap command to the device through NATS.
- **Device dispatch eligibility:** distinguish a managed device from a device that is currently online and therefore suitable for immediate dispatch.

The implementation is supplied by the pinned `com.openframe.oss:openframe-client-core` dependency. The repository ecosystem records OpenFrame OSS Library version `7.0.11` as the upstream dependency version; the source files below are documented from the referenced library revision.

## Module Components

| Component | Responsibility | Library Source |
| --- | --- | --- |
| `PackageManagerBootstrapService` | Dispatches a package-manager bootstrap script after validating the machine, script seed, and cooldown state. | [PackageManagerBootstrapService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/PackageManagerBootstrapService.java) |
| `DeviceDispatchEligibility` | Provides reusable predicates for managed and currently dispatchable machines. | [DeviceDispatchEligibility.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceDispatchEligibility.java) |

## Architecture Overview

`PackageManagerBootstrapService` is an application service at the boundary between package-manager reporting, persisted RMM state, encrypted script configuration, and the client message channel. It does not execute the script locally. Instead, it creates an execution record and publishes a `ScriptMessage`; the OpenFrame client agent consumes that message and performs the bootstrap on the target machine.

```mermaid
flowchart LR
    Report["Package Manager Report"] --> Bootstrap["Package Manager Bootstrap Service"]
    Bootstrap --> MachineRepo["Machine Repository"]
    Bootstrap --> ScriptRepo["Script Repository"]
    Bootstrap --> ExecutionRepo["Script Execution Repository"]
    Bootstrap --> Encryption["Tenant Encryption Service"]
    Bootstrap --> Publisher["Script Bootstrap NATS Publisher"]
    Publisher --> Agent["OpenFrame Client Agent"]
    MachineRepo --> Bootstrap
    ScriptRepo --> Bootstrap
    ExecutionRepo --> Bootstrap
```

`DeviceDispatchEligibility` is a stateless utility. It reads the machine's management status and telemetry status and returns a boolean. Its online check is stricter than its managed-device check.

```mermaid
flowchart TD
    Machine["Machine"] --> Managed["Managed Check"]
    Managed --> Status["Device Status Is Connected"]
    Machine --> Online["Online Check"]
    Online --> Telemetry["Telemetry Status Is Online"]
    Status --> Dispatchable["Dispatchable"]
    Telemetry --> Dispatchable
```

## Package Manager Bootstrap Flow

The public `dispatchInstall` overload accepts a machine identifier and package-manager type. It obtains the package manager's standard bootstrap script and delegates to the overload that accepts an explicit `SystemScriptCode`. The explicit overload is useful when the caller has already selected or resolved a particular bootstrap script.

```mermaid
sequenceDiagram
    participant Reporter as Package Manager Reporter
    participant Service as Bootstrap Service
    participant Machines as Machine Repository
    participant Scripts as Script Repository
    participant Executions as Script Execution Repository
    participant Nats as Bootstrap NATS Publisher
    participant Agent as OpenFrame Client Agent
    Reporter->>Service: dispatchInstall(machineId, packageManager)
    Service->>Service: Resolve packageManager.bootstrapScript()
    Service->>Machines: Find machine by machineId
    Machines-->>Service: Machine or empty result
    Service->>Scripts: Find tenant system script by canonical name
    Scripts-->>Service: Script or empty result
    Service->>Executions: Find latest SYSTEM_BOOTSTRAP execution
    Executions-->>Service: Latest execution or empty result
    Service->>Executions: Save RUNNING execution
    Service->>Nats: Publish ScriptMessage
    Nats-->>Agent: Bootstrap script command
```

### 1. Resolve the Bootstrap Script

The package manager supplies a `PackageManagerType`. The service calls `packageManager.bootstrapScript()` to obtain the corresponding system script code, then searches for a tenant-scoped `Script` whose canonical name matches that code and whose type is `ScriptType.SYSTEM`.

A missing seeded script is not treated as a transient execution failure. The service logs a warning and ignores the report, avoiding publication of an unrecognized or untrusted script.

### 2. Validate the Machine

The service loads the machine using `MachineRepository.findByMachineId`. Unknown machines are ignored with a warning. Known machines must have a status contained by `DeviceStatus.CONNECTED`; machines in other states are ignored.

This validation is intentionally narrower than `DeviceDispatchEligibility.isDispatchable`. The bootstrap service checks management connectivity status, but the shown implementation does not call the utility's telemetry check. Consumers that require a device to be online at the moment of dispatch should apply `DeviceDispatchEligibility.isDispatchable` before invoking a dispatch operation.

### 3. Suppress Duplicate Dispatches

Before dispatching, the service queries the most recent execution for the same tenant, machine, script, and `ExecutionSource.SYSTEM_BOOTSTRAP`. Dispatch is suppressed when either condition is true:

1. The latest execution is `QUEUED` or `RUNNING`, indicating that a bootstrap is already in flight.
2. The latest dispatch timestamp is within the configured cooldown window.

Completed or failed executions outside the cooldown window do not block a new bootstrap. If no prior execution exists, dispatch proceeds immediately.

```mermaid
flowchart TD
    Start["Bootstrap Request"] --> MachineCheck{"Known Connected Machine?"}
    MachineCheck -->|"No"| IgnoreMachine["Log and Ignore"]
    MachineCheck -->|"Yes"| ScriptCheck{"Seeded System Script?"}
    ScriptCheck -->|"No"| IgnoreScript["Log and Ignore"]
    ScriptCheck -->|"Yes"| Previous["Read Latest Bootstrap Execution"]
    Previous --> InFlight{"Queued or Running?"}
    InFlight -->|"Yes"| Suppress["Suppress Dispatch"]
    InFlight -->|"No"| Cooldown{"Within Cooldown?"}
    Cooldown -->|"Yes"| Suppress
    Cooldown -->|"No"| Create["Create Execution and Publish"]
```

### 4. Record and Publish the Execution

When a request passes validation and suppression checks, the service creates a UUID execution identifier and records a `ScriptExecution` with:

- the tenant, machine, and script identifiers;
- the package-manager type;
- the script privilege level and default timeout;
- `SYSTEM_BOOTSTRAP` as the execution source;
- `RUNNING` as the initial status; and
- the current instant as both dispatch time and status-change time.

The service then publishes a `ScriptMessage` containing the execution and script details. The message includes the script body, shell, privilege level, tokenized default arguments, timeout, machine and script identifiers, and revealed environment variables.

The initial `RUNNING` state represents an accepted dispatch rather than proof that the agent has completed the script. Later result processing is responsible for progressing the execution state.

## Environment Variable Handling

Script environment variables are persisted in their stored form and revealed only while constructing the outbound message. Each value is decrypted using:

- the current tenant from `TenantIdProvider`;
- an `EncryptionContext` created for that tenant; and
- the `SCRIPT_ENV_VAR` secret purpose.

`ScriptEnvVar.revealAll` applies the decryption function to the stored variables. The resulting values are placed in the message sent to the agent, so the message path must be protected as an operational secret boundary. The service does not log the revealed values.

```mermaid
flowchart LR
    Stored["Encrypted Script Environment"] --> Reveal["ScriptEnvVar.revealAll"]
    Tenant["Current Tenant"] --> Context["Tenant Encryption Context"]
    Purpose["SCRIPT_ENV_VAR Purpose"] --> Context
    Context --> Decrypt["Encryption Service Decrypt"]
    Stored --> Decrypt
    Decrypt --> Clear["Revealed Environment Variables"]
    Clear --> Message["ScriptMessage"]
    Message --> Nats["NATS Bootstrap Channel"]
```

## Device Dispatch Eligibility

`DeviceDispatchEligibility` is a final class with a private constructor and static methods, so it cannot be instantiated or configured. It defines two levels of eligibility:

| Method | Result | Meaning |
| --- | --- | --- |
| `isManaged(machine)` | `true` when the machine is non-null and its status is in `DeviceStatus.CONNECTED`. | The device is a managed, connected device. |
| `isDispatchable(machine)` | `true` when `isManaged(machine)` is true and telemetry status is `TelemetryStatus.ONLINE`. | The device is managed and currently online for dispatch. |

The null check exists in `isManaged`, and `isDispatchable` inherits that protection through its first predicate. A null machine therefore returns `false` rather than causing a null dereference.

```mermaid
flowchart TD
    Input["Machine Input"] --> NullManaged{"Machine Exists and Is Connected?"}
    NullManaged -->|"No"| NotManaged["Not Managed"]
    NullManaged -->|"Yes"| Managed["Managed"]
    Managed --> TelemetryCheck{"Telemetry Is Online?"}
    TelemetryCheck -->|"No"| NotDispatchable["Not Dispatchable"]
    TelemetryCheck -->|"Yes"| Dispatchable["Dispatchable"]
```

## Configuration

The service is created only when the following Spring property is enabled:

```yaml
openframe:
  rmm:
    package-manager-bootstrap:
      enabled: true
      cooldown-seconds: 300
```

The `cooldown-seconds` value is injected into the service and controls suppression after the most recent bootstrap dispatch. The value `300` above is an illustrative configuration shape, not a claim about the repository's deployed default; deployments should use the value supplied by their environment configuration.

If `openframe.rmm.package-manager-bootstrap.enabled` is not `true`, Spring does not register `PackageManagerBootstrapService`, and package-manager bootstrap dispatching is disabled. The eligibility utility has no Spring property and remains available wherever the library is loaded.

## Dependencies and Collaborators

The bootstrap service depends on the following abstractions:

- **Machine repository:** resolves the tenant and current device status.
- **Script repository:** retrieves the tenant-seeded system bootstrap script.
- **Script execution repository:** reads the latest bootstrap attempt and persists the new execution ledger entry.
- **Script bootstrap NATS publisher:** delivers the command to the OpenFrame client agent.
- **Encryption service and tenant provider:** decrypt script environment variables in the correct tenant context.
- **Package-manager and RMM models:** provide script identity, execution metadata, arguments, shell, privilege, and status values.

The service therefore coordinates persistence and messaging but leaves actual package-manager installation to the client-side execution path.

## Operational Behavior and Failure Boundaries

- **Unknown machine:** logs a warning and returns without creating an execution or publishing a message.
- **Disconnected machine:** logs at debug level and returns without creating an execution or publishing a message.
- **Missing tenant bootstrap script:** logs a warning and returns without creating an execution or publishing a message.
- **In-flight execution:** suppresses the request to prevent concurrent bootstrap attempts for the same machine and script.
- **Cooldown violation:** suppresses the request to reduce repeated bootstrap activity.
- **Successful preparation:** persists the execution before publishing the message, establishing a durable execution identifier for downstream result handling.
- **Decryption or publication failure:** the shown implementation does not add a compensating state transition around these operations. Observability and recovery therefore depend on the surrounding transaction, repository, publisher, and result-processing infrastructure.

## Relationship to the Client Runtime

The module belongs to the RMM service layer of `openframe-client-core`, alongside scheduling and software-dispatch capabilities. Its position is best understood as a bootstrap prerequisite: package-manager reports can trigger a system script that prepares or repairs package-management capabilities, while the eligibility predicate provides a reusable guard for dispatch paths that need current telemetry.

```mermaid
flowchart LR
    Rmm["RMM Service Layer"] --> Bootstrap["Bootstrap And Eligibility"]
    Rmm --> Scheduling["Local Scheduling"]
    Rmm --> Software["Software Dispatch"]
    Bootstrap --> Install["Package Manager Bootstrap"]
    Bootstrap --> Eligibility["Device Dispatch Eligibility"]
    Install --> Client["OpenFrame Client Runtime"]
    Scheduling --> Client
    Software --> Client
```

## Source and Version Context

Both implementation classes are supplied by the OpenFrame OSS Library rather than defined in this repository. The consuming service is this repository's `openframe/services/openframe-client`, and the ecosystem metadata identifies the library dependency as `com.openframe.oss:openframe-client-core` version `7.0.11`.

For implementation details, consult the verified library sources:

- [PackageManagerBootstrapService source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/PackageManagerBootstrapService.java)
- [DeviceDispatchEligibility source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/DeviceDispatchEligibility.java)
