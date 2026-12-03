# Tool Connection Service

The Tool Connection Service is the OpenFrame client’s local persistence boundary for tool connection records. It stores the client’s known connections in a secured application directory, exposes an in-memory list view, and provides replacement and deletion operations keyed by tool agent identity.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library version `v0.0.5` and runs as part of the OpenFrame client shipped by OpenFrame OSS Tenant. The source implementation is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_service.rs).

## Purpose And Scope

The Tool Connection Service owns four responsibilities:

- Resolve the secured storage path for `tool_connections.json`.
- Load all persisted `ToolConnection` records.
- Insert or replace a record using `tool_agent_id` as the unique key.
- Remove a record by `tool_agent_id` and report whether a record was removed.

It does not discover tools, establish network sessions, publish connection messages, or install tool agents. Those concerns belong to neighboring client services. This service is deliberately a small persistence component that other services can use to retain connection state between client operations or restarts.

## Architecture Overview

The service combines a directory abstraction, a typed connection model, and filesystem helpers. The directory manager determines where secured data belongs; the service owns the file name and update policy; the filesystem helpers provide JSON parsing and atomic replacement.

```mermaid
flowchart LR
    Caller["Client Service"] --> Service["Tool Connection Service"]
    Service --> Model["Tool Connection Model"]
    Service --> Directory["Directory Manager"]
    Service --> Read["JSON Read And Quarantine Helper"]
    Service --> Write["Atomic Write Helper"]
    Directory --> Secured["Secured Application Directory"]
    Read --> File["tool_connections.json"]
    Write --> File
```

The implementation is part of the OpenFrame client core library rather than a tenant-side HTTP endpoint. Its state is local to the client process and is persisted on the client machine.

## Core Components

### Tool Connection Service

`ToolConnectionService` is a cloneable handle containing:

- `file_path`: the resolved path to the JSON persistence file.
- `writer`: an `Arc<Mutex<()>>` used to serialize mutations across cloned service handles.

The service is constructed with `new`, which ensures the directory structure exists before returning a usable service instance.

### Tool Connection Model

Each persisted record has the following fields:

| Field | Type | Role |
| --- | --- | --- |
| `tool_agent_id` | `String` | Stable identity used as the upsert and deletion key. |
| `agent_tool_id` | `String` | Tool identity associated with the agent. |
| `published` | `bool` | Indicates the publication state recorded for the connection. |

The service treats the model as an opaque serializable value. It does not validate or transform the individual fields during persistence.

### Directory Manager

`DirectoryManager` supplies the secured directory through `secured_dir()`. The service appends `tool_connections.json` to that directory and calls `ensure_directories()` during construction. This keeps path and directory policy outside the service while allowing the service to define its own file name.

### Filesystem Helpers

The service delegates file handling to two helpers:

- `read_json_or_quarantine` reads and deserializes the JSON file, returning a typed wrapper that distinguishes a missing file from a parsed file and applies the shared malformed-file quarantine behavior.
- `atomic_write` writes through a temporary file, flushes it, and atomically replaces the target. This prevents readers from observing a partially written JSON document during replacement.

## Lifecycle And State

A typical lifecycle is:

1. A client service creates `ToolConnectionService` with a `DirectoryManager`.
2. Construction ensures the secured directory exists and records the file path.
3. A read loads the current JSON list. A missing file is treated as an empty list.
4. A mutation acquires the writer mutex, reads the latest list, changes it, and persists the complete list.
5. The next process or service instance reconstructs the same path and reads the persisted list.

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> Ready: new succeeds
    Ready --> Ready: get_all
    Ready --> Ready: save
    Ready --> Ready: delete existing record
    Ready --> Ready: delete missing record
    Ready --> Failed: directory or file operation fails
    Failed --> [*]
    Ready --> [*]
```

A newly created service does not create an empty JSON file immediately. The file is created when the first successful save persists the list.

## Construction And Storage Path

`new(directory_manager)` performs the following operations:

1. Calls `secured_dir()` on the supplied directory manager.
2. Appends the literal file name `tool_connections.json`.
3. Calls `ensure_directories()` and adds context if directory creation fails.
4. Creates a shared writer mutex and returns the service.

The resulting path is intentionally not assembled from a caller-provided arbitrary file name. This gives all client callers the same storage location for tool connections while preserving platform-specific directory rules in `DirectoryManager`.

## Read Operations

### Get All

`get_all()` reads the configured file with `read_json_or_quarantine` and returns `Vec<ToolConnection>`.

The result behavior is:

- Missing file: returns an empty vector.
- Successfully parsed file: returns the parsed vector.
- File access or parsing failure that cannot be handled by the shared helper: returns an error with the file path in its context.
- A parsed wrapper with no value: defaults to an empty vector.

The returned vector is a snapshot. Modifying it does not modify persisted state until a subsequent `save` operation is performed.

## Mutation Operations

### Save

`save(connection)` implements an upsert:

1. Acquires the shared writer mutex.
2. Loads the current list.
3. Searches for an entry whose `tool_agent_id` equals the incoming record’s identifier.
4. Replaces the existing entry when a match is found.
5. Appends the incoming entry when no match is found.
6. Serializes the complete list as pretty-printed JSON.
7. Atomically writes the complete list to `tool_connections.json`.

This means repeated saves for the same `tool_agent_id` do not create duplicates. The incoming record replaces the entire prior record, including its `agent_tool_id` and `published` values.

### Delete By Tool Agent ID

`delete_by_tool_agent_id(tool_agent_id)` acquires the writer mutex, loads the current list, and removes every record whose `tool_agent_id` matches the supplied value.

It returns:

- `true` after a matching record is removed and the resulting list is persisted.
- `false` when no record matches. In that case, no write is performed.
- An error when reading, serializing, or writing fails.

The filtering operation removes all matching entries, which also repairs duplicate records that may have been introduced by older data or external modification.

## Data Flow

```mermaid
flowchart TD
    Request["Save Or Delete Request"] --> Lock["Acquire Writer Mutex"]
    Lock --> Load["Load Current JSON List"]
    Load --> Decision{{"Matching Tool Agent ID?"}}
    Decision -->|"Yes"| Change["Replace Or Remove Matching Record"]
    Decision -->|"No On Save"| Append["Append New Record"]
    Decision -->|"No On Delete"| Noop["Return False Without Writing"]
    Change --> Encode["Serialize Complete List"]
    Append --> Encode
    Encode --> Temp["Write And Flush Temporary File"]
    Temp --> Replace["Atomically Replace Target File"]
    Replace --> Success["Return Success"]
```

The service rewrites the full collection for every successful mutation rather than updating a single JSON element in place. This keeps the file format simple and lets `atomic_write` provide replacement-level durability semantics.

## Concurrency And Consistency

The `writer` mutex is shared through `Arc`, so cloned service values coordinate `save` and `delete_by_tool_agent_id` calls within the process. Each mutation reads after acquiring the mutex, ensuring that a later mutation works from the result of the preceding mutation rather than from a stale list.

`get_all()` does not acquire the writer mutex. It reads the target file directly. Because mutations use atomic replacement, readers should observe either the previous complete file or the next complete file, not a partially serialized document. The service does not, however, provide a cross-process lock or prevent another process from changing the file concurrently.

## Error Handling

The service returns `anyhow::Result` from construction, reads, and mutations. Context is added at the operation boundary so failures identify the affected action and, for file operations, the configured path.

Important failure points include:

- Secured directory creation during construction.
- Reading the existing JSON file.
- Serializing the current connection list.
- Creating, flushing, or replacing the temporary file used for persistence.

A failed mutation does not intentionally return a success result. Since persistence uses atomic replacement, a failure during the new write leaves the prior target file in place whenever the underlying filesystem operation preserves that guarantee.

## Persistence Format

The file contains a JSON array whose elements correspond to `ToolConnection` values. Conceptually, a record has this shape:

```json
[
  {
    "tool_agent_id": "agent-123",
    "agent_tool_id": "tool-456",
    "published": true
  }
]
```

The service uses pretty-printed JSON for writes. Field validation, schema migration, and business-level interpretation are outside this component’s responsibilities.

## Integration With Neighboring Client Responsibilities

The Tool Connection Service is most closely related to the client’s tool lifecycle and messaging responsibilities:

- Tool installation and uninstallation can change which tool agents exist, but this service only stores connection records.
- Tool connection processing can determine when a connection should be created or refreshed, while this service provides the durable local store.
- Tool connection message publishing can publish connection state to the broader OpenFrame system, while this service provides the local record that may be used as the source for that publication.
- Installed-tool persistence and tool operation coordination track different concerns and should not be conflated with connection records.

These responsibilities are separate even when they participate in the same tool lifecycle. The Tool Connection Service has no network client dependency and no message-subscription loop.

## Process Interaction

```mermaid
sequenceDiagram
    participant Processor as Tool Connection Processing
    participant Store as Tool Connection Service
    participant FS as Local JSON File
    participant Publisher as Connection Message Publisher
    Processor->>Store: save(connection)
    Store->>FS: read current list
    FS-->>Store: complete JSON list
    Store->>FS: atomically write updated list
    FS-->>Store: write result
    Store-->>Processor: success or error
    Processor->>Publisher: publish connection state when required
```

The diagram shows a possible collaboration boundary rather than an assertion that every save immediately publishes a message. Persistence and publication remain independently controlled operations.

## Operational Considerations

- The storage file is located under the directory manager’s secured directory, not in a repository-relative working directory.
- A missing file is a normal empty-state condition.
- Mutations replace the whole list, so unusually large connection collections increase serialization and write cost.
- The service relies on shared filesystem helper behavior for malformed JSON, temporary-file handling, flushing, and atomic replacement.
- Because the record includes a publication flag, callers should define when that flag is changed and persisted; the service does not infer publication state.
- The service has no explicit version field or migration routine. Any future schema change must preserve deserialization compatibility or introduce migration outside this implementation.

## API Summary

| API | Behavior | Persistence |
| --- | --- | --- |
| `new(directory_manager)` | Resolves the secured file path and ensures directories exist. | No file write required. |
| `get_all()` | Returns all parsed connection records, defaulting to an empty list when absent. | Read only. |
| `save(connection)` | Replaces by `tool_agent_id` or appends a new record. | Writes the complete list atomically. |
| `delete_by_tool_agent_id(tool_agent_id)` | Removes matching records and reports whether anything changed. | Writes only when a record was removed. |

## Source And Ownership

The implementation and its direct model and filesystem collaborators are provided by OpenFrame OSS Library and consumed by the OpenFrame client in OpenFrame OSS Tenant. Consult the [source implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_service.rs) for the exact Rust signatures and test module location.
