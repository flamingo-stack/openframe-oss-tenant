# Platform App Close

## Overview

The Platform App Close module provides the platform-specific process lifecycle operations used when an OpenFrame client application must be stopped and later relaunched. It exposes two asynchronous operations:

- `ask_to_close`, which requests that selected application processes exit gracefully.
- `reopen`, which starts an application again in the appropriate interactive user context.

The implementation is part of the `openframe_agent_lib` client library supplied by the OpenFrame OSS Library and consumed by the OpenFrame client. Its behavior is selected at compile time for Windows, macOS, and other Unix-like targets.

Source implementation: [app_close.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/app_close.rs)

## Purpose And Scope

Platform App Close isolates operating-system differences from higher-level client workflows such as forced application upgrades, tool restarts, or application recovery. Callers provide process identifiers when requesting closure and an executable or application path when requesting a relaunch. The module does not own update state, process discovery, retry policy, or application installation. Those concerns remain with the services that decide when an application must be stopped or reopened.

The module follows two important principles:

1. **Best-effort shutdown:** a close request is a request to the application, not a guarantee that the process exits.
2. **User-session-aware relaunch:** interactive applications are relaunched for the console user or the original user session rather than as an arbitrary background process.

## Architecture Overview

```mermaid
flowchart LR
    Workflow["Client Workflow"] --> Close["ask_to_close"]
    Workflow --> Reopen["reopen"]
    Close --> PlatformClose["Platform Close Strategy"]
    Reopen --> PlatformLaunch["Platform Launch Strategy"]
    PlatformClose --> WindowsClose["Windows PowerShell CloseMainWindow"]
    PlatformClose --> UnixClose["Unix SIGTERM"]
    PlatformLaunch --> MacLaunch["macOS Console User Launch"]
    PlatformLaunch --> WindowsLaunch["Windows Session Launch"]
    PlatformLaunch --> Unsupported["Other Targets Unsupported"]
```

At compile time, Rust conditional compilation selects one implementation for each platform family. The public function names remain stable, while the underlying close and launch mechanisms differ.

## Public Operations

### `ask_to_close`

```rust
pub async fn ask_to_close(pids: &[u32])
```

Requests that every process identified by `pids` close. The operation has no return value because it represents an attempt rather than a definitive process-termination result. Individual failures are reported through structured warnings.

The input is a slice of process identifiers. An empty slice performs no platform action and completes normally.

### `reopen`

```rust
pub async fn reopen(image: &Path, session: Option<u32>, user: Option<&str>) -> bool
```

Attempts to relaunch the application identified by `image`.

- `image` identifies the application or executable to start.
- `session` optionally identifies the interactive session on Windows.
- `user` optionally identifies the user on Windows.
- The Boolean result is `true` when the launch operation is considered successful and `false` when the platform cannot relaunch the application.

On macOS and unsupported targets, `session` and `user` are intentionally ignored because the platform-specific implementation derives or does not require that context.

## Platform Behavior

### Windows Close Requests

On Windows, `ask_to_close` delegates to the shared script executor with a PowerShell script. For each supplied process identifier, the script:

1. Looks up the process with `Get-Process`.
2. Suppresses lookup errors for processes that no longer exist.
3. Calls `.CloseMainWindow()` when a process is found.

The request runs with user privileges and a 30-second timeout. Closing the main window is a cooperative request, so tray applications or applications without a closable main window may ignore it. If the script exits with a non-zero return code, the module logs the return code and trimmed standard error.

```mermaid
sequenceDiagram
    participant Caller as Client Workflow
    participant Close as ask_to_close
    participant Executor as Script Executor
    participant PowerShell as PowerShell
    participant App as Target Application
    Caller->>Close: Process identifiers
    Close->>Executor: User-privileged script, 30 second timeout
    Executor->>PowerShell: Run CloseMainWindow for each identifier
    PowerShell->>App: Request graceful close
    App-->>PowerShell: May close or ignore request
    PowerShell-->>Executor: Exit status and diagnostics
    Executor-->>Close: Execution result
    Close-->>Caller: Complete, warning on non-zero status
```

### Unix Close Requests

On non-Windows targets, including macOS, `ask_to_close` uses the `sysinfo` process API. It creates a process system snapshot, refreshes process information, and sends `SIGTERM` to each process found by identifier.

`SIGTERM` is treated as a request to quit. The module logs a warning when the process API explicitly reports that the signal could not be sent. Missing processes produce no close warning because the lookup returns no process to signal.

### macOS Relaunch

On macOS, `reopen` obtains the current console user through the user-session platform support and launches the application as that user. The launch is performed through `launch_as_user`, with the application path passed as the launch target and no additional arguments.

The function waits for at most 10 seconds for the launcher child process. It returns `false` when:

- no console user can be determined;
- launching the application returns an error;
- the launcher exits unsuccessfully; or
- waiting for the launcher returns an error.

A successful launcher exit, and the timeout path after Launch Services has accepted the application, are treated as a successful relaunch. This reflects the macOS behavior that the launcher may return control after handing the application to Launch Services rather than after the application itself has fully initialized.

### Windows Relaunch

On Windows, `reopen` delegates to `launch_app_in_session`, passing the application path, optional session identifier, and optional user name. A returned process identifier is treated as a successful launch and is included in the informational log entry. Any launch error produces a warning and returns `false`.

This path preserves the interactive context needed by GUI applications. It is distinct from starting an executable inside the service account's background session.

### Other Targets

For targets that are neither Windows nor macOS, `reopen` logs that application relaunch is unsupported and returns `false`. The close operation remains available through the Unix `SIGTERM` implementation, but relaunch is deliberately not attempted.

## Process And Data Flow

The module has no persistent storage and does not transform application configuration. Its runtime inputs are process identifiers, an application path, and optional Windows session metadata. Its outputs are platform side effects, logs, and the Boolean relaunch result.

```mermaid
flowchart TD
    Inputs["Process IDs or Application Path"] --> Decision{{"Select Target Platform"}}
    Decision --> CloseWindows["Windows Close Request"]
    Decision --> CloseUnix["Unix Close Request"]
    Decision --> RelaunchMac["macOS Relaunch"]
    Decision --> RelaunchWindows["Windows Relaunch"]
    Decision --> RelaunchOther["Unsupported Relaunch"]
    CloseWindows --> CloseResult["Close Attempt Logged"]
    CloseUnix --> CloseResult
    RelaunchMac --> LaunchResult["Boolean Relaunch Result"]
    RelaunchWindows --> LaunchResult
    RelaunchOther --> LaunchResult
```

## Error Handling And Observability

Platform App Close uses `tracing` for operational visibility:

- `warn` records unsuccessful close-script execution, failed Unix signal delivery, missing macOS console users, launch failures, unsuccessful launcher exits, wait errors, and unsupported relaunch targets.
- `info` records successful macOS and Windows relaunch requests.

The close operation intentionally does not propagate errors to its caller. Callers should therefore treat completion as completion of the request, not proof that every process exited. The relaunch operation provides an explicit Boolean so higher-level update or recovery workflows can decide whether to continue, retry, or record a failed restart.

## Integration Boundaries

Platform App Close depends on the following platform abstractions visible in the supplied client module tree:

| Boundary | Role in Platform App Close |
| --- | --- |
| Shared script executor | Runs the Windows PowerShell close request with a timeout, privilege level, arguments, and environment variables. |
| User-session support | Finds the macOS console user, launches as that user, and launches Windows applications in a selected session. |
| `sysinfo` process API | Refreshes Unix process information and sends `SIGTERM`. |
| `tracing` | Emits structured operational logs for best-effort failures and relaunch outcomes. |
| Rust conditional compilation | Selects the platform implementation without changing the public operation names. |

The module is therefore a low-level platform adapter. It should not be used as a replacement for process discovery, application ownership checks, update coordination, or service shutdown management.

## Operational Sequences

### Graceful Application Replacement

A higher-level updater can use the module in the following conceptual sequence:

```mermaid
sequenceDiagram
    participant Updater as Update Workflow
    participant Close as Platform App Close
    participant Application as Installed Application
    participant Writer as Binary Replacement
    Updater->>Close: ask_to_close target process IDs
    Close->>Application: Platform close request
    Application-->>Close: Exit or remain running
    Updater->>Writer: Replace application after its own readiness checks
    Updater->>Close: reopen application path and session context
    Close->>Application: Platform-specific launch
    Application-->>Close: Launcher result
    Close-->>Updater: true or false
```

The module itself does not wait for process termination after `ask_to_close`, nor does it perform binary replacement. A caller that needs those guarantees must coordinate them separately.

### Relaunch Outcome Model

```mermaid
stateDiagram-v2
    [*] --> LaunchRequested
    LaunchRequested --> Relaunched: Launcher accepted request
    LaunchRequested --> RelaunchFailed: User or session unavailable
    LaunchRequested --> RelaunchFailed: Launch error
    LaunchRequested --> RelaunchFailed: Unsupported target
    Relaunched --> [*]
    RelaunchFailed --> [*]
```

For macOS, a timeout after Launch Services has received the request follows the successful relaunch path. For Windows, obtaining a process identifier follows the successful path.

## Platform Comparison

| Concern | Windows | macOS | Other Unix-like targets |
| --- | --- | --- | --- |
| Close mechanism | PowerShell `.CloseMainWindow()` | `SIGTERM` through `sysinfo` | `SIGTERM` through `sysinfo` |
| Close privilege | User privilege | Current process permissions | Current process permissions |
| Close timeout | 30 seconds for the script executor | No module-level timeout | No module-level timeout |
| Relaunch mechanism | Launch in supplied session and user context | Launch as console user | Unsupported |
| Relaunch success signal | Process identifier returned | Launcher succeeds or Launch Services accepts request before timeout | Always `false` |
| Failure reporting | Warning with return code and standard error | Warning with path and error context | Warning with application path |

## Limitations And Safety Considerations

- Closing is cooperative. Applications can ignore the Windows close-window request or the Unix termination signal.
- A process may exit between discovery and the close request. The module treats that race as a best-effort condition.
- Relaunch success means that the platform launcher accepted the request, not that the application completed startup or passed a health check.
- The Windows implementation uses user-level execution for close requests; callers must not assume that elevated or protected processes can be closed.
- macOS relaunch requires a detectable console user. A headless or unavailable GUI session causes a controlled failure.
- Unsupported targets fail closed for relaunch rather than attempting an unknown platform command.
- The module does not validate that `image` belongs to a particular installed application. Callers are responsible for selecting and authorizing the path.

## Testing And Maintenance Guidance

Changes to this module should preserve the platform-specific contract:

1. Keep the public signatures stable so higher-level update and recovery workflows can call the same functions on every target.
2. Verify that Windows close requests remain user-scoped and retain the timeout.
3. Verify that Unix close requests continue to use `SIGTERM`, not a forced termination signal.
4. Verify that macOS relaunches through the console user and preserves the Launch Services handoff behavior.
5. Verify that Windows relaunch passes through the intended session and user context.
6. Verify that unsupported relaunch targets return `false` and emit an actionable warning.
7. Keep logs free of secrets while retaining the application path, process identifier, session, and platform result needed for diagnosis.

## Summary

Platform App Close is the OpenFrame client's portability layer for cooperative application shutdown and user-context-aware relaunch. `ask_to_close` maps to PowerShell window closing on Windows and `SIGTERM` on Unix-like systems. `reopen` uses console-user Launch Services on macOS, session-aware launching on Windows, and an explicit unsupported result elsewhere. Its narrow responsibility lets update and recovery services coordinate application replacement without embedding operating-system-specific process-control logic in higher-level code.
