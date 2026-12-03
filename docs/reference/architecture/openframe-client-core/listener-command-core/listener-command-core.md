# Listener Command Core

Listener Command Core is the command-dispatch foundation for the OpenFrame client agent. It defines the handler contract, owns the shared command context, converts handler results into delivery outcomes, recovers interrupted work, and maintains a reconnecting NATS listener for each command kind.

The module is implemented in the upstream OpenFrame OSS Library and runs in this repository through the `openframe_agent_lib` Cargo artifact. The source file is [openframe-oss-lib `listener/command/mod.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/mod.rs). The tenant repository consumes `openframe_agent_lib` at version `v0.0.5`.

## Purpose And Scope

Listener Command Core provides the common runtime used by concrete command handlers, including client updates, tool installation and removal, feature flags, package adoption, package updates, and restart coordination. It does not implement the business operation for any one command. Instead, it supplies the lifecycle around each operation:

- Identify a command with a handler-specific `KIND` and NATS subject.
- Deserialize an incoming command payload.
- Acquire handler-defined work state through `begin`.
- Execute the operation through `run`.
- Translate the result to an `Outcome`.
- Record or publish the delivery result.
- Recover work interrupted by an agent stop before subscribing again.
- Rebind the listener after NATS or connection failures.

The module is therefore a protocol and lifecycle boundary between NATS command delivery, concrete handler implementations, persistent result handling, and agent restart behavior.

## Architectural Position

The module sits below concrete command handlers and above the agent's NATS connection and result services. `CommandListener<H>` is generic over a `CommandHandler`, so the same lifecycle can be instantiated for different command payloads and operation types.

```mermaid
flowchart LR
    Broker["NATS command subject"] --> Listener["CommandListener<H>"]
    Listener --> Context["CommandContext"]
    Listener --> Handler["Concrete CommandHandler"]
    Context --> Connection["NatsConnectionManager"]
    Context --> Config["AgentConfigurationService"]
    Context --> Delivery["Delivery"]
    Delivery --> Results["DeliveryResults"]
    Delivery --> Store["ResultStore"]
    Delivery --> Flush["Flush notification"]
    Handler --> Restart["RestartGate"]
    Delivery --> Broker
```

The concrete handlers are exposed by the parent command module, while Listener Command Core supplies the shared `CommandHandler` contract and listener loop. The command-specific handler modules should be treated as the owners of payload semantics and business actions; this module owns dispatch orchestration and lifecycle guarantees.

## Core Types

### CommandHandler

`CommandHandler` is the central extension point. It requires handlers to be cloneable, thread-safe, and `'static`, which allows a handler and its listener to be moved into a Tokio task.

A handler defines:

| Member | Role |
| --- | --- |
| `Command` | Deserializable command payload type. |
| `Guard` | Handler-specific state acquired before execution. |
| `KIND` | Stable command-kind label used for logging and dispatch identity. |
| `SEQUENCED` | Indicates state-like commands that must not rerun at or below the last applied sequence. |
| `RESTARTS_AGENT` | Indicates that the command can stop the process before its future returns. |
| `REMOVES_AGENT` | Indicates that the agent is removed after the successful result is published. |
| `subject` | Builds the NATS subject for a machine identifier. |
| `begin` | Attempts to accept the command and returns a guard or a busy reason. |
| `run` | Performs the operation and returns an `Outcome`. |
| `applied_sequence` | Supplies an external sequence floor for sequenced handlers. |
| `DEFERRED_TYPE` | Identifies a delivery type whose answer is completed later. |
| `owed_deliveries` | Reports deferred dispatch identifiers that still require an answer. |
| `remove_agent` | Starts removal after a completed result for removing handlers. |
| `awaiting_restart` | Reports a result waiting for the next process start. |
| `restart_reported` | Records or validates that restart completion has been reported. |

The optional methods have safe defaults. A handler only overrides restart, removal, sequencing, or deferred-delivery behavior when that command kind needs it.

### Begin

`Begin<G>` represents admission control before the command runs:

- `Accepted(G)` means the handler acquired its guard and execution may proceed.
- `Busy(String)` means the operation cannot start because a conflicting operation is already active. The string carries the reason used by the command-delivery layer.

This separates concurrency policy from the operation itself. A handler can reject duplicate or conflicting work without entering its main `run` future.

### Outcome

`Outcome` is the normalized result of command execution:

- `Done` indicates successful completion.
- `RestartRequired` indicates that the operation completed but a restart is required.
- `Restarting` indicates that the command restarted the agent and the next process start must determine the final status.
- `Deferred` indicates that the handler accepted the work and will answer later.
- `NotSupported(String)` reports a recognized operation that the current platform or installation cannot perform.
- `Failed(String)` reports an execution failure with formatted error context.

The module provides conversions from `Result<()>` and `Result<ToolChange>`. A successful unit result becomes `Done`. A `ToolChange::Done` becomes `Done`, a `ToolChange::NotSupported` becomes `NotSupported`, and an error becomes `Failed` with its complete formatted error chain.

### CommandContext

`CommandContext` is the shared, cloneable dependency bundle passed to listeners. It contains:

- `NatsConnectionManager` for connection access and rebinding.
- `AgentConfigurationService` for agent and machine configuration.
- `RestartGate` for restart coordination.
- `Delivery`, which combines `DeliveryResults`, `ResultStore`, and a flush notification.
- A Tokio `OnceCell` used to ensure interrupted-delivery recovery occurs once per context.

The context deliberately centralizes delivery and restart dependencies. Concrete handlers can share the same lifecycle services without duplicating recovery or result-publication setup.

### CommandListener

`CommandListener<H>` pairs one handler with one `CommandContext`. Its `start` method creates a Tokio task and returns its join handle. The task performs startup reconciliation, then repeatedly invokes the NATS listening layer. If listening ends normally or with an error, the task waits for `RECONNECTION_DELAY_MS` before attempting to bind again.

The listener does not terminate as part of its normal reconnect behavior. A caller that needs to stop the agent must use the broader service lifecycle rather than treating a returned listener task as a one-shot operation.

## Startup And Recovery Flow

Startup ordering is significant. Before the listener subscribes to a command subject, it performs three reconciliation steps:

1. `recover_once` settles commands cut short by the previous stop through `Delivery::recover`.
2. `report_restart_completion` handles commands that intentionally restarted the agent.
3. `fail_orphaned` handles deferred deliveries that no longer have a valid owner.

Only after these steps does the listener enter the NATS binding loop. This prevents new commands from racing with recovery of persisted work.

```mermaid
flowchart TD
    Start["CommandListener::start"] --> Spawn["Spawn Tokio task"]
    Spawn --> Recover["Recover interrupted deliveries once"]
    Recover --> RestartReport["Report restart completion"]
    RestartReport --> Orphaned["Fail orphaned deferred deliveries"]
    Orphaned --> Listen["Bind and listen on NATS"]
    Listen -->|"Listener ends"| Delay["Wait reconnection delay"]
    Delay --> Listen
    Listen -->|"Agent shutdown"| Stop["Stop with service lifecycle"]
```

`OnceCell` makes recovery idempotent for all listeners sharing one context. If several command listeners start together, only the first startup path executes the recovery future; subsequent listeners await the same initialization result.

## Command Processing Lifecycle

The internal `core_nats` and `delivery` modules implement the subscription and delivery mechanics. From the public contract, the lifecycle is organized around admission, execution, and settlement:

```mermaid
sequenceDiagram
    participant N as NATS
    participant L as CommandListener
    participant H as CommandHandler
    participant D as Delivery
    participant S as ResultStore

    N->>L: Command payload
    L->>H: Deserialize and begin
    alt command accepted
        H-->>L: Begin::Accepted guard
        L->>H: run machine, delivery, command, guard
        H-->>L: Outcome
        L->>D: Record or publish outcome
        D->>S: Persist delivery state
        D-->>N: Delivery result
    else command is busy
        H-->>L: Begin::Busy reason
        L->>D: Settle busy result
        D-->>N: Delivery result
    end
```

The exact subscription subjects and wire payloads are selected by each handler's `subject` and `Command` type. Listener Command Core does not prescribe one payload schema for all command kinds.

## Sequencing And Idempotency

Handlers can opt into state-like sequencing with `SEQUENCED = true`. For these handlers, the listener can compare an incoming command's sequence against the last applied sequence and answer an already-applied or older command as complete without rerunning the operation. `applied_sequence` supplies a floor for sequence state that is maintained outside the shared result store, such as legacy service state.

This mechanism is important for commands delivered more than once. It keeps a state transition from being repeated merely because a message was retried or a listener reconnected. The handler remains responsible for defining the command payload and its sequence semantics.

## Deferred Work And Restart Semantics

### Deferred Work

A handler returns `Outcome::Deferred` when it takes ownership of a command but cannot answer immediately. `DEFERRED_TYPE` identifies the later answer type, and `owed_deliveries` supplies the dispatch identifiers that still need answers when the listener starts.

During startup, orphaned deferred deliveries are identified before subscription. This gives the agent a deterministic way to fail stale work rather than leaving delivery records unresolved indefinitely.

### Restarting Commands

Commands that can stop the process set `RESTARTS_AGENT = true`. The handler can expose an `awaiting_restart` delivery, while `restart_reported` validates or records the completion of the restart transition. The startup path reports restart completion before accepting new commands, so the result of a command interrupted by the process boundary is reconciled after the next boot.

### Agent Removal

Commands that remove the agent set `REMOVES_AGENT = true`. Their completion path publishes the done result before invoking `remove_agent`. This ordering is essential because agent removal can take away the outbox or other resources needed to deliver the final result.

## Reconnection Behavior

The listener's task runs an unbounded retry loop:

1. Log that the command listener is starting.
2. Delegate subscription and message handling to `core_nats::listen`.
3. Log whether the listener ended successfully or with an error.
4. Wait for the configured `RECONNECTION_DELAY_MS`.
5. Attempt to bind again.

The delay is shared through the update configuration constant rather than hard-coded in the listener. This reduces reconnect pressure during transient NATS or network failures and makes the retry policy consistent with the client configuration.

```mermaid
stateDiagram-v2
    [*] --> Recovering
    Recovering --> ReportingRestart: recovery complete
    ReportingRestart --> Listening: startup reconciliation complete
    Listening --> WaitingToReconnect: NATS listener ended
    WaitingToReconnect --> Listening: delay elapsed
    Listening --> [*]: process shutdown
```

## Dependency Responsibilities

| Dependency | Responsibility in Listener Command Core |
| --- | --- |
| `NatsConnectionManager` | Provides the connection used by command subscription and reconnection. |
| `AgentConfigurationService` | Supplies persisted agent configuration needed by command delivery and handlers. |
| `RestartGate` | Coordinates operations that require or initiate an agent restart. |
| `DeliveryResults` | Supports delivery-result publication and settlement. |
| `ResultStore` | Persists result and delivery state for recovery and reliable publication. |
| `Notify` | Signals result flushing to the delivery layer. |
| `DeliveryRef` | Identifies a command delivery across execution and result settlement. |
| `ToolChange` | Provides the tool-operation result mapped by `Outcome`. |
| Tokio runtime | Supplies tasks, synchronization primitives, timers, and asynchronous execution. |
| Serde | Deserializes handler-specific command payloads. |

## Observability

The listener emits structured tracing events with the handler's `KIND`:

- Startup of a command listener.
- Successful listener termination followed by rebinding.
- Listener errors.
- The configured reconnection delay before retrying.

Because `KIND` is attached to these events, operators can distinguish failures for different command families even when they share the same listener implementation.

## Failure And Recovery Considerations

- A failure returned by `run` is normalized into `Outcome::Failed` rather than being allowed to escape as an unstructured task error.
- A command interrupted by a stop is recovered before any listener using the context subscribes.
- A restart-aware command is reconciled on the next start instead of being marked failed solely because the process stopped.
- A deferred command is explicitly represented and can be reconciled through its owed-delivery contract.
- A NATS listener error does not permanently disable the command path; the listener logs the error, waits, and rebinds.
- Busy work is represented before execution, allowing handlers to protect shared resources without performing partial work.

## Testing And Maintenance Guidance

The source file includes an integration-test module through `integration_tests.rs`. Changes to the handler contract or outcome semantics should be evaluated against at least these scenarios:

1. A command is accepted and completes successfully.
2. A handler reports a busy guard.
3. A handler returns a failure or unsupported tool change.
4. A sequenced command is redelivered at or below the applied sequence.
5. A deferred delivery is recovered or identified as orphaned.
6. A restart-aware command completes across process startup.
7. The listener retries after a NATS error.
8. Multiple listeners sharing a context invoke recovery only once.
9. A removing command publishes its final result before removal begins.

When adding a new command kind, implement `CommandHandler`, define a stable `KIND` and subject, choose the sequencing and lifecycle flags deliberately, and ensure the associated handler owns its payload and business-operation tests. Keep delivery, recovery, and reconnection behavior in Listener Command Core rather than duplicating it in individual handlers.

## Summary

Listener Command Core is the reusable execution shell for OpenFrame client commands. Its `CommandHandler` trait defines the command-specific extension points, `CommandContext` consolidates delivery and lifecycle services, `Outcome` standardizes results, and `CommandListener` provides startup recovery plus resilient NATS subscription. Together, these components make command processing restart-aware, delivery-aware, and consistent across the client agent's command families.
