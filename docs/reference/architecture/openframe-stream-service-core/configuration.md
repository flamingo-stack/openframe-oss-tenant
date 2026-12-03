# Configuration

The Configuration module is the Spring configuration layer for the OpenFrame Stream Service Core. It is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-stream-service-core` and consumed by this repository's `openframe-stream` service. The module assembles three concerns:

- Selects the execution-outcome classification strategy.
- Converts Kafka message-type headers into the OpenFrame `MessageType` enum.
- Enables and configures Kafka Streams, including bootstrap-server selection, application identity, serialization, processing guarantees, state storage, and consumer and producer tuning.

The implementation is configuration-driven. Spring Boot conditionals and property injection determine which beans are active, while the surrounding stream handlers and enrichment services use the resulting beans to process events.

## Module Scope

The module contains the following configuration classes from OpenFrame OSS Library version `7.0.11`:

| Component | Responsibility | Source |
| --- | --- | --- |
| `ExecutionOutcomeConfig` | Selects the legacy or script-error-aware execution outcome classifier. | [ExecutionOutcomeConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/ExecutionOutcomeConfig.java) |
| `KafkaConfig` | Converts UTF-8 Kafka header values into `MessageType` values. | [KafkaConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/KafkaConfig.java) |
| `KafkaStreamsConfig` | Enables Kafka Streams and publishes serializers, deserializers, and the default Streams configuration. | [KafkaStreamsConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/config/KafkaStreamsConfig.java) |

The module does not define controllers, persistence repositories, or stream business handlers. Those concerns consume the infrastructure established here.

## Architecture Overview

The configuration classes form a small dependency-injection boundary around the stream runtime. `KafkaStreamsConfig` supplies the Kafka Streams runtime and message Serdes, `KafkaConfig` supplies header conversion, and `ExecutionOutcomeConfig` supplies the execution-result policy.

```mermaid
flowchart TD
    Properties["Spring Properties"] --> Outcome["ExecutionOutcomeConfig"]
    Properties --> Streams["KafkaStreamsConfig"]
    Headers["Kafka Message Headers"] --> HeaderConverter["MessageType Converter"]
    Outcome --> Classifier["ExecutionOutcomeClassifier"]
    Streams --> Runtime["Kafka Streams Runtime"]
    Streams --> Serdes["Activity and Host Activity Serdes"]
    HeaderConverter --> Consumers["Kafka Consumers and Handlers"]
    Serdes --> Topology["Stream Topology"]
    Runtime --> Topology
    Classifier --> ExecutionHandlers["Execution Outcome Handlers"]
```

## Configuration Lifecycle

Spring discovers the configuration classes during application startup. Conditional annotations then decide whether a bean is registered. The Kafka Streams configuration is enabled by default unless explicitly disabled, while the execution classifier is selected by the script-error-status property.

```mermaid
sequenceDiagram
    participant App as "Stream Service"
    participant Spring as "Spring Context"
    participant Config as "Configuration Beans"
    participant Kafka as "Kafka Streams"
    App->>Spring: "Start application"
    Spring->>Config: "Evaluate conditional properties"
    Config-->>Spring: "Register selected beans"
    Spring->>Kafka: "Create Streams runtime"
    Kafka->>Kafka: "Build topology and state stores"
    Kafka-->>App: "Begin event processing"
```

## Execution Outcome Configuration

`ExecutionOutcomeConfig` exposes exactly one `ExecutionOutcomeClassifier` bean for a given application context:

- When `openframe.rmm.execution.script-error-status.enabled=true`, Spring registers `scriptErrorOutcomeClassifier`, constructed with `true`.
- When the property is `false`, Spring registers `legacyOutcomeClassifier`, constructed with `false`.
- When the property is absent, the legacy classifier is selected because the legacy bean uses `matchIfMissing = true`.

This makes the default behavior backward-compatible while allowing deployments to opt into explicit script-error status handling.

```mermaid
flowchart TD
    Start["Create Spring Context"] --> Flag{"Script Error Status Enabled?"}
    Flag -->|"true"| Script["Create Classifier with Script Error Handling"]
    Flag -->|"false"| Legacy["Create Legacy Classifier"]
    Flag -->|"missing"| Legacy
    Script --> Outcome["ExecutionOutcomeClassifier Bean"]
    Legacy --> Outcome
```

### Property

| Property | Accepted value | Default | Effect |
| --- | --- | --- | --- |
| `openframe.rmm.execution.script-error-status.enabled` | `true` or `false` | `false` behavior | Chooses the execution outcome classification strategy. |

Because the two bean methods are mutually conditional, callers can inject `ExecutionOutcomeClassifier` without knowing which policy was selected.

## Kafka Header Conversion

`KafkaConfig` publishes a `Converter<byte[], MessageType>` bean named `messageTypeConverter`. Its conversion algorithm is:

1. Decode the byte array as UTF-8.
2. Convert the resulting text to uppercase.
3. Resolve the text with `MessageType.valueOf(...)`.
4. Return the enum when resolution succeeds.
5. Log a warning and return `null` when the header does not name a known enum value.

The conversion is case-insensitive from the caller's perspective because values are normalized to uppercase before enum lookup. Unknown values do not throw an exception from the converter; they are reported through the logger and represented as `null`.

```mermaid
flowchart LR
    Bytes["Kafka Header Bytes"] --> Utf8["Decode as UTF-8"]
    Utf8 --> Upper["Normalize to Uppercase"]
    Upper --> Lookup{"Known MessageType?"}
    Lookup -->|"yes"| Enum["MessageType Enum"]
    Lookup -->|"no"| Warn["Log Warning"]
    Warn --> Null["Return null"]
```

The converter is intentionally narrow: it does not provide a fallback enum and does not alter the Kafka record payload. Payload serialization is handled separately by the Kafka Streams Serdes.

## Kafka Streams Configuration

`KafkaStreamsConfig` is annotated with `@EnableKafkaStreams`. Its configuration is active when `kafka.stream.enabled=true`; it is also active when that property is missing because `matchIfMissing=true`. Setting the property to `false` prevents the Kafka Streams configuration from being registered.

### Bootstrap Server Resolution

The `bootstrapServers` field uses a property precedence chain:

1. `openframe.stream.kafka-streams.bootstrap-servers`
2. `spring.oss-tenant.kafka.bootstrap-servers`
3. `spring.saas.kafka.bootstrap-servers`
4. An empty string if none is configured

The explicit stream-specific property is useful when both tenant and shared Kafka clusters are present. It allows the topology to read from the cluster containing the required source topics instead of inheriting the general application Kafka connection.

```mermaid
flowchart TD
    Specific["openframe.stream.kafka-streams.bootstrap-servers"] --> Choice{"Configured?"}
    Choice -->|"yes"| Selected["Selected Bootstrap Servers"]
    Choice -->|"no"| Tenant["spring.oss-tenant.kafka.bootstrap-servers"]
    Tenant --> TenantChoice{"Configured?"}
    TenantChoice -->|"yes"| Selected
    TenantChoice -->|"no"| SaaS["spring.saas.kafka.bootstrap-servers"]
    SaaS --> SaaSChoice{"Configured?"}
    SaaSChoice -->|"yes"| Selected
    SaaSChoice -->|"no"| Empty["Empty Value"]
```

### Application Identity

The Streams application ID is built from `spring.application.name` and the optional `openframe.cluster-id`:

- If `openframe.cluster-id` is missing, `null`, or blank after trimming, the application name is used unchanged.
- Otherwise, the application ID is `<application-name>-<trimmed-cluster-id>`.

Adding the cluster identifier namespaces Kafka Streams state and consumer-group identity for tenant-oriented deployments, reducing collisions between otherwise similarly named service instances.

### Runtime Properties

The default `KafkaStreamsConfiguration` bean sets the following properties:

| Category | Setting | Value | Purpose |
| --- | --- | --- | --- |
| Identity | `application.id` | Derived application ID | Identifies the Streams application. |
| Connectivity | `bootstrap.servers` | Resolved property value | Locates Kafka brokers. |
| Keys | `default.key.serde` | String Serde | Serializes stream keys as strings. |
| Delivery | `processing.guarantee` | `at_least_once` | Provides at-least-once processing semantics. |
| Parallelism | `num.stream.threads` | `1` | Runs one stream-processing thread. |
| State | `state.dir` | `/tmp/kafka-streams` | Stores local Kafka Streams state. |
| Consumer | `auto.offset.reset` | `earliest` | Starts from the earliest available offset when no committed offset exists. |
| Consumer | `max.poll.records` | `100` | Limits records returned by a consumer poll. |
| Scheduling | `max.task.idle.ms` | `5000` | Allows stream time to advance when a partition has no data. |
| Producer | `batch.size` | `16384` | Sets the producer batch size. |
| Producer | `linger.ms` | `10` | Allows a short batching interval. |
| Producer | `buffer.memory` | `33554432` | Allocates producer buffering memory. |

The `max.task.idle.ms` setting is especially relevant to left-join windows: an inactive `host-activities` partition should not prevent stream time from advancing and windows from closing.

## Serialization And Deserialization

The module publishes three Serde beans:

- `activityMessageSerde` serializes and deserializes `ActivityMessage` with Jackson and the injected application `JsonMapper`.
- `hostActivityMessageSerde` serializes and deserializes `HostActivityMessage` with the same mapper.
- `outgoingActivityMessageSerde` uses `JacksonJsonSerde<ActivityMessage>` and disables type metadata on serialization so outgoing messages retain the expected application payload shape.

Using the application mapper for all three Serdes keeps stream payload handling consistent with the rest of the service. Keys remain strings through the default key Serde, while topology-specific value Serdes can be selected for activity and host-activity records.

```mermaid
flowchart LR
    Input["Kafka Activity Records"] --> ActivitySerde["ActivityMessage Serde"]
    HostInput["Kafka Host Activity Records"] --> HostSerde["HostActivityMessage Serde"]
    Mapper["Application JsonMapper"] --> ActivitySerde
    Mapper --> HostSerde
    Mapper --> OutgoingSerde["Outgoing ActivityMessage Serde"]
    ActivitySerde --> Topology["Stream Topology"]
    HostSerde --> Topology
    Topology --> OutgoingSerde
    OutgoingSerde --> Output["Outgoing Kafka Records"]
```

## Integration With the Stream Service

At runtime, the Configuration module sits below the stream-processing components and above Kafka. The wider `openframe-stream` service supplies handlers, deserializers, enrichment services, and listeners; those components rely on the beans created here rather than constructing Kafka infrastructure themselves.

```mermaid
flowchart TD
    Kafka["Kafka Cluster"] --> Deserializers["Event Deserializers"]
    Config["Configuration Module"] --> Runtime["Kafka Streams Runtime"]
    Config --> Header["MessageType Header Converter"]
    Runtime --> Listeners["Stream Listeners"]
    Deserializers --> Handlers["Message Handlers"]
    Listeners --> Handlers
    Header --> Handlers
    Handlers --> Enrichment["Enrichment Services"]
    Enrichment --> Results["Processed Events and Results"]
    Outcome["ExecutionOutcomeClassifier"] --> Handlers
```

The Configuration module therefore establishes runtime policy and infrastructure, while event-specific behavior remains in the stream handlers and enrichment services. This separation keeps deployment differences in properties instead of requiring separate application builds.

## Operational Guidance

### Enabling Kafka Streams

Kafka Streams is enabled by default. To disable the configuration, set the property below in the active Spring environment:

```yaml
kafka:
  stream:
    enabled: false
```

### Selecting A Kafka Cluster

Use the stream-specific property when the topology must use a Kafka cluster different from the application's default tenant or SaaS cluster:

```yaml
openframe:
  stream:
    kafka-streams:
      bootstrap-servers: kafka.example.internal:9092
```

The exact broker address, security settings, and credentials remain deployment concerns and should be supplied through the service's environment-specific configuration.

### Opting Into Script Error Status

To use the script-error-aware classifier, set:

```yaml
openframe:
  rmm:
    execution:
      script-error-status:
        enabled: true
```

If this setting is omitted, the legacy classifier is selected.

## Failure And Edge-Case Behavior

- An unknown Kafka `MessageType` header produces a warning and a `null` conversion result rather than an enum lookup exception.
- A missing `openframe.cluster-id` does not prevent startup; the application name becomes the Streams application ID.
- A blank cluster ID is treated like a missing cluster ID after trimming.
- A missing `kafka.stream.enabled` property enables Kafka Streams.
- A missing script-error-status property selects legacy execution outcome behavior.
- If no bootstrap-server property resolves, the configuration supplies an empty value. Deployment configuration must therefore provide one of the supported bootstrap-server properties before the Streams runtime can connect successfully.
- Kafka Streams state is written under `/tmp/kafka-streams`; container or host lifecycle policies should account for the ephemeral nature of that location.

## Design Summary

The Configuration module provides a policy-controlled, property-driven foundation for the OpenFrame Stream Service Core:

1. Spring conditionals choose compatible execution behavior.
2. Kafka headers are normalized into domain-level message types.
3. Kafka Streams receives a namespaced application identity and explicit processing defaults.
4. Shared Jackson configuration keeps inbound and outbound event shapes consistent.
5. Stream-specific broker selection supports both tenant and shared-cluster deployments.

The implementation is intentionally limited to wiring and runtime defaults. Stream topology behavior, event deserialization, enrichment, and downstream handling belong to the surrounding OpenFrame Stream Service Core components in the OpenFrame OSS Library.
