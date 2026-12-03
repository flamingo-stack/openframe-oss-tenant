# Configuration And Kafka Streams

## Overview

The Configuration And Kafka Streams module configures the stream-processing runtime used by the OpenFrame stream service and defines the topology that enriches Fleet activity events. It combines four responsibilities:

- Selects the execution-outcome classifier according to a feature property.
- Registers conversion from Kafka header bytes to the platform `MessageType` enum.
- Enables Kafka Streams and supplies its serializers, application identity, broker connection, processing guarantees, and tuning values.
- Joins activity records with host-activity records, enriches the activity payload, adds routing and type headers, and publishes the result.

The implementation is provided by the `com.openframe.oss:openframe-stream-service-core` library and consumed by this repository's OpenFrame stream service. The pinned library version is `7.0.11`.

## Module Scope

The module contains four core components from the OpenFrame OSS Library:

| Component | Responsibility |
| --- | --- |
| `ExecutionOutcomeConfig` | Chooses the legacy or script-error-aware execution outcome classifier. |
| `KafkaConfig` | Converts UTF-8 Kafka header values into `MessageType` values. |
| `KafkaStreamsConfig` | Enables Kafka Streams and creates JSON serdes and the default Streams configuration. |
| `ActivityEnrichmentService` | Builds the activity-to-host-activity join topology and publishes enriched events. |

Source files:

- [`ExecutionOutcomeConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/ExecutionOutcomeConfig.java)
- [`KafkaConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/KafkaConfig.java)
- [`KafkaStreamsConfig.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/KafkaStreamsConfig.java)
- [`ActivityEnrichmentService.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/ActivityEnrichmentService.java)

## Architecture Overview

The configuration components create the runtime prerequisites for the enrichment topology. Spring conditionally activates the configuration, Kafka Streams uses the registered JSON serdes to decode and encode records, and the service builds the join and output path.

```mermaid
flowchart LR
    Props["Spring Properties"] --> Outcome["Execution Outcome Configuration"]
    Props --> Streams["Kafka Streams Configuration"]
    Streams --> Serdes["Activity and Host Activity Serdes"]
    Serdes --> Topology["Activity Enrichment Topology"]
    Headers["Kafka Message Headers"] --> Converter["Message Type Converter"]
    Converter --> Consumers["Header-Aware Consumers"]
    Topology --> Output["Enriched Fleet Events Topic"]
```

`KafkaStreamsConfig` and `ActivityEnrichmentService` are both conditional on `kafka.stream.enabled`. Because `matchIfMissing` is true for both components, the stream functionality is enabled unless the property is explicitly set to `false`.

## Configuration Components

### Execution Outcome Configuration

`ExecutionOutcomeConfig` exposes exactly one `ExecutionOutcomeClassifier` bean for a deployment:

- When `openframe.rmm.execution.script-error-status.enabled=true`, it creates `new ExecutionOutcomeClassifier(true)`. This is the script-error-aware mode.
- When the property is `false`, or absent, it creates `new ExecutionOutcomeClassifier(false)`. This preserves the legacy behavior.

The two conditional bean definitions are mutually exclusive for the supported boolean values. The absent-property case deliberately defaults to legacy classification.

```mermaid
flowchart TD
    Start["Application Startup"] --> Flag{"Script Error Status Enabled?"}
    Flag -->|"true"| Script["Create Script-Error-Aware Classifier"]
    Flag -->|"false or missing"| Legacy["Create Legacy Classifier"]
    Script --> Bean["ExecutionOutcomeClassifier Bean"]
    Legacy --> Bean
```

### Kafka Header Conversion

`KafkaConfig` registers a `Converter<byte[], MessageType>` for message-type headers. Its behavior is:

1. Decode the byte array as UTF-8.
2. Convert the resulting text to uppercase.
3. Resolve the uppercase value with `MessageType.valueOf`.
4. Log a warning and return `null` when the value is not a recognized enum constant.

This makes header values case-insensitive while retaining a safe failure path for unknown values. The converter does not throw for an unknown header value, so downstream handling must account for a `null` conversion result.

```mermaid
flowchart TD
    Header["Kafka Header Bytes"] --> Decode["Decode as UTF-8"]
    Decode --> Upper["Normalize to Uppercase"]
    Upper --> Resolve{"Known MessageType?"}
    Resolve -->|"yes"| Type["Return MessageType"]
    Resolve -->|"no"| Warn["Log Warning"]
    Warn --> Null["Return null"]
```

### Kafka Streams Runtime Configuration

`KafkaStreamsConfig` is annotated with `@EnableKafkaStreams` and provides the bean named `KafkaStreamsDefaultConfiguration.DEFAULT_STREAMS_CONFIG_BEAN_NAME`. The configuration includes the following values:

| Setting | Value or source | Effect |
| --- | --- | --- |
| Streams application ID | Application name, optionally suffixed with `openframe.cluster-id` | Names the Kafka Streams application and its state and consumer-group identity. |
| Bootstrap servers | `openframe.stream.kafka-streams.bootstrap-servers`, then `spring.oss-tenant.kafka.bootstrap-servers`, then `spring.saas.kafka.bootstrap-servers` | Selects the Kafka cluster for the topology. |
| Default key serde | Kafka `String` serde | Serializes stream keys as strings. |
| Processing guarantee | `AT_LEAST_ONCE` | Allows records to be processed again after a failure. |
| Stream threads | `1` | Runs one Kafka Streams processing thread. |
| State directory | `/tmp/kafka-streams` | Stores local Kafka Streams state. |
| Consumer offset reset | `earliest` | Reads available records from the beginning when no committed offset exists. |
| Maximum poll records | `100` | Limits records returned in one consumer poll. |
| Maximum task idle time | `5000` milliseconds | Allows stream-time to advance when a partition has no data, helping join windows close. |
| Producer batch size | `16384` bytes | Sets the producer batch size. |
| Producer linger | `10` milliseconds | Allows a short batching interval before sending records. |
| Producer buffer memory | `33554432` bytes | Sets producer buffer capacity. |

The explicit stream bootstrap property is important when tenant and shared Kafka clusters are both configured. It lets the topology use a specific cluster rather than inheriting the first available tenant or SaaS setting.

The application ID is built as follows:

- If `openframe.cluster-id` is absent, blank, or whitespace-only, the application name is used unchanged.
- Otherwise, the application name and trimmed cluster ID are joined with a hyphen.

For example, an application name of `openframe-stream` and cluster ID `tenant-y0-1` produce `openframe-stream-tenant-y0-1`.

## Serialization And Deserialization

The configuration supplies three activity-related serdes using the injected application `JsonMapper`:

- `activityMessageSerde` serializes and deserializes `ActivityMessage` values.
- `hostActivityMessageSerde` serializes and deserializes `HostActivityMessage` values.
- `outgoingActivityMessageSerde` serializes outgoing `ActivityMessage` values and disables Jackson type metadata with `setAddTypeInfo(false)`.

The inbound serdes use `JacksonJsonSerializer` and `JacksonJsonDeserializer`. The outgoing serde uses `JacksonJsonSerde`, preserving the application's mapper and keeping the output message shape free of serializer-added type information.

```mermaid
flowchart LR
    ActivityJson["Activity JSON"] --> ActivitySerde["ActivityMessage Serde"]
    HostJson["Host Activity JSON"] --> HostSerde["HostActivityMessage Serde"]
    ActivitySerde --> ActivityTopology["Activity Stream"]
    HostSerde --> HostTopology["Host Activity Stream"]
    ActivityTopology --> Join["Left Join"]
    HostTopology --> Join
    Join --> OutSerde["Outgoing Activity Serde"]
    OutSerde --> EnrichedJson["Enriched Activity JSON"]
```

## Activity Enrichment Topology

### Inputs And Output

`ActivityEnrichmentService` reads three property-defined topic names:

- `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-activities.name`
- `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-host-activities.name`
- `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-events.name`

The first topic contains `ActivityMessage` records. The second contains `HostActivityMessage` records. The third receives the enriched `ActivityMessage` records.

### Key Selection And Filtering

The topology processes the inputs as follows:

1. It consumes the activity topic with string keys and `activityMessageSerde`.
2. It replaces each activity key with the activity ID from `payload.after.id`.
3. Records with a null value, null payload, or null `payload.after` receive a null selected key and cannot participate in a meaningful join.
4. It consumes host-activity records with string keys and `hostActivityMessageSerde`.
5. It drops host-activity records without a value, payload, `payload.after`, or `activityId`.
6. It rekeys valid host-activity records with `payload.after.activityId`.

Both streams therefore use the activity ID as the join key, allowing host information to be matched to its corresponding activity.

### Join And Enrichment

The streams are combined with a five-second `leftJoin` window. The left side is the activity stream, so an activity remains in the output even if no matching host activity arrives. When a host activity is present and has a non-null host ID, enrichment sets:

- `activity.hostId` to the host ID.
- `activity.agentId` to the string form of that host ID.

If host activity data is absent or its host ID is null, the activity is passed through unchanged and a diagnostic message is logged. If the activity itself lacks the expected payload data, it is also returned unchanged.

```mermaid
sequenceDiagram
    participant Activities as Activity Topic
    participant Hosts as Host Activity Topic
    participant Streams as Kafka Streams
    participant Output as Enriched Events Topic
    Activities->>Streams: ActivityMessage keyed by activity ID
    Hosts->>Streams: HostActivityMessage keyed by activity ID
    Streams->>Streams: Left join within five seconds
    Streams->>Streams: Copy host ID into hostId and agentId
    Streams->>Streams: Add message type and type identifier headers
    Streams->>Output: Publish enriched ActivityMessage
```

### Output Headers

Before publishing, the topology processes each output value with a fixed-key processor that adds two headers:

- `MESSAGE_TYPE_HEADER`, containing `FLEET_MDM_POLICY_ACTIVITY_EVENT` for activity types `created_policy`, `edited_policy`, `deleted_policy`, or `applied_spec_policy`.
- `MESSAGE_TYPE_HEADER`, containing `FLEET_MDM_EVENT` for all other activity types.
- `__TypeId__`, containing `com.openframe.kafka.model.debezium.CommonDebeziumMessage`.

The processor forwards the original record after adding the headers. The output is written with the outgoing activity serde and a string key.

```mermaid
flowchart TD
    Joined["Joined Activity Record"] --> Classify["Classify Activity Type"]
    Classify --> Policy["Policy Activity Message Type"]
    Classify --> Fleet["Fleet Activity Message Type"]
    Policy --> Headers["Add Kafka Headers"]
    Fleet --> Headers
    Headers --> TypeId["Add Common Debezium Type ID"]
    TypeId --> Publish["Publish to Enriched Events Topic"]
```

## End-To-End Processing Flow

```mermaid
flowchart LR
    Config["Spring Configuration"] --> Runtime["Kafka Streams Runtime"]
    Runtime --> ReadActivity["Read Fleet Activities"]
    Runtime --> ReadHost["Read Fleet Host Activities"]
    ReadActivity --> ActivityKey["Key by Activity ID"]
    ReadHost --> HostKey["Filter and Key by Activity ID"]
    ActivityKey --> Join["Five-Second Left Join"]
    HostKey --> Join
    Join --> Enrich["Set Host and Agent IDs"]
    Enrich --> Header["Add Message Headers"]
    Header --> Write["Write Enriched Fleet Event"]
```

## Failure And Edge-Case Behavior

The module favors continued stream processing for malformed or incomplete records:

- Unknown message-type header values generate a warning and convert to `null`.
- Invalid host-activity records are filtered out before the join.
- Activities without expected payload data are not enriched but are returned by the enrichment function.
- A missing host-activity match does not remove the activity because the join is left-sided.
- A host activity without a host ID does not overwrite activity fields.
- The default processing guarantee is at least once, so consumers should tolerate duplicate output after retries or restarts.
- Local state is stored under `/tmp/kafka-streams`, which is ephemeral on many containerized deployments. Recreating that state can cause the topology to replay from the earliest available offsets when committed offsets are unavailable.

## Operational Configuration Checklist

Before running the stream service, verify the following:

1. `kafka.stream.enabled` is not set to `false` if the topology should run.
2. One of the bootstrap-server properties resolves to the intended Kafka cluster. Use `openframe.stream.kafka-streams.bootstrap-servers` when the tenant and shared clusters coexist.
3. `spring.application.name` is set so the Streams application ID is valid.
4. Set `openframe.cluster-id` when separate tenant identities must have separate Streams application IDs.
5. Configure the three Fleet topic-name properties used by `ActivityEnrichmentService`.
6. Ensure the service can read the two input topics and write the enriched-events topic.
7. Decide whether `openframe.rmm.execution.script-error-status.enabled` should enable the script-error-aware classifier; absent configuration selects legacy behavior.
8. Account for at-least-once delivery and the local state directory when designing downstream consumers and deployment recovery.

## Source And Ownership

All four components documented here come from the OpenFrame OSS Library's `openframe-stream-service-core` artifact at version `7.0.11`. This repository supplies the tenant deployment context and runs the library code as part of the OpenFrame stream service; the implementation source remains in the OpenFrame OSS Library.
