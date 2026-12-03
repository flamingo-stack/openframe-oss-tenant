# Executor Unix

The Executor Unix module is the Unix-specific script runner used by the OpenFrame client. It turns a platform-neutral `ScriptParams` request into a short-lived executable script, applies the requested environment and execution identity, delegates process execution to the timeout-aware process runner, and returns a normalized `ExecResult`.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The source file is [`clients/openframe-client/src/executor/unix/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/unix/mod.rs).

## Purpose and Scope

Executor Unix provides the Unix process boundary for remote script execution. Its responsibilities are deliberately narrow:

- Resolve the requested execution privilege into a Unix `RunAs` identity.
- Normalize Windows-style line endings before writing the script.
- Create a temporary script beside the running client executable.
- Restrict the script permissions to owner-only access.
- Change script ownership when execution is requested as another Unix user.
- Apply caller-provided arguments and environment variables.
- Configure process pre-execution behavior for the selected identity.
- Run the script with a timeout.
- Convert setup and spawn failures into the common `ExecResult` representation.
- Remove the temporary script through a cleanup guard when execution leaves the function.

The module does not define the request model, remote message transport, result publication, or the process timeout algorithm. Those concerns belong to the surrounding executor and service layers.

## Position in the Client Architecture

The module sits below `ExecutionService` and the common executor types. `ExecutionService::execute` resolves the request timeout and privilege, constructs `ScriptParams`, invokes the platform-selected `execute_script`, and maps the returned `ExecResult` into an `RmmResult`.

The Unix implementation is one branch of the platform executor. The sibling Windows implementation performs analogous work with Windows interpreters and elevation behavior, but it is not used for Unix builds.

```mermaid
flowchart TD
    Request["ExecutionRequest"] --> Service["ExecutionService::execute"]
    Service --> Params["ScriptParams"]
    Params --> Dispatch["Platform executor dispatch"]
    Dispatch --> Unix["Executor Unix::execute_script"]
    Dispatch --> Windows["Executor Windows::execute_script"]
    Unix --> Result["ExecResult"]
    Windows --> Result
    Result --> Rmm["RmmResult"]
```

## Core Types and Contract

Executor Unix consumes and produces the shared executor types from the OpenFrame client library.

### ScriptParams

`ScriptParams<'a>` is a borrowed execution request containing:

| Field | Role in Executor Unix |
| --- | --- |
| `code` | Script source written to the temporary file after CRLF normalization. |
| `shell` | Part of the cross-platform contract; the Unix implementation does not inspect it in the shown code. |
| `args` | Positional arguments passed to the temporary script command. |
| `timeout_secs` | Maximum execution duration passed to `execute_with_timeout`. |
| `privilege` | Requested execution identity resolved by `resolve_run_as`. |
| `env_vars` | Environment assignments applied to the child command. |

### Privilege

The common `Privilege` enum includes `Agent` and `User` on Unix. `ElevatedUser` is conditionally available for Windows builds. Executor Unix converts the requested value through `resolve_run_as`, which yields either the agent identity or a concrete Unix user represented by `RunAs::User`.

### ExecResult

`ExecResult` is the platform-neutral result envelope:

| Field | Meaning |
| --- | --- |
| `stdout` | Captured standard output. |
| `stderr` | Captured standard error, including setup failures. |
| `retcode` | Process exit code or the module's startup-failure sentinel. |
| `timed_out` | Whether the timeout runner terminated the execution because its deadline elapsed. |

A setup or spawn failure is represented with empty standard output, the error text in `stderr`, return code `85`, and `timed_out: false`. `ExecutionService` recognizes return code `85` as a script-start failure and copies the diagnostic into the higher-level result error field.

## Execution Flow

The main function is asynchronous because privilege resolution and process execution are asynchronous operations.

```mermaid
flowchart TD
    Start["Receive ScriptParams"] --> Identity["Resolve RunAs identity"]
    Identity -->|"failure"| SpawnError["Return startup ExecResult"]
    Identity --> Normalize["Normalize CRLF to LF"]
    Normalize --> Write["Write temporary script"]
    Write --> Permissions["Set mode 0700"]
    Permissions --> Ownership["Chown when running as another user"]
    Ownership --> Guard["Register TempFileGuard"]
    Guard --> Command["Build command and append args"]
    Command --> Environment["Apply environment variables"]
    Environment --> Preexec["Configure pre-execution identity"]
    Preexec -->|"failure"| SpawnError
    Preexec --> Run["Execute with timeout"]
    Run --> Outcome["Return ExecResult"]
```

### 1. Resolve the Execution Identity

`resolve_run_as(params.privilege)` determines the Unix identity before any temporary file is created. If resolution fails, `execute_script` returns immediately through `spawn_error`. This prevents a script from being written when the requested execution context cannot be established.

The resolved `RunAs` value is used twice:

1. `create_temp_script` uses it to assign ownership when the target is a specific user.
2. `configure_preexec` uses it to configure the child process before execution.

### 2. Normalize Script Text

`normalize_line_endings` replaces every carriage-return/line-feed pair with a line feed. This makes scripts received with Windows-style line endings suitable for Unix execution without changing other content.

The function does not otherwise parse, validate, or rewrite the script. Shell semantics remain the responsibility of the script itself and the executable format it declares.

### 3. Create and Secure the Temporary Script

`create_temp_script` performs the following operations:

1. Resolves the current client executable with `std::env::current_exe`.
2. Uses the executable's parent directory as the temporary script directory.
3. Generates a path through `temp_script_name("sh")`.
4. Writes the normalized source bytes.
5. Sets Unix permissions to octal `0700`.
6. If the run identity is `RunAs::User`, changes the file owner and group to the target user's UID and GID.

The temporary file is therefore colocated with the client executable rather than written to a system temporary directory. The function reports contextual errors for executable discovery, missing parent directories, file writing, permission changes, and ownership changes.

### 4. Register Cleanup

After successful creation, `execute_script` constructs a `TempFileGuard` containing the path. The guard remains alive for the remainder of the function, including asynchronous process execution. Its purpose is to ensure the temporary script is cleaned up when the execution path returns, including error paths.

### 5. Build the Command

`build_script_command` creates a `tokio::process::Command` whose executable is the temporary script path and appends `params.args` as command arguments. Unlike the Windows implementation, the Unix function shown here does not resolve a separate shell interpreter from `params.shell`; the script is launched directly as an executable file.

### 6. Apply Environment and Pre-Execution Configuration

`apply_env_vars` adds the requested environment variables to the command. Then `configure_preexec` configures platform-specific child-process behavior for the resolved `RunAs` identity.

If pre-execution configuration fails, no process is submitted to the timeout runner and the function returns the standard startup-failure result.

### 7. Execute with a Timeout

The configured command and `params.timeout_secs` are passed to `execute_with_timeout`. That helper owns the actual asynchronous process lifecycle, output collection, exit-code handling, and timeout reporting. Executor Unix returns its result without reshaping it.

## Process Interaction

The following diagram separates responsibilities between the Unix module and the helpers it assembles.

```mermaid
sequenceDiagram
    participant S as ExecutionService
    participant U as Executor Unix
    participant R as RunAs Resolver
    participant F as Temp Script Functions
    participant C as Child Command
    participant T as Timeout Runner

    S->>U: execute_script(ScriptParams)
    U->>R: resolve_run_as(privilege)
    R-->>U: RunAs or error
    U->>F: normalize_line_endings and create_temp_script
    F-->>U: script path
    U->>U: register TempFileGuard
    U->>C: build command with arguments
    U->>C: apply environment variables
    U->>C: configure pre-execution identity
    U->>T: execute_with_timeout(command, timeout_secs)
    T-->>U: ExecResult
    U-->>S: ExecResult
    S-->>S: map result to RmmResult
```

## Error Handling

Executor Unix distinguishes startup failures from ordinary script results through the sentinel return code `85`.

| Failure point | Result behavior |
| --- | --- |
| Run-as resolution | Empty output, diagnostic in `stderr`, return code `85`, not timed out. |
| Current executable lookup | Same startup-failure result. |
| Executable parent lookup | Same startup-failure result. |
| Temporary script write | Same startup-failure result. |
| Permission update | Same startup-failure result. |
| Ownership update | Same startup-failure result. |
| Pre-execution configuration | Same startup-failure result. |
| Script execution | Result returned by `execute_with_timeout`, including process output and timeout state. |
| Script exits non-zero | Normal execution result with the process exit code; this is not automatically a startup failure. |

`spawn_error` centralizes the startup representation. At the service boundary, `ExecutionService::execute` checks for return code `85`, logs that the script did not start, and sets the higher-level `error` field. A script that starts and exits with a non-zero code remains an execution result rather than a spawn error.

## Security and Reliability Properties

### File Access Protection

The temporary script is assigned mode `0700`, restricting read, write, and execute access to its owner. When a specific user is selected, the file is also chowned to that user's UID and GID. These operations reduce the chance that another local account can read or modify script contents during execution.

### Identity Consistency

The same resolved identity informs both file ownership and child-process setup. This keeps the script artifact and process identity aligned for user-mode execution.

### Cleanup on Return

`TempFileGuard` is installed immediately after successful file creation and remains in scope across asynchronous execution. This makes cleanup independent of whether the process completes normally or an error is returned later.

### Bounded Execution

The timeout is passed to the dedicated timeout runner rather than implemented in the Unix module. This keeps timeout behavior centralized across platform-specific executors while preserving the `timed_out` result flag.

### Diagnostic Preservation

The module places setup diagnostics in `stderr` instead of discarding them. The caller can therefore distinguish a failure to start from an empty-output script or a script that produced no standard output.

## Boundary With Adjacent Modules

The module tree identifies several adjacent components that participate in the broader execution path:

- **Executor Core** defines `ExecResult`, `Privilege`, and `ScriptParams`, the contract implemented by Executor Unix.
- **Executor Windows** provides the other platform-specific `execute_script` implementation. It resolves a Windows interpreter and elevation mode rather than launching the Unix executable path directly.
- **Models Execution** defines request and result-domain structures such as `ExecutionRequest`, `RmmResult`, privilege policy, shell, arguments, and environment variables.
- **Services Execution** coordinates running-script tracking, timeout defaults, privilege resolution, platform dispatch, and conversion to the remote-management result.
- **Listener Execution** receives execution-related messages and starts the service-level processing path before the platform executor is reached.
- **Logging Core** and related logging modules receive diagnostics from the surrounding client services; Executor Unix itself only returns diagnostic text and does not publish logs directly.

These modules are referenced by name rather than linked because their documentation files were not provided or generated in this run.

## Operational Considerations

### Timeout Selection

At the service boundary, a request timeout of zero is converted to 900 seconds. Positive values are bounded to the `u32` range before they become `ScriptParams.timeout_secs`. Executor Unix consumes that already-normalized value.

### Script Location Requirements

Because the temporary script is created in the directory containing the current executable, the client must have permission to write there and change permissions on the resulting file. User-mode execution additionally requires the ability to change ownership to the selected UID and GID.

### Shell Expectations

The Unix implementation receives a cross-platform `shell` field but the shown function does not select an interpreter from it. Consumers should therefore treat the script's executable format and contents as significant on Unix. Shell selection behavior should not be inferred from the Windows implementation.

### Concurrent Executions

The generated name comes from `temp_script_name("sh")`, and the service layer tracks running scripts separately. The Unix module itself does not expose a concurrency limit or deduplication policy; those policies belong to the execution service and its callers.

## Source Reference

- [Executor Unix source in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/unix/mod.rs)

The implementation is consumed through the `openframe_agent_lib` Cargo artifact at version `v0.0.5` as recorded for the OpenFrame OSS Tenant repository.
