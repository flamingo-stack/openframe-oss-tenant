# Jetstream Listeners

The Jetstream Listeners sub-module consumes durable RMM reports and acknowledgements through `AbstractJetStreamPushListener`. It is supplied by `com.openframe.oss:openframe-client-core:7.0.11`.

## Components

| Listener | Stream and subject | Gate | Delegate |
| --- | --- | --- | --- |
| `MachineOsUpdatesListener` | `MachineOsUpdatesMessage.STREAM` and `SUBJECT_FILTER` | `openframe.rmm.os-update.enabled=true` | `DeviceOsReportFacade` |
| `MachinePackageManagersListener` | `MachinePackageManagersMessage.STREAM` and `SUBJECT_FILTER` | `openframe.rmm.package-manager-bootstrap.enabled=true` | `MachinePackageManagersService` |
| `ScriptExecutionAcknowledgeListener` | `EXECUTION_ACKNOWLEDGE`, `machine.*.execution.acknowledge` | Always active | `ScriptExecutionAcknowledgeService` |

Each listener defines a stable consumer name, delivery group, and delivery subject. OS-update processing records receipt and outcome metrics. Package-manager reports with no entries are acknowledged without updating state.

## Acknowledgement Rules

- Successful domain processing is acknowledged.
- Permanently malformed OS-update and package-manager messages are acknowledged and dropped.
- Unexpected processing failures remain unacknowledged so JetStream redelivery can apply.
- Script acknowledgement failures use the log-and-no-ack path.

```mermaid
flowchart TD
    Message["JetStream message"] --> Validate["Decode and validate"]
    Validate -->|"Permanent input defect"| Drop["Acknowledge and drop"]
    Validate -->|"Valid"| Apply["Apply domain operation"]
    Apply -->|"Success"| Ack["Acknowledge"]
    Apply -->|"Unexpected failure"| Retry["Leave unacknowledged"]
```

## Source

Implementation is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm).
