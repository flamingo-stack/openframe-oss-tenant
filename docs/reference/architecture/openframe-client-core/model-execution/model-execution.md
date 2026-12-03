# Model Execution

The Model Execution module defines the wire-facing data model and execution-message abstraction used by the OpenFrame client to receive commands and scripts, convert them into executable requests, and publish structured results. It is implemented in the `openframe_agent_lib` artifact consumed by the OpenFrame client and is sourced from [`execution.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/execution.rs).

The module is deliberately focused on contracts rather than process execution. The execution service and platform-specific executors consume its request types, while listener and messaging layers use its message kinds, acknowledgements, and result models.

## Purpose and Scope

Model Execution provides five closely related capabilities:

- Describes supported script shells and requested privilege levels.
- Defines command, script, and scheduled-script input messages.
- Normalizes those messages into one or more `ExecutionRequest` values.
- Defines result and acknowledgement payloads returned by the client.
- Encodes routing, durability, privilege-policy, and stream-acknowledgement metadata for message consumers.

The module does not start processes, select operating-system APIs, persist results, or publish messages. Those responsibilities belong to surrounding client modules such as the execution service, executor implementations, NATS messaging, delivery-result handling, and result storage.

## Position in the Client Architecture

Model Execution sits between transport-facing listeners and execution-facing services. A listener receives a message payload and selects an `ExecutionMessage` implementation. The implementation deserializes the payload and produces normalized requests. The execution service then applies runtime policy and delegates process execution to the platform-specific executor.

```mermaid
flowchart LR
    Transport["Message Transport"] --> Listener["Execution Listener"]
    Listener --> Model["Model Execution"]
    Model --> Request["Execution Request"]
    Request --> Service["Execution Service"]
    Service --> Executor["Unix or Windows Executor"]
    Executor --> Result["RMM Result"]
    Result --> Publisher["Result Publisher"]
```

The module is part of the Rust client library rather than the Java API services. The server-side API and scheduling components can create messages that conform to these contracts, while the client library interprets and executes them locally.

## Core Data Model

### Shell Selection

`ScriptShell` represents the interpreter requested for a script. Its wire representation uses uppercase enum names through Serde, while `as_param` converts the value to the command-line parameter expected by the executor:

| Shell variant | Executor parameter |
| --- | --- |
| `Powershell` | `powershell` |
| `Cmd` | `cmd` |
| `Bash` | `bash` |
| `Python` | `python` |
| `Nushell` | `nushell` |
| `Shell` | `sh` |

The conversion keeps transport naming separate from platform invocation naming. Callers should use `ScriptShell` when constructing or decoding messages and use `as_param` only at the process-launch boundary.

### Privilege Selection

`PrivilegeLevel` has two requested execution levels:

- `User` requests execution in a normal user context.
- `Admin` requests elevated or administrator-level execution.

If a command or script omits `privilegeLevel`, the conversion to `ExecutionRequest` defaults to `Admin`. This is an important compatibility behavior: absence of the field is not equivalent to a user-level request.

`PrivilegePolicy` adds a route-level policy on top of the requested level:

- `AsRequested` is the default and preserves the message's requested privilege.
- `InteractiveElevated` identifies routes that require interactive elevation behavior.

The software route uses `InteractiveElevated`; the bootstrap route uses the default policy.

### Environment Variables

`ScriptEnvVar` carries a variable name, value, and optional `secret` marker. The marker allows callers to identify sensitive values, but the model conversion currently flattens variables into `NAME=VALUE` strings in `ExecutionRequest::env_vars`. Redaction, process injection, and secret handling therefore remain responsibilities of downstream execution and logging layers.

### Script Specification

`ScriptSpec` is the reusable description of executable script content:

- `code` contains the script source.
- `shell` selects the interpreter.
- `privilegeLevel` optionally requests user or administrator execution.
- `args` optionally supplies positional arguments.
- `timeoutSeconds` optionally overrides the execution timeout.
- `envVars` optionally supplies environment variables.

When converted to a request, omitted values receive these defaults:

| Field | Default |
| --- | --- |
| Privilege | `Admin` |
| Arguments | Empty list |
| Timeout | 900 seconds |
| Environment variables | Empty list |
| Privilege policy | `AsRequested` |

`ScriptSpec::to_request` also attaches the execution, script, and schedule identifiers supplied by its enclosing message.

## Input Message Types

### Command Messages

`CommandMessage` models a single direct command execution. It contains an execution identifier, code, shell, optional privilege level, and a timeout. Its `ExecutionMessage` implementation uses the message kind `command-execution` and always produces exactly one request.

Command messages do not carry script identifiers, schedule identifiers, arguments, or environment variables. They are the minimal execution contract for one command payload.

### Script Messages

`ScriptMessage` combines an execution identifier and optional machine, schedule, and script identifiers with an embedded `ScriptSpec`. It uses the message kind `script-execution` and produces one request.

The optional identifiers allow the same execution model to support direct scripts, scripts associated with a schedule, and scripts associated with a particular server-side script record.

### Scheduled Script Messages

`ScriptScheduleExecutionMessage` represents a scheduled batch. It contains:

- One execution identifier for the batch.
- Optional schedule and machine identifiers.
- An optional initiating user or actor.
- A list of `ScriptScheduleExecutionItem` values.

Each item supplies its own `scriptId` and `ScriptSpec`. The message expands into one `ExecutionRequest` per item, all sharing the batch execution identifier and schedule identifier.

Scheduled messages are marked durable and use `script-execution` as their result kind. This distinguishes the inbound batch envelope from the per-script result contract and allows a durable delivery workflow to recover or settle the batch independently of individual process execution.

### Routed Script Messages

`RoutedScriptMessage<R>` wraps a `ScriptMessage` with a type-level route marker. The route marker supplies a distinct message kind and privilege policy without duplicating the payload structure.

Two routes are defined:

| Route | Message kind | Privilege policy |
| --- | --- | --- |
| `BootstrapRoute` | `script-bootstrap-execution` | `AsRequested` |
| `SoftwareRoute` | `software-execution` | `InteractiveElevated` |

The aliases `BootstrapScriptMessage` and `SoftwareScriptMessage` make these route-specific message types easier to use. Both still deserialize the common `ScriptMessage` payload and produce the same normalized request shape.

## Normalization Flow

All supported message types implement `ExecutionMessage`. This trait provides a common lifecycle:

1. `from_payload` parses JSON into the concrete message type.
2. `execution_id` exposes the correlation identifier.
3. `schedule_id` exposes an optional schedule identifier when available.
4. `to_requests` converts the message into one or more borrowed `ExecutionRequest` values.
5. Associated constants describe the inbound kind, result kind, durability, and privilege policy.

```mermaid
flowchart TD
    Payload["JSON Payload"] --> Parse["ExecutionMessage from_payload"]
    Parse --> Kind["Resolve Message Kind"]
    Kind --> Command["CommandMessage"]
    Kind --> Script["ScriptMessage"]
    Kind --> Routed["Routed Script Message"]
    Kind --> Schedule["Scheduled Script Message"]
    Command --> Normalize["to_requests"]
    Script --> Normalize
    Routed --> Normalize
    Schedule --> Normalize
    Normalize --> Requests["One or More Execution Requests"]
```

`ExecutionRequest` borrows the code, arguments, and identifiers from the source message where possible. The environment-variable list is materialized during conversion because each variable is formatted as a `NAME=VALUE` string.

## Execution Request Contract

`ExecutionRequest` is the execution service's normalized input. Its fields are:

| Field | Meaning |
| --- | --- |
| `execution_id` | Correlation identifier for the execution or batch. |
| `code` | Script or command source. |
| `shell` | Interpreter selected by the caller. |
| `privilege` | Requested user or administrator level. |
| `args` | Positional arguments passed to the interpreter or script. |
| `timeout_secs` | Maximum execution duration in seconds. |
| `env_vars` | Formatted environment assignments. |
| `script_id` | Optional server-side script identifier. |
| `schedule_id` | Optional schedule identifier. |
| `privilege_policy` | Route-level policy governing privilege handling. |

The model does not validate whether a shell is available, whether the requested privilege can be granted, whether arguments are safe, or whether the timeout is within an operational limit. Those decisions belong to the execution service, platform permissions, and executor layers.

## Result and Acknowledgement Models

### RMM Results

`RmmResult` is the serialized result of a process execution. It includes:

- The execution and machine identifiers.
- Captured standard output and standard error.
- The process exit code.
- Measured execution time in milliseconds.
- A `timed_out` flag.
- An optional error description.
- Optional script and schedule identifiers.

Optional error, script, and schedule fields are omitted from serialized output when absent. This keeps successful direct-command responses compact while preserving correlation data for script and schedule workflows.

### Execution Acknowledgements

`ExecutionAck` confirms receipt or handling of an execution envelope. It carries the execution identifier, machine identifier, optional schedule identifier, and the list of script identifiers represented by the acknowledgement.

The acknowledgement kind is the constant `execution.acknowledge`. Consumers should use the constant rather than duplicating the literal when adding acknowledgement handling.

## Stream Acknowledgement Policy

`requires_stream_ack` determines whether a subject belongs to a message family that requires a stream acknowledgement. It returns `true` when the subject ends with one of these kinds:

- `execution.acknowledge`
- The delivery-result kind defined by the surrounding models module.
- The package-update-status kind defined by the surrounding models module.
- The package-adopt-status kind defined by the surrounding models module.

The function checks suffixes rather than requiring an exact subject match. This supports subjects that include a namespace or routing prefix while preserving a single acknowledgement policy for the terminal kind.

```mermaid
flowchart TD
    Subject["Message Subject"] --> Check["requires_stream_ack"]
    Check --> Execution["Execution Acknowledgement"]
    Check --> Delivery["Delivery Result"]
    Check --> Update["Package Update Status"]
    Check --> Adopt["Package Adopt Status"]
    Execution --> Ack["Stream Acknowledgement Required"]
    Delivery --> Ack
    Update --> Ack
    Adopt --> Ack
    Check --> Other["Other Subject"]
    Other --> NoAck["No Execution-Model Ack Requirement"]
```

## End-to-End Execution Flow

The following flow shows how the model participates in a typical direct or scheduled execution. Transport, process execution, and result delivery are outside this module, but their integration points are explicit in the model traits and types.

```mermaid
sequenceDiagram
    participant Sender as Control Plane
    participant Listener as Client Listener
    participant Model as Model Execution
    participant Service as Execution Service
    participant Host as Platform Executor
    participant Results as Result Publisher
    Sender->>Listener: Send execution payload
    Listener->>Model: Parse message payload
    Model-->>Listener: ExecutionMessage
    Listener->>Model: Convert to requests
    Model-->>Listener: ExecutionRequest values
    Listener->>Service: Submit normalized request
    Service->>Host: Execute code with shell and policy
    Host-->>Service: Output, exit code, timing, timeout state
    Service->>Results: Build RMM result
    Results-->>Sender: Publish execution result
```

For a scheduled batch, the listener receives one durable `ScriptScheduleExecutionMessage`, and normalization yields multiple requests. Each request retains the batch execution identifier and schedule identifier while carrying its individual script identifier.

## Design Invariants

The implementation establishes several invariants that downstream code can rely on:

- Every supported message can be converted into at least one request, except an empty scheduled batch, which converts into an empty vector because it contains no items.
- Direct commands and direct scripts produce one request.
- Scheduled scripts produce one request per schedule item.
- Missing privilege levels default to administrator execution.
- Missing script timeouts default to 900 seconds.
- Routed messages preserve the common script payload while changing the message kind and, for software execution, the privilege policy.
- Scheduled execution is durable and reports results using the script-execution result kind.
- Result serialization omits optional metadata when it is not present.
- Message parsing is JSON-based and returns an error when deserialization fails.

## Security and Operational Considerations

Model Execution carries potentially sensitive and high-impact data. Consumers should account for the following:

- Script code, arguments, and environment values may contain secrets. Logging layers should avoid writing raw payloads or environment assignments without applying redaction.
- Administrator execution is the default when privilege is omitted. Producers should set privilege explicitly when least-privilege behavior is required.
- The `secret` marker on `ScriptEnvVar` is metadata for downstream handling; it does not itself encrypt or redact the value.
- Timeout values are supplied by the message and should be bounded or validated by the execution service before process launch.
- The execution identifier must be retained through result publication so callers can correlate asynchronous results.
- Route-specific policies should not be bypassed when converting or dispatching routed messages.

## Extension Guidance

To add a new execution message type, implement `ExecutionMessage` and define:

1. A stable inbound `KIND`.
2. A result kind when it differs from the inbound kind.
3. Whether delivery must be durable.
4. The route privilege policy.
5. JSON parsing in `from_payload`.
6. Correlation accessors for execution and schedule identifiers.
7. `to_requests` conversion into the normalized request type.

When adding a new script route, implement `ScriptRoute` and use `RoutedScriptMessage<NewRoute>` unless the payload shape genuinely differs. When adding a shell, update both `ScriptShell` and `as_param`, then verify that the platform executors understand the resulting parameter.

## Source Reference

The authoritative implementation for this module is the `execution.rs` file in the OpenFrame OSS Library at commit `7a569d782b661df3a80986fb78063b66ec1c244b`:

- [Model Execution source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/execution.rs)
