# Logging Nats Streaming

## Introduction

The Logging Nats Streaming module streams OpenFrame Client logs to the tenant logging gateway over NATS carried by a secure WebSocket connection. It is implemented in the OpenFrame OSS Library and consumed at runtime by the `openframe-client` service in OpenFrame OSS Tenant.

The module coordinates five responsibilities:

- Wait for an enrollment or log credential before opening the stream.
- Establish an authenticated NATS JetStream connection for the tenant and machine.
- Discover the client, MeshCentral, and per-user OpenFrame Chat log files.
- Read bounded batches of log entries while preserving per-source file offsets.
- Publish acknowledged batches and roll back source reads when delivery fails.

The implementation source is [`nats_streaming.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/nats_streaming.rs) in the `openframe_agent_lib` artifact.

## Purpose and Scope

Logging Nats Streaming is the transport and orchestration layer for agent-side log shipping. It does not parse individual log lines, define the persistent offset format, or own general-purpose NATS connection management. Those responsibilities are delegated to the logging and service abstractions supplied by the client library.

The module starts as a background task. After `LogStreamingRunManager::start` has spawned the task, the caller receives control immediately while the streaming task waits for credentials, connects, discovers sources, and periodically publishes batches.

## Architecture Overview

The manager assembles configuration, identity, source discovery, rotation, and transport dependencies. The registry contains the sources currently eligible for reading. A source read is provisional until the corresponding batch receives a JetStream publish acknowledgment.

```mermaid
flowchart LR
    Config["Initial and Agent Configuration"] --> Manager["LogStreamingRunManager"]
    Identity["Machine Identity and Hostname"] --> Manager
    Manager --> Credential["LogStreamKey"]
    Manager --> Registry["LogSourceRegistry"]
    Registry --> OpenFrame["OpenFrame Log"]
    Registry --> Mesh["MeshCentral Log"]
    Registry --> Chat["OpenFrame Chat Logs"]
    Registry --> Batch["LogBatchMessage"]
    Batch --> Connection["NatsLogConnection"]
    Connection --> Gateway["NATS Logs WebSocket"]
    Rotation["LogRotationManager"] --> Registry
    Rotation --> Offset["Secured Offset Files"]
```

### Runtime Components

| Component | Responsibility in the streaming path |
|---|---|
| `LogStreamingRunManager` | Captures runtime dependencies, starts the background task, waits for credentials, and creates the initial source registry. |
| `LogStreamKey` | Represents either a device log key or the still-valid initial enrollment key and maps it to the required authentication header. |
| `NatsLogConnection` | Builds the authenticated WebSocket URL, creates the NATS JetStream context, and publishes serialized batches. |
| `LogSourceRegistry` | Holds registered log sources and coordinates read, commit, and rollback operations. |
| `FileLogSource` | Represents a file-backed source and its offset file. |
| `LogRotationManager` | Loads and persists the primary log position and rotates the primary log when the streaming loop is ready. |
| `LogBatchMessage` | Carries identity and tenant metadata together with the collected log entries. |
| `LogKeyService` | Receives a connection-failure signal when the NATS client reports a client-side error. |

## Authentication and Connection Setup

`LogStreamingRunManager::new` obtains the server URL from `InitialConfigurationService`, derives the tenant domain, resolves the local hostname, locates the main log and secured offset files, and obtains or creates the machine ID.

Before connecting, `wait_for_key` polls every 10 seconds. `choose_key` prefers a non-empty persisted log key. If no log key is available, it uses a non-empty initial key. If neither exists, streaming remains dormant and continues polling.

`NatsLogConnection::connect` creates a URL with the following shape:

```text
wss://<server-host>/ws/nats-logs
```

The connection sends these custom headers:

| Header | Value |
|---|---|
| `x-tenant-domain` | Tenant domain derived from the configured server host. |
| `x-log-key` | Used when the device has a log key. |
| `x-initial-key` | Used when the device only has its initial enrollment key. |
| Machine ID header | The machine identifier supplied by the client service constants. |

The NATS client retries the initial connection, uses a five-second reconnect delay, and emits connection lifecycle events. A client error calls `LogKeyService::connect_failed`, allowing the surrounding credential service to observe the failure. Once connected, the client is wrapped in an `async_nats::jetstream::Context`.

## Log Source Discovery

The initial registry always contains the OpenFrame source, backed by the main `openframe.log` file and the primary secured offset file.

A separate discovery task checks for additional sources every 30 seconds:

1. It searches installed tools for MeshCentral. When MeshCentral is installed and has an executable path, it registers the MeshCentral log path under the client application-support directory.
2. It enumerates user home directories and checks for an OpenFrame Chat log in each home directory.
3. It registers each newly found chat log once. Chat logs begin at the end of the file through `FileLogSource::new_at_end`, avoiding shipment of existing chat history on first discovery.
4. It sends discovered sources through a bounded channel with capacity four. The streaming loop drains that channel on each batch interval.

The MeshCentral source is discovered at most once. Chat discovery tracks paths in a `HashSet`, so a path is not registered repeatedly during the lifetime of the discovery task.

```mermaid
flowchart TD
    Start["Discovery Tick"] --> MeshCheck["Check Installed Tools"]
    MeshCheck --> MeshFound{{"MeshCentral Available?"}}
    MeshFound -->|"yes"| RegisterMesh["Register MeshCentral Source"]
    MeshFound -->|"no"| Homes["Enumerate User Homes"]
    RegisterMesh --> Homes
    Homes --> ChatCheck["Check Chat Log Per Home"]
    ChatCheck --> ChatFound{{"New Existing Chat Log?"}}
    ChatFound -->|"yes"| RegisterChat["Register From File End"]
    ChatFound -->|"no"| Next["Wait 30 Seconds"]
    RegisterChat --> Next
    Next --> Start
```

## Batch Processing and Delivery

The streaming loop ticks every 60 seconds and reads at most 50 logs per batch. On each tick it first registers any sources received from discovery, then asks the registry to read all available entries up to the batch limit.

When no logs are available, the loop checks whether the primary log can be rotated and waits for the next tick. When logs are available, it builds a `LogBatchMessage` with:

- The machine ID, when available from `AgentConfigurationService`.
- The hostname captured during manager construction.
- The tenant domain captured from the configured server URL.
- The organization ID, when present and non-blank in initial configuration.
- The parsed log entries returned by the source registry.

The batch is serialized as JSON and published to the fixed NATS subject `agents.logs`. Delivery requires both the NATS publish operation and its acknowledgment to succeed.

```mermaid
sequenceDiagram
    participant ClientLoop as Streaming Loop
    participant Sources as Source Registry
    participant Broker as NATS JetStream
    participant Rotator as Rotation Manager
    ClientLoop->>Sources: Read up to 50 logs
    Sources-->>ClientLoop: Return entries or an empty result
    ClientLoop->>Broker: Publish JSON batch to agents.logs
    Broker-->>ClientLoop: Return publish acknowledgment
    ClientLoop->>Sources: Commit on success or roll back on failure
    ClientLoop->>Rotator: Check offset and rotation readiness
```

## Delivery Guarantees and Failure Behavior

The module uses a read, publish, and commit sequence:

1. Sources are read without immediately finalizing their offsets.
2. The batch is published and the JetStream acknowledgment is awaited.
3. Successful delivery commits all source reads.
4. Any publish or acknowledgment error rolls back all source reads so the entries can be retried on a later tick.

This is an application-level at-least-once strategy. A successful acknowledgment permits the source offsets to advance, while an unsuccessful delivery leaves the read uncommitted. The code does not expose a separate dead-letter path or a batch retry counter; retries occur through the next loop iteration.

Initial connection failures are retried every five seconds. Once the initial connection succeeds, the underlying NATS client also receives a reconnect callback with the same five-second delay. Connection and server errors are logged with tenant context, while client errors additionally notify `LogKeyService`.

## File Positions and Rotation

The main OpenFrame log uses the offset path in the secured directory named `log_stream_offset`. Each discovered chat log receives an offset path derived from an FNV-1a hash of its full path. This keeps the generated offset filename stable across client builds while avoiding direct use of the source path as a filename.

The primary offset is loaded when the streaming loop starts. After a successful batch, the loop reloads the offset and asks `LogRotationManager` whether rotation is ready. The same rotation check runs when a tick has no logs. Newly discovered sources have their own `FileLogSource` state and do not replace the primary rotation manager.

## Public API Inventory

### `LogStreamKey`

Represents the credential used for the logs gateway:

- `Log(String)` selects the `x-log-key` header.
- `Initial(String)` selects the `x-initial-key` header.
- `header` returns the header name and value.
- `kind` supplies a human-readable credential type for diagnostics.

### `NatsLogConnection`

Stores the JetStream context and connection metadata. Its operations are:

- `new` creates an unconnected connection value.
- `connect` establishes the authenticated NATS-over-WebSocket connection.
- `publish` serializes a `LogBatchMessage`, publishes it to `agents.logs`, and waits for acknowledgment.

Calling `publish` before a successful `connect` returns an error because the JetStream context is not initialized.

### `LogStreamingRunManager`

Owns the long-running orchestration state. Its operations are:

- `new` resolves configuration, identity, paths, and service dependencies.
- `start` spawns the streaming task and returns without waiting for the task to finish.
- `create_source_registry` creates the initial OpenFrame log source.
- `stored_key` selects the preferred persisted credential.
- `wait_for_key` blocks the background task until a usable credential exists.

## Operational Parameters

The implementation currently uses these fixed intervals and limits:

| Parameter | Value | Effect |
|---|---:|---|
| Batch interval | 60 seconds | Maximum wait between streaming loop iterations. |
| Maximum logs per batch | 50 | Upper bound passed to the source registry for one read. |
| Reconnect delay | 5 seconds | Initial retry and NATS reconnect callback delay. |
| Credential check interval | 10 seconds | Frequency of persisted key checks before startup. |
| Source discovery interval | 30 seconds | Frequency of MeshCentral and chat source discovery. |
| NATS subject | `agents.logs` | Subject used for every serialized log batch. |

## Observability

The module uses structured tracing at different levels:

- `info` records connection attempts, successful connections, credential availability, and source discovery.
- `debug` records credential polling, missing MeshCentral installations, and successful batch counts.
- `error` records reconnect attempts, disconnects, server and client errors, failed connection attempts, and failed batch delivery.

The logs include tenant context for connection lifecycle events. Payload contents are not written by the connection layer when publishing; only the number of logs in a successfully acknowledged batch is recorded.

## Design Considerations

- **Credential transition:** The initial key is a fallback for startup. The selected key is captured when the background task obtains it; this module does not switch credentials during an already-established streaming loop.
- **Source growth:** Sources discovered after startup are delivered through a bounded channel and become active when the next batch iteration drains the channel.
- **Backpressure:** A full discovery channel causes the discovery task to await while sending, preventing unbounded source accumulation.
- **Partial batches:** The limit of 50 means a source can remain partially read across multiple ticks. Commit and rollback are applied to all sources participating in the current read.
- **Startup behavior:** `start` reports success after spawning the task, so connection or credential failures occur asynchronously and are represented through logs rather than the immediate return value.

## Related Library Boundaries

The module relies on the following adjacent capabilities from the OpenFrame OSS Library:

- Log parsing and batch data structures are provided by the logging parser layer.
- Source registration, file reads, and commit or rollback behavior are provided by the logging source layer.
- Offset persistence and rotation are provided by the logging rotation layer.
- Initial configuration, agent configuration, installed-tool discovery, machine identity, and log-key state are provided by client services.
- Directory and user-home resolution are provided by platform abstractions.

These boundaries keep NATS transport concerns separate from log interpretation, file state management, and client enrollment state.
