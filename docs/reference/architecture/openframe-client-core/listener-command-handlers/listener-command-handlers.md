# Listener Command Handlers

## Introduction

The Listener Command Handlers module contains the command-specific adapters used by the OpenFrame client command listener. It receives decoded machine commands, coordinates admission control, delegates work to client services, and converts service results into listener outcomes.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by the `openframe-client` service in this repository. Its source is [`handlers.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/handlers.rs).

The handlers sit between the generic command listener and operational services such as tool installation, tool updates, feature-flag application, client self-update, and client deactivation.

## Responsibilities

The module has five primary responsibilities:

1. **Identify commands** through a stable command kind and machine-scoped NATS subject.
2. **Decode command payloads** into the command model expected by each handler.
3. **Reserve resources before execution** so conflicting tool or client operations are rejected early.
4. **Delegate execution** to the appropriate service while preserving operation guards.
5. **Translate results into lifecycle outcomes**, including completion, failure, restart, and agent removal.

It does not implement package installation, binary replacement, feature-flag persistence, or deactivation itself. Those behaviors remain in the services injected into each handler.

## Architecture Overview

The generic command infrastructure supplies `CommandHandler`, `Begin`, `Outcome`, and `DeliveryRef`. The handlers specialize that infrastructure for six command kinds.

```mermaid
flowchart LR
    CommandListener["Command Listener"] --> Handlers["Listener Command Handlers"]
    Handlers --> FeatureFlags["Feature Flags Service"]
    Handlers --> ToolInstall["Tool Installation Service"]
    Handlers --> ToolUpdate["Tool Agent Update Service"]
    Handlers --> ToolUninstall["Tool Uninstall Service"]
    Handlers --> ClientUpdate["OpenFrame Client Update Service"]
    Handlers --> Deactivation["Deactivation Service"]
    Handlers --> ToolOps["Tool Operation Coordination"]
    Handlers --> RunManager["Tool Run Manager"]
    Handlers --> Outcome["Command Outcome"]
```

Each handler is cloneable and stores either a service value or an `Arc`-shared service. The constructor functions assemble the dependencies required by the command path without exposing service implementation details to the command listener.

## Handler Inventory

| Handler | Command Kind | Subject Pattern | Sequenced | Guard | Special Lifecycle Behavior |
| --- | --- | --- | --- | --- | --- |
| `FeatureFlagsHandler` | `feature-flags` | `machine.{machine_id}.feature-flags` | Yes | None | May require restart |
| `ToolInstallationHandler` | `tool-installation` | `machine.{machine_id}.tool-installation.v2` | No | `ToolOpGuard` | Rejects conflicting tool or client update work |
| `ToolUpdateHandler` | `tool-update` | `machine.{machine_id}.tool-update.v2` | Yes | `ToolOpGuard` | Rejects conflicting tool or client update work |
| `ToolUninstallHandler` | `tool-uninstall` | `machine.{machine_id}.tool-uninstall.v2` | No | `ToolOpGuard` | Coordinates with client update state |
| `ClientUpdateHandler` | `client-update` | `machine.{machine_id}.client-update.v2` | Yes | `UpdateGuard` | Restarts the agent when an update launches |
| `ClientUninstallHandler` | `client-uninstall` | `machine.{machine_id}.client-uninstall.v2` | No | None | Removes the agent on supported platforms |

`SEQUENCED` indicates that the handler participates in delivery ordering. The sequence is especially important for feature flags, tool updates, and client updates, where applying an older command after a newer one could corrupt state.

## Command Admission And Execution

Every handler follows the same two-stage lifecycle:

1. `begin` performs fast admission checks and creates a guard when execution needs exclusive access.
2. `run` performs the potentially asynchronous operation and returns an `Outcome`.

```mermaid
flowchart TD
    Message["Incoming Command"] --> Decode["Decode Command Payload"]
    Decode --> Begin["Call begin"]
    Begin --> Accepted{{"Accepted?"}}
    Accepted -->|"No"| Busy["Return Busy Outcome"]
    Accepted -->|"Yes"| Execute["Call run with Guard"]
    Execute --> Result{{"Service Result"}}
    Result --> Done["Done"]
    Result --> Failed["Failed"]
    Result --> Restart["Restarting or Restart Required"]
    Result --> Remove["Remove Agent"]
```

Admission failures are deliberate back-pressure. They prevent a command from starting when the relevant tool is already busy or when a client update has claimed the update window. Execution failures are converted to text-based `Outcome::Failed` values so the listener can record and publish a consistent result.

## Feature Flags Handler

`FeatureFlagsHandler` handles the `feature-flags` command. It receives an `Arc<FeatureFlagsService>` and accepts every command during `begin` because ordering and application decisions belong to the feature-flag service.

During `run`, the handler requires a sequence number in `DeliveryRef`. A command without a sequence is rejected with `Outcome::Failed`, because the feature-flag service uses the sequence to enforce ordered application. The service result maps as follows:

- `FlagsApplied::Unchanged` becomes `Outcome::Done`.
- `FlagsApplied::RestartRequired` becomes `Outcome::RestartRequired`.
- An error becomes `Outcome::Failed` with formatted error context.

The handler also exposes the sequence and restart methods required by the command framework:

- `applied_sequence` reports the last applied sequence for a machine.
- `awaiting_restart` returns a delivery awaiting agent restart.
- `restart_reported` tells the service that the restart boundary has been observed.

```mermaid
sequenceDiagram
    participant Listener as Command Listener
    participant Handler as Feature Flags Handler
    participant Service as Feature Flags Service
    Listener->>Handler: feature-flags delivery
    Handler->>Handler: Require delivery sequence
    Handler->>Service: apply(machine, delivery, sequence, command)
    Service-->>Handler: Unchanged, RestartRequired, or error
    Handler-->>Listener: Done, Restart Required, or Failed
```

## Tool Operation Handlers

### Tool Installation Handler

`ToolInstallationHandler` handles `tool-installation` deliveries on the versioned subject ending in `.tool-installation.v2`. It depends on `ToolInstallationService`, `ToolOps`, and `ClientUpdatePending`.

Its `begin` method calls `reserve_tool`. A successful reservation produces a `ToolOpGuard`, which is passed to `ToolInstallationService::install_reserved`. The guard keeps the tool operation marked as busy for the duration of the asynchronous installation.

### Tool Update Handler

`ToolUpdateHandler` handles sequenced `tool-update` deliveries. Its admission path is the same as installation: it reserves the target tool through `reserve_tool` and obtains a `ToolOpGuard`.

Execution delegates to `ToolAgentUpdateService::process_update_locked`. The locked form is significant: the update service receives the guard that was acquired before execution, so another operation cannot interleave with the update for the same tool.

### Tool Uninstall Handler

`ToolUninstallHandler` handles `tool-uninstall` deliveries. It uses `ToolUninstallService`, `ToolRunManager`, and `ToolOps`. The handler obtains the client-update pending state from `ToolRunManager` and uses that state when reserving the tool.

Execution calls `ToolUninstallService::uninstall_reserved` with the tool agent identifier, the operation guard, and the run manager. This allows uninstall processing to coordinate with running tools and the broader client update lifecycle.

### Shared Tool Reservation

The private `reserve_tool` function is the central concurrency boundary for installation, update, and uninstall commands. It applies the following checks in order:

1. If a client update is already pending, return `Begin::Busy` with `client update pending`.
2. Attempt to acquire a per-tool lock through `ToolOps::try_lock`.
3. If the lock cannot be acquired, return `Begin::Busy` with `tool busy with another operation`.
4. Mark the acquired lock busy and create a `ToolOpGuard`.
5. Check the client-update state again before accepting the operation.
6. If a client update became pending during reservation, return busy; otherwise accept the guard.

The second client-update check closes the race between checking update state and acquiring the tool lock. A client update marks itself pending before checking busy tools, so one side backs off instead of allowing both operation classes to proceed concurrently.

```mermaid
flowchart TD
    Start["Reserve Tool"] --> Pending1{{"Client update pending?"}}
    Pending1 -->|"Yes"| RejectUpdate["Reject: client update pending"]
    Pending1 -->|"No"| Lock["Try per-tool lock"]
    Lock --> Locked{{"Lock acquired?"}}
    Locked -->|"No"| RejectBusy["Reject: tool busy"]
    Locked -->|"Yes"| Mark["Mark tool operation busy"]
    Mark --> Pending2{{"Client update pending now?"}}
    Pending2 -->|"Yes"| RejectRace["Reject and release guard"]
    Pending2 -->|"No"| Accept["Accept ToolOpGuard"]
```

## Client Update Handler

`ClientUpdateHandler` handles sequenced `client-update` commands and declares that it restarts the agent through `RESTARTS_AGENT`.

Admission delegates to `OpenFrameClientUpdateService::reserve`. A successful reservation returns an `UpdateGuard`; an error is converted to `Begin::Busy`. The guard prevents overlapping client update attempts.

Execution delegates to `OpenFrameClientUpdateService::apply`:

- `UpdateLaunch::Launched` becomes `Outcome::Restarting`.
- `UpdateLaunch::Skipped` becomes `Outcome::Done`.
- An error clears the client-update-pending marker in `ToolRunManager` and becomes `Outcome::Failed`.

Clearing the pending marker on failure is essential because failed commands are not automatically resent. Without that cleanup, tool operations could remain blocked behind a client update that can no longer complete.

```mermaid
sequenceDiagram
    participant Listener as Command Listener
    participant Handler as Client Update Handler
    participant Update as Client Update Service
    participant Runs as Tool Run Manager
    Listener->>Handler: client-update delivery
    Handler->>Update: reserve(command)
    Update-->>Handler: UpdateGuard or busy error
    Handler->>Update: apply(command, guard)
    alt update launched
        Update-->>Handler: Launched
        Handler-->>Listener: Restarting
    else update skipped
        Update-->>Handler: Skipped
        Handler-->>Listener: Done
    else update failed
        Update-->>Handler: Error
        Handler->>Runs: clear_client_update_pending()
        Handler-->>Listener: Failed
    end
```

## Client Uninstall Handler

`ClientUninstallHandler` handles `client-uninstall` deliveries whose payload is intentionally ignored through `serde::de::IgnoredAny`. The command does not need a structured body because the action is entirely determined by the machine-scoped delivery.

The handler accepts the command during `begin`. During `run`, it checks the compile-time target platform:

- On macOS and Windows, it returns `Outcome::Done`.
- On other platforms, it returns `Outcome::Failed` with an unsupported-platform message.

The actual removal is separated from command completion. When the command framework invokes `remove_agent`, the handler calls `DeactivationService::request_uninstall` asynchronously. This lets the framework acknowledge the command before the self-uninstall workflow removes the running agent.

## Outcomes And Lifecycle Semantics

The handlers use the command framework's outcome vocabulary rather than exposing service-specific result types:

| Outcome | Meaning in this module |
| --- | --- |
| `Done` | The command completed without requiring an agent restart. |
| `Failed` | Admission or execution failed and includes a diagnostic message. |
| `RestartRequired` | The feature-flag change was applied but needs a restart. |
| `Restarting` | A client update was launched and the agent is expected to restart. |
| Agent removal callback | The client uninstall flow should be initiated. |

This separation keeps the listener protocol stable while allowing underlying services to evolve their internal result types.

## Dependency Relationships

The direct dependencies visible in this module are organized by concern:

```mermaid
flowchart TD
    HandlerSet["Handler Set"] --> Models["Command Models"]
    HandlerSet --> Framework["Command Framework"]
    HandlerSet --> FeatureService["Feature Flags Service"]
    HandlerSet --> InstallationService["Tool Installation Service"]
    HandlerSet --> UpdateService["Tool Agent Update Service"]
    HandlerSet --> UninstallService["Tool Uninstall Service"]
    HandlerSet --> ClientService["OpenFrame Client Update Service"]
    HandlerSet --> DeactivationService["Deactivation Service"]
    InstallationService --> Coordination["ToolOps and ClientUpdatePending"]
    UpdateService --> Coordination
    UninstallService --> Coordination
    ClientService --> RunManager["Tool Run Manager"]
```

The command models define the wire-level payloads, while the framework defines delivery metadata, sequencing, guards, and outcomes. Operational services own side effects and persistence. Coordination services provide the locks and state markers needed to make concurrent command delivery safe.

## Concurrency And Ordering

The module uses three complementary controls:

- **Per-command sequencing:** Feature flags, tool updates, and client updates opt into ordered delivery.
- **Per-tool locking:** Tool installation, update, and uninstall commands acquire `ToolOpGuard` before starting.
- **Client-update exclusion:** Tool operations are rejected while a client update is pending, and client update coordination observes tool activity before proceeding.

These controls protect against both duplicate work and cross-domain races. A tool update cannot overlap another operation for the same tool, while a client update cannot leave tool operations waiting indefinitely after an unrecoverable failure.

## Extension Guidance

A new command handler should follow the established pattern:

1. Define a handler struct containing only the services and coordination state it needs.
2. Add a constructor that receives those dependencies explicitly.
3. Implement `CommandHandler` with a concrete command model and guard type.
4. Choose a stable `KIND` and machine-scoped subject.
5. Set `SEQUENCED`, `RESTARTS_AGENT`, or `REMOVES_AGENT` only when the command lifecycle requires it.
6. Perform inexpensive admission checks in `begin`.
7. Keep side effects in a dedicated service and invoke them from `run`.
8. Map service results to framework outcomes without leaking service-specific types.
9. Add a concurrency test when the handler reserves a tool, client update, or other shared resource.

The existing `reserve_tool` implementation should be reused for tool operations rather than replaced with independent lock logic. This preserves the race-prevention behavior shared by installation, update, and uninstall.

## Operational Summary

At runtime, the Listener Command Handlers module is the command boundary for the OpenFrame client. It turns machine-scoped messages into controlled service operations, rejects conflicting work before side effects begin, preserves delivery ordering where required, and reports lifecycle transitions consistently. The module's most important invariant is that client updates and tool operations coordinate through explicit pending state and guards instead of relying only on asynchronous execution order.
