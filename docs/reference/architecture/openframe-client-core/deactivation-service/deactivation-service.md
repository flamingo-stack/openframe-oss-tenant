# Deactivation Service

The Deactivation Service is a lifecycle safety component in the OpenFrame client. It monitors token-endpoint responses from the gateway and converts sustained tenant deactivation signals into progressively stronger client actions:

1. Count consecutive `410 Gone` and `403 Forbidden` responses.
2. Stop managed tools and gate outbound calls after five consecutive responses of either status.
3. Probe the gateway again with bounded exponential backoff while suspended.
4. Resume normal operation when a successful response is received.
5. Start a detached self-uninstall after the tenant has remained gone for the configured deadline and the post-restart safety grace period has elapsed.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the OpenFrame client. The source file is [`deactivation_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deactivation_service.rs).

## Purpose And Scope

The service protects a client whose tenant is no longer available or no longer authorizes access. It is intentionally narrow in scope: it does not make the gateway request itself, interpret arbitrary HTTP failures, or directly stop tools on the detection task. Instead, callers provide token-endpoint statuses through `on_gateway_status`, and the service sends lifecycle commands to an internal supervisor.

Self-uninstallation is enabled only on macOS and Windows. On other platforms, including Linux, status processing and self-uninstall behavior are disabled by the compile-time `ENABLED` flag.

## Architecture Overview

The service has three cooperating responsibilities:

- **Status detection**: `on_gateway_status` classifies `410`, `403`, successful responses, and all other responses.
- **State management**: an asynchronous mutex protects counters, phase, timestamps, backoff, and idempotency state; an atomic flag provides a fast suspended-state query.
- **Action supervision**: an unbounded command channel moves stop, restart, and uninstall work to a Tokio task so detection does not block on tool operations.

```mermaid
flowchart LR
    Gateway["Token Endpoint"] --> Status["on_gateway_status"]
    Status --> State["Protected Deactivation State"]
    State --> Decision["Lifecycle Decision"]
    Decision --> Command["Internal Command Channel"]
    Command --> Supervisor["Deactivation Supervisor"]
    Supervisor --> ToolManager["ToolRunManager"]
    Supervisor --> Uninstall["Detached Client Uninstall"]
    State --> Probe["Suspension Probe Backoff"]
    Probe --> Gateway
```

## Runtime Components

### Deactivation Service

`DeactivationService` owns the service state and exposes the public control surface:

- `new` creates the service, command channel, secured-directory reference, and initial state.
- `is_suspended` reports whether outbound calls are currently gated.
- `on_gateway_status` accepts a gateway response status and updates the state machine.
- `next_probe_delay` returns the current probe delay and doubles it up to the ten-minute cap.
- `start` launches the command supervisor once the tool run manager exists.
- `request_uninstall` provides an idempotent public path for terminal self-uninstallation.

### Tool Run Manager

The service receives a `ToolRunManager` when `start` is called. The manager is used indirectly by the supervisor:

- `StopTools` invokes `stop_all` after suspension.
- `RestartTools` invokes `restart_all` after gateway recovery.

The detection path only enqueues these commands. Errors from tool stopping or restarting are logged by the supervisor and do not prevent the command loop from continuing.

### Platform Uninstall Support

When the supervisor receives `Uninstall`, it obtains the client installation location from the service layer and calls the platform uninstall helper to spawn `openframe-client uninstall` in a detached process. The spawn operation is retried up to three times with a thirty-second delay between attempts.

### Secured Directory Marker

The service persists the timestamp of the first `410 Gone` in a file named `tenant_gone_since` under the client secured directory. This marker allows the gone episode to retain its wall-clock start time across client restarts. A successful response clears the marker.

## State Model

The internal phase has two values:

- **Healthy**: outbound calls are not gated and managed tools operate normally.
- **Suspended**: outbound calls are gated and only the suspension probe should continue.

The `suspended` atomic flag mirrors the phase for inexpensive reads. The asynchronous state also tracks separate `410` and `403` counters, the persisted gone timestamp, probe backoff, whether uninstall has already been triggered, and the monotonic process start time.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Healthy: "Transient or unrelated status"
    Healthy --> Healthy: "Successful response resets counters"
    Healthy --> Suspended: "Five consecutive 410s or 403s"
    Suspended --> Suspended: "410 or 403, probe with backoff"
    Suspended --> Healthy: "Successful response"
    Suspended --> Uninstalling: "Five 410s, gone deadline, grace elapsed"
    Healthy --> Uninstalling: "Explicit request_uninstall"
    Uninstalling --> [*]
```

## Status Handling

### Successful Responses

Any successful HTTP status resets both consecutive counters. It also:

- clears the `gone_since` timestamp,
- resets probe backoff to sixty seconds,
- removes the persisted marker when present,
- clears the suspended flag when the service was suspended, and
- enqueues `RestartTools` after recovery from suspension.

A successful response is the only status that exits suspension. Other statuses are treated as transient or ignored by this service.

### `410 Gone`

A `410 Gone` starts or continues a tenant-gone episode. On the first `410`, the service records the current UTC timestamp and persists it. Each subsequent `410` increments the saturated gone counter.

After five consecutive `410` responses, the service suspends the client. The same threshold is also required before the uninstall deadline can be considered. The uninstall deadline is checked on a fresh `410`, not continuously by a timer.

### `403 Forbidden`

A `403 Forbidden` increments its own counter. Five consecutive `403` responses suspend the client and stop managed tools, but `403` responses do not establish the persisted tenant-gone timestamp and do not independently trigger self-uninstallation.

The `410` and `403` counters are independent. A successful response resets both counters; other statuses do not.

### Other Responses

Non-success responses other than `410` and `403` do not change the deactivation state. This keeps temporary or unrelated gateway failures out of the tenant-deactivation path.

## Suspension And Recovery Flow

```mermaid
sequenceDiagram
    participant Gateway as Token Endpoint
    participant Service as Deactivation Service
    participant Tools as ToolRunManager
    participant Probe as Suspension Probe

    Gateway->>Service: 410 Gone or 403 Forbidden
    Service->>Service: Increment status-specific counter
    Service->>Service: Persist first 410 when applicable
    Service->>Service: Confirm five consecutive responses
    Service->>Tools: Enqueue StopTools
    Service-->>Service: Set suspended flag
    loop While suspended
        Service->>Probe: Request next probe delay
        Probe->>Gateway: Probe token endpoint
        Gateway-->>Service: Gateway status
    end
    Gateway-->>Service: 2xx success
    Service->>Service: Reset counters and backoff
    Service->>Service: Clear gone marker
    Service->>Tools: Enqueue RestartTools
```

The probe delay begins at sixty seconds and doubles after each call to `next_probe_delay`, capped at ten minutes. Recovery resets the delay to its initial value.

## Self-Uninstall Policy

Self-uninstallation is deliberately guarded by multiple conditions:

1. The platform must support the feature: macOS or Windows.
2. At least five consecutive `410 Gone` responses must have been observed.
3. The current gone episode must have lasted at least two hours from the persisted first-`410` timestamp.
4. At least one hour must have elapsed since the current process started.
5. The uninstall command must not already have been triggered.

The two-hour wall-clock deadline allows the gone episode to span restarts. The one-hour monotonic post-restart grace prevents a reboot near the deadline from allowing one newly observed `410` to immediately destroy the client. The deadline is evaluated only when another `410` arrives, so there is no independent deadline timer.

```mermaid
flowchart TD
    Gone["Fresh 410 Gone"] --> Count{"Five consecutive 410s?"}
    Count -->|"No"| Wait["Continue monitoring"]
    Count -->|"Yes"| Age{"Gone for at least two hours?"}
    Age -->|"No"| Wait
    Age -->|"Yes"| Grace{"Process grace of one hour elapsed?"}
    Grace -->|"No"| Defer["Defer uninstall"]
    Grace -->|"Yes"| Request["request_uninstall"]
    Request --> Guard{"Already triggered?"}
    Guard -->|"Yes"| Done["No duplicate command"]
    Guard -->|"No"| Queue["Queue Uninstall"]
    Queue --> Spawn["Spawn detached uninstall"]
    Spawn --> Retry{"Launch succeeded?"}
    Retry -->|"No, attempts remain"| Delay["Wait thirty seconds"]
    Delay --> Spawn
    Retry -->|"Yes or attempts exhausted"| Done
```

`request_uninstall` sets `uninstall_triggered` before sending the command, making repeated calls idempotent. The supervisor performs the terminal action after the state lock has been released.

## Command Supervision

The internal command enum contains three actions:

| Command | Effect |
| --- | --- |
| `StopTools` | Calls `ToolRunManager::stop_all`. |
| `RestartTools` | Calls `ToolRunManager::restart_all`. |
| `Uninstall` | Launches the detached client self-uninstall with retry handling. |

`start` takes the receiver from an option protected by a standard mutex. Consequently, only the first call starts the supervisor; later calls are no-ops. The method is intended to be called once after the tool run manager has been initialized.

## Persistence And Failure Handling

The marker file contains an RFC 3339 timestamp. Loading occurs during construction only when deactivation is enabled. The following behaviors are important operationally:

- A missing marker behaves as though no gone episode is active.
- A malformed marker is ignored, and a warning is emitted; the timestamp-based uninstall clock is reset.
- A marker write failure is logged but does not stop status processing.
- Marker removal failure is logged after recovery, while the in-memory state still returns to healthy.
- A marker loaded after restart does not by itself suspend the client. Five live `410` responses must reconfirm the condition before suspension or uninstall can proceed.

The service uses the persisted timestamp for elapsed real time and `Instant` for the post-restart grace period. This separates the cross-restart deadline from the in-process safety floor.

## Concurrency And Idempotency

The service combines three synchronization mechanisms:

- `AsyncMutex<State>` serializes status transitions and deadline decisions.
- `AtomicBool` makes `is_suspended` suitable for frequent reads without taking the state lock.
- The command channel decouples status processing from potentially slow tool and process operations.

The uninstall decision is computed while holding the state lock, but the uninstall command is requested only after releasing it. This avoids holding the state lock while interacting with the supervisor. The `uninstall_triggered` flag ensures that multiple status events or explicit requests cannot enqueue duplicate uninstall actions.

## Configuration Constants

The implementation currently uses compile-time constants rather than external configuration:

| Constant | Value | Role |
| --- | --- | --- |
| `STOP_TOOLS_AFTER_CONSECUTIVE` | 5 | Consecutive `410` or `403` responses required for suspension. |
| `PROBE_BACKOFF_INITIAL` | 60 seconds | Initial delay between suspension probes. |
| `PROBE_BACKOFF_MAX` | 10 minutes | Maximum probe delay. |
| `UNINSTALL_AFTER` | 2 hours | Minimum duration of the tenant-gone episode before uninstall. |
| `POST_RESTART_GRACE` | 1 hour | Minimum runtime after restart before uninstall is allowed. |
| `GONE_MARKER_FILE` | `tenant_gone_since` | Secured-directory marker filename. |
| `UNINSTALL_SPAWN_ATTEMPTS` | 3 | Maximum detached-uninstall launch attempts. |
| `UNINSTALL_SPAWN_RETRY_DELAY` | 30 seconds | Delay between launch attempts. |

## Integration Contract

A client integration should follow this lifecycle:

1. Construct `DeactivationService` with the client `DirectoryManager`.
2. Start the service once the `ToolRunManager` is available.
3. Feed the token endpoint status to `on_gateway_status` after each relevant authentication or token request.
4. When suspended, use `is_suspended` to gate normal outbound work and use `next_probe_delay` to schedule the next probe.
5. Treat a successful response as recovery; the service handles marker cleanup and tool restart.
6. Route any explicit backend decommission signal to `request_uninstall`.

The service does not itself define the token request, probe scheduler, or gateway protocol. Those responsibilities remain with the surrounding client services.

## Observability

Events are emitted through the `deactivation` tracing target. Important reasons include:

- `marker_loaded`: a persisted gone marker was found at startup.
- `backoff_started`: the first `410` began a gone episode.
- `calls_stopped`: the tenant-gone threshold was confirmed.
- `forbidden_paused`: the forbidden threshold was confirmed.
- `recovered`: a suspended client resumed operation.
- `grace_deferred`: the uninstall deadline was reached before post-restart grace elapsed.
- `self_destroy_triggered`: an uninstall command was queued.

Tool stop/restart failures and detached-uninstall launch failures are logged as errors. These logs are the primary diagnostic trail because the service intentionally keeps progressing rather than propagating supervisor failures through the status path.

## Platform Behavior

| Platform | Status counting | Suspension | Self-uninstall |
| --- | --- | --- | --- |
| macOS | Enabled | Enabled | Enabled |
| Windows | Enabled | Enabled | Enabled |
| Linux and other platforms | Disabled by `ENABLED` | Disabled | Unsupported |

When disabled, `on_gateway_status` returns without changing state, `is_suspended` remains false, and marker loading is skipped.

## Design Considerations

- **Separate counters** prevent a mixture of `410` and `403` responses from accidentally satisfying either threshold.
- **Success-only recovery** avoids resuming normal traffic on an ambiguous or transient response.
- **Persisted gone time** preserves the tenant-gone episode across process restarts.
- **Live re-confirmation** prevents a stale marker from causing immediate suspension or uninstall after startup.
- **Detached execution** allows the client to remove itself without requiring the detection task to remain alive throughout the uninstall.
- **Bounded backoff** limits probe traffic while ensuring the client periodically checks whether the tenant has recovered.

## Source And Ownership

The Deactivation Service is implemented in the OpenFrame OSS Library's OpenFrame client source tree and assembled into the client runtime used by this repository. Refer to the verified upstream source for implementation details and tests: [`deactivation_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deactivation_service.rs).
