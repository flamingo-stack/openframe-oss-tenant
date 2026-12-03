# Rmm Listeners

## Overview

The Rmm Listeners module is the inbound event boundary for remote monitoring and management (RMM) activity in the OpenFrame client service. It runs from the `openframe-client-core` artifact in the OpenFrame OSS Library, pinned by this repository at version `7.0.11`. The module consumes NATS and NATS JetStream messages, identifies the target machine, validates or parses the payload, and delegates business processing to RMM services.

The module covers four message families:

- Command, script, bootstrap-script, and software execution results.
- Script execution acknowledgements.
- Operating-system update reports.
- Package-manager discovery reports.

It also listens for the application event emitted when a device comes online. That event arms one-time device-online schedule dispatch records for matching active schedules.

The implementation documented here is supplied by the OpenFrame OSS Library and is used at runtime by the repository's `openframe-client` service. The source files are linked below at the library revision represented by the supplied components.

## Architecture Overview

Rmm Listeners combines two messaging patterns:

1. Lightweight NATS dispatchers for execution-result subjects. These listeners share `AbstractRmmResultListener`, which creates a subscription after Spring application startup and forwards parsed results to `RmmResultService`.
2. JetStream push consumers for durable or operational reports. These listeners provide stream, consumer, delivery-group, and delivery-subject metadata and explicitly acknowledge successfully handled or permanently malformed messages.

The device-online listener is not a NATS consumer. It reacts to a Spring application event and persists an idempotent dispatch sentinel for every matching schedule and machine pair.

```mermaid
flowchart LR
    Agent["RMM Agent"] --> Nats["NATS and JetStream"]
    Nats --> Results["Execution Result Listeners"]
    Nats --> Reports["JetStream Report Listeners"]
    ClientEvent["Device Came Online Event"] --> Online["Device Online Criteria Arming Listener"]
    Results --> Parser["Payload Parser"]
    Parser --> ResultService["RMM Result Service"]
    Reports --> ReportServices["OS and Package Manager Services"]
    Online --> ScheduleRepo["Schedule and Dispatch Repositories"]
    ResultService --> Domain["RMM Domain State"]
    ReportServices --> Domain
    ScheduleRepo --> Domain
```

## Component Responsibilities

| Component | Input | Processing | Downstream responsibility |
| --- | --- | --- | --- |
| `AbstractRmmResultListener` | A NATS subject and byte payload | Extracts machine ID, parses a typed result, logs safe metadata, and delegates | Shared lifecycle and result handling for execution-result listeners |
| `CommandResultListener` | `machine.*.command-execution.result` | Parses `CommandResultMessage` | Processes command execution outcomes through `RmmResultService` |
| `ScriptBootstrapResultListener` | `machine.*.script-bootstrap-execution.result` | Parses `ScriptResultMessage` | Processes bootstrap-script outcomes through `RmmResultService` |
| `ScriptResultListener` | `machine.*.script-execution.result` | Parses `ScriptResultMessage` | Processes script outcomes through `RmmResultService` |
| `SoftwareResultListener` | `machine.*.software-execution.result` | Parses `ScriptResultMessage` when software processing is enabled | Processes software execution outcomes through `RmmResultService` |
| `ScriptExecutionAcknowledgeListener` | `machine.*.execution.acknowledge` | Deserializes `ScriptExecutionAcknowledgeMessage` | Records the acknowledgement through `ScriptExecutionAcknowledgeService` |
| `MachineOsUpdatesListener` | `MachineOsUpdatesMessage` JetStream records | Extracts machine ID, applies the OS report, records metrics, and acknowledges | Updates device OS state through `DeviceOsReportFacade` |
| `MachinePackageManagersListener` | `MachinePackageManagersMessage` JetStream records | Deserializes package-manager state and applies it | Updates package-manager information through `MachinePackageManagersService` |
| `DeviceOnlineCriteriaArmingListener` | `DeviceCameOnlineEvent` | Finds active device-online schedules, evaluates criteria, and inserts missing sentinels | Enables one-time online-triggered schedule dispatch |

## Execution Result Processing

`AbstractRmmResultListener` is the common template for command, script, bootstrap-script, and software results. Each concrete listener supplies three values: the NATS subject, the expected message class, and a human-readable label.

After `ApplicationReadyEvent`, the base listener creates a NATS dispatcher and subscribes to its subject. For each message, it extracts the machine ID from the subject and parses the payload with `RmmResultParser`. It logs execution ID, exit code, and timeout state, then calls `RmmResultService.processResult(machineId, resultMessage)`.

The handler deliberately logs payload size rather than raw result content when processing fails. This prevents command output or script output from being copied into error logs. During shutdown, the dispatcher drains for up to five seconds so in-flight result messages can finish cleanly.

```mermaid
sequenceDiagram
    participant NATS as "NATS Dispatcher"
    participant Listener as "RMM Result Listener"
    participant Extractor as "Machine ID Extractor"
    participant Parser as "RMM Result Parser"
    participant Service as "RMM Result Service"

    NATS->>Listener: Result message on machine subject
    Listener->>Extractor: Extract machine ID from subject
    Extractor-->>Listener: Machine ID
    Listener->>Parser: Parse payload as expected result type
    Parser-->>Listener: Typed result message
    Listener->>Service: Process result with machine ID
    Service-->>Listener: Processing complete
```

### Concrete Result Listeners

- **Command results:** `CommandResultListener` consumes `machine.*.command-execution.result` and expects `CommandResultMessage`.
- **Bootstrap-script results:** `ScriptBootstrapResultListener` consumes `machine.*.script-bootstrap-execution.result` and expects `ScriptResultMessage`.
- **Script results:** `ScriptResultListener` consumes `machine.*.script-execution.result` and expects `ScriptResultMessage`.
- **Software results:** `SoftwareResultListener` consumes `machine.*.software-execution.result`, expects `ScriptResultMessage`, and is enabled only when `openframe.rmm.software.enabled` is `true`.

## JetStream Report Processing

### Operating-System Updates

`MachineOsUpdatesListener` is enabled only when `openframe.rmm.os-update.enabled` is `true`. It uses the `MachineOsUpdatesMessage` stream and subject filter, consumer name `machine-os-updates-processor-v1`, delivery group `machine-os-updates`, and delivery subject `machine.os-updates.delivery`.

The listener records message receipt time and payload size, extracts the machine ID from the subject, and delegates the report to `DeviceOsReportFacade`. A valid report is acknowledged. A `MalformedDeviceOsReportException`, including an invalid subject, is treated as permanently malformed and acknowledged to prevent redelivery. Other exceptions are recorded as failures and left for the inherited JetStream delivery behavior.

Processing outcomes are recorded through `DeviceOsReportMetrics`, including received, handled, malformed, and failed outcomes.

### Package-Manager Reports

`MachinePackageManagersListener` is enabled only when `openframe.rmm.package-manager-bootstrap.enabled` is `true`. It uses the `MachinePackageManagersMessage` stream and subject filter, consumer name `machine-package-managers-processor-v1`, delivery group `machine-package-managers`, and delivery subject `machine.package-managers.delivery`.

The listener deserializes the UTF-8 payload and extracts the machine ID from the subject. Reports with no package-manager entries are logged and acknowledged without changing state. Valid non-empty reports are applied by `MachinePackageManagersService` and acknowledged. Jackson parsing failures and invalid subjects are treated as malformed and acknowledged. Unexpected failures are logged without acknowledgement so the message remains eligible for redelivery according to the JetStream consumer policy.

### Execution Acknowledgements

`ScriptExecutionAcknowledgeListener` consumes the `EXECUTION_ACKNOWLEDGE` stream with subject `machine.*.execution.acknowledge`. It uses consumer name `execution-acknowledge-processor-v1`, delivery group `execution-acknowledge`, and delivery subject `machine.execution.acknowledge.delivery`.

The UTF-8 payload is deserialized as `ScriptExecutionAcknowledgeMessage` and passed to `ScriptExecutionAcknowledgeService`. Successful processing is acknowledged. Exceptions are logged and are not explicitly acknowledged, preserving the possibility of redelivery.

## Device-Online Schedule Arming

`DeviceOnlineCriteriaArmingListener` handles `DeviceCameOnlineEvent`. It first rejects events without a machine, tenant ID, or machine ID. For a valid event, it queries active `ScheduleScript` records for the tenant whose trigger is `DEVICE_ONLINE`. `ScheduleDeviceTargetResolver` evaluates each schedule against the machine's criteria.

For every match, the listener checks whether a `DeviceFirstOnlineDispatch` already exists for the tenant, machine, and schedule. If not, it stores a new sentinel with the current timestamp and `NEW` status. The persistence uniqueness constraint is treated as the final concurrency guard: a raced `DuplicateKeyException` is logged at debug level and considered harmless.

This makes arming idempotent. A repeated online event does not create duplicate dispatch records, and concurrent event handling does not create two sentinels for the same schedule and machine.

```mermaid
flowchart TD
    Event["Device Came Online Event"] --> Valid{"Machine and IDs valid?"}
    Valid -->|"No"| Ignore["Ignore event"]
    Valid -->|"Yes"| Find["Find active DEVICE_ONLINE schedules"]
    Find --> Match["Evaluate machine criteria"]
    Match --> Exists{"Dispatch sentinel exists?"}
    Exists -->|"Yes"| Skip["Skip existing sentinel"]
    Exists -->|"No"| Save["Save NEW dispatch sentinel"]
    Save --> Race{"Duplicate key race?"}
    Race -->|"Yes"| Safe["Treat as already armed"]
    Race -->|"No"| Armed["Schedule is armed"]
```

## Message Acknowledgement and Failure Semantics

The listeners distinguish malformed input from transient or unexpected processing failures:

- Execution-result listeners use the shared dispatcher callback and log failures with subject and payload size. They do not expose raw result payloads in the error message.
- OS-update reports acknowledge valid and permanently malformed messages. Unexpected failures are reported to metrics and are not acknowledged in the listener.
- Package-manager reports acknowledge valid, empty, and malformed reports. Unexpected failures are logged without acknowledgement.
- Execution acknowledgements acknowledge only after deserialization and service processing succeed.
- Device-online event handling does not use message acknowledgement. Its idempotency comes from repository lookup plus the database uniqueness constraint.

These policies prevent malformed data from being retried indefinitely while retaining redelivery opportunities for failures that may be transient.

## Lifecycle and Configuration

The Spring container discovers all concrete listeners as components. Result listeners subscribe on `ApplicationReadyEvent`, which ensures the application has completed startup before subscriptions are created. Their NATS dispatchers are drained during bean destruction with a five-second timeout.

The following properties control optional listener families:

| Property | Enables |
| --- | --- |
| `openframe.rmm.os-update.enabled=true` | `MachineOsUpdatesListener` |
| `openframe.rmm.package-manager-bootstrap.enabled=true` | `MachinePackageManagersListener` |
| `openframe.rmm.software.enabled=true` | `SoftwareResultListener` |

The other listeners are component-scanned without a property condition. Stream names and subjects for JetStream listeners are defined by the corresponding message model where available, while execution-result subjects are declared directly by each concrete result listener.

## Dependencies and Runtime Placement

At runtime, Rmm Listeners are part of the `openframe-client` service and are assembled from `com.openframe.oss:openframe-client-core:7.0.11`. The listeners depend on shared library services and models for NATS connections, subject-to-machine-ID extraction, RMM result parsing, OS reporting, package-manager bootstrap, and schedule repositories.

Source files supplied for this module:

- [`AbstractRmmResultListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/AbstractRmmResultListener.java)
- [`CommandResultListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/CommandResultListener.java)
- [`DeviceOnlineCriteriaArmingListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/DeviceOnlineCriteriaArmingListener.java)
- [`MachineOsUpdatesListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachineOsUpdatesListener.java)
- [`MachinePackageManagersListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachinePackageManagersListener.java)
- [`ScriptBootstrapResultListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptBootstrapResultListener.java)
- [`ScriptExecutionAcknowledgeListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptExecutionAcknowledgeListener.java)
- [`ScriptResultListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptResultListener.java)
- [`SoftwareResultListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/SoftwareResultListener.java)

## Operational Considerations

When diagnosing this module, inspect the listener's subject, consumer name, delivery group, and acknowledgement outcome together. A successful subscription does not prove that a payload was accepted: parsing, machine-ID extraction, service processing, and acknowledgement are separate stages.

For execution results, use the execution ID, machine ID, exit code, and timeout flag from structured logs. For OS reports, inspect `DeviceOsReportMetrics` outcomes and the JetStream delivery state. For package-manager reports, distinguish an intentionally empty report from a malformed payload. For device-online schedules, inspect the dispatch sentinel and its uniqueness behavior rather than relying only on event logs.

The module intentionally delegates domain mutations to services. Changes to result interpretation, OS-update state transitions, package-manager persistence, or schedule dispatch behavior should be made in those services and repositories rather than by adding business logic to the transport listeners.
