# Rmm Listeners

## Purpose

The Rmm Listeners module is the inbound event boundary for remote monitoring and management (RMM) activity in the OpenFrame client. It consumes NATS and NATS JetStream messages produced by endpoint agents, extracts the target machine, validates or parses the payload, and delegates durable business processing to RMM services.

The module runs in the `openframe-client` service but its implementation is supplied by the pinned `com.openframe.oss:openframe-client-core` library from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/). The tenant consumes that library at version `7.0.11`.

## Architecture Overview

Rmm Listeners has three ingestion patterns:

- **Direct result listeners** subscribe to wildcard NATS subjects for command, script, bootstrap-script, and software results.
- **JetStream listeners** consume durable streams for operating-system reports, package-manager reports, and execution acknowledgements.
- **Application-event listeners** react to a device-coming-online event and arm eligible one-time schedules in persistence.

```mermaid
flowchart LR
    Agent["Endpoint agent"] --> Nats["NATS and JetStream"]
    Nats --> Results["Direct result listeners"]
    Nats --> Reports["JetStream report listeners"]
    Client["Client lifecycle events"] --> Online["Device-online arming listener"]
    Results --> ResultService["RMM result service"]
    Reports --> ReportServices["OS and package services"]
    Online --> ScheduleStore["Dispatch repositories"]
    ResultService --> Domain["RMM domain processing"]
    ReportServices --> Domain
    ScheduleStore --> Schedulers["RMM schedulers"]
```

## Component Responsibilities

### Direct Result Processing

`AbstractRmmResultListener` is the shared template for result messages. When Spring publishes `ApplicationReadyEvent`, it creates a NATS dispatcher and subscribes to a component-defined subject. Each message is mapped to a machine identifier with `NatsTopicMachineIdExtractor`, deserialized by `RmmResultParser`, logged using non-payload metadata, and passed to `RmmResultService.processResult`. During shutdown, the dispatcher is drained for up to five seconds.

The concrete listeners specialize only the subject, message class, and log label:

| Listener | Subject | Message type | Activation |
| --- | --- | --- | --- |
| `CommandResultListener` | `machine.*.command-execution.result` | `CommandResultMessage` | Always enabled |
| `ScriptResultListener` | `machine.*.script-execution.result` | `ScriptResultMessage` | Always enabled |
| `ScriptBootstrapResultListener` | `machine.*.script-bootstrap-execution.result` | `ScriptResultMessage` | Always enabled |
| `SoftwareResultListener` | `machine.*.software-execution.result` | `ScriptResultMessage` | `openframe.rmm.software.enabled=true` |

A parsing or processing failure is logged with subject and payload size, rather than raw command or script output. This limits accidental disclosure of sensitive execution data while allowing the NATS dispatcher to continue handling later messages.

### Device-Online Schedule Arming

`DeviceOnlineCriteriaArmingListener` handles `DeviceCameOnlineEvent`. It ignores incomplete events, selects active tenant schedules whose trigger is `DEVICE_ONLINE`, and asks `ScheduleDeviceTargetResolver` whether each schedule matches the machine. Matching schedules create a `DeviceFirstOnlineDispatch` sentinel with status `NEW`.

The operation is idempotent at the `(tenant, machine, schedule)` level. An existing record is left unchanged, and a concurrent insert racing on the unique key is treated as an expected condition. Later scheduling components can use the persisted sentinel to dispatch the one-time action.

### JetStream Operating-System Reports

`MachineOsUpdatesListener` is enabled by `openframe.rmm.os-update.enabled=true`. It consumes the `MachineOsUpdatesMessage` stream and subject filter through a durable consumer named `machine-os-updates-processor-v1`, using delivery group `machine-os-updates` and delivery subject `machine.os-updates.delivery`.

The listener records receipt and processing metrics, extracts the machine identifier, and delegates report application to `DeviceOsReportFacade`. Valid reports are acknowledged. Permanently malformed reports, including invalid subjects, are logged and acknowledged so they do not redeliver forever. Unexpected failures are recorded as failed outcomes and are not acknowledged by this handler, allowing JetStream redelivery according to the shared listener policy.

### JetStream Package-Manager Reports

`MachinePackageManagersListener` is enabled by `openframe.rmm.package-manager-bootstrap.enabled=true`. It consumes the `MachinePackageManagersMessage` stream with durable consumer `machine-package-managers-processor-v1`, delivery group `machine-package-managers`, and delivery subject `machine.package-managers.delivery`.

The JSON payload is converted into a package-manager map. Empty reports are acknowledged without changing state. Valid non-empty reports are applied through `MachinePackageManagersService` and acknowledged. Jackson or subject-validation errors are treated as permanently malformed and acknowledged; unexpected service failures are logged without acknowledgement so the message can be retried.

### Execution Acknowledgements

`ScriptExecutionAcknowledgeListener` consumes stream `EXECUTION_ACKNOWLEDGE` on `machine.*.execution.acknowledge`, with consumer `execution-acknowledge-processor-v1`, delivery group `execution-acknowledge`, and delivery subject `machine.execution.acknowledge.delivery`. It deserializes `ScriptExecutionAcknowledgeMessage`, delegates to `ScriptExecutionAcknowledgeService`, and acknowledges successful processing. Failures are logged without acknowledgement.

## Message Processing Flows

### Result Message Flow

```mermaid
sequenceDiagram
    participant Agent as "Endpoint agent"
    participant Nats as "NATS subject"
    participant Listener as "RMM result listener"
    participant Parser as "RMM result parser"
    participant Service as "RMM result service"

    Agent->>Nats: Publish execution result
    Nats->>Listener: Deliver matching subject
    Listener->>Parser: Parse payload and message type
    Parser-->>Listener: Typed result message
    Listener->>Service: Process machine and result
    Service-->>Listener: Complete domain handling
```

### JetStream Report Flow

```mermaid
flowchart TD
    Published["Agent report published"] --> Consumer["Durable JetStream consumer"]
    Consumer --> Validate["Extract machine and validate payload"]
    Validate -->|"Malformed"| Drop["Log and acknowledge"]
    Validate -->|"Valid"| Apply["Apply through domain service"]
    Apply -->|"Success"| Ack["Acknowledge message"]
    Apply -->|"Unexpected failure"| Retry["Leave unacknowledged for retry"]
```

## Reliability and Safety Guarantees

- **Startup lifecycle:** direct listeners subscribe after application readiness, avoiding subscriptions during incomplete Spring initialization.
- **Graceful shutdown:** direct dispatchers drain before destruction, reducing in-flight message loss during service termination.
- **Idempotent schedule arming:** repository lookup plus duplicate-key handling protects the device-online sentinel against repeated online events and races.
- **Malformed-message isolation:** invalid OS and package-manager messages are acknowledged and do not block the stream indefinitely.
- **Retry semantics:** unexpected JetStream processing failures are not acknowledged by the affected handlers, preserving redelivery behavior.
- **Payload hygiene:** direct result failures log metadata and payload size, while report handlers should be reviewed carefully because malformed package-manager logs include payload text.
- **Feature isolation:** OS-update, package-manager, and software-result consumers are independently controlled by Spring properties.

## Configuration and Operational Dependencies

The listeners require a configured NATS connection and the shared parsing, machine-ID extraction, and RMM service beans supplied by the OpenFrame client core. JetStream listeners additionally depend on the streams and consumer delivery subjects named above. The downstream services persist or publish the resulting state; this module itself coordinates ingestion and acknowledgement rather than implementing the RMM business rules.

For deployment, configure the corresponding `openframe.rmm.*.enabled` properties consistently with the streams and agent capabilities installed in the environment. Monitor listener startup logs, acknowledgement failures, redelivery counts, and the OS report metrics emitted by `DeviceOsReportMetrics`.

## Detailed Sub-Modules

- [Result Listeners](result-listeners.md) documents the shared direct-subscription template and command, script, bootstrap-script, and software result consumers.
- [Jetstream Listeners](jetstream-listeners.md) documents durable processing for operating-system, package-manager, and execution-acknowledgement messages.
- [Device Online Arming](device-online-arming.md) documents criteria matching and idempotent schedule sentinel creation.

## Source Components

The implementation is in the OpenFrame OSS Library, not in this tenant repository. The source files are:

- [AbstractRmmResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/AbstractRmmResultListener.java)
- [CommandResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/CommandResultListener.java)
- [DeviceOnlineCriteriaArmingListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/DeviceOnlineCriteriaArmingListener.java)
- [MachineOsUpdatesListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachineOsUpdatesListener.java)
- [MachinePackageManagersListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachinePackageManagersListener.java)
- [ScriptBootstrapResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptBootstrapResultListener.java)
- [ScriptExecutionAcknowledgeListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptExecutionAcknowledgeListener.java)
- [ScriptResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptResultListener.java)
- [SoftwareResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/SoftwareResultListener.java)
