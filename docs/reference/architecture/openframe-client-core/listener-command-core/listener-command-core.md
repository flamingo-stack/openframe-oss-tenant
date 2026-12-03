# Listener Command Core

The Listener Command Core module is the generic dispatch and lifecycle layer for commands received by an OpenFrame client. It defines the handler contract, supplies shared command execution context, restores interrupted deliveries after a process stop, and keeps each command subscription alive across NATS connection failures.

The module is implemented in the `openframe-client` Rust client and is consumed at runtime through the `openframe_agent_lib` client artifact. The source analyzed for this document is [the command module in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/mod.rs).

## Purpose And Scope

Listener Command Core separates transport and lifecycle concerns from command-specific behavior:

- `CommandHandler` defines the contract that every command implementation must satisfy.
- `CommandListener` owns the long-running subscription and reconnection loop.
- `CommandContext` groups the services needed to process deliveries and recover interrupted work.
- `Begin` provides an early admission decision for busy or accepted work.
- `Outcome` provides a normalized result vocabulary for synchronous, deferred, restart-sensitive, and unsupported commands.

The module does not implement the business operation for client updates, tool installation, feature flags, package adoption, or package updates. Those operations are supplied by handler implementations in the surrounding listener command package, including the listener command handlers, package-adopt, package-update, and restart components.

## Architecture Overview

```mermaid
flowchart LR
    Nats["NATS command subject"] --> Listener["CommandListener<H>"]
    Listener --> Recovery["Delivery recovery"]
    Listener --> Dispatch["Core NATS dispatch"]
    Dispatch --> Handler["CommandHandler implementation"]
    Handler --> Context["CommandContext"]
    Context --> Delivery["Delivery and result store"]
    Context --> Config["Agent configuration service"]
    Context --> Restart["Restart gate"]
    Delivery --> Results["Delivery results"]
    Results --> Nats
    Restart --> Listener
```

At startup, the listener first performs recovery and restart reconciliation before subscribing. Once subscribed, the transport layer dispatches a deserialized command to the handler. The handler uses the context's delivery machinery to acknowledge or defer work and returns an `Outcome` when the command itself completes.

## Core Types And Contracts

### CommandHandler

`CommandHandler` is the central extension point. It requires implementations to be cloneable, thread-safe, and usable for the lifetime of an asynchronous task:

- `Command`: the deserialized command payload. It must implement `DeserializeOwned`, be sendable across tasks, and have a static lifetime.
- `Guard`: handler-owned admission state returned by `begin` and passed to `run`.
- `KIND`: the stable command kind used to identify the handler and its NATS subscription.
- `SEQUENCED`: marks state-like commands for sequence-based deduplication. A delivery at or below the last applied sequence is answered as complete without running the operation.
- `RESTARTS_AGENT`: indicates that the operation may stop the client before `run` returns. The next startup settles the interrupted delivery instead of treating it as an ordinary failure.
- `REMOVES_AGENT`: indicates that the operation removes the client after its result is published.
- `DEFERRED_TYPE`: identifies a delivery type whose final answer is produced later by another subsystem.

The required methods define the processing boundary:

1. `subject(machine_id)` computes the command subject for a client machine.
2. `begin(command)` performs admission checks and returns either `Accepted(guard)` or `Busy(reason)`.
3. `run(machine_id, delivery, command, guard)` performs the operation and returns a future resolving to `Outcome`.

Optional methods support recovery and lifecycle-sensitive commands:

- `applied_sequence` supplies a sequence floor maintained outside the shared result store.
- `owed_deliveries` returns dispatch identifiers that still require a deferred response.
- `remove_agent` starts client removal after a successful result has been sent.
- `awaiting_restart` identifies a result waiting for the next process start.
- `restart_reported` records that restart completion has been reported.

### Begin

`Begin<G>` expresses whether the handler can accept work immediately:

- `Accepted(G)` carries the guard required by `run`.
- `Busy(String)` rejects the delivery while retaining a human-readable reason.

The guard allows each handler to reserve resources or serialize conflicting operations without imposing a single locking strategy on all commands.

### Outcome

`Outcome` normalizes handler results:

- `Done`: processing completed successfully.
- `RestartRequired`: processing completed, but the client must restart as a follow-up action.
- `Restarting`: the command is restarting the client itself; the next startup reports the final state.
- `Deferred`: the handler accepted the work and will publish the final answer later.
- `NotSupported(String)`: the command is understood but unavailable in the current environment.
- `Failed(String)`: processing failed with a formatted diagnostic.

The `From<Result<ToolChange>>` conversion maps `ToolChange::Done` to `Done`, a tool-level unsupported result to `NotSupported`, and an error to `Failed`. The `From<Result<()>>` conversion maps unit success to `Done` and errors to `Failed`. These conversions keep command handlers focused on their operation while the listener retains a consistent result protocol.

## Command Context

`CommandContext` is cloneable and contains the shared dependencies required by command handlers:

- `NatsConnectionManager` supplies the client connection used by command transport.
- `AgentConfigurationService` provides client configuration and identity information.
- `RestartGate` coordinates restart-sensitive command handling.
- `Delivery` combines `DeliveryResults`, `ResultStore`, and a flush notification for durable result handling.
- `OnceCell<()>` protects startup recovery so it runs once even when the context is cloned.

`CommandContext::new` constructs the delivery coordinator and initializes the recovery guard. `recover_once` invokes delivery recovery exactly once before the command listener subscribes. This ordering prevents a newly subscribed listener from racing with recovery of work left by the previous process instance.

## Listener Lifecycle

`CommandListener::new` associates one handler with one shared context. `start` clones that listener and spawns a Tokio task. The spawned task performs the following startup sequence:

1. Recover deliveries interrupted by the previous stop.
2. Report completion for a command that was waiting for restart confirmation.
3. Fail orphaned deferred deliveries that no longer have an owner.
4. Subscribe to the command subject through the internal NATS layer.
5. Rebind after a successful listener exit or log an error after a failed bind.
6. Wait for the configured reconnection delay and retry indefinitely.

The method returns a `JoinHandle<()>` wrapped in `Result`, allowing the caller to retain task ownership while the listener itself remains a long-lived background operation.

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Recovering
    Recovering --> ReportingRestart
    ReportingRestart --> FailingOrphans
    FailingOrphans --> Listening
    Listening --> Listening: message handled
    Listening --> Reconnecting: subscription ended or failed
    Reconnecting --> Listening: delay elapsed
    Listening --> [*]: task cancelled
```

The loop is intentionally resilient. A NATS error does not terminate the command listener; it is logged, followed by a delay based on `RECONNECTION_DELAY_MS`, and then the subscription is attempted again.

## Delivery Processing Flow

The internal `core_nats` and `delivery` modules are declared by the command module but are not expanded in the supplied source. Their responsibilities can be described from the public contract and lifecycle hooks: transport dispatches messages, while delivery coordinates result persistence, acknowledgement, deferred work, and recovery.

```mermaid
sequenceDiagram
    participant Bus as NATS
    participant L as CommandListener
    participant T as Command transport
    participant H as CommandHandler
    participant D as Delivery
    participant S as Result store

    Bus->>L: command delivery
    L->>T: deserialize and dispatch
    T->>H: begin(command)
    alt accepted
        H-->>T: Accepted(guard)
        T->>H: run(machine, delivery, command, guard)
        H-->>T: Outcome
        T->>D: settle outcome
        D->>S: journal or remove result state
        D-->>Bus: acknowledgement or result publication
    else busy
        H-->>T: Busy(reason)
        T->>D: record busy result
        D-->>Bus: acknowledgement or retry response
    end
```

The exact subject format, payload schema, and acknowledgement implementation belong to the internal transport and delivery modules. Handler implementations should therefore use the supplied delivery reference and return the appropriate `Outcome` rather than reproducing transport logic.

## Recovery And Restart Semantics

Listener Command Core is designed for commands that can outlive one process invocation. The trait flags and hooks divide these cases into distinct recovery paths:

### Ordinary Commands

An ordinary command returns `Done`, `NotSupported`, or `Failed`. The delivery layer records and publishes the outcome according to its result-store policy.

### Deferred Commands

A command may return `Deferred` when another service owns the remainder of the operation. `DEFERRED_TYPE` and `owed_deliveries` allow startup to identify deferred responses that are still expected. Deferred rows that are not represented in the handler's owed set can be failed during orphan cleanup, preventing indefinitely pending deliveries.

### Restarting Commands

A handler marked with `RESTARTS_AGENT` can stop the process during execution. The command is represented as `Restarting` rather than failed. On the next startup, `awaiting_restart` and `restart_reported` allow the listener to report the result of the restart-aware operation.

The `RestartGate` used by `CommandContext` coordinates restart requests with active work. Its inputs include busy tools, running scripts, pending client updates, package upgrades, and a closing latch, so a restart can be delayed until conflicting work is safe to interrupt.

### Removing Commands

A handler marked with `REMOVES_AGENT` publishes the completed result before invoking `remove_agent`. This ordering matters because client removal may also remove the local result outbox or terminate the process.

## Integration With Command Handlers

The module tree identifies the principal command families that implement `CommandHandler`:

| Handler family | Responsibility at the command boundary |
| --- | --- |
| Listener command handlers | Client uninstall and update, feature flags, tool installation, tool uninstall, and tool update operations |
| Listener command package adopt | Package adoption workflow backed by the package-adopt runner |
| Listener command package update | Package update orders and status reporting |
| Listener command restart | Restart admission and restart request coordination |

These handlers are assembled by the wider OpenFrame client service layer. The core module supplies their common lifecycle; it does not decide how a tool is installed, how package orders progress, or how feature flags are applied.

## Dependencies And Runtime Placement

The module runs inside the Rust OpenFrame client supplied by the `openframe_agent_lib` artifact. The tenant repository consumes the OpenFrame OSS Library's client functionality at the pinned library version recorded for this repository, while the command source itself is maintained in the library repository.

At runtime, the surrounding client supplies:

- NATS connectivity through `NatsConnectionManager`.
- Durable or recoverable result handling through `DeliveryResults` and `ResultStore`.
- Client identity and configuration through `AgentConfigurationService`.
- Restart coordination through `RestartGate`.
- Handler-specific services such as package runners, tool operations, update services, and feature-flag services.

```mermaid
flowchart TD
    App["OpenFrame client process"] --> Context["CommandContext"]
    Context --> Nats["NATS connection manager"]
    Context --> Config["Agent configuration service"]
    Context --> Gate["Restart gate"]
    Context --> Delivery["Delivery coordinator"]
    Delivery --> Results["Delivery results"]
    Delivery --> Store["Result store"]
    App --> Listeners["Command listeners"]
    Listeners --> Handlers["Command handler families"]
    Handlers --> Domain["Tool, package, update, and feature services"]
```

## Operational Characteristics

### Concurrency

Handlers and contexts are required to be safe to clone and send across asynchronous tasks. Admission guards provide a per-handler mechanism for rejecting conflicting work before execution begins.

### Reconnection

Each listener retries forever after the internal subscription returns. The retry delay is controlled by `RECONNECTION_DELAY_MS`, so operational tuning belongs in configuration rather than in individual handlers.

### Idempotency

Sequenced handlers can use `SEQUENCED` and `applied_sequence` to avoid rerunning stale state updates. Restart and deferred hooks provide additional protection against duplicate or incomplete processing across process boundaries.

### Observability

The listener logs the handler kind when it starts, rebinds, encounters an error, and waits to reconnect. Handler-specific diagnostics are carried through `Outcome::Failed` and the delivery result path.

## Extension Guidance

When adding a new command handler:

1. Define a deserializable command payload.
2. Implement `CommandHandler` with a stable `KIND` and subject builder.
3. Use `begin` to acquire admission state and return a meaningful busy reason.
4. Implement `run` as an asynchronous operation that returns an `Outcome`.
5. Set `SEQUENCED`, `RESTARTS_AGENT`, or `REMOVES_AGENT` only when the command's semantics require it.
6. Implement deferred or restart hooks when the operation completes outside the current process invocation.
7. Use the shared delivery and result-store path rather than publishing an ad hoc response.
8. Verify recovery behavior for process termination, NATS rebinding, duplicate deliveries, and handler-specific resource contention.

## Failure Modes And Recovery

| Condition | Core behavior |
| --- | --- |
| Handler is busy | `begin` returns `Busy`; the transport records the appropriate result behavior. |
| Handler returns an error | Conversion produces `Outcome::Failed` with formatted error context. |
| NATS subscription fails | The listener logs the error, waits for the configured delay, and retries. |
| Process stopped during a command | Startup recovery handles the interrupted delivery before subscription. |
| Deferred work has no owner | Startup orphan handling fails the unowned deferred delivery. |
| Command requires restart | Restart-aware state is reported during the next startup. |
| Client removes itself | The result is published before removal begins. |

## Source Reference

The authoritative implementation for the documented core types and lifecycle is [the OpenFrame OSS Library command module](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/mod.rs). The module is consumed by this repository's OpenFrame client runtime through the library artifact; behavior of the surrounding handler and delivery modules should be consulted in their owning source files when implementing changes.
