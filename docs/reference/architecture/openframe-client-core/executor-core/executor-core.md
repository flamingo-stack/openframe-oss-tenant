# Executor Core

Executor Core is the platform-neutral contract for running scripts from the OpenFrame client. It defines the request values passed to a platform-specific executor and the normalized result returned to the execution service. The implementation is supplied by the Unix or Windows executor selected at compile time.

The module is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client. Its source is available in [executor/mod.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/executor/mod.rs).

## Responsibilities

Executor Core has a deliberately small responsibility boundary:

- Define the supported execution privilege values.
- Represent the complete input required to run a script.
- Represent captured standard output, standard error, exit status, and timeout state.
- Select the Unix or Windows implementation at compile time.
- Expose the common `execute_script` entry point to higher-level client services.

The module does not define scheduling, message delivery, persistence, result publishing, or user-facing command handling. Those concerns remain in the surrounding client services and models.

## Position In the Client

The execution service converts an incoming `ExecutionRequest` into `ScriptParams`, invokes `execute_script`, and maps the result into an `RmmResult`. This makes Executor Core the boundary between OpenFrame execution semantics and operating-system process execution.

```mermaid
flowchart LR
    Request["Execution Request"] --> Service["Execution Service"]
    Service --> Params["Script Params"]
    Params --> Executor["Executor Core"]
    Executor --> Unix["Unix Executor"]
    Executor --> Windows["Windows Executor"]
    Unix --> Result["Execution Result"]
    Windows --> Result
    Result --> Rmm["RMM Result"]
```

The client library is pinned by this repository through the `openframe_agent_lib` dependency. The executor source shown here is therefore library code assembled into the client at runtime rather than a tenant-service implementation.

## Architecture Overview

Executor Core consists of three public data types and a conditional implementation façade:

| Element | Kind | Purpose |
| --- | --- | --- |
| `Privilege` | Enumeration | Identifies the operating-system identity under which a script should run. |
| `ScriptParams` | Struct | Carries script text, shell, arguments, timeout, privilege, and environment variables. |
| `ExecResult` | Struct | Carries process output, exit code, and timeout status. |
| `execute_script` | Platform-selected function | Delegates execution to the Unix or Windows implementation. |

The module also declares private support modules for environment handling, output handling, and temporary-file handling. These are implementation details of the executor boundary and are not part of the documented public contract.

```mermaid
flowchart TD
    Contract["Executor Core Contract"] --> Privilege["Privilege"]
    Contract --> Params["Script Params"]
    Contract --> Result["Execution Result"]
    Contract --> Selector["Platform Selector"]
    Selector --> Unix["Unix Implementation"]
    Selector --> Windows["Windows Implementation"]
    Selector --> Env["Environment Support"]
    Selector --> Output["Output Support"]
    Selector --> Temp["Temporary File Support"]
```

## Public Data Types

### Privilege

`Privilege` is a copyable, comparable enumeration describing the requested execution identity:

| Variant | Availability | Meaning |
| --- | --- | --- |
| `Agent` | All supported platforms | Run using the client agent identity. |
| `User` | All supported platforms | Run using the user-level execution identity. |
| `ElevatedUser` | Windows only | Run using an elevated user identity. |

The Windows-only variant is guarded with conditional compilation. Code shared by Unix and Windows must therefore not assume that `ElevatedUser` exists on every target.

The higher-level execution model uses `PrivilegeLevel`, whose public values are `User` and `Admin`. The execution service resolves that request, together with the applicable privilege policy, into the executor-level `Privilege` before invoking the platform implementation. The resolution function is outside the provided Executor Core source and should be treated as the policy boundary.

### ScriptParams

`ScriptParams<'a>` is a borrowed execution request. Its fields are:

| Field | Type | Description |
| --- | --- | --- |
| `code` | `&'a str` | Script source to execute. |
| `shell` | `&'a str` | Shell or interpreter parameter selected by the caller. |
| `args` | `&'a [String]` | Positional arguments supplied to the script. |
| `timeout_secs` | `u32` | Maximum execution duration supplied to the executor. |
| `privilege` | `Privilege` | Execution identity selected by the caller. |
| `env_vars` | `&'a [String]` | Environment-variable values supplied to the process. |

The lifetime parameter shows that Executor Core borrows request data rather than taking ownership of it. The caller must keep the script, shell, arguments, and environment-variable collection valid for the asynchronous execution call.

### ExecResult

`ExecResult` is the normalized output of a platform executor:

| Field | Type | Description |
| --- | --- | --- |
| `stdout` | `String` | Captured standard output. |
| `stderr` | `String` | Captured standard error. |
| `retcode` | `i32` | Process return code or an executor-defined failure code. |
| `timed_out` | `bool` | Indicates whether the executor stopped the operation because its timeout elapsed. |

The result intentionally keeps output and status together. Higher layers can publish the same execution record regardless of whether the process ran on Unix or Windows.

## Platform Selection

The module declares the platform implementation using conditional compilation:

- On Unix targets, `unix::execute_script` is re-exported as `execute_script`.
- On Windows targets, `windows::execute_script` is re-exported as `execute_script`.
- Unix exposes `console_user_present` internally through the executor module.
- Windows exposes `cannot_elevate` and `console_user_present` internally through the executor module.

The caller therefore uses one function name and does not need to branch on the operating system. Platform-specific behavior remains behind the same `ScriptParams` and `ExecResult` contract.

```mermaid
flowchart TD
    Call["Call execute_script"] --> Target{{"Supported Target?"}}
    Target -->|"Unix"| Unix["unix::execute_script"]
    Target -->|"Windows"| Windows["windows::execute_script"]
    Unix --> Normalize["Return ExecResult"]
    Windows --> Normalize
    Target -->|"Other Target"| Unsupported["Higher Layer Reports Unsupported Execution"]
```

The non-Unix and non-Windows fallback is implemented by the execution service rather than by the provided Executor Core module. It returns an unsupported-platform `RmmResult` without calling `execute_script`.

## Execution Flow

The normal flow begins with an `ExecutionRequest`. The execution service tracks the active execution, applies timeout defaults and bounds, resolves privilege, and constructs `ScriptParams`.

The provided caller behavior is:

1. Increment the execution service's running counter for the duration of the operation.
2. Record the start time.
3. Convert a zero timeout to 900 seconds.
4. Limit nonzero timeouts to the maximum representable `u32` value.
5. Resolve the request's privilege policy into `Privilege`.
6. Invoke the platform-selected `execute_script` function.
7. Treat return code `85` as a script-start failure and preserve its standard error as the error detail.
8. Copy output, status, timeout, timing, and correlation fields into `RmmResult`.

```mermaid
sequenceDiagram
    participant Source as Execution Source
    participant Service as Execution Service
    participant Core as Executor Core
    participant OS as Platform Executor
    Source->>Service: Provide ExecutionRequest
    Service->>Service: Track running execution
    Service->>Service: Resolve timeout and privilege
    Service->>Core: Build ScriptParams
    Core->>OS: Invoke platform execute_script
    OS-->>Core: Return ExecResult
    Core-->>Service: Return normalized result
    Service->>Service: Map output and status to RmmResult
    Service-->>Source: Return execution outcome
```

## Timeout Semantics

Executor Core receives a `u32` timeout. The execution service is responsible for adapting the wire or model-level `u64` timeout before the call:

- `0` means use the default of 900 seconds.
- A positive timeout is converted to `u32` and capped at `u32::MAX`.

The executor reports expiration through `ExecResult::timed_out`. A timeout does not require the caller to infer failure from the exit code, because timeout state is represented explicitly.

## Failure Semantics

Executor Core exposes process-level failure information without imposing a single application-level error type:

- `stderr` preserves diagnostic text emitted by the process or executor.
- `retcode` preserves the numeric result.
- `timed_out` distinguishes timeout termination from ordinary nonzero completion.
- The execution service treats return code `85` specially as “script did not start” and copies `stderr` into the higher-level error field.
- Unsupported operating systems are rejected by the execution service before the platform executor is called.

The special handling of return code `85` belongs to the caller. Executor Core should continue to return the raw `ExecResult` so callers can apply context-specific policy.

## Data Flow And Ownership

`ScriptParams` borrows all request data needed to start a process. This keeps the boundary lightweight and avoids copying script source, arguments, and environment variables before execution. The result owns its strings, allowing the caller to retain and publish process output after the executor returns.

```mermaid
flowchart LR
    Model["Execution Request"] -->|"borrowed fields"| Params["Script Params"]
    Params --> Process["Platform Process"]
    Process -->|"captured output"| Result["Execution Result"]
    Result -->|"owned fields"| Report["RMM Result"]
```

The `shell` field is passed as a string because shell selection is platform-specific. Executor Core does not expose a shell enumeration in the provided contract; the caller supplies the serialized parameter expected by the selected implementation.

## Integration With Execution Models

The execution model surrounding Executor Core supplies richer execution metadata than the executor itself needs. An `ExecutionRequest` includes identifiers, script and schedule references, privilege policy, timeout, arguments, and environment variables. Executor Core consumes only the process-launch subset:

- script code,
- shell,
- arguments,
- timeout,
- resolved privilege,
- environment variables.

Execution and scheduling identifiers remain in the service layer and are copied into `RmmResult` for correlation. They are not fields of `ScriptParams`.

## Operational Considerations

### Security Boundary

Privilege is an explicit input to the executor. Callers should resolve and validate privilege policy before constructing `ScriptParams`; Executor Core should not be treated as the source of authorization policy. Environment variables and arguments should likewise be treated as untrusted execution inputs and logged only according to the client's security and privacy policy.

### Portability

Use the common `execute_script` export instead of importing `unix` or `windows` implementation details. Platform-specific variants and helper exports are conditionally compiled, so direct references can make otherwise portable client code fail to compile.

### Observability

The execution service logs the execution identifier and resolved privilege before invocation. The resulting `ExecResult` provides the fields required for output reporting and duration measurement, while the service adds elapsed time and execution metadata.

### Concurrency

Executor Core itself exposes no concurrency limiter in the provided contract. The execution service tracks active work through its running counter. Any scheduling, cancellation, or concurrency policy outside the executor should remain in the service layer.

## Extension Guidance

Changes to this module should preserve the contract expected by both platform implementations and the execution service:

- Keep `ExecResult` platform-neutral.
- Preserve explicit timeout reporting.
- Avoid adding service-level identifiers to `ScriptParams` unless both platform implementations need them.
- Guard platform-specific privilege values with conditional compilation.
- Update both Unix and Windows implementations when changing the shared parameter or result contract.
- Keep application error interpretation, such as the return code `85` rule, in the caller unless the behavior is genuinely platform-independent and belongs to the executor contract.

## Summary

Executor Core is a narrow, cross-platform execution boundary. `ScriptParams` describes what to run, `Privilege` describes under which client identity to run it, and `ExecResult` describes what happened. The execution service supplies policy and correlation, while the Unix or Windows implementation performs the operating-system-specific work behind a single `execute_script` entry point.
