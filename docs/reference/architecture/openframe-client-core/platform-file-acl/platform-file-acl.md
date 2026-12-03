# Platform File Acl

## Overview

The Platform File Acl module provides Windows-specific filesystem permission helpers for the OpenFrame client. It prepares a path for modification during installation or update workflows and applies restrictive permissions to an executable after it has been written.

The module is implemented in the OpenFrame OSS Library and consumed by this repository's OpenFrame client. Its source is [`file_acl.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/file_acl.rs).

The public operations are asynchronous Rust functions:

| Operation | Purpose | Windows behavior | Non-Windows behavior |
| --- | --- | --- | --- |
| `ensure_writable` | Remove common read-only and ownership barriers before a write or replacement | Clears attributes, takes ownership recursively, and grants full control to Administrators and LocalSystem | No-op |
| `harden_executable` | Restrict access to an executable after installation or update | Removes inherited ACLs and grants full control to LocalSystem and Administrators, with read and execute access for Users | No-op |

## Role in the Client

Platform File Acl is a narrow infrastructure boundary. It does not persist state, parse configuration, or expose a network endpoint. Instead, it translates client lifecycle requirements into native Windows commands while preserving a cross-platform API surface.

```mermaid
flowchart LR
    Lifecycle["Client installation or update"] --> Writable["ensure_writable"]
    Writable --> Replace["Write or replace executable"]
    Replace --> Harden["harden_executable"]
    Harden --> Protected["Executable with controlled Windows ACLs"]
```

The module is part of the `openframe-client-core` platform layer and is supplied at runtime through the pinned `openframe_agent_lib` dependency from OpenFrame OSS Library. The tenant repository publishes the client application, while the implementation described here remains in that upstream library.

## Architecture

The implementation uses compile-time target selection. Windows builds execute native commands through Tokio's asynchronous process API. Other targets compile equivalent functions that immediately return success, allowing callers to use the same interface without platform conditionals of their own.

```mermaid
flowchart TD
    Caller["OpenFrame client caller"] --> Api["Platform File Acl API"]
    Api --> Target{"Windows target?"}
    Target -->|"Yes"| WritablePath["ensure_writable path"]
    Target -->|"Yes"| HardenPath["harden_executable path"]
    Target -->|"No"| NoOp["Return success without changing ACLs"]
    WritablePath --> NativeWrite["attrib, takeown, and icacls"]
    HardenPath --> NativeHarden["takeown and icacls"]
```

### Dependencies

The module has a small dependency footprint:

- `anyhow::Result` provides the public result type.
- `std::path::Path` represents the target path without imposing a platform-specific path format.
- `tokio::process::Command` is compiled only on Windows and runs native commands asynchronously.
- `tracing::{info, warn}` is compiled only on Windows for operational diagnostics.

The module does not call the OpenFrame API, access a database, or use NATS directly. It is normally coordinated by higher-level installation and update code in the client platform layer.

## `ensure_writable`

`ensure_writable(path: &Path) -> anyhow::Result<()>` prepares a path for writes or replacement on Windows.

### Processing Steps

1. The path is converted to a lossy string for command-line use and logged at info level.
2. `attrib -R -S -H /S /D <path>` attempts to clear read-only, system, and hidden attributes. `/S` applies the operation recursively and `/D` includes directories.
3. `takeown /F <path> /R /D Y` attempts to take ownership recursively, automatically answering yes when confirmation is required.
4. `icacls <path> /grant *S-1-5-32-544:F *S-1-5-18:F /T /C /Q` attempts to grant full control to the well-known Administrators and LocalSystem security identifiers. `/T` applies the change recursively, `/C` continues on errors, and `/Q` suppresses routine success output.
5. The function returns success after the command attempts complete.

```mermaid
sequenceDiagram
    participant Caller as Client lifecycle code
    participant ACL as Platform File Acl
    participant Attr as attrib
    participant Own as takeown
    participant Perm as icacls
    Caller->>ACL: ensure_writable(path)
    ACL->>Attr: Clear read-only, system, and hidden attributes
    Attr-->>ACL: Status or process error
    ACL->>Own: Take ownership recursively
    Own-->>ACL: Status or process error
    ACL->>Perm: Grant full control recursively
    Perm-->>ACL: Status or process error
    ACL-->>Caller: Ok(())
```

### Error Handling

The helper is best-effort. A failure to spawn a command is ignored, and a spawned command that exits unsuccessfully produces a warning rather than an error result. Consequently, `Ok(())` means that the permission-repair sequence was attempted, not that every attribute, ownership, or ACL change was applied.

Callers that require a writable path must still verify the subsequent filesystem operation. Logs identify which native operation failed and the affected path.

## `harden_executable`

`harden_executable(path: &Path) -> anyhow::Result<()>` applies a restrictive Windows ACL to an executable.

### Processing Steps

1. The path is converted to a string and logged at info level.
2. `takeown /F <path> /A` attempts to set the owner to the Administrators group.
3. `icacls <path> /inheritance:r /grant:r *S-1-5-18:(F) *S-1-5-32-544:(F) *S-1-5-32-545:(RX)` attempts to:
   - remove inherited permissions;
   - replace explicit permissions for LocalSystem with full control;
   - replace explicit permissions for Administrators with full control; and
   - give Users read and execute access only.
4. The function returns success after the command attempts complete.

```mermaid
flowchart TD
    Start["Executable path"] --> Owner["Set Administrators as owner"]
    Owner --> Inheritance["Remove inherited permissions"]
    Inheritance --> System["LocalSystem: full control"]
    System --> Admin["Administrators: full control"]
    Admin --> Users["Users: read and execute"]
    Users --> Result["Return operation result"]
```

### Security Intent

Hardening separates the ability to run the client from the ability to modify it. Standard Users can execute the binary but cannot write it under the intended ACL. LocalSystem and Administrators retain full control for service operation, maintenance, and upgrades. Removing inherited permissions reduces the chance that a permissive parent directory silently reintroduces write access.

As with `ensure_writable`, the implementation logs nonzero command statuses as warnings and does not convert them into an `Err` result. A caller should treat the helper as an attempt to establish the security boundary and validate installation or update success independently.

## Cross-Platform Behavior

On non-Windows targets, both functions are compiled as no-ops:

```rust
pub async fn ensure_writable(_path: &Path) -> anyhow::Result<()> {
    Ok(())
}

pub async fn harden_executable(_path: &Path) -> anyhow::Result<()> {
    Ok(())
}
```

This design reflects the module's scope: the ACL commands are Windows-specific, while Unix-like permission management is handled elsewhere or is not required by these operations. The API remains available on every target so shared client workflows can call it uniformly.

## Operational Considerations

### Privileges

The native commands may require elevated privileges. If the client lacks the authority to take ownership or change ACLs, the commands can fail while the Rust functions still return `Ok(())`; the warning logs and later filesystem validation are therefore important diagnostics.

### Recursive Scope

Both writable preparation and ACL granting use recursive options. Passing a directory can affect its contents, including nested files and subdirectories. Callers should pass the narrowest path that covers the intended installation or update operation.

### Path Handling

The module accepts `Path` values and converts them with `to_string_lossy()` before passing them to Windows commands. This preserves an operational string for paths that are not representable losslessly, but command behavior remains dependent on how the Windows tools interpret that resulting string.

### Idempotency

The operations are designed to be repeatable. Clearing already-cleared attributes, reapplying ownership, removing already-removed inheritance, or replacing the same explicit grants should not require persistent module state. The result is still dependent on current filesystem state and available privileges.

## Integration Flow

A typical update or installation sequence uses the module as a preparation-and-protection pair:

```mermaid
stateDiagram-v2
    [*] --> ExistingPath
    ExistingPath --> WritableAttempt: ensure_writable
    WritableAttempt --> WriteAttempt: permission repair attempted
    WriteAttempt --> HardenAttempt: executable written or replaced
    HardenAttempt --> Protected: restrictive ACL attempted
    Protected --> [*]
```

The module does not decide when an installation or update should occur. Higher-level client services own that lifecycle decision, while Platform File Acl supplies the platform-specific filesystem operations needed around it.

## Source Reference

- [OpenFrame OSS Library `file_acl.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/file_acl.rs) — implementation of `ensure_writable` and `harden_executable`.
