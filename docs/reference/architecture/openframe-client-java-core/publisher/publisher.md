# Publisher

The Publisher module provides the default event-log publishing adapter used by the OpenFrame client. It translates a client-side event-log publication request into a call to the OSS tenant Kafka producer, using the outbound logs-events topic configured for the deployment.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library at version `7.0.11` and runs as part of this repository's OpenFrame client service. The module currently contains one documented component: `DefaultEventLogsPublisher`.

## Purpose and Scope

Publisher isolates Kafka delivery from the code that creates or handles client events. Its responsibilities are intentionally small:

- Receive an event key, a `KafkaMessage`, and message headers through the `EventLogsPublisher` contract.
- Resolve the destination topic from Spring configuration.
- Delegate delivery to `OssTenantRetryingKafkaProducer`.
- Emit a debug log after the producer call returns.
- Supply the OSS tenant implementation only when the application has not provided another `EventLogsPublisher` bean.

The module does not construct event payloads, define Kafka serialization, manage consumer behavior, or select business-specific event types. Those concerns belong to the callers, the Kafka model, the producer, or the surrounding client-service configuration.

## Position in the Client Runtime

Publisher is a library-provided component assembled into the OpenFrame client service. It sits at the boundary between client event handling and the OSS tenant Kafka transport.

```mermaid
flowchart LR
    EventSource["Client event producer"] --> Contract["EventLogsPublisher contract"]
    Contract --> Publisher["DefaultEventLogsPublisher"]
    Publisher --> Producer["OssTenantRetryingKafkaProducer"]
    Producer --> Kafka["OSS tenant Kafka"]
    Config["openframe.oss-tenant.kafka.topics.outbound.logs-events"] --> Publisher
```

The implementation is part of the `openframe-client-core` library, while the application configuration and service deployment are provided by the tenant repository. This separation permits the same client-core behavior to be reused in deployments with different transport adapters.

## Component Inventory

### DefaultEventLogsPublisher

`DefaultEventLogsPublisher` is a Spring component that implements `EventLogsPublisher`.

| Concern | Implementation detail |
| --- | --- |
| Package | `com.openframe.client.publisher` |
| Role | Default OSS tenant event-log publisher |
| Spring registration | `@Component` |
| Constructor injection | Lombok `@RequiredArgsConstructor` injects the Kafka producer |
| Alternate implementation support | `@ConditionalOnMissingBean` prevents activation when another publisher is available |
| Transport dependency | `OssTenantRetryingKafkaProducer` |
| Destination configuration | `openframe.oss-tenant.kafka.topics.outbound.logs-events` |
| Logging | SLF4J debug message after publishing |

## Publication Contract

The publisher exposes the following operation through `EventLogsPublisher`:

```java
void publish(String key, KafkaMessage event, Map<String, Object> headers)
```

The method receives three pieces of information:

1. **Key** — the Kafka record key passed unchanged to the producer.
2. **Event** — the `KafkaMessage` passed unchanged as the record payload or producer input.
3. **Headers** — the header map passed unchanged to the producer.

The implementation does not mutate or enrich these values. It supplies only the configured topic before delegating to the retrying producer.

## Publication Flow

The normal execution path is synchronous from the publisher's perspective: it calls the producer and then logs that the publication call completed. Any delivery, retry, serialization, or transport behavior after delegation is owned by `OssTenantRetryingKafkaProducer`.

```mermaid
flowchart TD
    Start["publish invoked"] --> Inputs["Receive key, event, and headers"]
    Inputs --> Topic["Read configured logs-events topic"]
    Topic --> Delegate["Call retrying Kafka producer"]
    Delegate --> Result["Producer returns"]
    Result --> Debug["Write debug publication log"]
    Debug --> Finish["Return to caller"]
```

The class makes the following producer call:

```java
kafkaProducer.publish(topic, key, event, headers);
```

The topic is the configured value, while the key, event, and headers come directly from the method invocation.

## Spring Bean Selection

The class is annotated with:

```java
@ConditionalOnMissingBean(
    value = EventLogsPublisher.class,
    ignored = DefaultEventLogsPublisher.class
)
```

This creates a deliberate replacement point:

- If no other `EventLogsPublisher` implementation is registered, Spring creates `DefaultEventLogsPublisher`.
- If an application supplies another `EventLogsPublisher`, the default OSS implementation is not selected.
- The default implementation is ignored during its own missing-bean check, so its presence does not prevent normal registration.

This arrangement supports an OSS deployment using the tenant Kafka producer while allowing a SaaS or other deployment to provide a shared-Kafka publisher without changing event-producing code.

```mermaid
flowchart TD
    Application["Spring application startup"] --> Check{{"Custom EventLogsPublisher present?"}}
    Check -->|"No"| Default["Register DefaultEventLogsPublisher"]
    Check -->|"Yes"| Custom["Use application-provided publisher"]
    Default --> OssKafka["Publish through OSS tenant Kafka"]
    Custom --> SharedKafka["Publish through deployment-specific transport"]
```

## Configuration

The destination topic is injected from the property below:

```text
openframe.oss-tenant.kafka.topics.outbound.logs-events
```

The source code does not provide a default value. Therefore, the active Spring configuration must define this property for the default publisher to have a usable destination. The resolved value is stored in the publisher's `topic` field and supplied to every producer call.

Configuration ownership remains outside this module. When troubleshooting delivery, verify the effective configuration for the OpenFrame client service and confirm that the property resolves to the intended outbound event-log topic.

## Error and Retry Boundaries

`DefaultEventLogsPublisher` does not catch exceptions and does not implement retry loops itself. Its transport boundary is the `OssTenantRetryingKafkaProducer`, whose name and injected type indicate that retry behavior is intentionally delegated to the producer layer.

Operationally, this means:

- Exceptions raised by the producer are allowed to propagate through `publish`.
- The publisher's debug log is reached only after the producer call returns normally.
- Retry policy, backoff, producer acknowledgment behavior, and Kafka client errors must be investigated in the producer implementation and its configuration rather than in this adapter.

The module therefore remains a thin adapter rather than a second reliability layer.

## Logging Behavior

After delegating to the producer, the component writes a debug-level message with the topic and key:

```text
Published command result to oss-tenant Kafka: topic={topic} key={key}
```

The message identifies the logical destination and record key. It does not log the full `KafkaMessage` or header map, which avoids expanding the publisher's logging responsibility to the complete event payload.

Because the message is logged at debug level, production visibility depends on the effective logger configuration for `com.openframe.client.publisher` and its parent packages.

## Dependencies and Boundaries

```mermaid
flowchart LR
    Contract["EventLogsPublisher"] --> Implementation["DefaultEventLogsPublisher"]
    Message["KafkaMessage"] --> Implementation
    Headers["Map<String, Object>"] --> Implementation
    Implementation --> RetryProducer["OssTenantRetryingKafkaProducer"]
    TopicProperty["Configured topic property"] --> Implementation
    RetryProducer --> Broker["OSS tenant Kafka broker"]
```

### Direct Dependencies

- **`EventLogsPublisher`** — the publication abstraction implemented by the component.
- **`KafkaMessage`** — the event model accepted by the contract.
- **`OssTenantRetryingKafkaProducer`** — the transport adapter that receives the topic, key, event, and headers.
- **Spring Framework** — component registration and conditional bean selection.
- **Lombok** — constructor generation through `@RequiredArgsConstructor`.
- **SLF4J** — debug logging through Lombok's `@Slf4j`.

### Deliberate Non-Responsibilities

Publisher does not own:

- Event creation or event classification.
- Kafka topic provisioning.
- Kafka producer construction.
- Retry policy implementation.
- Consumer processing or event acknowledgment.
- Deployment-specific publisher selection beyond Spring's conditional bean mechanism.

## Runtime Scenarios

### OSS Tenant Deployment

In the standard OSS tenant arrangement, no alternative `EventLogsPublisher` bean is present. Spring registers `DefaultEventLogsPublisher`, injects the retrying OSS tenant producer, and injects the configured outbound logs-events topic. Calls to `publish` then flow to the OSS tenant Kafka transport.

### Deployment With a Custom Publisher

A deployment may register a different `EventLogsPublisher` implementation. In that case, the conditional annotation suppresses the default bean, and callers continue to depend on the abstraction rather than on a concrete Kafka implementation.

This is the principal extension point exposed by the module.

## Maintenance Guidance

When changing Publisher, preserve the following invariants:

1. Keep `EventLogsPublisher` as the caller-facing abstraction.
2. Pass the key, event, and headers to the producer without unintended mutation.
3. Keep the topic property externally configurable.
4. Avoid adding a second retry or error-handling policy in this thin adapter unless the transport contract changes.
5. Preserve conditional registration so custom deployment-specific publishers can replace the OSS default.
6. Keep success logging after the producer call so the message does not imply successful delegation before the call is made.

Changes to the producer's retry semantics, Kafka configuration, or event schema should be documented with the corresponding producer, configuration, or message-model component rather than duplicated here.

## Source Reference

The implementation is maintained in the OpenFrame OSS Library:

- [`DefaultEventLogsPublisher.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/publisher/DefaultEventLogsPublisher.java)

The component is consumed by this repository's OpenFrame client service through the pinned `com.openframe.oss:openframe-client-core:7.0.11` dependency.
