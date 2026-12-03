# Listener Command Restart

## Introduction

The Listener Command Restart module coordinates a safe restart of the OpenFrame client after a restart has been requested. It is implemented by the upstream `openframe_agent_lib` artifact and runs inside the OpenFrame client command-listener process.

The module does not stop the process or perform the platform-specific restart itself. Instead, it creates a restart gate that:

- Stops new commands from being admitted once shutdown begins.
- Allows already admitted commands to finish when possible.
- Waits for tracked tool operations, scripts, package upgrades, and client updates to become idle.
- Applies bounded waiting so a stuck operation cannot block restart forever.
- Notifies the component responsible for completing the client restart.

The implementation source is [restart.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/listener/command/restart.rs).

## Module Role

Listener Command Restart is a coordination boundary between command processing and client lifecycle management. The command listener can admit work through a read lock, while restart handling requests the write side of the same lock. This creates a simple drain protocol:

1. Normal command handling obtains a read guard.
2. Restart marks the gate as closing.
3. New admissions fail after closing is set.
4. The restart path waits for the existing read guards to be released.
5. Additional activity indicators are polled until idle or until the restart deadline expires.
6. A notification wakes the restart consumer.

The gate deliberately separates **restart readiness** from **restart execution**. This keeps platform-specific process or service behavior outside the command listener coordination code.

## Architecture Overview

```mermaid
flowchart LR
    CommandListener["Command Listener"] -->|"admit()"| RestartGate["Restart Gate"]
    RestartGate -->|"read guard"| ActiveCommand["Admitted Command"]
    RestartRequest["Restart Request"] -->|"drain_and_request()"| RestartGate
    RestartGate --> BusyTools["Busy Tools"]
    RestartGate --> RunningScripts["Running Scripts"]
    RestartGate --> ClientUpdate["Client Update Pending"]
    RestartGate --> PackageUpgrades["Package Upgrades"]
    RestartGate --> ClosingLatch["Closing Latch"]
    RestartGate -->|"Notify"| RestartConsumer["Restart Consumer"]
```

### Core Components

| Component | Responsibility |
| --- | --- |
| `RestartGate` | Owns the admission lock, shutdown latch, restart notification, and activity probes. |
| `new` | Constructs a gate from shared activity trackers and a closing latch. |
| `admit` | Attempts to admit a command by acquiring an owned read guard and checking whether closing has started. |
| `drain_and_request` | Closes admission, drains current commands, waits for activity, and signals restart readiness. |
| `requested` | Asynchronously waits for the restart notification. |
| `busy` | Aggregates the four tracked activity conditions used by the drain loop. |

## State And Synchronization Model

`RestartGate` contains two distinct synchronization mechanisms:

- A `Latch` named `closing` represents the admission state. Once set, it remains set for the lifetime of the gate and prevents later command admission.
- An `Arc<RwLock<()>>` named `work` coordinates active commands with restart draining. Commands take read access, while the restart path requests write access. The write request cannot complete while admitted commands still hold read guards.
- An `Arc<Notify>` named `requested` transfers the restart-ready event to a waiting consumer. The event is intentionally one-shot for each drain operation because the gate represents a single closing transition.

The activity trackers are independent of the lock. A command can release its command-admission guard while a tool operation, script, package upgrade, or client update remains active. The drain path therefore checks both lock quiescence and the activity trackers.

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Closing: drain_and_request()
    Closing --> Draining: closing latch set
    Draining --> WaitingForActivity: command lock drained
    WaitingForActivity --> WaitingForActivity: tracked activity remains
    WaitingForActivity --> Signaled: idle or deadline reached
    Signaled --> [*]
```

## Command Admission

The private `admit` method is the entry point used by command-processing code to participate in draining:

1. It clones the shared `work` lock and calls `try_read_owned`.
2. If the write side is already waiting or active, the read attempt fails immediately.
3. If a read guard is acquired, it checks the `closing` latch.
4. If closing is set, the guard is discarded and admission returns `None`.
5. Otherwise, the owned read guard is returned to the caller.

The method performs a non-blocking admission check. This is important during shutdown: a command arriving after the restart path has begun must not wait behind the drain and then start executing.

```mermaid
flowchart TD
    Admission["Command Admission"] --> ReadTry["Try Read Lock"]
    ReadTry -->|"Lock unavailable"| Reject["Reject Admission"]
    ReadTry -->|"Lock acquired"| ClosingCheck{"Closing?"}
    ClosingCheck -->|"Yes"| Reject
    ClosingCheck -->|"No"| Accepted["Return Owned Read Guard"]
    Accepted --> Command["Run Command"]
    Command --> Release["Release Guard"]
```

## Drain And Restart Request Flow

`drain_and_request` implements the bounded shutdown sequence.

### 1. Close Admission

The method first sets the `closing` latch. From this point forward, new commands are rejected even if they race with the drain operation.

It then calculates a deadline using the configured idle-wait duration. The constants are supplied by the client update configuration:

- `SELF_RESTART_IDLE_WAIT_SECS` limits the overall waiting period.
- `SELF_RESTART_IDLE_POLL_SECS` controls the interval between activity checks.

### 2. Drain Admitted Commands

The method logs that restart has been scheduled and awaits the write side of `work` until the deadline. Existing read guards block the write acquisition, so successful acquisition means that admitted commands have released their guards.

If the deadline expires first, the method logs a warning and continues. Restart is therefore fail-open with respect to a command that does not finish: the client will still proceed toward restart rather than wait indefinitely.

### 3. Poll Activity Trackers

After the command lock phase, the method repeatedly evaluates `busy()` while time remains. The gate is busy when any of the following is true:

- `busy_tools.any()` reports an active tool operation.
- `running_scripts.any()` reports a running script.
- `package_upgrades.is_active()` reports an in-progress package upgrade.
- `client_update.is_pending()` reports a pending client update.

If activity remains at the deadline, a warning identifies that restart will proceed despite the remaining operation.

### 4. Handle Client Updates

The final loop treats a pending client update specially. A running client update can restart the client as part of its own update path, so stopping the service underneath it could interrupt the binary swap. The gate waits at the configured polling interval while a client update is pending **and no tool is busy**.

When a tool is busy, the loop does not wait for the client update. The implementation favors allowing the restart request to proceed because tool activity can defer an update and cause the pending state to be re-established when the command is delivered again.

### 5. Notify The Restart Consumer

After the bounded drain and special client-update handling, `requested.notify_one()` wakes one waiter. The gate does not perform the actual process, service, or platform restart; the notified consumer owns that responsibility.

```mermaid
sequenceDiagram
    participant Requester as Restart Requester
    participant Gate as Restart Gate
    participant Commands as Admitted Commands
    participant Activity as Activity Trackers
    participant Consumer as Restart Consumer
    Requester->>Gate: drain_and_request()
    Gate->>Gate: Set closing latch
    Gate->>Commands: Request write lock until deadline
    Commands-->>Gate: Release read guards
    Gate->>Activity: Poll busy state
    Activity-->>Gate: Tool, script, package, update status
    Gate->>Gate: Apply deadline and client-update rules
    Gate-->>Consumer: Notify restart requested
    Consumer->>Consumer: Perform lifecycle-specific restart
```

## Activity And Timeout Semantics

The drain process is intentionally bounded rather than transactional. The following behaviors are significant for maintainers:

| Condition | Behavior |
| --- | --- |
| New command arrives before closing | It may acquire a read guard and execute normally. |
| New command arrives after closing | Admission returns `None`. |
| Existing command is still running | The write lock waits for it until the deadline. |
| Existing command does not finish by the deadline | A warning is logged and draining continues. |
| Tool, script, package, or client activity remains | The gate polls until idle or until the deadline. |
| Activity remains at the deadline | A warning is logged and the restart notification is still sent. |
| Client update is pending with no busy tool | The gate continues polling while the deadline permits. |
| Client update is pending with a busy tool | The special client-update wait ends and the restart request is notified. |

The deadline is established once at the beginning of `drain_and_request`, so lock draining and activity polling share one restart budget. Individual sleeps are not allowed to extend the overall wait beyond that deadline.

## Integration Boundaries

Listener Command Restart relies on state provided by neighboring OpenFrame client subsystems, but it does not own those subsystems:

- The command listener owns command lifecycle and supplies the admission point.
- The execution service exposes whether scripts are running.
- Tool operations expose whether tools are busy.
- The tool run manager exposes whether a client update is pending.
- Package-management coordination exposes whether a package upgrade is active.
- The latch utility records the closing transition.
- The eventual restart consumer waits through `requested` and performs the platform-specific action.

This design avoids coupling the gate to operating-system restart APIs. It also makes the gate reusable across client lifecycle paths that need to request a restart after command processing has settled.

## Operational Observability

The module emits informational and warning logs through `tracing`:

- An informational message records that restart was scheduled and that new commands are no longer accepted.
- A warning records when commands remain active beyond the configured wait.
- A warning records when tracked activity remains beyond the configured wait.

These messages describe bounded-drain behavior rather than failure of the restart request. A warning means the gate has chosen liveness over indefinite waiting.

## Concurrency And Safety Considerations

### Admission Race

`admit` checks the latch after acquiring the read lock. This closes the race in which a command obtains a read lock just as restart begins: if the closing latch is already set, the method returns no admission and drops the guard.

### Writer Preference During Drain

Once the restart path requests the write lock, new readers cannot pass through the lock indefinitely. Combined with the non-blocking `try_read_owned` call, this prevents an unbounded stream of new commands from starving the drain.

### Shared Ownership

The lock and notification are held in `Arc` containers so cloned gate handles can be passed to command-processing and lifecycle tasks without transferring ownership of the underlying synchronization state.

### Bounded Liveness

The timeout and deadline checks ensure that a command or activity tracker cannot prevent the restart notification forever. The tradeoff is that an unfinished operation may be interrupted by the subsequent lifecycle action; callers should therefore use the warning logs and the underlying activity trackers when diagnosing incomplete work.

## Testing Scope

The source file declares a dedicated test module at `restart_tests.rs`. The visible implementation establishes the behaviors that tests should protect:

- Commands are admitted while the gate is open.
- Admission fails after the closing latch is set.
- Active read guards delay write-lock acquisition.
- Restart notification is delivered after draining.
- Busy activity is polled and does not extend beyond the configured deadline.
- Client-update handling respects the distinction between pending updates and busy tools.

The test module is part of the upstream OpenFrame OSS Library source rather than this tenant repository.

## Summary

Listener Command Restart is a small coordination module with a deliberately narrow responsibility: make a restart request safe enough to drain ordinary command work, observe important background activity, and still make progress when work does not become idle. `RestartGate` uses a read/write lock for command admission, a latch for the closing state, shared activity probes for drain decisions, and a notification for handoff to the actual restart mechanism.
