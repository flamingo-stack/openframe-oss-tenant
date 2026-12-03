# Openframe Stream Service Core

## Purpose

The Openframe Stream Service Core module is the event-ingestion and normalization layer used by the `openframe-stream` service. It consumes integrated-tool events and native RMM execution results from Kafka, converts heterogeneous payloads into OpenFrame event models, enriches them with tenant, organization, machine, and execution context, and delivers them to the event-log, Pinot, Kafka, and MongoDB destinations.

The implementation is supplied by the OpenFrame OSS Library Maven artifact `com.openframe.oss:openframe-stream-service-core:7.0.11`. The tenant service runs it through the `openframe-stream` application and supplies deployment-specific Kafka topics, tenant resolution, persistence, and producer beans.

## Architecture Overview

```mermaid
flowchart LR
    source["Debezium and Poller Events"] --> listener["Kafka Listener"]
    source --> streams["Kafka Streams Activity Join"]
    streams --> listener
    listener --> processor["Message Processor"]
    processor --> deser["Typed Deserializers"]
    deser --> enrich["Context Enrichment"]
    enrich --> route["Destination Handlers"]
    route --> loki["Loki Event Log"]
    route --> pinot["Kafka and Pinot"]
    route --> mongo["MongoDB RMM and Software"]
```

The module has five cooperating areas; each detailed guide below is generated alongside this parent document:

- [Configuration](configuration.md) defines Kafka header conversion, Kafka Streams serialization, stream application identity, and execution-outcome feature selection.
- [Deserializers](deserializers.md) translates source-specific JSON or Debezium rows into `DeserializedDebeziumMessage` objects.
- [Enrichment and Streams](enrichment_and_streams.md) joins Fleet activity with host activity and adds tenant, organization, user, machine, and execution context.
- [Handlers](handlers.md) validates, transforms, and publishes normalized events, while updating RMM execution records.
- [Software CDC](software_cdc.md) reconciles Fleet host software into the OpenFrame device-software projection.

## Event Processing Model

### Input Fan-In

`JsonKafkaListener` is the tenant-cluster consumer. When `openframe.cluster.mode` is `tenant` or absent, it listens to the configured MeshCentral and Fleet inbound topics and passes each `CommonDebeziumMessage` plus its `MessageType` header to `GenericJsonMessageProcessor`. Shared-cluster deployments use the corresponding shared listener supplied by the surrounding service configuration.

`KafkaConfig.messageTypeConverter` decodes the message-type header as UTF-8, normalizes it to upper case, and converts it to `MessageType`. Unknown values are logged and returned as `null`, allowing the processor's normal error or filtering path to handle them.

### Activity Enrichment Topology

When `kafka.stream.enabled` is true or missing, `ActivityEnrichmentService` builds a Kafka Streams topology:

1. Read Fleet activity and host-activity topics.
2. Key activities by activity ID and host activities by their activity ID.
3. Perform a five-second left join.
4. Copy the resolved host ID into the activity as both `hostId` and `agentId` when a match exists.
5. Add the message-type and Jackson type headers.
6. Publish the enriched record to the Fleet events topic.

Policy activity types are classified as policy-activity messages; all other activity types become general Fleet events.

```mermaid
flowchart TD
    activities["Fleet Activities"] --> keyActivity["Key By Activity ID"]
    hostActivities["Fleet Host Activities"] --> keyHost["Key By Activity ID"]
    keyActivity --> join["Five-Second Left Join"]
    keyHost --> join
    join --> hostId["Attach Host ID and Agent ID"]
    hostId --> headers["Add Message-Type Headers"]
    headers --> enriched["Fleet Events Topic"]
```

### Deserialization

Most integrated-tool deserializers extend `IntegratedToolEventDeserializer`. The base class:

- Reads the Debezium `after` row.
- Extracts source event type, agent ID, tenant ID, event ID, message, timestamp, and visibility.
- Uses the source timestamp when available and otherwise the Debezium processing timestamp.
- Builds deterministic UUIDs from tool, table or collection, and source event ID, with a content-hash fallback when no key exists.
- Combines error, result, and additional details into a normalized JSON details object.
- Maps source event types to `UnifiedEventType` through `EventTypeMapper`.

The specialized deserializers preserve source-specific semantics:

- Fleet events use activity type, activity ID, details, and `created_at`; policy events enrich messages and results with cached policy metadata.
- Fleet query results resolve query names and SQL, and separate query output from errors.
- Fleet host-software rows preserve the event timestamp and defer tenant and machine resolution to `DeviceSoftwareHandler`.
- MeshCentral events accept either an object or JSON string, extract nested IDs and timestamps, and retain agent-log fields.
- Microsoft 365 and Google Workspace audit events are pre-enriched poller records. They remain one event per audit record, suffix IDs with organization identity for idempotency, and classify failures from the source result or event name.
- Access-change events map identity actions to unified identity event types and produce human-readable messages.
- OS-update history events distinguish install and uninstall outcomes and use the device's installation timestamp.
- Remote-session audit events identify the session, technician, machine, and deletion event directly.
- Native command and script results share `RmmResultDeserializer`, which normalizes output, exit code, timing, timeout, stderr, and failure information.

### Enrichment

`PreEnrichedDataEnrichmentService` trusts tenant, organization, and user fields supplied by audit-event producers, falling back to the deployment tenant provider when tenant data is absent.

`RmmEnrichmentService` handles native RMM results differently from external integrated tools. The result's `machineId` is already an OpenFrame machine identifier, so it resolves the machine directly through the machine cache. It then resolves organization data, execution initiator and source, script creation source, and test-run status. Test runs exclude Loki and Kafka/Pinot destinations.

Shared-cluster Fleet records carry `team_id`. A cluster tenant resolver converts that source discriminator into the canonical tenant ID before downstream validation and Fleet API lookups.

## Destination Routing

```mermaid
flowchart TD
    normalized["Deserialized Message"] --> valid{"Visible and Tenant Valid?"}
    valid -->|"No"| dropped["Drop or Skip"]
    valid -->|"Yes"| mapper["Log Event Mapper"]
    mapper --> lokiHandler["Loki Log Handler"]
    mapper --> kafkaHandler["Kafka and Pinot Handler"]
    normalized --> rmmHandler["RMM Result Handler"]
    normalized --> softwareHandler["Device Software Handler"]
    lokiHandler --> lokiStore["Loki"]
    kafkaHandler --> eventTopic["Integrated Tool Events Topic"]
    rmmHandler --> history["Command or Script History"]
    softwareHandler --> softwareStore["Device Software Projection"]
```

`GenericMessageHandler` dispatches create, read, update, and delete operations. `DebeziumKafkaMessageHandler` maps normalized events to `IntegratedToolEvent`, validates visibility and tenant identity, and publishes create, read, and update operations to the configured outbound topic. Delete operations are intentionally not published by this handler.

`LokiLogEventHandler` maps the same normalized input to `LokiLogEvent` and retries transient Loki push and query failures with exponential backoff. A rejected push is treated as already handled when a lookup confirms that the event exists.

`TenantIdRequiredDebeziumEventValidator` is the primary validator in shared deployments. It drops events without a nonblank tenant ID, preventing cross-tenant records from reaching shared destinations.

## Native RMM Result Handling

`CommandResultDeserializer` and `ScriptResultDeserializer` both inherit the common result extraction rules. Command results additionally load the persisted command input. Script results load the saved script and remove identifiers, tenant metadata, content hashes, null fields, and secret environment-variable values before placing the input beside the output.

`CommandExecutionHandler` correlates by machine ID and execution ID, transitions an open command row to its classified terminal outcome, stores bounded stdout and stderr, and records execution metrics. It refuses to overwrite a terminal result.

`ScriptExecutionHandler` correlates by machine ID, execution ID, and script ID. It updates execution history, aggregates scheduled runs, marks matching device-online dispatches as processed, truncates output, and records script metrics. System-owned and software actions use the execution classifier's system-owned rules.

`ExecutionOutcomeConfig` selects either the legacy or script-error-aware `ExecutionOutcomeClassifier` through `openframe.rmm.execution.script-error-status.enabled`. The default is the legacy classifier when the property is missing.

## Fleet Software CDC

When `openframe.fleet.software-cdc.enabled` is true, `DeviceSoftwareHandler` treats Fleet `host_software` changes as reconciliation triggers rather than individual projection updates. It:

1. Selects `after` for normal events and `before` for deletes.
2. Ignores configured hosts, unresolved hosts, snapshot duplicates, and updates that change only untracked timestamps.
3. Resolves the Fleet host to an OpenFrame tenant and machine through `FleetHostResolver`.
4. Skips machines that are not active Fleet members or are wiped.
5. Loads the complete host-software inventory through `FleetHostSoftwareCache`.
6. Upserts changed software rows, deletes stale rows, and triggers title and vulnerability projections.

The cache is keyed by tenant, host, and source commit so one source commit that emits many CDC rows causes only one Fleet API read. Homebrew versions are reduced to the newest installed version, while application paths are normalized into app names and application-location indicators.

## Configuration and Operational Contracts

Important configuration contracts include:

- `kafka.stream.enabled`: enables the activity-enrichment topology, defaulting to enabled.
- `openframe.stream.kafka-streams.bootstrap-servers`: optional explicit Streams cluster; otherwise the tenant or SaaS Kafka bootstrap property is used.
- `openframe.cluster-id`: suffixes the Kafka Streams application ID to isolate state by tenant or cluster.
- `openframe.cluster.mode`: selects tenant listener activation.
- `openframe.oss-tenant.kafka.topics.*`: supplies inbound, enriched, and outbound tenant topic names.
- `openframe.oss-tenant.kafka.consumer.group-id`: identifies the tenant listener group.
- `openframe.rmm.execution.script-error-status.enabled`: selects RMM outcome semantics.
- `openframe.fleet.software-cdc.enabled`: enables Fleet software reconciliation.
- `fleet.mdm.base-url` and tenant Fleet tool credentials: configure Fleet API access used by software and policy/query enrichment.

Kafka Streams uses at-least-once processing, one stream thread, earliest offset reset, a five-second maximum task idle time, and `/tmp/kafka-streams` for state. The five-second idle allowance is important because it permits left-join windows to close when the host-activity side has no records.

## Dependency And Delivery Context

Openframe OSS Tenant consumes the stream implementation from OpenFrame OSS Library at version `7.0.11`. The tenant service publishes the `openframe-stream` container image as part of its release workflow and deploys it through the tenant Helm application. Runtime connectivity includes Kafka for events, NATS for other tenant-service concerns, MongoDB for RMM and projection data, Redis for cached machine and organization context, and Fleet or MeshCentral APIs for integrated-tool enrichment.

The service also publishes normalized integrated-tool events to the tenant Kafka destination consumed by the surrounding OpenFrame platform. No downstream repository consumers are recorded in the available ecosystem snapshot, so that absence should not be interpreted as proof that no external consumer exists.

## Source References

The implementation source is in the OpenFrame OSS Library:

- [OpenFrame Stream Service Core source](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core)
- [Kafka Streams Configuration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/KafkaStreamsConfig.java)
- [Integrated Tool Event Deserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/IntegratedToolEventDeserializer.java)
- [Debezium Kafka Message Handler](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/DebeziumKafkaMessageHandler.java)
- [Activity Enrichment Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/ActivityEnrichmentService.java)
