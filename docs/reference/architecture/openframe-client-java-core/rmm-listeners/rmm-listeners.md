# Rmm Listeners

## Purpose

The Rmm Listeners module is the inbound event boundary for remote monitoring and management (RMM) activity in the OpenFrame client. It consumes NATS and NATS JetStream messages produced by managed devices, converts those messages into typed domain events or reports, and delegates durable processing to RMM services.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library from OpenFrame OSS Library version `7.0.11` and runs inside this repository's `openframe-client` service. The source files are linked to the library revision supplied for this module.

## Responsibilities

- Subscribe to command, script, bootstrap-script, and software execution results.
- Extract the machine identifier from the NATS subject before handing work to application services.
- Parse result payloads into typed RMM messages.
- Consume JetStream reports for operating-system updates, package-manager discovery, and script execution acknowledgements.
- Apply explicit acknowledgement behavior for successful and permanently malformed messages.
- Drain the ordinary NATS result dispatcher during application shutdown.
- Expose OS-report processing metrics and preserve payload confidentiality in result-listener error logs.
- Arm one-time device-online schedule sentinels when a machine satisfies active schedule criteria.

## Architecture Overview

Rmm Listeners has two inbound messaging patterns. Result listeners use an ordinary NATS dispatcher and forward parsed results to `RmmResultService`. Report and acknowledgement listeners extend the shared JetStream push-listener base and use durable consumer settings, delivery subjects, and explicit message acknowledgements.

```mermaid
flowchart LR
    Device["Managed Device"] --> Nats["NATS and JetStream"]
    Nats --> Results["Execution Result Listeners"]
    Nats --> Reports["JetStream Report Listeners"]
    Results --> ResultParser["RMM Result Parser"]
    ResultParser --> ResultService["RMM Result Service"]
    Reports --> ReportServices["RMM Report Services"]
    ResultService --> Persistence["RMM State and Result Persistence"]
    ReportServices --> Persistence
    DeviceEvent["Device Came Online Event"] --> Online["Online Criteria Listener"]
    Online --> ScheduleStore["Schedule and Dispatch Repositories"]
```

## Listener Groups

### Execution Result Listeners

Execution result listeners share `AbstractRmmResultListener`. At application readiness, each creates a NATS dispatcher and subscribes to its subject. For every message, the listener extracts the machine ID, parses the payload using `RmmResultParser`, logs non-sensitive execution metadata, and calls `RmmResultService.processResult`. A failure is logged with subject and payload size, but the raw result body is deliberately excluded from the log.

- [Result Listeners](rmm-listeners/result_listeners/result_listeners.md) documents the shared lifecycle and the command, script, bootstrap-script, and software specializations.

### JetStream Report and Acknowledgement Listeners

JetStream listeners use stream and consumer configuration supplied by their superclass. They acknowledge successful messages and permanently malformed messages so those messages do not remain pending indefinitely. Unexpected processing failures are logged without acknowledgement, allowing the configured delivery mechanism to retry them.

- [JetStream Listeners](rmm-listeners/jetstream_listeners/jetstream_listeners.md) documents OS-update reports, package-manager reports, and execution acknowledgements.

### Device-Online Schedule Arming

`DeviceOnlineCriteriaArmingListener` is an application-event listener rather than a NATS consumer. When a valid `DeviceCameOnlineEvent` arrives, it finds active `DEVICE_ONLINE` schedules for the tenant, evaluates each schedule against the machine, and creates a `DeviceFirstOnlineDispatch` sentinel when no prior record exists. Repository uniqueness protects the one-time arm operation against concurrent events.

- [Device Online Arming](rmm-listeners/device_online_arming/device_online_arming.md) documents the criteria matching and idempotency behavior.

## Message Flows

### Execution Result Flow

```mermaid
sequenceDiagram
    participant Device as "Managed Device"
    participant Nats as "NATS"
    participant Listener as "Result Listener"
    participant Parser as "RMM Result Parser"
    participant Service as "RMM Result Service"

    Device->>Nats: Publish machine result
    Nats->>Listener: Deliver subject and payload
    Listener->>Listener: Extract machine ID
    Listener->>Parser: Parse typed result
    Parser-->>Listener: Typed result message
    Listener->>Service: Process result
    Service-->>Listener: Processing complete
```

### JetStream Report Flow

```mermaid
flowchart TD
    Start["JetStream message"] --> Validate["Validate subject and payload"]
    Validate -->|"Malformed permanently"| AckDrop["Acknowledge and drop"]
    Validate -->|"Valid"| Apply["Apply report or acknowledgement"]
    Apply -->|"Success"| Ack["Acknowledge"]
    Apply -->|"Unexpected failure"| Retry["Leave unacknowledged for retry"]
```

## Subject and Consumer Contracts

| Listener | Subscription or subject | Processing mode | Feature gate |
| --- | --- | --- | --- |
| Command result | `machine.*.command-execution.result` | Ordinary NATS dispatcher | Always registered |
| Script result | `machine.*.script-execution.result` | Ordinary NATS dispatcher | Always registered |
| Bootstrap script result | `machine.*.script-bootstrap-execution.result` | Ordinary NATS dispatcher | Always registered |
| Software result | `machine.*.software-execution.result` | Ordinary NATS dispatcher | `openframe.rmm.software.enabled=true` |
| OS updates | `MachineOsUpdatesMessage.SUBJECT_FILTER` | JetStream push consumer | `openframe.rmm.os-update.enabled=true` |
| Package managers | `MachinePackageManagersMessage.SUBJECT_FILTER` | JetStream push consumer | `openframe.rmm.package-manager-bootstrap.enabled=true` |
| Execution acknowledgement | `machine.*.execution.acknowledge` | JetStream push consumer | Always registered |

The OS-update and package-manager listeners derive their stream and subject filters from their message model constants. Their delivery subjects and consumer names are stable operational identifiers and should be changed only with coordinated stream-consumer configuration.

## Error Handling and Delivery Semantics

- Result listeners catch parsing and service failures inside the message callback and log metadata rather than exposing command or script output.
- Result-listener dispatchers drain for up to five seconds during destruction.
- OS-update reports distinguish malformed reports from transient failures. Malformed reports are acknowledged and dropped; valid reports are acknowledged after the facade applies them.
- Package-manager reports with invalid JSON, invalid subjects, or invalid payload structure are acknowledged and dropped. Empty package-manager maps are also acknowledged without updating state.
- Execution acknowledgements are acknowledged after deserialization and service processing. Failures remain unacknowledged.
- The device-online listener ignores events missing a machine, tenant, or machine ID and catches duplicate-key races when another event arms the same schedule concurrently.

## Dependencies and System Placement

The listeners depend on NATS connectivity, the shared NATS machine-ID extractor, typed message models, result/report application services, RMM repositories, and the JetStream listener base from OpenFrame OSS Library. The broader service publishes and consumes the following relevant OpenFrame artifacts:

- `com.openframe.oss:openframe-client-core:7.0.11` supplies this listener package and its service collaborators.
- `com.openframe.oss:openframe-data-mongo-sync:7.0.11` supplies repository-backed RMM state integration.
- `com.openframe.oss:openframe-core:7.0.11` and related NATS/data artifacts provide shared domain and messaging infrastructure.

At runtime, the listeners sit between device-facing message subjects and the client service's RMM orchestration and persistence layers. They do not own business persistence or scheduling decisions; they validate routing metadata and delegate those decisions to specialized services.

## Operational Considerations

- Verify NATS and JetStream connectivity before diagnosing listener-level failures.
- Keep subject machine-ID conventions aligned with `NatsTopicMachineIdExtractor`.
- Monitor unacknowledged JetStream deliveries and redelivery counts for transient processing failures.
- Monitor OS-report outcome metrics, including malformed and failed outcomes.
- Treat payload logging as sensitive. The result listener intentionally logs payload size instead of raw command or script output, while malformed package-manager handling currently includes the decoded payload in its warning path.
- During shutdown, allow the five-second dispatcher drain window to complete before terminating the client.

## Source References

All implementation references below are verified source files in OpenFrame OSS Library revision `7a569d782b661df3a80986fb78063b66ec1c244b`:

- [AbstractRmmResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/AbstractRmmResultListener.java)
- [CommandResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/CommandResultListener.java)
- [DeviceOnlineCriteriaArmingListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/DeviceOnlineCriteriaArmingListener.java)
- [MachineOsUpdatesListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachineOsUpdatesListener.java)
- [MachinePackageManagersListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/MachinePackageManagersListener.java)
- [ScriptBootstrapResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptBootstrapResultListener.java)
- [ScriptExecutionAcknowledgeListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptExecutionAcknowledgeListener.java)
- [ScriptResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/ScriptResultListener.java)
- [SoftwareResultListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/SoftwareResultListener.java)
