# Executor Core

Executor Core is the platform-neutral execution contract for the OpenFrame client. It defines the privilege modes, script input parameters, and normalized result returned by the platform-specific script executors. The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed by the OpenFrame client at runtime.

The module does not itself select a process API or implement shell-specific execution. Instead, it exposes a common interface that dispatches to Unix or Windows execution code at compile time. The surrounding execution service converts an incoming execution request into `ScriptParams`, invokes the selected executor, and maps `ExecResult` into an `RmmResult`.

## Module Scope

Executor Core contains three public data types:

| Type | Role |
| --- | --- |
| `Privilege` | Describes the identity under which a script should run. |
| `ScriptParams` | Borrows the script source and execution settings supplied to the executor. |
| `ExecResult` | Carries captured output, the process return code, and timeout state. |

The module also conditionally re-exports `execute_script` from the Unix or Windows implementation. The current repository uses this code through the `openframe_agent_lib` dependency supplied by OpenFrame OSS Library, pinned in the tenant ecosystem at version `0.0.5` for the Cargo artifact.

Source: [Executor Core Source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/mod.rs)

## Architectural Position

Executor Core sits between the client’s execution service and the operating-system-specific process runners. Execution models describe the request, while Executor Core translates the request into a stable runtime contract. The platform modules perform temporary-file creation, interpreter selection, privilege handling, environment application, timeout enforcement, and output collection.

```mermaid
flowchart LR
    Request["ExecutionRequest"] --> Service["ExecutionService"]
    Service --> Params["ScriptParams"]
    Params --> Core["Executor Core"]
    Core --> Unix["Unix Executor"]
    Core --> Windows["Windows Executor"]
    Unix --> Result["ExecResult"]
    Windows --> Result
    Result --> Rmm["RmmResult"]
```

The platform branch is selected with conditional compilation:

- On Unix targets, Executor Core exposes the Unix `execute_script` implementation.
- On Windows targets, it exposes the Windows `execute_script` implementation.
- On other platforms, the surrounding execution service returns an unsupported-platform result without invoking Executor Core.

## Public Data Model

### Privilege

`Privilege` is a copyable, comparable enumeration used by the platform executors to resolve the process identity.

```rust
enum Privilege {
    Agent,
    User,
    #[cfg(windows)]
    ElevatedUser,
}
```

The variants have the following meaning:

- `Agent` requests execution in the client agent’s own context.
- `User` requests execution in the logged-on user context where the platform supports that distinction.
- `ElevatedUser` is available only on Windows and requests an elevated logged-on-user context.

The execution service receives the request-level privilege policy and resolves it to this executor-level enumeration before invoking `execute_script`. The executor therefore receives an operational privilege choice rather than the higher-level request policy.

### ScriptParams

`ScriptParams` is a lifetime-parameterized input structure. Its string and slice fields borrow data owned by the execution request, so the executor can avoid copying script source, arguments, and environment variables before the asynchronous process starts.

```rust
struct ScriptParams<'a> {
    code: &'a str,
    shell: &'a str,
    args: &'a [String],
    timeout_secs: u32,
    privilege: Privilege,
    env_vars: &'a [String],
}
```

Field semantics:

| Field | Description |
| --- | --- |
| `code` | Script source to write to a temporary file and execute. |
| `shell` | Requested shell or interpreter name. The Windows implementation validates this value explicitly. |
| `args` | Arguments passed to the platform command. |
| `timeout_secs` | Maximum execution duration expressed in seconds. |
| `privilege` | Resolved execution identity. |
| `env_vars` | Environment variable entries applied to the child process. |

The structure is an execution boundary rather than a configuration store. It contains only the values needed for one invocation and does not retain process state between executions.

### ExecResult

`ExecResult` is the normalized output contract returned by both platform implementations.

```rust
struct ExecResult {
    stdout: String,
    stderr: String,
    retcode: i32,
    timed_out: bool,
}
```

The fields preserve both successful and failed execution details:

- `stdout` contains captured standard output.
- `stderr` contains captured standard error, including startup or privilege-resolution failures reported by the executor.
- `retcode` contains the process return code or an executor-defined failure code when the process could not start.
- `timed_out` distinguishes timeout termination from other non-zero outcomes.

The surrounding execution service treats return code `85` as a startup failure and copies the error detail from `stderr` into the higher-level result. Executor Core itself does not construct `RmmResult`; it only returns `ExecResult`.

## Execution Flow

The normal request path begins with an `ExecutionRequest`. The request carries script code, shell, arguments, timeout, environment variables, privilege information, and optional script or schedule identifiers. `ExecutionService::execute` supplies a default timeout of 900 seconds when the request timeout is zero and clamps larger values to the `u32` range required by `ScriptParams`.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as ExecutionService
    participant Core as Executor Core
    participant Runner as Platform Executor
    participant Result as RmmResult
    Caller->>Service: Submit ExecutionRequest
    Service->>Service: Resolve timeout and privilege
    Service->>Core: Build ScriptParams
    Core->>Runner: Dispatch execute_script
    Runner-->>Core: Return ExecResult
    Core-->>Service: Return normalized result
    Service->>Result: Map output, status, and timing
    Result-->>Caller: Return execution outcome
```

The service also tracks the number of running executions and measures elapsed execution time. Those concerns belong to the service layer, not to Executor Core.

## Platform Implementations

### Unix Execution

The Unix implementation follows a temporary-script workflow:

1. Resolve the requested privilege into a Unix execution identity.
2. Normalize line endings in the script source.
3. Create a temporary script file for the resolved identity.
4. Build the shell command with the supplied arguments.
5. Apply the supplied environment variables.
6. Configure process pre-execution behavior for the resolved identity.
7. Run the command with the requested timeout.
8. Return captured output and status in `ExecResult`.
9. Remove the temporary file through a cleanup guard.

Errors while resolving the identity, creating the temporary file, or configuring the process are converted into an `ExecResult` failure before the child process runs.

```mermaid
flowchart TD
    UStart["Unix execute_script"] --> UPrivilege["Resolve privilege"]
    UPrivilege --> UCode["Normalize line endings"]
    UCode --> UTemp["Create temporary script"]
    UTemp --> UCommand["Build command and apply environment"]
    UCommand --> UPreexec["Configure process identity"]
    UPreexec --> URun["Run with timeout"]
    URun --> UResult["Return ExecResult"]
    UTemp -.-> UCleanup["Cleanup temporary file"]
    URun -.-> UCleanup
```

### Windows Execution

The Windows implementation first resolves the requested shell. Only PowerShell and `cmd` are accepted by the implementation; an unsupported shell produces a startup failure containing the requested shell name.

After interpreter resolution, the implementation maps privileges as follows:

| Executor Privilege | Windows Behavior |
| --- | --- |
| `Agent` | Run without interactive-user elevation. |
| `User` | Run as the logged-on user. |
| `ElevatedUser` | Run as an elevated logged-on user. |

The implementation then creates a temporary script using the interpreter’s file extension, waits for the file to become readable, and chooses either normal process execution or interactive-user execution. A temporary-file guard removes the script when the execution path finishes.

```mermaid
flowchart TD
    WStart["Windows execute_script"] --> WShell["Resolve PowerShell or cmd"]
    WShell --> WPrivilege["Map privilege to elevation"]
    WPrivilege --> WTemp["Create temporary script"]
    WTemp --> WReadable["Wait until script is readable"]
    WReadable --> WMode{{"Interactive elevation?"}}
    WMode -->|"No"| WNormal["Run normal process"]
    WMode -->|"Yes"| WInteractive["Run as logged-on user"]
    WNormal --> WResult["Return ExecResult"]
    WInteractive --> WResult
```

## Error And Timeout Semantics

Executor Core exposes failures through the same `ExecResult` shape as successful runs. This keeps callers independent of whether a failure happened during process creation, privilege setup, interpreter selection, or script execution.

Important distinctions are:

- A non-zero `retcode` indicates an unsuccessful process or executor outcome.
- A non-empty `stderr` provides diagnostic detail when available.
- `timed_out` identifies timeout handling separately from ordinary process failure.
- On Windows, an unsupported shell is rejected before a temporary script is executed.
- On Unix, failures during privilege resolution or process setup are returned before command execution.
- The service layer interprets return code `85` as “script did not start” and records the returned standard error as the higher-level error.

```mermaid
flowchart TD
    Start["Execution attempt"] --> Setup["Resolve interpreter and privilege"]
    Setup -->|"Setup failure"| Failed["ExecResult with error output"]
    Setup -->|"Setup succeeds"| Run["Start script process"]
    Run -->|"Timeout"| Timeout["ExecResult with timed_out true"]
    Run -->|"Process exits"| Exit["ExecResult with retcode and output"]
    Failed --> Service["ExecutionService maps result"]
    Timeout --> Service
    Exit --> Service
```

## Integration Contract

Callers should construct `ScriptParams` from the already-normalized execution request and invoke the platform-neutral `execute_script` re-export. They should not depend on the Unix or Windows module paths when portable client behavior is required.

A typical integration has these responsibilities:

1. Validate or normalize request-level values.
2. Resolve the request privilege into `Privilege`.
3. Convert the request timeout to `u32`.
4. Borrow code, arguments, and environment variables through `ScriptParams`.
5. Await `execute_script`.
6. Preserve `stdout`, `stderr`, `retcode`, and `timed_out` when creating the domain result.

Executor Core does not define authorization, remote message routing, result publication, persistence, or scheduling. Those concerns remain in the client services and execution models that surround it.

## Operational Considerations

### Temporary Files

Both supported platform implementations materialize the script in a temporary file. Cleanup is guarded so that the temporary artifact is removed after the execution path completes. Operators should therefore treat the temporary location as an implementation detail and should not rely on it for durable diagnostics.

### Privilege Boundaries

Privilege is an explicit input to every execution. A caller should select the least powerful mode that satisfies the requested operation. On Windows, elevated execution is represented separately by `ElevatedUser`; on Unix, the platform implementation resolves the requested identity using its own privilege-resolution logic.

### Shell Portability

The `shell` field is passed into the platform layer rather than interpreted by Executor Core. Scripts and shell names should therefore be selected with the target operating system in mind. In particular, the Windows implementation accepts PowerShell or `cmd`, while the Unix implementation builds a platform-specific command after privilege resolution.

### Concurrency

`ScriptParams` and `ExecResult` contain per-invocation data and do not expose shared executor state. The execution service is responsible for tracking concurrent runs and coordinating higher-level lifecycle behavior.

## Component Summary

| Component | Responsibility | Platform Scope |
| --- | --- | --- |
| `Privilege` | Represents the requested execution identity. | Cross-platform type, with `ElevatedUser` on Windows. |
| `ScriptParams` | Carries one script invocation’s inputs. | Cross-platform. |
| `ExecResult` | Carries one invocation’s outputs and status. | Cross-platform. |
| `execute_script` re-export | Selects the compiled platform implementation. | Unix or Windows. |
| Unix executor | Creates and runs a temporary script with resolved identity and timeout. | Unix targets. |
| Windows executor | Resolves an interpreter and runs a temporary script with optional interactive elevation. | Windows targets. |

## Source And Ownership

Executor Core is maintained in OpenFrame OSS Library and assembled into the OpenFrame client through the `openframe_agent_lib` Cargo artifact. The tenant repository consumes that library code rather than defining a second local executor implementation. The source file documented here is the upstream `clients/openframe-client/src/executor/mod.rs` module at the commit referenced above.
