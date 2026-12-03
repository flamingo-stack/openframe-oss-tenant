# Platform Machine Info Persistence

The Platform Machine Info Persistence module provides a small, platform-specific credential store for the OpenFrame client. It preserves the machine registration identity across uninstall and reinstall cycles so a reinstall can reuse the existing machine identity instead of registering a new device.

The module is implemented by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is consumed at runtime by the client in OpenFrame OSS Tenant. Its source is [machine_info_persistence.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/machine_info_persistence.rs).

## Purpose And Scope

The module owns one persisted JSON record containing the credentials required to identify a previously registered machine:

- `machine_id`: the server-side machine identity.
- `client_secret`: the credential used with that identity.
- `user_id`: an optional user association retained for compatibility.
- `local_machine_id`: an optional local identifier retained for compatibility.

It deliberately exposes a narrow read/write interface. It does not perform registration, authenticate against the server, generate credentials, or remove the record during uninstall. Those lifecycle decisions belong to the surrounding client services.

## Position In The Client

The module sits below client lifecycle and registration services as a platform abstraction. The registration flow can save credentials after successful registration and read them during a later installation. The implementation selects the operating-system store at compile time.

```mermaid
flowchart LR
    Install["Client Installation Or Registration"] --> MachineService["Machine Identity Service"]
    Reinstall["Reinstall Or Startup"] --> MachineService
    MachineService --> Persistence["Platform Machine Info Persistence"]
    Persistence --> Windows["Windows Registry"]
    Persistence --> MacOS["macOS Preferences Plist"]
    Persistence --> Linux["Linux Protected JSON File"]
    MachineService --> Auth["Registration And Authentication Flow"]
```

The current repository consumes the implementation through the `openframe_agent_lib` Cargo artifact, version `v0.0.5`. The broader OpenFrame OSS Library dependency set is pinned at `7.0.11` for the Maven libraries and includes the client implementation that supplies this module.

## Public API

### Persisted Machine Info

`PersistedMachineInfo` is a serializable record with required machine credentials and optional compatibility fields. It implements a manual `Debug` implementation: the live client secret is represented as `<redacted>` and is never emitted through ordinary debug formatting.

The optional fields use serde defaults and are omitted when absent. This allows records created before those fields existed to continue loading.

### Write

`write(machine_info)` validates the record, serializes it as JSON, and replaces the previous platform record. It rejects a record when `machine_id` or `client_secret` is empty after trimming. The function therefore prevents the store from containing a record that a later `read()` call would reject.

A successful write logs `Persisted reinstall machine_info` without logging the credential contents.

### Read

`read()` returns one of three meaningful outcomes:

| Result | Meaning | Typical caller action |
| --- | --- | --- |
| `Ok(Some(info))` | A valid persisted record was found. | Reuse the registration identity and credentials. |
| `Ok(None)` | The platform store is confirmed absent. | Treat the machine as new and proceed with fresh registration. |
| `Err(error)` | The store exists but is unreadable, incomplete, corrupt, or cannot be repaired. | Stop or surface the installation problem rather than silently creating a second identity. |

This distinction is important. A missing store is safe to interpret as a first installation, while a present but malformed store may indicate corruption or a partial write and must not be silently replaced.

### Permission Detection

`is_permission_denied(error)` walks the complete `anyhow` error chain and returns `true` when any cause is an `std::io::Error` with `PermissionDenied` kind. This allows platform-specific I/O errors wrapped with context to enter the same repair-and-retry path.

## Platform Storage

The implementation uses conditional compilation. Each supported operating system has a single record location and a platform-native or protected storage mechanism.

| Platform | Location | Record key or file | Protection and write behavior |
| --- | --- | --- | --- |
| Windows | `HKLM\\SOFTWARE\\OpenFrame` | `MachineInfo` as `REG_SZ` | The registry key DACL is restricted to Administrators and SYSTEM. |
| macOS | `/Library/Preferences/com.openframe.client.plist` | `MachineInfo` | The plist is changed to owner-only mode `0600` and verified. |
| Linux | `/etc/openframe` | `machine.json` | The directory is mode `0700`; the file is mode `0600`; writes use a synced temporary file and rename. |

### Windows Registry

Reading opens `HKLM\\SOFTWARE\\OpenFrame`. If the key does not exist, the module returns `Ok(None)`. If the key exists but does not contain `MachineInfo`, the module returns an error because the store is incomplete rather than treating it as absent.

Writing creates the key when necessary, applies a protected DACL, serializes the record, and writes the single registry value. The DACL prevents inherited world-readable access and grants full control only to Administrators and SYSTEM. A permission failure triggers ACL repair and one retry.

### macOS Preferences

The record is stored as the `MachineInfo` key in the system preferences domain `com.openframe.client`, represented by `/Library/Preferences/com.openframe.client.plist`.

The read path first checks whether the plist exists. It then probes the file with a direct open so permission failures become recognizable I/O errors. The actual value is read through the `defaults` command. A missing plist is `Ok(None)`, while an existing plist without `MachineInfo` is treated as corrupt or partial.

The write path performs one `defaults write` operation, then calls `secure_plist`. This sets mode `0600` and verifies that no group or other permissions remain. If securing the plist fails, the implementation attempts to delete it rather than leave the client secret exposed in a broadly readable file.

### Linux File Store

The Linux store is `/etc/openframe/machine.json`. A missing directory is `Ok(None)`. If the directory exists but `machine.json` does not, the module returns an error because the directory appears to contain an incomplete store.

Writes follow a crash-resistant sequence:

1. Create `/etc/openframe` and set it to mode `0700`.
2. Serialize the validated record.
3. Write the JSON to `.machine.json.tmp` with mode `0600`.
4. Flush the temporary file and call `fsync`.
5. Rename the temporary file to `machine.json`.
6. Best-effort sync the containing directory to improve rename durability.

The rename makes replacement atomic from readers' perspective. The directory and record permissions are also reset during permission repair.

## Data Flow

```mermaid
sequenceDiagram
    participant Service as Client Lifecycle Service
    participant Store as Machine Info Persistence
    participant OS as Platform Store
    Service->>Store: write(PersistedMachineInfo)
    Store->>Store: Validate required credentials
    Store->>Store: Serialize JSON
    Store->>OS: Replace single platform record
    OS-->>Store: Write result
    Store-->>Service: Success or contextual error
    Service->>Store: read()
    Store->>OS: Check and read record
    OS-->>Store: Missing, raw JSON, or I/O error
    Store->>Store: Decode and validate when present
    Store-->>Service: Some(info), None, or error
```

## Read State Model

The module distinguishes absence, valid presence, and invalid presence. This prevents an installation from accidentally registering a second machine when an existing credential store is damaged.

```mermaid
stateDiagram-v2
    [*] --> Absent
    Absent --> Valid: write valid record
    Valid --> Valid: read valid record
    Valid --> Invalid: partial, corrupt, or inaccessible store
    Invalid --> Valid: repair permissions and successful retry
    Invalid --> [*]: repair or decode failure
    Valid --> Valid: atomic replacement
```

Permission repair is attempted only when the error chain contains a permission-denied I/O error. Other failures, including invalid JSON, missing required fields, missing record values in an existing store, and failed subprocess operations, are returned directly with context.

## Validation And Compatibility

Validation is centralized in `ensure_complete` and is applied before writing and after deserialization. It requires non-empty, non-whitespace `machine_id` and `client_secret`. `user_id` and `local_machine_id` are not required and are not content-validated.

The compatibility behavior is intentional:

- Older records without `user_id` or `local_machine_id` deserialize successfully because serde supplies `None`.
- New writes omit absent optional fields.
- A record with an empty required field is never persisted and is rejected when read.
- A record with malformed JSON is reported as corrupt, not treated as missing.

## Security Properties

The persisted record contains a client secret and must be treated as sensitive state.

- Debug output redacts `client_secret`.
- Normal informational logging records only that persistence succeeded.
- Windows storage is ACL-protected for Administrators and SYSTEM.
- macOS storage is verified as owner-only after writing; a failed hardening attempt removes the file.
- Linux storage uses a private directory and private file permissions.
- Linux writes use a temporary file with restrictive permissions and an atomic rename, reducing the risk of readers observing a partially written record.
- The module does not expose the serialized JSON in logs or error messages intentionally; callers should preserve that property when adding context.

There is a small platform-specific hardening window on macOS because `defaults write` creates or updates the plist before permissions are tightened. The implementation compensates by verifying the final mode and deleting the file if hardening cannot be completed.

## Failure Handling

The following failures are significant and should remain visible to callers:

- An existing platform container without its `MachineInfo` record.
- Invalid JSON or a record with an empty required field.
- Failure to open, read, create, or replace the platform store.
- Permission repair failure or a second permission failure after repair.
- Failure to apply Windows ACLs or macOS/Linux file permissions.
- Failure to execute or complete the macOS `defaults` operation.

A permission-denied read is special-cased: the module repairs the relevant ACL or file mode and retries exactly once. It does not loop indefinitely. If the retry fails, the returned error includes that the read still failed after repair.

## Integration Guidance

Client services should use the API according to the following contract:

1. Call `read()` when determining whether an installation can reuse a prior registration.
2. Reuse the returned `PersistedMachineInfo` only when the result is `Ok(Some(...))`.
3. Treat `Ok(None)` as confirmed absence, not as proof that an unreadable store can be discarded.
4. Call `write()` only with complete registration credentials.
5. Avoid logging the record with ad hoc serialization; use the redacted `Debug` implementation where diagnostic output is required.
6. Preserve the returned error context so operators can distinguish corruption, permissions, and platform-store failures.

The related machine identity service in the client maintains its own cached identity and recovery behavior. Platform Machine Info Persistence is the durable reinstall record; it is not a replacement for the service's in-memory cache or its broader machine-ID recovery logic.

## Operational Considerations

The record is machine-wide rather than user-scoped on all supported platforms. Consequently, installation and repair operations generally require elevated privileges. The expected runtime identity must be able to read the selected store and, when necessary, repair its permissions.

Uninstall and reinstall behavior should be tested as a sequence rather than as isolated writes:

- Register and persist credentials.
- Uninstall the client while preserving the machine record according to the product lifecycle policy.
- Reinstall and verify that `read()` returns the same machine identity.
- Exercise a missing store and confirm that the result is `Ok(None)`.
- Exercise a present container with a missing record and confirm that the result is an error.
- Corrupt the JSON and confirm that it is not interpreted as an absent store.
- Remove read permission, verify repair and retry behavior, and confirm that unrecoverable permission failures remain errors.
- Verify that debug and informational logs do not contain the client secret.

## Component Summary

| Component | Responsibility |
| --- | --- |
| `PersistedMachineInfo` | Serializable reinstall identity and credential record. |
| `write` | Validate, serialize, and securely replace the platform record. |
| `read` | Load the record and distinguish absence from corruption or access failure. |
| `is_permission_denied` | Identify permission failures through nested error contexts. |
| `ensure_complete` | Enforce required credential fields on both write and read. |
| `serialize` | Convert a validated record to JSON. |
| `deserialize` | Decode JSON and validate the resulting record. |
| Platform `read_once` and `write_impl` functions | Implement Windows, macOS, and Linux storage semantics. |
| `repair_permissions` | Restore expected access controls before one read retry. |

## Source And Ownership

The implementation documented here is supplied by the OpenFrame OSS Library and assembled into the OpenFrame client consumed by OpenFrame OSS Tenant. For the authoritative implementation and platform-specific details, see [machine_info_persistence.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/machine_info_persistence.rs).