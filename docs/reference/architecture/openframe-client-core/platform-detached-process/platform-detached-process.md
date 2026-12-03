# Platform Detached Process

## Overview

The Platform Detached Process module provides the OpenFrame client with a narrow, platform-aware primitive for launching one of the client’s own subcommands independently of the service manager lifecycle. It is implemented by the `spawn_detached` function in the OpenFrame OSS Library’s Rust client and consumed at runtime by this repository’s OpenFrame client application.

The module is intentionally small: it accepts the installed client executable path and a subcommand, selects the native detachment strategy for macOS or Windows, suppresses unwanted child console and standard-stream behavior, and returns the spawned process handle. Other operating systems receive an explicit unsupported-platform error.

Implementation source: [detached_process.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/detached_process.rs).

## Purpose And Scope

Platform Detached Process addresses a lifecycle problem that occurs when the OpenFrame client needs to perform work after its service is stopped by the operating system service manager. Typical examples include client update, uninstall, cleanup, or another subcommand that must continue after the current service process exits.

Its responsibilities are:

- Start the installed client executable with exactly one supplied subcommand.
- Detach the child from the service-manager signaling context on macOS.
- Create a detached, windowless Windows process while preserving the service account context.
- Disconnect the child from the parent’s standard input, output, and error streams where the macOS implementation controls them.
- Report unsupported platforms and process-spawn failures as `anyhow::Result` errors.

It does not implement update policy, uninstall policy, command parsing, service installation, process monitoring, or retry behavior. Those concerns remain with the callers and the surrounding client platform and service modules.

## Position In The Client Architecture

The module belongs to the platform layer of the Rust OpenFrame client. It is part of the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library and is executed by this repository’s OpenFrame client application.

```mermaid
flowchart LR
    Caller["Client Lifecycle Caller"] --> Detached["Platform Detached Process"]
    Detached --> Selector{"Target Platform?"}
    Selector -->|"macOS"| Mac["New Session With setsid"]
    Selector -->|"Windows"| Win["Detached Process Flags"]
    Selector -->|"Other"| Unsupported["Unsupported Platform Error"]
    Mac --> Executable["Installed Client Executable"]
    Win --> Executable
    Executable --> Child["Detached Child Process"]
```

The caller supplies an executable path rather than a command name resolved through the shell. This keeps process creation direct and makes the subcommand an explicit argument to the installed client binary.

## Public API

### `spawn_detached`

Signature:

```rust
pub fn spawn_detached(install_path: &Path, subcommand: &str) -> Result<Child>
```

Parameters:

| Parameter | Meaning |
| --- | --- |
| `install_path` | Path to the installed OpenFrame client executable that will be launched. |
| `subcommand` | A single client subcommand passed as the first child argument. |

Return value:

- `Ok(Child)` when the operating-system-specific process creation call succeeds.
- An error with contextual information when the executable cannot be spawned.
- An explicit unsupported-platform error when the target is neither macOS nor Windows.

The returned `Child` gives the caller ownership of the newly created process handle. The module itself does not wait for the child, inspect its exit status, or terminate it.

## Platform Implementations

### macOS

The macOS implementation creates the executable with the requested subcommand and redirects standard input, output, and error to null. It then uses `pre_exec` to invoke `libc::setsid` in the child immediately before `exec`.

`setsid` moves the child into a new session. This is the key lifecycle behavior: stopping the `com.openframe.client` launchd service cannot signal the detached child as though it were still a member of the service process session. The implementation therefore avoids requiring a separate launchd job or plist for the detached operation.

The `pre_exec` block is marked unsafe because it runs between `fork` and `exec`. The implementation restricts that block to the async-signal-safe `setsid` operation and converts a failure into the operating system’s last error.

### Windows

The Windows implementation starts the executable with two Win32 creation flags:

- `CREATE_NO_WINDOW`, preventing a console window from being created for the child.
- `DETACHED_PROCESS`, making the child independent of the service process’s console attachment.

The child inherits the service account context, documented in the implementation as `LocalSystem`. This allows the detached operation to retain the privileges and identity expected by the service-managed client while the service itself is being stopped.

### Unsupported Platforms

For targets other than macOS and Windows, `spawn_detached` does not attempt a generic Unix implementation. It consumes its arguments to avoid unused-variable warnings and returns the error `detached client subcommands are not supported on this platform`.

This behavior makes platform support explicit at compile time and prevents callers from assuming that detachment semantics are portable to platforms that have not been implemented.

## Process Creation Flow

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant API as spawn_detached
    participant OS as Operating System
    participant Child as Detached Client
    Caller->>API: Provide install path and subcommand
    API->>API: Select compiled platform implementation
    alt macOS
        API->>OS: Spawn with null standard streams
        API->>OS: Run setsid before exec
        OS-->>Child: Start in a new session
    else Windows
        API->>OS: Spawn with detached and no-window flags
        OS-->>Child: Start outside the service console
    else Unsupported platform
        API-->>Caller: Return unsupported-platform error
    end
    API-->>Caller: Return Child handle or spawn error
```

The process argument model is deliberately simple:

```text
Installed executable: <install_path>
Child arguments:      <subcommand>
```

No shell is invoked, so shell expansion, shell quoting, and shell search-path behavior are not part of this module’s contract.

## Lifecycle Semantics

The important distinction is between the service process and the detached child:

```mermaid
stateDiagram-v2
    [*] --> ServiceRunning
    ServiceRunning --> SpawnRequested: Caller requests detached subcommand
    SpawnRequested --> ChildRunning: Platform detachment succeeds
    SpawnRequested --> SpawnFailed: Process creation fails
    ServiceRunning --> ServiceStopping: Service manager stops client
    ServiceStopping --> ServiceStopped: Parent service exits
    ChildRunning --> ChildIndependent: Child is outside service lifecycle signaling
    ServiceStopped --> ChildIndependent
    ChildIndependent --> ChildFinished: Subcommand exits
    SpawnFailed --> [*]
    ChildFinished --> [*]
```

Detachment changes process-session and console relationships; it does not guarantee that the child will succeed, remain alive indefinitely, or complete before the parent exits. The caller remains responsible for interpreting the returned `Child`, tracking completion when necessary, and handling failures after creation.

## Error Handling

The implementation adds operation-specific context to spawn failures:

```text
Failed to spawn detached `<subcommand>` process
```

The underlying error is retained through `anyhow::Context`, which allows callers and logs to distinguish a failed detached launch from an unsupported target platform or a later child-process failure.

Important error boundaries are:

1. **Platform selection:** Unsupported targets fail immediately before process creation.
2. **Session creation on macOS:** A failed `setsid` call prevents the child from being spawned successfully.
3. **Executable creation:** An invalid path, inaccessible executable, or operating-system process-creation failure is returned with context.
4. **After return:** Failures in the child process itself are not reported by `spawn_detached`; they must be obtained from the returned `Child` handle.

## Integration Considerations

### Callers

Callers should pass the actual installed executable path and a validated subcommand. Because the function launches the path directly, callers should not pass a shell command line or rely on shell syntax.

### Service Shutdown

The function is appropriate when a subcommand must survive the service manager stopping the current OpenFrame client service. It should not be used merely to run ordinary short-lived child work where normal parent-child lifecycle management is preferred.

### Permissions And Identity

The detached process runs under the identity available to the service. On Windows, the implementation explicitly preserves the service context described as `LocalSystem`. Callers should therefore ensure that the detached subcommand is safe and correct when running with service-level privileges.

### Output And Diagnostics

The macOS child has all three standard streams connected to null. A detached operation must therefore use the client’s own logging or persistent status mechanisms rather than expecting output to remain attached to the launching service’s terminal. Windows uses native detached-process creation flags and does not add a console window.

## Dependency And Boundary Summary

| Boundary | Responsibility |
| --- | --- |
| OpenFrame client caller | Chooses when detachment is needed and supplies the executable path and subcommand. |
| Platform Detached Process | Selects the target-specific creation strategy and returns a `Child` handle. |
| macOS process API | Provides `setsid` session separation and standard-stream redirection. |
| Windows process API | Provides detached, no-window process creation flags. |
| Detached client subcommand | Performs the requested follow-up operation and determines its own exit result. |

At runtime, the module is supplied by the OpenFrame OSS Library’s `openframe_agent_lib` artifact, pinned by this repository through the OpenFrame client dependency. The source implementation is therefore maintained in the library repository, while the resulting behavior is part of the client applications packaged and deployed by OpenFrame OSS Tenant.

## Operational Guidance

- Use a fully resolved installation path so process creation does not depend on the service’s working directory or `PATH`.
- Pass one subcommand value, not a shell-encoded command string.
- Treat a successful `spawn_detached` call as confirmation that the child was created, not that the requested operation completed.
- Preserve or record the returned child handle when completion or exit status matters.
- Provide durable logging and status reporting in the child because detached standard streams are unavailable on macOS.
- Keep platform-specific assumptions at the caller boundary; the module intentionally reports unsupported targets rather than emulating detachment.

## Testing And Verification Focus

Tests and operational checks around this module should verify:

- The correct executable path and subcommand reach the child.
- macOS children start in a separate session and do not depend on the parent service’s standard streams.
- Windows children are created without a console window and with detached-process semantics.
- Unsupported targets return the documented error.
- Invalid executable paths return an error containing the subcommand context.
- The parent service can stop without prematurely terminating the detached operation.
- Callers handle both successful creation and later child exit failures.

## Summary

Platform Detached Process is the OpenFrame client’s cross-platform escape hatch for follow-up commands that must outlive service shutdown. `spawn_detached` provides a common API while keeping the operating-system mechanics explicit: `setsid` and null streams on macOS, detached and no-window creation flags on Windows, and a clear error on unsupported platforms. Its small scope makes it a reusable process-lifecycle boundary, while responsibility for command validity, completion tracking, logging, and operation-specific behavior remains with the caller and child subcommand.
