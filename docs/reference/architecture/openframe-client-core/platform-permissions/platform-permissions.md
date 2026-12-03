# Platform Permissions

The Platform Permissions module provides cross-platform permission and privilege utilities for the OpenFrame client. It combines filesystem mode management with process privilege checks, capability checks, administrator elevation attempts, and command execution. The implementation is supplied by the `openframe_agent_lib` client library used by OpenFrame OSS Tenant.

The source of truth for this module is [`permissions.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/permissions.rs) in OpenFrame OSS Library.

## Purpose And Scope

Platform Permissions addresses two related concerns:

- **Filesystem permissions:** represent, apply, verify, and read Unix-style permission modes for files and directories.
- **Privilege management:** determine whether the process is running as root or an elevated Windows process, request elevation where supported, run commands, and report coarse-grained capabilities.

The module is platform-aware. Unix implementations use file mode bits and effective user and group IDs. Windows uses the standard read-only attribute for filesystem checks and invokes the Windows `runas` shell verb for elevation. macOS uses `osascript`, while Linux tries `pkexec` and then `sudo`.

## Architecture Overview

The module is intentionally self-contained. `Permissions` handles path-level state, while `PermissionUtils` handles process-level privilege state and operating-system integration. `Capability` provides the vocabulary used by callers to ask whether a privileged operation is available.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Permissions["Permissions"]
    Caller --> Utils["PermissionUtils"]
    Permissions --> Filesystem["Filesystem Metadata"]
    Utils --> Admin["Admin Or Root Check"]
    Utils --> Elevation["Platform Elevation"]
    Utils --> Commands["Command Execution"]
    Utils --> Capability["Capability Checks"]
    Admin --> Unix["Unix"]
    Admin --> Windows["Windows"]
    Elevation --> Linux["Linux pkexec Or sudo"]
    Elevation --> Macos["macOS osascript"]
    Elevation --> Windows
```

## Core Types

### Permissions

`Permissions` stores a single public `mode` field of type `u32`. Its constructors provide the module's standard modes:

- `Permissions::directory()` returns mode `0o755`.
- `Permissions::file()` returns mode `0o644`.

On Unix, these values are applied and verified as the complete `0o777` permission mask. The implementation does not set ownership even though the constructor documentation describes the conventional `root:admin` ownership; ownership remains the responsibility of the caller or another platform service.

On Windows and other non-Unix targets, numeric modes are only approximated. A mode with the owner-write bit set causes the module to clear a read-only attribute when the path exists. Verification checks whether a Windows path is read-only rather than comparing Unix mode bits.

### PermissionUtils

`PermissionUtils` is a stateless utility type. Its methods coordinate process privilege checks and platform commands. A process-wide `AtomicBool` records whether this process has successfully completed one of the module's elevation probes. Once set, later calls treat the process as having obtained administrator privileges.

The cached flag is an optimization and a process-local assertion. It is not a durable credential, does not survive process restart, and does not itself change the operating system identity of the current process.

### Capability

`Capability` defines four operation classes:

- `ManageServices`
- `WriteSystemDirectories`
- `ReadSystemLogs`
- `WriteSystemLogs`

The capability model is deliberately coarse. Service management, system-directory writes, and system-log writes require `is_admin()`. System-log reads use platform-specific access checks.

### PermissionError

Operations return `PermissionError` when they cannot complete. The variants distinguish I/O failures, invalid modes or paths, failed administrator checks, unsupported elevation, and non-zero command exit codes:

- `Io(io::Error)` wraps filesystem and process-launch errors.
- `InvalidMode(String)` and `InvalidPath(String)` reserve explicit validation failures.
- `AdminCheckFailed(String)` reports unsupported or failed privilege checks.
- `ElevationRequired` identifies platforms without an elevation implementation.
- `CommandFailed(i32)` carries a process exit code, using `-1` when no code is available.

`PermissionError` implements `Display`, `Error`, and conversion from `io::Error`, so callers can propagate filesystem and process-launch failures without losing their category.

## Filesystem Permission Flow

The normal path for managing a file or directory is to construct a standard permission value, apply it, and optionally verify it. Existing metadata can also be converted back into a `Permissions` value.

```mermaid
flowchart TD
    Start["Path Provided"] --> Kind{{"Standard Or Existing Mode?"}}
    Kind -->|"Standard"| Construct["Create File Or Directory Permissions"]
    Kind -->|"Existing"| Read["Read Filesystem Metadata"]
    Construct --> Apply["Apply Permissions"]
    Read --> FromPath["Build Permissions From Path"]
    Apply --> Verify["Optionally Verify"]
    FromPath --> Verify
    Verify --> Result["Return Success Or PermissionError"]
```

### Applying Permissions

`Permissions::apply` behaves as follows:

1. On Unix, convert `mode` with `PermissionsExt::from_mode`.
2. Call `fs::set_permissions` on the target path.
3. Convert any filesystem failure to `PermissionError::Io`.
4. On Windows, if the requested mode indicates writability and the path exists, clear the read-only attribute.
5. On other non-Unix targets, perform no numeric-mode operation and return success.

The non-Unix behavior means a successful result does not prove that an exact Unix-style mode exists on the target platform.

### Verifying Permissions

`Permissions::verify` first reads metadata. On Unix it compares the path's permission bits, masked with `0o777`, to `self.mode`. On Windows it returns true when the requested mode does not require writing or when the path is not read-only. Other non-Unix platforms return true after metadata is read.

### Reading Existing Permissions

`Permissions::from_path` reads metadata and creates a new value. Unix preserves the path's mode bits. Windows maps read-only paths to `0o444` and writable paths to `0o644`; unsupported non-Unix platforms use `0o644` as a default.

## Privilege And Elevation Flow

`PermissionUtils::is_admin` checks the cached elevation flag first. If the flag is not set:

- Unix checks whether the effective user ID is `0`.
- Windows delegates to `is_elevated::is_elevated()`.
- Other platforms report false.

`ensure_admin` returns immediately when the process is already privileged or the cached flag is set. Otherwise it runs a platform-specific probe that requests administrator authorization.

```mermaid
sequenceDiagram
    participant Caller
    participant Utils as PermissionUtils
    participant OS as Operating System
    participant Command as Privileged Helper
    Caller->>Utils: ensure_admin()
    Utils->>Utils: Check cached flag and current privilege
    alt Already privileged
        Utils-->>Caller: Ok
    else Needs elevation
        Utils->>OS: Request administrator authorization
        OS->>Command: Run elevation probe
        Command-->>OS: Exit status
        alt Probe succeeds
            Utils->>Utils: Set process-local granted flag
            Utils-->>Caller: Ok
        else Probe fails
            Utils-->>Caller: PermissionError
        end
    end
```

### Platform Elevation Behavior

- **Windows:** invokes `cmd.exe` through `ShellExecuteW` with the `runas` verb. A return value greater than `32` is treated as success.
- **macOS:** invokes `osascript` with an AppleScript administrator prompt that runs a harmless shell command.
- **Linux:** tries `pkexec` first, then falls back to `sudo` if the first probe fails.
- **Other platforms:** returns `PermissionError::ElevationRequired`.

The elevation probes establish that an authorization request succeeded and then set the process-local flag. They do not re-exec the OpenFrame client under a new identity. Callers should therefore validate the behavior they require after elevation, especially when a later operation depends on the current process being root or elevated.

## Running Commands

`run_command` executes a command directly with `std::process::Command`, captures output, and logs non-empty standard output at info level and standard error at error level. A zero exit status returns `Ok(())`; a non-zero status returns `PermissionError::CommandFailed`.

`run_as_admin` follows this decision path:

1. If the cached flag is set, run the command directly.
2. Otherwise, if `is_admin()` is true, run it directly.
3. Otherwise, call `ensure_admin()`.
4. If elevation succeeds on Windows, Linux, or macOS, run the command directly.
5. Return `AdminCheckFailed` on unsupported platforms.

Arguments are passed as separate argument strings, which avoids requiring callers to construct a shell command line. The command name and arguments are included in an informational log before the elevation path begins; callers should avoid passing secrets in those values.

## Capability Checks

`has_capability` maps capabilities to checks as shown below.

| Capability | Check | Main Platform Behavior |
|---|---|---|
| `ManageServices` | `is_admin()` | Requires root or administrator status |
| `WriteSystemDirectories` | `is_admin()` | Requires root or administrator status |
| `ReadSystemLogs` | `can_read_system_logs()` | Uses root, group, directory, or Windows event-log availability checks |
| `WriteSystemLogs` | `is_admin()` | Requires root or administrator status |

`warn_missing_capabilities` evaluates all four capabilities and writes a warning for each unavailable capability. It is diagnostic only; it does not request elevation and does not stop execution.

### System-Log Read Checks

The private `can_read_system_logs` implementation is platform-specific:

- On Unix, root succeeds immediately.
- On macOS, membership in group ID `80` is accepted as an administrator-group signal.
- On Linux, the module inspects `/var/log` and accepts publicly readable access, owner-readable access for the effective user, or group-readable access for one of the current user's groups.
- On Windows, the event-log directory must exist and `is_admin()` must be true.
- Other platforms return false.

The Linux check is an access heuristic based on directory metadata, not an attempt to open a particular log file. A true result therefore indicates likely access rather than guaranteed access to every system log.

## Administrative Guardrails

`require_admin` is a hard guard for command-line or startup paths. If `is_admin()` is false, it prints an instruction to run with administrator or root privileges and terminates the process with exit code `1`. It does not attempt elevation and should only be used where process termination is an intentional contract.

For reusable services and libraries, prefer `is_admin`, `has_capability`, or a fallible operation that returns `PermissionError` so the caller can decide how to recover.

## Integration With The OpenFrame Client

Platform Permissions supports client operations that may touch protected resources, including service management, installation directories, system logs, executable replacement, and privileged helper commands. The broader client library supplies the surrounding platform abstractions, while this module centralizes the low-level checks and command pathways.

A typical integration pattern is:

```mermaid
flowchart TD
    Operation["Protected Client Operation"] --> CapabilityCheck["Check Required Capability"]
    CapabilityCheck -->|"Available"| FilesystemOrCommand["Update Filesystem Or Run Command"]
    CapabilityCheck -->|"Unavailable"| Elevate["Request Elevation Or Report Failure"]
    Elevate -->|"Granted"| FilesystemOrCommand
    Elevate -->|"Denied"| Diagnostics["Log Warning Or Return PermissionError"]
    FilesystemOrCommand --> VerifyResult["Verify Result"]
    VerifyResult --> Complete["Complete Operation"]
```

The module does not define service-specific policy, ownership changes, ACLs, Windows access tokens, or persistent authorization. Those concerns remain with the caller and the operating system.

## Error Handling And Observability

Permission and process failures are explicit in the return type, while operational details are logged through `tracing`:

- Informational logs describe elevation attempts and command standard output.
- Warning logs identify missing capabilities.
- Error logs record failed elevation attempts, command standard error, and command failures.
- Filesystem and process-launch errors preserve their underlying `io::Error` through `PermissionError::Io`.

Callers should distinguish authorization denial from a missing executable, inaccessible path, or non-zero command result. Treating every error as an elevation problem can lead to repeated prompts and obscure the actual failure.

## Security Considerations

- Use `run_command` with structured arguments rather than invoking a shell interpreter unless shell behavior is explicitly required.
- Do not include tokens, passwords, or other secrets in command arguments because the command line is logged before execution.
- Treat the cached administrator flag as process-local state, not as proof that every protected operation will succeed.
- Verify permissions after applying them when an exact Unix mode is required.
- Remember that Windows and generic non-Unix implementations do not provide Unix-equivalent mode semantics.
- Avoid `require_admin` in reusable code paths because it terminates the entire process.
- Consider the result of `has_capability` advisory: access may change between the check and the operation.

## Platform Behavior Matrix

| Operation | Unix | Windows | Other Non-Unix Targets |
|---|---|---|---|
| Check administrator status | Effective user ID is root | `is_elevated` check | False |
| Apply numeric mode | Exact mode bits | Read-only approximation | No numeric operation |
| Verify mode | Exact `0o777` comparison | Writable/read-only check | Metadata read then true |
| Request elevation | Linux `pkexec` or `sudo`, macOS `osascript` | `ShellExecuteW` with `runas` | `ElevationRequired` |
| Read system-log capability | Root, groups, or `/var/log` metadata | Event-log directory plus admin | False |
| Run elevated command | Probe then direct execution | Probe then direct execution | Unsupported |

## Maintenance Notes

The module has conditional compilation branches for Unix, Windows, macOS, Linux, and unsupported targets. Changes should preserve compilation for each supported target and should be tested at the boundary between authorization probing and the operation that needs authorization. In particular, maintainers should keep the distinction between:

- checking current privileges,
- requesting authorization,
- caching a successful probe, and
- actually executing a protected operation.

That distinction is central to interpreting `ensure_admin`, `run_as_admin`, and the capability helpers correctly.
