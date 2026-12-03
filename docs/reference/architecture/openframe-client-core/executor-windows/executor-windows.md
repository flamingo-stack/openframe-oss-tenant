# Executor Windows

The Executor Windows module runs agent-managed scripts on Windows hosts. It selects a supported Windows command interpreter, materializes the requested script in the client application-support directory, waits for transient filesystem locks to clear, and delegates execution either to the agent process or to an interactive user context.

The module is implemented in the upstream OpenFrame client library and consumed by the OpenFrame client in this repository. Its source is [`executor/windows/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/windows/mod.rs).

## Purpose and Scope

Executor Windows is the Windows-specific execution adapter for the client execution service. It translates a platform-neutral `ScriptParams` request into a Windows process launch while preserving a common `ExecResult` response shape.

Its responsibilities are:

- Accept PowerShell and Command Prompt scripts.
- Resolve the interpreter executable and its platform-specific flags.
- Create a temporary `.ps1` or `.bat` script under the client application-support directory.
- Tolerate short-lived Windows file locks, such as antivirus scanning locks, before launch.
- Select agent, logged-on-user, or elevated-user execution.
- Return launch and execution outcomes as `ExecResult`.
- Ensure the temporary script is cleaned up through `TempFileGuard`.

The module does not define the request model, the shared result model, or the higher-level scheduling and delivery behavior. Those concerns belong to the surrounding executor and execution-service components.

## Position in the Client

The client receives execution work through its broader execution pipeline. The Windows adapter is selected when the client is running on Windows and the request needs a Windows shell.

```mermaid
flowchart LR
    Request["Execution request"] --> Params["ScriptParams"]
    Params --> Service["Execution service"]
    Service --> Adapter["Executor Windows"]
    Adapter --> Result["ExecResult"]
    Result --> Delivery["Result and delivery pipeline"]
```

The module is a platform sibling of the Executor Unix module. Both adapters consume the shared executor types, but only Executor Windows handles Windows interpreter resolution and Windows-specific interactive elevation.

## Architecture Overview

```mermaid
flowchart TD
    Entry["execute_script"] --> Resolve["Resolve interpreter"]
    Resolve --> Temp["Create temporary script"]
    Temp --> Lock["Check script readability"]
    Lock --> Privilege["Select execution context"]
    Privilege --> Normal["Run in agent context"]
    Privilege --> Interactive["Run as logged-on or elevated user"]
    Normal --> Outcome["ExecResult"]
    Interactive --> Outcome
    Temp --> Cleanup["TempFileGuard cleanup"]
```

### Main Components

| Component | Role |
| --- | --- |
| `execute_script` | Coordinates interpreter selection, temporary-file creation, lock handling, privilege selection, and delegation. |
| `Interpreter` | Holds the executable path, launch flags, and script extension for a supported shell. |
| `resolve_interpreter` | Maps `powershell` and `cmd` to Windows launch configuration. |
| `create_temp_script` | Creates the application-support directory and writes the script with the selected extension. |
| `wait_until_readable` | Detects transient Windows sharing or access locks before process launch. |
| `process::run_normal` | Delegates agent-context execution. |
| `run_as_user::run_as_interactive` | Delegates execution in a logged-on-user or elevated context. |
| `spawn_error` | Converts setup and unsupported-shell failures into a deterministic `ExecResult`. |

The `job`, `process`, and `run_as_user` modules are private implementation modules of the upstream Executor Windows package. Their detailed behavior is intentionally behind the `execute_script` boundary.

## Input Contract

Executor Windows receives `ScriptParams` from the shared executor core:

| Field | Meaning |
| --- | --- |
| `code` | Script source to write and execute. |
| `shell` | Interpreter selector. Supported values are `powershell` and `cmd`. |
| `args` | Arguments supplied to the selected execution path. |
| `timeout_secs` | Execution timeout passed to the delegated runner. |
| `privilege` | Requested execution context. |
| `env_vars` | Environment-variable entries passed to the delegated runner. |

The module supports the Windows-specific privilege variants exposed by the shared `Privilege` type:

- `Agent`: run in the client agent context.
- `User`: run as the logged-on interactive user.
- `ElevatedUser`: run as an elevated interactive user.

The shared `ExecResult` contains `stdout`, `stderr`, `retcode`, and `timed_out`. Executor Windows uses this shape for both delegated execution and local setup failures.

## Interpreter Resolution

The shell selector is exact and case-sensitive.

| Shell selector | Executable resolution | Flags | Temporary extension |
| --- | --- | --- | --- |
| `powershell` | `get_powershell_path()` | `-NonInteractive`, `-NoProfile`, `-ExecutionPolicy`, `Bypass`, `-File` | `.ps1` |
| `cmd` | `resolve_system32_exe("System32\\cmd.exe", "cmd.exe")` | `/C` | `.bat` |

PowerShell is launched without profile loading and in non-interactive mode. Its execution policy is set to `Bypass` for the launched script. Command Prompt uses the system `cmd.exe` resolution path rather than relying on an arbitrary executable found earlier in the search path.

Unsupported shell names do not reach process creation. They produce an error result with the message identifying the unsupported shell and the accepted values.

```mermaid
flowchart TD
    Shell["params.shell"] --> Decision{{"Supported shell?"}}
    Decision -->|"powershell"| Ps["PowerShell interpreter and .ps1"]
    Decision -->|"cmd"| Cmd["System cmd.exe and .bat"]
    Decision -->|"anything else"| Error["spawn_error"]
```

## Temporary Script Lifecycle

The module writes scripts into the directory returned by `get_app_support_directory()`. The directory is created if it does not exist. A generated name comes from `temp_script_name`, and the script body is written by `write_temp_script`.

A `TempFileGuard` is created immediately after successful writing. This establishes cleanup ownership before the script is launched, so both normal execution and later failures retain the same cleanup path.

```mermaid
sequenceDiagram
    participant Caller as Caller
    participant Executor as Executor Windows
    participant Files as Application support directory
    participant Runner as Windows process runner

    Caller->>Executor: execute_script(ScriptParams)
    Executor->>Files: create directory if needed
    Executor->>Files: write temporary .ps1 or .bat
    Executor->>Files: check readability
    Executor->>Runner: launch selected interpreter
    Runner-->>Executor: stdout, stderr, exit code, timeout state
    Executor-->>Caller: ExecResult
    Executor->>Files: remove temporary script through guard
```

The temporary script contains the caller-provided code. Arguments and environment variables are handled by the delegated process or interactive runner rather than by `create_temp_script` itself.

## File-Lock Tolerance

Windows security software and other processes can briefly hold a newly written script. `wait_until_readable` probes the file before launch:

1. It tries to open the file.
2. It treats Windows error codes `32` and `33` as sharing or lock conditions.
3. It treats error code `5` as a transient access condition during the retry window.
4. It retries up to three attempts.
5. It waits 200 milliseconds between retry attempts.
6. It returns a lock failure when the file remains locked at the end of the retry window.

A successful open allows execution to continue. Non-transient errors are not repeatedly retried. If the file remains locked, `execute_script` returns a setup failure rather than launching a potentially unreadable script.

```mermaid
flowchart TD
    Probe["Open temporary script"] --> Readable{{"Readable?"}}
    Readable -->|"yes"| Launch["Continue to launch"]
    Readable -->|"transient lock and retries remain"| Delay["Wait 200 milliseconds"]
    Delay --> Probe
    Readable -->|"persistent lock or final retry"| Locked["Return locked-file error"]
```

## Privilege Routing

Privilege selection is performed after the temporary script has been prepared and checked:

```mermaid
flowchart TD
    Request["Privilege request"] --> Kind{{"Privilege kind"}}
    Kind -->|"Agent"| Normal["process::run_normal"]
    Kind -->|"User"| LoggedOn["run_as_interactive as logged-on user"]
    Kind -->|"ElevatedUser"| Elevated["run_as_interactive with elevation"]
    Normal --> Result["ExecResult"]
    LoggedOn --> Result
    Elevated --> Result
```

`Privilege::Agent` maps to no elevation request and uses the normal process runner. `Privilege::User` maps to `Elevation::AsLoggedOn`. `Privilege::ElevatedUser` maps to `Elevation::Elevated`.

The interactive path is responsible for the Windows-specific mechanics of locating a usable interactive session and requesting elevation. Executor Windows only selects the mode and delegates the launch.

## Error and Result Semantics

Local setup failures are represented by `spawn_error`, which returns:

| Field | Value for a local setup failure |
| --- | --- |
| `stdout` | Empty string |
| `stderr` | Human-readable failure message |
| `retcode` | `85` |
| `timed_out` | `false` |

This result is used for unsupported shells, temporary-directory creation failures, temporary-script write failures, and a script that remains locked. Process-level failures and timeout outcomes are produced by the delegated runners and retain the same `ExecResult` contract.

The module distinguishes setup failure from a command that ran and returned a non-zero exit code. Setup failures happen before the interpreter is launched; command outcomes are returned by `process::run_normal` or `run_as_user::run_as_interactive`.

## End-to-End Process Flow

```mermaid
flowchart TD
    Start["Receive ScriptParams"] --> Interpreter["Resolve powershell or cmd"]
    Interpreter --> Supported{{"Interpreter found?"}}
    Supported -->|"no"| Unsupported["ExecResult with retcode 85"]
    Supported -->|"yes"| Write["Create and write temporary script"]
    Write --> Written{{"Write succeeded?"}}
    Written -->|"no"| WriteError["ExecResult with retcode 85"]
    Written -->|"yes"| Guard["Install TempFileGuard"]
    Guard --> Check["Check readability with bounded retries"]
    Check --> Available{{"File available?"}}
    Available -->|"no"| LockError["ExecResult with retcode 85"]
    Available -->|"yes"| Select["Map privilege to runner"]
    Select --> Run["Run interpreter"]
    Run --> Return["Return delegated ExecResult"]
    Unsupported --> Cleanup["Guard cleanup when present"]
    WriteError --> Cleanup
    LockError --> Cleanup
    Return --> Cleanup
```

## Operational Considerations

### Shell Selection

Callers must use the exact selectors `powershell` or `cmd`. Any other selector is rejected before a process is created.

### Script Encoding and Content

The module delegates script writing to the shared temporary-script helpers. Callers should provide code appropriate for the selected interpreter and should not assume that PowerShell syntax is valid for Command Prompt or vice versa.

### Application-Support Storage

Temporary files are placed under the client application-support directory, not an arbitrary system temporary directory. The directory must be creatable and writable by the client execution context.

### Antivirus and File Scanning

The bounded readability retry is designed for short-lived Windows file locks. It is not an indefinite wait. Persistent access failures are surfaced as setup errors.

### Privilege Requirements

User and elevated-user execution depend on an available interactive Windows session and the capabilities of the delegated `run_as_user` implementation. Agent execution avoids that interactive-session requirement but runs with the agent context.

### Cleanup

Temporary script ownership is guarded with `TempFileGuard`. Operational diagnostics should therefore focus on the original execution or filesystem error rather than assuming that a temporary script remains available after the call returns.

## Relationship to Neighboring Components

- The shared Executor Core defines `ScriptParams`, `Privilege`, and `ExecResult`.
- The Executor Unix module provides the corresponding non-Windows execution strategy.
- The client Execution Service coordinates execution requests and tracks running scripts around the platform-specific adapter.
- Windows PowerShell utilities resolve the PowerShell executable and system-directory executables.
- The temporary-script helpers provide generated names, file writing, and cleanup ownership.

These components are part of the OpenFrame client library artifact `openframe_agent_lib`; the tenant service consumes that library through its client application rather than reimplementing Windows process execution locally.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`:

- [Executor Windows implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/windows/mod.rs)
