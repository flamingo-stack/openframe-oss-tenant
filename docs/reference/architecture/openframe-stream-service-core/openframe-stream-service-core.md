# Openframe Stream Service Core

Openframe Stream Service Core is the stream-processing library used by the Openframe Stream application. It consumes integrated-tool events from Kafka, converts Debezium and poller payloads into a common event model, enriches events with tenant and device context, and delivers them to event-log, Pinot, MongoDB history, and software projections.

The library is published by OpenFrame OSS Library as `com.openframe.oss:openframe-stream-service-core:7.0.11` and is run by the tenant repository's Openframe Stream application. The application entry point is `openframe-stream-app`, which supplies `StreamApplication` and the application-specific `LogsEventListener`.

## Responsibilities

Openframe Stream Service Core provides five related responsibilities:

- **Kafka and Kafka Streams configuration**: creates message-header conversion, JSON serdes, stream application configuration, and the Fleet activity enrichment topology.
- **Event normalization**: deserializes integrated-tool records into `DeserializedDebeziumMessage`, including timestamps, stable event identifiers, tenant identity, readable messages, and structured result or error details.
- **Event routing**: maps normalized records to Kafka/Pinot and Loki event-log destinations while honoring visibility and tenant validation.
- **RMM result handling**: correlates command and script results with persisted execution rows, classifies outcomes, stores bounded output, and records metrics.
- **Fleet software reconciliation**: resolves Fleet hosts to Openframe machines, fetches the authoritative installed-software view, reconciles MongoDB rows, and triggers affected projections.

## Architecture Overview

```mermaid
flowchart LR
    Sources["Debezium and poller Kafka topics"] --> Listener["Kafka listeners"]
    FleetRaw["Fleet activity and host activity topics"] --> Streams["Kafka Streams enrichment"]
    Streams --> Listener
    Listener --> Deserialize["Message deserializers"]
    Deserialize --> Enrich["Tenant and device enrichment"]
    Enrich --> Validate["Visibility and tenant validation"]
    Validate --> Routes["Destination handlers"]
    Routes --> KafkaOut["Integrated tool events topic"]
    Routes --> Loki["Loki event log"]
    Routes --> Mongo["MongoDB execution and software state"]
    Routes --> Pinot["Kafka to Pinot path"]
```

The library is consumed at runtime by the Openframe Stream application. The tenant deployment connects the application to Kafka, NATS, MongoDB, Redis, Cassandra, and Pinot through the repository's shared configuration; this module's event paths primarily use Kafka and MongoDB, with Loki and Pinot reached through their respective library integrations.

## Module Areas

The implementation is organized into the following generated documentation areas:

- [Configuration and Kafka Streams](configuration_and_kafka_streams.md) describes bootstrap-server selection, serdes, processing guarantees, and the Fleet activity/host activity join.
- [Event Deserializers](event_deserializers.md) describes the common deserializer contract and the source-specific normalization rules for Fleet, MeshCentral, Microsoft 365, Google Workspace, remote sessions, OS updates, and RMM results.
- [Event Handlers and Destinations](event_handlers_and_destinations.md) describes Debezium operation dispatch, validation, Kafka/Pinot publishing, Loki retry behavior, and destination-specific RMM handlers.
- [Enrichment and Software Reconciliation](enrichment_and_software_reconciliation.md) describes pre-enriched and RMM context, Fleet host resolution, software caching, membership checks, and reconciliation.

## End-to-End Event Flow

```mermaid
sequenceDiagram
    participant Source as "Event Source"
    participant Kafka as "Kafka"
    participant Processor as "Generic Message Processor"
    participant Decoder as "Deserializer"
    participant Context as "Enrichment"
    participant Handler as "Destination Handler"
    participant Store as "Event or State Store"

    Source->>Kafka: Publish event and message type header
    Kafka->>Processor: Deliver CommonDebeziumMessage
    Processor->>Decoder: Select deserializer by MessageType
    Decoder-->>Processor: Build normalized event
    Processor->>Context: Resolve tenant, machine, organization, and user context
    Context-->>Processor: Return enrichment data
    Processor->>Handler: Dispatch valid event
    Handler->>Store: Publish or persist normalized result
```

## Normalized Event Contract

Most source-specific implementations extend `IntegratedToolEventDeserializer`. Its pipeline:

1. Reads the Debezium `after` record and ignores missing rows.
2. Chooses the source timestamp, falling back to the Debezium processing timestamp.
3. Extracts source type, agent, tenant, message, and source identifier.
4. Builds a deterministic UUID from the integrated-tool type, source table or collection, and event identifier. A content hash is used when no primary key is available.
5. Combines error, result, and additional details into a JSON details object.
6. Maps the source type to a unified event type.
7. Marks events as skipped or invisible when the concrete deserializer's policy requires it.

Specialized deserializers bypass the base class when their payload is already pre-enriched or when they require a different event identity model. Microsoft 365 and Google Workspace audit events, for example, preserve organization and user fields supplied by their pollers and suffix event identifiers with organization identity to keep per-organization copies idempotent.

## Deployment and Configuration Notes

Kafka Streams is enabled by default and can be disabled with `kafka.stream.enabled=false`. The streams bootstrap server is selected in this order:

1. `openframe.stream.kafka-streams.bootstrap-servers`
2. `spring.oss-tenant.kafka.bootstrap-servers`
3. `spring.saas.kafka.bootstrap-servers`

The Streams application ID is the Spring application name, optionally suffixed with `openframe.cluster-id`. Streams use at-least-once processing, one stream thread, earliest offset reset, a five-second task-idle allowance, and `/tmp/kafka-streams` for state.

Script result classification is selected by `openframe.rmm.execution.script-error-status.enabled`. When enabled, script errors participate in the newer error-status classifier; when absent or false, the legacy classifier is used.

## Reliability and Data-Safety Properties

- Stable composite identifiers support idempotent event storage and replay handling.
- Tenant validation can reject events that do not resolve to a tenant in shared-cluster deployments.
- Kafka output uses a retrying producer, while Loki writes retry transient push and query failures with bounded exponential backoff.
- RMM output is truncated to the document's maximum output size before persistence.
- Terminal execution rows are not overwritten by duplicate or late result events.
- Secret script environment-variable values are removed before script input is attached to event details.
- Fleet software reconciliation uses short-lived caches and commit or snapshot windows to avoid repeating the same host-wide reconciliation for every row in a CDC burst.

## Source and Version

The core implementation documented here comes from OpenFrame OSS Library at version `7.0.11`. The source files are linked from the generated sub-module pages using the verified library source revision supplied with the component metadata. The tenant repository runs the module through the Openframe Stream application rather than redefining these library classes.
