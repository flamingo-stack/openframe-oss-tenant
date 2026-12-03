# Services Nats Message Publisher

## Overview

The Services Nats Message Publisher module provides the OpenFrame client with a small, asynchronous publishing boundary for NATS and NATS JetStream. It obtains a live NATS client from the [NATS connection manager](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_connection_manager.rs), serializes structured values when requested, publishes raw byte payloads when callers already own the wire format, and exposes server payload limits.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client in this repository through the `openframe_agent_lib` artifact. The published library version recorded for this repository is `0.0.5`.

Source implementation: [nats_message_publisher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/nats_message_publisher.rs).

## Responsibilities

The module has four focused responsibilities:

- Construct a publisher around a shared `NatsConnectionManager`.
- Serialize `serde::Serialize` values to JSON and publish them through core NATS.
- Publish caller-provided bytes through core NATS or JetStream.
- Report the connected server's maximum payload size to higher-level services.

It does not establish the connection itself, authenticate, select subjects, retry failed operations, or define message schemas. Those concerns belong to the connection manager and the callers that provide subjects and payloads.

## Architecture Overview

`NatsMessagePublisher` is a thin adapter over the connection manager. Each operation first requests the currently available client. Core NATS operations then flush the client before returning successfully, while the JetStream operation waits for the server acknowledgement returned by the JetStream publish future.

```mermaid
flowchart LR
    Caller["OpenFrame Client Service"] --> Publisher["NatsMessagePublisher"]
    Publisher --> Manager["NatsConnectionManager"]
    Manager --> Client["Connected NATS Client"]
    Client --> Core["Core NATS"]
    Client --> JetStream["NATS JetStream"]
    Manager --> Config["Client Configuration And Authentication"]
```

The manager supplies an `Arc`-backed client when a connection has been initialized. If no client is available, the publisher returns the manager's error rather than attempting to connect implicitly.

## Component Structure

### NatsMessagePublisher

`NatsMessagePublisher` is a clonable service object containing one `NatsConnectionManager`. Its constructor accepts the manager by value and stores it for subsequent asynchronous operations.

The type also implements the result-store `ResultPublisher` interface. That implementation forwards raw publishing, acknowledged publishing, and payload-limit queries to the corresponding inherent methods, allowing result-store code to remain independent of the concrete NATS publisher type.

### NatsConnectionManager Dependency

The publisher depends on the manager's `get_client` operation. The manager returns the current shared NATS client when available and reports an error when `connect` has not initialized one. Connection setup, reconnect notifications, TLS configuration, authentication, machine identity, and deactivation state therefore remain outside this module.

### Serialization And Transport Dependencies

The structured publishing method uses `serde_json` to encode any `serde::Serialize` value. The transport client receives either the resulting UTF-8 JSON bytes or a caller-supplied byte vector. `anyhow::Context` adds operation-specific context to serialization, publish, flush, and acknowledgement failures.

## Public API

| Component | Purpose | Transport behavior |
| --- | --- | --- |
| `new(nats_connection_manager)` | Creates a publisher backed by the supplied manager. | Does not connect. |
| `publish(subject, payload)` | Serializes a value as JSON and publishes it. | Core NATS publish followed by client flush. |
| `publish_raw(subject, bytes)` | Publishes an existing byte payload without serialization. | Core NATS publish followed by client flush. |
| `publish_acked(subject, bytes)` | Publishes bytes through JetStream and waits for acknowledgement. | JetStream publish followed by acknowledgement future. |
| `max_payload()` | Reads the connected server's maximum message payload. | Returns `None` if a client cannot be obtained. |

All publishing methods are asynchronous and return `anyhow::Result<()>`. The subject is supplied by the caller as a string slice; this module does not validate or transform subject names.

## Message Publication Flows

### Structured Core NATS Publication

`publish` accepts a generic serializable value. It first calls `serde_json::to_string`. If serialization succeeds, it obtains the current NATS client, publishes the JSON bytes to the supplied subject, flushes the client, and returns success.

```mermaid
sequenceDiagram
    participant S as Caller Service
    participant P as NatsMessagePublisher
    participant M as NatsConnectionManager
    participant N as NATS Client

    S->>P: publish(subject, serializable payload)
    P->>P: Serialize payload as JSON
    P->>M: get_client()
    M-->>P: Connected client or error
    P->>N: publish(subject, JSON bytes)
    P->>N: flush()
    N-->>P: Publish and flush result
    P-->>S: Result
```

The explicit flush makes the core NATS path wait until the client has flushed its pending protocol data. A successful return means serialization, client acquisition, publish, and flush all completed without an error.

### Raw Core NATS Publication

`publish_raw` follows the same transport sequence without JSON serialization. It copies the supplied slice into an owned byte vector before passing it to the NATS client. This path is appropriate for payloads that have already been encoded by a caller or by a result-store component.

```mermaid
flowchart TD
    Start["Raw Bytes And Subject"] --> Acquire["Acquire Connected Client"]
    Acquire --> Publish["Publish Byte Vector To Core NATS"]
    Publish --> Flush["Flush Client"]
    Flush --> Success["Return Success"]
    Acquire --> Error["Return Acquisition Error"]
    Publish --> Error
    Flush --> Error
```

### Acknowledged JetStream Publication

`publish_acked` creates a JetStream context from a clone of the connected client. It submits the raw bytes to JetStream, then awaits the acknowledgement future returned by the publish call. The method returns only after the acknowledgement is received or an error occurs.

```mermaid
sequenceDiagram
    participant S as Caller Service
    participant P as NatsMessagePublisher
    participant M as NatsConnectionManager
    participant J as NATS JetStream

    S->>P: publish_acked(subject, bytes)
    P->>M: get_client()
    M-->>P: Connected client or error
    P->>J: Create JetStream context
    P->>J: Publish subject and bytes
    J-->>P: Publish acknowledgement future
    P->>J: Await acknowledgement
    J-->>P: Acknowledgement or error
    P-->>S: Result
```

Unlike the core NATS methods, this path does not call `flush` directly. Its completion condition is the JetStream acknowledgement rather than a separate core-client flush.

## Error Handling

Errors are returned to callers and are not swallowed by the publisher, except that `max_payload` deliberately converts client-acquisition failure into `None` because its result is advisory.

The main error contexts are:

- `Failed to serialize payload`: JSON encoding failed in `publish`.
- `NATS client is not initialized. Call connect() first.`: the connection manager has no current client.
- `Failed to publish message to NATS`: the core NATS publish operation failed.
- `Failed to flush NATS publish`: the core NATS flush operation failed.
- `Failed to publish to JetStream`: the JetStream publish submission failed.
- `Failed to receive JetStream ack`: the acknowledgement future failed.

Because the publisher has no retry loop, callers that need retry, persistence, or backoff must provide those policies at a higher layer. The connection manager remains responsible for connection lifecycle and replacement.

## Payload Limits

`max_payload` asks the current NATS server for `server_info().max_payload`. It returns the server-advertised byte limit when a client is available and `None` when the manager cannot provide one. The method does not calculate a limit, reserve capacity, split messages, or reject oversized payloads before publication.

A caller that uses this value for preflight checks should treat `None` as unknown rather than as zero. It should also account for any serialization overhead introduced when using `publish`, since the limit applies to the transmitted encoded payload.

## Integration With Result Delivery

The `ResultPublisher` implementation makes this module the transport adapter for result-store delivery. Result-store code can call the interface's raw and acknowledged publication methods without depending on the concrete NATS type. This supports two delivery modes:

- Core NATS delivery through `publish_raw`, with completion established after publish and flush.
- JetStream delivery through `publish_acked`, with completion established after the server acknowledgement.

The publisher itself does not journal, deduplicate, settle, or recover result records. Those lifecycle decisions belong to the result-store services that call the interface.

```mermaid
flowchart LR
    ResultStore["Result Store"] --> Interface["ResultPublisher Interface"]
    Interface --> Publisher["NatsMessagePublisher"]
    Publisher --> Core["Core NATS Publish And Flush"]
    Publisher --> Durable["JetStream Publish And Ack"]
```

## Operational Considerations

### Connection Readiness

Constructing `NatsMessagePublisher` is safe before a connection is available, but publishing is not. The connection manager must be connected before a publish call can acquire a client. A caller should surface or schedule the returned error according to its delivery requirements.

### Delivery Semantics

Core NATS publication and JetStream publication have different completion signals. Core publication uses a client flush, whereas acknowledged publication waits for JetStream's acknowledgement. The choice should match the durability and delivery guarantees required by the caller.

### Subject Ownership

Subjects are passed through unchanged. Subject naming, tenancy scoping, authorization expectations, and subscriber compatibility are therefore caller responsibilities. This module should not be treated as a subject registry or schema catalog.

### Payload Ownership

Both raw methods copy the input slice into an owned buffer before handing it to the NATS client. Callers may therefore retain or reuse their input slice after the asynchronous call has made its copy, subject to the normal future-lifetime requirements of the method invocation.

## Testing And Diagnostics Guidance

When testing a caller that uses this module, cover the following boundaries:

1. A connected manager permits structured publication and flush completion.
2. A serialization failure returns the serialization context and does not attempt transport publication.
3. An unavailable manager causes publishing methods to return an acquisition error.
4. A core NATS publish or flush failure is distinguishable from serialization failure.
5. An acknowledged publication reports both submission failures and acknowledgement failures.
6. `max_payload` returns a value for a connected client and `None` when no client is available.
7. Result-store calls reach the same behavior through the `ResultPublisher` interface.

For production diagnostics, use the returned error context to identify whether failure occurred during encoding, client acquisition, core publication, flushing, JetStream submission, or acknowledgement. The module does not emit its own logs or metrics.

## Summary

Services Nats Message Publisher is the OpenFrame client's transport-focused NATS adapter. It centralizes JSON serialization, raw message publication, JetStream acknowledgement handling, and server payload discovery while delegating connection lifecycle to `NatsConnectionManager` and delivery policy to higher-level services. Its small API preserves a clear separation between message production, connection management, and result delivery semantics.
