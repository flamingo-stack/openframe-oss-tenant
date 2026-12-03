# Platform App Close

## Introduction

The Platform App Close module provides the cross-platform lifecycle boundary used to stop desktop applications before an operation such as a forced upgrade and, where the operating system supports it, relaunch them afterward. It exposes two asynchronous operations:

- `ask_to_close` requests a graceful exit for a set of process IDs.
- `reopen` launches an application image again in the appropriate interactive user context.

The implementation belongs to the OpenFrame client library consumed by the OpenFrame client service. Its source is in the [OpenFrame OSS Library `app_close.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/app_close.rs). The dependency is consumed in this repository through the `openframe_agent_lib` client artifact.

## Purpose And Scope

Platform App Close isolates operating-system-specific process and application-launch behavior from higher-level client workflows. It does not implement forced termination, application discovery, update downloading, binary replacement, or retry orchestration. Instead, it provides a best-effort close request and a boolean relaunch result that callers can combine with those workflows.

The module has three platform branches:

| Operation | Windows | macOS | Other Unix-like platforms |
| --- | --- | --- | --- |
| `ask_to_close` | Runs PowerShell as the current user and calls `CloseMainWindow` for each process ID. | Sends `SIGTERM` through `sysinfo`. | Sends `SIGTERM` through `sysinfo`. |
| `reopen` | Launches the application in a selected session and user context. | Resolves the console user and launches the image as that user. | Logs that relaunching is unsupported and returns `false`. |

## Architecture Overview

The module is a thin adapter over shared client abstractions and operating-system facilities. Compile-time configuration selects the implementation rather than branching at runtime.

```mermaid
flowchart LR
    Workflow["Client Lifecycle Workflow"] --> Close["ask_to_close"]
    Workflow --> Reopen["reopen"]
    Close --> WindowsClose["Windows PowerShell CloseMainWindow"]
    Close --> UnixSignal["Unix SIGTERM"]
    Reopen --> WindowsLaunch["Windows Session Launch"]
    Reopen --> MacLaunch["macOS Console User Launch"]
    Reopen --> Unsupported["Unsupported Platform Result"]
```

### Component Responsibilities

| Component | Responsibility | Primary Boundary |
| --- | --- | --- |
| `ask_to_close` | Requests that each identified application exit gracefully. | Process IDs and platform close mechanism |
| `reopen` | Starts an application image after it has been closed. | Application path and interactive user context |
| Windows executor | Executes the close script with user-level privileges and a timeout. | PowerShell process execution |
| Unix process inspection | Resolves process IDs and sends `SIGTERM`. | `sysinfo` process model |
| macOS user-session helpers | Finds the console user and launches the application as that user. | Interactive macOS session |
| Windows user-session helper | Starts the application in a selected session and optional user context. | Interactive Windows session |

## Public Operations

### `ask_to_close`

`ask_to_close` accepts a slice of unsigned process IDs and returns after issuing a close request for each target. It has no success return value because the operation is deliberately best effort: a missing process, an application that ignores the request, or a platform execution error is reported through logging rather than surfaced as a structured result.

The function does not guarantee that processes have exited when it returns. Callers that need a quiescent application state must perform a separate process-state check or wait before continuing.

#### Windows Behavior

On Windows, the function builds one PowerShell argument for each process ID and executes this script with the shared executor:

```rust
foreach ($id in $args) {
    $process = Get-Process -Id $id -ErrorAction SilentlyContinue
    if ($process) { [void]$process.CloseMainWindow() }
}
```

The script uses user-level privileges and a 30-second execution timeout. `CloseMainWindow` is a graceful close-button request. It does not forcibly terminate the process, and applications without a main window, including tray-style applications, may ignore it.

If the executor returns a nonzero return code, the module logs the return code and trimmed standard error at warning level. Individual missing process IDs are ignored by PowerShell.

#### Unix Behavior

On non-Windows targets, the function creates a `sysinfo::System`, refreshes process information, and resolves each supplied process ID. For every process that can be found, it sends `Signal::Term`.

A `false` result from `kill_with` is logged with the affected process ID. A process that is no longer present produces no close warning because the lookup returns no process. `SIGTERM` is a request to quit; it is not a kill signal and does not guarantee immediate termination.

### `reopen`

`reopen` accepts an application path plus optional session and user information and returns `true` only when the selected platform considers the launch successful.

The `image` argument is passed as the executable or application image to launch. The caller owns validation of that path and any preceding application-discovery or update logic.

#### macOS Behavior

On macOS, the module resolves the current console user with `get_console_user`. If no console user is available, it logs a warning and returns `false`.

When a user is available, it launches the image through `launch_as_user` with no additional arguments. It waits for up to 10 seconds for the launcher child process. A successful launcher exit or a timeout is treated as a successful relaunch request, because macOS Launch Services may retain responsibility for starting the application after the launcher returns. A failed launcher exit or wait error logs a warning and returns `false`.

The supplied session and user parameters are intentionally ignored on macOS. The console user is the authoritative interactive user for this implementation.

#### Windows Behavior

On Windows, the module calls `launch_app_in_session` with the image, optional session identifier, and optional user name. If that helper returns a process ID, the module logs the relaunch and returns `true`. If it returns an error, the module logs the image and error details and returns `false`.

The Windows implementation therefore reports successful launcher creation rather than waiting for the application to finish initialization.

#### Unsupported Platforms

On targets other than Windows and macOS, `reopen` logs that relaunching is unsupported and returns `false`. The function remains available with the same signature so higher-level code can compile consistently across targets.

## Close And Reopen Flow

A typical lifecycle uses the two operations as separate phases. Closing is a request, not a synchronization barrier; reopening should occur only after the surrounding workflow has determined that the old process is no longer blocking the operation.

```mermaid
flowchart TD
    Start["Application Lifecycle Operation"] --> Identify["Identify Target Process IDs"]
    Identify --> Ask["Call ask_to_close"]
    Ask --> Wait["Wait Or Verify Process State"]
    Wait --> Operation["Perform Update Or Replacement"]
    Operation --> ReopenCheck{"Relaunch Required?"}
    ReopenCheck -->|"Yes"| Launch["Call reopen"]
    ReopenCheck -->|"No"| Complete["Continue Lifecycle"]
    Launch --> LaunchResult{"Launch Accepted?"}
    LaunchResult -->|"Yes"| Complete
    LaunchResult -->|"No"| Failure["Record Warning And Handle Failure"]
```

## Platform Interaction Details

### Windows Close Path

```mermaid
sequenceDiagram
    participant Caller as Client Workflow
    participant Close as ask_to_close
    participant Exec as Shared Executor
    participant PowerShell as PowerShell
    participant App as Target Application
    Caller->>Close: Provide process IDs
    Close->>Exec: Execute user-level script with 30-second timeout
    Exec->>PowerShell: Pass process IDs as arguments
    PowerShell->>App: Request CloseMainWindow
    PowerShell-->>Exec: Return code and diagnostics
    Exec-->>Close: Execution result
    Close-->>Caller: Complete with warning logging on failure
```

### Unix Close Path

```mermaid
sequenceDiagram
    participant Caller as Client Workflow
    participant Close as ask_to_close
    participant Sysinfo as Process Snapshot
    participant App as Target Application
    Caller->>Close: Provide process IDs
    Close->>Sysinfo: Refresh process information
    Close->>App: Send SIGTERM for each resolved process
    App-->>Close: Signal result
    Close-->>Caller: Complete with warning logging when needed
```

### Relaunch Path

```mermaid
flowchart TD
    Relaunch["Call reopen With Application Image"] --> Platform{"Target Platform?"}
    Platform -->|"macOS"| Console["Resolve Console User"]
    Console --> UserFound{"Console User Found?"}
    UserFound -->|"No"| MacFailure["Log Warning And Return False"]
    UserFound -->|"Yes"| LaunchUser["Launch As Console User"]
    LaunchUser --> WaitLaunch["Wait Up To 10 Seconds"]
    WaitLaunch --> MacResult["Return Based On Launcher Result"]
    Platform -->|"Windows"| Session["Launch In User Session"]
    Session --> WinResult["Return Based On Launch Result"]
    Platform -->|"Other"| Unsupported["Log Unsupported And Return False"]
```

## Error Handling And Observability

The module uses `tracing` for operational diagnostics:

- `warn` records inability to request closure, missing macOS console users, failed launchers, wait errors, unsuccessful Windows launches, and unsupported relaunch platforms.
- `info` records successful macOS and Windows relaunch requests.
- Windows close failures include the executor return code and trimmed standard error.
- Process-specific Unix close failures include the process ID.
- Relaunch messages include the application image and, on Windows success, the selected session and resulting process ID.

Because `ask_to_close` returns no result, callers must use logs or independently inspect process state when they need diagnostics. Because `reopen` returns only a boolean, callers should treat `false` as a launch failure or unsupported-platform outcome rather than as a detailed error classification.

## Concurrency And Timing Considerations

Both operations are asynchronous, but their platform work has different timing characteristics:

- Windows close execution is bounded by a 30-second executor timeout.
- macOS relaunch waiting is bounded by 10 seconds. A timeout is considered successful because the launcher may have handed the application to Launch Services.
- Unix close requests are issued during one refreshed process snapshot. The snapshot can become stale if processes exit or change while the loop runs.
- Neither operation provides a lock, process-drain wait, retry policy, or idempotency token. Those concerns belong to the caller or the surrounding update workflow.

## Security And Permission Model

The Windows close script explicitly runs with user-level privileges. This avoids elevating the close request while still allowing the client to request closure for applications in the relevant user context.

Relaunch behavior is user-session aware:

- macOS launches as the detected console user rather than as an arbitrary service account.
- Windows delegates session and user selection to the platform user-session helper.
- Other platforms do not attempt a privileged or detached fallback.

The module does not accept shell source from callers. The Windows script is a compile-time constant, while process IDs are passed as executor arguments. The application image is passed to platform launch helpers rather than interpolated into the PowerShell close script.

## Integration Guidance

Higher-level update or lifecycle code should:

1. Determine which application processes must be closed.
2. Call `ask_to_close` with those process IDs.
3. Verify that processes have exited before replacing files that they may hold open.
4. Perform the update, replacement, or other lifecycle operation.
5. Call `reopen` with the resulting application image when relaunching is required.
6. Handle a `false` relaunch result according to the surrounding recovery policy.

The module should not be used as evidence that an application is stopped immediately after `ask_to_close` returns. It should also not be treated as a cross-platform guarantee that an application can be relaunched: unsupported targets intentionally return `false`.

## Testing Considerations

Tests or platform validation should cover the following observable contracts:

- Windows receives every supplied process ID as a close-script argument.
- Windows close executor failures are logged without turning `ask_to_close` into a structured failure.
- Unix targets send `SIGTERM` only to processes resolved from the refreshed snapshot.
- macOS returns `false` when no console user is available.
- macOS treats a successful launcher handoff and a launcher wait timeout as successful relaunch requests.
- Windows returns `true` when session launch returns a process ID and `false` when it fails.
- Unsupported targets return `false` from `reopen`.
- Relaunch logging identifies the application image and does not expose sensitive credentials.

## Source And Version Context

The implementation documented here is supplied by the OpenFrame OSS Library source file linked above. In this repository's generated ecosystem metadata, the related Rust client artifact is published as `openframe_client` and the OpenFrame OSS Library dependency is consumed at the pinned library release line `7.0.11`. The source link above identifies the exact revision represented by the provided component code.
