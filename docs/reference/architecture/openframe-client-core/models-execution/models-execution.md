# Models Execution

The Models Execution module defines the wire models and execution contracts used by the OpenFrame client to receive commands and scripts, normalize them into executable requests, apply privilege and routing policy, and report results. It is implemented in the `openframe_agent_lib` Rust client library consumed by the OpenFrame client in this repository.

The source of truth is [`execution.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/execution.rs) in OpenFrame OSS Library.

## Purpose and Scope

Models Execution sits between message transport and the client execution service. It does not execute shell commands itself. Instead, it provides:

- Deserializable message types for direct commands, scripts, and scheduled script batches.
- A common `ExecutionMessage` trait for converting different message shapes into one or more `ExecutionRequest` values.
- Shell, privilege, timeout, argument, environment-variable, script, and schedule metadata.
- Typed route markers for bootstrap and software execution.
- Serializable result and acknowledgement payloads.
- Subject classification for messages that require a stream acknowledgement.

The module is intentionally transport-oriented: message kinds and result kinds are represented as constants and trait metadata, while execution policy is carried with the normalized request.

## Architectural Position

The module belongs to the client-side models layer. Upstream services publish execution payloads, the client deserializes them through an `ExecutionMessage` implementation, and the execution service consumes the resulting requests. Results and acknowledgements travel back through the client’s publishing and delivery infrastructure.

```mermaid
flowchart LR
    Producer["OpenFrame Service"] -->|"Execution payload"| Transport["Client Message Transport"]
    Transport --> Models["Models Execution"]
    Models -->|"ExecutionRequest"| Executor["Client Execution Service"]
    Executor -->|"RmmResult"| Publisher["Result Publisher"]
    Models -->|"ExecutionAck"| Publisher
    Publisher -->|"Result or acknowledgement"| Producer
```

The module is supplied by the OpenFrame OSS Library artifact used by the client. The repository’s ecosystem metadata identifies the library’s Rust artifact as `openframe_agent_lib` version `0.0.5`.

## Core Domain Model

### Shell Selection

`ScriptShell` enumerates the supported interpreters:

- `Powershell`
- `Cmd`
- `Bash`
- `Python`
- `Nushell`
- `Shell`

The enum accepts uppercase wire names through Serde’s `rename_all = "UPPERCASE"` behavior. `as_param` converts a variant to the executable parameter expected by the local execution layer:

| Variant | Execution parameter |
| --- | --- |
| `Powershell` | `powershell` |
| `Cmd` | `cmd` |
| `Bash` | `bash` |
| `Python` | `python` |
| `Nushell` | `nushell` |
| `Shell` | `sh` |

### Privilege Selection

`PrivilegeLevel` expresses the requested operating-system privilege:

- `User` requests user-level execution.
- `Admin` requests administrator-level execution.

`PrivilegePolicy` describes how a route handles that request:

- `AsRequested` preserves the requested privilege behavior and is the default.
- `InteractiveElevated` indicates that the route may use an interactive elevation path.

The distinction is important: `PrivilegeLevel` is part of an individual request, while `PrivilegePolicy` is route or message handling metadata.

### Script Environment Variables

`ScriptEnvVar` contains a variable `name`, its `value`, and an optional `secret` flag. The flag defaults to `false`. When a `ScriptSpec` is normalized, variables are represented as `name=value` strings in the `ExecutionRequest`.

The model preserves the secret marker during message deserialization, but the normalization code only emits the name-value representation. Any redaction or secure handling must therefore be implemented by the consuming execution and logging layers.

### Script Specification

`ScriptSpec` is the reusable description of a script:

| Field | Type | Behavior |
| --- | --- | --- |
| `code` | `String` | Script source to execute. |
| `shell` | `ScriptShell` | Interpreter used for the script. |
| `privilege_level` | `Option<PrivilegeLevel>` | Defaults to `Admin` when normalized. |
| `args` | `Option<Vec<String>>` | Defaults to an empty argument list. |
| `timeout_seconds` | `Option<u64>` | Defaults to 900 seconds. |
| `env_vars` | `Option<Vec<ScriptEnvVar>>` | Defaults to an empty environment-variable list. |

The private `to_request` conversion attaches execution, script, and schedule identifiers to the shared request shape. It also applies defaults before the request reaches the executor.

## Message Types

### CommandMessage

`CommandMessage` represents a one-off command. It contains:

- `execution_id`
- `code`
- `shell`
- Optional `privilege_level`
- `timeout`, defaulting to 900 seconds

Its `ExecutionMessage` implementation uses the `command-execution` kind and produces exactly one `ExecutionRequest`. Commands have no script ID, schedule ID, arguments, or environment variables.

### ScriptMessage

`ScriptMessage` represents one script execution. It contains an `execution_id`, optional `machine_id`, optional `schedule_id`, optional `script_id`, and a flattened `ScriptSpec`. Its message kind is `script-execution`.

The `machine_id` is retained as message metadata but is not copied into `ExecutionRequest`; the execution result model receives machine identity separately when the result is assembled.

### ScriptScheduleExecutionItem

`ScriptScheduleExecutionItem` combines a required `script_id` with a flattened `ScriptSpec`. It is an element of a scheduled batch rather than an independently routed message.

### ScriptScheduleExecutionMessage

`ScriptScheduleExecutionMessage` represents a durable scheduled execution containing:

- A batch `execution_id`.
- Optional `schedule_id` and `machine_id`.
- Optional `initiated_by` metadata.
- Zero or more `scripts` items.

Its message kind is `script-schedule-execution`, and its result kind is explicitly `script-execution`. The `DURABLE` trait flag is `true`, distinguishing scheduled work from the non-durable default used by direct command and script messages. Each item is converted into a separate `ExecutionRequest` while retaining the common execution and schedule identifiers.

### RoutedScriptMessage

`RoutedScriptMessage<R>` wraps a `ScriptMessage` with a compile-time route marker. The marker implements `ScriptRoute`, which supplies a message kind and an optional privilege policy.

Two routes are defined:

| Route type | Wire kind | Privilege policy |
| --- | --- | --- |
| `BootstrapRoute` | `script-bootstrap-execution` | `AsRequested` |
| `SoftwareRoute` | `software-execution` | `InteractiveElevated` |

The aliases `BootstrapScriptMessage` and `SoftwareScriptMessage` provide named message types for these routes. Both reuse the same script payload and request conversion logic, while allowing transport consumers to distinguish the execution channel and policy at compile time.

## Normalized Execution Contract

`ExecutionRequest` is the common internal representation produced by every `ExecutionMessage` implementation. It contains borrowed references to the source message where possible:

| Field | Meaning |
| --- | --- |
| `execution_id` | Identifier for the execution or execution batch. |
| `code` | Script or command source. |
| `shell` | Interpreter selection. |
| `privilege` | Effective requested privilege, including defaults. |
| `args` | Command arguments. |
| `timeout_secs` | Execution timeout in seconds. |
| `env_vars` | Normalized `name=value` environment entries. |
| `script_id` | Optional script identity. |
| `schedule_id` | Optional schedule identity. |
| `privilege_policy` | Route-specific elevation behavior. |

The lifetime parameter allows request fields such as code and identifiers to borrow from the deserialized message. The environment-variable vector is owned because normalization creates new strings.

```mermaid
flowchart TD
    Input["Incoming JSON payload"] --> Decode["from_payload"]
    Decode --> Message["Typed execution message"]
    Message --> Normalize["to_requests"]
    Normalize --> Defaults["Apply privilege and timeout defaults"]
    Defaults --> Request["ExecutionRequest"]
    Request --> Local["Local execution layer"]
```

## Execution Message Trait

`ExecutionMessage` standardizes message handling with the following associated metadata and methods:

- `KIND`: primary wire message kind.
- `RESULT_KIND`: result kind, defaulting to `KIND`.
- `DURABLE`: whether the message represents durable work, defaulting to `false`.
- `PRIVILEGE_POLICY`: route policy, defaulting to `AsRequested`.
- `from_payload`: parses a serialized payload into the concrete message type.
- `execution_id`: returns the message execution identifier.
- `to_requests`: converts the message into one or more normalized requests.
- `schedule_id`: optionally exposes schedule identity.

This design lets the execution service process direct commands, individual scripts, routed scripts, and scheduled batches through one request pipeline without losing message-specific metadata.

```mermaid
classDiagram
    class ExecutionMessage {
        <<trait>>
        +KIND
        +RESULT_KIND
        +DURABLE
        +PRIVILEGE_POLICY
        +from_payload(payload)
        +execution_id()
        +to_requests()
        +schedule_id()
    }
    class CommandMessage
    class ScriptMessage
    class ScriptScheduleExecutionMessage
    class RoutedScriptMessage
    ExecutionMessage <|.. CommandMessage
    ExecutionMessage <|.. ScriptMessage
    ExecutionMessage <|.. ScriptScheduleExecutionMessage
    ExecutionMessage <|.. RoutedScriptMessage
```

## Results and Acknowledgements

### RmmResult

`RmmResult` is the serialized execution result sent back to the service side. It includes:

- `execution_id` and `machine_id` for correlation.
- Captured `stdout` and `stderr`.
- The numeric `exit_code`.
- `execution_time_ms`.
- A `timed_out` indicator.
- Optional `error` text.
- Optional `script_id` and `schedule_id` metadata.

Optional fields are omitted during serialization when they are absent. This keeps direct command results smaller while preserving script and schedule correlation when available.

### ExecutionAck

`ExecutionAck` confirms receipt or acceptance of execution work. It includes the execution identifier, machine identifier, optional schedule identifier, and the list of script identifiers in the acknowledged batch.

The acknowledgement kind is the constant `execution.acknowledge`.

## Acknowledgement Routing

`requires_stream_ack` determines whether a subject belongs to a message family that requires a stream acknowledgement. It returns `true` when the subject ends with one of these kinds:

- `execution.acknowledge`
- The delivery result kind defined by the surrounding models module.
- The package update status kind defined by the surrounding models module.
- The package adoption status kind defined by the surrounding models module.

The function uses suffix matching rather than exact subject equality, allowing subjects with transport-specific prefixes to be recognized.

```mermaid
flowchart TD
    Subject["Incoming subject"] --> MatchExecution{{"Execution acknowledgement?"}}
    MatchExecution -->|"Yes"| Ack["Require stream acknowledgement"]
    MatchExecution -->|"No"| MatchDelivery{{"Delivery or package status?"}}
    MatchDelivery -->|"Yes"| Ack
    MatchDelivery -->|"No"| Continue["Continue without stream acknowledgement"]
```

## End-To-End Processing Flow

A typical direct script execution follows this sequence:

```mermaid
sequenceDiagram
    participant Service as OpenFrame Service
    participant Client as Client Transport
    participant Model as Models Execution
    participant Executor as Execution Service
    participant Publisher as Result Publisher
    Service->>Client: Publish script-execution payload
    Client->>Model: Call ScriptMessage.from_payload
    Model->>Model: Convert ScriptSpec to ExecutionRequest
    Model->>Executor: Submit normalized request
    Executor->>Executor: Run selected shell with policy and timeout
    Executor-->>Publisher: Provide RmmResult
    Publisher-->>Service: Publish serialized result
```

A scheduled batch differs in two important ways: the message is marked durable and `to_requests` emits one request for every scheduled script item. The requests share the batch execution identifier and optional schedule identifier, while each request receives its own script identifier.

## Defaults and Validation Implications

The module applies defaults during normalization rather than requiring every producer to send complete execution options:

- Missing command timeout: 900 seconds.
- Missing script timeout: 900 seconds.
- Missing command privilege: `Admin`.
- Missing script privilege: `Admin`.
- Missing script arguments: empty list.
- Missing script environment variables: empty list.
- Missing privilege policy: `AsRequested`.
- Missing scheduled script list: empty list.

Deserialization validates structural and enum compatibility through Serde. The module does not itself validate whether code is safe, whether a requested shell exists on the host, whether arguments are appropriate, or whether the caller is authorized. Those concerns belong to the surrounding transport, policy, and execution layers.

## Operational Considerations

### Correlation

Consumers should preserve `execution_id` for every request and result. For scheduled work, `script_id` and `schedule_id` provide the additional granularity needed to associate individual results with a batch.

### Privilege Handling

Consumers should distinguish requested privilege from route policy. Software execution uses `InteractiveElevated`, while bootstrap execution uses the default `AsRequested` policy. The model layer exposes this distinction but does not perform elevation.

### Timeouts

A timeout is represented both as a request limit and, in the result, as the `timed_out` boolean. Consumers should inspect both the elapsed execution information and the timeout flag when diagnosing incomplete work.

### Output and Errors

Standard output, standard error, exit status, timeout state, and optional error text are separate result fields. This allows callers to distinguish a non-zero process exit from a transport or client-side error.

### Secret Environment Variables

The `secret` marker identifies sensitive environment variables at the input model boundary. Downstream logging and result handling should avoid exposing sensitive values, because normalized requests contain `name=value` strings.

## Extension Pattern

To add another execution message type, implement `ExecutionMessage` and provide:

1. A stable `KIND` value.
2. A `from_payload` implementation using the expected serialization format.
3. An `execution_id` accessor.
4. A `to_requests` conversion that produces the shared request contract.
5. A `schedule_id` accessor when scheduled correlation applies.
6. Non-default `RESULT_KIND`, `DURABLE`, or `PRIVILEGE_POLICY` values only when the route requires them.

For a script-shaped route, implement `ScriptRoute` and use `RoutedScriptMessage` so the payload conversion remains shared while the wire kind and privilege policy remain distinct.

## Summary

Models Execution is the client’s typed boundary for remote command and script execution. Its central responsibility is converting several wire-level message forms into a consistent `ExecutionRequest`, while preserving routing, privilege, scheduling, and correlation metadata. It also defines the result and acknowledgement payloads needed to complete the execution lifecycle and identifies subjects that require stream acknowledgement.