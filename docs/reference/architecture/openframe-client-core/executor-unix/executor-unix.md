# Executor Unix

The Executor Unix module is the Unix-specific script execution backend used by the OpenFrame client. It converts a script request into a temporary executable shell script, applies requested arguments and environment variables, optionally prepares execution under a resolved Unix user, and delegates process execution to a timeout-aware runner.

The implementation belongs to the `openframe_agent_lib` artifact consumed by the OpenFrame client. The source file is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/unix/mod.rs).

## Purpose and Scope

Executor Unix provides the platform adapter behind `execute_script`. Its responsibilities are deliberately narrow:

- Resolve the requested privilege from Executor Core into a Unix execution identity.
- Normalize Windows-style carriage-return and line-feed endings before execution.
- Create a uniquely named temporary shell script beside the current client executable.
- Make the script executable and, when required, change its ownership to the target user.
- Construct a process command with positional arguments.
- Apply caller-provided environment variables.
- Configure process startup for the selected execution identity.
- Run the process with the requested timeout.
- Convert setup or process-launch failures into the common execution result shape.
- Remove the temporary script through a cleanup guard when execution leaves scope.

The module does not define the common request or result model. Those abstractions belong to Executor Core. It also does not expose a Unix command-line interface; it is an asynchronous library function invoked by higher-level client execution services.

## Position in the Client

Executor Unix is one platform implementation under the OpenFrame client executor. The sibling Windows implementation provides the corresponding Windows-specific behavior, while Executor Core supplies the platform-neutral inputs and output contract.

```mermaid
flowchart TD
    Request["Script execution request"] --> Core["Executor Core"]
    Core --> Unix["Executor Unix"]
    Core --> Windows["Executor Windows"]
    Unix --> Script["Temporary shell script"]
    Unix --> Process["Timeout-aware Unix process"]
    Process --> Result["ExecResult"]
    Windows --> Result
```

The module is therefore an operating-system boundary rather than a business-domain service. It receives already-structured execution parameters and returns the normalized result expected by the rest of the client.

## Architecture

The public entry point is `execute_script`. The remaining functions in the file are private helpers that prepare the executable process:

| Component | Responsibility |
| --- | --- |
| `execute_script` | Coordinates identity resolution, script preparation, command construction, environment setup, pre-execution configuration, and timed execution. |
| `spawn_error` | Represents setup and launch failures as an `ExecResult` with empty standard output, diagnostic standard error, return code `85`, and `timed_out` set to `false`. |
| `normalize_line_endings` | Converts CRLF sequences to LF so scripts received from non-Unix sources have Unix-compatible line endings. |
| `create_temp_script` | Chooses a temporary script path, writes the script, applies mode `0700`, and optionally changes ownership. |
| `build_script_command` | Creates a Tokio process command for the generated script and appends caller-provided arguments. |
| `TempFileGuard` | Owns cleanup responsibility for the generated file after the asynchronous execution path completes or exits early. |
| `resolve_run_as` | Resolves the requested privilege into the Unix `RunAs` representation. |
| `configure_preexec` | Applies the Unix-specific process-start configuration associated with the selected identity. |
| `apply_env_vars` | Adds requested environment variables to the process command. |
| `execute_with_timeout` | Runs the process asynchronously and enforces the requested timeout. |

The last four helpers are imported from neighboring executor implementation modules. Their detailed behavior is outside the supplied file, but their call sites establish the execution contract used by Executor Unix.

## Execution Flow

The execution sequence is ordered to avoid starting a process until all required preparation has succeeded.

```mermaid
sequenceDiagram
    participant Caller
    participant Unix as Executor Unix
    participant Identity as Run-as Resolver
    participant FS as Script File System
    participant Process as Process Runner
    Caller->>Unix: execute_script(ScriptParams)
    Unix->>Identity: resolve_run_as(privilege)
    Identity-->>Unix: RunAs or error
    Unix->>Unix: Normalize CRLF to LF
    Unix->>FS: Write temporary script
    FS-->>Unix: Script path or error
    Unix->>FS: Set mode 0700
    Unix->>FS: Change ownership when RunAs is User
    Unix->>Unix: Build command and append args
    Unix->>Unix: Apply environment variables
    Unix->>Identity: Configure pre-execution state
    Identity-->>Unix: Success or error
    Unix->>Process: Execute with timeout
    Process-->>Unix: ExecResult
    Unix-->>Caller: ExecResult
```

If identity resolution, file preparation, or pre-execution configuration fails, the process runner is not called. The function returns immediately through `spawn_error`.

## `execute_script` Contract

### Inputs

`execute_script` accepts `ScriptParams<'_>`, supplied by Executor Core. The implementation reads the following fields:

- `privilege`: the requested execution privilege, resolved by `resolve_run_as`.
- `code`: the script body.
- `args`: positional arguments passed to the generated script.
- `env_vars`: environment variables applied to the child process.
- `timeout_secs`: execution timeout forwarded to the process runner.

The function is asynchronous and returns `ExecResult`. It does not return a separate error type; preparation failures are encoded in the result object.

### Outputs

On successful process execution, the result comes directly from `execute_with_timeout`. This preserves the process runner's captured output, return code, and timeout state.

On a setup failure, the module returns the following normalized result:

| Field | Value |
| --- | --- |
| `stdout` | Empty string |
| `stderr` | Error text from the failed setup operation |
| `retcode` | `85` |
| `timed_out` | `false` |

The fixed return code identifies an Executor Unix preparation or spawning failure rather than a script-provided exit status. Script exit codes are handled by the process runner and are not rewritten by `execute_script`.

## Temporary Script Lifecycle

The script is not passed as an inline shell command. Instead, `create_temp_script` writes it to a file located in the directory containing the currently running executable. The filename is generated through `temp_script_name("sh")`, which keeps naming policy outside this module.

The lifecycle is:

1. Resolve the current executable with `std::env::current_exe`.
2. Require the executable to have a parent directory.
3. Join that directory with a generated shell-script filename.
4. Write the normalized script bytes.
5. Set Unix permissions to `0700`.
6. If execution is requested as a specific user, change the file owner and group to that user's UID and GID.
7. Register a `TempFileGuard` immediately after creation.
8. Execute the file as a Tokio child process.
9. Allow the guard to remove the temporary file when the function returns.

```mermaid
stateDiagram-v2
    [*] --> ResolvingPath
    ResolvingPath --> WritingScript
    WritingScript --> SecuringScript
    SecuringScript --> OwnershipReady
    OwnershipReady --> Guarded
    Guarded --> Running
    Running --> Cleaned
    Cleaned --> [*]
    ResolvingPath --> SetupFailed
    WritingScript --> SetupFailed
    SecuringScript --> SetupFailed
    OwnershipReady --> SetupFailed
    SetupFailed --> [*]
```

The file mode is restrictive by default: only the owner can read, write, or execute the generated script. When a target user is selected, ownership is aligned with that user before process startup. This prevents the generated file's identity from diverging from the identity used to run it.

## Privilege Handling

Privilege handling is split into two stages:

1. `resolve_run_as(params.privilege)` translates the platform-neutral privilege request into a Unix `RunAs` value.
2. `configure_preexec(&mut cmd, &run_as)` configures the child command before it starts.

The temporary file uses the same resolved identity. For `RunAs::User(user)`, the module calls Unix `chown` with the resolved UID and GID and includes the username in the error message if ownership preparation fails.

The supplied implementation does not expose the internal `RunAs` variants or the mechanics of `configure_preexec`. Those details are intentionally encapsulated by the Unix executor submodules. Consumers should use the privilege fields in Executor Core rather than depending on these private implementation types.

## Command Construction and Environment

`build_script_command` creates a `tokio::process::Command` whose executable is the generated script path. Arguments are appended with `cmd.args(args)`, preserving the argument-vector boundary rather than interpolating values into the script text.

Environment variables are applied afterward through `apply_env_vars`. This keeps command construction separate from environment policy and allows the shared executor environment helper to define how variables are represented on the child process.

```mermaid
flowchart LR
    Params["ScriptParams"] --> Code["Script code"]
    Params --> Args["Argument vector"]
    Params --> Env["Environment variables"]
    Code --> Normalize["Normalize line endings"]
    Normalize --> File["Executable script file"]
    File --> Command["Tokio command"]
    Args --> Command
    Env --> Command
    Command --> Preexec["Unix pre-execution configuration"]
    Preexec --> Runner["Timeout-aware runner"]
    Runner --> Output["ExecResult"]
```

Because arguments are attached to the command separately from the script path, the module avoids making arguments part of a shell-parsed command string. The script itself remains the executable selected by the operating system.

## Error and Timeout Behavior

There are two broad failure paths:

- **Preparation failures:** errors from identity resolution, executable-path discovery, file writing, permission changes, ownership changes, or pre-execution configuration are converted by `spawn_error`.
- **Execution outcomes:** once the command reaches `execute_with_timeout`, process output, exit status, and timeout reporting are delegated to the shared process runner.

A timeout is therefore distinct from a spawn error. A timeout result comes from `execute_with_timeout`, whereas a failure before process execution has `timed_out: false` and return code `85`.

The function also returns the process runner's result directly. No additional output transformation, exit-code translation, or retry logic is performed in this module.

## Security and Reliability Considerations

- **Restricted permissions:** generated scripts receive mode `0700`.
- **Identity consistency:** the file can be owned by the same Unix user selected for execution.
- **Argument separation:** arguments are passed through the process API instead of being concatenated into a command string.
- **Environment isolation:** environment changes are applied to the child command rather than the parent process.
- **Cleanup:** `TempFileGuard` ensures the generated artifact has a cleanup owner even when asynchronous execution returns early.
- **Bounded execution:** the timeout is passed to the process runner, preventing the Unix executor from waiting indefinitely when the shared runner enforces the deadline.
- **Diagnostic preservation:** setup errors are retained in `stderr`, making failures observable to higher-level execution and delivery services.

The implementation executes caller-provided script code by design. Authorization, privilege policy, request validation, and result delivery are responsibilities of higher-level client components and Executor Core. Executor Unix should not be treated as a sandbox by itself.

## Integration with Higher-Level Execution

The module is used as the Unix branch of the client execution pipeline. A typical path is:

```mermaid
flowchart TD
    Message["Remote execution message"] --> Service["Execution service"]
    Service --> Params["ScriptParams"]
    Params --> Unix["Executor Unix"]
    Unix --> Child["Unix child process"]
    Child --> Result["ExecResult"]
    Result --> Service
    Service --> Delivery["Execution result delivery"]
```

The supplied module tree identifies Execution Service as the higher-level client service and Models Execution as the execution-message model area. Those modules own request orchestration and wire-level representations; Executor Unix owns only local Unix process preparation and execution.

## Testing Guidance

The source file includes a test module through `mod_tests.rs`, but the test implementations were not included in the supplied component code. Tests for this module should validate observable behavior rather than private helper arrangement, including:

- CRLF input is executed as LF-normalized content.
- Positional arguments arrive at the script as distinct arguments.
- Requested environment variables are visible to the child process.
- Generated scripts are executable and cleaned up after completion.
- User-mode execution applies the expected file ownership when the test environment permits it.
- Setup failures produce empty standard output, diagnostic standard error, return code `85`, and `timed_out: false`.
- A long-running script reports a timeout through the shared process runner.
- Script exit status and output are preserved in the returned `ExecResult`.

Tests that require a different Unix user, ownership changes, or a writable executable directory may need elevated privileges or an isolated test fixture. They should avoid assuming a fixed temporary filename because `temp_script_name` controls naming.

## Operational Notes

The script is created beside the running executable rather than in the system temporary directory. Deployments must therefore ensure that the executable's parent directory is writable by the client process and supports Unix permission and ownership operations. A read-only installation directory can cause preparation to fail before the script is launched.

The module's source-level dependency is the OpenFrame OSS Library's `openframe_agent_lib` implementation, pinned in this repository's dependency graph at version `v0.0.5`. The client uses that library code at runtime; this document describes the behavior of the library implementation assembled into the client.

## Summary

Executor Unix is a small, security-conscious adapter that turns structured execution parameters into a bounded Unix process invocation. Its core guarantees are consistent privilege preparation, restrictive temporary-script permissions, isolated arguments and environment variables, explicit setup-error reporting, timeout delegation, and cleanup of generated files. Higher-level client services remain responsible for deciding what may run and how the resulting `ExecResult` is transported or persisted.
