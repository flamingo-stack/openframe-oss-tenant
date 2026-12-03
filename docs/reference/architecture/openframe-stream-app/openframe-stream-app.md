# Openframe Stream App

## Overview

The Openframe Stream App is the Spring Boot entry point for the OpenFrame tenant's event-stream processing service. It starts the application, enables Kafka support, and scans the packages that provide stream processing, data access, and Kafka producer infrastructure.

The application exposes no controllers or HTTP routes in the provided components. Its primary runtime responsibility is consuming the configured inbound logs-events Kafka topic and delegating each message to the shared generic JSON message processor.

The deployable application is published as the `com.openframe:openframe-stream` Maven artifact at version `1.0.0-SNAPSHOT`. It consumes the OpenFrame OSS Library stream service core at version `7.0.11`, together with the repository's data and Kafka-related modules.

## Architecture Overview

The application is intentionally thin. `StreamApplication` supplies the runtime bootstrap and component-scan boundaries, while `LogsEventListener` adapts Kafka records into calls to the shared processor.

```mermaid
flowchart LR
    Kafka["Kafka logs-events topic"] --> Listener["Logs Event Listener"]
    Listener --> Header["message-type header"]
    Listener --> Payload["Common Debezium message"]
    Header --> Processor["Generic JSON Message Processor"]
    Payload --> Processor
    Processor --> Handlers["Shared stream handlers"]
    Processor --> Data["OpenFrame data components"]

    subgraph app["Openframe Stream App"]
        Listener
        Processor
    end

    subgraph runtime["Spring Boot Runtime"]
        Bootstrap["Stream Application"]
        KafkaSupport["Kafka listener infrastructure"]
    end

    Bootstrap --> Listener
    KafkaSupport --> Listener
```

### Bootstrap Boundaries

`com.openframe.stream.StreamApplication` is the executable entry point. Its responsibilities are:

- Starting the Spring context through `SpringApplication.run`.
- Enabling Kafka listener support with `@EnableKafka`.
- Enabling Spring Boot auto-configuration with `@SpringBootApplication`.
- Scanning `com.openframe.stream` for stream application components.
- Scanning `com.openframe.data` for data models and data services.
- Scanning `com.openframe.kafka.producer` for Kafka producer infrastructure.

The explicit scan list is important because it defines the application-visible boundaries for components that are not necessarily under the stream application's immediate package tree.

### Event Consumption Boundary

`com.openframe.stream.listener.LogsEventListener` is a conditional Kafka consumer for the generic logs-events topic. The topic name is supplied by the property `openframe.oss-tenant.kafka.topics.inbound.logs-events.name`.

The listener uses:

- Consumer group `openframe-oss-logs-events-group`.
- Listener container factory `ossTenantKafkaListenerContainerFactory`.
- `CommonDebeziumMessage` as the payload type.
- The `KafkaHeader.MESSAGE_TYPE_HEADER` header, converted to the `MessageType` model.
- `GenericJsonMessageProcessor` as the processing boundary.

Because the listener is annotated with `@ConditionalOnProperty`, it is registered only when the logs-events topic-name property is present. This allows deployments that do not configure that inbound stream to omit the consumer rather than starting an unusable listener.

## How Logs Events Flow

A single logs-events topic can carry multiple event types. The listener does not select a topic based on event type. Instead, it reads the `message-type` Kafka header and passes that value alongside the common Debezium payload to the generic processor.

```mermaid
sequenceDiagram
    participant Kafka as "Kafka"
    participant Listener as "Logs Event Listener"
    participant Processor as "Generic JSON Message Processor"
    participant Handlers as "Shared Stream Handlers"

    Kafka->>Listener: Record with CommonDebeziumMessage payload
    Kafka->>Listener: message-type header
    Listener->>Listener: Log received event type
    Listener->>Processor: process(message, messageType)
    Processor->>Handlers: Dispatch event-specific processing
    Handlers-->>Processor: Processing result or side effects
    Processor-->>Listener: Return or throw
    Listener-->>Kafka: Consumer callback completes
```

### Successful Processing

For a successfully received record, the listener logs the event type and invokes `messageProcessor.process(message, messageType)`. The processor owns the event-specific interpretation and downstream handling; the listener remains independent of the concrete event types carried by the topic.

### Failure Handling

The listener wraps processing in a `try`/`catch` block. If processing raises an exception, it logs an error containing the event type and exception. The provided implementation does not rethrow the exception from the listener method, and it does not define an explicit retry, dead-letter, or acknowledgment policy. Those behaviors, if enabled, belong to the configured Kafka container factory or shared stream infrastructure rather than to this application component.

## Components

### Stream Application

**Source:** `openframe/services/openframe-stream/src/main/java/com/openframe/stream/StreamApplication.java`

`StreamApplication` is the only executable bootstrap class in the provided application module. It assembles the Spring Boot context and makes the stream, data, and Kafka producer packages available for dependency injection.

### Logs Event Listener

**Source:** `openframe/services/openframe-stream/src/main/java/com/openframe/stream/listener/LogsEventListener.java`

`LogsEventListener` is a Spring component with constructor injection supplied by Lombok's `@RequiredArgsConstructor`. It binds one Kafka listener method to the configured logs-events topic and translates the Kafka record boundary into a processor call.

Its design has four notable properties:

1. **Configuration-controlled activation:** the component is enabled only when the inbound topic-name property exists.
2. **Shared topic contract:** multiple event types share the same topic.
3. **Header-based dispatch:** the `message-type` header identifies the concrete message type.
4. **Processor delegation:** event-specific behavior is kept outside the listener.

## Dependency Roles

The application depends on shared components supplied by the OpenFrame OSS Library and the tenant repository's other modules.

| Dependency area | Runtime role |
|---|---|
| OpenFrame stream service core | Kafka configuration, listener infrastructure, deserialization, generic message processing, and event handlers used by the stream service |
| OpenFrame data components | Data models and persistence-facing services included through the `com.openframe.data` scan boundary |
| Kafka producer components | Producer-side infrastructure included through the `com.openframe.kafka.producer` scan boundary |
| Spring Boot | Application lifecycle, auto-configuration, dependency injection, and conditional component registration |
| Spring Kafka | Kafka listener annotations, container integration, payload binding, and header binding |

The stream service core is pinned to version `7.0.11` in the repository's dependency graph. The application should be reviewed together with that library when changing deserializers, processors, handler registration, or Kafka container behavior.

## Configuration Contract

The provided application code establishes one directly observable configuration key:

| Property | Used by | Purpose |
|---|---|---|
| `openframe.oss-tenant.kafka.topics.inbound.logs-events.name` | `LogsEventListener` | Names the inbound Kafka topic and controls whether the listener bean is created |

The listener also refers to the named container factory `ossTenantKafkaListenerContainerFactory`. Its serializer, deserializer, acknowledgment, error-handling, and retry settings are not defined in the provided application files. They must therefore be documented from the active stream-service configuration rather than inferred here.

## Operational Considerations

### Consumer Identity

All instances of this listener use the fixed consumer group `openframe-oss-logs-events-group`. Scaling the deployment horizontally therefore distributes partitions among instances in that group, subject to Kafka partition assignment.

### Observability

The listener emits an informational log when it receives a record and an error log when processing fails. The informational message includes the resolved `MessageType`; the error message includes the same type and the exception. No metrics or tracing behavior is defined directly in the provided listener.

### Message Contract

The listener expects both:

- A payload compatible with `CommonDebeziumMessage`.
- A Kafka header identified by `KafkaHeader.MESSAGE_TYPE_HEADER` and convertible to `MessageType`.

Records that cannot be bound to either contract may fail before or during listener invocation, depending on the configured Kafka message converter and container factory.

### Deployment Readiness

Before enabling the listener in a deployment, verify that:

- The logs-events topic name property is configured.
- The topic exists and is reachable from the application.
- The `ossTenantKafkaListenerContainerFactory` bean is available.
- Producers include the expected message-type header.
- The application can resolve the shared data and Kafka producer components scanned by `StreamApplication`.

## Extension Points

Changes to this module should preserve the separation between transport and event processing:

- Add or change topic bindings in listener components.
- Keep event-type dispatch in the shared processor or handler layer.
- Keep Kafka container policies in configuration and infrastructure components.
- Add application-specific components under packages included by the explicit component scan, or update the scan boundary deliberately.
- Preserve the `MessageType` header contract when introducing new events on the shared topic.

## Source Map

| Component | Location |
|---|---|
| Stream Application | `openframe/services/openframe-stream/src/main/java/com/openframe/stream/StreamApplication.java` |
| Logs Event Listener | `openframe/services/openframe-stream/src/main/java/com/openframe/stream/listener/LogsEventListener.java` |

This document covers the two core components supplied for the Openframe Stream App module. Shared processor, deserializer, handler, persistence, and Kafka infrastructure behavior belongs to the corresponding library and infrastructure components referenced above.
