# Openframe Stream Service Core

## Purpose

The Openframe Stream Service Core module is the event-normalization and fan-out layer for OpenFrame. It runs inside the `openframe-stream` service and consumes Kafka records produced by integrated tools, Debezium CDC pipelines, OpenFrame RMM execution publishers, and audit pollers. It converts heterogeneous payloads into a common `DeserializedDebeziumMessage`, enriches that message with tenant, machine, organization, and execution context, and delivers the resulting event to the appropriate operational stores and analytics streams.

The module is published by the OpenFrame OSS Library as `com.openframe.oss:openframe-stream-service-core` version `7.0.11`. In this repository it is assembled by the `openframe-stream` application, published as the `openframe-stream` container image, and deployed with the tenant platform configuration.

The implementation is primarily supplied by the [OpenFrame OSS Library stream service source](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core). The application entry point is `openframe-oss-tenant.openframe.services.openframe-stream.src.main.java.com.openframe.stream.StreamApplication`, with `LogsEventListener` providing the tenant application's log-event listener integration.

## Architectural Role

Openframe Stream Service Core sits between event producers and read models. It deliberately separates four concerns:

1. **Transport intake** receives Kafka records and identifies their `MessageType` from headers.
2. **Deserialization** interprets tool-specific schemas and produces a normalized event.
3. **Enrichment** resolves tenant, device, organization, user, and execution metadata.
4. **Handling** writes normalized events to Loki, Kafka and Pinot, MongoDB execution history, or the device software projection.

```mermaid
flowchart LR
    Producers["Debezium, RMM, Audit And Fleet Producers"] --> Kafka["Kafka Topics"]
    Kafka --> Listener["JSON Kafka Listener"]
    Listener --> Processor["Generic JSON Message Processor"]
    Processor --> Deserializers["Message Type Deserializers"]
    Deserializers --> Normalized["Deserialized Debezium Message"]
    Normalized --> Enrichment["Tenant, Tool And RMM Enrichment"]
    Enrichment --> Handlers["Destination Handlers"]
    Handlers --> Loki["Loki Event Log"]
    Handlers --> Pinot["Kafka And Pinot Event Stream"]
    Handlers --> MongoHistory["MongoDB RMM History"]
    Handlers --> MongoSoftware["MongoDB Device Software"]
```

## Runtime Composition

The tenant service is enabled by the `openframe-stream` application in this repository. The library contributes the Spring configuration, listeners, Kafka Streams topology, deserializers, enrichment services, and handlers described below.

### Application Bootstrap

`StreamApplication` is the service application assembled from the library. The service also includes `LogsEventListener`, which connects the application to the log-event processing path. The module's Spring components are auto-discovered when the application starts.

### Kafka Intake

`JsonKafkaListener` is the tenant-cluster consumer fan-in. It is active when `openframe.cluster.mode` is `tenant` or when that property is absent. It subscribes to the configured MeshCentral, Fleet MDM, Fleet query-result, and Fleet policy-membership inbound topics and forwards each record to `GenericJsonMessageProcessor`.

The listener receives a `CommonDebeziumMessage` and a `MessageType` header. `KafkaConfig.messageTypeConverter` converts the UTF-8 header value to the `MessageType` enum, normalizing case and logging unknown values as warnings.

```mermaid
sequenceDiagram
    participant Kafka as "Kafka Broker"
    participant Listener as "Json Kafka Listener"
    participant Processor as "Generic JSON Processor"
    participant Decoder as "Message Type Deserializer"
    participant Enricher as "Enrichment Service"
    participant Handler as "Destination Handler"

    Kafka->>Listener: Debezium payload and MessageType header
    Listener->>Processor: process payload and type
    Processor->>Decoder: deserialize source row
    Decoder-->>Processor: normalized event
    Processor->>Enricher: resolve contextual data
    Enricher-->>Processor: enriched event context
    Processor->>Handler: dispatch by destination
    Handler-->>Kafka: publish derived event when required
```

## Kafka Streams Activity Enrichment

`KafkaStreamsConfig` enables Kafka Streams by default unless `kafka.stream.enabled` is explicitly set to `false`. It selects the bootstrap server in this order:

1. `openframe.stream.kafka-streams.bootstrap-servers`
2. `spring.oss-tenant.kafka.bootstrap-servers`
3. `spring.saas.kafka.bootstrap-servers`

The Streams application ID is based on `spring.application.name` and, when present, suffixed with `openframe.cluster-id`. The topology uses at-least-once processing, one stream thread, an earliest offset reset, a maximum poll size of 100, and a five-second task-idle allowance so left joins can close when one input partition is quiet.

`ActivityEnrichmentService` joins Fleet activity records with host-activity records. Activities are keyed by activity ID; host activities are keyed by their activity ID. The five-second left join adds the host ID and agent ID to the activity when a matching host record exists. A processor then adds the `MessageType` and type metadata headers before publishing the enriched event. Policy activity names are classified as `FLEET_MDM_POLICY_ACTIVITY_EVENT`; other activities use `FLEET_MDM_EVENT`.

```mermaid
flowchart TD
    Activities["Fleet Activities Topic"] --> ActivityKey["Key By Activity ID"]
    HostActivities["Fleet Host Activities Topic"] --> HostKey["Key By Activity ID"]
    ActivityKey --> Join["Five Second Left Join"]
    HostKey --> Join
    Join --> HostFields["Add Host ID And Agent ID"]
    HostFields --> Headers["Add Message Type Headers"]
    Headers --> Enriched["Fleet Events Topic"]
```

## Normalized Event Contract

`IntegratedToolEventDeserializer` is the shared base for CDC-backed integrated-tool events. It performs the common conversion steps:

- Reads the Debezium `after` row and ignores empty rows.
- Selects a source event type and optional source message ID.
- Uses the tool-provided timestamp when available, otherwise the Debezium processing timestamp.
- Derives a UTC `ingestDay`.
- Creates a deterministic UUID from the integrated-tool name, source table or collection, and event ID.
- Falls back to a content hash when the source row has no usable primary key.
- Maps the source event type to a `UnifiedEventType`.
- Combines error, result, and additional details into one JSON details object.
- Applies visibility and skip-processing policies.
- Carries the Fleet `team_id` discriminator when shared-cluster tenant resolution is required.

The normalized result is `DeserializedDebeziumMessage`. It is subsequently mapped to `IntegratedToolEvent` for Kafka and Pinot, `LokiLogEvent` for Loki, or retained as the input to specialized MongoDB handlers.

## Deserializer Families

### Integrated Tool Events

`IntegratedToolEventDeserializer` provides the common lifecycle for MeshCentral and Fleet events. Concrete implementations supply field extraction and tool-specific semantics.

- `FleetEventDeserializer` maps Fleet activity rows, resolves the Fleet team as the tenant discriminator, uses `activity_type` as the source type, and falls back from a mapped human-readable message to the raw `details` field.
- `FleetPolicyActivityDeserializer` enriches policy activity messages with policy names and serializes policy metadata. It evicts cached policy data after `edited_policy` and `deleted_policy` events.
- `FleetPolicyMembershipEventDeserializer` converts policy membership results into pass or fail events, using a composite policy-and-host event ID and placing policy metadata in either result or error details.
- `FleetQueryResultEventDeserializer` maps scheduled-query results. It preserves query output or error text, attaches query SQL when available, and resolves the query through the Fleet cache.
- `FleetHostSoftwareDeserializer` accepts both create/update rows in `after` and delete rows in `before`. It intentionally performs only the minimal conversion needed by `DeviceSoftwareHandler`, which resolves the tenant through the Fleet host.
- `MeshCentralEventDeserializer` handles both object and JSON-string payloads, combines `etype` and `action`, extracts Mongo-style `$oid` identifiers, reads nested timestamps, and preserves agent-log fields such as `msgid` and `msgArgs`.

### Audit Events

The Google Workspace and Microsoft 365 deserializers handle pre-enriched events created by pollers rather than ordinary CDC rows.

- `GoogleWorkspaceAuditEventDeserializer` fans out each Reports API event, preserves the nested event parameter union, classifies failure names, and suffixes the event ID with the event key and organization ID to keep multi-organization records idempotent.
- `Microsoft365AuditEventDeserializer` maps Entra directory audit categories, recognizes failed and timed-out Graph results, preserves initiator and target-resource structures, and suffixes the Graph audit ID with the organization ID.
- `PreEnrichedDataEnrichmentService` trusts producer-supplied tenant, organization, and user fields, falling back to the deployment tenant only when the event has no tenant value.

### Native RMM Results

`RmmResultDeserializer` is the shared base for command and saved-script results. It extracts machine and execution identifiers, stdout, stderr, exit code, duration, timeout, failure reason, and the agent event timestamp. It creates stable event IDs from execution and machine identifiers and separates result data from error data.

- `CommandResultDeserializer` binds the base behavior to `COMMAND_EXECUTED`, adds the command input from `CommandExecution`, and emits a standard command-finished or command-timeout message.
- `ScriptResultDeserializer` binds it to `SCRIPT_EXECUTED`, classifies success through `ExecutionOutcomeClassifier`, resolves script or software-installation names, and attaches a sanitized script input. Secret environment-variable values are removed before the event is stored.
- `OsUpdateHistoryEventDeserializer` turns device update-history rows into install, uninstall, and failure log events. Its event ID combines machine ID and entry key so repeated publication of the same installation remains idempotent.
- `RemoteSessionAuditEventDeserializer` maps remote-session audit records directly, preserving the session, technician, machine, tenant, and event type fields.
- `AccessChangeEventDeserializer` converts identity profile and directory-account changes into readable unified events, validates `occurredAt`, and copies selected evidence fields into details.

## Event Handling And Destinations

`GenericMessageHandler` validates, transforms, determines the Debezium operation, and dispatches create, read, update, and delete operations. `DebeziumMessageHandler` translates Debezium operation codes `c`, `r`, `u`, and `d` into the internal operation enum.

`DebeziumKafkaMessageHandler` maps normalized messages to `IntegratedToolEvent` and publishes create, read, and update events through a retrying Kafka producer. The broker key uses device ID plus tool type when available, then user ID plus tool type, and finally the tool type alone. `TenantDebeziumKafkaMessageHandler` activates when `OssTenantRetryingKafkaProducer` is present and writes to `openframe.oss-tenant.kafka.topics.outbound.integrated-tool-events`.

`LokiLogEventHandler` maps events to `LokiLogEvent` and persists them with six-attempt exponential retry behavior. Retryable Loki push and query failures back off from one second to a maximum of 30 seconds. A rejected write is checked for an already-saved event before being reported as lost. Delete operations are intentionally ignored because event logs are append-oriented.

```mermaid
flowchart LR
    Event["Normalized Event"] --> Validation["Visibility And Tenant Validation"]
    Validation --> Mapping["Log Event Mapper"]
    Mapping --> KafkaDestination["Kafka And Pinot"]
    Mapping --> LokiDestination["Loki Event Log"]
    Event --> RmmHandler["RMM History Handler"]
    RmmHandler --> CommandHistory["Command History"]
    RmmHandler --> ScriptHistory["Script History"]
    Event --> SoftwareHandler["Device Software Handler"]
    SoftwareHandler --> SoftwareProjection["Device Software Projection"]
```

## Tenant Isolation

`DebeziumEventValidator` is the extension point for cluster-specific validation. The primary implementation, `TenantIdRequiredDebeziumEventValidator`, drops events with a blank tenant ID and logs the tool event ID. This protects shared-cluster consumers from writing records that cannot be attributed to a tenant.

Fleet deserializers extract the `team_id` stamped by the Fleet fork. When a `ClusterTenantIdResolver` is available, policy and query lookups translate that team ID into the canonical tenant ID before calling Fleet APIs. In a per-tenant deployment the resolver is absent and the deployment-specific client is used.

`RmmEnrichmentService` follows a different path for native RMM events: the event's `agentId` is already the OpenFrame machine ID, so it resolves machine and organization data directly from the machine cache. It also resolves execution origin, script creation source, test-run status, and tenant identity. Test runs exclude Loki and Kafka/Pinot destinations so test output does not appear in production event views.

## RMM Execution State Updates

`CommandExecutionHandler` correlates command results by `(machineId, executionId)`. It refuses to overwrite a final row, classifies the agent report, stores terminal status and output, truncates stdout and stderr to the model's maximum UTF-8 byte size, and records completion metrics.

`ScriptExecutionHandler` correlates by `(machineId, executionId, scriptId)`. This additional script ID is required because scheduled runs can share one execution ID across multiple scripts. After updating the execution row, it aggregates scheduled-run state and marks matching device-online dispatches as processed.

`ExecutionOutcomeConfig` selects the `ExecutionOutcomeClassifier` behavior using `openframe.rmm.execution.script-error-status.enabled`. The default is the legacy classifier; setting the flag to `true` enables explicit script-error status handling.

## Device Software Projection

When `openframe.fleet.software-cdc.enabled` is true, `DeviceSoftwareHandler` reconciles Fleet `host_software` CDC events into OpenFrame's device-software projection. It:

1. Chooses `before` for deletes and `after` for other operations.
2. Ignores configured hosts, unresolved hosts, and updates that change only untracked timestamps when a recent reconciliation already exists.
3. Resolves the Fleet host to an OpenFrame tenant and machine through `FleetHostResolver`.
4. Excludes frozen or wiped machines through `MachineFleetMembership`.
5. Fetches the complete host software inventory through `FleetHostSoftwareCache`.
6. Upserts changed software rows, removes stale rows, and triggers title and vulnerability projection updates.

The cache keys inventory reads by tenant, host, and source commit. This prevents the many CDC rows generated by one Fleet commit from causing repeated API reads. Application metadata such as bundle identifiers, application paths, system-component flags, versions, and vulnerabilities is normalized before persistence.

## Configuration Surface

The following properties are central to this module:

| Property | Purpose |
| --- | --- |
| `kafka.stream.enabled` | Enables the Fleet activity Kafka Streams topology. |
| `openframe.stream.kafka-streams.bootstrap-servers` | Explicit Kafka Streams bootstrap-server override. |
| `openframe.cluster-id` | Namespaces the Kafka Streams application ID. |
| `openframe.cluster.mode` | Selects tenant-cluster listener activation. |
| `openframe.rmm.execution.script-error-status.enabled` | Selects execution outcome classification behavior. |
| `openframe.fleet.software-cdc.enabled` | Enables Fleet software CDC reconciliation. |
| `openframe.oss-tenant.kafka.topics.outbound.integrated-tool-events` | Kafka destination for normalized integrated-tool events. |
| `fleet.mdm.base-url` | Static Fleet MDM API fallback URL. |

Kafka source and destination topic names, consumer group IDs, database endpoints, and deployment-specific service settings are supplied by the tenant application's configuration rather than hard-coded in the deserializers.

## Failure Handling And Idempotency

The module is designed for at-least-once delivery and repeated source publication:

- Deterministic event IDs prevent duplicate CDC and poller records from creating duplicate log entries.
- Source timestamps are retained for correct event-day partitioning, with processing time as a safe fallback.
- Missing or malformed payloads are skipped or logged rather than allowed to create partially attributed records.
- Tenant validation prevents unresolved shared-cluster events from crossing the tenant boundary.
- Loki writes retry transient failures and check for an already-present event after rejection.
- RMM handlers refuse to overwrite terminal execution records.
- Software reconciliation caches resolved commits and recently reconciled hosts to suppress duplicate work.
- Secret script environment-variable values are removed before result details are emitted.

## Dependency And Delivery Context

This repository consumes the OpenFrame OSS Library artifacts at version `7.0.11`, including the stream service core, data repositories, Kafka models and producers, Fleet SDK, security, and shared service contracts. The stream service is delivered as the `openframe-stream` image under `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-stream`. Its Kubernetes tenant deployment consumes that image and connects the service to Kafka, NATS, MongoDB, Redis, Cassandra, and Pinot according to the repository's environment configuration.

The module does not define public HTTP endpoints. Its externally observable contracts are Kafka topics, normalized event payloads, Loki event records, RMM execution-history transitions, and the device-software projection.

## Source Components

The detailed implementation is maintained in the OpenFrame OSS Library. The core source files represented by this documentation are:

- [Kafka configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/KafkaConfig.java)
- [Kafka Streams configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/KafkaStreamsConfig.java)
- [Common integrated-tool deserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/IntegratedToolEventDeserializer.java)
- [RMM result deserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/RmmResultDeserializer.java)
- [Debezium Kafka handler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/DebeziumKafkaMessageHandler.java)
- [Loki event handler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/LokiLogEventHandler.java)
- [Activity enrichment service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/ActivityEnrichmentService.java)
- [Device software handler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/DeviceSoftwareHandler.java)
