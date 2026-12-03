# Installed Tools Service

The Installed Tools Service is the client-side persistence service for the inventory of tools installed and managed by an OpenFrame client. It stores `InstalledTool` records as JSON in the client’s secured application directory, provides lookup and enumeration operations, and serializes mutations so concurrent asynchronous tasks cannot overwrite one another.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of this repository’s OpenFrame client. The upstream implementation is available in [installed_tools_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/installed_tools_service.rs).

## Module Scope

Installed Tools Service has a deliberately narrow responsibility:

- Establish the path to the secured installed-tool registry.
- Ensure the secured directory exists during construction.
- Read all persisted `InstalledTool` records.
- Insert a new record or replace an existing record using `tool_agent_id` as the identity key.
- Update a record’s `ToolRecordState`.
- Delete a record by `tool_agent_id`.
- Persist mutations through pretty-printed JSON and an atomic write operation.

It does not download assets, execute tools, stop processes, or publish tool events. Those responsibilities remain in the surrounding client services that consume the installed-tool records.

## Position In The Client

The service belongs to the `openframe-client-core` module under the client service layer. It depends on the client’s directory abstraction, installed-tool model, and filesystem helpers.

```mermaid
flowchart LR
    ClientServices["OpenFrame Client Services"] --> InstalledTools["Installed Tools Service"]
    InstalledTools --> DirectoryManager["Directory Manager"]
    InstalledTools --> ToolModel["Installed Tool Models"]
    InstalledTools --> FileHelpers["JSON And Atomic Write Helpers"]
    InstalledTools --> Registry["secured/installed_tools.json"]
```

The runtime artifact boundary is important: this repository consumes the implementation from OpenFrame OSS Library at the pinned Maven and Cargo dependency levels recorded for the tenant. The Rust client implementation is sourced from the upstream `openframe_agent_lib` codebase rather than being redefined locally in the tenant repository.

## Construction And Storage Location

`InstalledToolsService::new` receives a `DirectoryManager` and derives the registry path by appending `installed_tools.json` to `DirectoryManager::secured_dir()`:

```text
secured directory / installed_tools.json
```

Before returning the service, construction calls `DirectoryManager::ensure_directories()`. A failure to create or validate the secured directory is returned with the context `Failed to ensure secured directory exists`.

The service stores two fields:

| Field | Role |
| --- | --- |
| `file_path` | Absolute or directory-manager-derived path to the installed-tool JSON registry. |
| `writer` | Shared asynchronous mutex used to serialize every mutation. |

The service is cloneable. Clones share the same `Arc<Mutex<()>>`, so mutation serialization remains effective when multiple client components hold a clone of the service.

## Data Model

The service persists a JSON array of `InstalledTool` values. The record model and state enum are provided by the client model layer:

- `InstalledTool` contains the persisted identity and installation information for a managed tool.
- `tool_agent_id` is the logical identity used for replacement, lookup, state updates, and deletion.
- `ToolRecordState` represents the lifecycle state recorded for a tool.
- Related installed-tool model helpers include `Installation`, `InstalledAsset`, `executable_path`, `is_gui_app`, `is_service`, and `is_standard`.

The service treats `InstalledTool` as an opaque model during persistence. It does not derive or normalize the model’s fields; serialization and deserialization are delegated to `serde_json` and the model’s serde implementation.

## Public Operations

### `new`

Creates a service instance, derives the secured registry path, ensures the required directory structure exists, and initializes the shared writer mutex.

### `save`

Saves one `InstalledTool` record using upsert semantics:

1. Acquires the writer mutex.
2. Loads the current registry with `get_all`.
3. Searches for a record whose `tool_agent_id` matches the incoming record.
4. Replaces the matching record when one exists.
5. Appends the record when no match exists.
6. Persists the complete resulting vector.

The operation therefore prevents duplicate records for the same `tool_agent_id`, provided all mutations use this service.

### `set_state`

Changes the `state` field for the record identified by `tool_agent_id`:

- Returns `Ok(true)` after finding, changing, and persisting a record.
- Returns `Ok(false)` when no matching record exists and leaves the file unchanged.
- Returns an error if reading or persisting the registry fails.

The method acquires the writer mutex before reading and changing the collection.

### `get_by_tool_agent_id`

Loads the registry and returns the first matching `InstalledTool` as `Some`. It returns `None` when no record has the requested identity. This is a read operation and does not acquire the writer mutex.

### `get_all`

Reads and deserializes the registry into `Vec<InstalledTool>`. If the file does not exist, the filesystem helper’s optional result is converted into an empty vector. Read or deserialization errors are returned to the caller.

### `delete_by_tool_agent_id`

Removes every record whose `tool_agent_id` equals the supplied identifier:

- Returns `Ok(true)` and persists the filtered collection when at least one record was removed.
- Returns `Ok(false)` without writing when no record matched.
- Serializes the operation through the writer mutex.

Although records are normally unique by identity because of `save`’s upsert behavior, retaining all nonmatching entries also removes pre-existing duplicate records for the requested identity.

## Persistence Flow

All mutating methods use a read-modify-write cycle. `persist` converts the complete collection to pretty-printed JSON and delegates the actual write to `atomic_write`.

```mermaid
flowchart TD
    Mutation["Save, Set State, Or Delete"] --> Lock["Acquire Writer Mutex"]
    Lock --> Read["Read JSON Registry"]
    Read --> Modify["Modify In-Memory Tool Vector"]
    Modify --> Serialize["Serialize Pretty JSON"]
    Serialize --> Atomic["Atomic Write"]
    Atomic --> Unlock["Release Mutex"]
    Read -->|"Read Or Parse Error"| Error["Return Error"]
    Atomic -->|"Write Error"| Error
```

The complete vector is rewritten for each mutation rather than updating a single JSON object in place. This keeps the file format simple and allows atomic replacement to protect the registry from partially written content.

## Concurrency Model

The service is asynchronous and uses Tokio’s mutex for mutation coordination. The writer lock covers the full read-modify-persist sequence, not merely the final write. That scope is essential: two simultaneous saves must not both read the same old vector and then overwrite each other’s changes.

Read operations do not lock the writer mutex. They may observe the file while a mutation is in progress, depending on the guarantees provided by `atomic_write` and the operating system. Because writes are atomic at the helper boundary, readers should receive either the previous complete file or the next complete file rather than a partially serialized JSON document.

The service does not maintain an in-memory cache. Every public read loads the current file, and every successful mutation persists the current complete collection.

## Process Flows

### Saving A Tool

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Store as Installed Tools Service
    participant FS as Secured JSON Registry
    Caller->>Store: save(installed tool)
    Store->>Store: Acquire writer mutex
    Store->>FS: Read current JSON array
    FS-->>Store: Existing records or empty array
    Store->>Store: Replace matching record or append new record
    Store->>FS: Atomically write serialized array
    FS-->>Store: Write result
    Store-->>Caller: Success or error
```

### Updating State

```mermaid
flowchart TD
    Start["Set State Request"] --> Find["Find By Tool Agent ID"]
    Find --> Present{{"Record Present?"}}
    Present -->|"No"| Missing["Return False"]
    Present -->|"Yes"| Change["Assign Tool Record State"]
    Change --> Write["Persist Complete Registry"]
    Write --> Done["Return True"]
```

### Deleting A Tool

```mermaid
flowchart TD
    Delete["Delete By Tool Agent ID"] --> Load["Load Complete Registry"]
    Load --> Filter["Retain Records With Other IDs"]
    Filter --> Changed{{"Collection Changed?"}}
    Changed -->|"No"| Noop["Return False Without Write"]
    Changed -->|"Yes"| Persist["Persist Filtered Registry"]
    Persist --> Success["Return True"]
```

## Error Handling

The service uses `anyhow::Result` and adds context at the boundaries where failures are most useful to diagnose:

- Directory initialization errors identify failure to ensure the secured directory exists.
- JSON serialization errors identify failure to serialize installed tools.
- Atomic write errors include the target registry path.
- File read and JSON parse errors from `read_json` propagate to the caller.

A missing registry is not treated as an error by `get_all`; it is interpreted as an empty inventory. By contrast, an existing registry that cannot be read or parsed produces an error, allowing callers to distinguish an uninitialized installation from corrupted or inaccessible state.

## File Format And Durability

The registry is a JSON array. A conceptual example is shown below; the exact fields are defined by `InstalledTool` and may evolve with the upstream model.

```json
[
  {
    "tool_agent_id": "tool-agent-identifier",
    "state": "installed"
  }
]
```

The implementation uses `serde_json::to_string_pretty`, so the file is human-readable. `atomic_write` is used instead of a direct file write, which is intended to avoid exposing a partially written registry during replacement. The service itself does not define backup, retry, quarantine, or schema migration behavior; those concerns belong to the filesystem utility layer or higher-level client services.

## Integration Boundaries

Installed Tools Service is a local state component in broader tool-management workflows:

- Tool installation and update workflows can save or update records after an operation completes.
- Tool uninstall workflows can remove records by `tool_agent_id`.
- Tool connection and tool-run workflows can read the inventory to determine which managed tools are present.
- Tool-agent update and reporting workflows can enumerate records and publish installed versions or status.
- Directory management owns the secured path and directory permissions.
- Installed-tool models define the serialized record and state values.
- Filesystem helpers provide JSON loading and atomic replacement.

These relationships describe the responsibilities exposed by the supplied component tree; the service does not itself initiate network communication or message publication.

## Operational Considerations

### Identity Consistency

All callers should use the stable `tool_agent_id` assigned to a tool agent. Changing that identifier creates a new logical record rather than updating the old one.

### Missing Records

`set_state` and `delete_by_tool_agent_id` intentionally use boolean results for normal absence. Callers should not interpret `false` as an I/O failure; it means the registry was read successfully but no matching record was found.

### Corrupt Registry

A malformed existing JSON file causes read operations and mutations that depend on `get_all` to fail. Recovery is not performed by this service. Operators and higher-level services should use the client filesystem recovery policy before retrying a mutation.

### Multi-Process Access

The mutex coordinates clones within one process. It is not a cross-process lock. If separate client processes can access the same secured registry, process-level coordination must be supplied by the surrounding client runtime or filesystem strategy.

## Testing Surface

The upstream source declares a test module at `installed_tools_service_tests.rs` under conditional test compilation. The natural test coverage for this service includes:

- Creating the secured directory and choosing `installed_tools.json`.
- Treating a missing registry as an empty collection.
- Saving new records and replacing records with the same `tool_agent_id`.
- Updating state for present and absent records.
- Deleting present and absent records.
- Preserving unrelated records during updates and deletes.
- Propagating serialization, read, and write failures.

## Summary

Installed Tools Service is the durable local registry for managed tools in the OpenFrame client. Its core design is a small JSON-backed repository with identity-based upsert and deletion, explicit state updates, atomic replacement, and asynchronous mutation serialization. By keeping storage concerns separate from installation, execution, and reporting workflows, it provides a stable shared source of installed-tool state without owning the higher-level tool lifecycle.
