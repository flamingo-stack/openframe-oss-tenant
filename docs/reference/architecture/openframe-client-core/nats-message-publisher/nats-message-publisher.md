# Nats Message Publisher

The Nats Message Publisher module provides the OpenFrame client with a small asynchronous publishing boundary for NATS and NATS JetStream. It converts serializable Rust values to JSON when requested, publishes raw byte payloads when the caller already owns the wire format, and exposes a JetStream-backed path for callers that require an acknowledgement.

The module is implemented in the upstream OpenFrame OSS Library and is consumed by this repository through the `openframe_agent_lib` client artifact. Its source is available at [nats_message_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_message_publisher.rs).

## Purpose And Scope

Nats Message Publisher centralizes outbound message publication for the OpenFrame client. It is responsible for:

- Obtaining the current NATS client from `NatsConnectionManager`.
- Serializing typed payloads with `serde_json` for ordinary NATS publication.
- Publishing caller-provided bytes without transforming them.
- Flushing ordinary NATS publications before reporting success.
- Publishing through JetStream and waiting for the server acknowledgement when the acknowledged path is requested.
- Reporting the NATS server's advertised maximum payload size.
- Implementing the `ResultPublisher` abstraction used by the result-store subsystem.

It does not own connection establishment, authentication, reconnect policy, payload persistence, retry scheduling, or subject naming. Those concerns remain with the connection manager, authentication services, result store, and individual message-producing services.

## Architectural Context

Nats Message Publisher is an adapter between application services and the connection lifecycle managed by `NatsConnectionManager`. The OpenFrame client obtains the library implementation from the upstream `openframe_agent_lib` artifact at version `0.0.5`, while this tenant repository supplies the surrounding runtime configuration and NATS deployment.

```mermaid
flowchart LR
    Producers["Client Services"] --> Publisher["Nats Message Publisher"]
    ResultStore["Result Store"] -->|"ResultPublisher"| Publisher
    Publisher --> Manager["Nats Connection Manager"]
    Manager --> Nats["NATS Server"]
    Publisher --> JetStream["NATS JetStream"]
```

The publisher stores a cloneable `NatsConnectionManager`. Each operation asks that manager for a client rather than retaining an independently managed connection. This allows publication to follow the manager's current connection after reconnect or client replacement.

## Core Components

### NatsMessagePublisher

`NatsMessagePublisher` is a cloneable service object containing one `NatsConnectionManager`. It is constructed with `NatsMessagePublisher::new` and exposes four asynchronous operations:

- `publish` accepts a `Serialize` value and publishes its JSON representation.
- `publish_raw` accepts a byte slice and publishes the bytes directly through core NATS.
- `publish_acked` accepts a byte slice and publishes through JetStream, waiting for an acknowledgement.
- `max_payload` reports the connected server's maximum accepted payload size when it can obtain a client.

### ResultPublisher

The type implements the upstream `crate::services::result_store::ResultPublisher` trait. The trait deliberately exposes only raw publication, acknowledged publication, and payload-capacity discovery, allowing the result store to remain independent of the concrete NATS client implementation.

The trait is `Send + Sync`, and each returned future is `Send`, which makes the publisher suitable for asynchronous service and result-outbox workflows.

## Publication Modes

### Typed JSON Publication

`publish(subject, payload)` follows this sequence:

1. Serialize `payload` with `serde_json::to_string`.
2. Obtain the current client from `NatsConnectionManager::get_client`.
3. Publish the resulting JSON string to the supplied subject.
4. Flush the NATS client.
5. Return success only after all preceding operations complete.

Serialization occurs before connection lookup. A serialization failure therefore returns immediately with the context `Failed to serialize payload` and does not attempt to contact NATS.

The subject is passed to the NATS client as an owned string. The payload is converted to the client library's message-buffer type from the serialized JSON string.

### Raw Core-NATS Publication

`publish_raw(subject, bytes)` is the non-serializing path. It copies the supplied byte slice into an owned byte vector, publishes it through the current core NATS client, and flushes the client before returning.

This path is appropriate for already encoded messages, including binary or JSON data whose encoding must not be changed by the publisher. The method does not inspect, decode, or validate the bytes.

### Acknowledged JetStream Publication

`publish_acked(subject, bytes)` creates a JetStream context from a clone of the current NATS client. It then:

1. Submits the byte payload to JetStream.
2. Waits for the publish acknowledgement future returned by JetStream.
3. Returns success only after the acknowledgement is received.

This is stronger than ordinary publication from the caller's perspective because the method waits for JetStream's acknowledgement rather than only flushing a core NATS client. The method does not define a retry policy or persist the payload locally if publication fails.

## Payload Capacity

`max_payload()` queries `client.server_info().max_payload` from the currently available NATS client. It returns:

- `Some(limit)` when a client can be obtained.
- `None` when the connection manager cannot provide a client.

The method is informational. It does not reject oversized payloads before publication, split messages, or change the configured server limit. Callers that need proactive size checks can use this value before invoking a publish operation, while still handling publication errors because connection state can change between the two calls.

## Request And Error Flow

All operations use `anyhow::Result` for contextual error propagation. Errors from the connection manager are returned when a client cannot be obtained. Publication and flush failures are wrapped with operation-specific context so callers can distinguish serialization, core NATS publication, flush, JetStream submission, and JetStream acknowledgement stages in logs or diagnostics.

```mermaid
flowchart TD
    Start["Caller invokes publish operation"] --> Mode{{"Typed or raw payload?"}}
    Mode -->|"Typed"| Serialize["Serialize with serde_json"]
    Mode -->|"Raw"| Bytes["Use supplied bytes"]
    Serialize --> Client["Get current NATS client"]
    Bytes --> Client
    Client --> Publish["Publish to subject"]
    Publish --> Flush["Flush core NATS client"]
    Flush --> Success["Return success"]
    Serialize -->|"Serialization error"| Failure["Return contextual error"]
    Client -->|"Connection error"| Failure
    Publish -->|"Publish error"| Failure
    Flush -->|"Flush error"| Failure
```

The acknowledged path uses a separate completion flow:

```mermaid
sequenceDiagram
    participant Caller
    participant Publisher
    participant Manager
    participant JetStream
    Caller->>Publisher: publish_acked(subject, bytes)
    Publisher->>Manager: get_client()
    Manager-->>Publisher: current client
    Publisher->>JetStream: publish(subject, bytes)
    JetStream-->>Publisher: publish acknowledgement future
    Publisher->>JetStream: await acknowledgement
    JetStream-->>Publisher: acknowledgement result
    Publisher-->>Caller: success or contextual error
```

## Relationship To The Result Store

The result-store subsystem depends on the `ResultPublisher` contract rather than on NATS-specific details. Nats Message Publisher supplies that contract with direct method forwarding:

- The trait's `publish_raw` calls the publisher's core-NATS `publish_raw` method.
- The trait's `publish_acked` calls the publisher's JetStream-backed `publish_acked` method.
- The trait's `max_payload` calls the publisher's server-capacity lookup.

This separation allows result-store code to manage result encoding, journaling, recovery, and delivery state without embedding connection or transport logic. Nats Message Publisher remains the transport edge.

```mermaid
flowchart LR
    Result["Result Store"] --> Encode["Encode Result"]
    Encode --> Contract["ResultPublisher Trait"]
    Contract --> Raw["publish_raw"]
    Contract --> Acked["publish_acked"]
    Contract --> Limit["max_payload"]
    Raw --> Core["Core NATS"]
    Acked --> Stream["NATS JetStream"]
    Limit --> ServerInfo["Server Information"]
```

## Connection Ownership And Concurrency

`NatsMessagePublisher` does not create or close connections. Its constructor receives an existing `NatsConnectionManager`, and its clone implementation duplicates the service handle while retaining access to the manager. Connection replacement, reconnect subscriptions, authentication, and watchdog behavior belong to the manager and its dependent client services.

Each operation independently awaits `get_client`. Consequently, a caller should treat the client used by one operation as an operation-local snapshot. A successful `max_payload` lookup does not guarantee that a later publish will use the same connection or succeed.

The implementation contains no internal queue, mutex, retry loop, or durable outbox. If a caller requires recovery after a failed publication, it must use the surrounding result-store or service-level delivery mechanisms.

## Configuration And Runtime Dependencies

The module's direct code dependency is `NatsConnectionManager`. At runtime, that manager supplies the NATS client configured for the OpenFrame client. In this tenant deployment, NATS is provisioned as the `nats` data source, and client services are configured to use the NATS service endpoint through the repository's shared application configuration.

The module also relies on:

- `async_nats` for core NATS and JetStream client operations.
- `serde` for the generic `Serialize` bound.
- `serde_json` for typed payload encoding.
- `anyhow` for contextual asynchronous error handling.
- The upstream `ResultPublisher` trait for result-store integration.

The publisher itself does not read environment variables or configuration files. Changes to server URLs, credentials, TLS, reconnect behavior, or NATS deployment should be made in the connection and application configuration layers.

## Operational Considerations

### Delivery Semantics

Core-NATS methods call `flush` before returning successfully. This confirms that the client has flushed pending protocol data according to the client library's semantics, but it does not provide the JetStream acknowledgement offered by `publish_acked`.

The acknowledged method waits for JetStream's publish acknowledgement. It should be selected when the caller's workflow requires the server-side JetStream publish acknowledgement before marking work complete.

### Size Management

Use `max_payload` as an advisory upper-bound lookup. The value comes from `server_info`, may be unavailable when disconnected, and can become stale if the server or connection changes. The publisher does not perform chunking or automatic rejection based on this value.

### Failure Diagnosis

The contextual error messages identify the main failure stages:

- `Failed to serialize payload`
- `Failed to publish message to NATS`
- `Failed to flush NATS publish`
- `Failed to publish to JetStream`
- `Failed to receive JetStream ack`

Connection acquisition errors originate from `NatsConnectionManager` and are not replaced by a publisher-specific message.

## API Summary

| Operation | Input | Transport | Completion Condition |
|---|---|---|---|
| `new` | `NatsConnectionManager` | None | Publisher handle is constructed |
| `publish` | Subject and `Serialize` value | Core NATS | JSON is published and the client is flushed |
| `publish_raw` | Subject and byte slice | Core NATS | Bytes are published and the client is flushed |
| `publish_acked` | Subject and byte slice | NATS JetStream | JetStream publish acknowledgement is received |
| `max_payload` | None | Current NATS server information | Maximum payload is returned, or `None` without a client |

## Usage Guidance

Choose the smallest operation that matches the required contract:

- Use `publish` when the payload is a Rust value and JSON serialization is the intended wire format.
- Use `publish_raw` when the payload is already encoded and core-NATS publication plus flush is sufficient.
- Use `publish_acked` when the caller must wait for a JetStream publish acknowledgement.
- Use `max_payload` before constructing large outbound messages when the caller can gracefully handle an unavailable or changing connection.

Callers should always handle `Result` failures and should not assume that a successful connection lookup guarantees successful publication. Subject conventions and message schemas are owned by the producing service and are not generated by this module.

## Source And Version Context

The implementation documented here comes from the OpenFrame OSS Library source snapshot linked above. This repository consumes the upstream client artifact `openframe_agent_lib` at version `0.0.5`; the tenant repository also declares the OpenFrame OSS Library Maven dependencies at version `7.0.11` for its service modules. The Nats Message Publisher implementation itself is the Rust client component shown in the supplied source.
