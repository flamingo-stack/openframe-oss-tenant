# Platform Machine Info Persistence

The Platform Machine Info Persistence module preserves the OpenFrame client's registration identity across uninstall and reinstall cycles. It stores one serialized record containing the machine identifier and client secret, with optional user and local-machine identifiers. The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs inside the repository's OpenFrame client.

Source implementation: [machine_info_persistence.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/machine_info_persistence.rs).

## Purpose and Scope

The module provides four public building blocks:

- `PersistedMachineInfo` defines the persisted registration record.
- `write` validates and saves a complete record, replacing the previous record.
- `read` loads and validates the record, distinguishing a missing store from an unreadable or corrupt store.
- `is_permission_denied` identifies operating-system permission failures anywhere in an `anyhow` error chain.

The module intentionally has a narrow responsibility. It does not register an agent with the server, generate credentials, or publish machine information. Those workflows consume this persistence boundary through the client configuration and registration services supplied by the same client library.

## Position in the Client Architecture

The module is part of the platform layer of `openframe-client-core`. It sits below installation and registration workflows and above operating-system-specific persistence mechanisms. The runtime selects the implementation at compile time using Rust target configuration.

```mermaid
flowchart LR
    Install["Installation or Reinstallation"] --> Registration["Agent Registration Workflow"]
    Registration --> Persistence["Platform Machine Info Persistence"]
    Persistence --> Windows["Windows Registry"]
    Persistence --> MacOS["macOS Preferences Plist"]
    Persistence --> Linux["Linux Protected JSON File"]
    Persistence --> Identity["Reusable Machine Identity"]
    Identity --> Registration
```

The repository consumes this functionality through the pinned `openframe_agent_lib` dependency from the OpenFrame OSS Library. The dependency is recorded at version `v0.0.5` in the repository ecosystem facts; the source file linked above is the implementation being documented.

## Data Model

`PersistedMachineInfo` is a serializable record with four fields:

| Field | Type | Required | Purpose |
|---|---|---:|---|
| `machine_id` | `String` | Yes | Registration identity reused after reinstall. |
| `client_secret` | `String` | Yes | Secret associated with the client registration. |
| `user_id` | `Option<String>` | No | Optional user association retained when available. |
| `local_machine_id` | `Option<String>` | No | Optional local machine identity. |

The optional fields use serde defaults and are omitted from newly serialized records when absent. This preserves compatibility with records written before those fields existed. The two required fields must contain non-whitespace characters.

### Secret Handling

The type implements a custom `Debug` formatter. It reports the machine identifier and optional fields but replaces the live client secret with the literal marker `<redacted>`. This prevents accidental secret disclosure through diagnostic formatting while retaining useful context for logs and troubleshooting.

The persisted record itself is serialized as a single JSON string. The storage layer protects that string using platform-specific access controls rather than exposing individual fields as independently readable values.

## Public API

### `PersistedMachineInfo`

Constructors are not defined by this module. Callers create the record, populate the registration values, and pass a reference to `write`. The type derives `Clone`, `Serialize`, and `Deserialize`, allowing it to move between registration logic and the platform store.

### `write`

`write` follows this sequence:

1. Validate `machine_id` and `client_secret` with `ensure_complete`.
2. Serialize the complete record to JSON.
3. Delegate to the target-specific writer.
4. Log successful persistence without logging the record contents.

The function overwrites the previous value. Validation occurs before any platform write so the module never intentionally stores a record that a later `read` call would reject.

### `read`

`read` wraps the target-specific `read_once` operation and returns three meaningful outcomes:

| Outcome | Meaning | Typical caller action |
|---|---|---|
| `Ok(Some(info))` | A valid persisted registration record exists. | Reuse the identity for reinstall or reauthentication. |
| `Ok(None)` | The persistence store is confirmed absent. | Treat the installation as a first install. |
| `Err(error)` | The store exists but is unreadable, incomplete, corrupt, or cannot be repaired. | Surface or handle the installation failure rather than silently creating a new identity. |

Permission-denied errors trigger a repair-and-retry path. Other errors are returned immediately, preserving the distinction between a missing store and a damaged or inaccessible store.

### `is_permission_denied`

This helper traverses the complete `anyhow::Error` chain. It returns `true` when any wrapped cause is an `std::io::Error` whose kind is `PermissionDenied`. This is important because platform operations add context around lower-level I/O errors before they reach `read`.

## Platform Storage Strategies

### Windows

Windows stores the record as the `MachineInfo` value under:

```text
HKLM\SOFTWARE\OpenFrame
```

The implementation:

- Opens the machine-wide registry hive.
- Returns `Ok(None)` when the OpenFrame key does not exist.
- Treats an existing key without `MachineInfo` as a corrupt or partial store.
- Writes one `REG_SZ` value containing the JSON record.
- Applies a protected discretionary access control list that grants full control only to Administrators and SYSTEM.

If a read is denied, the repair path opens the key with full access and reapplies the restrictive ACL before retrying. The ACL is protected from inheriting world-readable parent permissions.

### macOS

macOS stores the record under the `MachineInfo` key in:

```text
/Library/Preferences/com.openframe.client.plist
```

The implementation uses the `defaults` command for reading and writing. It first checks the plist directly so a filesystem permission failure becomes a recognizable `PermissionDenied` I/O error rather than an opaque subprocess failure.

A missing plist produces `Ok(None)`. An existing plist without `MachineInfo` is treated as corrupt or partial. After writing, the module sets the plist mode to `0600` and verifies that group and other permissions are absent. If securing the plist fails, the file is deleted instead of being left with a potentially exposed client secret.

Permission repair reapplies owner-only permissions to the plist when it exists.

### Linux

Linux stores the record in:

```text
/etc/openframe/machine.json
```

The directory is restricted to mode `0700`, and the record is restricted to mode `0600`. The writer uses a durable atomic replacement sequence:

1. Create or truncate `.machine.json.tmp` with mode `0600`.
2. Write the serialized JSON.
3. Flush the temporary file with `fsync`.
4. Rename the temporary file to `machine.json`.
5. Best-effort synchronize the directory after the rename.

If `/etc/openframe` is absent, `read` returns `Ok(None)`. If the directory exists but `machine.json` is absent, the module reports a corrupt or partial store rather than treating the machine as unregistered. Permission repair resets the directory and record modes when those paths exist.

## Read and Write Flow

```mermaid
flowchart TD
    Start["Caller Invokes Read"] --> Probe["Target-Specific Read"]
    Probe --> Missing{{"Store Missing?"}}
    Missing -->|"Yes"| Empty["Return Ok(None)"]
    Missing -->|"No"| Decode["Decode JSON and Validate Required Fields"]
    Decode --> Valid{{"Record Valid?"}}
    Valid -->|"Yes"| Found["Return Ok(Some(Info))"]
    Valid -->|"No"| Failure["Return Corrupt or Incomplete Error"]
    Probe --> Permission{{"Permission Denied?"}}
    Permission -->|"Yes"| Repair["Repair Platform Permissions"]
    Repair --> Retry["Retry Target-Specific Read"]
    Retry --> Decode
    Permission -->|"No"| Failure
```

The write path has the complementary invariant that every successfully persisted record is complete and readable by the module's own decoder.

```mermaid
sequenceDiagram
    participant Caller
    participant Persistence
    participant PlatformStore
    Caller->>Persistence: write(machine_info)
    Persistence->>Persistence: Validate required fields
    Persistence->>Persistence: Serialize JSON
    Persistence->>PlatformStore: Replace single protected record
    PlatformStore-->>Persistence: Write result
    Persistence-->>Caller: Success or contextual error
```

## Error Semantics and Recovery

The module deliberately distinguishes absence from failure:

- A missing platform store is a normal first-install condition.
- A present store with no record is a structural inconsistency and returns an error.
- Invalid JSON returns a corruption error.
- Valid JSON with an empty required field returns an incomplete-record error.
- Permission failures initiate one permission repair and one read retry.
- Failure during permission repair or after the retry is returned with context.

This behavior prevents an unreadable existing identity from being mistaken for a missing identity. That distinction helps avoid accidental duplicate registration after an uninstall or a permissions regression.

## Atomicity and Durability

Each platform provides a single-record replacement operation:

- Windows uses one registry value update.
- macOS uses one `defaults write` operation, followed by permission hardening.
- Linux writes and synchronizes a temporary file before renaming it into place.

Linux provides the strongest explicit crash-consistency sequence because the file contents are synchronized before replacement. Windows and macOS rely on their platform storage operations for the underlying replacement behavior. On macOS, a failure to harden permissions causes cleanup of the newly written plist, prioritizing secret confidentiality over retaining a record with unsafe access.

## Security Properties

The module protects both the value and its diagnostics:

- Required identity fields cannot be blank or whitespace-only.
- Debug output redacts `client_secret`.
- Windows ACLs are limited to Administrators and SYSTEM.
- macOS plist permissions are verified as owner-only.
- Linux directory and file permissions prevent ordinary users from traversing or reading the store.
- Permission repair restores restrictive permissions before retrying a read.
- A failed macOS hardening step removes the exposed file.

The module does not encrypt the client secret. Its security model depends on operating-system protected storage and access permissions, so deployments must preserve the expected privilege model for the OpenFrame client.

## Compatibility Considerations

The `user_id` and `local_machine_id` fields are optional for backward compatibility. Older records that contain only `machine_id` and `client_secret` remain readable. In contrast, `machine_id` and `client_secret` are always validated, regardless of when the record was written.

The storage location and key names are part of the reinstall contract. Changing them without a migration strategy would make an existing installation appear to have no persisted identity and could cause an unintended fresh registration.

## Testing Focus

The source file includes a dedicated test module at `machine_info_persistence_tests.rs`. Tests for this module should preserve the following invariants:

- Complete records round-trip through serialization and deserialization.
- Missing required values are rejected on both write and read.
- Optional fields may be absent without invalidating older records.
- Debug formatting never contains the client secret.
- A missing store returns `Ok(None)`.
- An existing store with a missing record is an error.
- Invalid JSON is an error.
- Permission-denied errors are detected through wrapped error chains.
- Platform writes preserve the documented permissions and atomicity behavior.

## Operational Guidance

When diagnosing reinstall behavior, inspect the platform-specific store only with administrative tools and avoid copying its contents into logs or support tickets. A missing store indicates a normal first-install path, while a present-but-unreadable or corrupt store should be investigated as a persistence or permissions problem.

The module has no network endpoints, message subjects, or external database dependencies. Its runtime boundary is the local operating system, and its primary integration point is the OpenFrame client registration lifecycle supplied by `openframe_agent_lib`.
