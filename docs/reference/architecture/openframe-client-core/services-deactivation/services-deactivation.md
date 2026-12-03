# Services Deactivation

## Overview

The Services Deactivation module protects an installed OpenFrame client when its tenant is no longer available or when the gateway repeatedly rejects token requests. It observes gateway token-endpoint responses, confirms persistent `410 Gone` or `403 Forbidden` responses, stops managed tools, gates outbound work, and probes for recovery with bounded backoff.

A confirmed tenant disappearance can eventually trigger a detached client self-uninstall. The module is implemented by `DeactivationService` in the `openframe_agent_lib` artifact consumed by the OpenFrame client. The implementation source is [deactivation_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deactivation_service.rs).

The feature is enabled only on macOS and Windows. On other platforms, status events are ignored, `is_suspended` remains false, and no deactivation command is issued.

## Responsibilities

The module has five primary responsibilities:

1. Count consecutive `410 Gone` and `403 Forbidden` gateway responses independently.
2. Confirm deactivation after five consecutive responses of either status.
3. Stop all managed tools and expose a fast suspension flag for outbound-call gating.
4. Resume normal operation after a successful `2xx` response.
5. Self-uninstall after a confirmed tenant-gone episode remains active for the configured deadline, subject to a post-restart safety grace period.

The service does not perform tool operations directly on the status-observation path. It places commands on an internal queue and a supervisor task delegates tool stopping, tool restarting, and self-uninstallation to the appropriate platform and service components.

## Architecture Overview

```mermaid
flowchart LR
    Gateway["Gateway token endpoint"] -->|"HTTP status"| Service["DeactivationService"]
    Service -->|"is_suspended"| CallGate["Outbound call gate"]
    Service -->|"StopTools or RestartTools"| Manager["ToolRunManager"]
    Manager --> Tools["Managed tools"]
    Service -->|"Uninstall"| Uninstaller["Detached client uninstall"]
    Service --> Marker["Secured tenant-gone marker"]
    Service --> Probe["Suspension probe scheduler"]
```

`DeactivationService` is constructed with a `DirectoryManager`, which supplies the secured directory used for the persisted tenant-gone marker. It also receives a `ToolRunManager` when `start` is called, allowing the command supervisor to stop or restart all managed tools.

## Core Components

### DeactivationService

`DeactivationService` owns the lifecycle state, the atomic suspension indicator, and the command channel used by the supervisor.

Its state contains:

- The current phase: `Healthy` or `Suspended`.
- The consecutive `410 Gone` count.
- The consecutive `403 Forbidden` count.
- The timestamp of the first `410` in the current gone episode.
- The current suspension-probe delay.
- An idempotency flag indicating whether uninstall has already been requested.
- A monotonic process-start timestamp used for the post-restart grace period.

The state is protected by an asynchronous mutex. The `suspended` field is an `AtomicBool`, so callers can check whether outbound work is gated without acquiring the state mutex.

### Status Observation

`on_gateway_status` is the public status-ingestion entry point:

- `410 Gone` calls the gone-response path.
- `403 Forbidden` calls the forbidden-response path.
- Any successful `2xx` response calls the recovery path.
- Other statuses are treated as transient and do not change the counters or phase.

Status handling is a no-op when the platform feature is disabled.

### Command Supervisor

`start` takes ownership of the command receiver and starts one Tokio task. Calling it again is a no-op because the receiver can be taken only once.

The supervisor handles three internal commands:

- `StopTools`: calls `ToolRunManager::stop_all`.
- `RestartTools`: calls `ToolRunManager::restart_all`.
- `Uninstall`: launches the detached `openframe-client uninstall` process.

Errors from tool operations and uninstall launch attempts are logged under the `deactivation` tracing target. A failed command does not block status detection because command execution is separated from the detection path.

## Deactivation State Machine

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Healthy: "Transient status"
    Healthy --> Healthy: "2xx resets counters"
    Healthy --> Suspended: "Five consecutive 410s"
    Healthy --> Suspended: "Five consecutive 403s"
    Suspended --> Healthy: "2xx clears marker and restarts tools"
    Suspended --> Suspended: "Probe receives 410 or 403"
    Suspended --> Uninstalling: "Confirmed 410 reaches deadline"
    Uninstalling --> Uninstalling: "Duplicate request ignored"
```

The two rejection counters are independent. A successful response clears both counters, clears the persisted marker, resets probe backoff, and—if the client was suspended—queues a tool restart.

A `403 Forbidden` episode can suspend the client, but it cannot by itself trigger self-uninstallation. Only the `410 Gone` path records the tenant-gone timestamp and evaluates the uninstall deadline.

## Confirmation And Suspension Flow

```mermaid
sequenceDiagram
    participant Gateway as Gateway
    participant Service as DeactivationService
    participant Gate as Outbound gate
    participant Tools as ToolRunManager

    Gateway->>Service: Token response status
    alt Five consecutive 410 or 403 responses
        Service->>Gate: Set suspended to true
        Service->>Tools: Queue StopTools
        Service-->>Gateway: Schedule one backoff probe
    else 2xx response
        Service->>Gate: Set suspended to false
        Service->>Tools: Queue RestartTools when previously suspended
    else Other status
        Service-->>Gateway: Leave state unchanged
    end
```

### `410 Gone` Handling

On the first `410` in an episode, the service records the current UTC time as `gone_since` and writes it to the secured marker file. It then increments the consecutive-gone count.

When the count reaches five while healthy, the service:

1. Changes the phase to `Suspended`.
2. Sets the atomic suspension flag.
3. Resets probe backoff to 60 seconds.
4. Queues `StopTools`.
5. Leaves the gone marker in place for recovery and restart persistence.

Each later `410` continues to evaluate whether the uninstall deadline has elapsed. The uninstall request is issued only after the lock is released, preventing the terminal command path from running while the state mutex is held.

### `403 Forbidden` Handling

The forbidden counter follows the same five-response suspension threshold, but it is not part of the uninstall clock. A `403` suspension remains recoverable through a successful response, and the service does not write a tenant-gone marker for it.

### Successful Responses

Any successful HTTP status resets both rejection counters. If a tenant-gone marker exists, it is removed. If the service was suspended, it returns to `Healthy`, clears the atomic flag, and queues `RestartTools`.

The service does not restart tools synchronously. The command supervisor performs the restart asynchronously and logs any failure.

## Probe Backoff

`next_probe_delay` returns the current delay and then doubles the stored delay. The sequence begins at 60 seconds and is capped at 10 minutes:

| Probe request | Returned delay | Next stored delay |
| --- | ---: | ---: |
| 1 | 60 seconds | 120 seconds |
| 2 | 120 seconds | 240 seconds |
| 3 | 240 seconds | 480 seconds |
| 4 | 480 seconds | 600 seconds |
| Later requests | 600 seconds | 600 seconds |

A successful response resets the stored delay to 60 seconds. Entering suspension also resets it, so every new suspension episode starts with the initial probe interval.

The deactivation service does not own the network probe itself. Its caller is responsible for using `is_suspended` and `next_probe_delay` to gate normal traffic and schedule the next status check.

## Self-Uninstall Policy

The self-uninstall policy is deliberately conservative:

| Policy | Value | Meaning |
| --- | ---: | --- |
| Confirmation threshold | 5 | Consecutive `410` responses required |
| Uninstall deadline | 2 hours | Time since the first `410` in the current episode |
| Post-restart grace | 1 hour | Minimum fresh process runtime before uninstall |
| Spawn attempts | 3 | Retries for launching detached uninstall |
| Spawn retry delay | 30 seconds | Delay between failed launch attempts |

The deadline is based on the persisted wall-clock timestamp of the first `410`, allowing the episode to survive process restarts. The post-restart grace uses a monotonic `Instant`, so a client restart near the deadline cannot immediately self-uninstall after only one newly observed `410`.

The deadline is checked only on a fresh `410` after the five-response confirmation threshold has been met. If the deadline is reached during the post-restart grace period, the service defers the action until a later `410` evaluation after the grace period.

### Uninstall Request Semantics

`request_uninstall` is public so a future backend decommission message or another trusted lifecycle path can use the same terminal action as the `410` deadline. It is idempotent:

1. Acquire the state lock.
2. Return immediately if uninstall was already triggered.
3. Mark uninstall as triggered.
4. Log the terminal event.
5. Queue one `Uninstall` command for the supervisor.

The detached uninstall launcher obtains the installed client location from the service layer and calls the platform uninstall helper. If launching fails, it retries three times with a 30-second delay and logs the final failure. Once the command is accepted, the service does not attempt to restore normal operation.

## Persistence And Recovery

The marker file is named `tenant_gone_since` and is stored directly in the client secured directory.

At construction time on supported platforms:

1. The service attempts to read the marker.
2. It parses the contents as an RFC 3339 timestamp.
3. A valid timestamp restores the gone episode's wall-clock start.
4. A missing or invalid marker starts without a persisted timestamp.

A corrupt marker is ignored and logged. This resets the persisted uninstall clock rather than trusting data that cannot be parsed safely. A successful gateway response removes the marker if it exists.

The marker alone does not cause suspension or uninstall after a restart. Five live `410` responses must reconfirm the condition, and the post-restart grace period must also be satisfied before a terminal uninstall can be requested.

## Integration Contract

The expected client integration is:

```rust
let deactivation = DeactivationService::new(&directory_manager);
deactivation.start(tool_run_manager);

// Feed the token endpoint result to the service.
deactivation.on_gateway_status(status).await;

if deactivation.is_suspended() {
    let delay = deactivation.next_probe_delay().await;
    // The caller schedules a single recovery probe after `delay`.
}
```

The service should be started after the `ToolRunManager` exists. Status results should be passed to `on_gateway_status` from the token or gateway interaction layer. Outbound operations should honor `is_suspended`; otherwise, the service can stop tools while unrelated callers continue making normal requests.

The service is compatible with the surrounding client services represented in the module tree, including the client configuration, NATS connection, tool-run, tool-uninstall, and platform system-service layers. Those services own their respective concerns; Services Deactivation coordinates only the lifecycle decision and dispatches the resulting commands.

## Concurrency And Failure Behavior

- The atomic suspension flag provides a low-cost read path for outbound-call gates.
- Mutable counters and lifecycle state are serialized through an asynchronous mutex.
- Detection never waits for tool stopping, tool restarting, or process spawning to finish.
- The command channel is unbounded, so command submission does not fail because of queue capacity; send failures are ignored when the supervisor has already gone away.
- The supervisor logs failures from `stop_all`, `restart_all`, and detached uninstall launch attempts.
- Repeated uninstall requests are collapsed by `uninstall_triggered`.
- Repeated `start` calls do not create multiple supervisors.
- Saturating counter increments prevent integer overflow from changing the state unexpectedly.

## Observability

All module-specific logs use the `deactivation` tracing target. Important events include:

- Loading a persisted tenant-gone marker.
- Starting the gone backoff episode.
- Confirming a tenant-gone or forbidden condition.
- Suspending outbound calls and stopping tools.
- Gateway recovery and tool restart.
- Deferring uninstall during post-restart grace.
- Triggering self-uninstall.
- Failed tool operations or uninstall launch attempts.
- Invalid, unreadable, or unremovable marker files.

The log reasons `backoff_started`, `calls_stopped`, `forbidden_paused`, `recovered`, `grace_deferred`, and `self_destroy_triggered` distinguish the main lifecycle transitions.

## Platform Behavior

| Platform | Deactivation observation | Tool stop or restart | Self-uninstall |
| --- | --- | --- | --- |
| macOS | Enabled | Enabled | Enabled |
| Windows | Enabled | Enabled | Enabled |
| Linux and other platforms | Disabled | Not issued by this module | Not issued by this module |

The source contains platform-specific uninstall and service-management implementations elsewhere in the client artifact. Services Deactivation invokes those abstractions rather than embedding operating-system commands in the status logic.

## Testing Considerations

Tests for this module should verify the following externally visible behavior:

- Fewer than five consecutive `410` responses do not suspend the client.
- Five consecutive `410` responses suspend the client and queue a tool stop.
- Five consecutive `403` responses suspend the client without starting an uninstall clock.
- A `2xx` response clears both counters and recovers a suspended client.
- A successful response removes a valid persisted marker.
- Other status codes do not alter the counters.
- Probe delays double from 60 seconds and cap at 10 minutes.
- A persisted marker requires five live `410` confirmations after restart.
- The two-hour deadline cannot bypass the one-hour post-restart grace period.
- `request_uninstall` is idempotent.
- Uninstall launch failures are retried three times.
- Disabled platforms remain unsuspended and ignore status events.

## Source Reference

The complete implementation, including constants, state transitions, persistence helpers, and platform gating, is available in the [OpenFrame OSS Library source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deactivation_service.rs).
