# Platform File Acl

## Overview

The Platform File Acl module provides Windows-specific filesystem permission helpers for the OpenFrame client. It exposes two asynchronous operations:

- `ensure_writable`, which attempts to remove restrictive file attributes, take ownership, and grant full control to the local Administrators group and the Local System account.
- `harden_executable`, which makes an executable administrator-managed by removing inherited permissions and granting narrowly defined access to Local System, Administrators, and Users.

The implementation is part of the `openframe_agent_lib` artifact from the OpenFrame OSS Library and is run by this repository's `clients/openframe-client` service. The source of truth is the [OpenFrame OSS Library `file_acl.rs` implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/file_acl.rs).

## Purpose And Scope

Platform File Acl isolates Windows access-control-list operations behind a small, platform-neutral API. Callers can request a writable path or a protected executable without embedding Windows command-line details in installation, update, or service-management workflows.

The module does not implement a general permission model, inspect the resulting ACL, or expose command output to callers. It reports success at the Rust API boundary after attempting the requested operations, while logging warnings when a launched Windows command exits unsuccessfully.

## Architecture Overview

The module is a leaf-level platform adapter. Its public functions accept a `Path`, invoke native Windows utilities when compiled for Windows, and become successful no-ops on other operating systems.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Acl["Platform File Acl"]
    Acl --> Writable["ensure_writable"]
    Acl --> Harden["harden_executable"]
    Writable --> Attrib["attrib"]
    Writable --> TakeownWritable["takeown"]
    Writable --> IcaclsWritable["icacls"]
    Harden --> TakeownHarden["takeown"]
    Harden --> IcaclsHarden["icacls"]
    Attrib --> Filesystem["Windows Filesystem"]
    TakeownWritable --> Filesystem
    IcaclsWritable --> Filesystem
    TakeownHarden --> Filesystem
    IcaclsHarden --> Filesystem
```

### Runtime And Build Boundaries

| Boundary | Behavior |
| --- | --- |
| Windows build | Both functions execute Windows commands through `tokio::process::Command`. |
| Non-Windows build | Both functions return `Ok(())` without touching the supplied path. |
| Command starts successfully but exits unsuccessfully | The function logs a warning and continues. |
| Command cannot be started | The error is ignored for that command and the function continues. |
| All function exits | The current implementation returns `Ok(())`. |

The operating-system split is compile-time, using `target_os = "windows"`. This keeps Windows-only command imports and behavior out of non-Windows builds while preserving the same callable interface across platforms.

## Public API

### `ensure_writable`

```text
ensure_writable(path: &Path) -> anyhow::Result<()>
```

`ensure_writable` is intended for a path that must be modified by the client, such as an installation, update, or staging location. On Windows it performs the following operations in order:

1. Logs the target path.
2. Runs `attrib -R -S -H /S /D <path>` to attempt removal of read-only, system, and hidden attributes recursively, including directories.
3. Runs `takeown /F <path> /R /D Y` to attempt to take ownership recursively and answer `Y` for prompts.
4. Runs `icacls <path> /grant *S-1-5-32-544:F *S-1-5-18:F /T /C /Q` to attempt full-control grants for the built-in Administrators group and Local System recursively.

The function does not fail its `Result` when a command returns a non-zero status. Each such condition produces a warning containing the path and the affected operation.

### `harden_executable`

```text
harden_executable(path: &Path) -> anyhow::Result<()>
```

`harden_executable` is intended to reduce the ability of non-administrative users to replace or modify an executable. On Windows it performs the following operations in order:

1. Logs that the executable is being restricted to administrator-only management.
2. Runs `takeown /F <path> /A` to attempt to assign ownership to the Administrators group.
3. Runs `icacls <path> /inheritance:r /grant:r *S-1-5-18:(F) *S-1-5-32-544:(F) *S-1-5-32-545:(RX)` to:
   - remove inherited permissions;
   - replace explicit grants for Local System with full control;
   - replace explicit grants for Administrators with full control;
   - grant Users read and execute access.

As with `ensure_writable`, command-start failures and non-zero exit statuses are handled as warnings rather than returned errors.

## Permission Flow

The two operations intentionally have different security goals. `ensure_writable` favors recoverability during maintenance, while `harden_executable` favors protection after an executable has been installed or updated.

```mermaid
flowchart TD
    Start["Windows Path"] --> Choice{{"Maintenance Or Protection?"}}
    Choice -->|"Maintenance"| Writable["ensure_writable"]
    Writable --> Clear["Clear Read-only, System, And Hidden Attributes"]
    Clear --> Own["Take Ownership Recursively"]
    Own --> Grant["Grant Full Control To Administrators And Local System"]
    Grant --> WritableDone["Writable Attempt Complete"]
    Choice -->|"Protection"| Harden["harden_executable"]
    Harden --> AdminOwner["Set Administrators As Owner"]
    AdminOwner --> RemoveInheritance["Remove Inherited Permissions"]
    RemoveInheritance --> RestrictedGrant["System And Administrators: Full Control"]
    RestrictedGrant --> UserGrant["Users: Read And Execute"]
    UserGrant --> HardenDone["Hardening Attempt Complete"]
```

## Command Interaction

The Windows implementation treats each native command as an independent best-effort step. A failure in one step does not prevent subsequent steps from being attempted.

```mermaid
sequenceDiagram
    participant Caller as OpenFrame Client Caller
    participant Acl as Platform File Acl
    participant Windows as Windows Command Utilities
    participant Fs as Windows Filesystem
    Caller->>Acl: ensure_writable(path)
    Acl->>Windows: Run attrib
    Windows->>Fs: Clear restrictive attributes
    Acl->>Windows: Run takeown
    Windows->>Fs: Take ownership recursively
    Acl->>Windows: Run icacls
    Windows->>Fs: Grant maintenance permissions
    Acl-->>Caller: Ok or warning logs
    Caller->>Acl: harden_executable(path)
    Acl->>Windows: Run takeown /A
    Windows->>Fs: Set Administrators owner
    Acl->>Windows: Run icacls
    Windows->>Fs: Remove inheritance and apply explicit grants
    Acl-->>Caller: Ok or warning logs
```

## Error Handling And Observability

The module uses `anyhow::Result<()>` as its public return type and `tracing` for Windows execution diagnostics.

- Informational logs identify the path being made writable or hardened.
- Warning logs identify a command whose process was launched but returned a failure status.
- Errors from `Command::output()` are not logged or propagated because each invocation is guarded by `if let Ok(output)`. This includes missing utilities, process-creation failures, and other launch errors.
- A successful `Ok(())` therefore means that the operation was attempted, not that every ACL or attribute change was verified.

Consumers that require a guaranteed permission state must perform independent validation or use a higher-level workflow that already verifies installation health. The module itself does not read back attributes, ownership, or ACL entries.

## Security Considerations

### Writable-Path Operation

`ensure_writable` grants full control to privileged Windows identities recursively. It should be used only with paths that the client is expected to maintain. Passing a broad directory can modify permissions for all descendants and can increase the impact of an incorrectly selected path.

### Executable Hardening

`harden_executable` removes inherited permissions and leaves ordinary Users with read and execute access. This is designed to prevent ordinary users from modifying the executable while still allowing normal execution. The function changes ownership and ACLs but does not validate that the target is an executable or that the path is within the client installation directory.

### Stable Identity References

The ACL commands use Windows well-known security identifiers rather than localized group names:

| SID | Identity | Applied access |
| --- | --- | --- |
| `S-1-5-18` | Local System | Full control in executable hardening and writable-path maintenance |
| `S-1-5-32-544` | Built-in Administrators | Full control in executable hardening and writable-path maintenance |
| `S-1-5-32-545` | Built-in Users | Read and execute during executable hardening |

## Integration With The Client Platform Layer

Platform File Acl belongs beside the client’s other platform adapters. The surrounding platform tree includes directory management, binary replacement, permission capability checks, service control, and update launchers. Those modules represent likely lifecycle contexts for ACL changes, but the supplied implementation contains no direct calls to them and no caller list was provided here.

A typical lifecycle is conceptually:

1. A client installation or update workflow identifies a target path.
2. A platform workflow makes the location writable before replacing files.
3. The binary writer or updater performs the file operation.
4. The workflow hardens the resulting executable.
5. A service or client process starts the protected binary.

Platform File Acl supplies steps 2 and 4; it does not own update coordination, process locking, service registration, rollback, or installation-directory discovery.

## Dependency And Packaging Context

The implementation uses only:

- Rust’s `std::path::Path` for path inputs.
- `anyhow` for the public result type.
- `tokio` for asynchronous process execution on Windows.
- `tracing` for informational and warning logs on Windows.
- Windows `attrib`, `takeown`, and `icacls` utilities.

In this repository, the functionality is consumed through the OpenFrame client supplied by the `openframe_agent_lib` artifact. The repository’s ecosystem metadata records that the OpenFrame OSS Library dependency is pinned to version `7.0.11` for its Maven artifacts and that the client library is supplied as the Rust agent library dependency. The source link above identifies the exact library revision represented by the provided component code.

## Operational Checklist

When integrating or troubleshooting Platform File Acl:

1. Confirm the code is running on Windows; non-Windows builds intentionally perform no filesystem changes.
2. Confirm the target path is narrow enough for the requested recursive operation.
3. Check client logs for warnings from `attrib`, `takeown`, or `icacls`.
4. Remember that a returned `Ok(())` does not prove that the ACL changed.
5. For hardening failures, independently inspect ownership, inheritance, and effective permissions before treating the executable as protected.
6. Ensure the executing process has sufficient privileges for ownership and ACL changes.

## Limitations

- There is no explicit validation that `path` exists, is a file, or is a directory.
- There is no command timeout or cancellation policy in this module.
- Native command output is not captured into diagnostics.
- Partial success is not represented in the return value.
- Non-Windows platforms do not emulate the permission behavior.
- The module does not restore a previous ACL after hardening or writable-path preparation.

## Summary

Platform File Acl is a small Windows permission adapter for the OpenFrame client. `ensure_writable` prepares a path for privileged maintenance, while `harden_executable` removes inherited access and restricts modification to Local System and Administrators while preserving execution for Users. Both operations are asynchronous, best effort, and warning-oriented: callers receive `Ok(())` even when an individual native command cannot be started or reports failure.```