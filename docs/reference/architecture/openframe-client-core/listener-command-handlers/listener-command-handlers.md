# Listener Command Handlers

## Overview

The Listener Command Handlers module is the command-dispatch layer for the OpenFrame client. It converts machine-scoped commands received by the listener into guarded operations on client updates, tool lifecycle, feature flags, and client removal.

The module is implemented in the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library and consumed by the OpenFrame client in OpenFrame OSS Tenant. Its source of truth is [`clients/openframe-client/src/listener/command/handlers.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/handlers.rs).

The handlers implement the shared `CommandHandler` contract. Each handler defines the command type it deserializes, the command kind and subject, whether delivery sequencing applies, how work is reserved, and how the operation reports its outcome.

## Responsibilities

The module has five primary responsibilities:

- Register command-specific subjects using the machine identifier.
- Reject work early when a client update or another tool operation owns the relevant resource.
- Translate service results into listener outcomes such as `Done`, `RestartRequired`, `Restarting`, or `Failed`.
- Preserve sequencing semantics for state-like commands.
- Coordinate process removal or restart behavior when a command changes the client itself.

It deliberately keeps operational work in dedicated services. The handlers are adapters that establish admission control, invoke the service, and map the result to the listener protocol.

## Architecture Overview

```mermaid
flowchart LR
    Bus["Command Message Bus"] --> Listener["Command Listener"]
    Listener --> Handlers["Listener Command Handlers"]
    Handlers --> Flags["Feature Flags Service"]
    Handlers --> ToolInstall["Tool Installation Service"]
    Handlers --> ToolUpdate["Tool Agent Update Service"]
    Handlers --> ToolUninstall["Tool Uninstall Service"]
    Handlers --> ClientUpdate["OpenFrame Client Update Service"]
    Handlers --> Deactivation["Deactivation Service"]
    Handlers --> Outcome["Command Outcome"]
    Outcome --> Delivery["Delivery Result and Restart State"]
```

The listener owns subscription and delivery coordination. The handlers own command-specific admission and delegation. Services own installation, update, uninstall, feature-flag, and deactivation side effects.

## Handler Inventory

| Handler | Command Type | Kind | Subject Pattern | Sequenced | Special Lifecycle Behavior |
| --- | --- | --- | --- | --- | --- |
| `FeatureFlagsHandler` | `FeatureFlagsMessage` | `feature-flags` | `machine.{machine_id}.feature-flags` | Yes | May require a restart |
| `ToolInstallationHandler` | `ToolInstallationMessage` | `tool-installation` | `machine.{machine_id}.tool-installation.v2` | No | Requires a tool-operation guard |
| `ToolUpdateHandler` | `ToolAgentUpdateMessage` | `tool-update` | `machine.{machine_id}.tool-update.v2` | Yes | Requires a tool-operation guard |
| `ToolUninstallHandler` | `ToolUninstallMessage` | `tool-uninstall` | `machine.{machine_id}.tool-uninstall.v2` | No | Requires a tool-operation guard |
| `ClientUpdateHandler` | `OpenFrameClientUpdateMessage` | `client-update` | `machine.{machine_id}.client-update.v2` | Yes | Restarts the agent |
| `ClientUninstallHandler` | `IgnoredAny` | `client-uninstall` | `machine.{machine_id}.client-uninstall.v2` | No | Removes the agent after completion |

The subject patterns are generated from the machine identifier at runtime. The `.v2` suffix distinguishes the current tool, client-update, and client-uninstall command subjects from older wire contracts.

## Command Lifecycle

Every handler follows the same two-stage lifecycle:

1. `begin` validates admission and reserves a guard when the operation needs exclusive access.
2. `run` performs the operation asynchronously and returns an `Outcome`.

`Begin::Accepted` allows execution to proceed. `Begin::Busy` rejects the delivery before side effects begin, using a stable reason such as `tool busy with another operation` or `client update pending`.

```mermaid
flowchart TD
    Receive["Receive Delivery"] --> Decode["Deserialize Command"]
    Decode --> Begin["Call begin"]
    Begin --> Decision{{"Accepted?"}}
    Decision -->|"No"| Busy["Return Busy Result"]
    Decision -->|"Yes"| Run["Call run"]
    Run --> Map["Map Service Result"]
    Map --> Result["Publish Outcome"]
    Result --> Lifecycle{{"Restart or Remove Agent?"}}
    Lifecycle -->|"No"| Complete["Complete Delivery"]
    Lifecycle -->|"Restart"| Restart["Await Next Agent Start"]
    Lifecycle -->|"Remove"| Remove["Remove Agent After Result"]
```

The `CommandHandler` contract also supports sequence floors, deferred deliveries, restart reporting, and agent removal. This module uses sequence and restart hooks where the command semantics require them.

## Feature Flags Handling

`FeatureFlagsHandler` owns the `feature-flags` command. It receives an `Arc<FeatureFlagsService>` and accepts every command during `begin` because conflict handling and sequence application are delegated to the feature-flags service.

During `run`, the handler requires a sequence number on the delivery. A delivery without a sequence is failed with `feature flags without a sequence`. With a valid sequence, it calls `FeatureFlagsService::apply`:

- `FlagsApplied::Unchanged` becomes `Outcome::Done`.
- `FlagsApplied::RestartRequired` becomes `Outcome::RestartRequired`.
- An error becomes `Outcome::Failed` with formatted error context.

The handler exposes the service's applied sequence through `applied_sequence`. This allows the command listener to discard deliveries at or below the state already applied for the machine. It also forwards `awaiting_restart` and `restart_reported`, allowing a feature-flag change to survive an agent restart and be acknowledged afterward.

```mermaid
sequenceDiagram
    participant Listener as Command Listener
    participant Handler as Feature Flags Handler
    participant Service as Feature Flags Service
    participant Agent as Client Process
    Listener->>Handler: feature-flags delivery with sequence
    Handler->>Service: apply(machine, delivery, sequence, command)
    Service-->>Handler: Unchanged or RestartRequired
    Handler-->>Listener: Done or RestartRequired
    Listener->>Agent: Restart when required
    Agent->>Handler: Report restart completion
```

## Tool Installation, Update, and Uninstall

The three tool handlers use `ToolOps` to serialize operations per `tool_agent_id`. The guard is acquired before `run` and is passed into the underlying service so the exclusive operation remains associated with the command.

### Reservation Rules

The shared `reserve_tool` function applies the same admission policy to installation, update, and uninstall:

1. If a client update is pending, return `Begin::Busy("client update pending")`.
2. Attempt to acquire the tool-specific lock from `ToolOps`.
3. If the lock is unavailable, return `Begin::Busy("tool busy with another operation")`.
4. Mark the acquired operation busy.
5. Check the client-update state again before accepting the operation.
6. Return the `ToolOpGuard` only if the second check still permits the operation.

The second client-update check closes the race between a tool operation beginning and a client update becoming pending. A client update marks its pending state before checking for busy tools, so one of the competing operations backs off rather than both proceeding.

```mermaid
flowchart TD
    ToolCommand["Tool Command"] --> PendingOne{{"Client update pending?"}}
    PendingOne -->|"Yes"| RejectUpdate["Busy: client update pending"]
    PendingOne -->|"No"| Lock["Try tool lock"]
    Lock --> Locked{{"Lock acquired?"}}
    Locked -->|"No"| RejectTool["Busy: tool busy with another operation"]
    Locked -->|"Yes"| Mark["Mark tool operation busy"]
    Mark --> PendingTwo{{"Client update pending now?"}}
    PendingTwo -->|"Yes"| RejectRace["Busy: client update pending"]
    PendingTwo -->|"No"| Accepted["Accept with ToolOpGuard"]
```

### Tool Installation

`ToolInstallationHandler` accepts a `ToolInstallationMessage`, reserves the target tool, and calls `ToolInstallationService::install_reserved`. The service receives the reservation guard, which keeps the operation tied to the lock acquired during `begin`.

Its subject is `machine.{machine_id}.tool-installation.v2`, and it is not marked sequenced. Installation admission is therefore based on the tool-operation and client-update guards rather than a command sequence floor.

### Tool Update

`ToolUpdateHandler` accepts a `ToolAgentUpdateMessage`, uses the same reservation policy, and calls `ToolAgentUpdateService::process_update_locked`. It is marked sequenced, so the command listener can suppress stale or already-applied updates before invoking the service.

Its subject is `machine.{machine_id}.tool-update.v2`.

### Tool Uninstall

`ToolUninstallHandler` accepts a `ToolUninstallMessage`, reserves the target tool, and calls `ToolUninstallService::uninstall_reserved`. It obtains the client-update pending state from `ToolRunManager` and passes that manager to the uninstall service, allowing uninstall processing to coordinate with running tools and client-update state.

Its subject is `machine.{machine_id}.tool-uninstall.v2`.

## Client Update Handling

`ClientUpdateHandler` coordinates a self-update of the OpenFrame client. It holds an `OpenFrameClientUpdateService` and a `ToolRunManager`.

During `begin`, it asks the update service to reserve the update. A successful reservation produces an `UpdateGuard` and `Begin::Accepted`. A reservation error becomes `Begin::Busy`, preventing a second update from entering the run phase.

During `run`, it calls `OpenFrameClientUpdateService::apply`:

- `UpdateLaunch::Launched` becomes `Outcome::Restarting`.
- `UpdateLaunch::Skipped` becomes `Outcome::Done`.
- An error clears `ToolRunManager`'s client-update-pending state and becomes `Outcome::Failed`.

The cleanup on failure is important because a failed command is not resent by the listener. Without clearing the pending marker, tool operations could remain blocked behind an update that will never complete. The handler is marked `SEQUENCED` and `RESTARTS_AGENT`, so the listener treats the update as ordered state and expects the next process start to settle the restart lifecycle.

```mermaid
sequenceDiagram
    participant Listener as Command Listener
    participant Handler as Client Update Handler
    participant Update as Client Update Service
    participant Tools as Tool Run Manager
    participant Process as Client Process
    Listener->>Handler: client-update delivery
    Handler->>Update: reserve(command)
    Update-->>Handler: UpdateGuard
    Handler->>Update: apply(command, guard)
    alt update launched
        Update-->>Handler: Launched
        Handler-->>Listener: Restarting
        Listener->>Process: Exit and start updated client
    else update skipped
        Update-->>Handler: Skipped
        Handler-->>Listener: Done
    else update failed
        Update-->>Handler: Error
        Handler->>Tools: clear_client_update_pending()
        Handler-->>Listener: Failed
    end
```

## Client Uninstall Handling

`ClientUninstallHandler` handles a client self-uninstall command whose payload is intentionally ignored through `IgnoredAny`. This permits the handler to accept wire payloads without coupling the operation to a command-specific message structure.

The handler is marked `REMOVES_AGENT`. Its `run` method first checks the compilation target:

- On macOS or Windows, it returns `Outcome::Done`.
- On other platforms, it returns `Outcome::Failed` with `client self-uninstall is not supported on this platform`.

After a successful result, the listener invokes `remove_agent`, which requests removal through `DeactivationService`. Returning the delivery result before removal gives the command infrastructure an opportunity to publish the result before the client disappears.

```mermaid
flowchart TD
    Uninstall["Client uninstall delivery"] --> Platform{{"macOS or Windows?"}}
    Platform -->|"No"| Unsupported["Failed: unsupported platform"]
    Platform -->|"Yes"| Done["Done"]
    Done --> Request["DeactivationService request_uninstall"]
    Request --> Removal["Client removes itself"]
```

## Outcome Semantics

The handlers use the following outcome meanings:

| Outcome | Meaning in This Module |
| --- | --- |
| `Done` | The command completed without requiring an agent restart. |
| `RestartRequired` | Feature flags were applied, but the listener must restart the client to finish activation. |
| `Restarting` | The client update launched a process transition and the current process may stop before the handler returns. |
| `Failed` | Admission or execution failed; the message includes a human-readable reason. |
| `Busy` from `begin` | Work was not started because a conflicting operation owns the required resource. |

The distinction between `RestartRequired` and `Restarting` is intentional. Feature flags can report that a restart is needed while the command infrastructure still controls the transition. A client update launches the transition itself, so it reports `Restarting`.

## Concurrency and Ordering

The module uses several layers of protection:

- `ToolOps` serializes operations for an individual tool agent.
- `ClientUpdatePending` prevents tool changes while a client update is pending.
- `UpdateGuard` serializes client updates.
- `SEQUENCED` marks feature-flag, tool-update, and client-update commands as state-like and eligible for stale-delivery suppression.
- `RESTARTS_AGENT` tells the listener that a command can terminate the current process.
- `REMOVES_AGENT` tells the listener that the agent is intentionally removed after the result is published.

```mermaid
flowchart LR
    ToolInstall["Tool Installation"] --> ToolGuard["ToolOpGuard"]
    ToolUpdate["Tool Update"] --> ToolGuard
    ToolUninstall["Tool Uninstall"] --> ToolGuard
    ToolGuard --> ToolState["Per-tool exclusivity"]
    ClientUpdate["Client Update"] --> UpdateGuard["UpdateGuard"]
    UpdateGuard --> ClientState["Client-update exclusivity"]
    ClientState -.-> ToolState
    FeatureFlags["Feature Flags"] --> Sequence["Applied sequence"]
    ToolUpdate --> Sequence
    ClientUpdate --> Sequence
```

The cross-check in `reserve_tool` is the key coordination point between tool operations and client updates. It prevents a tool operation from being accepted after an update has become pending, while the update path prevents an update from proceeding around an already-busy tool operation.

## Error Handling

Errors are converted to listener-facing outcomes rather than propagated from the handler:

- Missing feature-flag sequence is an explicit failure.
- Service errors are formatted with alternate debug formatting so chained context is retained.
- Busy conditions are returned from `begin`, before the asynchronous run starts.
- Unsupported client self-uninstall targets fail deterministically at runtime.
- A failed client update clears its pending marker because no later redelivery will perform that cleanup.

The handlers do not retry operations themselves. Retry, persistence, delivery settlement, and restart recovery belong to the command listener and the underlying services.

## Integration Boundary

At runtime, this module sits between the command listener and the client services supplied by the OpenFrame client library:

```mermaid
flowchart TD
    Gateway["OpenFrame Command Producer"] --> Subject["Machine-scoped subject"]
    Subject --> Listener["CommandListener"]
    Listener --> Admission["Handler begin"]
    Admission --> Execution["Handler run"]
    Execution --> Services["Client services"]
    Services --> Mapping["Outcome mapping"]
    Mapping --> Settlement["Delivery settlement"]
    Settlement --> Restart["Optional restart or removal"]
```

The module therefore should be changed when a command's wire subject, admission policy, lifecycle flag, or service-result mapping changes. It should not absorb installation, update, locking, persistence, or platform-specific implementation logic that belongs in the injected services.

## Maintenance Guidance

When adding a handler:

1. Define a command type that can be deserialized by the `CommandHandler` contract.
2. Define a stable `KIND` and machine-scoped subject.
3. Decide whether the command is sequenced, restarts the agent, or removes the agent.
4. Reserve all resources in `begin`; do not acquire a long-lived operation lock after execution has started.
5. Pass the acquired guard to the service that performs the operation.
6. Map every service result to an explicit `Outcome`.
7. Consider restart and failure cleanup, especially when a pending marker can block other commands.
8. Preserve the race-safe ordering between client-update state and tool locks.

When modifying an existing handler, verify both sides of the protocol: the subject and command kind used by the producer, and the outcome/lifecycle behavior expected by the command listener.

## Source Reference

The implementation documented here is maintained in OpenFrame OSS Library and consumed through the `openframe_agent_lib` artifact by the OpenFrame client:

- [`handlers.rs` on OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/handlers.rs)
- [`openframe-oss-tenant` repository](https://github.com/flamingo-stack/openframe-oss-tenant)
