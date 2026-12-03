# Platform App Close

## Overview

The Platform App Close module provides the platform-specific lifecycle operations used when an OpenFrame client application must be replaced, upgraded, or otherwise restarted. It exposes two asynchronous operations:

- `ask_to_close`, which sends a cooperative close request to a set of process IDs.
- `reopen`, which launches a previously closed application in the appropriate interactive user session.

The module is implemented in the OpenFrame OSS Library's Rust client and is consumed at runtime by the OpenFrame client application in this repository. Its source is [app_close.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/app_close.rs).

The implementation deliberately separates the common lifecycle intent from platform mechanisms. Windows uses PowerShell and session-aware launching, macOS uses the console user and user-session launching, and other Unix-like platforms use process signals for shutdown but do not currently support relaunching.

## Responsibilities

The module has a narrow responsibility boundary:

1. Receive process identifiers and request that matching applications exit normally.
2. Avoid requiring elevated privileges for the close request on Windows by executing the close script as the user.
3. Relaunch an application after a forced upgrade when the operating system integration supports it.
4. Report failures through structured tracing and return a Boolean relaunch result to the caller.
5. Treat tray applications and unsupported relaunch environments as best-effort cases rather than turning them into client-wide failures.

The module does not discover applications, decide which processes should be upgraded, write replacement binaries, or manage service installation. Those decisions belong to the surrounding client update and platform lifecycle code.

## Architecture Overview

Platform App Close is a small adapter between an update or lifecycle caller and operating-system process controls. The caller supplies process IDs for shutdown and an application image plus optional session information for relaunch.

```mermaid
flowchart LR
    Caller["Client lifecycle caller"] --> Close["ask_to_close"]
    Caller --> Reopen["reopen"]
    Close --> WinClose["Windows PowerShell close request"]
    Close --> UnixClose["Unix SIGTERM request"]
    Reopen --> MacLaunch["macOS console-user launch"]
    Reopen --> WinLaunch["Windows session-aware launch"]
    Reopen --> Unsupported["Unsupported-platform result"]
    WinClose --> Processes["Target application processes"]
    UnixClose --> Processes
    MacLaunch --> Application["Relaunched application"]
    WinLaunch --> Application
```

The source module belongs to the `openframe_agent_lib` artifact from the OpenFrame OSS Library. In this repository's runtime composition, it is part of the `openframe-client` client rather than an independently deployed tenant service.

## Public Operations

### `ask_to_close`

`ask_to_close` accepts a borrowed slice of process IDs and returns after attempting a cooperative close request for each process. It has no success value because the operation is best effort. Failures are recorded in logs rather than returned to the caller.

The behavior is selected at compile time:

| Platform family | Mechanism | Privilege or context | Failure behavior |
| --- | --- | --- | --- |
| Windows | PowerShell `Get-Process` followed by `CloseMainWindow()` | `Privilege::User` | Logs a warning when script execution returns a non-zero code |
| Non-Windows Unix-like systems | `sysinfo` process lookup followed by `Signal::Term` | Current process context | Logs a warning when the signal could not be sent |

The close request is intentionally cooperative. It asks applications to quit through their normal shutdown path and does not forcefully terminate them.

### `reopen`

`reopen` accepts an application path and optional session and user values. It returns `true` when the platform launcher has successfully accepted the launch or, on macOS, when the launcher remains active after the bounded wait. It returns `false` when the launch cannot be started, fails, or is unsupported.

| Platform | Launch strategy | Inputs used | Completion behavior |
| --- | --- | --- | --- |
| macOS | Resolve the console user, then call `launch_as_user` | Application path; the supplied session and user are ignored | Waits up to 10 seconds for the launcher process; a timeout is treated as successful handoff |
| Windows | Call `launch_app_in_session` | Application path, optional session, optional user | Returns `true` when a process ID is returned |
| Other platforms | No launch operation | Application path is used only for diagnostics | Logs that relaunching is unsupported and returns `false` |

## Close Request Flow

The close path is platform-specific but has the same lifecycle intent: identify the target process and request a normal exit.

```mermaid
flowchart TD
    Start["Receive process IDs"] --> Platform{{"Windows?"}}
    Platform -->|"Yes"| BuildArgs["Convert process IDs to script arguments"]
    BuildArgs --> Execute["Run PowerShell as the user"]
    Execute --> ExitCode{{"Script returned zero?"}}
    ExitCode -->|"Yes"| CloseDone["Close request completed"]
    ExitCode -->|"No"| WinWarn["Log close warning"]
    Platform -->|"No"| Refresh["Refresh process information"]
    Refresh --> EachPid["Inspect each process ID"]
    EachPid --> Term["Send SIGTERM"]
    Term --> SignalResult{{"Signal sent?"}}
    SignalResult -->|"Yes"| UnixDone["Continue to the next process"]
    SignalResult -->|"No"| UnixWarn["Log process-specific warning"]
    WinWarn --> CloseDone
    UnixWarn --> UnixDone
```

### Windows Close Semantics

On Windows, the function constructs one PowerShell argument for each supplied process ID. The embedded script:

1. Iterates through the IDs.
2. Calls `Get-Process -Id` with `SilentlyContinue` so a process that has already exited does not create a terminating PowerShell error.
3. Calls `.CloseMainWindow()` when a process object is available.

Execution uses the shared executor abstraction with the PowerShell shell, user privilege, no extra environment variables, and a 30-second timeout. A non-zero executor return code produces a warning containing the return code and trimmed standard error.

A close request is not guaranteed to affect tray applications because they may not expose a closable main window. The module documents and implements this as best effort.

### Unix Close Semantics

On non-Windows systems, the function creates a `sysinfo::System`, refreshes process information, and looks up each supplied ID. When found, it requests `Signal::Term`. If `kill_with` reports that the signal could not be sent, the function logs the affected process ID.

Missing processes do not produce a separate error in this function. This is consistent with an upgrade flow where a process may exit between snapshot collection and the close request.

## Relaunch Flow

Relaunch behavior depends on the interactive desktop model of the operating system.

```mermaid
flowchart TD
    Start["Receive application image"] --> Platform{{"Supported relaunch platform?"}}
    Platform -->|"macOS"| User["Resolve console user"]
    User --> UserFound{{"Console user found?"}}
    UserFound -->|"No"| MacFail["Log warning and return false"]
    UserFound -->|"Yes"| LaunchMac["Launch application as console user"]
    LaunchMac --> LaunchMacOk{{"Launch request accepted?"}}
    LaunchMacOk -->|"No"| MacLaunchFail["Log warning and return false"]
    LaunchMacOk -->|"Yes"| Wait["Wait up to 10 seconds"]
    Wait -->|"Non-zero exit"| MacExitFail["Log warning and return false"]
    Wait -->|"Wait error"| MacWaitFail["Log warning and return false"]
    Wait -->|"Success or timeout"| Relaunched["Log relaunch and return true"]
    Platform -->|"Windows"| LaunchWin["Launch in requested user session"]
    LaunchWin --> WinResult{{"Process ID returned?"}}
    WinResult -->|"Yes"| WinSuccess["Log relaunch and return true"]
    WinResult -->|"No"| WinFail["Log warning and return false"]
    Platform -->|"Other"| Unsupported["Log unsupported and return false"]
```

### macOS Relaunch

The macOS implementation first calls `get_console_user`. If there is no console user, it cannot safely attach the application to an interactive desktop and returns `false`.

When a user is available, it calls `launch_as_user` with the application path and no additional arguments. The child process is awaited with a 10-second timeout. The result is interpreted as follows:

- A non-zero child exit status means the relaunch failed.
- An error while waiting means the relaunch failed.
- A successful exit or a timeout means Launch Services accepted the request, so the function logs success and returns `true`.

The timeout is important because the launcher may remain active while the application itself continues independently. The function therefore treats the timeout as successful handoff rather than as proof that the application failed.

The `session` and `user` parameters are intentionally unused on macOS. The implementation derives the correct interactive account from the console-user lookup.

### Windows Relaunch

The Windows implementation delegates to `launch_app_in_session`, passing through the image path, optional session ID, and optional user name. A returned process ID indicates that the launcher created the application process and results in `true`. Any launch error is logged with the image path and results in `false`.

This design allows a service-hosted client to relaunch an interactive application in the session belonging to the user who originally ran it, rather than starting the application in the service session.

### Unsupported Platforms

For platforms other than macOS and Windows, the function does not attempt a generic executable launch. It logs that relaunching is unsupported and returns `false`. This explicit result prevents callers from mistaking a platform with no desktop integration for a successful upgrade restart.

## Component Interaction

The module relies on platform helpers and shared abstractions rather than embedding all operating-system integration itself.

```mermaid
sequenceDiagram
    participant Lifecycle as Client lifecycle caller
    participant Close as Platform App Close
    participant Executor as Shared script executor
    participant Session as User session helper
    participant OS as Operating system
    Lifecycle->>Close: ask_to_close(process IDs)
    alt Windows
        Close->>Executor: Run PowerShell with user privilege
        Executor->>OS: Close each main window
        OS-->>Executor: Return code and diagnostics
        Executor-->>Close: Execution result
    else Unix-like
        Close->>OS: Send SIGTERM to each process
        OS-->>Close: Signal result
    end
    Lifecycle->>Close: reopen(image, session, user)
    alt macOS
        Close->>Session: Resolve console user
        Session-->>Close: Interactive user
        Close->>Session: Launch application as user
        Session->>OS: Submit launch request
        OS-->>Close: Launcher status or timeout
    else Windows
        Close->>Session: Launch application in session
        Session->>OS: Create interactive process
        OS-->>Close: Process ID or error
    else Unsupported platform
        Close-->>Lifecycle: false
    end
```

The principal collaborators visible from the implementation are:

- The shared executor's `execute_script`, `Privilege`, and `ScriptParams` types for Windows close requests.
- The user-session helpers `get_console_user` and `launch_as_user` for macOS.
- The Windows session launcher `launch_app_in_session` for session-aware relaunch.
- The `sysinfo` process and signal APIs for non-Windows close requests.
- The `tracing` `info` and `warn` macros for operational diagnostics.

## Error Handling And Observability

Platform App Close uses a best-effort error model appropriate for application replacement:

- `ask_to_close` does not return an error. It logs failures and continues processing other process IDs where applicable.
- `reopen` returns a Boolean that lets the caller decide whether to continue, retry, or record an upgrade failure.
- Warnings include the image path for relaunch failures, the process ID for Unix signal failures, and executor return details for Windows script failures.
- Successful relaunches emit informational logs identifying the image. Windows also records the session and new process ID, while macOS records the image after launcher handoff.

The module does not expose a metrics counter or persistent retry state. Repeated attempts and higher-level recovery policy belong to the caller.

## Lifecycle And Upgrade Usage

A typical forced-application-upgrade sequence is:

1. The surrounding client update logic identifies the application's running process IDs.
2. It calls `ask_to_close` to request a normal shutdown.
3. The updater replaces or otherwise prepares the application image.
4. It calls `reopen` with the resulting image path and, on Windows, the target interactive session information.
5. The caller evaluates the Boolean result and records any failure using its own update-state or recovery mechanisms.

The module does not wait for every target process to disappear after `ask_to_close`. Callers that need stronger coordination must perform their own process-state checks before replacing files or invoking `reopen`.

## Platform Behavior Matrix

| Concern | Windows | macOS | Other Unix-like platforms |
| --- | --- | --- | --- |
| Close request | PowerShell `CloseMainWindow()` | `SIGTERM` | `SIGTERM` |
| Close privilege | User privilege | Current process context | Current process context |
| Close timeout | 30 seconds for script execution | No module-level timeout | No module-level timeout |
| Relaunch | Session-aware launcher | Console-user launcher | Unsupported |
| Relaunch timeout | Managed by launcher helper | 10 seconds while waiting for launcher | Not applicable |
| Relaunch result | Process creation success | Launcher handoff success | Always `false` |
| Main failure signal | Warning plus Boolean for relaunch | Warning plus Boolean for relaunch | Warning plus `false` |

## Operational Considerations

### Process Identity

The close operation works with process IDs captured by the caller. Process IDs can be reused by the operating system, so callers should collect them as close to the operation as practical and avoid using stale snapshots for destructive follow-up actions.

### Interactive Sessions

Relaunching a graphical application from a background service requires a user-session boundary. Windows receives optional session and user data explicitly. macOS resolves the active console user instead. If no interactive user is available on macOS, relaunch is rejected rather than attempting to start the application under the service account.

### Best-Effort Shutdown

A close request is a request, not a kill. Applications may ignore it, lack a main window, or terminate independently before the request arrives. File replacement and relaunch logic must account for these races.

### Logging

The module uses structured tracing fields such as `pid`, `image`, `session`, and `retcode`. Operators can use these fields to distinguish process-close failures from relaunch failures without relying on unstructured message parsing.

## Source And Ownership

Platform App Close is supplied by the `openframe_agent_lib` implementation in the OpenFrame OSS Library at version `v0.0.5` in this repository's ecosystem metadata. The tenant repository runs the library's client components but does not define the Rust source shown here. For implementation changes, review the source file in the OpenFrame OSS Library and then validate the client integration that consumes it.
