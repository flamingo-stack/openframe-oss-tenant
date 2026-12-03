# Platform Machine Info Persistence

The Platform Machine Info Persistence module stores the client registration identity that must survive an uninstall and subsequent reinstall. It exposes a small platform-independent API while selecting a platform-specific protected store at compile time. The record contains the machine identity and client secret required to reuse an existing registration, with optional user and local-machine identifiers for compatibility with newer records.

The module is implemented in the OpenFrame OSS Library's Rust client and is consumed at runtime by the OpenFrame client shipped by this repository. Its source is [machine_info_persistence.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/machine_info_persistence.rs).

## Purpose And Scope

The module has four responsibilities:

- Define the serialized `PersistedMachineInfo` record.
- Validate that required registration fields are non-empty before writing or accepting a record.
- Read and overwrite one record in the operating system's protected machine-level store.
- Repair supported permission problems and retry a read once.

It is deliberately not a general-purpose configuration store. There is one logical record per machine, and the public `write` operation replaces the previous record.

## Position In The Client

Platform Machine Info Persistence sits below the client registration and machine identity services. Registration code can save credentials after a successful registration, while machine identity code can load those credentials during reinstall or recovery. The platform module owns storage format, permissions, and atomicity; callers own registration policy and lifecycle decisions.

```mermaid
flowchart LR
    Registration["Agent Registration Service"] -->|"Persist registration identity"| Persistence["Platform Machine Info Persistence"]
    MachineId["Machine ID Service"] -->|"Read reusable identity"| Persistence
    Persistence -->|"Platform-specific protected record"| Store["Windows Registry, macOS plist, or Linux file"]
    Persistence -->|"Machine ID and client secret"| Reinstall["Reinstall or Recovery Flow"]
```

The implementation is part of the `openframe_agent_lib` client artifact from OpenFrame OSS Library. In this repository's dependency graph, the OpenFrame client consumes the library at the pinned Cargo version recorded for that artifact.

## Data Model

### Persisted Machine Info

`PersistedMachineInfo` is a serializable and cloneable Rust structure with these fields:

| Field | Type | Required | Persistence behavior |
|---|---|---:|---|
| `machine_id` | `String` | Yes | Must contain non-whitespace text. |
| `client_secret` | `String` | Yes | Must contain non-whitespace text and is never emitted by `Debug`. |
| `user_id` | `Option<String>` | No | Omitted from serialized JSON when absent. Older records without it remain readable. |
| `local_machine_id` | `Option<String>` | No | Omitted from serialized JSON when absent. |

The record is encoded as JSON regardless of platform. On Windows and macOS, that JSON is stored as one registry string or preference value. On Linux, it is stored as the content of `machine.json`.

### Secret Redaction

The type implements a manual `Debug` formatter. It prints the machine ID and optional identifiers but replaces the client secret with `"<redacted>"`. This prevents routine structured logging or diagnostic output using `{:?}` from exposing the live credential.

The persistence layer does not log the serialized record. Its successful write log identifies the operation only as persisted reinstall machine information.

## Public API

### `write`

`write(machine_info: &PersistedMachineInfo) -> anyhow::Result<()>` validates the record and overwrites the platform store.

The function rejects a record when `machine_id` or `client_secret` is empty or contains only whitespace. Validation occurs before any platform write, ensuring that the module never intentionally creates a record that its own reader would reject. After the platform-specific write succeeds, it emits an informational log and returns `Ok(())`.

### `read`

`read() -> anyhow::Result<Option<PersistedMachineInfo>>` distinguishes three outcomes:

- `Ok(Some(info))`: a complete, valid registration record was found.
- `Ok(None)`: the platform store is confirmed absent, so a fresh registration can be considered.
- `Err(error)`: the store exists but is unreadable, malformed, incomplete, or could not be repaired.

A permission-denied error triggers permission repair followed by exactly one retry. Other errors are returned without repair. A second failure is wrapped with context indicating that the read still failed after repair.

### `is_permission_denied`

`is_permission_denied(error: &anyhow::Error) -> bool` scans the complete `anyhow` error chain and returns true when any cause is an `std::io::Error` whose kind is `PermissionDenied`. This is important because platform operations add contextual error layers around the underlying I/O error.

## Platform Storage

The module selects storage code with Rust conditional compilation. The logical contract is the same on each supported platform, but the storage location, access control, and atomicity mechanism differ.

| Platform | Store | Record key or file | Protection |
|---|---|---|---|
| Windows | `HKLM\\SOFTWARE\\OpenFrame` | Registry value `MachineInfo` of type string | DACL restricted to Administrators and SYSTEM. |
| macOS | `/Library/Preferences/com.openframe.client.plist` | Preference key `MachineInfo` | Plist mode tightened to owner read/write, `0600`. |
| Linux | `/etc/openframe` | `machine.json` | Directory mode `0700`, file mode `0600`. |

The store is machine-level rather than user-level so that a service installation can recover the identity independently of the interactive user account.

## Read Flow

```mermaid
flowchart TD
    Start["Caller invokes read"] --> Attempt["Read platform store"]
    Attempt --> Missing{{"Store absent?"}}
    Missing -->|"Yes"| Fresh["Return Ok(None)"]
    Missing -->|"No"| Decode["Decode JSON and validate required fields"]
    Decode --> Valid{{"Record valid?"}}
    Valid -->|"Yes"| Found["Return Ok(Some(info))"]
    Valid -->|"No"| Failure["Return contextual error"]
    Attempt --> Permission{{"Permission denied?"}}
    Permission -->|"No"| Failure
    Permission -->|"Yes"| Repair["Repair platform permissions"]
    Repair --> Retry["Retry read once"]
    Retry --> Decode
    Retry --> Failure
```

A present store with a missing record is treated differently from an absent store. For example, an existing Linux configuration directory without `machine.json`, or an existing Windows registry key without `MachineInfo`, is considered corrupt or partially written and returns an error rather than `Ok(None)`. This prevents an incomplete installation from being silently interpreted as a clean machine.

## Write Flow And Durability

```mermaid
sequenceDiagram
    participant Caller
    participant API as Persistence API
    participant Platform as Platform Store
    Caller->>API: write(machine_info)
    API->>API: Validate machine_id and client_secret
    API->>API: Serialize one JSON record
    API->>Platform: Replace existing record atomically where supported
    Platform-->>API: Success or contextual error
    API-->>Caller: Ok or Err
```

### Windows

The implementation creates or opens `HKLM\\SOFTWARE\\OpenFrame`, applies a protected DACL, serializes the record, and writes the single `MachineInfo` value. The DACL is protected from inherited permissions and grants full control only to Administrators and SYSTEM. A permission repair reopens the key with all access and reapplies the same restrictive ACL.

### macOS

The implementation writes the JSON string through the `defaults` command to the `MachineInfo` key in the system preference domain. It then changes the plist to mode `0600` and verifies that no group or other permission bits remain. If securing the plist fails, the implementation attempts to delete the plist instead of leaving the client secret in a broadly readable file.

The reader first probes the plist with a direct file open. This converts a direct permission failure into an I/O permission error that the common repair path can recognize. It then reads the preference value through `defaults`.

### Linux

The implementation creates `/etc/openframe`, sets the directory to `0700`, and writes a temporary `.machine.json.tmp` file with mode `0600`. It writes the complete JSON, calls `sync_all` on the temporary file, renames it to `machine.json`, and makes a best-effort attempt to synchronize the directory. Rename-based replacement prevents readers from observing a partially written target file.

Permission repair resets the directory to `0700` and the record file to `0600` when they exist.

## Validation And Compatibility

Validation is centralized in the private completeness check:

- `machine_id.trim()` must not be empty.
- `client_secret.trim()` must not be empty.
- `user_id` is optional and is not content-validated.
- `local_machine_id` is optional and is not content-validated.

Deserialization trims surrounding input before parsing JSON. Serde defaults allow records written before `user_id` was introduced to continue loading. Unknown or malformed JSON, missing required fields, and a present store without its record all produce errors rather than a partial object.

## Security Properties

The record contains a client secret, so confidentiality and accidental exposure are central design constraints:

- Debug output redacts `client_secret`.
- The Windows registry key is protected from inherited world-readable access.
- The macOS plist is verified as owner-only after writing, and is removed if it cannot be secured.
- The Linux directory and file are restricted to the owner and administrator-level process context through `0700` and `0600` modes.
- Writes serialize a complete record before replacing the existing value or file.
- Read repair narrows permissions; it does not weaken access controls to make the record readable.

The module does not encrypt the JSON itself. Protection relies on the operating system's machine-level access controls and the privileges required by the client service.

## Error Semantics

Callers should preserve the distinction between missing data and an unreadable store:

| Situation | Result | Recommended interpretation |
|---|---|---|
| Store does not exist | `Ok(None)` | No persisted registration was found. |
| Store exists and record is valid | `Ok(Some(info))` | Reuse the persisted registration identity. |
| Store exists but record is missing | `Err` | Investigate a partial or corrupt installation. |
| JSON is invalid | `Err` | Do not use the record; repair or re-register according to caller policy. |
| Required field is empty | `Err` | Treat the record as incomplete. |
| First read fails with permission denied | Repair, then retry | The repair must succeed and the retry must read successfully. |
| Repair or retry fails | `Err` | The persisted identity is not safely available. |

The module adds context to serialization, deserialization, registry, preference, filesystem, and permission failures. Callers can use the resulting error chain with `is_permission_denied` when they need to distinguish access failures from corruption or absence.

## Operational Considerations

- The client must have sufficient machine-level privileges to write the selected store. On Windows this includes access to the local-machine registry hive; on macOS and Linux it includes access to the system preference or configuration location.
- An administrator or system process can remove or alter the persisted record outside the client. The reader consequently validates every loaded record.
- Reinstall behavior should treat `Ok(None)` as absence only when the store itself is absent. A corrupt or partial store must remain an explicit failure so that registration identity is not accidentally replaced.
- Because `write` overwrites the previous record, callers should invoke it only after receiving registration data that is ready to become the new reinstall identity.
- The temporary Linux filename is fixed. Concurrent writers should therefore be controlled by the higher-level registration lifecycle rather than relying on this module to coordinate multiple writers.

## Relationship To Adjacent Client Components

Platform Machine Info Persistence supplies durable identity state to higher-level client services. It complements, rather than replaces, the following responsibilities in the client architecture:

- Registration services decide when to register and when to reuse credentials.
- Machine identity services expose the current machine identifier to the rest of the client.
- Configuration services manage active runtime configuration and tokens.
- Platform directory and permission utilities manage other client files and directories.
- Reinstall and uninstall flows decide whether persisted machine information should be retained.

Those components should call this module through its public `read` and `write` functions instead of depending on registry, plist, or Linux path details.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library and assembled into the OpenFrame client runtime used by this repository. Refer to the verified source file for platform-specific changes, conditional-compilation details, and the module's test module declaration: [machine_info_persistence.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/machine_info_persistence.rs).
