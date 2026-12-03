# Platform Permissions

The Platform Permissions module provides the OpenFrame client with a small, cross-platform permission boundary for filesystem access, administrator detection, privilege elevation, command execution, and capability checks. It is implemented in the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs inside the OpenFrame client delivered by this repository.

The module has two closely related responsibilities:

- `Permissions` represents and applies filesystem permission modes.
- `PermissionUtils` provides process-privilege checks, elevation helpers, command execution, and higher-level capability checks.

The implementation is sourced from [OpenFrame OSS Library permissions.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/permissions.rs).

## Purpose and Scope

Platform Permissions centralizes operating-system-specific permission behavior so higher-level client services do not need to duplicate Unix, macOS, Linux, or Windows handling. It supports operations such as:

- Applying standard directory and file modes.
- Verifying the effective permissions of an existing path.
- Reading permissions from an existing path.
- Detecting whether the process has administrator or root privileges.
- Requesting elevation through the native mechanism available on the operating system.
- Running commands after privilege checks have completed.
- Checking coarse-grained capabilities needed for service management, system directories, and system logs.
- Emitting warnings when expected capabilities are unavailable.

The module is a local operating-system adapter. It does not define a remote authorization protocol, persist credentials, or grant permissions to other processes.

## Module Architecture

```mermaid
flowchart TD
    ClientRuntime["OpenFrame Client Runtime"] --> PermissionUtils["PermissionUtils"]
    ClientRuntime --> Permissions["Permissions"]
    PermissionUtils --> AdminCheck["Administrator Or Root Check"]
    PermissionUtils --> Elevation["Platform Elevation"]
    PermissionUtils --> CommandExecution["Command Execution"]
    PermissionUtils --> CapabilityChecks["Capability Checks"]
    Permissions --> FileMetadata["Filesystem Metadata"]
    AdminCheck --> Unix["Unix And Linux"]
    AdminCheck --> Windows["Windows"]
    Elevation --> UnixElevation["pkexec Or sudo"]
    Elevation --> MacElevation["osascript"]
    Elevation --> WindowsElevation["ShellExecute runas"]
    FileMetadata --> PermissionError["PermissionError"]
    CommandExecution --> PermissionError
    Elevation --> PermissionError
```

`PermissionUtils` and `Permissions` are independent entry points, but they share the same error model and are commonly used together. For example, an installation or update flow can verify a target directory with `Permissions`, then use `PermissionUtils::run_as_admin` when a system-level command is required.

## Core Types

### Permissions

`Permissions` is a cloneable value object containing a numeric `mode` field. On Unix-like systems, the mode is interpreted as the permission bits returned by filesystem metadata.

The constructors provide the module's standard defaults:

| Constructor | Mode | Intended use |
|---|---:|---|
| `Permissions::directory()` | `0o755` | Directories that must be traversable and readable by other users |
| `Permissions::file()` | `0o644` | Files that are writable by the owner and readable by other users |

The mode is applied only to the permission bits represented by the implementation. Ownership is not changed by this module, despite the constructor documentation describing the conventional `root:admin` ownership associated with these modes.

### PermissionError

Operations return `PermissionError` when they cannot complete. Its variants distinguish the main failure classes:

- `Io`: A filesystem or process I/O operation failed.
- `InvalidMode`: Reserved for invalid mode input.
- `InvalidPath`: Reserved for invalid path input.
- `AdminCheckFailed`: The platform cannot satisfy an administrator check.
- `ElevationRequired`: Elevation is required but unsupported or unavailable.
- `CommandFailed`: A child process returned a non-success status code.

The error implements `Display`, `Error`, and conversion from `std::io::Error`, allowing filesystem and process failures to be propagated with `?`.

### Capability

`Capability` is a coarse-grained enumeration of operations that may require elevated access:

| Capability | Current check |
|---|---|
| `ManageServices` | Requires administrator or root status |
| `WriteSystemDirectories` | Requires administrator or root status |
| `ReadSystemLogs` | Uses platform-specific system-log access checks |
| `WriteSystemLogs` | Requires administrator or root status |

These checks are advisory gates. They do not change operating-system ACLs, group membership, or process tokens.

## Filesystem Permission Flow

```mermaid
sequenceDiagram
    participant Caller as Client Service
    participant Model as Permissions
    participant FS as Filesystem
    participant Error as PermissionError
    Caller->>Model: Create standard file or directory mode
    Caller->>Model: apply(path) or verify(path)
    Model->>FS: Read metadata or set permissions
    alt Filesystem operation succeeds
        FS-->>Model: Metadata or success
        Model-->>Caller: Result
    else Filesystem operation fails
        FS-->>Error: I/O failure
        Error-->>Caller: Err(PermissionError::Io)
    end
```

### Applying Permissions

`Permissions::apply` behaves differently by platform:

- On Unix, it converts the numeric mode using `PermissionsExt::from_mode` and calls `fs::set_permissions`.
- On Windows, numeric Unix modes are not available. If the mode requests owner write access and the path exists, the implementation clears the read-only flag.
- On other non-Unix platforms, the operation is effectively a successful no-op after the platform-specific checks.

The method does not create a missing path. Callers must create the file or directory before applying permissions.

### Verifying Permissions

`Permissions::verify` first reads filesystem metadata:

- On Unix, it compares the existing `0o777` permission bits with `self.mode`.
- On Windows, it checks whether a path is read-only when owner write access is requested.
- On other non-Unix platforms, it returns `true` after metadata access succeeds.

Verification is therefore exact for Unix modes but intentionally simplified for platforms whose native permission model is not represented by numeric Unix modes.

### Reading Existing Permissions

`Permissions::from_path` creates a permission value from metadata:

- Unix returns the existing `0o777` mode.
- Windows maps read-only paths to `0o444` and writable paths to `0o644`.
- Other non-Unix platforms use `0o644` as a default representation.

## Administrator And Root Handling

`PermissionUtils::is_admin` first checks the process-wide `ADMIN_PRIVILEGES_GRANTED` atomic flag. If the flag is not set, it performs a platform-specific check:

- Unix checks whether the effective user ID is `0`.
- Windows delegates to `is_elevated::is_elevated()`.
- Unsupported platforms report that the process is not elevated.

The atomic flag represents a successful elevation request during the current process lifetime. It is not a replacement for the operating system's actual privilege state and is intentionally process-local.

### Elevation Strategies

```mermaid
flowchart TD
    Start["Elevation Requested"] --> Already["Already Elevated Or Granted?"]
    Already -->|"Yes"| Success["Return Success"]
    Already -->|"No"| Platform["Select Operating System"]
    Platform --> Windows["Windows"]
    Platform --> MacOS["macOS"]
    Platform --> Linux["Linux"]
    Platform --> Other["Unsupported Platform"]
    Windows --> Runas["ShellExecuteW With runas"]
    MacOS --> Osascript["osascript Administrator Prompt"]
    Linux --> Pkexec["Try pkexec"]
    Pkexec -->|"Failure"| Sudo["Try sudo"]
    Runas -->|"Success"| Success
    Osascript -->|"Success"| Success
    Pkexec -->|"Success"| Success
    Sudo -->|"Success"| Success
    Windows -->|"Failure"| Failure["Return PermissionError"]
    Osascript -->|"Failure"| Failure
    Sudo -->|"Failure"| Failure
    Other --> Failure
```

`PermissionUtils::ensure_admin` requests elevation only when the process is not already elevated. On success it sets `ADMIN_PRIVILEGES_GRANTED` so later calls in the same process can proceed without repeating the prompt.

The platform implementations are:

- **Windows:** Uses `ShellExecuteW` with the `runas` verb to launch a simple command through User Account Control.
- **macOS:** Uses `osascript` with an AppleScript administrator prompt.
- **Linux:** Tries `pkexec` first, then falls back to `sudo`.
- **Other platforms:** Returns `PermissionError::ElevationRequired`.

A successful helper command confirms that the elevation request was accepted, but it does not replace the current process with an elevated process. Callers should account for that distinction when designing operations that require the current process token to change.

## Command Execution

`PermissionUtils::run_command` executes a command directly with `std::process::Command`, captures standard output and standard error, logs the output, and returns:

- `Ok(())` when the child exits successfully.
- `PermissionError::CommandFailed` when the child exits unsuccessfully or has no exit code.
- `PermissionError::Io` when the command cannot be started.

`PermissionUtils::run_as_admin` adds a privilege gate before calling `run_command`. If the process is already elevated or the process-local grant flag is set, it executes immediately. Otherwise, it calls `ensure_admin` and then runs the command.

```mermaid
flowchart LR
    Caller["Caller"] --> RunAs["run_as_admin(command, args)"]
    RunAs --> Check["is_admin Or Granted Flag"]
    Check -->|"Yes"| Run["run_command"]
    Check -->|"No"| Elevate["ensure_admin"]
    Elevate -->|"Success"| Run
    Elevate -->|"Failure"| ReturnError["Return PermissionError"]
    Run --> Status["Inspect Exit Status"]
    Status -->|"Success"| Done["Ok"]
    Status -->|"Failure"| CommandError["CommandFailed"]
```

The command and argument values are passed as separate process arguments rather than concatenated into a shell command. Callers should still treat command paths and arguments as privileged inputs and avoid forwarding untrusted values without validation.

## Capability Monitoring

`PermissionUtils::has_capability` maps each `Capability` to a platform check. `warn_missing_capabilities` evaluates the four known capabilities and emits a warning for each capability that is unavailable.

`ReadSystemLogs` has the most detailed implementation:

- Root on Unix is considered able to read system logs.
- macOS checks membership in the configured admin group identifier.
- Linux checks access to `/var/log`, including world-readable, owner-readable, or group-readable cases.
- Windows checks for the Windows event-log directory and administrator status.
- Unsupported platforms return `false`.

The group lookup on Unix uses `getgroups` and returns the groups visible to the current process. The implementation starts with capacity for 16 groups and then truncates the result to the count returned by the operating system.

## Integration With the OpenFrame Client

Platform Permissions is a foundational platform utility in the `openframe_agent_lib` artifact. It is relevant to client operations that install, update, remove, or manage system-level resources, including:

- Service installation and lifecycle operations.
- Secured directory and executable handling.
- Binary replacement and update flows.
- Tool installation and removal.
- Diagnostic checks that report administrative access.
- System-log and filesystem health checks.

The module itself does not orchestrate those workflows. Instead, higher-level client services call its permission and command primitives when an operation crosses an operating-system boundary.

```mermaid
flowchart TD
    Installation["Installation Or Update Workflow"] --> Directory["Directory Permission Handling"]
    Installation --> Elevation["Administrator Requirement"]
    Service["Service Management Workflow"] --> Capability["ManageServices Capability"]
    Diagnostics["Doctor Checks"] --> Admin["is_admin And Capability Checks"]
    Directory --> Permissions["Permissions"]
    Elevation --> PermissionUtils["PermissionUtils"]
    Capability --> PermissionUtils
    Admin --> PermissionUtils
    PermissionUtils --> OS["Operating System APIs"]
    Permissions --> OS
```

## Platform Behavior Summary

| Area | Unix and Linux | macOS | Windows | Other platforms |
|---|---|---|---|---|
| Admin detection | Effective UID `0` | Effective UID `0` | `is_elevated` check | `false` |
| Numeric permission application | Exact mode setting | Exact mode setting | Read-only flag handling | No-op representation |
| Permission verification | Exact mode comparison | Exact mode comparison | Read-only approximation | Metadata success implies true |
| Elevation | `pkexec`, then `sudo` | `osascript` | `ShellExecuteW` with `runas` | `ElevationRequired` |
| System-log access | Root, metadata, and group checks | Root or admin group | Event-log directory and admin check | `false` |

## Operational Considerations

### Process-Local Elevation State

The `ADMIN_PRIVILEGES_GRANTED` flag is static and process-local. It avoids repeated elevation prompts after a successful helper command, but it does not persist across restarts and does not establish a durable authorization grant.

### Ownership Is Not Modified

`Permissions::apply` changes permission bits or the Windows read-only state. It does not change file ownership, group ownership, ACL entries, service identities, or security descriptors.

### Numeric Modes Are Unix-Centric

The public `mode` field uses Unix-style numeric values even on Windows. Windows behavior is intentionally reduced to writable versus read-only semantics, so callers must not interpret a verified Windows mode as an exact ACL result.

### Elevation Does Not Automatically Replace the Current Process

The elevation helpers run a small privileged command to validate or trigger elevation, then mark the process-local flag. They do not re-launch the complete OpenFrame client under an elevated token. Operations that specifically require the current process to be elevated should use an appropriate elevated process design rather than relying only on the flag.

### Logging Sensitive Command Output

`run_command` logs both standard output and standard error. Callers should avoid passing secrets as command arguments and should consider whether a command can print credentials, tokens, or other sensitive material.

## Public API Inventory

The Platform Permissions module exposes the following core API groups:

| API group | Components |
|---|---|
| Permission model | `Permissions`, `directory`, `file`, `apply`, `verify`, `from_path` |
| Privilege state | `is_admin`, `ensure_admin`, `require_admin` |
| Privileged execution | `run_as_admin`, `run_command` |
| Capability checks | `Capability`, `has_capability`, `warn_missing_capabilities` |
| Error handling | `PermissionError` and its standard trait implementations |

`require_admin` is a fail-fast helper: it prints a message and terminates the process with exit code `1` when the process is not elevated. It should be used only at an application boundary where termination is an intentional policy; library-style code should prefer `is_admin`, `ensure_admin`, or a returned error.

## Summary

Platform Permissions gives the OpenFrame client one place to handle filesystem modes, administrator checks, elevation requests, command execution, and coarse-grained system capabilities. Its Unix implementation provides exact numeric mode handling, while Windows and other platforms use capability-appropriate approximations. The module is deliberately small and operational: it reports or requests access, but it does not own higher-level installation, service, update, or diagnostic workflows.
