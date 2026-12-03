# Models Execution

The Models Execution module defines the wire models and execution contracts used by the OpenFrame client to receive commands, scripts, and scheduled script batches, convert them into executable requests, and publish execution outcomes. It is implemented in the OpenFrame OSS Library's `openframe_agent_lib` artifact and consumed at runtime by the client in this repository.

The module is deliberately model-focused. It does not start processes or select operating-system executors. Instead, it provides the typed boundary between message transport, execution services, platform-specific executors, and result delivery.

Source implementation: [execution.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/execution.rs).

## Responsibilities

Models Execution has five primary responsibilities:

- Represent command execution, one-off script execution, and scheduled execution messages.
- Normalize message payloads into borrowed `ExecutionRequest` values for the execution service.
- Describe shell, privilege, timeout, argument, environment, script, and schedule metadata.
- Provide typed routing for bootstrap and software execution subjects.
- Define result and acknowledgement payloads, including the subjects that require acknowledgement or durable handling.

The module is part of `openframe-client-core`, which is supplied by the OpenFrame OSS Library at the pinned `openframe_agent_lib` version recorded for this repository. The surrounding client services consume these models; the model definitions themselves do not depend on a database or a platform-specific process API.

## Architecture Overview

The execution path separates transport-facing messages from executor-facing requests. A message is deserialized first, then its `to_requests` method produces one or more requests. The execution service can pass those requests to the platform executor without needing to understand the original message shape.

```mermaid
flowchart LR
    Transport["Message Transport"] --> Decode["from_payload"]
    Decode --> Command["CommandMessage"]
    Decode --> Script["ScriptMessage"]
    Decode --> Schedule["ScriptScheduleExecutionMessage"]
    Decode --> Routed["RoutedScriptMessage"]
    Command --> Requests["ExecutionRequest"]
    Script --> Requests
    Schedule --> Requests
    Routed --> Requests
    Requests --> Service["Execution Service"]
    Service --> Executor["Platform Executor"]
    Executor --> Result["RmmResult"]
    Result --> Delivery["Result Delivery"]
    Service --> Ack["ExecutionAck"]
```

### Module Boundaries

| Boundary | Models Execution contribution | Responsibility outside the module |
| --- | --- | --- |
| Inbound transport | `ExecutionMessage`, `from_payload`, and message kinds | Subscription, subject routing, and transport errors |
| Execution preparation | `ExecutionRequest` and `to_requests` | Concurrency, process spawning, and cancellation |
| Platform execution | `ScriptShell`, `PrivilegeLevel`, and `PrivilegePolicy` | Unix or Windows command execution |
| Result reporting | `RmmResult` | Publishing, persistence, retries, and delivery settlement |
| Acknowledgement | `ExecutionAck` and `requires_stream_ack` | Acknowledgement transport and response handling |

## Message Families

### Command Execution

`CommandMessage` models a direct command request. It contains an execution identifier, source code, shell, optional privilege level, and a timeout. Its `to_requests` implementation always returns exactly one request, with no script or schedule identifiers and no environment variables.

The command message uses the `command-execution` kind. If the privilege level is omitted, the request defaults to `Admin`. If the timeout is omitted during deserialization, it defaults to 900 seconds.

### Script Execution

`ScriptMessage` wraps a reusable `ScriptSpec` and adds execution, machine, schedule, and script identifiers. `ScriptSpec` contains:

- `code`: script source.
- `shell`: the shell or interpreter to use.
- `privilege_level`: optional requested privilege.
- `args`: optional command-line arguments.
- `timeout_seconds`: optional execution limit.
- `env_vars`: optional environment variables, each represented by `ScriptEnvVar`.

A script message uses the `script-execution` kind and produces one `ExecutionRequest`. Script requests default to administrative privilege and a 900-second timeout when those values are absent.

### Scheduled Script Execution

`ScriptScheduleExecutionMessage` represents a durable batch. It contains one execution identifier and a list of `ScriptScheduleExecutionItem` values. Each item has a required script identifier and an embedded `ScriptSpec`.

The message uses the `script-schedule-execution` kind, is marked durable through `ExecutionMessage::DURABLE`, and produces one request per script item. Every generated request shares the batch execution identifier and optional schedule identifier while retaining the item-specific script identifier.

Its result kind is `script-execution`, which allows individual script results to use the same result contract as one-off script execution.

### Routed Script Execution

`RoutedScriptMessage<R>` reuses the `ScriptMessage` payload while selecting a compile-time route through the `ScriptRoute` trait. The two built-in routes are:

| Route type | Message kind | Privilege policy |
| --- | --- | --- |
| `BootstrapRoute` | `script-bootstrap-execution` | `AsRequested` |
| `SoftwareRoute` | `software-execution` | `InteractiveElevated` |

The aliases `BootstrapScriptMessage` and `SoftwareScriptMessage` make these routed forms convenient for subscribers. Routing changes the message kind and policy; request construction remains delegated to the wrapped script message.

## Core Types and Contracts

### Shell and Privilege Types

`ScriptShell` supports PowerShell, Command Prompt, Bash, Python, Nushell, and a generic shell. Incoming shell values are deserialized using uppercase enum names, while `as_param` maps them to executor parameters:

| Enum variant | Executor parameter |
| --- | --- |
| `Powershell` | `powershell` |
| `Cmd` | `cmd` |
| `Bash` | `bash` |
| `Python` | `python` |
| `Nushell` | `nushell` |
| `Shell` | `sh` |

`PrivilegeLevel` distinguishes `User` from `Admin`. `PrivilegePolicy` controls how the execution path interprets the requested level:

- `AsRequested` is the default policy.
- `InteractiveElevated` is used by software-routed execution and permits the elevated interactive workflow defined by the consuming service.

The policy is separate from the requested privilege. A message can request an administrative level while the route determines how that request is applied.

### Execution Request

`ExecutionRequest<'a>` is the executor-facing normalized form. It borrows the execution identifier, code, arguments, and optional identifiers from the source message, while owning the converted environment-variable strings. Its fields are:

- `execution_id`: correlation identifier for the execution.
- `code`: source code or command text.
- `shell`: selected interpreter.
- `privilege`: effective requested privilege, defaulting to `Admin` for supported message types.
- `args`: command arguments.
- `timeout_secs`: execution timeout.
- `env_vars`: environment entries formatted as `name=value`.
- `script_id` and `schedule_id`: optional result and scheduling correlation values.
- `privilege_policy`: route or message policy.

Because the request borrows most input data, conversion avoids copying script bodies and argument arrays. The consumer must keep the originating message alive for the lifetime of the request.

### Execution Message Trait

`ExecutionMessage` defines the common contract for inbound execution messages:

- `KIND` identifies the transport message kind.
- `RESULT_KIND` identifies the result kind and defaults to `KIND`.
- `DURABLE` identifies messages that require durable processing.
- `PRIVILEGE_POLICY` provides a default route policy.
- `from_payload` parses a serialized payload and returns a typed message.
- `execution_id` exposes the correlation identifier.
- `to_requests` converts a message into one or more execution requests.
- `schedule_id` optionally exposes scheduling metadata.

The trait is generic enough for single-request commands, single-request scripts, multi-request schedules, and routed script messages while keeping the execution service independent of concrete payload types.

### Results and Acknowledgements

`RmmResult` is the serialized execution outcome. It includes the execution and machine identifiers, standard output, standard error, exit code, elapsed time, timeout state, and optional error, script, and schedule metadata. Optional fields are omitted during serialization when absent.

`ExecutionAck` confirms receipt or handling of an execution unit. It includes the execution identifier, machine identifier, optional schedule identifier, and the script identifiers covered by the acknowledgement. It is associated with the `execution.acknowledge` kind.

## Serialization Contract

The model uses Serde attributes to define the external payload shape:

- Message structs generally use camel-case field names, such as `executionId`, `timeoutSeconds`, and `scriptIds`.
- Shell and privilege enums use uppercase names for deserialization, such as `POWERSHELL` and `ADMIN`.
- `RmmResult` does not apply a struct-level rename rule, so its serialized field names follow the Rust field names unless configured elsewhere.
- Optional fields use defaults where the execution path has safe fallback behavior.
- Unknown or malformed payloads cause `from_payload` to return an error from JSON deserialization.

A representative script payload is:

```json
{
  "executionId": "exec-123",
  "machineId": "machine-456",
  "scriptId": "script-789",
  "code": "Write-Output 'health check'",
  "shell": "POWERSHELL",
  "privilegeLevel": "ADMIN",
  "args": ["--verbose"],
  "timeoutSeconds": 300,
  "envVars": [
    {
      "name": "MODE",
      "value": "diagnostic",
      "secret": false
    }
  ]
}
```

`ScriptEnvVar::secret` is retained as model metadata, but `ScriptSpec::to_request` currently formats every environment entry as `name=value`. Consumers responsible for logging or displaying requests should therefore treat all environment values as sensitive when appropriate; the model conversion itself does not redact them.

## Request Construction Flow

The following flow shows how each supported message type reaches the executor-facing contract.

```mermaid
flowchart TD
    Payload["Serialized Payload"] --> Kind{"Message Kind"}
    Kind -->|"command-execution"| Command["Parse CommandMessage"]
    Kind -->|"script-execution"| Script["Parse ScriptMessage"]
    Kind -->|"script-schedule-execution"| Batch["Parse Scheduled Message"]
    Kind -->|"Routed Script Kind"| Route["Parse RoutedScriptMessage"]
    Command --> One["Create One ExecutionRequest"]
    Script --> One
    Route --> One
    Batch --> Many["Create One Request per Script"]
    One --> Execute["Execute"]
    Many --> Execute
    Execute --> Outcome["Build RmmResult"]
```

Conversion defaults and metadata propagation are consistent across the message forms:

1. Parse the JSON payload with the concrete implementation of `from_payload`.
2. Read the execution identifier and optional schedule identifier.
3. Apply message-specific defaults for privilege and timeout.
4. Convert the script specification into an `ExecutionRequest`.
5. Preserve script and schedule identifiers for result correlation.
6. Execute the request through the consuming execution service.
7. Serialize the resulting `RmmResult` and, where applicable, publish an `ExecutionAck`.

## Acknowledgement and Durability

`requires_stream_ack` determines whether a subject belongs to an acknowledgement-sensitive result stream. It returns `true` when the subject ends with one of these kinds:

- `execution.acknowledge`.
- The shared delivery-result kind.
- The shared package-update-status kind.
- The shared package-adopt-status kind.

This helper centralizes the suffix check used by the streaming path. It is intentionally broader than execution messages alone because delivery and package-operation outcomes share the same stream acknowledgement rules.

Scheduled execution is explicitly durable through `ExecutionMessage::DURABLE = true`. The other built-in message implementations use the trait default of `false`. Durability describes handling requirements; it does not itself persist a message or retry execution.

## Integration With Client Services

Models Execution is consumed by several adjacent client areas represented in the module tree:

- The execution service owns request scheduling, active execution tracking, and invocation of executors.
- The command listener and execution listener receive transport messages and select the corresponding model type.
- The executor core defines result, privilege, and script-parameter concepts used by platform-specific Unix and Windows executors.
- The delivery and result-store services publish, journal, retry, or settle execution outcomes.
- NATS connection and publishing services carry inbound messages, acknowledgements, and results.
- Logging and metrics services observe execution activity without being part of the model contract.

These services should remain responsible for operational behavior. Models Execution should remain responsible for payload shape, normalization, correlation metadata, and message-level policy.

## Failure Modes and Operational Considerations

### Invalid Payloads

A malformed JSON payload or a value that does not match the declared shell or privilege representation causes deserialization to fail. The listener should reject or report the payload without constructing a partial request.

### Missing Optional Values

Missing script privilege defaults to `Admin`, and missing script timeout defaults to 900 seconds. Missing command timeout also defaults to 900 seconds. These defaults are safety-relevant and should be reflected in operational documentation and tests.

### Empty Scheduled Batches

A scheduled message can contain an empty script list because the `scripts` field defaults to an empty vector. The consuming service should decide whether an empty durable batch is a no-op, an invalid request, or an acknowledgement candidate; the model layer does not impose that policy.

### Environment Secret Handling

The `secret` flag does not alter request construction. Implementations that log requests, emit diagnostics, or include request data in error reports should avoid printing environment values and should apply their own redaction policy.

### Result Correlation

For scheduled execution, multiple requests share an execution identifier. Consumers should use the script identifier and schedule identifier, where present, to distinguish individual outcomes. A result with an omitted optional identifier should not be assumed to belong to a scheduled item.

## Extension Guidelines

When adding a new execution message type:

1. Define a deserializable payload model with an explicit message kind.
2. Implement `ExecutionMessage` and provide a deterministic `to_requests` conversion.
3. Decide whether the message is durable and whether it needs a result kind different from its input kind.
4. Preserve execution, script, and schedule correlation fields where results require them.
5. Reuse `ScriptSpec` when the payload represents a script rather than introducing a parallel script schema.
6. Add coverage for defaults, serialization names, request count, and privilege policy.
7. Keep process execution, transport subscription, persistence, and retry behavior in their respective services.

When adding a new routed script path, implement `ScriptRoute` rather than duplicating `ScriptMessage` parsing and request construction. The route should define only the transport kind and privilege policy that differ from the base script path.

## Summary

Models Execution is the typed execution protocol at the boundary of the OpenFrame client. It converts command and script messages into normalized requests, supports one-off and scheduled work, distinguishes route-specific privilege policies, and defines result and acknowledgement payloads. Its design keeps transport representation and execution mechanics separate while preserving the identifiers and policies required for reliable result delivery.
