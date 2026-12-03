# Executor Windows

The Executor Windows module provides the Windows-specific script execution adapter for the OpenFrame client. It converts a requested shell and privilege level into a temporary Windows script, selects the appropriate interpreter, waits for Windows file-lock conditions to clear, and dispatches the script either through the agent process or through an interactive user-elevation path.

The implementation is part of the `openframe_agent_lib` artifact assembled from the OpenFrame OSS Library and consumed by the OpenFrame client in this repository. The source examined for this document is [`clients/openframe-client/src/executor/windows/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/windows/mod.rs).

## Purpose and Scope

Executor Windows is a platform adapter rather than a complete execution service. Its public entry point, `execute_script`, coordinates the Windows-specific concerns surrounding execution:

- Supports the `powershell` and `cmd` shell names.
- Maps OpenFrame privilege modes to agent, logged-on-user, or elevated-user execution.
- Writes the submitted script to the OpenFrame application-support directory.
- Uses a PowerShell or `cmd.exe` interpreter with Windows-appropriate flags and file extensions.
- Retries transient file-read failures commonly caused by antivirus or another process scanning the script.
- Delegates normal and interactive execution to the platform process runners.
- Returns a uniform `ExecResult`, including a deterministic spawn-failure code.

The module does not define the execution request model, result model, or privilege enum. Those are supplied by the Executor Core module through `ScriptParams`, `Privilege`, and `ExecResult`.

## Position in the Client

Executor Windows is the Windows branch of the client executor. The surrounding client execution service is responsible for receiving and coordinating execution requests; this module performs the final Windows-specific preparation and dispatch. The Unix executor is a sibling platform implementation, while Executor Core supplies the shared contracts.

```mermaid
flowchart LR
    Request["Execution request"] --> Service["Client execution service"]
    Service --> Params["ScriptParams"]
    Params --> Windows["Executor Windows"]
    Windows --> Core["Executor Core contracts"]
    Windows --> Powershell["Windows interpreter resolution"]
    Windows --> Temp["Temporary script file"]
    Windows --> Normal["Normal process runner"]
    Windows --> Interactive["Interactive elevation runner"]
    Normal --> Result["ExecResult"]
    Interactive --> Result
```

## Architecture Overview

The module has one orchestration function and several small helpers. Two private submodules provide the actual process paths:

- `process` receives scripts that run with the agent process context.
- `run_as_user` receives scripts that require the logged-on user or an elevated user context. The parent module re-exports capability checks named `cannot_elevate` and `console_user_present` from this submodule.
- `executor::tempfile` supplies temporary-file naming, writing, and cleanup support.
- The platform directory helper supplies the application-support directory.
- The platform PowerShell helper resolves PowerShell and a `System32` executable path.

```mermaid
flowchart TD
    Entry["execute_script"] --> Shell["resolve_interpreter"]
    Shell -->|"supported"| Privilege["Map privilege"]
    Shell -->|"unsupported"| Failure["spawn_error"]
    Privilege --> TempFile["create_temp_script"]
    TempFile -->|"write failure"| Failure
    TempFile --> Guard["TempFileGuard"]
    Guard --> ReadCheck["wait_until_readable"]
    ReadCheck -->|"locked after retries"| Failure
    ReadCheck -->|"readable"| Mode{Run mode?}
    Mode -->|"Agent"| Normal["process::run_normal"]
    Mode -->|"User or ElevatedUser"| User["run_as_user::run_as_interactive"]
    Normal --> Result["ExecResult"]
    User --> Result
    Failure --> Result
```

## Execution Flow

### 1. Resolve the Shell

`execute_script` first calls `resolve_interpreter` with the shell name from `ScriptParams`.

| Shell name | Executable resolution | Flags | Temporary extension |
| --- | --- | --- | --- |
| `powershell` | `get_powershell_path()` | `-NonInteractive`, `-NoProfile`, `-ExecutionPolicy`, `Bypass`, `-File` | `.ps1` |
| `cmd` | `resolve_system32_exe("System32\\cmd.exe", "cmd.exe")` | `/C` | `.bat` |

Any other shell name is rejected before a temporary file is created. The error states that the shell is unsupported and identifies the expected values, `powershell` or `cmd`.

PowerShell is launched without an interactive profile and with execution-policy bypass for the generated script. The `cmd` path uses the system executable resolution helper rather than relying only on the process `PATH`.

### 2. Map the Requested Privilege

The shared privilege value determines which execution path is used:

| `Privilege` value | Windows behavior |
| --- | --- |
| `Agent` | No elevation object is created. The script uses `process::run_normal`. |
| `User` | Uses `run_as_user::Elevation::AsLoggedOn` and the interactive runner. |
| `ElevatedUser` | Uses `run_as_user::Elevation::Elevated` and the interactive runner. |

This separation is important on Windows services, where the agent process context may not be the same as the logged-on desktop user. The module therefore does not treat user execution as a simple command-line flag; it delegates it to the dedicated interactive execution implementation.

### 3. Create and Guard the Temporary Script

`create_temp_script` obtains the application-support directory through `get_app_support_directory`, creates that directory if necessary, generates a shell-specific temporary name with `temp_script_name`, and writes the supplied script using `write_temp_script`.

A `TempFileGuard` is installed immediately after successful creation. This makes cleanup part of the execution scope, including paths that return early after a subsequent failure. The module does not expose the temporary path as part of its result.

### 4. Handle Windows File Locks

Before launching an interpreter, `wait_until_readable` attempts to open the generated file. Windows may briefly deny access while antivirus software or another process scans the newly written script. The helper makes up to three attempts, waiting 200 milliseconds between retryable failures.

The retry classification treats Windows raw error codes 32 and 33 as lock conditions and code 5 as a transient access-denied condition. If the file remains locked after the retry budget, execution stops with a spawn error. A non-transient error also stops the retry loop; it is only reported as a lock failure when the final error is classified as locked.

```mermaid
sequenceDiagram
    participant E as Executor Windows
    participant F as Script file
    participant I as Interpreter runner
    E->>F: Open generated script
    alt File is readable
        F-->>E: Open succeeds
        E->>I: Launch with interpreter and flags
    else Transient lock or access denial
        F-->>E: Windows error 32, 33, or 5
        E->>E: Wait 200 milliseconds
        E->>F: Retry, up to three attempts
    else Lock remains
        F-->>E: Locked after retry budget
        E-->>E: Return spawn error
    end
```

### 5. Dispatch the Process

After the file-read check succeeds, the selected execution branch receives the interpreter descriptor, temporary script path, and original `ScriptParams`:

- Agent execution calls `process::run_normal`.
- User or elevated-user execution calls `run_as_user::run_as_interactive` with the mapped elevation mode.

The process runners are responsible for the child-process details and for producing the final `ExecResult`. Executor Windows remains responsible for selecting the correct interpreter, flags, script file, and privilege path.

## Error and Result Behavior

The private `spawn_error` helper creates an `ExecResult` with the following fixed shape:

| Field | Value on a spawn error |
| --- | --- |
| `stdout` | Empty string |
| `stderr` | Human-readable failure message |
| `retcode` | `85` |
| `timed_out` | `false` |

This result is used for an unsupported shell, a temporary-directory or script-write failure, and a script that remains locked. It distinguishes setup or dispatch failure from a script process that actually ran and returned its own exit status.

The module does not convert errors from the normal or interactive process runners itself. Those paths return the runner-provided `ExecResult` directly.

## Interfaces and Data Contracts

### `execute_script`

`execute_script(params: ScriptParams<'_>) -> ExecResult` is asynchronous and is the module's execution boundary. Its input includes the script source, requested shell, privilege, and other execution parameters consumed by the delegated process runners. Its output is the shared `ExecResult` contract.

### `Interpreter`

The internal `Interpreter` descriptor contains:

- `exe`: the resolved executable path.
- `flags`: a static slice of interpreter arguments.
- `ext`: the temporary script extension.

Keeping these values together prevents the shell executable, command-line flags, and generated file type from diverging.

### `wait_until_readable`

This helper returns `true` only when the script is still considered locked after the retry logic. A `true` result causes `execute_script` to return `spawn_error`; a `false` result permits dispatch.

## Security and Operational Considerations

- PowerShell runs with `-NoProfile` and `-NonInteractive`, reducing dependence on user profile state and avoiding profile-driven prompts.
- The temporary script uses the application-support directory instead of an unspecified current working directory.
- The temporary path is guarded for cleanup, limiting the lifetime of submitted script content.
- User-context execution is delegated to a dedicated elevation module, preserving the distinction between service execution and desktop-user execution.
- The PowerShell execution policy is explicitly set to `Bypass`; callers and operators should treat script input as privileged code and protect the upstream authorization and transport paths accordingly.
- The module waits for transient Windows file access conflicts rather than immediately reporting failure, improving reliability in environments with active endpoint protection.
- The fixed spawn error code `85` is part of the observable failure contract and should remain distinguishable from child-process exit codes.

## Testing and Maintenance Boundaries

The source file includes a test module at `mod_tests.rs`, but the supplied component excerpt does not include its contents. Tests for this module should preserve the observable boundaries rather than depend on implementation details:

- Shell resolution accepts exactly `powershell` and `cmd` and rejects other values.
- PowerShell and `cmd` use their expected flags and extensions.
- Each privilege mode selects the expected dispatch path.
- Temporary script creation uses the application-support directory and the matching extension.
- Retryable Windows file errors receive the configured retry behavior.
- Setup failures produce empty standard output, `timed_out = false`, and return code `85`.
- Temporary files are cleaned up when execution returns through either success or failure paths.

The actual process, interactive-user, temporary-file, directory, and interpreter-resolution implementations belong to their respective sibling or upstream modules. Changes to those contracts should be reviewed together with Executor Windows because this module relies on them for runtime behavior.

## Related Module Boundaries

Within the OpenFrame client, the directly relevant boundaries are:

- **Executor Core**: Defines `ScriptParams`, `Privilege`, and `ExecResult`, which are the shared input and output contracts.
- **Executor Unix**: Provides the sibling Unix-specific execution adapter and is useful for comparing cross-platform behavior.
- **Platform PowerShell**: Resolves the PowerShell executable and the system `cmd.exe` path used here.
- **Platform Directories**: Supplies the application-support directory used for generated scripts.
- **Execution Service**: Coordinates higher-level client execution requests before they reach this adapter.

These names identify module boundaries from the supplied module tree; implementation details for those modules are intentionally not duplicated here.

## Dependency and Delivery Context

The OpenFrame OSS Tenant consumes the OpenFrame OSS Library's `openframe_agent_lib` at Cargo version `v0.0.5`. The broader repository ecosystem also pins the OpenFrame OSS Library Maven components at version `7.0.11`; Executor Windows itself is Rust code from the client library. At runtime, this adapter is therefore assembled into the OpenFrame client rather than deployed as an independent service.

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Client["OpenFrame client"]
    Client --> AgentLib["openframe_agent_lib"]
    AgentLib --> Executor["Executor Windows"]
    Executor --> Windows["Windows process and user context"]
    Client --> Messaging["Execution request and result services"]
    Messaging --> Executor
```

## Source Reference

The documented implementation is maintained in the OpenFrame OSS Library at [`clients/openframe-client/src/executor/windows/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/windows/mod.rs). The OpenFrame OSS Tenant consumes the resulting client artifact; it does not duplicate this source file locally.
