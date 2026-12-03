# Tool Connection Service

The Tool Connection Service is the OpenFrame client’s local persistence boundary for tool-agent connections. It stores the relationship between a tool agent and the corresponding agent tool, together with the publication state used by the client. The service is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client and persists records as JSON in the client’s secured directory.

The service provides a deliberately small API:

- `new` initializes the secured storage location and service state.
- `save` inserts a connection or replaces the existing record for the same tool agent.
- `get_all` loads all persisted connections.
- `delete_by_tool_agent_id` removes a connection and reports whether a record was deleted.

The implementation is in the [Tool Connection Service source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_connection_service.rs). In this repository, the service runs as part of the `openframe-client` application and is supplied by the pinned `openframe_agent_lib` dependency.

## Purpose And Scope

Tool Connection Service centralizes local state for tool connectivity. It does not establish a network connection, publish a message, install a tool, or perform authorization. Instead, it provides durable state that other client services can read and update while coordinating tool-agent lifecycle operations.

A persisted connection contains three fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `tool_agent_id` | `String` | Stable identifier of the tool agent. It is the upsert and deletion key. |
| `agent_tool_id` | `String` | Identifier of the associated agent tool. |
| `published` | `bool` | Whether the connection has been published or otherwise marked as visible to the surrounding system. |

The service owns the file format and serialization boundary. Callers work with `ToolConnection` values rather than manipulating paths or JSON directly.

## Module Architecture

Tool Connection Service is a small stateful service built from four responsibilities: path resolution, in-memory coordination, JSON loading, and atomic persistence.

```mermaid
flowchart LR
    ClientServices["OpenFrame Client Services"] --> ToolService["Tool Connection Service"]
    ToolService --> ConnectionModel["ToolConnection Model"]
    ToolService --> DirectoryManager["DirectoryManager"]
    ToolService --> JsonReader["read_json_or_quarantine"]
    ToolService --> AtomicWriter["atomic_write"]
    DirectoryManager --> SecuredDir["Secured Directory"]
    AtomicWriter --> ConnectionsFile["tool_connections.json"]
    JsonReader --> ConnectionsFile
```

### Service State

`ToolConnectionService` contains two fields:

- `file_path: PathBuf` identifies the JSON file used by the service.
- `writer: Arc<Mutex<()>>` serializes mutations across cloned service instances and asynchronous tasks.

The service derives `Clone`, so multiple components can hold a handle to the same logical store. The shared mutex is reference-counted, which preserves mutation serialization when those handles are cloned.

### Storage Location

`new` obtains the secured directory from `DirectoryManager`, appends `tool_connections.json`, and calls `ensure_directories` before returning the service. Directory initialization therefore happens at construction time rather than being deferred until the first write.

The service does not expose the path as part of its public API. This keeps storage layout as an implementation detail and lets the directory abstraction control platform-specific locations.

## Data Model And File Format

The file contains a JSON array of `ToolConnection` values. A conceptual record has the following shape:

```json
{
  "tool_agent_id": "tool-agent-identifier",
  "agent_tool_id": "agent-tool-identifier",
  "published": true
}
```

The complete file is serialized with pretty-printed JSON. The service reads the entire collection into memory, applies a change, and writes the complete collection back. There is no per-record append protocol or external database involved.

The `tool_agent_id` field is the logical primary key within the file. The implementation assumes that one connection record exists per tool agent and enforces that invariant during `save` by replacing the first matching record instead of appending a duplicate.

## Lifecycle And Operations

### Construction

The construction flow is:

1. Receive a `DirectoryManager`.
2. Resolve its secured directory.
3. Append `tool_connections.json`.
4. Ensure the required directory structure exists.
5. Create a shared asynchronous writer lock.
6. Return the service handle.

If directory preparation fails, construction returns an error with context indicating that the secured directory could not be ensured.

### Loading Connections

`get_all` calls `read_json_or_quarantine` for the configured path. The result is interpreted as follows:

- A valid file produces its parsed vector.
- A missing file produces an empty vector through `unwrap_or_default`.
- A malformed file is handled by the shared file utility’s quarantine behavior and is surfaced through the returned result when parsing cannot complete.
- A read failure is enriched with the path of the connection file.

This makes first use safe: a client without a connection file observes an empty collection rather than a missing-file failure.

### Saving A Connection

`save` implements an asynchronous upsert:

1. Acquire the shared writer mutex.
2. Load the current collection with `get_all`.
3. Find the first record whose `tool_agent_id` matches the incoming connection.
4. Replace that record when found.
5. Append the incoming record when no match exists.
6. Serialize and persist the resulting collection.

The lock covers the read-modify-write sequence, not only the final write. This prevents two concurrent saves from loading the same old collection and overwriting each other’s changes.

### Deleting A Connection

`delete_by_tool_agent_id` also acquires the writer mutex before loading the collection. It removes every record with the requested identifier using `retain`.

The method returns:

- `true` when at least one record was removed and the updated collection was persisted.
- `false` when no matching record existed, in which case no write is performed.

Deletion is therefore idempotent from a caller’s perspective. Repeating a deletion after the first successful deletion returns `false` rather than producing an additional state change.

### Persisting The Collection

The private `persist` method:

1. Serializes the collection using `serde_json::to_string_pretty`.
2. Writes the serialized bytes through `atomic_write`.
3. Adds the target path to serialization and write errors.

The atomic writer creates a temporary file in the destination directory, writes and flushes its contents, and atomically replaces the target. This reduces the risk of leaving a partially written `tool_connections.json` after interruption or process failure.

## Read And Write Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Store as Tool Connection Service
    participant Reader as JSON Reader
    participant Writer as Atomic Writer
    participant File as Connection File
    Caller->>Store: save(connection)
    Store->>Store: Lock writer
    Store->>Reader: Read current collection
    Reader->>File: Load tool_connections.json
    File-->>Reader: JSON or missing file
    Reader-->>Store: Current connections
    Store->>Store: Replace or append by tool_agent_id
    Store->>Writer: Persist complete collection
    Writer->>File: Atomic replacement
    File-->>Writer: Write result
    Writer-->>Store: Result
    Store-->>Caller: Success or contextual error
```

For a read-only operation, `get_all` skips the writer lock because it does not mutate the file. It still uses the common JSON reader so missing-file and corruption behavior remains consistent with the mutation paths.

## Concurrency And Consistency

The `Arc<Mutex<()>>` writer guard provides process-local serialization for writes made through cloned service instances. Both `save` and `delete_by_tool_agent_id` hold the guard while performing the full read-modify-write transaction.

This design provides the following guarantees within the client process:

- Concurrent saves cannot interleave their collection updates.
- A delete cannot persist an older collection over a concurrent save through another service handle.
- Each successful mutation replaces the file as one atomic write operation.
- A failed serialization or write leaves the previously persisted target in place when the underlying atomic-write operation can preserve it.

The lock is not a distributed coordination mechanism. Multiple independent processes writing the same file are outside the service’s synchronization boundary.

## Error Handling And Recovery

The service uses `anyhow::Result` and adds context at filesystem and serialization boundaries. Errors identify the operation and, where useful, the affected path:

- Construction errors identify failure to ensure the secured directory.
- Read errors identify failure to read the tool connections file.
- Serialization errors identify failure to encode the collection as JSON.
- Write errors identify failure to write the tool connections file.

Reading is delegated to `read_json_or_quarantine`, which is designed to distinguish missing data from invalid data and to quarantine corrupt JSON according to the shared filesystem utility. The service itself does not silently convert an arbitrary read failure into an empty collection; only the parsed value’s absence is defaulted after the utility returns successfully.

## Integration With Client Tool Management

Tool Connection Service is adjacent to, and complementary with, the client’s broader tool-management services:

- The tool connection model supplies the durable association being stored.
- Tool connection message publication can use stored records when communicating connection state externally.
- Tool connection processing can coordinate discovery or reconciliation and then save the resulting association.
- Installed-tools state describes installed assets, while this service records the tool-agent relationship and publication flag.
- Tool installation, update, restart, and uninstall services manage executable lifecycle; Tool Connection Service only persists connection metadata.

The separation keeps filesystem persistence independent from message transport and process management. A caller can update connection state without coupling the storage operation to a particular transport or tool lifecycle implementation.

## Process Flows

### Upsert Flow

```mermaid
flowchart TD
    Start["Receive ToolConnection"] --> Lock["Acquire Writer Lock"]
    Lock --> Read["Read Existing Collection"]
    Read --> Match{"Matching tool_agent_id?"}
    Match -->|"Yes"| Replace["Replace Existing Record"]
    Match -->|"No"| Append["Append New Record"]
    Replace --> Serialize["Serialize JSON Array"]
    Append --> Serialize
    Serialize --> Write["Atomically Replace File"]
    Write --> Result["Return Result"]
```

### Deletion Flow

```mermaid
flowchart TD
    Delete["Receive tool_agent_id"] --> Lock["Acquire Writer Lock"]
    Lock --> Read["Read Existing Collection"]
    Read --> Filter["Remove Matching Records"]
    Filter --> Changed{"Collection Changed?"}
    Changed -->|"No"| NotFound["Return false"]
    Changed -->|"Yes"| Persist["Atomically Persist Collection"]
    Persist --> Deleted["Return true"]
```

## Operational Considerations

### Missing File

A missing `tool_connections.json` is treated as an empty connection set. The first successful save creates the secured directory if necessary and writes the file.

### Duplicate Records

`save` replaces the first matching record. The service does not explicitly normalize pre-existing duplicate records with the same `tool_agent_id`; callers and migration code should not assume that a read automatically deduplicates the file. A future cleanup operation would need to define how duplicate records are resolved.

### File Permissions

The service delegates permissions and atomic replacement behavior to the shared filesystem utility. The secured directory is selected by `DirectoryManager`, while the writer controls how the target file is replaced. Consumers should use the service API rather than bypassing these abstractions.

### In-Memory Lifetime

The service does not cache the collection between calls. Each `get_all`, `save`, and delete operation reads the current file state. This avoids stale long-lived state and makes changes visible to subsequent operations in the same process.

## API Summary

| Operation | Async | Mutates State | Return Value | Key Behavior |
| --- | --- | --- | --- | --- |
| `new(directory_manager)` | No | Initializes storage directory | `ToolConnectionService` | Uses secured `tool_connections.json` path |
| `get_all()` | Yes | No | `Vec<ToolConnection>` | Missing file becomes an empty collection |
| `save(connection)` | Yes | Yes | `()` | Upserts by `tool_agent_id` |
| `delete_by_tool_agent_id(id)` | Yes | Sometimes | `bool` | `true` only when a record was removed |

## Dependency And Ownership Boundaries

Tool Connection Service belongs to the client-side service layer of the `openframe_agent_lib` artifact. Its direct implementation dependencies are intentionally narrow:

- `ToolConnection` defines the serialized domain record.
- `DirectoryManager` supplies the secured storage location and directory initialization.
- `read_json_or_quarantine` provides resilient JSON loading.
- `atomic_write` provides durable replacement of the JSON file.
- Tokio’s mutex and `Arc` provide asynchronous, process-local write coordination.
- `anyhow` and `serde_json` provide contextual errors and serialization.

These boundaries allow the service to remain platform-neutral while the directory and filesystem utilities handle platform-specific behavior.

## Testing And Maintenance Notes

The source file declares a colocated test module at `tool_connection_service_tests.rs` under the same Rust module. Changes to the file format, upsert key, corruption handling, or write ordering should be covered there.

When modifying the service, preserve these invariants unless the storage contract is intentionally being migrated:

1. The path remains inside the `DirectoryManager` secured directory.
2. Mutating operations hold the writer lock across read, modify, and persist.
3. `tool_agent_id` remains the upsert and deletion key.
4. Writes continue to use the atomic filesystem helper.
5. Errors retain operation and path context.

## Summary

Tool Connection Service is the client’s durable, concurrency-safe store for tool-agent connection metadata. It combines a secured directory path, a JSON collection model, process-local mutation locking, corruption-aware reads, and atomic writes. Its focused API lets tool-management and publication components coordinate connection state without owning filesystem details or transport behavior.
