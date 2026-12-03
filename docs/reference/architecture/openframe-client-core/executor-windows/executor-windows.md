# Executor Windows

Executor Windows is the Windows-specific script execution backend used by the OpenFrame client. It converts an execution request into a temporary PowerShell or Command Prompt script, waits for the file to become readable, and launches it either in the agent context or through the interactive-user elevation path.

The implementation is part of the `openframe_agent_lib` client code in the OpenFrame OSS Library. This repository runs it through its `clients/openframe-client` application. The source of record is [`clients/openframe-client/src/executor/windows/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/windows/mod.rs).

## Purpose and Scope

Executor Windows provides the platform adapter behind the client executor’s common execution model. Its responsibilities are deliberately narrow:

- Accept a borrowed `ScriptParams` value and return an `ExecResult` asynchronously.
- Recognize the supported Windows shells: `powershell` and `cmd`.
- Select the corresponding executable, flags, and temporary-file extension.
- Write the requested script into the client application-support directory.
- Tolerate short-lived Windows file locks, including locks commonly caused by antivirus scanning.
- Select normal agent execution or interactive-user execution from the requested privilege.
- Convert unsupported shells and temporary-file failures into a stable execution error result.
- Arrange cleanup of the temporary script after the execution path returns.

It does not define the common execution request model, privilege values, or result structure. Those are supplied by the Executor Core layer, specifically `ScriptParams`, `Privilege`, and `ExecResult`.

## Position in the Client

Executor Windows is one operating-system implementation in the OpenFrame client’s executor family. Executor Unix provides the corresponding Unix implementation, while Executor Core defines the shared data contract used by both paths.

```mermaid
flowchart LR
    Request["Execution request"] --> Core["Executor Core"]
    Core -->|"Windows build"| Windows["Executor Windows"]
    Core -->|"Unix build"| Unix["Executor Unix"]
    Windows --> PowerShell["PowerShell or cmd.exe"]
    Windows --> Interactive["Interactive-user runner"]
    Windows --> Result["ExecResult"]
    Unix --> Result
```

The module is therefore an execution boundary rather than a service with its own persistent state. Each invocation creates a script file, starts the selected process path, and returns the process outcome.

## Core Components

### `execute_script`

`execute_script(params: ScriptParams<'_>) -> ExecResult` is the public asynchronous entry point. The function coordinates interpreter resolution, privilege mapping, temporary-script creation, readiness checks, cleanup, and process launch.

The function follows this order:

1. Resolve the requested shell into an `Interpreter`.
2. Convert the common privilege into a Windows elevation mode.
3. Create a temporary script with a shell-specific extension.
4. Install a `TempFileGuard` so the file is cleaned up when the function exits.
5. Check whether the file can be opened for reading.
6. Dispatch to either the normal process runner or the interactive-user runner.

### `Interpreter`

`Interpreter` is an internal descriptor containing:

- `exe`: the executable path to launch.
- `flags`: static command-line flags passed to the executable.
- `ext`: the extension used for the temporary script.

Keeping these values together prevents shell selection from being duplicated between script creation and process launch.

### `resolve_interpreter`

`resolve_interpreter` accepts a shell name and returns an `Interpreter` only for the supported values:

| Shell value | Executable resolution | Flags | Script extension |
| --- | --- | --- | --- |
| `powershell` | `get_powershell_path()` | `-NonInteractive`, `-NoProfile`, `-ExecutionPolicy`, `Bypass`, `-File` | `.ps1` |
| `cmd` | `resolve_system32_exe("System32\\cmd.exe", "cmd.exe")` | `/C` | `.bat` |

Any other value produces no interpreter. `execute_script` then returns a spawn error instead of attempting to invoke an arbitrary executable.

### Temporary-Script Helpers

`win_tmp_dir` obtains the application-support directory and creates it when necessary. `create_temp_script` generates a shell-specific filename with `temp_script_name`, writes the supplied source with `write_temp_script`, and returns the resulting path.

The temporary file is guarded by `TempFileGuard`. The guard is created immediately after successful script creation, so subsequent readiness or process failures still follow the cleanup path.

### `wait_until_readable`

`wait_until_readable` performs up to three attempts to open the generated file. It returns `false` when the file is readable and `true` when it determines that the file remains locked.

Windows error codes are treated as transient when they indicate a sharing or access condition associated with a short-lived lock:

- Error `32` and error `33` are recognized as file-lock conditions.
- Error `5` is treated as a transient access failure while retrying.
- Retries are separated by 200 milliseconds.
- A warning records the attempt, error, and path when another try will be made.

The function returns a lock failure after the final transient failure. Other non-transient errors are returned immediately as a non-lock condition; the later process path is responsible for reporting its own result.

### `spawn_error`

`spawn_error` standardizes failures that occur before a child process can produce normal output. It returns:

- Empty standard output.
- The supplied message as standard error.
- Return code `85`.
- `timed_out` set to `false`.

This is used for unsupported shells, temporary-directory or script-write failures, and a script that remains locked.

## Execution Architecture

```mermaid
flowchart TD
    Params["ScriptParams"] --> Resolve["Resolve interpreter"]
    Resolve -->|"powershell"| Ps["PowerShell Interpreter"]
    Resolve -->|"cmd"| Cmd["Command Prompt Interpreter"]
    Resolve -->|"unsupported"| Error["ExecResult error, code 85"]
    Ps --> Privilege["Map privilege"]
    Cmd --> Privilege
    Privilege --> Temp["Create temporary script"]
    Temp --> Guard["Install TempFileGuard"]
    Guard --> Ready["Check file readability"]
    Ready -->|"locked after retries"| Locked["ExecResult error, code 85"]
    Ready -->|"readable"| Dispatch["Select execution path"]
    Dispatch -->|"Agent"| Normal["Normal process runner"]
    Dispatch -->|"User or ElevatedUser"| Interactive["Interactive-user runner"]
    Normal --> Outcome["ExecResult"]
    Interactive --> Outcome
    Outcome --> Cleanup["Guard cleans temporary script"]
    Error --> Cleanup
    Locked --> Cleanup
```

## Privilege Mapping

The common executor privilege is translated into the Windows-specific `Elevation` mode:

| Common privilege | Windows behavior |
| --- | --- |
| `Privilege::Agent` | No elevation mode is selected. The script uses `process::run_normal`. |
| `Privilege::User` | Uses `run_as_user::Elevation::AsLoggedOn` and the interactive runner. |
| `Privilege::ElevatedUser` | Uses `run_as_user::Elevation::Elevated` and the interactive runner. |

This mapping separates the caller-facing privilege contract from Windows process mechanics. Executor Windows does not itself implement token acquisition or desktop-session discovery; those details belong to the `run_as_user` implementation that receives the selected elevation mode.

## Process Flow

```mermaid
sequenceDiagram
    participant Caller as Client executor
    participant Windows as Executor Windows
    participant FS as Windows file system
    participant Runner as Process runner
    participant User as Interactive-user runner

    Caller->>Windows: execute_script(ScriptParams)
    Windows->>Windows: Resolve shell and privilege
    Windows->>FS: Create application-support directory
    Windows->>FS: Write temporary .ps1 or .bat file
    Windows->>FS: Open file for readiness check
    alt File remains locked
        Windows-->>Caller: ExecResult with code 85
    else File is readable
        alt Agent privilege
            Windows->>Runner: Run interpreter with temporary script
            Runner-->>Windows: Process result
        else User or ElevatedUser privilege
            Windows->>User: Run interactive interpreter with elevation
            User-->>Windows: Process result
        end
        Windows-->>Caller: ExecResult
    end
    Windows->>FS: TempFileGuard cleanup
```

## Shell Invocation Details

### PowerShell

For `powershell`, the module obtains the configured PowerShell executable path and launches it with non-interactive, profile-free execution. The execution policy is set to `Bypass` for this invocation, and `-File` identifies the generated `.ps1` file.

The selected flags are represented as static values in the interpreter descriptor:

```text
-NonInteractive -NoProfile -ExecutionPolicy Bypass -File <temporary-script>
```

The module does not construct PowerShell source code or parse PowerShell output. It writes the caller-provided script and delegates process behavior to the normal or interactive runner.

### Command Prompt

For `cmd`, the module resolves `cmd.exe` through the System32-aware platform helper and uses the `/C` flag with a generated `.bat` file:

```text
/C <temporary-script>
```

Using the System32 resolver avoids hard-coding a complete executable path in this module and keeps Windows executable resolution in the platform PowerShell utility.

## Failure and Cleanup Behavior

Failures before process launch are represented consistently by `spawn_error`:

```mermaid
flowchart TD
    Start["Start execution"] --> Shell{"Supported shell?"}
    Shell -->|"No"| Spawn["Return code 85"]
    Shell -->|"Yes"| Write{"Temporary script written?"}
    Write -->|"No"| Spawn
    Write -->|"Yes"| Lock{"File remains locked?"}
    Lock -->|"Yes"| Spawn
    Lock -->|"No"| Launch["Launch selected runner"]
    Launch --> Result["Return runner ExecResult"]
    Spawn --> Cleanup["TempFileGuard cleanup"]
    Result --> Cleanup
```

Important properties of this behavior are:

- Unsupported shell names are rejected before a file is created.
- A failure to create the application-support directory or write the script is reported as a spawn error.
- A file lock is retried before being treated as fatal, reducing sensitivity to short antivirus or indexing delays.
- The cleanup guard is held across both normal and interactive execution paths.
- A process-level failure is not rewritten by `execute_script`; it is returned by the selected runner. The standardized code `85` applies to pre-launch errors created in this module.

## Configuration and Platform Boundaries

Executor Windows relies on platform and executor helpers rather than owning their policies:

| Helper or type | Responsibility in the flow |
| --- | --- |
| `ScriptParams` | Supplies shell, source code, privilege, and other execution parameters. |
| `Privilege` | Expresses whether the script runs as the agent, logged-on user, or elevated user. |
| `ExecResult` | Carries standard output, standard error, return code, and timeout state. |
| `get_app_support_directory` | Supplies the directory used for temporary scripts. |
| `get_powershell_path` | Resolves the PowerShell executable. |
| `resolve_system32_exe` | Resolves the System32 `cmd.exe` executable. |
| `temp_script_name` | Creates a temporary filename using the selected extension. |
| `write_temp_script` | Writes the script contents to disk. |
| `TempFileGuard` | Ensures temporary-file cleanup after the operation. |
| `process::run_normal` | Runs scripts in the agent context. |
| `run_as_user::run_as_interactive` | Runs scripts in the requested interactive-user context. |

These boundaries make the module responsible for Windows orchestration while keeping file naming, process capture, elevation, and shared request modeling reusable.

## Operational Considerations

### Antivirus and File Indexing

The readiness loop explicitly anticipates a short period during which a newly written script cannot be opened because another process has it locked. The three-attempt, 200-millisecond retry policy adds a bounded delay of up to approximately 400 milliseconds between attempts before returning a lock error.

### Script Location

Temporary scripts are stored below the application-support directory rather than relying on the process-wide Windows temporary directory. The directory is created on demand, and the returned path is protected by the cleanup guard for the lifetime of the execution call.

### Shell Validation

Only the exact shell names `powershell` and `cmd` are accepted. Shell names are case-sensitive in the match performed by `resolve_interpreter`; callers must normalize their input if a case-insensitive interface is required.

### Security Context

The module supports three caller-visible privilege modes, but the actual Windows security transition is delegated to the interactive runner. Operators troubleshooting elevation should therefore inspect both the requested `Privilege` and the availability of the logged-on user session handled by `run_as_user`.

## Testing and Maintenance Notes

The source declares a Windows executor test module through `mod_tests.rs`. Changes to shell flags, temporary-file handling, error code `85`, retry behavior, or privilege dispatch should be accompanied by tests covering:

- PowerShell interpreter resolution and `.ps1` selection.
- Command Prompt interpreter resolution and `.bat` selection.
- Rejection of unsupported shell values.
- Temporary-directory creation and script writing failures.
- Locked-file retry and final failure behavior.
- Agent versus interactive-user privilege routing.
- Cleanup after both successful and failed execution paths.

The most sensitive compatibility points are the exact shell strings, Windows error codes used by the readiness check, and the static command-line flags passed to each interpreter.

## Summary

Executor Windows is a small but security-sensitive adapter that turns OpenFrame client execution parameters into Windows process launches. It validates the shell, creates a correctly typed temporary script, waits out short-lived file locks, maps privilege to the appropriate runner, and returns a common `ExecResult`. The design keeps Windows-specific concerns localized while allowing the broader client execution service to use the same executor contract across operating systems.
