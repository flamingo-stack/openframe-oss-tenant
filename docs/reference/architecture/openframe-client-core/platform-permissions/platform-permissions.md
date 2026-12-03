# Platform Permissions

The Platform Permissions module provides cross-platform permission management for the OpenFrame client. It combines filesystem permission helpers with administrator or root privilege detection, elevation requests, command execution, and capability checks.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by the OpenFrame client included in OpenFrame OSS Tenant. Its source is [`permissions.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/permissions.rs).

## Purpose And Scope

Platform Permissions addresses two related concerns:

- **Path permissions:** Create, apply, verify, and inspect Unix-style permission modes, with a reduced read-only or writable interpretation on Windows and other non-Unix platforms.
- **Process privileges:** Determine whether the current process is elevated, request elevation using the host operating system, run commands after elevation, and report missing operational capabilities.

The module does not permanently change the client process identity. Its elevation helpers invoke a short privileged probe and remember that the privilege request succeeded for the lifetime of the process. Callers remain responsible for choosing the command to run and handling failures.

## Architectural Position

Platform Permissions is a low-level platform service in `openframe-client-core`. It supports installation, update, service-management, directory, logging, and command-execution paths that may need elevated access. The module is part of the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library, pinned by OpenFrame OSS Tenant at version `v0.0.5` for the Rust client library.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> Client["OpenFrame Client"]
    Client --> Permissions["Platform Permissions"]
    Permissions --> Filesystem["Filesystem Metadata And Permissions"]
    Permissions --> Unix["Unix Root And Group Checks"]
    Permissions --> Windows["Windows UAC ShellExecute"]
    Permissions --> MacOS["macOS osascript"]
    Permissions --> Linux["Linux pkexec Or sudo"]
```

## Core Types

### `Permissions`

`Permissions` is a small value object containing a public numeric `mode` field.

| Constructor or method | Responsibility |
|---|---|
| `directory()` | Creates the standard directory mode `0o755`. |
| `file()` | Creates the standard file mode `0o644`. |
| `apply(path)` | Applies the configured mode to a path on Unix, or ensures writability where supported on non-Unix systems. |
| `verify(path)` | Checks whether a path matches the configured mode, or whether its writable state is compatible on Windows. |
| `from_path(path)` | Reads the current path permissions and creates a `Permissions` value. |

On Unix, `apply` uses `std::fs::set_permissions`, and `verify` compares the path's permission bits masked to `0o777`. On Windows, numeric modes are not applied directly; the implementation uses the readonly flag to represent whether write access is needed. Other non-Unix platforms use the available fallback behavior.

### `PermissionUtils`

`PermissionUtils` is a stateless utility type for privilege and capability operations.

| Method | Responsibility |
|---|---|
| `is_admin()` | Checks the cached privilege state or detects root on Unix and elevation on Windows. |
| `ensure_admin()` | Requests administrative access using the platform-specific mechanism when needed. |
| `run_as_admin(command, args)` | Ensures administrative access and then runs the command. |
| `run_command(command, args)` | Runs a command without requesting elevation and logs its output. |
| `require_admin()` | Terminates the process with a message if it is not already elevated. |
| `has_capability(capability)` | Maps a capability to the current process's privilege and filesystem-log access. |
| `warn_missing_capabilities()` | Checks the standard capability set and logs warnings for unavailable capabilities. |

### `Capability`

`Capability` describes an operational permission needed by the client:

- `ManageServices`: requires administrative or root privileges.
- `WriteSystemDirectories`: requires administrative or root privileges.
- `ReadSystemLogs`: checks platform-specific access to system log locations or facilities.
- `WriteSystemLogs`: requires administrative or root privileges.

### `PermissionError`

The module exposes structured failures for I/O errors, invalid modes or paths, failed administrator checks, unsupported elevation, and non-zero command exit codes. `std::io::Error` is converted into `PermissionError::Io`, allowing callers to use one error type for filesystem and process operations.

## Privilege Detection And Elevation

The module uses a process-wide atomic flag, `ADMIN_PRIVILEGES_GRANTED`, to remember a successful elevation probe. The flag is checked before performing platform detection, so subsequent operations can avoid repeating the privilege request. The flag is not persisted and does not itself change the process token, user ID, or group membership.

```mermaid
flowchart TD
    Start["Privilege Operation"] --> Cached{{"Cached Privilege Granted?"}}
    Cached -->|"Yes"| Continue["Continue With Operation"]
    Cached -->|"No"| Detect["Detect Current Privilege"]
    Detect --> Elevated{{"Already Elevated?"}}
    Elevated -->|"Yes"| Continue
    Elevated -->|"No"| Request["Request Platform Elevation"]
    Request --> Result{{"Elevation Probe Succeeded?"}}
    Result -->|"Yes"| Remember["Set Process-Local Granted Flag"]
    Remember --> Continue
    Result -->|"No"| Failure["Return PermissionError"]
```

### Unix And Linux

On Unix systems, `is_admin` checks the effective user ID with `geteuid() == 0`. On Linux, `ensure_admin` first tries `pkexec` and falls back to `sudo` if the first probe fails. The probe runs `echo` and records success; it does not execute the caller's target command.

### macOS

On macOS, `ensure_admin` runs `osascript` with an AppleScript administrator prompt. A successful script status sets the process-local granted flag. A declined prompt or failed `osascript` invocation becomes a command or I/O error.

### Windows

On Windows, `is_admin` delegates to the elevation check supplied by `is_elevated`. `ensure_admin` invokes `ShellExecuteW` with the `runas` verb and checks whether the returned value indicates success. The implementation uses `cmd.exe` for the probe and records success for later operations.

### Unsupported Platforms

Platforms other than Windows, macOS, Linux, and the supported Unix paths return `ElevationRequired` or `AdminCheckFailed` rather than attempting an unknown elevation mechanism.

## Filesystem Permission Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Permissions
    participant Filesystem
    Caller->>Permissions: Create mode with directory() or file()
    Caller->>Permissions: apply(path)
    Permissions->>Filesystem: Read metadata or set permissions
    Filesystem-->>Permissions: Success or I/O error
    Permissions-->>Caller: Result
    Caller->>Permissions: verify(path)
    Permissions->>Filesystem: Read metadata
    Filesystem-->>Permissions: Permission metadata
    Permissions-->>Caller: Boolean or error
```

### Applying Modes

`Permissions::apply` behaves differently by target:

- **Unix:** Converts the numeric mode with `PermissionsExt::from_mode` and applies it directly.
- **Windows:** Does not interpret all Unix mode bits. If the configured mode requests write access and the path exists, it clears the readonly flag.
- **Other non-Unix targets:** Performs the available existence and writability handling and otherwise returns success.

The caller should ensure that the path exists when using `apply`, particularly on non-Unix platforms where the implementation only changes existing metadata.

### Verifying Modes

On Unix, verification requires an exact match between the configured mode and the path's permission bits after masking to `0o777`. On Windows, verification primarily answers whether a path that should be writable is not readonly. The fallback for other non-Unix platforms returns success after metadata access.

### Reading Existing Modes

`Permissions::from_path` reads metadata and returns the current Unix mode. On Windows, readonly paths map to `0o444` and writable paths map to `0o644`; this is a compatibility representation rather than a complete Windows ACL model.

## Command Execution Behavior

`run_command` invokes `std::process::Command` with the supplied command and argument slice. It captures output, logs non-empty standard output at info level, logs non-empty standard error at error level, and returns `CommandFailed` when the process exits unsuccessfully or without a usable exit code.

`run_as_admin` follows this sequence:

1. Use the command directly if the process-local elevation flag is set.
2. Use the command directly if `is_admin()` reports that the process is already elevated.
3. Call `ensure_admin()` for supported operating systems.
4. Run the requested command through `run_command`.

The command and arguments are passed as separate values, which avoids requiring callers to construct a shell command line. The method does not provide shell parsing, quoting, pipelines, or redirection.

## Capability Checks

`has_capability` is intentionally conservative for privileged operations. Service management, writes to system directories, and writes to system logs require `is_admin()`. System-log read access has platform-specific checks:

- **Root on Unix:** granted immediately.
- **macOS:** checks membership in the configured administrative group identifier.
- **Linux:** inspects `/var/log` metadata and accepts readable access for others, the effective user, or one of the current user's groups.
- **Windows:** requires the Windows event-log directory to exist and the process to be elevated.
- **Other platforms:** returns false.

`warn_missing_capabilities` checks all four standard capabilities and emits one warning for each unavailable capability. It does not attempt to remediate or elevate the process.

## Integration With the Client

The module is most relevant to client operations that touch protected resources:

- **Installation and initial configuration:** creating secured directories and writing protected configuration or machine state.
- **Service management:** installing, starting, stopping, or removing a system service.
- **Client and tool updates:** replacing executables, changing executable permissions, and cleaning installation locations.
- **Logging:** reading or writing system log locations and shipping collected logs.
- **Execution:** running scripts or platform commands that require administrator access.
- **Health checks:** diagnosing missing privileges and reporting remediation requirements.

These consumers are represented by neighboring platform, executor, service, logging, installation, and doctor components in the OpenFrame client core. Platform Permissions supplies the primitive checks and operations; it does not own the higher-level update, service, logging, or diagnostic workflows.

```mermaid
flowchart TD
    Operation["Client Operation"] --> Check["Check Required Capability"]
    Check --> Allowed{{"Capability Available?"}}
    Allowed -->|"Yes"| Perform["Perform Filesystem Or Process Operation"]
    Allowed -->|"No"| Elevate["Request Elevation Or Report Remediation"]
    Elevate --> Elevated{{"Elevation Successful?"}}
    Elevated -->|"Yes"| Perform
    Elevated -->|"No"| Report["Return Error Or Log Warning"]
    Perform --> Verify["Optionally Verify Result"]
```

## Platform Considerations

- Numeric permission modes are authoritative on Unix only. Do not treat the Windows mappings as an ACL or ownership model.
- The module checks effective user identity, not merely the configured login account.
- A successful probe sets an in-memory flag. It should not be interpreted as proof that every subsequent resource is accessible.
- `require_admin` exits the process instead of returning an error, so it is appropriate only at a deliberate process boundary.
- Command output is logged. Callers should avoid passing secrets or sensitive values as command arguments when using these helpers.
- Elevation prompts are user-visible on Windows, macOS, and Linux environments that provide the selected elevation tools. Headless environments may return command failures.
- Capability checks are advisory for some platform-specific resources. The final filesystem or process operation can still fail with an I/O or command error.

## Operational Failure Modes

| Situation | Observable result |
|---|---|
| Target path does not exist or metadata cannot be read | `PermissionError::Io` |
| Permission update fails | `PermissionError::Io` from `apply` |
| Current process is not elevated and the platform cannot elevate | `ElevationRequired`, `AdminCheckFailed`, or a command failure |
| User declines an elevation prompt | `PermissionError::CommandFailed` with the platform exit code where available |
| Target command cannot be started | `PermissionError::Io` |
| Target command exits unsuccessfully | `PermissionError::CommandFailed` |
| Capability is unavailable during a warning scan | Warning log; no exception or elevation attempt |

## Design Summary

Platform Permissions provides a narrow abstraction over operating-system privilege and filesystem behavior while preserving platform-specific implementation details behind conditional compilation. Its principal design boundaries are:

1. `Permissions` handles path metadata and write modes.
2. `PermissionUtils` handles privilege detection, elevation, command execution, and capability reporting.
3. `Capability` gives higher-level client services a stable vocabulary for access requirements.
4. `PermissionError` gives callers a common error surface across operating systems.

This separation lets the rest of the OpenFrame client request the access it needs without duplicating Unix, Windows, and macOS permission logic.