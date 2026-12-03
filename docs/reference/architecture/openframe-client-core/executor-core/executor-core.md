# Executor Core

Executor Core defines the platform-neutral contract for running scripts in the OpenFrame client. It is implemented in the upstream OpenFrame OSS Library and assembled into the client through the `openframe_agent_lib` artifact. The module does not itself decide when a script should run or how execution results are published. Instead, it supplies the request and result types used by the execution service and exposes the operating-system-specific execution entry point.

Source implementation: [executor module in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/mod.rs).

## Purpose and Scope

Executor Core provides four responsibilities:

- Define the privilege vocabulary available to a script invocation.
- Carry script source, shell selection, arguments, timeout, privilege, and environment variables into the executor.
- Return captured standard output, standard error, exit status, and timeout state.
- Select the Unix or Windows implementation at compile time while keeping callers platform-neutral.

The module is intentionally small. Supporting details such as temporary files, environment preparation, output handling, and process invocation are delegated to private executor submodules. Higher-level orchestration belongs to the client execution service.

## Position in the Client

The OpenFrame client receives execution requests through its service and message-processing layers. The execution service resolves request defaults and privilege policy, converts the request into `ScriptParams`, and calls `execute_script`. Executor Core then delegates to the platform implementation and returns an `ExecResult`, which the service maps to an `RmmResult`.

```mermaid
flowchart LR
    Request["Execution Request"] --> Service["Execution Service"]
    Service --> Params["Script Params"]
    Params --> Executor["Executor Core"]
    Executor --> Unix["Unix Executor"]
    Executor --> Windows["Windows Executor"]
    Unix --> Result["Execution Result"]
    Windows --> Result
    Result --> ServiceResult["RMM Result"]
```

The module is consumed by the Rust client portion of `openframe-client-core`. In the tenant repository, the corresponding upstream library dependency is `com.openframe.oss:openframe-client-core` at version `7.0.11` for the JVM-facing integration and `openframe_agent_lib` at version `v0.0.5` for the Rust client library, as recorded by the repository ecosystem metadata. The executor definitions shown here come from the upstream Rust source.

## Module Structure

The executor module declares three private support modules and two conditional platform modules:

```text
executor/
├── env.rs
├── output.rs
├── tempfile.rs
├── unix.rs       (Unix builds)
└── windows.rs    (Windows builds)
```

`env`, `output`, and `tempfile` are implementation details. The public surface exposed by the module is the `Privilege` enum, the `ScriptParams` input structure, the `ExecResult` output structure, and the platform-selected `execute_script` function. On Unix, `console_user_present` is also re-exported internally for client use. On Windows, `cannot_elevate` and `console_user_present` are re-exported internally.

## Core Data Types

### Privilege

`Privilege` expresses the identity or elevation context requested for a script:

- `Agent` — execute using the client agent context.
- `User` — execute using the interactive or regular user context.
- `ElevatedUser` — a Windows-only elevated user context.

The conditional Windows variant prevents Unix builds from exposing an elevation mode that they cannot implement through this API. The enum derives copy, equality, and debug traits, making it suitable for policy resolution, logging, and comparisons without ownership transfers.

### Script Params

`ScriptParams<'a>` is a borrowed execution request. Its fields are:

| Field | Type | Role |
| --- | --- | --- |
| `code` | `&str` | Script source to execute. |
| `shell` | `&str` | Shell or interpreter selector supplied to the platform executor. |
| `args` | `&[String]` | Positional arguments for the script. |
| `timeout_secs` | `u32` | Maximum execution duration in seconds. |
| `privilege` | `Privilege` | Requested execution context. |
| `env_vars` | `&[String]` | Environment values made available to the child process. |

Borrowed fields allow the service to invoke the executor without copying the request payload. The executor must complete its use of the borrowed values before the asynchronous call returns.

### Exec Result

`ExecResult` captures the direct process outcome:

| Field | Type | Meaning |
| --- | --- | --- |
| `stdout` | `String` | Captured standard output. |
| `stderr` | `String` | Captured standard error and launch diagnostics. |
| `retcode` | `i32` | Process exit code or executor-defined failure code. |
| `timed_out` | `bool` | Whether execution ended because the timeout was reached. |

The result deliberately retains both output streams even when the process fails. This allows the service layer to preserve diagnostic information while independently deciding whether a result is successful, retryable, or a launch failure.

## Platform Selection

The module uses conditional compilation rather than runtime operating-system branching:

```mermaid
flowchart TD
    Build["Compile OpenFrame Client"] --> Platform{{"Target Platform?"}}
    Platform -->|"Unix"| UnixModule["Compile Unix Executor"]
    Platform -->|"Windows"| WindowsModule["Compile Windows Executor"]
    UnixModule --> UnixEntry["Export execute_script"]
    WindowsModule --> WindowsEntry["Export execute_script"]
    UnixEntry --> SharedCaller["Shared Execution Service"]
    WindowsEntry --> SharedCaller
```

Both platform modules expose the same conceptual `execute_script` entry point. This keeps `ExecutionService::execute` independent of operating-system details. The implementation-specific modules may use different process, privilege, shell, temporary-file, and user-session mechanisms, but callers receive the same `ExecResult` shape.

Unsupported targets are handled above the executor boundary by the execution service. The service returns an exit code of `85` and an `unsupported platform` error when neither Unix nor Windows compilation is active.

## Execution Flow

The normal execution path is as follows:

1. An execution request supplies script code and optional shell, arguments, timeout, privilege, and environment settings.
2. `ExecutionService::execute` increments its running-execution tracker and records the start time.
3. A zero timeout is replaced with a 900-second default; nonzero values are capped at the maximum `u32` range.
4. Request privilege policy is resolved into `Privilege`.
5. The service creates `ScriptParams` using borrowed request data.
6. The platform-specific `execute_script` function launches and supervises the process.
7. The executor captures output, exit status, and timeout state in `ExecResult`.
8. Exit code `85` is treated as a script-start failure and is copied into the higher-level error field.
9. The service constructs `RmmResult`, adding execution identity, machine identity, elapsed time, and scheduling metadata.

```mermaid
sequenceDiagram
    participant Service as Execution Service
    participant Executor as Executor Core
    participant Platform as Platform Executor
    participant Process as Child Process
    Service->>Service: Resolve timeout and privilege
    Service->>Executor: Build ScriptParams
    Executor->>Platform: execute_script
    Platform->>Process: Launch with shell and environment
    Process-->>Platform: stdout, stderr, exit status
    Platform-->>Executor: ExecResult
    Executor-->>Service: ExecResult
    Service->>Service: Map result to RMM result
```

## Timeout and Failure Semantics

Executor Core reports timeout separately from the numeric return code. Consumers should therefore inspect both `retcode` and `timed_out`: a timeout may have a platform-dependent process status, while `timed_out` explicitly records the supervision outcome.

The execution service reserves return code `85` for a script that did not start or for an unsupported execution path. When that code is returned, the service preserves `stderr` as the high-level error detail. Other nonzero return codes remain process results and are carried through to the RMM result without being converted into the same launch-error category.

The executor does not define retry policy. Retry, result delivery, persistence, and acknowledgement are responsibilities of the surrounding execution and delivery services.

## Shell and Environment Handling

The request model supplies the shell as a string, allowing the higher-level execution model to represent shells such as PowerShell, CMD, Bash, Python, Nushell, and generic shell execution. The executor boundary does not hard-code those model variants; it receives the resolved shell parameter and passes it to the platform implementation.

Environment variables are passed as a borrowed string slice. The private `env` module is responsible for interpreting or preparing them for process launch. Callers should treat the values as execution inputs and avoid placing secrets in logs. The executor result contains process output, so scripts that echo sensitive environment values can expose them to downstream logging or result handling.

## Relationship to Adjacent Components

The module tree places Executor Core between request models and platform execution:

- **Execution models** define `ScriptSpec`, `ScriptShell`, privilege levels, environment variables, and execution messages.
- **Execution service** resolves defaults and policy, invokes `execute_script`, and maps `ExecResult` to `RmmResult`.
- **Executor Unix** supplies the Unix implementation selected by conditional compilation.
- **Executor Windows** supplies the Windows implementation selected by conditional compilation.
- **Delivery and result-store services** handle publication and durable result processing after the executor returns; they are not part of Executor Core.
- **Doctor and permissions components** can diagnose or prepare host conditions, but they are not called by the core data contract itself.

Because these adjacent module files were not generated in this documentation run, this page references them by module name rather than linking to unverified documentation paths.

## Invariants for Callers

Callers should preserve the following invariants:

- Pass a valid shell selector appropriate for the target operating system.
- Keep all borrowed `ScriptParams` data alive until `execute_script` completes.
- Treat `stdout` and `stderr` as untrusted script output, not as structured protocol data.
- Inspect `timed_out` independently of `retcode`.
- Treat return code `85` as an executor or launch failure according to the execution service contract.
- Do not assume that a successful process exit means a script produced no diagnostics; `stderr` may still be populated.
- Use the service layer rather than calling the platform implementation directly when execution identity, machine identity, timing, and result publication are required.

## Observability and Diagnostics

The execution service logs the execution identifier and resolved privilege before invocation. If the script does not start, it logs the execution identifier, privilege, and executor-provided diagnostic detail. The executor itself returns the captured streams so higher layers can include them in the RMM result and downstream delivery flow.

For diagnosis, distinguish these cases:

| Observation | Likely interpretation |
| --- | --- |
| `timed_out` is `true` | The process exceeded the configured execution window. |
| `retcode` is `85` | The script could not be started or the target platform is unsupported. |
| Nonzero `retcode` with output | The process started and reported a failure status. |
| Empty output with launch diagnostics in `stderr` | Shell, privilege, executable, or environment setup may have failed. |
| Successful return with unexpected behavior | Inspect shell selection, arguments, and environment preparation. |

## Security Considerations

Executor Core is a privileged boundary because it can run remote script content under agent, user, or elevated-user contexts. Security decisions should remain in the request-validation and service layers. In particular:

- Validate privilege requests before constructing `ScriptParams`.
- Avoid logging script source, arguments, or environment values unless required for controlled diagnostics.
- Preserve the distinction between agent, user, and elevated-user execution.
- Apply platform-specific quoting and argument handling in the platform executor rather than concatenating untrusted values into command strings.
- Limit result exposure because captured output may contain credentials or machine data.

## Extension Guidance

Changes to the executor contract affect every platform implementation and the execution service. When adding a field:

1. Update `ScriptParams` and all platform implementations.
2. Update the request-to-parameter mapping in the execution service.
3. Define behavior for defaults, unsupported platforms, timeout handling, and failures.
4. Verify that the field cannot introduce shell-injection or privilege-escalation paths.
5. Preserve result compatibility for downstream RMM and delivery consumers.

When adding a new platform, implement the same `execute_script` contract, map its process outcome into `ExecResult`, and define how privilege, shell selection, environment variables, output capture, and timeout supervision work on that platform.

## Summary

Executor Core is the stable boundary between OpenFrame client execution orchestration and operating-system process execution. `Privilege` describes the requested context, `ScriptParams` carries a borrowed invocation, and `ExecResult` returns normalized process information. Conditional compilation selects Unix or Windows behavior while keeping the service-level flow consistent, allowing the rest of the client to process script results without embedding platform-specific process logic.
