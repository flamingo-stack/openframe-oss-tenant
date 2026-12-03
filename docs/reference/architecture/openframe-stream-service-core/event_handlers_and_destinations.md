# Event Handlers And Destinations

The Event Handlers And Destinations module is the event-routing and persistence layer of the OpenFrame stream service. It consumes deserialized Debezium change events and routes them to the appropriate operational or analytical destination.

The module is supplied by the `com.openframe.oss:openframe-stream-service-core` library at version `7.0.11` and runs in this repository's `openframe-stream` service. Its handlers cover three broad workloads:

- Converting general Debezium tool events into analytical events for Kafka and Loki.
- Updating persisted command and script execution history from RMM result events.
- Reconciling Fleet host software changes into the tenant device-software projection.

The source components documented here are in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler).

## Responsibilities

Event Handlers And Destinations provides a common dispatch model while allowing each destination to define its own validation, transformation, retry, idempotency, and persistence behavior.

| Handler area | Input | Destination | Primary responsibility |
| --- | --- | --- | --- |
| Generic Debezium handlers | `DeserializedDebeziumMessage` | Handler-specific | Validate, transform, and dispatch by operation type |
| Kafka event handling | Debezium tool event | Kafka integrated-tool-events topic | Publish `IntegratedToolEvent` records for analytical processing |
| Loki event handling | Debezium tool event | Loki event log | Persist searchable tool-event logs with retry handling |
| Command execution | Command result event | Mongo command history | Complete a tracked command execution row |
| Script execution | Script result event | Mongo execution history | Complete a tracked script execution and related schedule state |
| Device software | Fleet host-software CDC event | Mongo device software | Reconcile the complete software projection for a device |

## Architecture Overview

The module separates generic event lifecycle mechanics from destination-specific behavior. General handlers inherit operation decoding and transformation flow from the Debezium hierarchy. RMM and software handlers implement the lower-level message-handler contract directly because they need specialized correlation and reconciliation logic.

```mermaid
flowchart LR
    Debezium["Debezium Events"] --> Dispatch["Stream Dispatch"]
    Dispatch --> Generic["Generic Message Handler"]
    Dispatch --> Rmm["RMM Result Handlers"]
    Dispatch --> Software["Device Software Handler"]
    Generic --> Kafka["Kafka Destination"]
    Generic --> Loki["Loki Destination"]
    Rmm --> CommandHistory["Mongo Command History"]
    Rmm --> ScriptHistory["Mongo Execution History"]
    Software --> SoftwareProjection["Mongo Device Software"]
    Kafka --> Analytics["Analytical Consumers"]
    Loki --> Logs["Searchable Tool Logs"]
```

## Common Handler Lifecycle

`GenericMessageHandler` defines the reusable template for handlers that transform a Debezium message into a destination-specific object. It creates a rebuilt Jackson mapper configured to interpret empty strings as null objects, then executes the following sequence:

1. Validate the incoming message.
2. Transform the Debezium message and enrichment data.
3. Decode the Debezium operation code.
4. Dispatch to the operation-specific method.

The operation mapping is defined by `DebeziumMessageHandler`:

| Debezium operation | `OperationType` | Default behavior in destination handlers |
| --- | --- | --- |
| `c` | `CREATE` | Write or publish the transformed event |
| `r` | `READ` | Treat as a write or publish |
| `u` | `UPDATE` | Treat as a write or publish |
| `d` | `DELETE` | No destination action by the provided Kafka and Loki handlers |

An unknown or absent operation produces no operation dispatch. The base class also permits subclasses to reject a message before transformation.

```mermaid
flowchart TD
    Input["Deserialized Debezium Message"] --> Valid["Validate Message"]
    Valid -->|"Accepted"| Transform["Transform With Enrichment"]
    Valid -->|"Rejected"| Drop["Drop Event"]
    Transform --> Operation["Decode Operation"]
    Operation --> Create["CREATE"]
    Operation --> Read["READ"]
    Operation --> Update["UPDATE"]
    Operation --> Delete["DELETE"]
    Create --> Destination["Destination Action"]
    Read --> Destination
    Update --> Destination
    Delete --> Noop["No Operation By Default"]
```

Source: [GenericMessageHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/GenericMessageHandler.java) and [DebeziumMessageHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/DebeziumMessageHandler.java).

## Kafka Event Handling

`DebeziumKafkaMessageHandler` specializes the generic lifecycle for analytical integrated-tool events.

### Validation

A message must satisfy both checks:

- Its visibility flag must be true.
- The injected `DebeziumEventValidator` must accept it.

The validator is intentionally pluggable. `DebeziumEventValidator` defines the contract, while `TenantIdRequiredDebeziumEventValidator` is the primary implementation shown in the source. It rejects events without a resolved, non-blank tenant ID and logs the tool-event identifier.

### Transformation And Publishing

The handler maps the Debezium message and optional `IntegratedToolEnrichedData` to an `IntegratedToolEvent` through `LogEventMapper`. CREATE, READ, and UPDATE all publish to the configured topic using the retrying Kafka producer. DELETE is intentionally a no-op in the provided implementation.

The message key is selected in this order:

1. Device ID combined with tool type.
2. User ID combined with tool type.
3. Tool type alone.

This gives device-scoped events a stable key while retaining a usable fallback for events that are not associated with a device or user.

`TenantDebeziumKafkaMessageHandler` supplies the tenant deployment variant. It is a Spring component conditional on the presence of `OssTenantRetryingKafkaProducer` and reads the outbound topic from `openframe.oss-tenant.kafka.topics.outbound.integrated-tool-events`.

```mermaid
sequenceDiagram
    participant Event as Debezium Event
    participant Handler as Tenant Kafka Handler
    participant Validator as Event Validator
    participant Mapper as Log Event Mapper
    participant Kafka as Retrying Kafka Producer

    Event->>Handler: handle(message, enrichment)
    Handler->>Validator: isValid(message)
    Validator-->>Handler: accepted or rejected
    Handler->>Mapper: toIntegratedToolEvent(message, enrichment)
    Mapper-->>Handler: IntegratedToolEvent
    Handler->>Kafka: publish(topic, stable key, event)
    Kafka-->>Handler: publish result
```

Sources: [DebeziumKafkaMessageHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/DebeziumKafkaMessageHandler.java), [TenantDebeziumKafkaMessageHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/TenantDebeziumKafkaMessageHandler.java), [DebeziumEventValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/DebeziumEventValidator.java), and [TenantIdRequiredDebeziumEventValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/TenantIdRequiredDebeziumEventValidator.java).

## Loki Event Handling

`LokiLogEventHandler` maps valid Debezium tool events to `LokiLogEvent` records and persists them through `LokiLogEventRepository`.

The handler uses a six-attempt retry policy with exponential backoff. The first delay is one second, the multiplier is two, and the delay is capped at thirty seconds. Loki push and query failures are retryable. A rejected push is not retryable, because the rejection indicates that another condition must be evaluated instead of repeating the request.

When Loki rejects an event, the handler performs a lookup using tenant ID, tool type, event timestamp, and tool-event ID:

- If the event is already present, the rejection is treated as an idempotent duplicate.
- If the event is absent, the handler logs that the event details were lost.

CREATE, READ, and UPDATE all use the persistence path. DELETE is a no-op in the provided implementation.

```mermaid
flowchart TD
    LokiInput["Debezium Tool Event"] --> LokiValid["Validate Event"]
    LokiValid --> LokiMap["Map To Loki Log Event"]
    LokiMap --> LokiSave["Save With Exponential Retry"]
    LokiSave --> Saved["Stored"]
    LokiSave --> Rejected["Push Rejected"]
    Rejected --> Lookup["Query Event Identity"]
    Lookup --> Duplicate["Already Stored"]
    Lookup --> Lost["Not Stored, Log Error"]
```

Source: [LokiLogEventHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/LokiLogEventHandler.java).

## Command Execution Handling

`CommandExecutionHandler` processes command result events for tracked batch commands. It reads the `after` record from the Debezium payload and requires both `executionId` and `machineId`. The pair identifies the persisted command execution row through `CommandExecutionRepository`.

If no matching row exists, the handler logs that the result may have arrived before dispatch persistence or may not belong to a tracked batch command. If a row exists, the handler refuses to overwrite a final status. Otherwise it:

- Classifies the agent result through `ExecutionOutcomeClassifier`.
- Sets status, failure reason, timestamps, exit code, timeout state, and error details.
- Stores standard output and standard error.
- Truncates output to the model's maximum byte size while decoding UTF-8.
- Records completion metrics through `RmmExecutionMetrics`.

The destination is `MONGO_COMMAND_HISTORY`.

## Script Execution Handling

`ScriptExecutionHandler` follows a similar completion flow but uses the more specific correlation key `(machineId, executionId, scriptId)`. The script ID is required because several scripts in one scheduled run can share an execution ID.

After updating a script row, the handler also performs two related actions:

1. It aggregates the schedule run when the execution has a schedule ID.
2. It marks a matching device-online dispatch as `PROCESSED` when that dispatch is currently `DISPATCHED`.

The handler distinguishes system-owned executions from user-owned executions when classifying outcomes. It also refuses to overwrite executions that already have a final status, records script completion metrics, and truncates output using the script execution model's maximum output size.

The destination is `MONGO_HISTORY`.

```mermaid
sequenceDiagram
    participant Result as RMM Result Event
    participant Handler as Script Handler
    participant Store as Script Execution Repository
    participant Classifier as Outcome Classifier
    participant Schedule as Schedule Aggregator
    participant Dispatch as Device Online Dispatch Repository
    participant Metrics as RMM Metrics

    Result->>Handler: handle(result)
    Handler->>Store: find(machineId, executionId, scriptId)
    Store-->>Handler: execution row
    Handler->>Classifier: classify(agent result, ownership)
    Classifier-->>Handler: terminal outcome
    Handler->>Store: save(updated execution)
    Handler->>Schedule: aggregate(schedule execution)
    Handler->>Dispatch: mark dispatched row processed
    Handler->>Metrics: record script completion
```

Sources: [CommandExecutionHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/rmm/CommandExecutionHandler.java) and [ScriptExecutionHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/rmm/ScriptExecutionHandler.java).

## Device Software Reconciliation

`DeviceSoftwareHandler` handles Fleet host-software CDC events when `openframe.fleet.software-cdc.enabled` is true. It does not simply apply one row change. Instead, it resolves the Fleet host, loads the current host-software inventory, compares it with the existing device projection, and reconciles additions, changes, and stale entries.

### Event Filtering

The handler ignores events when:

- The Debezium payload or selected row is absent.
- The host ID is absent.
- The host is explicitly configured in `openframe.fleet.software-cdc.skipped-hosts`.
- The host cannot be resolved to a Fleet host and the event is eligible for unresolved-host suppression.
- The host is outside the machine's current Fleet membership.
- The event is a duplicate snapshot, duplicate commit, or an update that changes only untracked columns within the relevant cache window.

The handler uses bounded, expiring Caffeine caches for snapshot reconciliation, unresolved hosts, commit deduplication, and recently reconciled hosts. Commit identity is derived from the source GTID, source timestamp, or emitted event timestamp.

### Projection Reconciliation

For a resolvable in-Fleet host, the handler:

1. Loads the current Fleet software titles.
2. Loads existing `DeviceSoftware` rows for the tenant and machine.
3. Builds replacement rows with normalized names, versions, vendor information, package metadata, application paths, bundle information, and vulnerabilities.
4. Saves changed rows.
5. Deletes rows no longer reported by Fleet.
6. Notifies `SoftwareProjectionTrigger` of affected software titles and CVEs.

Homebrew versions are reduced to the newest installed version. Application paths are also analyzed to derive application file names, top-level application state, and whether top-level applications are limited to user application directories.

```mermaid
flowchart TD
    SoftwareEvent["Fleet Host Software CDC"] --> Payload["Read Before Or After Row"]
    Payload --> Filter["Apply Host And Duplicate Filters"]
    Filter --> Resolve["Resolve Fleet Host"]
    Resolve --> Membership["Check Fleet Membership"]
    Membership --> Inventory["Load Fleet Software Inventory"]
    Inventory --> Existing["Load Existing Device Software"]
    Existing --> Compare["Compare By Software Title"]
    Compare --> Save["Save Changed Rows"]
    Compare --> Delete["Delete Stale Rows"]
    Save --> Trigger["Notify Title And CVE Projections"]
    Delete --> Trigger
```

Source: [DeviceSoftwareHandler.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/DeviceSoftwareHandler.java).

## Validation And Failure Behavior

The module favors explicit dropping and logging over unsafe writes:

- Missing tenant identity causes tenant-aware validation to reject an event.
- Missing payload fields prevent command or script correlation.
- Missing execution rows do not create untracked history records.
- Terminal execution rows are protected from duplicate or late result overwrites.
- Loki failures use bounded retries and an idempotency lookup after rejection.
- Device software events for unresolved or out-of-scope hosts are skipped rather than projected to an unknown machine.

These behaviors make event handling tolerant of duplicate delivery, out-of-order persistence, CDC snapshots, and partial upstream data while preserving tenant boundaries.

## Configuration And Runtime Integration

The tenant-specific handler is activated through Spring dependency and property configuration:

- `OssTenantRetryingKafkaProducer` enables `TenantDebeziumKafkaMessageHandler`.
- `openframe.oss-tenant.kafka.topics.outbound.integrated-tool-events` selects the Kafka topic.
- `openframe.fleet.software-cdc.enabled` enables device-software CDC reconciliation.
- `openframe.fleet.software-cdc.skipped-hosts` excludes configured Fleet host IDs.

The stream service therefore assembles destination handlers from the shared library and supplies tenant-specific producers, validators, repositories, topic names, and enrichment data through dependency injection.

## Operational Considerations

When diagnosing this module, inspect the event identity and destination together:

- For Kafka, verify visibility, tenant validation, topic configuration, and the generated device/user/tool key.
- For Loki, distinguish transient push or query failures from permanent rejections and check whether the event already exists.
- For command results, verify both machine ID and execution ID and confirm that the command row is not already terminal.
- For script results, verify script ID in addition to machine ID and execution ID, then inspect schedule and device-online dispatch state.
- For software CDC, verify Fleet host resolution, membership, cache suppression, and the selected `before` or `after` row.

## Component Summary

| Component | Role | Destination |
| --- | --- | --- |
| `GenericMessageHandler` | Reusable validation, transformation, and operation dispatch template | Subclass-defined |
| `DebeziumMessageHandler` | Converts Debezium operation codes to domain operations | Subclass-defined |
| `DebeziumKafkaMessageHandler` | Maps and publishes integrated-tool events | `KAFKA_PINOT` |
| `TenantDebeziumKafkaMessageHandler` | Tenant deployment of Kafka event handling | Configured Kafka topic |
| `LokiLogEventHandler` | Maps, retries, and persists tool logs | `LOKI_EVENT_LOG` |
| `DebeziumEventValidator` | Pluggable event validation contract | Validation stage |
| `TenantIdRequiredDebeziumEventValidator` | Rejects events without tenant identity | Validation stage |
| `CommandExecutionHandler` | Completes tracked command executions | `MONGO_COMMAND_HISTORY` |
| `ScriptExecutionHandler` | Completes tracked script executions and related state | `MONGO_HISTORY` |
| `DeviceSoftwareHandler` | Reconciles Fleet software into device projection | `MONGO_DEVICE_SOFTWARE` |
