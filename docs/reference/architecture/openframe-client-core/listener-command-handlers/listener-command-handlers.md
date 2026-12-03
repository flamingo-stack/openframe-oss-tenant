# Listener Command Handlers

## Introduction

The Listener Command Handlers module is the command-dispatch layer for the OpenFrame client. It converts inbound, machine-scoped commands into guarded asynchronous operations and translates service results into listener outcomes. The module is implemented in the OpenFrame OSS Library's Rust client and is consumed by this repository through the `openframe_agent_lib` artifact.

The handlers cover six command families:

- Feature-flag application
- Tool installation
- Tool updates
- Tool uninstallation
- OpenFrame client updates
- OpenFrame client self-uninstallation

The implementation is maintained in [`handlers.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/handlers.rs). In this repository, the dependency is pinned to OpenFrame OSS Library version `7.0.11`.

## Module Role

A command listener receives a delivery, selects a handler by command kind, deserializes the payload, invokes `begin`, and only then runs the asynchronous operation. This two-stage contract is important: `begin` performs fast admission control and reserves exclusive resources, while `run` performs the potentially long-running work while holding the resulting guard.

```mermaid
flowchart LR
    Delivery["Inbound command delivery"] --> Dispatch["Command listener dispatch"]
    Dispatch --> Decode["Deserialize command"]
    Decode --> Begin["begin: admission and reservation"]
    Begin -->|"Busy"| Busy["Return busy outcome"]
    Begin -->|"Accepted"| Run["run: asynchronous service operation"]
    Run --> Outcome["Done, failed, deferred, or restart outcome"]
    Outcome --> Publish["Publish delivery result"]
    Publish --> Lifecycle["Optional restart or agent removal"]
```

## Architecture Overview

The module is built around the `CommandHandler` trait from the listener command core. Each concrete handler supplies a command type, an optional guard type, a wire-level command kind, a machine-specific subject, and the execution policy flags used by the listener.

```mermaid
flowchart TD
    Core["CommandHandler contract"] --> Flags["FeatureFlagsHandler"]
    Core --> Install["ToolInstallationHandler"]
    Core --> ToolUpdate["ToolUpdateHandler"]
    Core --> ToolUninstall["ToolUninstallHandler"]
    Core --> ClientUpdate["ClientUpdateHandler"]
    Core --> ClientUninstall["ClientUninstallHandler"]
    Flags --> FeatureService["FeatureFlagsService"]
    Install --> InstallationService["ToolInstallationService"]
    ToolUpdate --> AgentUpdateService["ToolAgentUpdateService"]
    ToolUninstall --> UninstallService["ToolUninstallService"]
    ClientUpdate --> ClientUpdateService["OpenFrameClientUpdateService"]
    ClientUninstall --> DeactivationService["DeactivationService"]
    Install --> ToolOps["ToolOps and ToolOpGuard"]
    ToolUpdate --> ToolOps
    ToolUninstall --> ToolOps
    Install --> RunManager["ToolRunManager"]
    ToolUpdate --> Pending["Client update pending state"]
    ToolUninstall --> RunManager
    ClientUpdate --> RunManager
```

The handler implementations come from the `openframe_agent_lib` client library. Their service dependencies provide the platform-specific behavior, persistence, downloads, process control, update staging, and lifecycle actions; the handlers themselves remain focused on routing, admission, and outcome translation.

## Command Registration and Subjects

Each handler identifies a command with `KIND` and subscribes to a machine-specific subject. The `v2` suffix is part of the subject contract for current tool, client-update, and client-uninstall commands.

| Handler | Command kind | Subject pattern | Sequenced | Lifecycle behavior |
| --- | --- | --- | --- | --- |
| `FeatureFlagsHandler` | `feature-flags` | `machine.{machine_id}.feature-flags` | Yes | May require restart |
| `ToolInstallationHandler` | `tool-installation` | `machine.{machine_id}.tool-installation.v2` | No | None declared |
| `ToolUpdateHandler` | `tool-update` | `machine.{machine_id}.tool-update.v2` | Yes | None declared |
| `ToolUninstallHandler` | `tool-uninstall` | `machine.{machine_id}.tool-uninstall.v2` | No | None declared |
| `ClientUpdateHandler` | `client-update` | `machine.{machine_id}.client-update.v2` | Yes | Restarts the agent |
| `ClientUninstallHandler` | `client-uninstall` | `machine.{machine_id}.client-uninstall.v2` | No | Removes the agent |

A sequenced handler uses the delivery sequence to prevent stale state from being applied. `FeatureFlagsHandler` additionally persists and reports its applied sequence through `FeatureFlagsService`; `ToolUpdateHandler` and `ClientUpdateHandler` opt into the listener's standard sequencing behavior.

## Handler Responsibilities

### Feature Flags Handler

`FeatureFlagsHandler` accepts `FeatureFlagsMessage` values and delegates application to `FeatureFlagsService`.

1. `begin` always accepts the command.
2. `run` requires `DeliveryRef.sequence`. A missing sequence is treated as a failure because feature flags are explicitly sequenced.
3. The service result is mapped as follows:
   - `FlagsApplied::Unchanged` becomes `Outcome::Done`.
   - `FlagsApplied::RestartRequired` becomes `Outcome::RestartRequired`.
   - An error becomes `Outcome::Failed` with formatted error context.
4. The handler exposes the service's applied sequence and restart bookkeeping to the command listener.

This design lets a feature-flag command be acknowledged without restart when the effective configuration is unchanged, while retaining enough state to complete a restart-required delivery later.

### Tool Installation Handler

`ToolInstallationHandler` accepts `ToolInstallationMessage` and delegates installation to `ToolInstallationService::install_reserved`.

Before execution, it calls the shared `reserve_tool` function with the target `tool_agent_id`. The reservation returns a `ToolOpGuard`, which holds the per-tool lock for the duration of the operation. The installation service can therefore download assets, prepare directories, configure the tool, and publish installation information without another tool operation interleaving for the same tool.

The installation message can carry the tool identity, version, operating-system download configurations, reinstall behavior, installation and uninstallation arguments, run arguments, optional assets, and an optional service name. The handler does not interpret those fields; it passes the complete command to the installation service.

### Tool Update Handler

`ToolUpdateHandler` handles `ToolAgentUpdateMessage` and is sequenced. Its admission path is the same as installation: it first rejects a client update that is pending and then attempts to reserve the target tool.

Once admitted, `ToolAgentUpdateService::process_update_locked` performs the update while the `ToolOpGuard` remains alive. The guard prevents concurrent installation, update, or uninstall work for that tool. A tool update includes the tool-agent identifier, target version, platform download configurations, and optional asset updates.

### Tool Uninstall Handler

`ToolUninstallHandler` handles `ToolUninstallMessage`. It uses `ToolRunManager` to obtain the current client-update-pending view and shares the per-tool lock with installation and update operations.

After admission, `ToolUninstallService::uninstall_reserved` receives the target identifier, guard, and run manager. This allows the service to stop or remove the tool and coordinate with the tool-run lifecycle while preventing a competing operation from using the same tool.

### Client Update Handler

`ClientUpdateHandler` handles `OpenFrameClientUpdateMessage`, is sequenced, and declares `RESTARTS_AGENT = true`.

Its admission path is distinct from tool operations:

1. `OpenFrameClientUpdateService::reserve` attempts to reserve the client update.
2. A successful reservation produces an `UpdateGuard` and an accepted begin result.
3. A reservation error becomes `Begin::Busy`.
4. `run` applies the update through `OpenFrameClientUpdateService::apply`.
5. `UpdateLaunch::Launched` becomes `Outcome::Restarting`, because the updater will stop or replace the current process.
6. `UpdateLaunch::Skipped` becomes `Outcome::Done`.
7. An error becomes `Outcome::Failed` and clears the client-update-pending marker in `ToolRunManager`.

Clearing the pending marker on failure is necessary because failed commands are not automatically re-sent. Without this cleanup, later tool operations could remain blocked behind an update that can no longer complete.

### Client Uninstall Handler

`ClientUninstallHandler` accepts an ignored payload because the command carries no handler-relevant fields. It declares `REMOVES_AGENT = true`.

The `run` method performs a platform gate. Self-uninstallation is supported only on macOS and Windows; on other platforms it returns `Outcome::Failed` with an explanatory message. On supported platforms it returns `Outcome::Done`. The separate `remove_agent` hook then asks `DeactivationService` to request the actual uninstall after the result has been published.

Separating acknowledgment from removal ensures that the command result can be delivered before the agent removes its own runtime and persisted files.

## Admission Control and Concurrency

Tool installation, tool update, and tool uninstall share `reserve_tool`. The function coordinates two independent forms of exclusion:

- A global client-update-pending signal, which blocks tool changes while the client itself is being updated.
- A per-tool lock in `ToolOps`, which blocks concurrent operations against the same tool agent.

The reservation sequence is deliberately checked twice around lock acquisition. A client update marks itself pending before checking for busy tools. A tool operation checks the pending state before and after taking its per-tool lock. This ordering guarantees that a client update and a tool operation do not both pass admission during the race between their checks.

```mermaid
sequenceDiagram
    participant Command as Command listener
    participant Reserve as reserve_tool
    participant UpdateState as Client update pending
    participant Locks as ToolOps
    participant Service as Tool service

    Command->>Reserve: begin(tool_agent_id)
    Reserve->>UpdateState: is_pending()
    alt client update is pending
        UpdateState-->>Reserve: true
        Reserve-->>Command: Busy(client update pending)
    else no client update is pending
        UpdateState-->>Reserve: false
        Reserve->>Locks: try_lock(tool_agent_id)
        alt tool lock unavailable
            Locks-->>Reserve: lock rejected
            Reserve-->>Command: Busy(tool busy)
        else lock acquired
            Locks-->>Reserve: ToolOpGuard
            Reserve->>UpdateState: is_pending()
            alt update became pending
                UpdateState-->>Reserve: true
                Reserve-->>Command: Busy(client update pending)
            else update still clear
                UpdateState-->>Reserve: false
                Reserve-->>Command: Accepted(ToolOpGuard)
                Command->>Service: run(command, guard)
            end
        end
    end
```

The `ToolOpGuard` owns the underlying lock. Passing it into the service operation makes the critical section explicit and keeps the reservation alive until the asynchronous operation completes or returns an error.

## Outcome Model

The handlers use the shared command outcome model rather than publishing transport-specific responses themselves.

| Outcome | Used by this module | Meaning |
| --- | --- | --- |
| `Done` | Feature flags, tool operations, skipped client updates, supported uninstall | Work completed and the delivery can be settled |
| `RestartRequired` | Feature flags | Configuration was applied, but the agent must restart to activate it |
| `Restarting` | Launched client update | The command initiated an agent restart; completion is reconciled on the next start |
| `Failed` | Invalid sequencing, service errors, unsupported uninstall platform | The command could not complete |
| `Busy` at begin | Tool operations and client updates | Admission was rejected before asynchronous execution |

The handler layer converts service-specific result types into this common vocabulary. This keeps delivery settlement, retry, sequencing, restart recovery, and removal behavior centralized in the listener command core.

## End-to-End Processing Flows

### Tool Operation Flow

```mermaid
flowchart TD
    ToolDelivery["Tool command delivery"] --> ToolDecode["Decode tool message"]
    ToolDecode --> ToolBegin["reserve_tool"]
    ToolBegin -->|"Pending client update"| ToolBusy["Return busy"]
    ToolBegin -->|"Tool lock unavailable"| ToolBusy
    ToolBegin -->|"ToolOpGuard accepted"| ToolRun["Run installation, update, or uninstall service"]
    ToolRun --> ToolRelease["Guard released after operation"]
    ToolRelease --> ToolResult["Map service result to Outcome"]
    ToolResult --> ToolPublish["Settle delivery result"]
```

### Feature Flag Flow

```mermaid
flowchart TD
    FlagDelivery["Feature flag delivery"] --> FlagSequence["Read delivery sequence"]
    FlagSequence -->|"Missing"| FlagFailure["Failed: sequence required"]
    FlagSequence -->|"Present"| FlagApply["Apply flags through FeatureFlagsService"]
    FlagApply -->|"Unchanged"| FlagDone["Done"]
    FlagApply -->|"Restart required"| FlagRestart["RestartRequired"]
    FlagApply -->|"Error"| FlagError["Failed"]
    FlagRestart --> FlagBookkeeping["Track awaiting restart"]
```

### Client Update and Uninstall Flow

```mermaid
flowchart TD
    LifecycleDelivery["Client lifecycle delivery"] --> LifecycleKind{{"Update or uninstall?"}}
    LifecycleKind -->|"Update"| ReserveUpdate["Reserve update"]
    ReserveUpdate --> UpdateApply["Apply update"]
    UpdateApply -->|"Launched"| Restarting["Restarting"]
    UpdateApply -->|"Skipped"| UpdateDone["Done"]
    UpdateApply -->|"Error"| UpdateFailed["Failed and clear pending marker"]
    LifecycleKind -->|"Uninstall"| PlatformGate["Check supported platform"]
    PlatformGate -->|"macOS or Windows"| UninstallDone["Done"]
    PlatformGate -->|"Other platform"| UninstallFailed["Failed"]
    UninstallDone --> RequestRemoval["Request deactivation uninstall"]
```

## Dependency Boundaries

The module intentionally delegates domain work to services rather than embedding it in command handlers.

| Dependency | Responsibility at this boundary |
| --- | --- |
| `FeatureFlagsService` | Applies flags, tracks applied sequence, and tracks restart state |
| `ToolInstallationService` | Installs a reserved tool and coordinates its supporting services |
| `ToolAgentUpdateService` | Updates a reserved tool agent |
| `ToolUninstallService` | Removes a reserved tool and coordinates tool-run state |
| `OpenFrameClientUpdateService` | Reserves and applies an OpenFrame client update |
| `DeactivationService` | Schedules agent deactivation and self-uninstallation |
| `ToolOps` | Provides per-tool locking and busy state |
| `ToolRunManager` | Exposes and clears client-update-pending state and coordinates tool runs |
| `DeliveryRef` | Supplies dispatch identity and optional sequence metadata |

These dependencies also explain why the module is a thin but safety-critical boundary: incorrect admission or outcome mapping can cause duplicate tool changes, stale feature flags, stranded update state, or removal before a result is published.

## Failure and Recovery Considerations

- Feature-flag deliveries without a sequence fail explicitly instead of applying untracked state.
- Busy commands are rejected during `begin`, before a service starts side effects.
- Tool operation contention is scoped by `tool_agent_id`, so unrelated tools can proceed independently.
- Client update contention is treated as a shared lifecycle condition and blocks tool changes.
- Client update failures clear the pending marker because the command will not be re-sent automatically.
- A client update that launches the updater reports `Restarting`, allowing the listener to reconcile completion after process restart rather than incorrectly marking the delivery failed.
- Client uninstall reports completion before requesting removal, preserving the delivery result during teardown.
- Unsupported self-uninstallation platforms fail without invoking deactivation.

## Extension Guidance

When adding a command handler to this module:

1. Define the command payload and identify its machine-specific subject.
2. Implement the `CommandHandler` contract with a meaningful `KIND`.
3. Decide whether the command is sequenced, restarts the agent, or removes the agent.
4. Put admission checks in `begin`; do not start asynchronous side effects before a guard is accepted.
5. Use a guard for any operation that must remain exclusive through `run`.
6. Map service-specific results to the shared `Outcome` variants.
7. Clean up externally visible pending state when a command can fail without being re-sent.
8. Keep lifecycle hooks separate from result publication when a restart or removal can terminate the current process.

## Source and Version Context

The Listener Command Handlers implementation is supplied by the OpenFrame OSS Library client code at version `7.0.11`. The source file used for this documentation is [`clients/openframe-client/src/listener/command/handlers.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/handlers.rs). This repository publishes and runs the OpenFrame client components that assemble that library code into the tenant deployment.
