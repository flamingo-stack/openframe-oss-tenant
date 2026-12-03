# Nats Message Publisher

The Nats Message Publisher module provides the OpenFrame client with a small, asynchronous publishing boundary for NATS and NATS JetStream. It obtains the current connection from the NATS connection manager, serializes typed values when requested, publishes bytes to a subject, and exposes the server's maximum payload limit.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of the OpenFrame client in OpenFrame OSS Tenant. The documented source is [nats_message_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_message_publisher.rs).

## Purpose And Scope

Nats Message Publisher centralizes outbound message delivery so client services do not need to manage NATS client lookup, JSON encoding, flushing, or JetStream acknowledgement handling themselves.

Its responsibilities are:

- Hold a `NatsConnectionManager` used to obtain the current NATS client.
- Serialize `serde::Serialize` values to JSON for typed publishing.
- Publish raw byte payloads without changing their content.
- Flush core NATS publishes before reporting success.
- Publish through JetStream and wait for the server acknowledgement when acknowledgement is required.
- Report the connected server's `max_payload` capability.
- Adapt its raw and acknowledged publishing operations to the result-store `ResultPublisher` trait.

The module does not define subjects, message schemas, retry policy, durable storage, or connection establishment. Those concerns belong to its callers, the result store, and the connection manager.

## Architectural Position

Nats Message Publisher sits between application services that produce client events and the connection managed by `NatsConnectionManager`. It is also the transport adapter used by the result-store publisher abstraction.

```mermaid
flowchart LR
    Producers["Client Services"] --> Publisher["Nats Message Publisher"]
    ResultStore["Result Store"] --> Publisher
    Publisher --> Manager["NATS Connection Manager"]
    Manager --> Client["Current NATS Client"]
    Client --> Core["NATS Core"]
    Client --> JetStream["NATS JetStream"]
```

The module is part of the `openframe-client-core` service layer in the supplied module tree. Its implementation comes from `openframe_agent_lib`, version `0.0.5`, consumed by OpenFrame OSS Tenant. The tenant repository publishes client-related Maven artifacts, but this Rust publisher is an implementation component of the client runtime rather than a separately documented tenant service.

## Components

### Nats Message Publisher

`NatsMessagePublisher` is a cloneable wrapper containing one `NatsConnectionManager`. Cloning the publisher clones the manager handle, allowing multiple asynchronous client services to share the same connection-management facility without duplicating publishing logic.

The constructor is:

```rust
pub fn new(nats_connection_manager: NatsConnectionManager) -> Self
```

Construction does not connect to NATS or validate a subject. Connection acquisition is deferred until a publishing or capability query method is called.

### NATS Connection Manager

The publisher delegates client acquisition to `NatsConnectionManager::get_client`. The supplied manager definition stores a watch-based current-client handle and connection-related state, including the NATS server URL, reconnect notifications, authentication services, TLS configuration, machine identity, and deactivation state.

This means the publisher is intentionally connection-manager aware but connection-lifecycle agnostic. It uses the manager's current client and does not itself implement reconnect loops or authentication.

### Result Publisher Adapter

`NatsMessagePublisher` implements the result-store `ResultPublisher` trait. The trait requires asynchronous raw publishing, acknowledged publishing, and maximum-payload discovery:

```rust
pub trait ResultPublisher: Send + Sync {
    fn publish_raw(&self, subject: &str, bytes: &[u8]) -> impl Future<Output = Result<()>> + Send;
    fn publish_acked(&self, subject: &str, bytes: &[u8]) -> impl Future<Output = Result<()>> + Send;
    fn max_payload(&self) -> impl Future<Output = Option<usize>> + Send;
}
```

The trait implementation forwards each operation to the corresponding inherent method. This keeps result-store code independent of the concrete NATS client type while preserving the same transport semantics.

## Publishing Modes

### Typed JSON Publishing

`publish` accepts any value implementing `serde::Serialize`:

```rust
pub async fn publish<T: Serialize>(&self, subject: &str, payload: T) -> Result<()>
```

The method first converts the value to a JSON string with `serde_json::to_string`. If serialization fails, it returns an error with the context `Failed to serialize payload`. No NATS client is requested when serialization fails.

After serialization, the method obtains the current client, publishes the UTF-8 JSON bytes to the supplied subject, flushes the client, and returns success only after the flush succeeds.

### Raw Core NATS Publishing

`publish_raw` accepts an already encoded byte slice:

```rust
pub async fn publish_raw(&self, subject: &str, bytes: &[u8]) -> Result<()>
```

The bytes are copied into an owned NATS payload. The method then publishes to the subject and flushes the client. It does not interpret, serialize, validate, or transform the payload.

This mode is used by the `ResultPublisher` adapter and is appropriate when the caller already controls the wire representation.

### Acknowledged JetStream Publishing

`publish_acked` publishes raw bytes through JetStream:

```rust
pub async fn publish_acked(&self, subject: &str, bytes: &[u8]) -> Result<()>
```

The method creates a JetStream context from a clone of the current core client, submits the message, and then awaits the returned publish acknowledgement. It reports failure if either the publish request or the acknowledgement future fails.

Unlike core publishing, this method does not call the explicit core-client `flush` method. Its completion condition is the JetStream acknowledgement.

### Maximum Payload Discovery

`max_payload` returns the connected server's advertised maximum payload size:

```rust
pub async fn max_payload(&self) -> Option<usize>
```

If a client can be obtained, the method returns `client.server_info().max_payload`. If client acquisition fails, it returns `None` rather than propagating the connection error.

This capability is useful to callers that need to decide whether a result can be sent as one message or must be handled by a higher-level strategy. The publisher itself does not split or queue oversized messages.

## Message Flow

The following flow describes typed JSON publishing. Raw publishing follows the same transport path after the caller has supplied bytes.

```mermaid
sequenceDiagram
    participant Service as Client Service
    participant Publisher as Nats Message Publisher
    participant Manager as NATS Connection Manager
    participant Nats as NATS Server
    Service->>Publisher: publish(subject, payload)
    Publisher->>Publisher: Serialize payload as JSON
    Publisher->>Manager: Get current client
    Manager-->>Publisher: Return client or error
    Publisher->>Nats: Publish JSON payload
    Nats-->>Publisher: Accept publish
    Publisher->>Nats: Flush pending publish
    Nats-->>Publisher: Confirm flush
    Publisher-->>Service: Return success or error
```

For acknowledged delivery, the transport path changes at the server boundary:

```mermaid
flowchart TD
    Start["Raw Bytes And Subject"] --> Client["Get Current NATS Client"]
    Client --> Context["Create JetStream Context"]
    Context --> Publish["Submit JetStream Publish"]
    Publish --> Ack["Await Publish Acknowledgement"]
    Ack --> Success["Return Success"]
    Client --> Failure["Return Connection Error"]
    Publish --> PublishFailure["Return JetStream Publish Error"]
    Ack --> AckFailure["Return Acknowledgement Error"]
```

## Error Handling

The implementation uses `anyhow::Result` and adds operation-specific context at transport boundaries.

| Failure point | Reported context or behavior |
|---|---|
| Typed payload cannot be serialized | `Failed to serialize payload` |
| Current NATS client cannot be obtained | The connection-manager error is propagated |
| Core NATS publish fails | `Failed to publish message to NATS` |
| Core NATS flush fails | `Failed to flush NATS publish` |
| JetStream publish submission fails | `Failed to publish to JetStream` |
| JetStream acknowledgement fails | `Failed to receive JetStream ack` |
| Maximum-payload lookup cannot obtain a client | Returns `None` |

The publisher does not retry failed operations, buffer messages, persist failed payloads, or decide whether an error is retryable. Callers such as the result store or higher-level run managers must provide those policies where required.

## Data And Ownership Behavior

- `subject` is borrowed from the caller and converted into an owned `String` for each NATS operation.
- Typed payloads are converted to a JSON string before transport.
- Raw byte slices are copied with `to_vec`, so the NATS operation owns its payload independently of the caller's buffer.
- The publisher is `Clone` because its only field, the connection manager, is cloneable.
- The result-store trait requires `Send + Sync`; the publisher's asynchronous adapter methods return sendable futures.

## Operational Considerations

### Subject Selection

The publisher accepts any subject string and does not enforce naming conventions. Subject ownership remains with the producing service and the message contract associated with that subject.

### Delivery Guarantees

A successful core publish means the publish operation completed and the client flush completed. It does not provide a JetStream persistence acknowledgement. A successful acknowledged publish means the JetStream publish acknowledgement was received.

These are different guarantees and should be selected according to the message's durability and delivery requirements.

### Payload Limits

NATS servers advertise a maximum payload through `server_info().max_payload`. The publisher exposes this value but does not enforce it before calling `publish`, nor does it fragment messages. Callers should check the optional limit when payload size is significant.

### Connection Availability

All operations that send messages depend on `get_client`. If the connection manager has no usable client, publishing fails. Capability discovery is deliberately softer and returns `None`, allowing callers to treat unavailable connection metadata separately from a publish failure.

## Integration With The Result Store

The result store can depend on the `ResultPublisher` contract rather than on NATS APIs directly. Its raw path maps to core NATS publishing, its acknowledged path maps to JetStream publishing, and its payload-limit query maps to NATS server metadata.

```mermaid
flowchart LR
    Result["Result Store Result"] --> Encode["Encode Result Bytes"]
    Encode --> Raw["ResultPublisher.publish_raw"]
    Encode --> Acked["ResultPublisher.publish_acked"]
    Limit["Result Store Payload Check"] --> Max["ResultPublisher.max_payload"]
    Raw --> Core["NATS Core Publish And Flush"]
    Acked --> Stream["JetStream Publish And Ack"]
    Max --> Server["NATS Server Max Payload"]
```

This separation allows result-store persistence and recovery logic to remain independent from connection lookup and NATS client details. The publisher is the concrete transport implementation at the edge of that abstraction.

## Process Summary

```mermaid
flowchart TD
    Input["Caller Provides Subject And Payload"] --> Mode{{"Typed Or Raw?"}}
    Mode -->|"Typed"| Serialize["Serialize As JSON"]
    Mode -->|"Raw"| Bytes["Use Supplied Bytes"]
    Serialize --> GetClient["Get Current Client"]
    Bytes --> GetClient
    GetClient --> CoreMode{{"Acknowledgement Required?"}}
    CoreMode -->|"No"| CorePublish["Publish Through NATS Core"]
    CorePublish --> Flush["Flush Client"]
    Flush --> Done["Return Result"]
    CoreMode -->|"Yes"| JetStream["Publish Through JetStream"]
    JetStream --> WaitAck["Wait For JetStream Ack"]
    WaitAck --> Done
```

## Source And Version Context

The implementation documented here is located in the OpenFrame OSS Library source file linked above. OpenFrame OSS Tenant consumes the library's `openframe_agent_lib` Cargo artifact at version `v0.0.5`, according to the repository ecosystem metadata. The source link is pinned to the library commit represented by the provided component header, so it should be used when comparing this documentation with the implementation.
