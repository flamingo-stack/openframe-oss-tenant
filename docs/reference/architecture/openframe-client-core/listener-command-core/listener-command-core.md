# Listener Command Core

The Listener Command Core module is the command-dispatch runtime for the OpenFrame client agent. It receives typed commands from NATS, coordinates delivery recovery and result publication, prevents invalid or conflicting work from starting, and keeps listening across connection failures. The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of the client packaged by OpenFrame OSS Tenant.

The module is intentionally a generic orchestration layer. Individual command types provide a `CommandHandler` implementation, while the core supplies lifecycle, recovery, sequencing, restart, and outcome semantics.

**Source:** [Listener Command Core implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/mod.rs)

## Purpose And Scope

Listener Command Core has five primary responsibilities:

1. Define the handler contract for command-specific work.
2. Construct a command context containing NATS, configuration, restart, and delivery dependencies.
3. Recover interrupted deliveries before accepting new commands.
4. Start a long-lived listener that subscribes, dispatches, and rebinds after errors.
5. Normalize handler results into outcomes that the delivery layer can publish or defer.

The module does not implement the business operation for tool installation, tool updates, client updates, feature flags, package changes, or uninstall. Those operations are supplied by handler modules registered through the same command-listener pattern.

## Position In The Client

The module sits between the client’s NATS connection infrastructure and command-specific handlers. It consumes command messages and produces delivery results. Configuration and restart services participate in lifecycle decisions, while the result store and delivery-results service provide durable or coordinated result handling.

```mermaid
flowchart LR
    Nats["NATS Command Subject"] --> Listener["Command Listener"]
    Listener --> Handler["Command Handler"]
    Handler --> Services["Client Services"]
    Listener --> Delivery["Delivery Coordinator"]
    Delivery --> ResultStore["Result Store"]
    Delivery --> Results["Delivery Results"]
    Results --> NatsResult["NATS Result Subject"]
    Listener --> Restart["Restart Gate"]
    Listener --> Config["Agent Configuration Service"]
```

At runtime, the listener is created for one handler type. The handler’s `KIND` and `subject` determine which command stream it serves, so the same core can host multiple independent command listeners.

## Architecture Overview

The implementation is organized around four layers:

| Layer | Main elements | Responsibility |
| --- | --- | --- |
| Contract | `CommandHandler`, `Begin`, `Outcome` | Defines typed commands, admission, execution, and result semantics. |
| Context | `CommandContext` | Holds shared services and creates the delivery coordinator. |
| Lifecycle | `CommandListener`, `new`, `start` | Starts recovery, restart reporting, orphan handling, and the reconnect loop. |
| Dispatch internals | `core_nats`, `delivery`, `handlers`, `package_adopt`, `package_update`, `restart` | Implements subscription, delivery bookkeeping, concrete handlers, package operations, and restart coordination. |

The source file declares the dispatch internals as private modules and re-exports the handler and restart types needed by the rest of the client. This keeps command transport policy centralized while allowing command implementations to remain separate.

## Core Types

### CommandHandler

`CommandHandler` is the central extension point. It requires implementations to be cloneable, thread-safe, and suitable for `'static` asynchronous execution.

A handler defines:

- `Command`: a deserializable command payload.
- `Guard`: state acquired during admission and passed into execution.
- `KIND`: the command family identifier used for logging and dispatch.
- `subject(machine_id)`: the NATS subject for a machine-specific command stream.
- `begin(command)`: admission and busy-state checking.
- `run(machine_id, delivery, command, guard)`: asynchronous command execution.

The optional policy constants and hooks extend the common lifecycle:

| Policy or hook | Meaning |
| --- | --- |
| `SEQUENCED` | Treat commands as state-like and avoid rerunning commands at or below the last applied sequence. |
| `RESTARTS_AGENT` | The command may stop the current process before returning; the next process start resolves its result. |
| `REMOVES_AGENT` | Publish the completed result before removing the agent. |
| `applied_sequence` | Supplies a sequence floor maintained outside the shared result store. |
| `DEFERRED_TYPE` | Identifies a delivery type whose result is produced later by another workflow. |
| `owed_deliveries` | Lists dispatch identifiers that still require a deferred answer. |
| `remove_agent` | Performs post-result agent removal for removal commands. |
| `awaiting_restart` | Returns the delivery being held while a restart is pending. |
| `restart_reported` | Records or validates that restart completion has been reported. |

This contract allows ordinary commands and disruptive commands to share the same listener lifecycle without making every handler implement restart or removal behavior.

### Begin

`Begin` represents command admission:

- `Accepted(guard)` means the command may run and carries the guard required by the handler.
- `Busy(detail)` means the handler cannot accept the command because the relevant resource or operation is already occupied.

Admission occurs before the asynchronous work begins. This gives concrete handlers a place to enforce per-tool, per-client, or per-operation exclusivity without duplicating listener logic.

### Outcome

`Outcome` is the normalized result of command execution:

| Outcome | Meaning |
| --- | --- |
| `Done` | The command completed successfully. |
| `RestartRequired` | The command completed but the agent must restart. |
| `Restarting` | The command itself restarts the agent; the next start reports the final state. |
| `Deferred` | Another workflow owns completion and will answer later. |
| `NotSupported(detail)` | The command was understood but is not supported in the current environment. |
| `Failed(detail)` | Execution failed with a formatted error description. |

The conversion implementations make common service results consistent: `Ok(())` becomes `Done`, a successful `ToolChange` becomes either `Done` or `NotSupported`, and errors become `Failed`.

### CommandContext

`CommandContext` is cloneable shared state for listeners. It contains:

- `NatsConnectionManager` for the active NATS connection.
- `AgentConfigurationService` for client configuration and identity data.
- `RestartGate` for restart coordination.
- `Delivery`, constructed from `DeliveryResults`, `ResultStore`, and a flush notification.
- A `OnceCell` used to ensure interrupted-delivery recovery happens once per context.

`CommandContext::new` assembles these dependencies. Its private `recover_once` method prevents multiple listeners sharing a context from repeating the same recovery pass.

### CommandListener

`CommandListener<H>` pairs one handler with one command context. Its `new` constructor is a thin composition function; its `start` method owns the long-running lifecycle.

`start` returns a Tokio join handle. The spawned task performs initial recovery and restart processing, then repeatedly invokes the NATS listener. A listener error does not terminate the task: it is logged, the configured reconnection delay is applied, and subscription is attempted again.

## Startup And Recovery Flow

Startup ordering is significant. Recovery runs before subscription so commands interrupted by the previous process stop are settled before new work can be accepted.

```mermaid
flowchart TD
    Start["CommandListener start"] --> Spawn["Spawn asynchronous listener task"]
    Spawn --> Recover["Recover interrupted deliveries once"]
    Recover --> RestartReport["Report restart completion"]
    RestartReport --> Orphans["Fail orphaned deferred deliveries"]
    Orphans --> Listen["Subscribe and listen on NATS"]
    Listen --> Dispatch["Deserialize and dispatch command"]
    Dispatch --> Outcome["Produce command outcome"]
    Outcome --> Publish["Publish or defer delivery result"]
    Publish --> Listen
    Listen --> Error["Subscription or listener error"]
    Error --> Delay["Wait configured reconnection delay"]
    Delay --> Listen
```

The source explicitly calls recovery, restart completion reporting, and orphan handling before entering the reconnect loop. The latter two operations are implemented by the private NATS dispatch support and use the handler’s restart and deferred-delivery hooks.

## Command Processing Flow

The normal command path combines admission, execution, and delivery bookkeeping. The exact subject and payload depend on the concrete handler, but the control flow is shared.

```mermaid
sequenceDiagram
    participant Bus as NATS
    participant L as Command Listener
    participant H as Command Handler
    participant D as Delivery
    participant S as Result Store
    Bus->>L: Command message
    L->>L: Deserialize typed command
    L->>H: begin(command)
    alt Command accepted
        H-->>L: Accepted(guard)
        L->>H: run(machine, delivery, command, guard)
        H-->>L: Outcome
        L->>D: Record outcome
        D->>S: Journal or update delivery state
        D-->>Bus: Publish result when ready
    else Command is busy
        H-->>L: Busy(detail)
        L->>D: Record rejected or busy result
        D-->>Bus: Publish result
    end
```

The delivery object receives the original delivery reference and coordinates result publication. This is important for commands that are deferred, restart the agent, or remove the agent, because the result may need to survive beyond the current handler call.

## Sequencing, Restart, And Removal

### Sequenced Commands

A sequenced handler can declare `SEQUENCED`. The core uses the handler’s sequence floor and shared delivery state to avoid replaying state transitions that have already been applied. A handler that stores its sequence outside the shared result store can override `applied_sequence`.

This behavior is designed for state-like commands where applying an older command again would be incorrect. It is not a general-purpose ordering guarantee for every command.

### Restarting Commands

Commands that stop or restart the agent use `RESTARTS_AGENT`, `RestartGate`, `awaiting_restart`, and `restart_reported`. The current process can persist enough delivery state for the next process to determine whether the operation completed, failed, or remains unresolved. Startup invokes restart reporting before accepting new messages.

```mermaid
stateDiagram-v2
    [*] --> Listening
    Listening --> Running: command accepted
    Running --> AwaitingRestart: command requests restart
    AwaitingRestart --> Restarted: process starts again
    Restarted --> ResultReported: restart result reported
    ResultReported --> Listening
    Running --> Listening: outcome published
    Listening --> Recovering: process starts with pending delivery
    Recovering --> Listening: recovery complete
```

### Agent Removal

For commands that remove the agent, `REMOVES_AGENT` allows the delivery path to publish the completed result first. The handler’s `remove_agent` hook starts removal after the result is out, preventing the process or its outbox from disappearing before the caller receives confirmation.

## Deferred Delivery And Orphan Handling

A handler may return `Deferred` when it has accepted work but cannot produce the final answer during the current command invocation. The handler can identify the later answer type through `DEFERRED_TYPE` and report still-outstanding dispatch identifiers with `owed_deliveries`.

At startup, the command core checks these outstanding obligations before subscribing. Deferred rows that cannot be reconciled with the handler’s known owed deliveries are treated as orphaned and failed by the dispatch support. This prevents an old deferred delivery from remaining indefinitely unresolved.

The distinction is:

- **Deferred:** intentional handoff to another workflow.
- **Orphaned:** a deferred record that no longer has a valid owner after restart.
- **Recovered:** an interrupted command whose delivery state is settled by startup recovery.

## Reconnection Behavior

The listener runs inside a Tokio task and treats the NATS subscription as restartable. Each iteration logs that the listener is starting, invokes the internal listen operation, logs a successful rebind or an error, waits for `RECONNECTION_DELAY_MS`, and retries.

This design provides process-local resilience for temporary NATS failures. It does not imply that command execution is retried automatically: delivery and sequencing state determine whether a command is rerun, settled, deferred, or failed.

## Handler Families

The command core re-exports the following handler families from its private implementation modules:

- `ClientUninstallHandler`
- `ClientUpdateHandler`
- `FeatureFlagsHandler`
- `ToolInstallationHandler`
- `ToolUninstallHandler`
- `ToolUpdateHandler`
- `PackageAdoptHandler`
- `PackageUpdateHandler`
- `RestartGate`

These handlers represent the command-facing integration points for client lifecycle, feature flags, tool lifecycle, package management, and restart coordination. Their detailed business behavior belongs to their respective implementation modules; Listener Command Core provides the common transport and lifecycle contract.

## Dependency Relationships

```mermaid
flowchart TD
    Context["Command Context"] --> Nats["NATS Connection Manager"]
    Context --> Config["Agent Configuration Service"]
    Context --> Gate["Restart Gate"]
    Context --> Delivery["Delivery Coordinator"]
    Delivery --> Results["Delivery Results"]
    Delivery --> Store["Result Store"]
    Listener["Command Listener"] --> Context
    Listener --> Dispatch["Command Dispatch Support"]
    Dispatch --> Handler["Command Handler"]
    Handler --> Tool["Tool and Client Services"]
```

The dependency direction is deliberately inward: handlers perform domain work, while the command core owns message lifecycle and delivery policy. The result store and delivery-results service are shared infrastructure and are not reimplemented by this module.

## Failure And Operational Semantics

| Situation | Core behavior |
| --- | --- |
| Handler admission rejects work | Represents the rejection as a busy outcome rather than starting execution. |
| Handler returns an error | Converts the error into `Outcome::Failed` with formatted context. |
| Command is unsupported | Preserves the handler’s detail in `Outcome::NotSupported`. |
| Process stops during a command | Recovers the delivery on the next context startup. |
| Restart result is pending | Reports restart completion before normal subscription. |
| Deferred result has no owner | Fails the orphaned delivery during startup. |
| NATS listening fails | Logs the error, waits, and rebinds. |
| Agent removal follows success | Publishes the result before invoking removal. |

## Concurrency And Lifecycle Notes

- `CommandHandler` requires `Clone`, `Send`, `Sync`, and `'static`, allowing handler values to move into Tokio tasks and be shared safely across asynchronous boundaries.
- `CommandListener` is cloneable and captures a cloned listener in the spawned task.
- `OnceCell` makes startup recovery idempotent for a shared `CommandContext`.
- The listener task is intentionally persistent. Callers receive a join handle, while reconnect behavior remains internal to the spawned task.
- The command core delegates resource-level exclusivity to `begin` and its returned guard rather than imposing one global lock across all command kinds.

## Configuration And Integration Points

The module reads the reconnection delay constant `RECONNECTION_DELAY_MS` from the client configuration package. NATS connection acquisition is delegated to `NatsConnectionManager`, and command identity and endpoint construction are delegated to each handler’s `subject` function.

The module is consumed at runtime through the OpenFrame client artifact assembled by OpenFrame OSS Tenant. The pinned upstream library version recorded for this repository is `openframe_agent_lib` `v0.0.5`; the source file linked above identifies the implementation revision used for this documentation.

## Testing Considerations

The source file includes an integration-test module through `integration_tests.rs`. Tests for this module should validate behavior at the lifecycle boundaries rather than only individual conversions:

- recovery occurs before subscription;
- recovery runs once for a shared context;
- busy admission does not invoke `run`;
- each `Outcome` is delivered with the expected delivery state;
- sequenced commands do not replay an already applied sequence;
- deferred deliveries are retained when owned and failed when orphaned;
- restart and removal commands publish results in the required order;
- listener failures cause delayed rebinding instead of task termination.

## Summary

Listener Command Core is the OpenFrame client’s reusable command runtime. It turns handler implementations into durable, reconnecting NATS listeners with explicit semantics for admission, sequencing, deferred completion, restart, agent removal, and result publication. Its most important invariant is startup ordering: delivery recovery and restart reconciliation happen before the listener accepts new commands. This ordering, combined with the result store and handler policy hooks, allows disruptive client operations to remain observable and recoverable across process boundaries.
