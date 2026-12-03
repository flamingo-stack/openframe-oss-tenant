# Listener Command Restart

The Listener Command Restart module coordinates a safe restart of the OpenFrame client after a restart has been requested. It closes the admission path for new listener commands, waits for active command work and related client operations to become idle, and then signals the waiting restart consumer.

The module is implemented in the upstream `openframe_agent_lib` client library and is assembled into this repository's OpenFrame client. Its source is [`restart.rs` in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/restart.rs).

## Purpose And Scope

Listener Command Restart is a coordination gate, not a process-restart implementation. It answers two questions:

1. Can a new command be admitted while shutdown or restart is being prepared?
2. When has the client finished draining enough work that the service layer may restart it?

The module provides one shared `RestartGate` containing:

- A closing latch that permanently prevents new work after draining begins.
- An asynchronous read-write lock that tracks admitted command work.
- A notification channel used to wake the restart coordinator.
- Activity views for tools, scripts, package upgrades, and a pending client update.

The actual process or service restart is outside this module. The `requested` method only waits for the signal emitted by `drain_and_request`.

## Architectural Position

The module belongs to the OpenFrame client’s listener command subsystem. The command listener and command handlers use the gate to coordinate command admission, while the service lifecycle consumes the restart notification. Activity state is supplied by client services that own the corresponding work.

```mermaid
flowchart LR
    Listener["Command Listener"] -->|"admit command"| Gate["Restart Gate"]
    Gate -->|"read lock"| Work["Admitted Command Work"]
    Gate -->|"inspect activity"| Tools["Busy Tools"]
    Gate -->|"inspect activity"| Scripts["Running Scripts"]
    Gate -->|"inspect activity"| Packages["Package Upgrades"]
    Gate -->|"inspect activity"| Update["Pending Client Update"]
    Restart["Restart Coordinator"] -->|"drain and request"| Gate
    Gate -->|"restart notification"| Restart
```

The implementation is part of the `openframe_agent_lib` artifact consumed by the OpenFrame client. In this repository’s dependency graph, the client library is pinned as `openframe_agent_lib` version `v0.0.5`.

## Core Components

### Restart Gate

`RestartGate` is a cloneable coordinator with shared asynchronous state:

| Field | Role |
| --- | --- |
| `closing: Latch` | Marks that restart draining has started. Once set, admission is rejected. |
| `work: Arc<RwLock<()>>` | Represents admitted command work. Readers represent active commands, while the writer is used to wait for readers to drain. |
| `requested: Arc<Notify>` | Delivers the one-way restart request notification. |
| `busy_tools: BusyTools` | Reports whether a tool operation is active. |
| `running_scripts: RunningScripts` | Reports whether scripts are active. |
| `client_update: ClientUpdatePending` | Reports whether a client update is pending. |
| `package_upgrades: InProgressView` | Reports whether package upgrades are active. |

The gate is cloneable because its coordination state is held in shared `Arc` values and shared activity views. Cloning the gate does not create an independent restart state.

### Constructor

`new` receives all activity trackers and the closing latch, then initializes the shared read-write lock and notification primitive. The constructor does not start a task and does not request a restart.

```rust
pub fn new(
    busy_tools: BusyTools,
    running_scripts: RunningScripts,
    client_update: ClientUpdatePending,
    package_upgrades: InProgressView,
    closing: Latch,
) -> Self
```

### Admission

`admit` is an internal command-admission operation:

```rust
pub(super) fn admit(&self) -> Option<OwnedRwLockReadGuard<()>>
```

It attempts a non-blocking owned read lock. If the lock is available, it then checks the closing latch. Admission succeeds only when both conditions hold:

- No restart drain currently owns or is waiting for the write side of the lock.
- The closing latch is not set.

The returned `OwnedRwLockReadGuard` must remain alive for the duration of the admitted command. Dropping the guard releases that command’s share of the read lock.

This two-step check prevents ordinary command admission after draining starts, while the write lock provides a barrier against already-admitted work.

### Drain And Request

`drain_and_request` starts the restart sequence:

```rust
pub(crate) async fn drain_and_request(&self)
```

Its stages are:

1. Set the closing latch so no new commands are accepted.
2. Compute a deadline using `SELF_RESTART_IDLE_WAIT_SECS`.
3. Wait for the write side of `work`, which blocks until admitted command readers have been released.
4. Poll the broader activity views until they are idle or the deadline expires.
5. Continue waiting for a pending client update only while no tool is busy.
6. Notify one waiter through `requested`.

The method is deliberately bounded. It logs a warning and proceeds when command work or other activity remains after the configured deadline. This prevents a stuck command, tool, script, package upgrade, or update from blocking restart forever.

### Busy Check

The private `busy` method returns true when any of the following is active:

```rust
self.busy_tools.any()
    || self.running_scripts.any()
    || self.package_upgrades.is_active()
    || self.client_update.is_pending()
```

This check is used for the general drain loop. The later client-update loop applies a narrower policy because a running client update may itself restart the client.

### Restart Notification

`requested` waits for the restart signal:

```rust
pub async fn requested(&self)
```

It awaits `Notify::notified()` and returns after `drain_and_request` calls `notify_one`. It does not perform the restart, inspect activity, or reset the gate. The consumer is responsible for handling the notification and invoking the platform or service restart path.

## Restart Drain Flow

```mermaid
flowchart TD
    Start["Restart drain begins"] --> Close["Set closing latch"]
    Close --> Deadline["Calculate restart deadline"]
    Deadline --> Lock["Wait for work write lock"]
    Lock --> Commands["Admitted commands drained"]
    Commands --> Activity{"Other activity remains?"}
    Activity -->|"No"| Update{"Client update pending?"}
    Activity -->|"Yes"| Within{"Deadline remains?"}
    Within -->|"Yes"| Poll["Sleep for idle poll interval"]
    Poll --> Activity
    Within -->|"No"| Warn["Log forced restart warning"]
    Warn --> Update
    Update -->|"No"| Notify["Notify restart waiter"]
    Update -->|"Yes"| ToolBusy{"Tool operation busy?"}
    ToolBusy -->|"Yes"| Notify
    ToolBusy -->|"No"| UpdateWithin{"Deadline remains?"}
    UpdateWithin -->|"Yes"| UpdatePoll["Sleep for idle poll interval"]
    UpdatePoll --> Update
    UpdateWithin -->|"No"| UpdateWarn["Log pending update warning"]
    UpdateWarn --> Notify
```

## Command Admission And Draining

The read-write lock gives the gate a simple lifecycle model:

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Admitting: "try read lock and latch check"
    Admitting --> Open: "read guard held"
    Open --> Closing: "drain_and_request"
    Closing --> Draining: "closing latch set"
    Draining --> Waiting: "wait for write lock"
    Waiting --> Polling: "command readers released"
    Polling --> Polling: "activity remains and deadline remains"
    Polling --> Signaled: "idle or deadline reached"
    Signaled --> [*]
```

### Why A Write Lock Is Used

A read lock allows multiple commands to run concurrently. The drain operation requests the write lock, which is incompatible with all active readers. Therefore, once the write lock is acquired, every command that successfully passed admission has released its guard.

The lock is acquired with `timeout_at`, so the drain operation does not wait indefinitely. If the deadline expires, the method logs that commands are still running and continues with the remaining policy checks.

### Race Avoidance At Shutdown

Admission first attempts the read lock and then checks the closing latch. The closing latch is set before the drain waits for the write lock. A caller that attempts admission after the latch is set is rejected even if it momentarily obtains a read lock. A caller already admitted before the latch was set is allowed to finish and is included in the write-lock drain barrier.

As with any concurrent admission protocol, callers must retain the returned guard for the complete operation they want drained. The gate cannot observe work that occurs after a guard has been dropped.

## Activity Policy

The gate tracks four activity categories, but they do not all have identical restart semantics.

| Activity | Included in `busy` | Behavior during drain |
| --- | ---: | --- |
| Tool operation | Yes | Polled until idle or deadline. A busy tool also prevents waiting for a pending client update. |
| Running script | Yes | Polled until idle or deadline. |
| Package upgrade | Yes | Polled until idle or deadline. |
| Pending client update | Yes | Polled with other activity first, then handled separately. |

The separate client-update loop reflects the implementation comment: a running client update may restart the client as part of a binary swap. Waiting for the service to stop while that update is active could interrupt the swap. Conversely, when a tool is busy, waiting for the client update is not considered worthwhile because the update may be deferred and re-marked during redelivery.

## Timing And Failure Behavior

The timing constants come from the client update configuration module:

- `SELF_RESTART_IDLE_WAIT_SECS` defines the maximum drain window.
- `SELF_RESTART_IDLE_POLL_SECS` defines the interval between activity checks.

The method uses the same absolute deadline for command draining and subsequent activity polling. It logs warnings rather than returning an error when the deadline expires. Consequently, callers should treat the notification as a request to proceed, not as proof that every activity source is idle.

The relevant log outcomes are:

- Informational: restart scheduled, new commands are no longer accepted, and active commands are being drained.
- Warning: commands remain after the configured wait.
- Warning: tool, script, package-upgrade, or client-update activity remains after the configured wait.

## Integration Contracts

### Command Listener Contract

The listener command path should call `admit` before beginning work and retain the returned guard until the command has completed. Because `admit` is `pub(super)`, it is intended for the surrounding listener command implementation rather than as a public library API.

### Restart Coordinator Contract

A restart coordinator should await `requested` and then perform the platform-specific restart. `requested` may be awaited before or during draining, but the coordinator should be prepared for a notification that means the bounded drain policy has completed rather than absolute idleness.

### Activity Tracker Contract

The supplied views must accurately reflect active operations:

- `BusyTools::any` must represent tool operations that must not be interrupted unnecessarily.
- `RunningScripts::any` must represent scripts admitted to the execution service.
- `InProgressView::is_active` must represent package upgrades.
- `ClientUpdatePending::is_pending` must represent an update that can affect the client binary or its restart behavior.

The restart gate does not mutate these trackers. Their owning services are responsible for setting and clearing activity state.

## Concurrency Considerations

- `RestartGate` can be shared across asynchronous tasks through clones.
- `try_read_owned` is non-blocking, so a command does not wait behind a pending restart drain.
- The closing latch is one-way for the lifetime of the gate instance; this module has no reset operation.
- `Notify::notify_one` wakes one waiter. The design assumes a single restart consumer or a consumer that deliberately owns the notification.
- The gate does not cancel active commands. It stops new admission and waits within a bounded window.
- A forced notification can occur while activity remains, so downstream restart logic must tolerate in-flight work according to the service lifecycle contract.

## Process Interaction Summary

```mermaid
sequenceDiagram
    participant Listener as "Command Listener"
    participant Gate as "Restart Gate"
    participant Work as "Command Task"
    participant Activity as "Activity Trackers"
    participant Coordinator as "Restart Coordinator"

    Listener->>Gate: "admit()"
    Gate-->>Listener: "read guard or rejection"
    Listener->>Work: "run admitted command"
    Coordinator->>Gate: "drain_and_request()"
    Gate->>Gate: "set closing latch"
    Gate->>Work: "wait for write lock"
    Work-->>Gate: "release read guard"
    Gate->>Activity: "poll tools, scripts, packages, and update"
    Gate-->>Coordinator: "notify requested()"
    Coordinator->>Coordinator: "perform service restart"
```

## Testing Guidance

The source file includes a sibling test module through `restart_tests.rs`. Tests for this module should focus on observable coordination guarantees rather than implementation timing:

- Admission succeeds before the closing latch is set.
- Admission is rejected after the closing latch is set.
- The drain operation waits for an admitted read guard to be released when the deadline permits.
- The restart notification is emitted after the drain sequence reaches idle or its bounded deadline.
- Busy activity causes polling, but does not prevent eventual notification after the deadline.
- A pending client update is treated differently when a tool is busy.
- Cloned gates observe the same closing, work, activity, and notification state.

Tests should use short configuration durations or controlled activity views so they do not depend on long real-time sleeps.

## Operational Interpretation

A restart request means the client is entering a no-new-work phase. Operators and maintainers should interpret the logs as follows:

- The informational message marks the admission cutoff.
- A command-drain warning indicates that a command did not release its admission guard before the deadline.
- An activity warning indicates that one or more downstream operations remained active when the bounded wait ended.
- The notification indicates that the restart coordinator may proceed under the defined policy; it is not an acknowledgment that all work completed successfully.

## Source And Ownership

The implementation documented here is supplied by OpenFrame OSS Library and executed as part of this repository’s OpenFrame client. Changes to the `RestartGate` implementation should be reviewed together with the listener command lifecycle, execution service, tool operation tracking, package update flow, client update flow, and platform service restart behavior.
