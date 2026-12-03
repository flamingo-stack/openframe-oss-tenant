# Openframe Stream Applications

## Overview

The Openframe Stream Applications module is the executable entry point for the tenant's stream-processing service. It bootstraps a Spring Boot application, enables Kafka integration, discovers the stream service and data components, and consumes log events from a configurable Kafka topic.

The module contains two application-level components:

- `StreamApplication`, which starts and configures the process.
- `LogsEventListener`, which receives generic log events and delegates their interpretation and handling to the stream-processing core.

The application is intentionally thin. Event deserialization, message-type handling, and downstream processing are supplied by the OpenFrame OSS Library, pinned by this repository to version `7.0.11` for the Maven stream-service dependency. The tenant application assembles those capabilities into a runnable service and supplies the deployment-specific Kafka topic configuration.

## Responsibilities

Openframe Stream Applications is responsible for:

1. Starting the stream service through Spring Boot.
2. Enabling Spring Kafka support.
3. Scanning the stream, data, and Kafka producer packages used by the service.
4. Registering a conditional consumer for the inbound `logs-events` topic.
5. Reading the concrete event type from the `message-type` Kafka header.
6. Forwarding the Debezium-compatible message and resolved message type to `GenericJsonMessageProcessor`.
7. Logging receipt and processing failures without allowing an exception from one listener invocation to escape the listener boundary.

It does not define the generic message processor, Kafka container factory, Debezium message model, or event-specific handlers. Those capabilities belong to the stream-service and shared library layers.

## Architecture Overview

```mermaid
flowchart LR
    Kafka["Kafka logs.events topic"] --> Listener["LogsEventListener"]
    Header["message-type header"] --> Listener
    Listener --> Processor["GenericJsonMessageProcessor"]
    Processor --> Handlers["OpenFrame stream handlers"]
    Handlers --> Data["OpenFrame data components"]
    App["StreamApplication"] --> Spring["Spring Boot context"]
    Spring --> Listener
    Spring --> KafkaConfig["Kafka listener configuration"]
    KafkaConfig --> Kafka
```

At startup, `StreamApplication` creates the Spring application context. Component scanning discovers the listener and the stream-service components that provide the processor and Kafka infrastructure. Once the configured topic is available, Kafka invokes `LogsEventListener` for each consumed record.

## Components

### Stream Application

`StreamApplication` is the process entry point in the `com.openframe.stream` package. Its `main` method delegates startup to `SpringApplication.run`.

The class uses three Spring annotations to assemble the runtime:

- `@SpringBootApplication` enables Spring Boot configuration, component scanning, and auto-configuration.
- `@EnableKafka` enables Kafka listener processing.
- `@ComponentScan` explicitly includes:
  - `com.openframe.stream` for stream application components and handlers.
  - `com.openframe.data` for data models and data integrations.
  - `com.openframe.kafka.producer` for shared Kafka producer infrastructure.

The explicit scan is important because the application is not limited to its own package. It makes shared data and producer components available in the same application context as the stream consumers.

### Logs Event Listener

`LogsEventListener` is a Spring component that consumes the generic logs-events stream. It is constructed with a `GenericJsonMessageProcessor`, supplied by the stream-service core.

The listener has the following runtime characteristics:

- The component is enabled only when `openframe.oss-tenant.kafka.topics.inbound.logs-events.name` is defined.
- The topic name is resolved from that property rather than hard-coded in Java.
- The Kafka consumer group is `openframe-oss-logs-events-group`.
- The listener uses `ossTenantKafkaListenerContainerFactory`.
- The payload is a `CommonDebeziumMessage`.
- The concrete event type is supplied through `KafkaHeader.MESSAGE_TYPE_HEADER`, represented by the `MessageType` enum.
- The message and type are passed to `messageProcessor.process(message, messageType)`.

The topic is deliberately generic: multiple log event types share one topic, and the header identifies the concrete type. This avoids requiring a separate Kafka topic for every event type.

## Event Processing Flow

```mermaid
sequenceDiagram
    participant Kafka as "Kafka"
    participant Listener as "LogsEventListener"
    participant Processor as "GenericJsonMessageProcessor"
    participant Handler as "Stream event handler"
    participant Data as "Data layer"

    Kafka->>Listener: Deliver CommonDebeziumMessage
    Kafka->>Listener: Include message-type header
    Listener->>Listener: Resolve MessageType
    Listener->>Processor: process(message, messageType)
    Processor->>Handler: Dispatch event by message type
    Handler->>Data: Apply event-specific processing
    Data-->>Handler: Processing result
    Handler-->>Processor: Complete dispatch
    Processor-->>Listener: Return
    Listener-->>Kafka: Listener invocation completes
```

If processing fails, the listener catches the exception and writes an error log containing the message type and exception details. The source component does not rethrow the exception or implement retry and dead-letter behavior itself; those semantics, if configured, are provided by the Kafka container and surrounding stream-service infrastructure.

## Configuration Contract

The listener is controlled by the following application property:

```yaml
openframe:
  oss-tenant:
    kafka:
      topics:
        inbound:
          logs-events:
            name: logs.events
```

The value is an example of the expected property shape. The deployment configuration determines the actual topic name and should be treated as the source of truth for a running environment.

The listener also relies on the following infrastructure being available in the Spring context:

| Dependency | Role |
| --- | --- |
| `ossTenantKafkaListenerContainerFactory` | Creates and manages the Kafka listener container. |
| `CommonDebeziumMessage` | Carries the consumed Debezium-compatible payload. |
| `KafkaHeader.MESSAGE_TYPE_HEADER` | Identifies the concrete event type in the record headers. |
| `MessageType` | Provides the application-level event type value. |
| `GenericJsonMessageProcessor` | Dispatches and processes the generic message. |

These types are imported from shared OpenFrame Kafka, data, and stream-service code rather than implemented in this module.

## Startup and Bean Discovery

The startup sequence is:

1. The JVM invokes `StreamApplication.main`.
2. Spring Boot creates the application context.
3. Kafka support is enabled through `@EnableKafka`.
4. The explicit component scan discovers stream, data, and Kafka producer components.
5. Auto-configuration and shared configuration create the Kafka listener infrastructure.
6. `LogsEventListener` is registered if the logs-events topic property exists.
7. The listener container subscribes using the configured topic and consumer group.
8. Records are delivered to `listenLogsEvents`.

```mermaid
flowchart TD
    Start["Process starts"] --> Boot["SpringApplication.run"]
    Boot --> Context["Create Spring context"]
    Context --> Scan["Scan stream, data, and producer packages"]
    Scan --> Kafka["Enable Kafka listener infrastructure"]
    Kafka --> Property{{"Logs topic property present?"}}
    Property -->|"yes"| Register["Register LogsEventListener"]
    Property -->|"no"| Disabled["Do not register logs consumer"]
    Register --> Consume["Consume configured topic"]
    Consume --> Process["Process message and header"]
```

## Error Handling and Observability

The listener logs an informational message for every received event, including its resolved `MessageType`. If processing raises an exception, it logs an error with the event type and exception stack trace.

This behavior provides a clear boundary for operational diagnosis:

- A missing or invalid topic configuration prevents the listener bean from being created.
- A Kafka delivery or container problem occurs outside the method-level `try` block and is handled by Kafka listener infrastructure.
- A processor or event-handler failure is recorded by `LogsEventListener`.
- Event retry, offset handling, and dead-letter behavior must be verified in the configured Kafka container factory and deployment configuration.

## Library Composition

The application is a tenant service assembled from OpenFrame OSS Library artifacts. The repository consumes the OpenFrame OSS Library Maven artifacts at version `7.0.11`, including the stream-service core and supporting Kafka, data, and platform modules. The stream-service core supplies the generic stream processing model and handlers used by the listener, while this module supplies the executable application class and tenant-specific listener wiring.

The repository publishes the corresponding `openframe-stream` Maven application artifact at version `1.0.0-SNAPSHOT` according to the repository's ecosystem metadata. The deployed service is packaged as the `openframe-stream` container image through the repository's release workflow and tenant deployment manifests.

## Operational Boundaries

### In Scope

- Spring Boot process startup.
- Kafka listener activation.
- Topic and consumer-group binding.
- Header-based message type extraction.
- Delegation to the shared generic processor.
- Listener-level receipt and failure logging.

### Out of Scope

- Defining event schemas and all event-specific message types.
- Implementing Kafka serialization and deserialization infrastructure.
- Persisting event results.
- Managing Kafka topics, brokers, or consumer offsets.
- Providing APIs for clients or administrators.
- Defining deployment-specific topic names and credentials.

## Maintenance Guidance

When changing this module, preserve the following contracts:

- Keep the application component scan broad enough to discover the shared stream and Kafka infrastructure.
- Treat the listener property path as a configuration API used by deployment manifests.
- Keep the `message-type` header aligned with the shared `KafkaHeader` definition.
- Pass both the complete `CommonDebeziumMessage` and its resolved `MessageType` to the processor.
- Preserve the listener group ID unless an intentional consumer-group migration is planned.
- Retain structured logging of the message type for operational troubleshooting.

Changes to shared processor behavior, deserializers, stream handlers, or Kafka container semantics should be made in their owning OpenFrame OSS Library modules and then consumed here at a reviewed dependency version.

## Source Components

The module's source components are:

- `openframe-oss-tenant.openframe.services.openframe-stream.src.main.java.com.openframe.stream.StreamApplication::StreamApplication`
- `openframe-oss-tenant.openframe.services.openframe-stream.src.main.java.com.openframe.stream.listener.LogsEventListener::LogsEventListener`

No sub-module documentation is generated because the current module contains two application-level components that form a single startup-and-consumption boundary rather than independent child modules.
