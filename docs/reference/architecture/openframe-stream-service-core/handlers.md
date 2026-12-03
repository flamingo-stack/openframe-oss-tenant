# Handlers

The Handlers module is the event-processing layer of the `openframe-stream-service-core` library consumed by the OpenFrame OSS Tenant `openframe-stream` service. It converts Debezium change events and RMM execution-result events into durable side effects such as Kafka publications, Loki log records, and MongoDB execution-history updates.

The module is implemented in the OpenFrame OSS Library at version `7.0.11`. The tenant service supplies the runtime infrastructure and configuration, while the handler classes define validation, transformation, routing, retry, correlation, and persistence behavior.

## Responsibilities

The Handlers module has four main responsibilities:

- Normalize Debezium operation codes into `CREATE`, `READ`, `UPDATE`, and `DELETE` operations.
- Validate events before they produce downstream side effects.
- Transform generic Debezium records into destination-specific event models.
- Route tool events and RMM results to Kafka, Loki, or MongoDB with appropriate idempotency and retry behavior.

## Module Position

The tenant's stream service receives events from the configured messaging infrastructure and dispatches them to handlers registered by destination and event-handler type. The handler implementations come from the `com.openframe.oss:openframe-stream-service-core` dependency.

```mermaid
flowchart LR
    Debezium["Debezium Change Event"] --> Dispatch["Stream Dispatch"]
    Rmm["RMM Result Event"] --> Dispatch
    Dispatch --> Common["Common Debezium Handlers"]
    Dispatch --> RmmHandlers["RMM Execution Handlers"]
    Common --> Kafka["Kafka Integrated Tool Events"]
    Common --> Loki["Loki Tool Event Logs"]
    RmmHandlers --> Mongo["MongoDB Execution History"]
    RmmHandlers --> Metrics["RMM Execution Metrics"]
```

## Source And Ownership

All core components described here are supplied by the OpenFrame OSS Library rather than defined in the tenant repository. Each source link points to the library revision represented by the provided component snapshot.

- [`GenericMessageHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/GenericMessageHandler.java) provides the generic operation pipeline.
- [`DebeziumMessageHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/DebeziumMessageHandler.java) maps Debezium operation codes.
- [`DebeziumKafkaMessageHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/DebeziumKafkaMessageHandler.java) publishes integrated tool events to Kafka.
- [`LokiLogEventHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/LokiLogEventHandler.java) persists tool-event logs in Loki.
- [`TenantDebeziumKafkaMessageHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/TenantDebeziumKafkaMessageHandler.java) binds Kafka publishing to the tenant deployment.
- [`TenantIdRequiredDebeziumEventValidator`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/TenantIdRequiredDebeziumEventValidator.java) rejects events without a tenant identifier.
- [`CommandExecutionHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/rmm/CommandExecutionHandler.java) handles command execution results.
- [`ScriptExecutionHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/rmm/ScriptExecutionHandler.java) handles script execution results.

## Handler Architecture

The common Debezium path uses a template-method hierarchy. `GenericMessageHandler` owns the lifecycle, `DebeziumMessageHandler` supplies Debezium-specific operation decoding, and concrete handlers provide transformation and destination behavior.

```mermaid
flowchart TD
    Base["GenericMessageHandler"] --> DebeziumBase["DebeziumMessageHandler"]
    DebeziumBase --> KafkaBase["DebeziumKafkaMessageHandler"]
    DebeziumBase --> LokiHandler["LokiLogEventHandler"]
    KafkaBase --> TenantKafka["TenantDebeziumKafkaMessageHandler"]
    DebeziumBase --> Validator["DebeziumEventValidator"]
    Validator --> TenantValidator["TenantIdRequiredDebeziumEventValidator"]
    KafkaBase --> KafkaProducer["BaseRetryingKafkaProducer"]
    LokiHandler --> LokiRepository["LokiLogEventRepository"]
    TenantKafka --> TenantProducer["OssTenantRetryingKafkaProducer"]
```

The RMM handlers intentionally implement `MessageHandler` directly. Their input is still a `DeserializedDebeziumMessage`, but their processing is not a generic CRUD projection. Instead, each handler extracts result fields, correlates the result with a persisted execution row, computes a terminal outcome, and updates execution history.

## Generic Message Processing

`GenericMessageHandler<T, U, V>` creates a rebuilt Jackson `ObjectMapper` configured to accept empty strings as null objects. Its `handle` method follows this sequence:

1. Call `isValidMessage`.
2. Transform the input and enrichment parameters into a destination model.
3. Resolve the operation type.
4. Dispatch the transformed model to the operation-specific method.

The default validation method accepts the message. Concrete handlers override it when destination-specific filtering is required. A null or unsupported operation produces no operation-specific callback.

```mermaid
flowchart TD
    Start["Incoming Message"] --> Valid["Validate Message"]
    Valid -->|"Invalid"| Drop["Drop Message"]
    Valid -->|"Valid"| Transform["Transform Message"]
    Transform --> Operation["Resolve Operation Type"]
    Operation -->|"CREATE"| Create["Handle Create"]
    Operation -->|"READ"| Read["Handle Read"]
    Operation -->|"UPDATE"| Update["Handle Update"]
    Operation -->|"DELETE"| Delete["Handle Delete"]
    Operation -->|"Unknown or Null"| Ignore["Ignore Operation"]
```

## Debezium Operation Mapping

`DebeziumMessageHandler` reads the operation from the Debezium payload and maps the standard one-character codes as follows:

| Debezium Code | Operation Type | Meaning In The Handler Pipeline |
| --- | --- | --- |
| `c` | `CREATE` | A new source record was created. |
| `r` | `READ` | A snapshot or read event was received. |
| `u` | `UPDATE` | An existing source record changed. |
| `d` | `DELETE` | A source record was deleted. |
| Any other value | None | No destination callback is invoked. |

The operation mapping is separate from destination handling. This allows Kafka and Loki handlers to treat reads and updates as publish/save operations while leaving deletes intentionally unimplemented for append-oriented event destinations.

## Kafka Event Handling

`DebeziumKafkaMessageHandler` transforms a Debezium message through `LogEventMapper.toIntegratedToolEvent`. It publishes `CREATE`, `READ`, and `UPDATE` events to the configured Kafka topic. `DELETE` is a no-op because the destination is an integrated event stream rather than a direct record mirror.

The Kafka message key is deterministic:

1. Use `deviceId` and `toolType` when a device identifier is available.
2. Otherwise use `userId` and `toolType` when a user identifier is available.
3. Otherwise use `toolType` alone.

This key supports stable partitioning and event grouping for the same device or user and tool type.

`TenantDebeziumKafkaMessageHandler` is enabled only when an `OssTenantRetryingKafkaProducer` bean exists. Its topic comes from the configuration property `openframe.oss-tenant.kafka.topics.outbound.integrated-tool-events`.

The handler reports:

- Event handler type: `COMMON_TYPE`.
- Destination: `KAFKA_PINOT`.

```mermaid
sequenceDiagram
    participant Stream as Stream Dispatcher
    participant Handler as Tenant Kafka Handler
    participant Mapper as Log Event Mapper
    participant Producer as Tenant Kafka Producer
    participant Topic as Integrated Tool Topic
    Stream->>Handler: Debezium message and enrichment
    Handler->>Handler: Validate visibility and tenant identity
    Handler->>Mapper: Map to IntegratedToolEvent
    Mapper-->>Handler: IntegratedToolEvent
    Handler->>Producer: Publish key and event
    Producer->>Topic: Write event
```

## Loki Event Handling

`LokiLogEventHandler` maps the input with `LogEventMapper.toLokiLogEvent` and persists the result through `LokiLogEventRepository`. It validates the event with `DebeziumEventValidator` before transformation. For the common tenant deployment, the primary validator requires a non-blank tenant identifier and logs the tool event identifier when rejecting an event.

The handler reports:

- Event handler type: `COMMON_TYPE`.
- Destination: `LOKI_EVENT_LOG`.

`CREATE`, `READ`, and `UPDATE` all call the same save path. `DELETE` is a no-op. Loki writes use a retry template with these policies:

- Up to six attempts.
- Initial delay of one second.
- Exponential backoff with a factor of two.
- Maximum delay of 30 seconds.
- `LokiPushException` and `LokiQueryException` are retryable.
- `LokiPushRejectedException` is not retryable.

When Loki rejects a write, the handler performs a lookup to distinguish a duplicate event that is already stored from an event that was lost. Duplicate rejection is logged at debug level; an event that cannot be found is logged as an error.

## RMM Command Handling

`CommandExecutionHandler` processes command result events for the `MONGO_COMMAND_HISTORY` destination. It reads the `after` object from the Debezium payload and requires both `executionId` and `machineId`. It then looks up a command row by the pair `(machineId, executionId)`.

When a matching row exists, the handler:

- Refuses to overwrite a final terminal state.
- Extracts exit code, execution duration, timeout state, standard output, standard error, error, and agent failure reason.
- Classifies the result through `ExecutionOutcomeClassifier`.
- Updates status, failure reason, timestamps, execution metadata, and output fields.
- Saves the row through `CommandExecutionRepository`.
- Records completion metrics through `RmmExecutionMetrics`.

Output is limited to `CommandExecution.MAX_OUTPUT_BYTES`. The handler stores a flag indicating whether standard output or standard error was truncated.

Missing payload data, missing correlation fields, and missing persisted rows are logged and ignored rather than causing a new execution record to be created.

## RMM Script Handling

`ScriptExecutionHandler` processes script result events for the `MONGO_HISTORY` destination. It requires three correlation fields from the `after` object:

- `executionId`
- `machineId`
- `scriptId`

The complete key `(machineId, executionId, scriptId)` is required because multiple scripts in one scheduled run can share an execution identifier. A matching row is loaded from `ScriptExecutionRepository`.

After applying the result, the handler performs two additional workflow actions:

1. If the execution belongs to a schedule, aggregate the schedule run through `ScheduleScriptExecutionAggregator`.
2. If it corresponds to a device-online dispatch, transition a `DISPATCHED` row to `PROCESSED` through `DeviceOnlineDispatchRepository`.

The outcome classifier receives an additional system-ownership flag. An execution is considered system-owned when its source is system-owned or it has a software action. This allows outcome classification to account for the distinction between system activity and user-requested scripts.

Like the command handler, the script handler updates execution metadata, truncates output at the model-defined byte limit, saves the row, and records completion metrics. Final execution rows are protected from overwrite.

```mermaid
flowchart TD
    Result["RMM Script Result"] --> Payload["Read payload.after"]
    Payload --> Required["Require executionId, machineId, scriptId"]
    Required -->|"Missing"| Stop["Log and Stop"]
    Required -->|"Present"| Lookup["Find Script Execution Row"]
    Lookup -->|"Not Found"| Missing["Log Missing Row"]
    Lookup -->|"Found"| Final["Check Final Status"]
    Final -->|"Final"| Refuse["Refuse Overwrite"]
    Final -->|"Open"| Classify["Classify Execution Outcome"]
    Classify --> Persist["Persist Status and Output"]
    Persist --> Aggregate["Aggregate Scheduled Run"]
    Aggregate --> Dispatch["Mark Device-Online Dispatch Processed"]
    Dispatch --> Record["Record Completion Metrics"]
```

## Validation And Filtering

The handlers apply validation at different levels:

- The generic base accepts messages unless a subclass overrides `isValidMessage`.
- The Kafka handler requires both visible data and a valid Debezium event.
- The Loki handler requires a valid Debezium event.
- `TenantIdRequiredDebeziumEventValidator` is a Spring `@Primary` validator and rejects messages whose tenant identifier is null or blank.
- The RMM handlers validate the presence of the payload and the fields needed for correlation, but they do not create records when correlation fails.

This separation prevents destination-specific requirements from leaking into the generic message-processing template.

## Data Flow And Side Effects

```mermaid
flowchart LR
    Input["Deserialized Debezium Message"] --> Validation["Validation"]
    Validation --> Mapping["Log Event Mapping"]
    Mapping --> Integrated["IntegratedToolEvent"]
    Mapping --> LokiModel["LokiLogEvent"]
    Integrated --> KafkaWrite["Retrying Kafka Publish"]
    LokiModel --> LokiWrite["Retrying Loki Save"]
    Input --> Command["Command Result Correlation"]
    Input --> Script["Script Result Correlation"]
    Command --> CommandRow["CommandExecution Row"]
    Script --> ScriptRow["ScriptExecution Row"]
    CommandRow --> CommandMetrics["Command Completion Metrics"]
    ScriptRow --> ScriptMetrics["Script Completion Metrics"]
```

## Failure And Idempotency Behavior

The module is designed to make downstream effects safe under retries and duplicate events:

- Kafka publication uses a retrying producer supplied by the tenant runtime.
- Loki failures are retried according to exception type and backoff limits.
- Loki rejected writes are checked against the repository before being treated as lost.
- Command rows that are already terminal or final are not overwritten.
- Script rows that are already final are not overwritten.
- RMM results without a matching persisted execution row are logged and discarded.
- Output truncation prevents unbounded command or script output from expanding history documents.

These rules make the handlers tolerant of at-least-once delivery while preserving terminal execution outcomes.

## Configuration And Runtime Dependencies

The Handlers module relies on collaborators supplied by the stream service and library layers:

| Dependency | Role |
| --- | --- |
| Jackson `ObjectMapper` | Parses and transforms Debezium payload data. |
| `LogEventMapper` | Converts Debezium data to Kafka and Loki event models. |
| `DebeziumEventValidator` | Applies event validity and tenant checks. |
| Retrying Kafka producer | Publishes integrated tool events. |
| `LokiLogEventRepository` | Saves and queries Loki tool-event records. |
| `CommandExecutionRepository` | Loads and updates command execution history. |
| `ScriptExecutionRepository` | Loads and updates script execution history. |
| `ExecutionOutcomeClassifier` | Converts agent result fields into an execution status and failure reason. |
| `RmmExecutionMetrics` | Records command and script completion metrics. |
| Schedule and device-online collaborators | Aggregate scheduled script results and close device-online dispatches. |

The tenant-specific Kafka handler is conditional on the presence of `OssTenantRetryingKafkaProducer`, and its outbound topic is configured through `openframe.oss-tenant.kafka.topics.outbound.integrated-tool-events`.

## Operational Guidance

When diagnosing a missing downstream event, inspect the pipeline in this order:

1. Confirm that the stream dispatcher selected the expected destination.
2. Check validation logs for visibility, tenant identity, or malformed payload failures.
3. For Kafka, verify the configured outbound topic and producer retry logs.
4. For Loki, distinguish retryable failures from rejected writes and check whether the event was already saved.
5. For RMM results, verify the complete correlation key and confirm that dispatch persistence happened before the result arrived.
6. Check whether the target execution row was already terminal or final.
7. Review completion metrics and persisted status transitions after the handler reports success.

## Design Summary

The Handlers module combines a reusable Debezium CRUD-processing template with specialized event sinks and RMM result processors. Common handlers transform and deliver events, while RMM handlers correlate asynchronous agent results with existing execution history. Validation, bounded retries, deterministic Kafka keys, terminal-state protection, and output limits provide predictable behavior across duplicate delivery, delayed results, and downstream failures.
