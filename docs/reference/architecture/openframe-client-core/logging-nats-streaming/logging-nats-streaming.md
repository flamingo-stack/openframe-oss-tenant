# Logging Nats Streaming

Logging Nats Streaming is the OpenFrame client subsystem that tails local client and tool log files, groups newly read entries into bounded batches, and publishes those batches to the tenant's NATS logs endpoint. It runs as a background task and coordinates log-source discovery, persisted read offsets, log rotation, authentication, retry behavior, and delivery acknowledgment.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and is used by this repository's OpenFrame client. The source of truth is [`nats_streaming.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/logging/nats_streaming.rs).

## Purpose And Scope

Logging Nats Streaming provides the transport and orchestration layer for operational logs. It does not parse individual log lines or own the complete log-source abstraction. Instead, it composes those responsibilities with the logging parser, source registry, rotation manager, configuration services, and NATS connection facilities.

Its primary responsibilities are:

- Wait until the client has a usable log credential.
- Connect to the tenant-specific WebSocket NATS endpoint.
- Authenticate with tenant, log-key or enrollment-key, and machine identity headers.
- Read up to 50 pending entries from registered sources every 60 seconds.
- Publish serialized `LogBatchMessage` values on the `agents.logs` subject.
- Commit source offsets only after the NATS publish acknowledgment succeeds.
- Roll back source reads when publishing fails so the batch can be retried.
- Discover additional MeshCentral and per-user OpenFrame Chat logs while running.
- Persist and apply offsets so restarts do not repeatedly stream already committed data.
- Coordinate rotation of the primary OpenFrame log after successful delivery.

## Module Architecture

```mermaid
flowchart LR
    Config["Initial And Agent Configuration"] --> Manager["LogStreamingRunManager"]
    Manager --> Key["LogStreamKey"]
    Key --> Connection["NatsLogConnection"]
    Manager --> Registry["LogSourceRegistry"]
    Registry --> Openframe["OpenFrame Log Source"]
    Registry --> Meshcentral["MeshCentral Log Source"]
    Registry --> Chat["OpenFrame Chat Log Sources"]
    Openframe --> Parser["Log Parsing And Batching"]
    Meshcentral --> Parser
    Chat --> Parser
    Parser --> Batch["LogBatchMessage"]
    Batch --> Connection
    Connection --> Nats["Tenant NATS Logs Endpoint"]
    Registry --> Rotation["Log Rotation Manager"]
    Rotation --> Offset["Persisted Read Offsets"]
```

`LogStreamingRunManager` is the composition root. It derives connection and file locations, creates the initial source registry, starts source discovery, and launches the streaming loop. `NatsLogConnection` owns the authenticated NATS JetStream context. The registry coordinates all sources and provides the commit or rollback boundary for a batch.

## Runtime Lifecycle

### Initialization

`LogStreamingRunManager::new` builds the runtime state from existing client services:

1. Reads the server URL from `InitialConfigurationService`.
2. Derives the tenant domain by removing an `api.` prefix when present.
3. Obtains the local hostname through `DeviceDataFetcher`, falling back to `unknown` if it cannot be read.
4. Selects `openframe.log` under the managed logs directory.
5. Selects `log_stream_offset` under the secured directory for rotation bookkeeping.
6. Obtains or creates the machine ID through `MachineIdService`.
7. Retains configuration, installed-tool, directory, and log-key services for the background task.

`LogStreamingRunManager::start` spawns the asynchronous worker and returns without waiting for the worker to finish. The worker first waits for credentials, then repeatedly attempts the initial NATS connection.

### Credential Selection

The credential selection policy is implemented by `choose_key`:

1. A non-empty persisted log key wins and becomes `LogStreamKey::Log`.
2. Otherwise, a non-empty initial enrollment key becomes `LogStreamKey::Initial`.
3. If neither is available, the worker waits and checks again every 10 seconds.

The selected key determines the authentication header:

| Key Variant | Header | Meaning |
| --- | --- | --- |
| `LogStreamKey::Log` | `x-log-key` | The device has a dedicated log credential. |
| `LogStreamKey::Initial` | `x-initial-key` | The device is still using its enrollment credential. |

The connection also sends `x-tenant-domain` and the shared machine-ID header. The key value is not placed in the NATS subject or in the log payload.

### Connection Establishment

`NatsLogConnection::connect` constructs the endpoint as `wss://{server_host}/ws/nats-logs` and configures `async_nats` with:

- Custom authentication and identity headers.
- Retry on initial connection.
- A five-second reconnect delay callback.
- Connection event logging for connected, disconnected, server-error, and client-error events.
- Notification to `LogKeyService` when a client error occurs.

After the connection succeeds, the NATS client is wrapped in a JetStream context. If the initial attempt fails, `start` logs the error and retries every five seconds until it succeeds.

## Source Discovery And Offset Management

The initial registry contains one `FileLogSource` for the OpenFrame client log. A separate discovery task checks for additional sources every 30 seconds.

### Static And Discovered Sources

| Source | Discovery Condition | Offset Behavior |
| --- | --- | --- |
| OpenFrame client | Registered immediately for `openframe.log`. | Uses `log_stream_offset`. |
| MeshCentral | An installed MeshCentral tool exists and exposes an executable path. | Uses `meshcentral_log_offset`. |
| OpenFrame Chat | A chat log exists under a discovered user home directory. | Starts at the end of a newly discovered file and uses a stable hashed offset filename. |

MeshCentral discovery is attempted until the tool is found, then only one source is registered. Chat discovery tracks known paths in memory and registers one source per previously unseen existing chat log.

The chat offset filename is based on an FNV-1a hash of the complete path. This keeps the offset filename stable across client builds while avoiding path characters in the secured-directory filename. Newly discovered chat logs use `FileLogSource::new_at_end`, which prevents historical chat content from being sent on first discovery.

The registry's read and delivery boundary is transactional:

- `read_all` advances source-local positions and returns pending entries.
- A successful publish calls `commit_all`.
- A failed publish calls `rollback_all`, preserving entries for a later attempt.
- Empty batches do not publish and allow the rotation manager to evaluate the primary log.

## Batch And Delivery Flow

```mermaid
sequenceDiagram
    participant Timer as Batch Timer
    participant Registry as Source Registry
    participant Parser as Log Parser
    participant Connection as NATS Connection
    participant Server as Logs Endpoint
    participant Rotation as Rotation Manager

    Timer->>Registry: Read up to 50 pending entries
    Registry->>Parser: Parse source data
    Parser-->>Registry: Log entries
    alt No entries
        Registry->>Rotation: Evaluate rotation
    else Entries available
        Registry-->>Connection: LogBatchMessage
        Connection->>Server: Publish agents.logs
        Server-->>Connection: Publish acknowledgment
        alt Acknowledgment succeeds
            Connection-->>Registry: Delivery accepted
            Registry->>Registry: Commit offsets
            Registry->>Rotation: Reload offset and evaluate rotation
        else Publish or acknowledgment fails
            Connection-->>Registry: Delivery failed
            Registry->>Registry: Roll back offsets
        end
    end
```

The streaming loop uses a 60-second interval. Each tick first drains newly discovered sources from a bounded channel, then reads at most `MAX_LOGS_PER_BATCH` entries. The bounded channel has capacity four, which limits queued source registrations while the streaming loop is busy.

A batch contains:

- `machine_id`, if the agent configuration service can provide it.
- The local hostname.
- The derived tenant domain.
- `organization_id`, when configured and non-blank.
- The parsed log entries from all currently registered sources.

`NatsLogConnection::publish` serializes the batch with `serde_json`, publishes it to `agents.logs`, and waits for the publish acknowledgment. The offset commit occurs only after both the publish request and acknowledgment complete successfully.

## Component Responsibilities

### `LogStreamKey`

Represents the credential used for the logs gateway. Its `header` method maps the enum variant to the required HTTP header, while `kind` provides safe diagnostic text such as `log key` or `initial key` without exposing the secret.

### `NatsLogConnection`

Owns the optional JetStream context and the connection parameters. It is responsible for endpoint construction, authentication headers, reconnect policy, connection event handling, JSON serialization, subject selection, and publish acknowledgment handling.

A call to `publish` before a successful `connect` fails with a clear initialization error because the JetStream context is absent.

### `LogStreamingRunManager`

Owns long-lived orchestration state and service dependencies. Its constructor resolves paths and identity, `start` launches the worker, `wait_for_key` gates the worker on credentials, and `create_source_registry` establishes the initial OpenFrame source.

### Source Discovery Helpers

`spawn_source_discovery` runs independently of the batch loop. `create_meshcentral_source` translates installed-tool state into a MeshCentral file source. `new_chat_sources` discovers per-home chat logs and prevents duplicate registration. `path_hash` provides stable offset naming for those paths.

### Streaming Loop

`log_streaming_loop` is the delivery coordinator. It combines source reads, batch construction, NATS publication, commit or rollback, and rotation checks. Its retry semantics are deliberately conservative: failed deliveries leave the source data pending rather than discarding it.

## Timing And Limits

| Setting | Value | Effect |
| --- | ---: | --- |
| Batch interval | 60 seconds | Maximum normal wait between source reads. |
| Maximum logs per batch | 50 entries | Bounds one publish payload. |
| Initial reconnect delay | 5 seconds | Delay between failed connection attempts and reconnect callbacks. |
| Credential check interval | 10 seconds | Delay while waiting for a log or enrollment key. |
| Source discovery interval | 30 seconds | Frequency of MeshCentral and chat-source scans. |

These values are constants in the implementation rather than configuration fields exposed by `LogStreamingRunManager`.

## Failure Handling And Recovery

- **No credential:** The worker remains alive and polls for a usable key. It does not attempt unauthenticated streaming.
- **Initial connection failure:** The worker retries indefinitely at five-second intervals.
- **Connection loss after startup:** The configured `async_nats` reconnect callback applies a five-second delay and emits diagnostic events. The publish path still reports errors if a publish or acknowledgment cannot complete.
- **Client NATS error:** The connection reports the failure to `LogKeyService`, allowing the broader credential-management flow to react.
- **Serialization failure:** The batch is not delivered and the error is returned through `publish`; source entries remain eligible for rollback.
- **Publish or acknowledgment failure:** The registry rolls back the read and retries on a later tick.
- **Empty source set:** No network request is made. The loop only checks whether log rotation is ready.
- **Missing optional source:** MeshCentral and chat files are discovered opportunistically. Their absence does not prevent the primary OpenFrame log source from streaming.

The implementation does not impose a terminal retry limit in this module. Consequently, an unavailable endpoint can keep the background worker retrying while preserving pending local data.

## Security And Data Boundaries

The connection uses a secure WebSocket URL and sends tenant and machine identity as headers. Credentials are used only to establish the connection and are excluded from `LogBatchMessage`. Diagnostic messages report the credential kind, not the credential value.

Read offsets are stored under the secured directory. The primary log offset and each discovered source have separate persistence locations, allowing one source to fail or rotate without conflating its position with another source.

The log payload includes machine and tenant context so the receiving service can associate entries with the correct device and organization. Organization context is omitted when it is unavailable or blank.

## Operational Considerations

1. Ensure the client can resolve and reach the server host over secure WebSockets.
2. Ensure the log key or initial enrollment key is available in the client configuration when streaming is expected to begin.
3. Preserve the secured directory across restarts so source offsets remain effective.
4. Treat repeated publish failures as a transport or endpoint problem; the module will retain source data for retry rather than acknowledging it locally.
5. Use the source file linked above when changing subjects, headers, timing constants, or offset behavior, because those values define the wire contract with the logs gateway.

## Public API Summary

| Symbol | Role |
| --- | --- |
| `LogStreamKey` | Selects and describes the log authentication credential. |
| `NatsLogConnection::new` | Creates an unconnected logs connection. |
| `NatsLogConnection::connect` | Establishes the secure NATS JetStream connection. |
| `NatsLogConnection::publish` | Serializes and publishes one acknowledged log batch. |
| `LogStreamingRunManager::new` | Resolves configuration, identity, paths, and service dependencies. |
| `LogStreamingRunManager::start` | Starts the background streaming worker. |

## Design Summary

Logging Nats Streaming favors eventual delivery and duplicate avoidance through persisted offsets and explicit commit or rollback operations. It starts with the always-available OpenFrame client log, adds tool and user-session sources as they appear, and publishes a bounded batch only after authentication and connection setup succeed. The resulting design isolates source discovery from delivery, keeps credentials out of payloads, and ensures that a transport failure does not silently discard locally read log entries.
