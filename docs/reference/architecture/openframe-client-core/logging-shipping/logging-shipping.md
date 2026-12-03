# Logging Shipping

Logging Shipping is the asynchronous batching component used by the OpenFrame client to forward client log messages to a configured HTTP endpoint. It accepts individual log strings through a bounded Tokio channel, groups them into batches, and posts serialized JSON in the background so callers do not perform network I/O directly.

The implementation is provided by the `openframe_agent_lib` client artifact in the OpenFrame OSS Library. This repository runs that client code as part of the OpenFrame client service. The implementation source is [shipping.rs in the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/shipping.rs).

## Purpose And Scope

Logging Shipping has four responsibilities:

- Accept log messages from application code through `LogShipper::send`.
- Buffer messages in a bounded in-process queue.
- Flush a batch when it reaches 100 messages or when the 30-second batching timer fires.
- Serialize the batch and submit it with an HTTP `POST` request.

The module does not parse log lines, rotate local files, maintain metrics, or establish a NATS stream. Those concerns belong to neighboring logging components in the client library, such as log parsing, log rotation, metrics, and NATS streaming. Logging Shipping receives already-formed strings and focuses only on HTTP delivery.

## Position In The Client

Logging Shipping is part of the `openframe-client-core` logging subsystem. Its direct runtime boundary is an HTTP endpoint supplied when the shipper is constructed. The component is intentionally decoupled from the producer: producers enqueue strings, while a Tokio task owns batching and network submission.

```mermaid
flowchart LR
    Producer["Client Logging Producer"] -->|"send(log)"| Queue["Bounded Tokio Channel"]
    Queue --> Worker["Background Shipping Task"]
    Worker --> Batch["LogBatch"]
    Batch -->|"HTTP POST JSON"| Endpoint["Configured Log Endpoint"]
    Worker -->|"tracing error on failure"| Diagnostics["Client Diagnostics"]
```

The module is downstream of log-producing code and upstream of the configured HTTP log-ingestion service. The supplied implementation does not show the endpoint's server-side handler, authentication scheme, or response body contract; those details must be configured consistently by the surrounding client and service deployment.

## Public Data Model

### `LogBatch`

`LogBatch` is the serialized request body. It contains three public fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `logs` | `Vec<String>` | The log messages collected for one shipment. |
| `agent_id` | `String` | The identity of the client agent that produced the batch. |
| `timestamp` | `chrono::DateTime<chrono::Utc>` | The UTC time at which the batch request is created. |

`LogBatch` derives `Debug`, `Clone`, and `Serialize`. Serialization is therefore performed by `reqwest` and `serde` as JSON with the same field names shown above.

A representative request body has this shape:

```json
{
  "logs": [
    "first log message",
    "second log message"
  ],
  "agent_id": "agent-123",
  "timestamp": "2026-01-01T12:00:00Z"
}
```

The timestamp describes batch creation, not the original emission time of each log string. Individual log timestamps, if required, must already be present in the strings supplied to `send`.

## `LogShipper` Structure

`LogShipper` stores:

- A `tokio::sync::mpsc::Sender<String>` used by callers to enqueue logs.
- The configured endpoint string.
- The configured agent identifier.

The channel has a capacity of 1,000 strings. The endpoint and agent identifier are retained by the returned object, while cloned values are moved into the background task. This allows the task to continue operating independently of the caller's ownership of the constructor arguments.

The internal receiver, batching buffer, HTTP client, and shipping loop are owned by the spawned task and are not exposed to callers.

## Construction And Lifecycle

`LogShipper::new(endpoint, agent_id)` performs the following operations:

1. Creates a bounded channel with capacity 1,000.
2. Clones the endpoint and agent identifier for the worker task.
3. Constructs the public `LogShipper` value.
4. Spawns a Tokio task running the private shipping loop.
5. Returns immediately with a handle that can enqueue messages.

Construction itself does not make an HTTP request. Network activity begins only after messages are accepted and the worker flushes a batch.

```mermaid
sequenceDiagram
    participant Caller
    participant Shipper as LogShipper
    participant Worker as Background Task
    participant Http as HTTP Endpoint
    Caller->>Shipper: new(endpoint, agent_id)
    Shipper->>Worker: spawn receiver and configuration
    Shipper-->>Caller: return LogShipper
    Caller->>Shipper: send(log)
    Shipper->>Worker: enqueue log
    Worker->>Http: POST LogBatch when flush condition is met
```

There is no explicit shutdown method in the provided API. The worker is spawned with `tokio::spawn`, and its lifetime is governed by the Tokio runtime and its receive loop.

## Message Ingestion

`LogShipper::send(log)` asynchronously sends one `String` to the bounded channel. It returns `Ok(())` when the message is accepted by the channel and returns an error if the channel send operation fails.

Because the channel is bounded, a producer can await when the queue is full. This provides backpressure rather than allowing unbounded memory growth. The method does not wait for the log to reach the HTTP endpoint. Successful `send` means only that the message was queued for the background worker.

```mermaid
flowchart TD
    Start["Producer calls send"] --> Enqueue["Await channel send"]
    Enqueue --> Decision{{"Channel accepts message?"}}
    Decision -->|"Yes"| Accepted["Return Ok"]
    Decision -->|"No"| Rejected["Return channel error"]
    Accepted --> Worker["Worker processes message later"]
```

## Batching Algorithm

The worker maintains an in-memory `Vec<String>` with an initial capacity of 100 entries. It waits for either a new message or the batch timeout:

- When a message arrives, it appends the string to the current batch.
- When the batch reaches 100 messages, it calls `send_batch` immediately.
- When the 30-second timeout branch fires and the batch is non-empty, it calls `send_batch` with the partial batch.
- After either flush attempt, it clears the local batch.
- Empty timeout ticks do not generate requests.

```mermaid
flowchart TD
    Receive["Receive log or timeout"] --> Event{{"Which event occurred?"}}
    Event -->|"Log received"| Append["Append log to batch"]
    Append --> Full{{"Batch has 100 logs?"}}
    Full -->|"No"| Receive
    Full -->|"Yes"| FlushFull["POST full batch"]
    Event -->|"30-second timeout"| HasLogs{{"Batch is non-empty?"}}
    HasLogs -->|"No"| Receive
    HasLogs -->|"Yes"| FlushPartial["POST partial batch"]
    FlushFull --> Clear["Clear batch"]
    FlushPartial --> Clear
    Clear --> Receive
```

The timeout is implemented with a `sleep` branch inside the worker's `tokio::select!`. It is a flush trigger for the current worker loop; it is not an individual deadline attached to each log message.

## HTTP Delivery

The private `send_batch` function creates a `LogBatch` using the supplied log vector, agent identifier, and the current UTC time. It then:

1. Creates a JSON `POST` request to the configured endpoint.
2. Serializes the `LogBatch` as the request body.
3. Sends the request with a reusable `reqwest::Client` owned by the worker.
4. Calls `error_for_status` so HTTP 4xx and 5xx responses are treated as errors.
5. Returns success only when the request completes without a transport error and the response status is successful.

```mermaid
flowchart LR
    Logs["Buffered log strings"] --> Construct["Construct LogBatch"]
    Agent["Agent identifier"] --> Construct
    Clock["Current UTC time"] --> Construct
    Construct --> Serialize["Serialize as JSON"]
    Serialize --> Post["reqwest POST"]
    Post --> Status["Check response status"]
    Status -->|"Success status"| Delivered["Return Ok"]
    Status -->|"Transport or HTTP error"| Failed["Return error"]
```

The code does not add authentication headers, retry headers, custom content negotiation, or a configurable request timeout in this module. Any such behavior must come from the configured endpoint, surrounding networking configuration, or a future implementation change.

## Failure Behavior And Delivery Guarantees

When a flush fails, the worker logs the error through `tracing::error` with the message `Failed to ship log batch`. It then clears the batch and continues its loop. The current implementation therefore has these operational characteristics:

- Failed batches are not retried by Logging Shipping.
- A successful `send` does not guarantee remote delivery.
- A batch can be lost after a transport failure, rejected HTTP status, task termination, or process shutdown.
- There is no durable local outbox in this component.
- There is no acknowledgement returned to the original producer after HTTP delivery.
- The worker continues attempting future batches after an individual failure, assuming the Tokio task remains alive.

This behavior makes the module suitable for best-effort diagnostic log shipping. Applications requiring durable delivery should place a persistent queue or an acknowledgement-aware delivery layer around it rather than treating `send` as a delivery confirmation.

## Capacity And Performance Characteristics

The implementation uses two distinct buffering limits:

| Mechanism | Limit | Effect |
| --- | ---: | --- |
| Input channel | 1,000 log strings | Applies backpressure to producers when the worker cannot receive quickly enough. |
| HTTP batch | 100 log strings | Triggers an immediate shipment at the batch threshold. |

A batch can contain fewer than 100 logs when the timeout branch fires. The request body size is not bounded by bytes in this module; the effective payload size depends on the length and encoding of the log strings.

The HTTP client is created once inside the worker, allowing the `reqwest` client to manage connection reuse across shipments. Each `send` call remains asynchronous and does not create a client or perform serialization itself.

## Configuration Inputs

The module accepts only two constructor inputs:

- `endpoint`: the complete destination URL used by `reqwest::Client::post`.
- `agent_id`: the identifier inserted into every `LogBatch` generated by this shipper.

The provided implementation does not validate either value during construction. Invalid endpoint data is reported later when a batch is sent. The surrounding client configuration is responsible for selecting the endpoint and obtaining the correct agent identity.

## Component Boundaries

The broader `openframe-client-core` tree contains adjacent logging components with distinct responsibilities. Their relationship to Logging Shipping can be summarized as follows:

| Neighboring concern | Responsibility relative to Logging Shipping |
| --- | --- |
| Log source and rotation | Reads log files and tracks offsets before messages are prepared for delivery. |
| Log parser | Converts raw lines or chat-formatted input into structured log entries or batches. |
| Logging core | Initializes logging layers and exposes logging-related runtime state. |
| Metrics | Records counters, gauges, and histograms; it is separate from log payload delivery. |
| NATS streaming | Provides a separate streaming path for logs and connection lifecycle management. |
| Configuration | Supplies logging settings and lifecycle controls used by the client as a whole. |

These neighboring modules are listed in the supplied module tree, but the provided source does not establish a direct call relationship from them to `LogShipper`. The safe integration assumption is that another client component constructs the shipper and forwards completed log strings to it.

## Process Summary

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Queued: send accepts log
    Queued --> Collecting: worker receives log
    Collecting --> Collecting: fewer than 100 logs
    Collecting --> Sending: 100 logs reached
    Collecting --> Sending: timeout with pending logs
    Collecting --> Ready: timeout with empty batch
    Sending --> Ready: HTTP success or failure logged
```

## Operational Considerations

When operating or troubleshooting Logging Shipping, inspect the following areas:

- Confirm that the endpoint is reachable from the client host.
- Confirm that the endpoint accepts `POST` requests containing the `LogBatch` JSON shape.
- Check client tracing output for `Failed to ship log batch` messages.
- Distinguish channel acceptance from remote delivery when interpreting application behavior.
- Account for partial batches being delayed until the timeout branch fires.
- Expect pending in-memory logs to be lost if the process exits before a flush.
- Monitor producer pressure if the channel approaches its 1,000-message capacity.

## API Summary

| API | Visibility | Behavior |
| --- | --- | --- |
| `LogBatch` | Public | Serializable batch payload containing logs, agent identity, and UTC batch timestamp. |
| `LogShipper` | Public | Handle used to enqueue log strings. |
| `LogShipper::new` | Public | Creates the bounded queue and starts the background shipping task. |
| `LogShipper::send` | Public | Asynchronously enqueues one log string and reports channel-send failure. |
| `LogShipper::ship_logs` | Private | Receives messages, applies size and time flush rules, and logs shipping failures. |
| `LogShipper::send_batch` | Private | Builds and sends one HTTP JSON batch. |

## Source And Ownership

Logging Shipping is implemented in the OpenFrame OSS Library rather than in this repository's local service code. The consuming client artifact is `openframe_agent_lib`; the source file header identifies the upstream implementation and its pinned source revision. Changes to batching, payload shape, retry behavior, or HTTP semantics should therefore be coordinated with the upstream library version consumed by OpenFrame OSS Tenant.
