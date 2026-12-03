# Logging Nats Streaming

Logging Nats Streaming is the OpenFrame client component that tails local client and tool logs, groups newly available entries into bounded batches, and publishes those batches to the tenant's NATS JetStream endpoint. It runs as a background task and preserves file offsets so successfully delivered logs are not reread after rotation or restart.

The implementation is provided by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs inside this repository's OpenFrame client. Source: [OpenFrame OSS Library logging/nats_streaming.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/nats_streaming.rs).

## Purpose And Responsibilities

Logging Nats Streaming coordinates five responsibilities:

- Waits until a usable log credential is available.
- Establishes an authenticated WebSocket connection to the tenant's NATS logs endpoint.
- Registers the primary OpenFrame log and discovers additional MeshCentral and per-user chat logs.
- Reads, batches, and publishes at most 50 log entries every 60 seconds.
- Commits source offsets only after receiving a publish acknowledgment, rolling them back when delivery fails.

The component is an orchestration layer. File reading and offset management are delegated to log sources, parsing is delegated to the logging parser, and rotation handling is delegated to the log rotation manager.

## Position In The Client

Logging Nats Streaming belongs to the Rust OpenFrame client logging subsystem. Its immediate collaborators are the logging core, logging parser, logging source, and logging rotation components represented in the OpenFrame client module tree. It also uses configuration, machine identity, installed-tool, directory, and user-session services supplied by the client library.

```mermaid
flowchart LR
    Config["Configuration Services"] --> Manager["Log Streaming Run Manager"]
    Identity["Machine Identity"] --> Manager
    Tools["Installed Tools Service"] --> Discovery["Source Discovery"]
    Directories["Directory Manager"] --> Sources["Log Sources"]
    Manager --> Connection["NATS Log Connection"]
    Sources --> Parser["Log Parsing And Batching"]
    Parser --> Connection
    Rotation["Log Rotation Manager"] --> Sources
    Connection --> Endpoint["Tenant NATS Logs Endpoint"]
```

The module is consumed at runtime through the `openframe_agent_lib` dependency, version `v0.0.5`, from the OpenFrame OSS Library. The tenant repository publishes the surrounding OpenFrame client application and packages the resulting client behavior into its service delivery artifacts.

## Main Components

### Log Stream Key

`LogStreamKey` represents the credential used to authenticate the log stream:

- `Log(String)` is the preferred credential and is sent in the `x-log-key` header.
- `Initial(String)` is the fallback enrollment credential and is sent in the `x-initial-key` header.

The `choose_key` function selects a non-empty log key first. If no log key is stored, it selects a non-empty initial key. If neither exists, the streaming task waits and checks again every 10 seconds.

### NATS Log Connection

`NatsLogConnection` owns the connection state required to publish log batches. It stores:

- The optional JetStream context.
- The server host and tenant domain.
- The selected `LogStreamKey`.
- The machine identifier.
- A shared `LogKeyService` used to report client-side connection failures.

`connect` builds the endpoint `wss://{server_host}/ws/nats-logs` and supplies these custom headers:

| Header | Value | Purpose |
| --- | --- | --- |
| `x-tenant-domain` | Derived tenant domain | Identifies the tenant receiving the stream. |
| `x-log-key` or `x-initial-key` | Selected credential | Authenticates the log stream. |
| Machine ID header | Local machine identifier | Associates the stream with a device. |

The connection enables retry on initial connect and uses a five-second reconnect delay. Connection, disconnection, server-error, and client-error events are logged. A client error also calls `LogKeyService.connect_failed`.

`publish` serializes a `LogBatchMessage` as JSON, publishes it on the `agents.logs` subject, and waits for the JetStream publish acknowledgment. It fails if the connection has not been initialized, serialization fails, publication fails, or acknowledgment cannot be received.

### Log Streaming Run Manager

`LogStreamingRunManager` prepares the long-lived streaming task. Its constructor obtains the server URL, derives the tenant domain, resolves the local hostname, identifies the OpenFrame log path, creates the secured offset path, and obtains or creates a machine ID.

`start` spawns the background task and returns immediately. The task waits for a credential, repeatedly attempts the initial NATS connection, creates the source registry, starts source discovery, and enters the periodic streaming loop.

### Source Discovery

The initial registry contains the OpenFrame log source. A separate discovery task checks every 30 seconds for sources that may appear after startup:

- A MeshCentral source is added after the installed-tools service reports an installed MeshCentral tool with an executable path.
- A chat source is added for each user home containing a previously undiscovered OpenFrame Chat log.

Chat sources begin at the end of their existing file rather than replaying historical content. Their offset filenames use an FNV-1a hash of the full path, which keeps the offset filename stable across client builds.

### Streaming Loop

The private `log_streaming_loop` runs on a 60-second interval. At each tick it:

1. Drains newly discovered sources from the channel.
2. Reads up to 50 entries from the source registry.
3. Rotates the primary log when there is nothing to send and rotation is ready.
4. Builds a `LogBatchMessage` with device and tenant metadata.
5. Publishes the batch and waits for acknowledgment.
6. Commits all source offsets after success, or rolls them back after failure.
7. Reloads the rotation offset and evaluates rotation after successful delivery.

## Architecture And State Ownership

```mermaid
classDiagram
    class LogStreamingRunManager {
        +new(config services, directory manager, log key service)
        +start()
        -wait_for_key()
        -create_source_registry()
    }
    class NatsLogConnection {
        +new(server host, tenant, key, machine ID, key service)
        +connect()
        +publish(batch)
        -jetstream context
    }
    class LogStreamKey {
        Log(String)
        Initial(String)
        +header()
        +kind()
    }
    class LogSourceRegistry {
        +register(source)
        +read_all(limit)
        +commit_all()
        +rollback_all()
    }
    class LogRotationManager {
        +load_offset()
        +rotate_if_ready(position)
    }
    class LogBatchMessage {
        machine ID
        hostname
        tenant domain
        organization ID
        logs
    }
    LogStreamingRunManager --> LogStreamKey : selects
    LogStreamingRunManager --> NatsLogConnection : creates
    LogStreamingRunManager --> LogSourceRegistry : initializes
    LogStreamingRunManager --> LogRotationManager : initializes
    LogSourceRegistry --> LogBatchMessage : supplies entries
    NatsLogConnection --> LogBatchMessage : publishes
    LogRotationManager --> LogSourceRegistry : coordinates offsets
```

The run manager owns lifecycle orchestration, while the connection owns transport state. The registry owns per-source read positions. The rotation manager owns the primary log's rotation offset. This separation allows a failed network operation to roll back source reads without requiring the connection to understand local file layout.

## Log Delivery Flow

```mermaid
sequenceDiagram
    participant Run as Streaming Task
    participant Key as Configuration Services
    participant Source as Source Registry
    participant Nats as NATS Log Connection
    participant Jet as Tenant NATS Endpoint
    Run->>Key: Check for log key or initial key
    Key-->>Run: Return selected credential
    Run->>Nats: Connect with tenant, key, and machine headers
    Nats->>Jet: Open authenticated WebSocket
    Jet-->>Nats: Confirm connection
    loop Every 60 seconds
        Run->>Source: Register discovered sources
        Run->>Source: Read up to 50 entries
        Source-->>Run: Return log entries
        alt Entries are available
            Run->>Nats: Publish serialized log batch
            Nats->>Jet: Publish on agents.logs
            Jet-->>Nats: Return publish acknowledgment
            Nats-->>Run: Confirm delivery
            Run->>Source: Commit offsets
        else No entries are available
            Run->>Source: Evaluate log rotation
        end
    end
```

## Authentication And Connection Lifecycle

The connection lifecycle has two distinct retry layers:

1. **Credential wait:** Before connecting, the run manager polls local configuration every 10 seconds until it finds a non-empty log key or initial key.
2. **Initial connection retry:** After a key is available, the run manager retries connection establishment every five seconds until the first connection succeeds.

After connection establishment, `async_nats` manages reconnect behavior using the same five-second delay callback. Connection events are observable through tracing logs, and client errors notify the log-key service so credential or connectivity health can be handled elsewhere.

The tenant domain is derived by removing a leading `api.` from the configured server host. The resulting value is used as the tenant header and included in each batch's metadata.

## Source And Offset Behavior

The default source is the OpenFrame log at:

```text
<logs directory>/openframe.log
```

Its secured offset is:

```text
<secured directory>/log_stream_offset
```

MeshCentral uses an application-support log path based on its tool identifier and a fixed secured offset named `meshcentral_log_offset`. OpenFrame Chat uses one log path per user home and a secured offset containing the hashed path.

The source registry follows an at-least-once delivery strategy at the local offset boundary:

- A source advances while entries are read for a batch.
- A successful publish acknowledgment allows `commit_all` to persist those advances.
- A failed publish invokes `rollback_all`, leaving entries eligible for a later retry.

The code does not acknowledge a batch merely because serialization or socket submission began; it waits for the JetStream acknowledgment before committing offsets.

## Batch Contract

Each published `LogBatchMessage` contains:

| Field | Source | Behavior |
| --- | --- | --- |
| `machine_id` | Agent configuration service | Optional if unavailable. |
| `hostname` | Device data fetcher during manager construction | Uses `unknown` if hostname lookup fails. |
| `tenant_domain` | Derived from configured server host | Included in every batch. |
| `organization_id` | Initial configuration service | Omitted when unavailable or blank. |
| `logs` | Registered log sources | Limited to 50 entries per interval. |

Batches are serialized as JSON and published to `agents.logs`. The fixed 60-second interval and 50-entry cap bound the amount of work performed by one loop iteration and prevent an unbounded backlog from becoming one message.

## Failure Handling

The component reports failures through contextual errors and tracing logs rather than terminating the client task:

- Missing JetStream initialization causes publication to fail with a connection-state error.
- Serialization failures prevent publication and leave source offsets uncommitted.
- Publish or acknowledgment failures trigger source rollback and a retry on the next interval.
- Initial connection failures are retried every five seconds.
- Runtime reconnect events are handled by the NATS client.
- A closed source-discovery channel ends discovery without affecting the already-running streaming loop.

Because `start` spawns the task and returns `Ok(())`, failures inside the spawned streaming task are logged by the task's operations; they are not returned to the caller of `start`.

## Timing And Limits

| Setting | Value | Role |
| --- | ---: | --- |
| Batch interval | 60 seconds | Determines when sources are read and batches are sent. |
| Maximum logs per batch | 50 | Bounds one published batch. |
| Reconnect delay | 5 seconds | Applies to initial and managed reconnect attempts. |
| Credential check interval | 10 seconds | Controls waiting for a log credential. |
| Source discovery interval | 30 seconds | Controls MeshCentral and chat source discovery. |
| Discovery channel capacity | 4 sources | Limits queued newly discovered sources. |

## Operational Considerations

- The secured directory must be writable because source offsets and the primary rotation offset are persisted there.
- The configured server host must resolve to a reachable WebSocket endpoint at `/ws/nats-logs`.
- The client must have a valid log key or initial key before data can be sent.
- NATS publish acknowledgment is part of the delivery boundary; a successful socket write without acknowledgment is not enough to commit offsets.
- New chat files are discovered per user home and start at their current end, avoiding an initial historical replay.
- MeshCentral discovery depends on both installed-tool metadata and the tool's executable path being available.
- Logs include tenant and device metadata, so the endpoint and credentials must be treated as tenant-scoped configuration.

## Source Reference

The documented implementation is the `nats_streaming.rs` module in the OpenFrame OSS Library, consumed by this repository through the OpenFrame client library:

- [Logging Nats Streaming source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/nats_streaming.rs)
