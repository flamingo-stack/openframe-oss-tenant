# Services Installed Tools

The Services Installed Tools module provides the OpenFrame client with a durable local registry of tool agents installed on a managed machine. It stores each tool's identity, version, launch arguments, installation metadata, assets, and lifecycle state in a JSON file under the client secured directory.

The module is implemented by `InstalledToolsService` in the `openframe_agent_lib` client artifact. The tenant consumes this client functionality through the OpenFrame client runtime; the persistence implementation itself does not expose an HTTP endpoint or communicate with a remote service.

**Source:** [Installed Tools Service in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_tools_service.rs)

## Purpose And Responsibilities

The Services Installed Tools module has five responsibilities:

- Initialize the registry location and ensure its parent directories exist.
- Load all persisted installed-tool records.
- Insert a new record or replace an existing record with the same tool-agent identifier.
- Change a record's lifecycle state without replacing the rest of the record.
- Remove a record when a tool agent is uninstalled or otherwise no longer managed.

The service is intentionally small and storage-focused. Tool installation, update, connection, execution, and uninstall workflows are handled by neighboring client services. Those workflows can use this module as the local source of truth for the installed-tool inventory.

## Position In The Client Architecture

The service sits between tool-management workflows and the client filesystem. `DirectoryManager` supplies the secured directory, the installed-tool model defines the persisted records, and filesystem utilities provide JSON parsing and atomic replacement.

```mermaid
flowchart LR
    ToolWorkflows["Tool Management Workflows"] --> InstalledService["InstalledToolsService"]
    InstalledService --> ToolModel["InstalledTool Records"]
    InstalledService --> DirectoryManager["DirectoryManager"]
    InstalledService --> JsonReader["read_json"]
    InstalledService --> AtomicWriter["atomic_write"]
    DirectoryManager --> RegistryFile["secured_dir/installed_tools.json"]
    AtomicWriter --> RegistryFile
    JsonReader --> RegistryFile
```

### Consumed And Produced Artifacts

| Boundary | Type | Role |
| --- | --- | --- |
| Service input | `InstalledTool` | Complete tool-agent record to insert or replace. |
| Service input | `ToolRecordState` | Lifecycle state to assign to an existing record. |
| Service input | Tool-agent identifier | Stable key used for lookup, update, and deletion. |
| Service output | `Result<Vec<InstalledTool>>` | All records, or an empty collection when no registry exists. |
| Service output | `Result<Option<InstalledTool>>` | Matching record when present, otherwise `None`. |
| Service output | `Result<bool>` | Whether a state change or deletion found a matching record. |
| Persistent output | Pretty-printed JSON | Complete registry written to `installed_tools.json`. |

## Data Model

Each `InstalledTool` record contains the information needed to identify and operate a managed tool:

| Field | Meaning |
| --- | --- |
| `tool_agent_id` | Unique identity of the installed tool agent and the service's replacement, lookup, and deletion key. |
| `tool_id` | Product or tool definition identifier. |
| `tool_type` | Tool category or implementation type. |
| `version` | Installed version represented by the record. |
| `run_command_args` | Arguments used when launching the tool. |
| `tool_agent_id_command_args` | Arguments used to identify or address the tool agent. |
| `uninstallation_command_args` | Optional arguments used during removal. This field is omitted from JSON when absent. |
| `installation` | Installation metadata, defaulting when the field is absent in older JSON. |
| `assets` | Installed assets associated with the tool, defaulting to an empty list when absent. |
| `state` | Registry state, defaulting to `Installed` when absent. |

The supported `ToolRecordState` values are:

- `Installing`: the record exists while installation is still in progress.
- `Installed`: the default and completed-installation state.

The model defaults for `installation`, `assets`, and `state` allow the reader to deserialize records that predate those fields. The service does not perform schema migration itself; compatibility behavior is supplied by model deserialization defaults.

## Storage Layout

`InstalledToolsService::new` derives the registry path by appending `installed_tools.json` to `DirectoryManager::secured_dir()`. The resulting path is platform-dependent because the directory manager chooses the client secured-directory location.

```text
<client secured directory>/installed_tools.json
```

Construction calls `DirectoryManager::ensure_directories` before returning the service. If directory preparation fails, construction returns an error with the context `Failed to ensure secured directory exists`.

The registry is a JSON array. The service rewrites the complete array after every successful mutation rather than appending individual records. Reads of a missing file return an empty vector, so a first-run client behaves as though it has no installed tools.

## Service API

### `new`

Creates an `InstalledToolsService` from a `DirectoryManager`.

- Ensures the secured directory exists.
- Derives the registry path.
- Creates a shared asynchronous writer mutex.
- Returns an error if the directory cannot be prepared.

The service is cloneable. Clones share the same `Arc<Mutex<()>>` writer guard, which keeps mutations serialized when the service is passed to multiple asynchronous tasks.

### `save`

`save` inserts or replaces a complete `InstalledTool` record.

1. Acquires the writer mutex.
2. Reads the current registry.
3. Searches for a record with the same `tool_agent_id`.
4. Replaces the matching record, or appends the new record.
5. Serializes the full collection as pretty JSON.
6. Persists the collection atomically.

This makes `tool_agent_id` the effective primary key. A successful replacement does not create a duplicate entry.

### `set_state`

`set_state` changes only the state of an existing record.

- Returns `Ok(true)` after finding, updating, and persisting the record.
- Returns `Ok(false)` when no record has the requested `tool_agent_id`.
- Does not create a new record for an unknown identifier.
- Propagates read, serialization, and write failures.

### `get_by_tool_agent_id`

`get_by_tool_agent_id` loads the registry and returns the first record whose `tool_agent_id` matches the supplied identifier. It returns `Ok(None)` when no record matches.

### `get_all`

`get_all` deserializes the registry into `Vec<InstalledTool>`. A missing file is treated as an empty registry. Malformed JSON or an underlying filesystem error is returned as an error from the JSON utility.

This method does not acquire the writer mutex. Mutation methods call it while already holding the mutex, while read-only callers can use it without waiting for the mutation path. Consumers that require a coordinated snapshot with a concurrent mutation should establish their own higher-level synchronization.

### `delete_by_tool_agent_id`

`delete_by_tool_agent_id` removes all records whose `tool_agent_id` matches the supplied identifier.

- Acquires the writer mutex.
- Reads the current registry.
- Filters matching records out.
- Persists only when the collection changed.
- Returns `Ok(true)` when at least one record was removed.
- Returns `Ok(false)` when no record matched.

Although normal operation maintains one record per identifier, filtering rather than removing only the first match also cleans up duplicate legacy records if they exist.

## Persistence And Concurrency

Mutation operations use a single asynchronous mutex shared by cloned service instances. The lock covers the read-modify-write sequence, preventing two writers from loading the same old collection and overwriting each other's changes.

```mermaid
sequenceDiagram
    participant Caller as "Tool Workflow"
    participant Service as "InstalledToolsService"
    participant Lock as "Writer Mutex"
    participant File as "installed_tools.json"

    Caller->>Service: save or set_state or delete
    Service->>Lock: acquire
    Lock-->>Service: guard
    Service->>File: read current JSON
    File-->>Service: records
    Service->>Service: modify in memory
    Service->>File: atomic write complete JSON
    File-->>Service: write result
    Service-->>Caller: Result
    Service->>Lock: release
```

The underlying `atomic_write` utility writes to a temporary file in the target directory, flushes it, and atomically replaces the destination. On Unix, the temporary file permissions are restored to `0644` before replacement. The service therefore avoids exposing a partially serialized registry during replacement, although callers still receive errors if serialization, flushing, or replacement fails.

## Mutation Flows

### Save Or Replace

```mermaid
flowchart TD
    Start["save(tool)"] --> Acquire["Acquire writer mutex"]
    Acquire --> Read["Read registry"]
    Read --> Match{"Matching tool_agent_id?"}
    Match -->|"Yes"| Replace["Replace existing record"]
    Match -->|"No"| Append["Append new record"]
    Replace --> Serialize["Serialize complete list"]
    Append --> Serialize
    Serialize --> Write["Atomically write JSON"]
    Write --> Done["Return success or error"]
```

### State Change Or Deletion

```mermaid
flowchart TD
    Start["Mutation request"] --> Acquire["Acquire writer mutex"]
    Acquire --> Read["Read registry"]
    Read --> Find{"Matching tool_agent_id?"}
    Find -->|"No"| Missing["Return false without writing"]
    Find -->|"Yes, state change"| Update["Assign requested state"]
    Find -->|"Yes, deletion"| Remove["Remove matching records"]
    Update --> Persist["Serialize and atomically write"]
    Remove --> Persist
    Persist --> Success["Return true or error"]
```

## Error Behavior

The service uses `anyhow::Result` and adds context at the boundaries where failures are most actionable:

- Directory setup failure is reported during construction.
- JSON serialization failure is reported as failure to serialize installed tools.
- Atomic persistence failure includes the target registry path.
- JSON read and deserialization failures are propagated from `read_json`.
- A missing registry is not an error and produces an empty collection.
- A missing record during state change or deletion is not an error and produces `false`.

The service does not silently repair malformed JSON. Recovery or quarantine behavior, if required, belongs to the shared filesystem utility or a higher-level client workflow.

## Integration With Tool Lifecycle Workflows

The registry is relevant to the broader client lifecycle in the following ways:

1. A tool-installation workflow can save an `InstalledTool` in `Installing` state before or during installation.
2. After successful installation, the workflow can set the record to `Installed`.
3. Tool connection and execution workflows can query the record to obtain identity, version, assets, and command arguments.
4. Update workflows can replace the record with new version or asset metadata.
5. Uninstall workflows can delete the record after removal, or use the record's uninstall arguments while removal is in progress.
6. A client restart can reconstruct its local tool inventory by calling `get_all`.

These interactions are logical integration points exposed by the data model and API. The Services Installed Tools module itself does not launch processes, download assets, manage operating-system services, publish messages, or call a gateway.

## Operational Considerations

- **Registry location:** Resolve the actual secured directory through the client `DirectoryManager`; do not hard-code a platform path.
- **Identity:** Treat `tool_agent_id` as the stable key. Changing it creates a distinct logical record.
- **Atomicity:** Use the service mutation methods instead of editing the JSON file directly, so updates retain serialized-list and atomic-replacement guarantees.
- **Concurrent writers:** Share cloned service instances rather than constructing independent instances for the same path. The shared mutex coordinates clones, but separately constructed services do not share that in-memory lock.
- **Missing records:** A `false` result from `set_state` or `delete_by_tool_agent_id` means that no matching record existed at the time of the operation.
- **Sensitive data:** Command arguments and installation metadata are persisted locally. Callers should avoid placing secrets in fields that are not intended for secure secret storage.
- **Compatibility:** Newly added model fields should preserve suitable serde defaults when older registry files must remain readable.

## Component Summary

| Component | Responsibility |
| --- | --- |
| `InstalledToolsService` | Coordinates registry reads and mutations. |
| `new` | Establishes the secured registry path and shared writer guard. |
| `save` | Inserts or replaces a complete record by tool-agent identifier. |
| `set_state` | Updates the lifecycle state of an existing record. |
| `get_by_tool_agent_id` | Finds one record by its stable identifier. |
| `get_all` | Reads all records and maps a missing file to an empty list. |
| `delete_by_tool_agent_id` | Removes matching records and reports whether anything changed. |
| `InstalledTool` | Defines the persisted tool-agent record. |
| `ToolRecordState` | Defines `Installing` and `Installed` lifecycle states. |
| `DirectoryManager` | Supplies the secured directory and creates required directories. |
| `read_json` | Reads and deserializes the registry file. |
| `atomic_write` | Safely replaces the registry file with serialized content. |

## Source And Version Context

The implementation is sourced from the OpenFrame OSS Library client under `clients/openframe-client/src/services/installed_tools_service.rs`. In the tenant ecosystem, the client functionality is consumed from the OpenFrame client library line represented by the `openframe_agent_lib` Cargo artifact. The repository ecosystem records the OpenFrame OSS Library dependency at version `7.0.11`; the source link above identifies the exact source revision supplied for this documentation.
