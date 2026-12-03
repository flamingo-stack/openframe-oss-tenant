# Listener Command Restart

## Introduction

The Listener Command Restart module coordinates a safe restart of the OpenFrame client after a restart has been requested. It is implemented by the Rust `RestartGate` in the OpenFrame OSS Library and runs as part of the `openframe-client` service in OpenFrame OSS Tenant.

The module does not directly stop or relaunch the process. Instead, it closes admission for new command work, waits for active work to drain where possible, accounts for tool operations, scripts, package upgrades, and client updates, and finally emits an internal notification that allows the surrounding service lifecycle to perform the restart.

Source implementation: [OpenFrame OSS Library `restart.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/restart.rs)

## Module Role

The Listener Command Restart module is a coordination boundary between command handling and process lifecycle management:

- **Admission control:** prevents new command handlers from entering the protected work region once shutdown has begun.
- **Command draining:** waits for already-admitted command work to release its read guard.
- **Activity observation:** checks whether tools, scripts, package upgrades, or a client update remain active.
- **Restart signaling:** publishes a one-shot asynchronous notification when the gate has completed its drain-and-request procedure.
- **Restart safety:** avoids unnecessarily stopping the service while a client binary update may be performing its own restart.

The implementation belongs to the `openframe-client-core` portion of the client library. The tenant consumes the assembled client behavior through the `openframe_agent_lib` artifact, which the repository ecosystem records at version `0.0.5`.

## Architecture Overview

`RestartGate` combines a read-write lock, a closing latch, a notification primitive, and shared activity views. The read side represents admitted command work. The write side is used as a barrier: acquiring it requires all admitted readers to finish, and it prevents additional readers from entering.

```mermaid
flowchart LR
    CommandListener["Command Listener"] -->|"admit()"| Gate["RestartGate"]
    Gate -->|"read guard"| CommandWork["Admitted Command Work"]
    RestartRequest["Restart Request"] -->|"drain_and_request()"| Gate
    Gate -->|"checks"| ToolOps["Busy Tools"]
    Gate -->|"checks"| Scripts["Running Scripts"]
    Gate -->|"checks"| Packages["Package Upgrades"]
    Gate -->|"checks"| ClientUpdate["Client Update Pending"]
    Gate -->|"requested()"| Lifecycle["Client Lifecycle Restart Handler"]
```

The command listener and lifecycle handler are outside this module. They use the gate's public or crate-visible methods to coordinate their responsibilities; the restart gate itself remains focused on ordering and observation rather than process control.

## Core Components

### `RestartGate`

`RestartGate` is a cloneable coordination object. Its shared state is safe to use across asynchronous tasks because the lock, notification, and activity handles are stored in reference-counted or synchronization-aware types.

Its fields have these roles:

| Field | Purpose |
| --- | --- |
| `closing` | A latch indicating that restart draining has started. Once set, new command admission is rejected. |
| `work` | An asynchronous read-write lock. Admitted commands hold read guards; restart draining obtains the write side. |
| `requested` | A Tokio notification used to wake the task waiting for the restart request to become ready. |
| `busy_tools` | Shared view of tool operations currently in progress. |
| `running_scripts` | Shared view of scripts currently running. |
| `client_update` | Shared state indicating that a client update is pending. |
| `package_upgrades` | View of package-upgrade activity. |

### `new`

`new` constructs a `RestartGate` from the activity trackers and the closing latch supplied by the client runtime. It initializes a fresh read-write lock and notification object while retaining the shared activity views.

The constructor does not begin draining and does not request a restart. It only establishes the coordination state required by later calls.

Conceptually, its inputs are:

```text
busy_tools: BusyTools
running_scripts: RunningScripts
client_update: ClientUpdatePending
package_upgrades: InProgressView
closing: Latch
```

### `admit`

`admit` is a crate-internal admission operation that returns an owned read-lock guard when command work may proceed. It returns no guard in either of these cases:

1. Another task has already taken or is taking the write lock for restart draining.
2. The closing latch has been set.

A successful admission must retain the returned guard for the lifetime of the command's protected work. Dropping the guard marks that command as drained from the gate's perspective.

The lock check occurs before the latch check. This ordering means a restart task waiting to acquire the write lock can block later admissions even during the small interval before the latch check is observed.

### `drain_and_request`

`drain_and_request` is the main asynchronous restart-coordination operation. It performs the following phases:

1. **Close admission.** Set the closing latch so future commands are rejected.
2. **Set a drain deadline.** The deadline is the current time plus `SELF_RESTART_IDLE_WAIT_SECS`.
3. **Wait for admitted commands.** Acquire the write side of `work`, which completes only after existing read guards are released. If the deadline expires, log a warning and continue.
4. **Poll activity.** While any tracked activity remains and the deadline has not expired, sleep for `SELF_RESTART_IDLE_POLL_SECS` between checks.
5. **Warn on forced progress.** If activity remains at the deadline, log that the client will restart anyway.
6. **Handle a pending client update.** While a client update is pending and no tool operation is active, keep polling. A client update can restart the client itself, so stopping the service underneath an in-progress binary swap could interrupt the update.
7. **Notify the waiter.** Call `notify_one` on the request notifier.

The method is intentionally best-effort. It prefers an idle client but does not indefinitely wait for ordinary command work, scripts, package upgrades, or tool activity after the configured idle wait expires. The pending-client-update loop is a special case because the update may own the restart behavior; it continues until the update is no longer pending or a tool becomes busy.

### `requested`

`requested` asynchronously waits for the notification emitted by `drain_and_request`. It is the hand-off point for the component that owns the actual service restart. The method returns after one notification is available and does not itself perform process termination, service management, or binary replacement.

## Activity Model

The private `busy` predicate treats the client as busy when at least one of the following is true:

- Any tool operation is active.
- Any script is running.
- A package upgrade is in progress.
- A client update is pending.

```mermaid
flowchart TD
    Start["Evaluate client activity"] --> Tools{{"Busy tools?"}}
    Tools -->|"Yes"| Busy["Client is busy"]
    Tools -->|"No"| Scripts{{"Running scripts?"}}
    Scripts -->|"Yes"| Busy
    Scripts -->|"No"| Packages{{"Package upgrade active?"}}
    Packages -->|"Yes"| Busy
    Packages -->|"No"| Update{{"Client update pending?"}}
    Update -->|"Yes"| Busy
    Update -->|"No"| Idle["Client is idle"]
```

This predicate is used for the general drain polling phase. The later client-update loop deliberately checks `client_update` and `busy_tools` separately so a tool operation can prevent the gate from waiting on a client update that will be deferred and retried later.

## Command Admission And Drain Flow

The read-write lock provides the central ordering guarantee:

```mermaid
sequenceDiagram
    participant Handler as Command Handler
    participant Gate as RestartGate
    participant Restart as Restart Coordinator
    participant Work as Protected Work
    Handler->>Gate: Request admission
    Gate-->>Handler: Owned read guard or rejection
    Handler->>Work: Execute command
    Restart->>Gate: drain_and_request()
    Gate->>Gate: Set closing latch
    Gate->>Gate: Acquire write barrier
    Work-->>Gate: Drop read guard
    Gate-->>Restart: Continue after admitted work drains
    Gate->>Gate: Poll tracked activity
    Gate-->>Restart: Notify restart waiter
    Restart->>Gate: requested()
```

Important ordering properties are:

- A command admitted before the write barrier is attempted may finish normally.
- A command that cannot obtain a read guard is not admitted into the protected region.
- Once the closing latch is set, an admission attempt returns no guard.
- The write barrier ensures that already-admitted command work has released its guard before activity polling proceeds.
- Notification is a hand-off, not an acknowledgement of successful process restart.

## Restart Decision Flow

```mermaid
flowchart TD
    Request["Restart requested"] --> Close["Set closing latch"]
    Close --> Deadline["Compute idle wait deadline"]
    Deadline --> Barrier["Wait for command read guards"]
    Barrier --> BarrierTimeout{{"Deadline exceeded?"}}
    BarrierTimeout -->|"Yes"| WarnCommands["Warn and continue"]
    BarrierTimeout -->|"No"| Activity["Check tracked activity"]
    WarnCommands --> Activity
    Activity --> Busy{{"Any tracked activity?"}}
    Busy -->|"Yes and before deadline"| Poll["Sleep for poll interval"]
    Poll --> Activity
    Busy -->|"No or deadline reached"| ToolUpdate["Check pending update and busy tools"]
    ToolUpdate --> WaitUpdate{{"Update pending and tools idle?"}}
    WaitUpdate -->|"Yes"| PollUpdate["Sleep for poll interval"]
    PollUpdate --> ToolUpdate
    WaitUpdate -->|"No"| Notify["Notify one restart waiter"]
```

The warning paths are operationally significant. They indicate that a restart is being allowed to proceed despite work that did not become idle within the configured wait period. The logs identify whether the remaining condition is general command or activity draining, which helps explain a forced restart during diagnostics.

## Integration Boundaries

### Command Listener

The command listener is expected to use `admit` before entering a command's protected execution region. The Listener Command Restart module does not parse command messages or dispatch command-specific handlers. Those responsibilities belong to the surrounding listener command components.

### Activity Services

The gate observes state owned by other client subsystems:

- Tool operation tracking reports whether tool work is busy.
- Execution tracking reports running scripts.
- Package-management state reports active upgrades.
- Client update state reports whether a self-update is pending.

The gate does not mutate these activity sources. It only queries them during the drain procedure.

### Service Lifecycle

The task waiting on `requested` owns the next lifecycle step. That step may be implemented by the client service or platform-specific service integration. Because the source module only emits a notification, platform-specific stop, restart, or self-update behavior remains outside the Listener Command Restart module.

## Timing And Configuration

Two configuration values govern normal polling:

| Configuration value | Use |
| --- | --- |
| `SELF_RESTART_IDLE_WAIT_SECS` | Maximum normal drain interval used to establish the deadline and determine when warnings should be emitted. |
| `SELF_RESTART_IDLE_POLL_SECS` | Delay between checks of tracked activity. |

These values are imported from the client update configuration. The module does not define their numeric values, so deployment-specific documentation should obtain them from the active client configuration rather than assuming defaults.

The deadline is calculated once at the beginning of `drain_and_request`. It bounds waiting for the command write barrier and the general busy-activity phase. The separate client-update wait is governed by its state and tool-busy condition rather than by a second deadline check.

## Concurrency And Failure Behavior

### Concurrent Restart Requests

The gate exposes a shared notification and a shared closing latch. Setting the latch is idempotent at the latch abstraction level, while the notification uses a one-waiter wake-up operation. Callers should therefore treat restart request handling as coordination rather than as a queue of independently tracked restart jobs.

### Long-Running Commands

Long-running admitted commands hold read guards until their protected work completes. The restart coordinator waits for the write barrier until the idle deadline. If the command remains active beyond that point, the coordinator logs a warning and continues.

### Long-Running Tool Or Script Activity

After command guards drain, the coordinator polls the activity views. Remaining activity at the deadline does not cancel the restart. Instead, it produces a warning and allows the notification phase to continue.

### Pending Client Update

A pending client update is treated differently from ordinary activity. When no tool operation is busy, the gate waits for the pending update to clear because the update can restart the client as part of its binary-swap workflow. If a tool is busy, the gate does not wait indefinitely for the update; the update can be deferred and retried when its command or delivery is processed again.

### No Direct Restart Failure Result

None of the three exposed operations returns a restart success or failure result. `admit` reports admission through an optional guard, `drain_and_request` completes after signaling, and `requested` completes after receiving a notification. Errors or failures in the eventual process restart are consequently handled by the service lifecycle layer, not represented by `RestartGate`.

## Testing Surface

The source file declares a colocated test module at `restart_tests.rs`. The visible production API and synchronization behavior imply that tests should focus on:

- Admission succeeding before shutdown begins.
- Admission being rejected after the closing latch is set.
- The write barrier waiting for admitted readers to release.
- Activity polling observing each busy-state source.
- Notification delivery from `drain_and_request` to `requested`.
- Warning-and-continue behavior when the idle wait expires.
- The client-update exception when tools are idle or busy.

The exact test cases and configuration values are defined in the upstream library source and are not duplicated here.

## Operational Summary

When a restart is requested, the Listener Command Restart module first makes the client quiesce from the command system's perspective. It then waits for admitted command work and gives active operations a bounded opportunity to finish. If work remains, it records the condition and signals the lifecycle owner rather than silently blocking indefinitely. A pending client update receives special handling because interrupting a binary swap can be more harmful than allowing the update to complete its own restart path.

This separation keeps restart policy centralized while leaving command dispatch, activity ownership, and platform-specific process control in their respective client components.
