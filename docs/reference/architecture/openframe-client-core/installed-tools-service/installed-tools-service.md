# Installed Tools Service

The Installed Tools Service is the client-side persistence service for the installed tool inventory. It stores `InstalledTool` records in a secured JSON file, provides lookup and enumeration operations, and coordinates updates to individual records. The service is implemented in the OpenFrame OSS Library and runs as part of the OpenFrame client distributed by this repository.

Source implementation: [Installed Tools Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_tools_service.rs)

## Purpose And Responsibilities

The Installed Tools Service has four closely related responsibilities:

- **Initialize storage** by ensuring the secured client directory exists and selecting `installed_tools.json` as the persistence file.
- **Persist tool records** by inserting new records or replacing an existing record with the same `tool_agent_id`.
- **Read inventory state** by returning all records or locating one record by tool-agent identifier.
- **Mutate record state safely** by changing a record state or deleting a record while serializing writers through an asynchronous mutex.

The service is deliberately focused on local inventory persistence. It does not download tool assets, launch tools, perform installation, publish messages, or communicate directly with a remote API. Those behaviors belong to neighboring client services that consume or update the persisted inventory.

## Position In The Client

The service belongs to the Rust OpenFrame client and uses three foundational abstractions supplied by the client library:

- `InstalledTool` is the persisted domain record.
- `ToolRecordState` is the record lifecycle state that can be changed with `set_state`.
- `DirectoryManager` supplies the secured directory used for client-private data.
- `read_json` and `atomic_write` provide JSON loading and replacement-style file writes.

The service is consumed through an `Arc`-friendly, cloneable value. Cloning the service shares the same file path and writer mutex, allowing multiple asynchronous client components to use one logical inventory safely.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Service["Installed Tools Service"]
    Service --> Model["InstalledTool Records"]
    Service --> Directory["Directory Manager"]
    Directory --> Secured["Secured Client Directory"]
    Service --> ReadJson["read_json"]
    Service --> AtomicWrite["atomic_write"]
    ReadJson --> File["installed_tools.json"]
    AtomicWrite --> File
```

## Storage Model

### File Location

During construction, the service derives its storage path as follows:

```text
secured directory / installed_tools.json
```

The secured directory is obtained from `DirectoryManager::secured_dir()`. Before the service is returned, `DirectoryManager::ensure_directories()` is called. If directory creation or validation fails, construction returns an error with the context `Failed to ensure secured directory exists`.

The exact absolute path is platform- and configuration-dependent because it is owned by `DirectoryManager`. The service does not hard-code an operating-system-specific path.

### File Format

The file contains a pretty-printed JSON array of `InstalledTool` values. An absent file is treated as an empty inventory by `get_all`, assuming the underlying JSON reader returns no value rather than an error.

Conceptually, the persisted shape is:

```json
[
  {
    "tool_agent_id": "tool-agent-example",
    "state": "..."
  }
]
```

The complete record shape and the valid state values are defined by `InstalledTool` and `ToolRecordState`. The service serializes and deserializes those types rather than maintaining a second schema.

## Service Structure

`InstalledToolsService` contains two fields:

| Field | Type | Role |
| --- | --- | --- |
| `file_path` | `PathBuf` | Path to the secured `installed_tools.json` file. |
| `writer` | `Arc<Mutex<()>>` | Shared asynchronous write lock for mutating operations. |

The type derives `Clone`. Clones share the same `Arc<Mutex<()>>`, so a clone does not create an independent write domain. This is important when the service is injected into multiple tasks.

## Public Operations

### `new`

`new(directory_manager)` constructs the service and prepares its storage location.

1. Obtain the secured directory from the directory manager.
2. Append `installed_tools.json`.
3. Ensure required directories exist.
4. Create a shared writer mutex.
5. Return the initialized service.

This operation fails early if the secured directory cannot be prepared.

### `save`

`save(tool)` inserts or replaces an installed-tool record.

- The writer mutex is acquired before reading and changing the inventory.
- Matching is based exclusively on `tool_agent_id`.
- If a matching record exists, the entire existing record is replaced by the supplied `InstalledTool`.
- Otherwise, the new record is appended.
- The resulting array is serialized and persisted atomically.

Because replacement is record-wide, callers should provide a complete and current `InstalledTool` value rather than relying on `save` to merge individual fields.

### `set_state`

`set_state(tool_agent_id, state)` changes only the `state` field of a matching record.

- Returns `true` when the identifier is found and the file is successfully persisted.
- Returns `false` when no matching record exists.
- Acquires the writer mutex before reading and mutating the inventory.
- Propagates read, serialization, and write failures.

A missing record is not implicitly created. Callers that need to create an inventory entry must use `save`.

### `get_by_tool_agent_id`

`get_by_tool_agent_id(tool_id)` loads the inventory and returns the first record whose `tool_agent_id` matches the supplied identifier.

The result is `Some(InstalledTool)` for a match and `None` when no record exists. The method does not acquire the writer mutex because it does not mutate the file.

### `get_all`

`get_all()` reads and deserializes the complete inventory.

- A valid file produces a vector of `InstalledTool` records.
- A missing or empty optional JSON value produces an empty vector.
- Malformed data or an underlying file error is returned to the caller.

The method is the common read primitive used by both lookup and mutation operations.

### `delete_by_tool_agent_id`

`delete_by_tool_agent_id(tool_agent_id)` removes all records whose identifier matches the supplied value.

- The writer mutex is acquired before loading and changing the inventory.
- The method compares the vector length before and after filtering.
- If at least one record is removed, the new inventory is persisted and the method returns `true`.
- If nothing matches, the file is not rewritten and the method returns `false`.

Under normal operation `save` maintains one record per identifier, but the filtering behavior also removes duplicate matching records if they are present in an existing file.

## Read And Write Flows

### Inventory Read Flow

```mermaid
flowchart TD
    Request["Read Inventory"] --> Load["Call read_json"]
    Load --> Present{{"JSON Value Present?"}}
    Present -->|"Yes"| Decode["Deserialize InstalledTool Array"]
    Present -->|"No"| Empty["Use Empty Array"]
    Decode --> Result["Return Inventory"]
    Empty --> Result
```

### Save Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Installed Tools Service
    participant Lock as Writer Mutex
    participant File as JSON File
    Caller->>Service: save(tool)
    Service->>Lock: Acquire lock
    Service->>File: Read current inventory
    Service->>Service: Replace matching record or append record
    Service->>File: Serialize and atomic write
    File-->>Service: Write result
    Service-->>Caller: Success or error
```

### State Update And Delete Flow

```mermaid
flowchart TD
    Mutate["Mutation Request"] --> Lock["Acquire Writer Mutex"]
    Lock --> Read["Load Inventory"]
    Read --> Match{{"Matching Identifier?"}}
    Match -->|"No"| NoChange["Return false"]
    Match -->|"Yes"| Change["Update State or Remove Records"]
    Change --> Persist["Serialize and Atomic Write"]
    Persist --> Changed["Return true"]
```

## Concurrency And Consistency

All mutating methods use the same shared `Arc<Mutex<()>>`:

- `save` locks before reading and writing.
- `set_state` locks before reading and writing.
- `delete_by_tool_agent_id` locks before reading and writing.

Locking the complete read-modify-write sequence prevents two service clones from loading the same old inventory and then overwriting each other's changes. Read-only methods do not acquire this mutex, so a concurrent reader can observe the file while another task is updating it. The use of `atomic_write` is intended to keep replacement writes from exposing a partially written JSON document to readers.

The service does not implement a cross-process lock. The mutex coordinates tasks that share the service's process and shared `Arc`; external processes modifying the same file are outside the service's synchronization boundary.

## Error Handling

The service uses `anyhow::Result` and adds context at the boundaries where failures are most actionable:

- Directory preparation reports that the secured directory could not be ensured.
- JSON serialization reports that installed tools could not be serialized.
- File persistence reports the path that could not be written.
- Read and deserialization errors from `read_json` are propagated.

Boolean results represent domain outcomes, not I/O success indicators. A `false` result from `set_state` or `delete_by_tool_agent_id` means that no matching record was found; file and serialization failures still return an error.

## Operational Characteristics

- **Persistence medium:** Local JSON file.
- **Record key:** `tool_agent_id`.
- **Default inventory:** Empty vector when no optional JSON value is present.
- **Write serialization:** One asynchronous mutex shared by service clones.
- **Write strategy:** Pretty-print the complete array, then write atomically.
- **Lookup complexity:** Linear scan of the in-memory vector after loading the file.
- **Update complexity:** Linear scan followed by a full-file rewrite.
- **Delete behavior:** Removes every matching identifier and rewrites only when a match exists.

This design is appropriate for a relatively small local inventory. Every mutation rewrites the complete file, so very large inventories or high-frequency updates would increase file I/O and serialization cost.

## Lifecycle Integration

The service is one part of the OpenFrame client tool-management lifecycle:

1. A tool-management component obtains or constructs an `InstalledTool` record.
2. The record is saved through `save`, or an existing record is updated through `set_state`.
3. Runtime components can query the current inventory with `get_all` or `get_by_tool_agent_id`.
4. Uninstallation or cleanup paths can remove an entry with `delete_by_tool_agent_id`.

The service itself does not decide when a tool should be installed, updated, started, stopped, or removed. It provides the durable local state that those higher-level workflows can consult.

## Testing Considerations

The implementation declares a colocated test module in `installed_tools_service_tests.rs`. Tests for this service should verify at least the following behaviors:

- Construction creates or validates the secured storage directory.
- A missing inventory file reads as an empty vector.
- `save` appends a new identifier.
- `save` replaces an existing identifier instead of adding a duplicate.
- `set_state` updates a matching record and returns `true`.
- `set_state` returns `false` for an unknown identifier.
- `delete_by_tool_agent_id` removes a matching record and returns `true`.
- Deleting an unknown identifier returns `false` without changing the file.
- Invalid JSON and persistence failures are surfaced as errors.
- Concurrent mutations do not lose updates when they share cloned service instances.

## Design Boundaries

The following boundaries are intentional:

- **No remote synchronization:** The service does not publish inventory changes or fetch records from a server.
- **No installation semantics:** It stores records but does not interpret installation packages or assets.
- **No implicit creation during state changes:** `set_state` cannot create a missing record.
- **No schema migration layer:** Record compatibility is delegated to the serialized model types and surrounding client release logic.
- **No process-wide file locking:** Synchronization is limited to service clones within the same process.

These boundaries keep the service small and make it reusable by installation, update, connection, and uninstall workflows without coupling persistence to operational policy.
