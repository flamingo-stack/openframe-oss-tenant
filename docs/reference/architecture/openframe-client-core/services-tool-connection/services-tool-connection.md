# Services Tool Connection

The Services Tool Connection module provides durable local storage for the relationship between an installed tool agent and the tool identity known by the OpenFrame client. It is implemented by the `ToolConnectionService` in the OpenFrame OSS Library and runs as part of the `openframe-client` supplied by the `openframe_agent_lib` artifact.

The service is intentionally small and focused: it initializes secured client storage, reads connection records, upserts a record by tool-agent identity, and removes a record when that tool agent is no longer available. The surrounding tool-connection processing components use this state while coordinating tool discovery, command-parameter processing, NATS publication, and tool-operation locking.

> **Source:** [Tool Connection Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_service.rs)

## Module Scope

Services Tool Connection is a persistence boundary rather than a network client. It does not itself authenticate, publish NATS messages, install tools, or launch processes. Those responsibilities belong to neighboring client services. Instead, it maintains the local record that allows the processing workflow to remember which tool-agent connections have been observed and whether each connection has been published.

The module consumes the client platform's `DirectoryManager` and filesystem helpers:

- `DirectoryManager` identifies the secured application directory and ensures required directories exist.
- `read_json_or_quarantine` reads JSON and protects the application from repeatedly using a corrupt file.
- `atomic_write` replaces the persisted file safely rather than writing a partial result directly over the existing file.
- Tokio's asynchronous mutex serializes mutations made through a cloned service instance.

## Architecture Overview

```mermaid
flowchart LR
    Manager["Tool Connection Processing Manager"] --> Service["Tool Connection Service"]
    Manager --> Installed["Installed Tools Service"]
    Manager --> Params["Tool Command Params Resolver"]
    Manager --> Publisher["Tool Connection Message Publisher"]
    Service --> Directory["Directory Manager"]
    Service --> Reader["JSON Reader and Quarantine"]
    Service --> Writer["Atomic JSON Writer"]
    Service --> Record["Tool Connection Record"]
    Publisher --> Nats["NATS Message Publisher"]
```

The service is part of the Rust client library consumed by this repository. The tenant repository packages and deploys the client as the `openframe-client` service, while the implementation shown here comes from the pinned OpenFrame OSS Library dependency.

## Data Model

The persisted record is `ToolConnection`:

| Field | Type | Meaning |
| --- | --- | --- |
| `tool_agent_id` | `String` | Stable identity of the tool agent. It is the upsert and deletion key. |
| `agent_tool_id` | `String` | Tool identity associated with the agent connection. |
| `published` | `bool` | Local publication state retained with the connection record. |

The associated message model, `ToolConnectionMessage`, contains `tool_type` and `agent_tool_id`. The message publisher uses that model when the processing workflow reports a connection to the platform. The storage service itself does not construct or publish that message; it only stores `ToolConnection` values supplied by its caller.

```mermaid
classDiagram
    class ToolConnectionService {
        -PathBuf file_path
        -Mutex writer
        +new(directory_manager) Result
        +save(connection) Result
        +get_all() Result~Vec~
        +delete_by_tool_agent_id(tool_agent_id) Result~bool~
    }
    class ToolConnection {
        +String tool_agent_id
        +String agent_tool_id
        +bool published
    }
    class ToolConnectionMessage {
        +String tool_type
        +String agent_tool_id
    }
    ToolConnectionService --> ToolConnection : stores
    ToolConnectionMessage ..> ToolConnection : related workflow data
```

## Storage Layout

`ToolConnectionService::new` derives its file path from the directory manager's secured directory:

```text
secured directory/tool_connections.json
```

Initialization performs two actions:

1. Resolve the secured directory and append `tool_connections.json`.
2. Call `ensure_directories` before returning the service.

The service stores the path in a `PathBuf` and stores a shared asynchronous mutex in an `Arc`. Because `ToolConnectionService` is cloneable, all clones share the same writer lock and coordinate writes to the same file.

The module does not expose the path as configuration and does not create a separate database. The JSON file is the complete local store for these records.

## Service Operations

### Creating The Service

`new(directory_manager)` returns a configured service or an error if the secured directory cannot be prepared. Directory preparation failures are wrapped with the context `Failed to ensure secured directory exists`, which gives callers a useful operational cause.

### Reading All Connections

`get_all()` reads the JSON file through `read_json_or_quarantine` and returns a vector of `ToolConnection` values.

Its behavior is:

- A successfully parsed file returns its records.
- A missing or unparsed result yields an empty vector through `parsed().unwrap_or_default()`.
- A filesystem or read failure returns an error with the target path in its context.
- Corrupt input is handled by the shared quarantine-aware filesystem helper rather than being silently deserialized by this service.

Reading does not acquire the writer mutex. This keeps reads lightweight, while mutation methods hold the mutex across their read-modify-write sequence.

### Saving A Connection

`save(connection)` implements an upsert keyed by `tool_agent_id`:

1. Acquire the shared writer mutex.
2. Read the current connection list.
3. Find a record with the same `tool_agent_id`.
4. Replace that record when one exists.
5. Append the new record when no match exists.
6. Serialize the complete list as pretty-printed JSON.
7. Persist the result with `atomic_write`.

The operation replaces the complete existing record on update. Consequently, the incoming `agent_tool_id` and `published` values become authoritative for that tool-agent key.

### Deleting A Connection

`delete_by_tool_agent_id(tool_agent_id)` acquires the writer mutex, loads all records, and removes every record whose `tool_agent_id` matches the supplied value.

It returns:

- `true` when at least one record was removed and the updated list was persisted.
- `false` when no record matched. In this case, no write is performed.
- An error when reading or persisting the store fails.

The predicate is applied to the entire list, so the operation removes all matching entries even though normal saves maintain one logical record per tool-agent identity.

### Persistence And Error Handling

The private `persist` operation serializes the supplied slice with `serde_json::to_string_pretty` and writes it atomically. Serialization errors are reported as `Failed to serialize tool connections to JSON`; write errors include the destination path.

This gives the service a clear failure boundary:

```mermaid
flowchart TD
    Start["Mutation Requested"] --> Lock["Acquire Shared Writer Lock"]
    Lock --> Read["Read JSON Store"]
    Read --> Valid{{"Read Successful?"}}
    Valid -->|"No"| Fail["Return Contextual Error"]
    Valid -->|"Yes"| Change["Upsert Or Remove Record"]
    Change --> Encode["Serialize Complete List"]
    Encode --> Encoded{{"Serialization Successful?"}}
    Encoded -->|"No"| Fail
    Encoded -->|"Yes"| Atomic["Atomically Write JSON"]
    Atomic --> Written{{"Write Successful?"}}
    Written -->|"No"| Fail
    Written -->|"Yes"| Done["Return Success"]
```

## Relationship To Tool Connection Processing

The `ToolConnectionProcessingManager` is the principal neighboring coordinator identified by the component structure. It owns the services needed to process connection work:

- `InstalledToolsService` supplies installed-tool state.
- `ToolCommandParamsResolver` prepares tool command parameters.
- `ToolConnectionMessagePublisher` publishes connection messages.
- `AgentConfigurationService` supplies client configuration and credentials.
- `ToolConnectionService` persists connection state.
- `ToolOps` tracks tool-operation coordination.
- `running_tools` and `wake_signals` coordinate active processing.

This separation keeps durable connection state independent from the workflow that discovers or processes connections. The manager can use the service as a local source of truth while the publisher handles transport separately.

```mermaid
sequenceDiagram
    participant Manager as Tool Connection Processing Manager
    participant Store as Tool Connection Service
    participant Tools as Installed Tools Service
    participant Publisher as Tool Connection Message Publisher
    participant Nats as NATS Message Publisher
    Manager->>Tools: Inspect installed tool state
    Manager->>Store: Read or update connection records
    Manager->>Manager: Coordinate running tools and wake signals
    Manager->>Publisher: Publish connection message when required
    Publisher->>Nats: Send message through NATS
    Manager->>Store: Save resulting connection state
```

The exact decision rules for when a connection is published are owned by the processing manager and publisher. Services Tool Connection should therefore be treated as the persistence component in that flow, not as the component that guarantees delivery.

## Consistency And Concurrency

The service uses a single `Arc<tokio::sync::Mutex<()>>` to guard `save` and `delete_by_tool_agent_id`. The lock covers both the read and the subsequent write, preventing two concurrent mutations from interleaving as follows:

- mutation A reads the old list,
- mutation B reads the same old list,
- mutation A writes its change,
- mutation B writes a version that loses mutation A.

Cloning the service does not create an independent lock. Each clone retains the same `Arc`, so clones coordinate mutations to the same file.

`get_all` does not take the writer lock. Callers that need a consistent read relative to a mutation should coordinate at a higher level or use the workflow's existing sequencing. The service guarantees serialized mutation transactions, not a general read-write lock protocol.

## Lifecycle And Operational Scenarios

### First Startup

On first startup, the secured directory is created if necessary. If `tool_connections.json` does not exist, the first read returns an empty collection, after which the first save creates the file atomically.

### Connection Update

When an existing `tool_agent_id` is saved, the record is replaced rather than duplicated. This supports updates to the associated agent-tool identifier or publication flag.

### Tool Removal

A caller can remove a connection by tool-agent identity. The boolean result allows the caller to distinguish an actual deletion from an idempotent request for a record that is already absent.

### Corrupt State

The service delegates malformed JSON handling to `read_json_or_quarantine`. The returned parsed value is treated as empty when the helper reports no parsed value. Read and filesystem failures still propagate as errors, so callers can decide whether to retry, report degraded state, or continue with an empty logical set.

### Atomic Replacement

All successful mutations rewrite the complete collection. Atomic writing reduces the chance that an interrupted process leaves a partially written JSON document visible as the current store.

## Boundaries And Non-Responsibilities

Services Tool Connection does not:

- define the `ToolConnectionMessage` transport protocol;
- open or monitor a NATS connection;
- discover installed tools;
- install, uninstall, stop, or restart tools;
- execute tool commands;
- manage agent authentication or registration;
- provide cross-device or server-side persistence;
- enforce uniqueness beyond the upsert behavior of `save`.

Those concerns remain in the surrounding client services and the platform services that consume the client artifact.

## Integration Notes For Maintainers

When changing this module, preserve the following invariants:

1. Use `tool_agent_id` consistently as the record identity key.
2. Keep mutations under the shared writer mutex from read through atomic write.
3. Preserve contextual errors so failures identify whether directory setup, reading, serialization, or writing failed.
4. Continue using the secured directory rather than a general-purpose or user-visible directory.
5. Keep writes atomic and serialize the complete list in the format expected by the shared filesystem helpers.
6. Treat publication state as persisted record data, while leaving message delivery to the publisher and processing layers.

The implementation belongs to the OpenFrame OSS Library at version `7.0.11`, which this repository consumes through the client artifact chain. Changes to the source implementation should therefore be reviewed as library behavior changes even when the deployed entry point is the tenant's `openframe-client` service.
