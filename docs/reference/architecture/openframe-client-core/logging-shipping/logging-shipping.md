# Logging Shipping

The **Logging Shipping** module batches client log messages and sends them asynchronously to a configured HTTP endpoint. It provides a small producer-facing API through `LogShipper::send`, while a background Tokio task collects messages and transmits them either when the batch reaches 100 entries or when 30 seconds elapse with pending entries.

The implementation is part of the OpenFrame client library consumed by this repository. The source of truth is [`clients/openframe-client/src/logging/shipping.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/shipping.rs) in the OpenFrame OSS Library.

## Purpose and Scope

Logging Shipping is responsible for the transport boundary between locally produced client logs and a remote HTTP log-ingestion endpoint. Its responsibilities are deliberately narrow:

- Accept individual log strings from client code.
- Buffer messages in memory behind a bounded asynchronous channel.
- Group messages into batches.
- Trigger delivery by batch size or elapsed timeout.
- Serialize a batch as JSON and submit it with an HTTP `POST` request.
- Report failed deliveries through the tracing error channel.

It does not parse log lines, rotate source files, persist unsent batches, retry failed requests, or expose delivery acknowledgements. Those concerns belong to adjacent logging layers or remain outside the behavior shown by this module.

## Architectural Position

Logging Shipping is a downstream component in the client logging pipeline. Log producers call the public `send` method, while the module owns buffering, batch construction, and HTTP submission.

```mermaid
flowchart LR
    Producer["Client Log Producer"] -->|"send(log)"| Sender["Bounded Tokio Channel"]
    Sender --> Worker["Background Shipping Task"]
    Worker --> Batch["LogBatch"]
    Batch --> Http["HTTP POST Endpoint"]
    Worker --> Errors["Tracing Error Output"]
```

The module is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library and runs inside the OpenFrame client process. The repository's module tree places it beside the client logging parser, source, rotation, metrics, core initialization, and NATS streaming components. The provided implementation specifically uses HTTP transport; it does not call the NATS streaming types shown in the neighboring logging module.

## Core Components

### LogBatch

`LogBatch` is the serialized transport payload. It contains:

| Field | Type | Meaning |
| --- | --- | --- |
| `logs` | `Vec<String>` | Log messages collected for one delivery attempt. |
| `agent_id` | `String` | Identifier of the client agent associated with the logs. |
| `timestamp` | `chrono::DateTime<chrono::Utc>` | UTC time at which the outgoing batch is created. |

The type derives `Debug`, `Clone`, and `Serialize`. Serialization is therefore performed by `reqwest` through its JSON request support.

### LogShipper

`LogShipper` is the producer-facing handle. It stores:

- An `mpsc::Sender<String>` used to enqueue log messages.
- The configured endpoint string.
- The configured agent identifier.

The endpoint and agent identifier are retained on the handle even though the current background task uses cloned values. The source marks these fields as retained for future shipping use.

### `new`

`LogShipper::new(endpoint, agent_id)` creates a bounded Tokio multi-producer, single-consumer channel with capacity 1,000. It then:

1. Clones the endpoint and agent identifier for the worker task.
2. Stores the sender and original configuration in a new `LogShipper`.
3. Spawns the asynchronous shipping task with `tokio::spawn`.
4. Returns the handle immediately without waiting for network activity.

The constructor does not perform an HTTP request and does not validate the endpoint before returning.

### `send`

`LogShipper::send(log)` asynchronously sends one string to the channel. It returns `Ok(())` when the message is accepted by the channel and propagates the channel error if the receiver is unavailable.

Because the channel is bounded, `send` can await when the worker is not keeping up with producers. This provides backpressure rather than allowing an unbounded in-memory queue.

### `ship_logs`

`ship_logs` is the private background loop. It owns the receiving side of the channel, a reusable batch vector, and one `reqwest::Client` instance. The loop waits for either:

- A new log message, which is appended to the current batch.
- A 30-second timer event, which flushes any non-empty batch.

When a batch reaches 100 messages, the worker sends a copy of the batch immediately and then clears the original vector. When the timer fires, the same behavior occurs for any pending messages.

### `send_batch`

`send_batch` creates a `LogBatch` with the supplied logs, agent identifier, and the current UTC timestamp. It then:

1. Sends an HTTP `POST` request to the configured endpoint.
2. Encodes the batch as a JSON request body.
3. Awaits the response.
4. Calls `error_for_status` so HTTP error statuses become errors.

A successful response produces `Ok(())`. Request failures, response failures, and non-success HTTP statuses are returned as errors to the caller in the background worker.

## Batching and Delivery Behavior

The module uses two fixed delivery thresholds:

| Threshold | Value | Effect |
| --- | --- | --- |
| Batch size | 100 log strings | Sends immediately when the current batch reaches this size. |
| Batch timeout | 30 seconds | Sends the current non-empty batch when the timer fires. |
| Channel capacity | 1,000 log strings | Applies producer backpressure when the worker cannot accept more messages. |

The timer is selected alongside channel reception. Each loop iteration constructs a 30-second sleep, so receiving a message starts the next wait cycle. A sparse stream is consequently flushed by the timeout, while a busy stream can flush at the size threshold first.

```mermaid
flowchart TD
    Start["Receive LogShipper"] --> Enqueue["Enqueue One Log"]
    Enqueue --> Wait["Wait for Log or 30-Second Timer"]
    Wait -->|"Log received"| Add["Append Log to Batch"]
    Add --> Full{"Batch Has 100 Logs?"}
    Full -->|"No"| Wait
    Full -->|"Yes"| SendFull["POST Full Batch"]
    SendFull --> ClearFull["Clear Batch"]
    ClearFull --> Wait
    Wait -->|"Timer fires"| Pending{"Batch Is Non-Empty?"}
    Pending -->|"No"| Wait
    Pending -->|"Yes"| SendTimed["POST Timed Batch"]
    SendTimed --> ClearTimed["Clear Batch"]
    ClearTimed --> Wait
```

## Data Flow

A single log message follows this path:

1. A producer calls `send` with a `String`.
2. The sender awaits capacity in the bounded channel.
3. The worker receives the string and appends it to its local vector.
4. The worker decides whether the size threshold or timer requires a flush.
5. `send_batch` wraps the vector in `LogBatch`.
6. `reqwest::Client` serializes the payload and posts it to the configured endpoint.
7. The response is checked for an HTTP error status.
8. The worker clears its in-memory batch regardless of whether delivery succeeded.

```mermaid
sequenceDiagram
    participant Producer as Client Log Producer
    participant Shipper as LogShipper
    participant Worker as Background Worker
    participant Endpoint as HTTP Endpoint
    Producer->>Shipper: send(log)
    Shipper->>Worker: enqueue String
    Worker->>Worker: append to batch
    alt Batch reaches 100 logs
        Worker->>Endpoint: POST JSON LogBatch
    else 30-second timer fires with pending logs
        Worker->>Endpoint: POST JSON LogBatch
    end
    Endpoint-->>Worker: HTTP response
    Worker->>Worker: clear batch
```

## Error and Reliability Semantics

The module has different error behavior at its producer and transport boundaries:

- **Enqueue errors:** `send` returns an error if the channel cannot accept the message, such as when the receiver has been dropped.
- **Backpressure:** A full channel causes `send` to wait rather than silently discard the message.
- **HTTP errors:** Transport failures and non-success status codes are logged with `tracing::error!` by the background task.
- **Failed batch handling:** After a failed `send_batch` call, the worker logs the error and clears the batch. The provided implementation does not retry the batch or persist it for later recovery.
- **Worker lifetime:** The worker is detached through `tokio::spawn`; `new` does not return a join handle or expose worker state.
- **Shutdown:** No explicit shutdown signal or flush-on-drop path is defined in the provided code. The loop continues while its task remains alive.

These semantics mean the channel protects producers from an unbounded queue, but it is not a durable delivery mechanism. Applications requiring guaranteed delivery need an additional persistence or retry layer.

## Configuration and Runtime Inputs

The constructor accepts two runtime values:

| Input | Used by | Requirement |
| --- | --- | --- |
| `endpoint` | HTTP request destination | Must be accepted by `reqwest` as a valid request URL when a batch is sent. |
| `agent_id` | `LogBatch.agent_id` | Identifies the originating client in each payload. |

No environment variable, configuration key, authentication header, custom timeout, or TLS policy is established in this file. Those concerns, if required by the deployment, must be supplied by the surrounding client configuration or a future implementation change.

## Operational Considerations

### Throughput

The worker reuses one `reqwest::Client`, which allows the HTTP client to manage connection reuse across batch deliveries. Sending at 100 messages reduces request frequency compared with sending each log independently.

### Memory

The channel can hold up to 1,000 individual strings, and the worker holds the current batch separately. A batch is cloned before transmission so the worker can retain its vector until the send operation completes and then clear it. Large log messages can therefore increase transient memory usage.

### Visibility

Delivery failures are emitted through the `tracing` framework with the message `Failed to ship log batch`. The module does not expose delivery counters, latency metrics, response bodies, or a success callback.

### Payload timestamp

The timestamp is assigned when `send_batch` constructs the outgoing payload, not when individual messages enter the channel. It represents batch creation time rather than the original event time of each log.

## Integration Boundaries

Logging Shipping is most naturally integrated with the surrounding client logging stack as follows:

- A logging initialization layer can construct the shipper with an endpoint and agent identifier.
- A log parser or file-log source can provide individual log strings.
- A rotation or source-management layer can remain responsible for local file offsets and log lifecycle.
- A metrics layer can observe shipping externally, but the current implementation does not record metrics itself.
- NATS streaming is a separate logging transport in the client module tree and should not be assumed to be part of this HTTP shipper.

Only the HTTP shipping behavior shown in the source file is documented here; endpoint routes, authentication contracts, and server-side ingestion behavior are not defined by this module.

## Design Constraints and Extension Points

The current structure leaves several deliberate extension points:

- Add retry or exponential backoff around `send_batch`.
- Preserve failed batches in a durable outbox before acknowledging them to producers.
- Add cancellation and graceful shutdown so pending logs can be flushed.
- Expose delivery status or metrics for observability.
- Configure batch size, timeout, channel capacity, and HTTP client policy instead of using constants.
- Add request authentication or headers when the receiving endpoint requires them.

Any such change should preserve the separation between producer-facing enqueueing and background transport, because that separation is the module's main concurrency boundary.

## Summary

Logging Shipping is a lightweight asynchronous HTTP batcher for OpenFrame client logs. `LogShipper` accepts individual messages through a bounded channel, a background task groups them into `LogBatch` payloads, and `reqwest` posts those payloads when they contain 100 messages or when pending messages reach the 30-second timeout. The implementation provides backpressure and tracing-based failure visibility, but it currently offers no retries, persistence, explicit shutdown, or delivery acknowledgement.
