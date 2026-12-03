# Executor Unix

The Executor Unix module provides the Unix-specific implementation for running client scripts. It converts a script payload into a short-lived executable file, applies the requested environment and privilege context, executes the file asynchronously with a timeout, and returns a normalized execution result.

The implementation belongs to the `openframe_agent_lib` client library consumed by the OpenFrame client. Its source is [executor/unix/mod.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/unix/mod.rs).

## Purpose and Scope

Executor Unix is the platform adapter behind script execution on Unix-like systems. It is responsible for the Unix execution mechanics, while shared executor types define the request and response contracts:

- `ScriptParams` supplies script text, arguments, timeout, privilege, and environment variables.
- `Privilege` selects the execution identity, such as the agent or console user.
- `ExecResult` reports standard output, standard error, the process return code, and whether execution timed out.

The module does not implement command routing, scheduling, delivery acknowledgements, or result persistence. Those concerns belong to higher-level client services. The Unix adapter begins once a caller has decided that a script should run and ends when the process result is available.

## Position in the Client

The module is the Unix branch of the client executor. The corresponding Windows implementation is represented by the Executor Windows module in the same client library, while Executor Core defines the cross-platform parameter and result types. The execution service and command-handling layers can use this adapter without embedding Unix-specific process, filesystem, ownership, or timeout logic.

```mermaid
flowchart LR
    Request["Execution request"] --> Service["Client execution service"]
    Service --> Params["ScriptParams"]
    Params --> Unix["Executor Unix"]
    Unix --> Process["Unix child process"]
    Process --> Result["ExecResult"]
    Result --> Service
```

## Core Component

### `execute_script`

`execute_script(params: ScriptParams<'_>) -> ExecResult` is the public asynchronous entry point. Its responsibilities are deliberately staged:

1. Resolve the operating-system execution identity from `params.privilege`.
2. Normalize Windows-style CRLF line endings to Unix LF line endings.
3. Create a temporary script beside the current executable.
4. Register cleanup for the temporary file.
5. Build a process command for the temporary script and append caller arguments.
6. Apply requested environment variables.
7. Configure the process pre-execution context for the selected identity.
8. Run the command with the requested timeout.
9. Return the process result or a standardized spawn/setup error.

The `shell` field is present in the shared `ScriptParams` contract, but the shown Unix implementation does not read it. The command is created from the temporary script path directly rather than by constructing a separate shell command in `build_script_command`.

## Execution Architecture

```mermaid
flowchart TD
    Input["ScriptParams"] --> Identity["Resolve RunAs"]
    Identity --> Normalize["Normalize line endings"]
    Normalize --> Temp["Create temporary script"]
    Temp --> Permissions["Set mode 0700"]
    Permissions --> Ownership["Apply user ownership when required"]
    Ownership --> Command["Build process command"]
    Input --> Arguments["Read args and environment"]
    Arguments --> Command
    Command --> Preexec["Configure pre-execution context"]
    Preexec --> Timed["Execute with timeout"]
    Timed --> Output["ExecResult"]
    Timed --> Cleanup["TempFileGuard cleanup"]
```

## Input Contract

`ScriptParams` contains the execution inputs used by this adapter:

| Field | Role in Executor Unix |
| --- | --- |
| `code` | Script source written to the temporary file after CRLF normalization. |
| `shell` | Part of the shared cross-platform contract; not directly consumed by the shown Unix implementation. |
| `args` | Arguments appended to the temporary script command in their existing order. |
| `timeout_secs` | Maximum execution duration passed to the asynchronous process runner. |
| `privilege` | Determines the `RunAs` context and pre-execution configuration. |
| `env_vars` | Environment entries applied to the child command before launch. |

The function accepts a borrowed parameter object, so the input remains owned by the caller and is only needed for the duration of the asynchronous execution operation.

## Run-As and Privilege Handling

Before any script file is created, `execute_script` calls `resolve_run_as(params.privilege)`. This ordering prevents the module from creating a script when the requested execution identity cannot be resolved.

The resolved `RunAs` value is then used in two places:

- During temporary-file creation, a user-specific execution context causes the file to be assigned to the resolved user's UID and GID.
- During process setup, `configure_preexec` applies the process pre-execution configuration associated with that identity.

If either resolution or pre-execution configuration fails, execution stops and the function returns a spawn error. The module also re-exports `console_user_present` from the Unix run-as implementation for use by other client components that need to determine whether a console user is available.

```mermaid
flowchart TD
    Privilege["Privilege"] --> Resolve["resolve_run_as"]
    Resolve --> Agent["Agent context"]
    Resolve --> User["Console user context"]
    Agent --> Configure["configure_preexec"]
    User --> Chown["Set script UID and GID"]
    Chown --> Configure
    Configure --> Launch["Launch child process"]
```

## Temporary Script Lifecycle

The script is materialized beside the running executable rather than passed as an inline command string. The path is constructed as follows:

1. Resolve the current executable with `std::env::current_exe`.
2. Obtain its parent directory.
3. Generate a temporary shell-script filename with `temp_script_name("sh")`.
4. Write the normalized script bytes to that path.
5. Set Unix permissions to octal `0700`.
6. If running as a specific user, change the file owner to that user's UID and GID.

A `TempFileGuard` is created immediately after successful file creation. Its purpose is to ensure the temporary path is cleaned up when the function exits, including after process failures or timeout handling. The guard is held until `execute_with_timeout` returns.

The file permissions provide owner-only read, write, and execute access. Ownership changes are treated as setup requirements rather than best-effort operations: a failed write, permission update, or ownership change returns an error and prevents process launch.

## Command Construction

`build_script_command` creates a `tokio::process::Command` using the temporary script path as the executable and appends all supplied arguments. It does not concatenate arguments into a command-line string. This preserves argument boundaries and avoids introducing an additional quoting or shell-expansion layer in this function.

Environment variables are applied after command construction through `apply_env_vars`. The Unix module therefore separates three concerns:

- executable path and argument construction,
- environment mutation,
- privilege and pre-execution setup.

## Timeout and Result Handling

The fully configured command is passed to `execute_with_timeout(cmd, params.timeout_secs)`. The process helper owns the asynchronous wait and timeout behavior; Executor Unix forwards its result without reshaping it.

The shared `ExecResult` contract contains:

| Field | Meaning |
| --- | --- |
| `stdout` | Captured standard output. |
| `stderr` | Captured standard error. |
| `retcode` | Process return code or the module's setup-error code. |
| `timed_out` | Indicates whether execution ended because the timeout was reached. |

A timeout is therefore distinct from a setup or spawn failure. A process result returned by the timeout helper is preserved, while failures that occur before that helper is called are converted by `spawn_error`.

```mermaid
sequenceDiagram
    participant Caller
    participant Unix as Executor Unix
    participant File as Temporary file
    participant Child as Unix process
    Caller->>Unix: execute_script(ScriptParams)
    Unix->>Unix: Resolve RunAs
    Unix->>File: Write and secure script
    Unix->>Child: Build command, env, and pre-exec context
    Child-->>Unix: stdout, stderr, return code, or timeout
    Unix->>File: Cleanup through TempFileGuard
    Unix-->>Caller: ExecResult
```

## Error Semantics

The private `spawn_error` helper converts setup failures into a consistent `ExecResult`:

- `stdout` is an empty string.
- `stderr` contains the formatted error message.
- `retcode` is `85`.
- `timed_out` is `false`.

This path is used when run-as resolution, temporary-script creation, or pre-execution configuration fails. It is not used for ordinary non-zero process exit statuses returned by the child process, and it does not mark setup failures as timeouts.

The implementation adds contextual messages to filesystem failures, including failures to resolve the executable, find its parent directory, write the script, set permissions, or change ownership. These messages are surfaced through `ExecResult.stderr`.

## Security and Reliability Characteristics

Executor Unix has several important operational properties:

- **Private temporary artifact:** the script is given owner-only `0700` permissions.
- **Explicit ownership:** user execution can assign the script to the same UID and GID used for the process.
- **No partial launch after setup failure:** each setup stage returns before process execution if it fails.
- **Argument preservation:** arguments are passed through the process API rather than interpolated into a string.
- **Bounded execution:** the timeout is delegated to the asynchronous process runner.
- **Cleanup scope:** the temporary-file guard remains active across the process execution call.
- **Line-ending normalization:** CRLF input is converted to LF before execution, avoiding carriage-return characters at Unix line boundaries.

The module still executes caller-provided script code with the requested privileges. Callers must therefore validate authorization, privilege policy, script origin, and environment values before invoking this adapter. Executor Unix provides execution mechanics; it is not an authorization boundary by itself.

## End-to-End Process Flow

```mermaid
flowchart TD
    Start["Receive ScriptParams"] --> RunAs["Resolve requested identity"]
    RunAs -->|"Failure"| Error["Return retcode 85"]
    RunAs -->|"Success"| Lines["Convert CRLF to LF"]
    Lines --> Write["Write temporary script"]
    Write --> Mode["Set 0700 permissions"]
    Mode --> Owner["Set user ownership when applicable"]
    Owner --> Build["Build executable command and args"]
    Build --> Env["Apply environment variables"]
    Env --> Preexec["Configure pre-execution context"]
    Preexec -->|"Failure"| Error
    Preexec --> Execute["Execute with timeout"]
    Execute --> Return["Return process ExecResult"]
    Write -->|"Failure"| Error
    Return --> Cleanup["Guard removes temporary file"]
    Error --> Cleanup
```

## Integration Boundaries

Executor Unix is best understood as a leaf execution component in the client runtime:

- The execution service supplies the request and owns higher-level concurrency or lifecycle decisions.
- The execution model defines the wire-level script and privilege concepts that are eventually converted into `ScriptParams`.
- Executor Core supplies the platform-neutral `ScriptParams`, `Privilege`, and `ExecResult` types.
- The Unix process, run-as, environment, and temporary-file helpers provide implementation details used only during local execution.
- Result delivery, logging, and NATS publication occur outside this module and should consume the returned `ExecResult` through their respective client services.

No internal documentation links are included here because the supplied module tree identifies sibling modules but does not verify generated documentation files for them. Refer to the corresponding client-library source modules for those contracts when tracing beyond Executor Unix.

## Maintenance Notes

When changing this module, preserve the following invariants:

1. Resolve the execution identity before creating a temporary script.
2. Keep the temporary file protected and covered by `TempFileGuard` for the complete execution lifetime.
3. Apply arguments and environment values without converting them into an interpolated shell string.
4. Keep setup failures distinct from child-process exit results and timeouts.
5. Preserve the `ExecResult` contract so higher-level execution and delivery services remain platform-independent.
6. Keep Unix-specific behavior here rather than leaking it into shared Executor Core types.

The authoritative implementation is the pinned source file linked in the introduction. Changes to helper behavior in the Unix process, run-as, environment, or temporary-file modules should be reviewed together with this entry point because each helper contributes directly to the execution lifecycle described above.
