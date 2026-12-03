# Publisher

The Publisher module provides the OpenFrame Client's default implementation for emitting command-result and event-log messages to the OpenFrame OSS Tenant Kafka transport. It is implemented by `DefaultEventLogsPublisher`, a Spring-managed adapter that connects the client event-publishing contract to the retry-capable OSS Tenant Kafka producer.

The implementation belongs to the `openframe-client-core` library from the OpenFrame OSS Library and runs as part of this repository's `openframe-client` service. Its source is maintained in the upstream library:

[DefaultEventLogsPublisher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/publisher/DefaultEventLogsPublisher.java)

## Purpose And Scope

Publisher has one focused responsibility: publish an event represented by `KafkaMessage` to the configured outbound logs-events Kafka topic.

The module:

- Implements the `EventLogsPublisher` publishing contract.
- Delegates delivery to `OssTenantRetryingKafkaProducer`.
- Reads the destination topic from `openframe.oss-tenant.kafka.topics.outbound.logs-events`.
- Preserves the caller-provided message key and headers.
- Logs a debug message after handing the event to the producer.
- Supplies the OSS deployment default only when another `EventLogsPublisher` implementation has not been registered.

The module does not define event payload schemas, Kafka connection lifecycle management, retry policy, or consumer behavior. Those concerns are supplied by the Kafka model and producer dependencies and by the surrounding client runtime.

## Architectural Position

Publisher sits at the outbound boundary of the OpenFrame Client. Upstream client logic creates or receives a `KafkaMessage` and invokes the `EventLogsPublisher` contract. The default implementation then selects the configured OSS Tenant topic and delegates to the retrying producer.

```mermaid
flowchart LR
    ClientFlow["OpenFrame Client Flow"] --> PublisherContract["EventLogsPublisher Contract"]
    PublisherContract --> DefaultPublisher["DefaultEventLogsPublisher"]
    DefaultPublisher --> RetryProducer["OssTenantRetryingKafkaProducer"]
    RetryProducer --> Kafka["OSS Tenant Kafka"]
    Kafka --> LogsTopic["Configured Logs Events Topic"]
```

The implementation is intentionally replaceable. A deployment that supplies a different `EventLogsPublisher` bean can provide its own transport or shared-Kafka behavior, while the OSS default remains available for deployments without an override.

## Components And Responsibilities

### Default Event Logs Publisher

`DefaultEventLogsPublisher` is a Spring `@Component` and implements `EventLogsPublisher`.

Its dependencies and state are:

| Element | Role |
| --- | --- |
| `OssTenantRetryingKafkaProducer kafkaProducer` | Sends the event using the OSS Tenant Kafka delivery path and its retry behavior. |
| `String topic` | Holds the destination topic injected from application configuration. |
| `publish(String key, KafkaMessage event, Map<String, Object> headers)` | Delegates the event to the producer and records a debug log. |

The class uses Lombok's required-constructor generation, so the producer is constructor-injected by Spring. The topic is field-injected with Spring's `@Value` configuration binding.

### Event Logs Publisher Contract

`DefaultEventLogsPublisher` is designed around the `EventLogsPublisher` abstraction rather than being called directly by application code. This keeps event-producing workflows independent from the transport implementation and allows a SaaS deployment or another runtime profile to register a different publisher.

The contract accepts three pieces of delivery data:

1. A message key used by the Kafka producer.
2. A `KafkaMessage` containing the event payload and envelope data.
3. A map of headers propagated to the Kafka message.

The provided component code establishes the implementation boundary, but the contract definition is supplied by the surrounding OpenFrame Client library.

### OSS Tenant Retrying Kafka Producer

`OssTenantRetryingKafkaProducer` is the transport dependency used by the default publisher. Publisher passes the configured topic, key, event, and headers to its `publish` method without transforming them.

This separation leaves retry and transport concerns in the producer layer. Publisher therefore acts as a small adapter rather than duplicating producer configuration or retry logic.

## Configuration

The destination topic is configured through the following property:

```yaml
openframe:
  oss-tenant:
    kafka:
      topics:
        outbound:
          logs-events: <configured-topic-name>
```

The actual topic name is deployment-specific and must be supplied by the application's active configuration. The component does not provide a hard-coded fallback in the implementation shown here.

The Kafka bootstrap configuration, producer settings, and retry behavior are outside this module's source file. They are owned by the OpenFrame Client runtime and the OSS Tenant Kafka producer dependency.

## Publication Flow

The publication path is synchronous from the caller's perspective: the publisher invokes the producer directly and returns after that producer call completes.

```mermaid
sequenceDiagram
    participant Flow as Client Flow
    participant Contract as EventLogsPublisher
    participant Publisher as DefaultEventLogsPublisher
    participant Producer as OssTenantRetryingKafkaProducer
    participant Kafka as OSS Tenant Kafka

    Flow->>Contract: publish(key, event, headers)
    Contract->>Publisher: Dispatch event
    Publisher->>Producer: publish(topic, key, event, headers)
    Producer->>Kafka: Send event with retry support
    Kafka-->>Producer: Delivery result
    Producer-->>Publisher: Return from publish
    Publisher-->>Flow: Return
```

The implementation logs the topic and key at debug level after the producer call returns:

```java
log.debug("Published command result to oss-tenant Kafka: topic={} key={}", topic, key);
```

The log statement identifies the destination and partitioning key without logging the complete event payload or header map.

## Bean Selection And Deployment Behavior

The component is annotated with:

```java
@ConditionalOnMissingBean(value = EventLogsPublisher.class, ignored = DefaultEventLogsPublisher.class)
```

This condition gives the module a default-and-override model:

- If no other `EventLogsPublisher` bean exists, Spring registers `DefaultEventLogsPublisher`.
- If another implementation exists, Spring can use that implementation instead.
- The default class is explicitly ignored by the condition so its own presence does not prevent the condition from being evaluated.

This is useful when the same client library is used by multiple deployment models. The OSS Tenant runtime uses the OSS Tenant Kafka producer, while another deployment can supply a publisher backed by a different Kafka topology or transport policy.

```mermaid
flowchart TD
    Startup["Spring Application Startup"] --> FindPublisher["Look for EventLogsPublisher Bean"]
    FindPublisher --> HasOverride{{"Custom Publisher Exists?"}}
    HasOverride -->|"Yes"| CustomPublisher["Use Custom EventLogsPublisher"]
    HasOverride -->|"No"| DefaultPublisher["Register DefaultEventLogsPublisher"]
    DefaultPublisher --> ConfigTopic["Resolve Logs Events Topic"]
    CustomPublisher --> RuntimeFlow["Application Event Flow"]
    ConfigTopic --> RuntimeFlow
```

## Data And Delivery Semantics

Publisher forwards the input values as received:

| Input | Handling |
| --- | --- |
| `key` | Passed unchanged to the producer and included in the debug log. |
| `event` | Passed unchanged as a `KafkaMessage`. |
| `headers` | Passed unchanged to the producer. |
| `topic` | Resolved from `openframe.oss-tenant.kafka.topics.outbound.logs-events`. |

The implementation does not expose a return value or define a separate acknowledgment object. Delivery outcome and retry handling are therefore determined by the producer call. Callers should treat exceptions from the producer as part of the publication contract unless a higher-level service catches and handles them.

## Error Handling And Observability

Publisher itself does not catch, translate, or suppress producer exceptions. This preserves the producer's delivery semantics and allows the caller or surrounding framework to decide whether to retry, record failure, or abort the current operation.

The available observability behavior is:

- Debug logging after the producer invocation returns.
- Topic and message key included in the debug message.
- No payload or header values included in the debug message.
- Retry behavior delegated to `OssTenantRetryingKafkaProducer`.

Because the success log is emitted after the producer call, it indicates that the producer accepted the call according to its own return semantics. It should not be interpreted as an independent broker-level delivery receipt unless the producer defines its call as such.

## Integration With The OpenFrame Client

Publisher is part of the OpenFrame Client's outbound messaging surface. Client workflows that report command results or related event logs can depend on the `EventLogsPublisher` abstraction without knowing whether the active runtime uses the OSS Tenant default or a replacement implementation.

The relationship can be summarized as follows:

```mermaid
flowchart TD
    ResultFlow["Command Result Or Event Log"] --> EventContract["EventLogsPublisher"]
    EventContract --> Selection["Spring Bean Selection"]
    Selection --> OssImplementation["DefaultEventLogsPublisher"]
    Selection --> Replacement["Deployment-Specific Publisher"]
    OssImplementation --> OssProducer["OssTenantRetryingKafkaProducer"]
    OssProducer --> OutboundTopic["Outbound Logs Events Topic"]
    Replacement --> AlternateTransport["Alternate Transport Or Kafka Topology"]
```

This design keeps the client domain flow stable while allowing transport topology to vary by deployment.

## Lifecycle And Threading Considerations

`DefaultEventLogsPublisher` is a singleton Spring component by default. It contains no mutable per-message state: the configured topic is stable after application configuration, and each invocation receives its key, event, and headers as method arguments.

The class does not create threads, schedules work, buffer events, or manage producer shutdown. Those lifecycle responsibilities belong to Spring and the injected Kafka producer. Any concurrency, batching, asynchronous delivery, or retry implementation should therefore be evaluated in the producer dependency rather than inferred from this adapter.

## Extension Points

The primary extension point is the `EventLogsPublisher` interface. A replacement implementation can be registered when a deployment needs to:

- Publish to a shared Kafka cluster.
- Use a different topic naming convention.
- Add deployment-specific metadata or headers.
- Integrate another transport.
- Apply a different delivery or observability policy.

A replacement should preserve the contract's handling of the message key, `KafkaMessage`, and headers unless the deployment explicitly defines a different compatibility boundary.

## Testing Considerations

Tests for Publisher should focus on the adapter's observable contract:

- The configured topic is passed to the producer.
- The key, event, and headers are forwarded unchanged.
- The producer is invoked once for a publication request.
- A producer failure is not silently swallowed by the publisher.
- The default bean is available when no other `EventLogsPublisher` exists.
- A custom `EventLogsPublisher` can prevent the OSS default from being selected.
- The debug log contains the topic and key without exposing the event payload.

Transport retry behavior, Kafka broker connectivity, and producer-level serialization belong in producer or integration tests rather than unit tests for this thin adapter.

## Operational Checklist

When diagnosing a missing or delayed event, verify the following in order:

1. Confirm that the active Spring context selected the intended `EventLogsPublisher` bean.
2. Confirm that `openframe.oss-tenant.kafka.topics.outbound.logs-events` resolves to the expected topic.
3. Confirm that the OpenFrame Client Kafka bootstrap and authentication settings are valid.
4. Inspect producer-level retry and failure logs.
5. Use the Publisher debug log to correlate the configured topic and message key.
6. Verify the corresponding Kafka topic and consumer processing outside the Publisher module.

## Summary

Publisher is a deliberately narrow integration module. `DefaultEventLogsPublisher` adapts the `EventLogsPublisher` contract to `OssTenantRetryingKafkaProducer`, obtains its outbound logs-events topic from configuration, forwards event data without transformation, and remains replaceable through Spring conditional bean selection. Its behavior is consequently easy to substitute and test, while transport reliability and broker-specific concerns remain in the producer and deployment layers.
