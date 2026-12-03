# Deactivation Service

The Deactivation Service is the OpenFrame client safety controller for a tenant that is no longer available or no longer authorizes the client. It observes token-endpoint responses, detects repeated `410 Gone` and `403 Forbidden` responses, pauses managed tools and outbound activity when necessary, and can launch a detached client self-uninstall after a confirmed tenant-deletion interval.

The implementation is provided by the OpenFrame OSS Library and runs in this repository as part of the OpenFrame client. The source file is [deactivation_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/deactivation_service.rs).

## Purpose And Responsibilities

The Deactivation Service has four primary responsibilities:

- Observe gateway token-endpoint statuses through `on_gateway_status`.
- Distinguish temporary responses from repeated tenant-gone or forbidden conditions.
- Stop and restart managed tools through `ToolRunManager` without blocking the response-detection path.
- Launch an idempotent, detached self-uninstall when a confirmed `410 Gone` condition reaches its deadline.

The service is enabled only on macOS and Windows. On other platforms, status handling is a no-op and `is_suspended` remains false. This prevents the client from attempting an unsupported self-uninstall workflow on Linux.

## Module Position

The Deactivation Service is a stateful service within the OpenFrame client service layer. It does not make gateway requests itself. Instead, the client supplies response statuses, while the service coordinates local lifecycle actions.

```mermaid
flowchart LR
    Gateway["Token Endpoint"] -->|"HTTP status"| Service["Deactivation Service"]
    Service -->|"is_suspended"| Client["OpenFrame Client"]
    Service -->|"StopTools or RestartTools"| Manager["Tool Run Manager"]
    Service -->|"Uninstall"| Launcher["Detached Uninstall Launcher"]
    Launcher --> Installer["Client Service and Installation"]
```

The implementation belongs to the upstream `openframe_agent_lib` artifact. The tenant repository supplies the runtime environment, configuration, and client application that assemble and run this library code.

## Core Components

| Component | Role |
| --- | --- |
| `DeactivationService` | Owns lifecycle state, synchronization, command delivery, and the secured-directory marker location. |
| `new` | Creates the service, command channel, initial state, and persisted marker state. |
| `is_suspended` | Provides a fast, atomic read indicating whether outbound activity should be gated. |
| `on_gateway_status` | Accepts a token-endpoint status and routes it to the appropriate state transition. |
| `next_probe_delay` | Returns the current suspension probe delay and advances exponential backoff. |
| `start` | Starts the asynchronous supervisor that executes stop, restart, and uninstall commands. |
| `request_uninstall` | Idempotently queues the terminal detached self-uninstall command. |

## State Model

The service maintains a healthy or suspended phase and several counters that are protected by an asynchronous mutex. The atomic `suspended` flag mirrors the externally relevant phase so callers can check it without taking the state lock.

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Healthy: 2xx response
    Healthy --> Suspended: Five 410 responses
    Healthy --> Suspended: Five 403 responses
    Suspended --> Suspended: 410 or 403 response
    Suspended --> Healthy: 2xx response
    Suspended --> Uninstalling: Five 410 responses after deadline
    Uninstalling --> [*]
```

A `410 Gone` sequence and a `403 Forbidden` sequence have separate counters. A successful response resets both counters and clears the suspended state. Other statuses are ignored by `on_gateway_status` and therefore do not advance or reset either sequence.

## Status Processing

### Successful Responses

A successful status is treated as gateway recovery:

1. The `410` and `403` counters are reset.
2. The persisted tenant-gone marker is removed, if present.
3. The probe backoff returns to 60 seconds.
4. If the service was suspended, the atomic suspension flag is cleared.
5. A `RestartTools` command is sent to the supervisor.

A successful response received before suspension still clears a previously persisted `410` marker. This handles recovery during the confirmation window.

### Forbidden Responses

Each `403 Forbidden` increments `consecutive_forbidden`. Five consecutive `403` responses suspend the client and queue `StopTools`.

The forbidden path is a pause-only path. It does not establish `gone_since` and does not independently trigger self-uninstall. A later successful response restores normal operation.

### Gone Responses

Each `410 Gone` increments `consecutive_gone`. The first `410` in an episode records the current UTC timestamp in the secured directory using the `tenant_gone_since` marker file. Five consecutive `410` responses suspend the client and queue `StopTools`.

The persisted timestamp allows the tenant-gone interval to survive a client restart. On startup, the marker is loaded when the platform feature is enabled. A malformed marker is ignored and logged, which effectively starts a new timing window once fresh `410` responses are observed.

## Confirmation And Suspension Flow

The service requires five consecutive responses before stopping tools. The confirmation threshold applies independently to `410` and `403` responses, so intermittent statuses do not accidentally combine into a single threshold.

```mermaid
flowchart TD
    Status["Gateway Status"] --> Enabled{{"Supported Platform?"}}
    Enabled -->|"No"| Ignore["Ignore Status"]
    Enabled -->|"Yes"| Classify{{"Status Class"}}
    Classify -->|"2xx"| Recover["Reset Counters and Recover"]
    Classify -->|"403"| Forbidden["Increment Forbidden Counter"]
    Classify -->|"410"| Gone["Persist or Reuse Gone Timestamp"]
    Classify -->|"Other"| Transient["No State Change"]
    Forbidden --> ForbiddenThreshold{{"Five Consecutive 403s?"}}
    Gone --> GoneThreshold{{"Five Consecutive 410s?"}}
    ForbiddenThreshold -->|"No"| Wait["Continue Monitoring"]
    ForbiddenThreshold -->|"Yes"| Suspend["Suspend and Stop Tools"]
    GoneThreshold -->|"No"| Wait
    GoneThreshold -->|"Yes"| Suspend
    Recover --> Resume["Resume Calls and Restart Tools"]
```

## Probe Backoff

While suspended, the client can use `next_probe_delay` to schedule the next gateway probe. The method returns the current delay and then doubles the stored delay, capped at ten minutes:

| Probe | Returned Delay | Next Stored Delay |
| --- | --- | --- |
| First | 60 seconds | 120 seconds |
| Second | 120 seconds | 240 seconds |
| Third | 240 seconds | 480 seconds |
| Later | Doubled value | No more than 10 minutes |

Any successful response resets the sequence to the initial 60-second delay. Entering suspension also resets the delay, ensuring every new suspension episode begins with a prompt confirmation probe.

## Asynchronous Command Supervisor

Detection and action execution are intentionally separated. `on_gateway_status` updates state and queues a command; `start` owns the receiver and runs a Tokio task that executes the command.

```mermaid
sequenceDiagram
    participant Gateway as Token Endpoint
    participant Service as Deactivation Service
    participant Supervisor as Deactivation Supervisor
    participant Tools as Tool Run Manager
    participant Uninstall as Detached Uninstall

    Gateway->>Service: Provide HTTP status
    Service->>Service: Update counters and phase
    Service->>Supervisor: Queue StopTools
    Supervisor->>Tools: stop_all()
    Tools-->>Supervisor: Completion or error
    Supervisor-->>Service: Log action outcome
    Gateway->>Service: Provide successful status
    Service->>Supervisor: Queue RestartTools
    Supervisor->>Tools: restart_all()
    Service->>Supervisor: Queue Uninstall when due
    Supervisor->>Uninstall: Spawn detached uninstall
```

`start` is safe to call more than once. The command receiver is stored in an option protected by a standard mutex; only the first successful call takes the receiver and starts the supervisor. If the receiver has already been taken, subsequent calls return without creating another supervisor.

The supervisor logs failures from `stop_all` and `restart_all`, but continues receiving later commands. Uninstall launch failures are retried separately because self-uninstallation is terminal and may fail transiently while the current installation is being replaced or released.

## Self-Uninstall Policy

Self-uninstall is available only for a confirmed, sustained `410 Gone` condition. The decision is made only when processing a fresh `410`, after the service has confirmed at least five consecutive `410` responses.

The uninstall decision requires both conditions below:

- At least two hours have elapsed since the first `410` in the current episode, based on the persisted UTC marker.
- At least one hour has elapsed since the current process started, providing a post-restart grace period.

The two clocks serve different purposes. The wall-clock marker preserves the tenant-gone deadline across restarts, while the monotonic process-start grace prevents a reboot near the deadline from allowing one newly observed `410` to immediately remove the client.

```mermaid
flowchart TD
    Gone["Fresh 410"] --> Count{{"At Least Five Consecutive?"}}
    Count -->|"No"| Continue["Continue Suspended Monitoring"]
    Count -->|"Yes"| Duration{{"Two Hours Since First 410?"}}
    Duration -->|"No"| Continue
    Duration -->|"Yes"| Grace{{"One Hour Since Process Start?"}}
    Grace -->|"No"| Defer["Defer Until a Later Fresh 410"]
    Grace -->|"Yes"| Request["Request Uninstall"]
    Request --> Guard{{"Already Triggered?"}}
    Guard -->|"Yes"| End["No Additional Action"]
    Guard -->|"No"| Queue["Queue Uninstall Command"]
    Queue --> Spawn["Retry Detached Spawn up to Three Times"]
```

`request_uninstall` is idempotent. It sets `uninstall_triggered` while holding the state lock, logs the terminal event, and sends one `Uninstall` command. Repeated requests after that point return without queuing additional uninstall commands.

The detached launcher obtains the installation location from the client service layer and calls the platform uninstall facility. It makes up to three launch attempts, waiting 30 seconds between attempts. If all attempts fail, the service logs the failure; it does not clear the terminal trigger or attempt to resume normal operation.

## Persistence And Recovery

The marker file is stored in the directory returned by `DirectoryManager::secured_dir()`:

```text
secured directory/tenant_gone_since
```

The marker contains an RFC 3339 timestamp. The persistence helpers have the following behavior:

- `load_marker` reads and parses the timestamp during construction on supported platforms.
- `save_marker` writes the first `410` timestamp and logs write failures.
- `remove_marker` deletes the marker after a successful response and logs deletion failures.
- A missing or invalid marker does not prevent the service from starting.

The marker is episode-specific. A successful gateway response ends the episode, resets counters, and removes the marker. A subsequent `410` begins a new episode with a new timestamp.

## Integration Requirements

The host client should integrate the service in this order:

1. Construct a `DirectoryManager`.
2. Construct the `DeactivationService` with `new`.
3. Construct the `ToolRunManager`.
4. Call `start` once, after the tool run manager exists.
5. Feed token-endpoint statuses to `on_gateway_status`.
6. Consult `is_suspended` before issuing outbound work that should be gated.
7. While suspended, use `next_probe_delay` to schedule confirmation probes.

The service itself does not own the gateway client, token refresh loop, or tool execution implementation. Those surrounding services are responsible for supplying statuses, honoring the suspension flag, and providing the tool manager used by the supervisor.

## Concurrency And Safety

- Mutable state is serialized with Tokio's asynchronous mutex.
- The suspension flag uses acquire/release atomic ordering for low-cost cross-task reads.
- Commands use an unbounded Tokio channel so status handling does not wait for tool shutdown or uninstall execution.
- The uninstall trigger is guarded under the same state lock as the counters, preventing duplicate terminal actions.
- The detector drops the state lock before calling `request_uninstall`, avoiding lock re-entry and keeping command dispatch outside the critical section.
- Tool stop, tool restart, and uninstall work execute away from the status-detection path.

## Observability

Events use the `deactivation` tracing target. Important reasons include:

| Reason | Meaning |
| --- | --- |
| `marker_loaded` | A persisted tenant-gone timestamp was found at startup. |
| `backoff_started` | The first `410` of a new episode was recorded. |
| `calls_stopped` | The tenant-gone threshold was confirmed and outbound activity was gated. |
| `forbidden_paused` | Five consecutive `403` responses caused suspension. |
| `recovered` | A successful response restored healthy operation. |
| `grace_deferred` | The uninstall deadline was reached, but the post-restart grace was still active. |
| `self_destroy_triggered` | The service queued the terminal uninstall command. |

Operational logs should be interpreted together with the persisted marker and the client process start time. A suspended client is not necessarily uninstalling: a `403` suspension never establishes the tenant-gone deadline, and a `410` suspension still requires both timing conditions.

## Failure And Recovery Scenarios

### Temporary Gateway Failure

Statuses other than `410`, `403`, and successful statuses do not change deactivation state. The surrounding client can continue its normal retry behavior.

### Intermittent Tenant-Gone Responses

A successful response resets the `410` counter and clears the marker. The client must therefore observe five consecutive `410` responses before suspension, preventing isolated responses from stopping tools.

### Gateway Recovery While Suspended

A successful response clears suspension, resets probe backoff, removes the marker, and queues a tool restart. If restarting tools fails, the supervisor logs the error while remaining available for future commands.

### Restart During a Gone Episode

The persisted marker preserves the elapsed tenant-gone time, but the one-hour process-start grace still applies. This prevents an immediate uninstall after a restart close to the two-hour wall-clock deadline.

### Uninstall Spawn Failure

The detached uninstall is attempted up to three times with 30-second delays. If every attempt fails, the terminal state remains triggered and the failure is logged for diagnosis. The service does not create a second uninstall command.

## Source And Ownership

The Deactivation Service is a runtime component of the OpenFrame client supplied by the OpenFrame OSS Library at version `7.0.11` in this repository's dependency graph. Its implementation and tests are maintained in the upstream library source file identified above; this document describes how that library component behaves when assembled into the OpenFrame client.
