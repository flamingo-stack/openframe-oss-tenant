# Logging Shipping

## Overview

The Logging Shipping module provides asynchronous, batched delivery of client log messages to a configured HTTP endpoint. It is implemented in the OpenFrame OSS Library's Rust client and executed by this repository's OpenFrame client application through the `openframe_agent_lib` artifact.

The module separates log production from network delivery. Callers submit individual log strings to `LogShipper::send`, while a background Tokio task collects those strings and posts them as serialized `LogBatch` values. Batching is triggered by either 100 messages or a 30-second period without a received message.

Source implementation: [OpenFrame OSS Library `shipping.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/shipping.rs).

## Module Boundary

Logging Shipping owns the in-memory handoff and HTTP submission of log batches. It does not parse log lines, persist an offset, rotate files, or define retry and durable outbox behavior. Those responsibilities belong to adjacent logging capabilities in the OpenFrame client library, while this module accepts already prepared strings.

The implementation exposes two public data and behavior surfaces:

- `LogBatch` is the serializable wire payload assembled immediately before an HTTP request.
- `LogShipper` is the producer-facing handle that accepts individual log strings and starts the delivery worker.

The configured endpoint and agent identifier are retained by `LogShipper` and cloned into the worker. The endpoint is used as the HTTP POST target, and the agent identifier is copied into every batch.

## Architecture Overview

```mermaid
flowchart LR
    Producer["Log Producer"] -->|"send(log)"| Shipper["LogShipper"]
    Shipper -->|"bounded channel, capacity 1000"| Worker["Background Shipping Task"]
    Worker -->|"collect up to 100 logs"| Batch["LogBatch"]
    Batch -->|"HTTP POST with JSON"| Endpoint["Configured Logging Endpoint"]
    Worker -->|"tracing::error on failure"| Diagnostics["Runtime Diagnostics"]
```

The producer and network path are decoupled by a bounded Tokio multi-producer, single-consumer channel. `send` waits until the channel accepts the message or returns an error if the receiver is no longer available. The background task owns the receiver and the reusable HTTP client.

## Core Components

### LogBatch

`LogBatch` is a public, cloneable, serializable structure with three fields:

| Field | Type | Purpose |
| --- | --- | --- |
| `logs` | `Vec<String>` | Log messages collected for this request. |
| `agent_id` | `String` | Identifies the client agent associated with the messages. |
| `timestamp` | `chrono::DateTime<chrono::Utc>` | UTC time at which the batch payload is created. |

The timestamp is generated in `send_batch`, immediately before serialization and submission. It therefore represents batch construction time rather than the time of the first log, last log, or successful server receipt.

### LogShipper

`LogShipper` is the caller-facing shipping handle. It contains:

- A Tokio `mpsc::Sender<String>` used to enqueue individual logs.
- The configured endpoint string.
- The configured agent identifier.

The endpoint and agent identifier are currently retained on the handle for future shipping-related use, while cloned values are moved into the background task for active delivery.

### Constructor

`LogShipper::new(endpoint, agent_id)` creates a channel with capacity 1,000, constructs the handle, and spawns the asynchronous shipping task. Construction itself does not perform network I/O and does not validate the endpoint.

### Send Operation

`LogShipper::send(log)` asynchronously enqueues one log string and returns `Result<()>`. A successful return means the message was accepted by the in-memory channel; it does not mean the batch was transmitted or accepted by the remote endpoint.

## Batching and Delivery Flow

```mermaid
flowchart TD
    Start["Receive a log or wait for timeout"] --> Choice{{"New log available?"}}
    Choice -->|"Yes"| Append["Append log to current batch"]
    Append --> Full{{"Batch has 100 logs?"}}
    Full -->|"No"| Start
    Full -->|"Yes"| PostFull["Build and POST batch"]
    PostFull --> ClearFull["Clear current batch"]
    ClearFull --> Start
    Choice -->|"No, 30 seconds elapsed"| HasLogs{{"Batch has logs?"}}
    HasLogs -->|"No"| Start
    HasLogs -->|"Yes"| PostTimed["Build and POST batch"]
    PostTimed --> ClearTimed["Clear current batch"]
    ClearTimed --> Start
```

The worker uses `tokio::select!` to wait for either a channel message or a timeout. A batch is sent when it reaches `BATCH_SIZE` or when the timeout branch fires and the batch is non-empty. The HTTP client is created once per worker and reused for all requests handled by that worker.

The timeout future is created inside each loop iteration. Consequently, the 30-second interval is effectively measured while the worker is waiting for the next event; it is not a separately tracked batch-age timer. Under continuous message arrival, size-based shipping can occur without the timeout branch firing.

## HTTP Payload and Request Behavior

`send_batch` performs the following operations:

1. Creates a `LogBatch` from the supplied log vector, agent identifier, and current UTC time.
2. Sends an HTTP `POST` to the configured endpoint.
3. Serializes the batch as JSON using the request builder's `json` method.
4. Awaits the response.
5. Calls `error_for_status`, treating HTTP error statuses as failures.

The implementation does not add authentication headers, custom headers, explicit retry policy, or a request timeout in this module. Any such behavior must be supplied by the endpoint, surrounding infrastructure, or a future implementation change.

A representative JSON shape is:

```json
{
  "logs": ["first log message", "second log message"],
  "agent_id": "agent-identifier",
  "timestamp": "2026-01-01T00:00:00Z"
}
```

The exact timestamp string formatting is delegated to the active `chrono` and `serde` implementations.

## Failure Semantics

There are two distinct failure points:

- **Queueing failure:** `send` propagates the channel send error. This can occur if the worker has stopped and the receiver has been dropped.
- **Shipping failure:** The worker logs the error with `tracing::error!`, then clears the current batch and continues its loop.

Because the batch is cleared after an attempted send even when `send_batch` fails, this implementation does not provide durable retry, replay, or at-least-once delivery for failed HTTP requests. A caller that requires recovery should use a separate durable mechanism or add retry and persistence behavior around this module.

The bounded channel also provides backpressure: when its 1,000-message capacity is full, an awaiting `send` call remains pending until capacity becomes available or the receiver closes. There is no explicit drop-oldest or overflow policy in the module.

## Component Interaction

```mermaid
sequenceDiagram
    participant Caller as Log Producer
    participant Handle as LogShipper
    participant Queue as Tokio Channel
    participant Worker as Shipping Task
    participant Server as Logging Endpoint

    Caller->>Handle: send(log)
    Handle->>Queue: enqueue String
    Queue-->>Worker: receive log
    Worker->>Worker: append to batch
    alt batch reaches 100 logs
        Worker->>Server: POST JSON LogBatch
    else queue is quiet for 30 seconds
        Worker->>Server: POST JSON LogBatch
    end
    Server-->>Worker: HTTP response
    Worker-->>Caller: send already returned after queue acceptance
```

The caller does not await the HTTP response through `send`. Delivery is intentionally fire-and-forget after queue acceptance, with failures reported through the tracing subsystem.

## Lifecycle and Runtime Requirements

Logging Shipping assumes an active Tokio runtime because `new` calls `tokio::spawn` and the worker uses asynchronous channel, timer, and HTTP operations. The worker runs until its task is terminated or the process shuts down. There is no public shutdown method, explicit flush method, or join handle in the exposed API.

The module also assumes that the configured endpoint accepts the serialized `LogBatch` contract and that the runtime can resolve and connect to that endpoint. Endpoint validation and connectivity checks are outside the constructor.

## Operational Considerations

- **Latency:** A partial batch can remain in memory until the timeout branch fires. A full batch is submitted as soon as the 100th message is received.
- **Memory:** The queue is bounded at 1,000 strings, while the current batch is preallocated for 100 entries.
- **Observability:** Shipping failures are emitted as tracing errors. The module does not expose counters, delivery acknowledgements, response bodies, or per-batch identifiers.
- **Security:** The code shown delegates transport configuration to `reqwest::Client::new` and does not configure credentials or custom TLS settings locally. Protect the endpoint and deployment configuration accordingly.
- **Shutdown:** Without an explicit flush or shutdown operation, logs still held in the channel or current batch may not be transmitted during abrupt process termination.

## Extension Points

Changes to this module should preserve the distinction between enqueueing and delivery unless the public contract is intentionally changed. Potential enhancements include:

- Adding a shutdown and flush protocol for graceful service termination.
- Retaining failed batches for bounded retries or handing them to a durable result store.
- Adding request timeouts and cancellation behavior.
- Tracking batch age independently from channel activity.
- Returning delivery status through a separate acknowledgement channel.
- Adding authentication and transport configuration without coupling callers to HTTP details.

Any enhancement should define its delivery guarantees explicitly, especially because the current `send` result only represents channel acceptance.

## Public API Summary

| Component | Role |
| --- | --- |
| `LogBatch` | Serializable batch payload containing logs, agent identity, and UTC creation time. |
| `LogShipper::new` | Creates the bounded queue and starts the background shipping task. |
| `LogShipper::send` | Asynchronously queues one log message. |
| `LogShipper::ship_logs` | Internal worker loop that batches messages and triggers sends. |
| `LogShipper::send_batch` | Internal HTTP POST operation for one serialized batch. |

## Source Traceability

The documented behavior is based on the implementation supplied for `openframe-oss-lib` version 7.0.11, specifically the `shipping.rs` source file linked above. In this repository, the code runs as part of the OpenFrame client runtime rather than as an independently published tenant-local implementation.
