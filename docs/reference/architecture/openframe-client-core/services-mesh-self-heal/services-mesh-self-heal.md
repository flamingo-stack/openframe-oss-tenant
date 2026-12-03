# Services Mesh Self Heal

## Overview

The Services Mesh Self Heal module is a background recovery service in the OpenFrame client. It watches the MeshCentral agent log, recognizes failed or missing authenticated sessions, refreshes the agent's `.msh` configuration from the OpenFrame server, and restarts the MeshCentral agent through the shared tool-management path.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is assembled into the `openframe-client-core` runtime. The source file is [mesh_self_heal_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/mesh_self_heal_service.rs).

The module is deliberately conservative. It requires positive evidence of a healthy server session, ignores stale log history when starting its live watch, pauses while the tool is being updated or the client is deactivated, and applies cooldown and escalation limits to prevent restart loops during a server outage or after a log-format change.

## Responsibilities

The Services Mesh Self Heal module:

- Starts a supervised asynchronous watcher for the MeshCentral agent log.
- Detects failed connection markers, prolonged silence, and missing authenticated-session markers.
- Detects an installed MeshCentral agent whose `.msh` file is missing, unreadable, or lacks `ServerID`.
- Fetches a replacement `.msh` document from the authenticated `/tools/agent/meshcentral-server/generate-msh` endpoint.
- Rewrites the `.msh` file only when its `MeshID` or `ServerID` changes.
- Restarts the agent through `ToolRestartService`, falling back to `ToolKillService` when no installed-tool registry entry exists.
- Captures watcher panics and unexpected exits in tracing output, then respawns the watcher after a delay.

It does not implement MeshCentral authentication, tool installation, token storage, or process supervision itself. Those concerns are delegated to the injected configuration, tool, and lifecycle services.

## Architecture Overview

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Heal["MeshSelfHealService"]
    Heal --> Log["MeshCentral Agent Log"]
    Heal --> Health["Health Detection"]
    Health --> HealDecision["Heal Decision"]
    HealDecision --> Config["InitialConfigurationService"]
    HealDecision --> Token["AgentConfigurationService"]
    HealDecision --> Server["OpenFrame Server /generate-msh"]
    HealDecision --> Restart["ToolRestartService"]
    Restart --> Kill["ToolKillService Fallback"]
    Heal --> Registry["InstalledToolsService"]
    Heal --> Busy["ToolOps"]
    Heal --> Deactivation["DeactivationService"]
    Server --> Msh["MeshCentral .msh"]
    Msh --> Restart
```

`MeshSelfHealService` coordinates the workflow, but each injected dependency owns a distinct concern:

| Dependency | Role in self-healing |
| --- | --- |
| `DirectoryManager` | Resolves the application-support directory, MeshCentral tool directory, and executable path. |
| `InstalledToolsService` | Confirms that `meshcentral-agent` is installed and locates its installation metadata. |
| `ToolKillService` | Provides the process-kill fallback when guarded restart cannot find a registry entry. |
| `ToolRestartService` | Performs the normal guarded restart and reports `Restarted`, `Busy`, or `NotInstalled`. |
| `InitialConfigurationService` | Supplies the configured server host used to construct the `.msh` endpoint. |
| `AgentConfigurationService` | Supplies the access token used for the authenticated `.msh` request. |
| `ToolOps` | Prevents self-healing from interfering with an update or another operation on the MeshCentral tool. |
| `DeactivationService` | Indicates that the client is suspended and the agent should not be contacted or restarted. |
| `reqwest::Client` | Performs the bounded HTTP request for the replacement `.msh` document. |

## Lifecycle

### Construction

`MeshSelfHealService::new` receives all runtime dependencies and stores them in a cloneable service value. The constructor does not perform I/O, inspect the filesystem, or contact the server. This keeps dependency assembly separate from watcher startup.

### Startup

`MeshSelfHealService::run` clones the service and spawns a Tokio task. The spawned task repeatedly invokes the private watcher. The public method returns `Ok(())` after scheduling the task rather than waiting for the watcher to finish.

The supervisor treats both normal watcher termination and panic termination as recoverable. It logs the event, waits `WATCHER_RESPAWN_DELAY` (60 seconds), and starts a new watcher. Panic payloads are rendered as strings when possible, with a safe fallback for non-string payloads.

### Watcher Initialization

The watcher monitors:

```text
<application-support>/meshcentral-agent/meshcentral-agent.log
```

It initializes its byte offset at the current end of the file. Consequently, old failure lines do not immediately trigger a heal. It separately scans the final `TAIL_BYTES` (64 KiB) to seed the status of the last recognized health or failure marker. The log modification time seeds the activity timer, with the credited age capped so a restarted client still observes a live monotonic grace period before acting.

## Health Detection

The watcher polls every 30 seconds and reads only complete newly appended lines. If the log has been truncated or rotated, the read offset is reset to zero. An incomplete final line remains unread until a later poll, preventing partial writes from being interpreted as events.

### Positive Health Markers

A session is considered healthy when a newly read line contains at least one of these markers:

- `Server fully authenticated`
- `Received CoreOk from server`
- `Server verified meshcore`

The markers cover multiple MeshCentral agent generations. A healthy marker clears the stuck timer, clears the action timer, records the most recent positive health time, and resets the failed-heal counter.

The watcher does not infer health merely from active log output or from the absence of failure text. This prevents a busy agent that never establishes a server session from remaining undetected.

### Failure Marker

The failure marker is `Connection FAILED`. A matching line arms the stuck timer. The agent is not restarted immediately; the failure must remain unresolved for `STUCK_DURATION`, which is 10 minutes.

### Health Conditions

A heal can be requested for any of the following conditions:

| Condition | Threshold or rule | Purpose |
| --- | --- | --- |
| Missing `ServerID` | Installed agent has no usable `.msh`, or its `.msh` lacks `ServerID` | Repairs an authentication configuration that cannot identify the server. |
| Stuck connection | No successful connection after a failure marker for 10 minutes | Handles a connection failure that remains unresolved. |
| Silent log | No log activity for 90 minutes | Handles an agent that is wedged or dead. |
| Disconnected session | No positive health marker for 3 hours | Handles an active log that never proves a live server session. |

The missing-`ServerID` condition takes precedence over the time-based conditions. A transient error while scanning for the `.msh` file is treated passively instead of causing a potentially unnecessary restart.

## Runtime State Machine

```mermaid
stateDiagram-v2
    [*] --> Watching
    Watching --> Suspended: Deactivation is suspended
    Suspended --> Watching: Reactivation resets timers
    Watching --> Updating: MeshCentral tool is busy
    Updating --> Watching: Update operation ends
    Watching --> Cooldown: Heal action completed
    Cooldown --> Watching: Cooldown expires
    Watching --> Healing: Missing ServerID, stuck, silent, or disconnected
    Healing --> Cooldown: Refresh and restart attempted
    Watching --> Respawning: Watcher exits or panics
    Respawning --> Watching: Respawn delay expires
```

Suspension and host sleep are treated specially. When the client is suspended, the watcher remains alive but skips health evaluation. On reactivation, timers are reset so elapsed suspension time does not immediately cause a restart. If a polling sleep overruns by more than five polling intervals, the watcher applies the same timer reset because the host may have been suspended.

## Heal Workflow

Every unhealthy branch converges on one `heal` path:

```mermaid
flowchart TD
    Detect["Unhealthy condition detected"] --> Arm["Arm action cooldown"]
    Arm --> Refresh["Refresh .msh"]
    Refresh --> RefreshResult{{"Refresh succeeded?"}}
    RefreshResult -->|"Yes or already current"| Restart["Restart MeshCentral agent"]
    RefreshResult -->|"No, log error"| Restart
    Restart --> Guarded["ToolRestartService.restart_guarded"]
    Guarded --> Outcome{{"Restart outcome"}}
    Outcome -->|"Restarted"| Record["Record attempt and back off"]
    Outcome -->|"Busy"| Record
    Outcome -->|"NotInstalled"| Fallback["Stop process with ToolKillService"]
    Outcome -->|"Error"| Record
    Fallback --> Record
    Record --> Watch["Continue watching for a new healthy marker"]
```

The action cooldown is armed before any refresh or restart work begins. This ensures that a busy result, a network error, a missing installation, or a no-op refresh cannot cause the 30-second polling loop to spin.

### Refreshing the `.msh` File

The refresh sequence is:

1. Resolve an existing `.msh` file. If none exists, derive the path from the installed executable path and use its `.msh` extension.
2. Read the configured server host from `InitialConfigurationService`.
3. Build the HTTPS `/tools/agent/meshcentral-server/generate-msh` URL with the host query parameter.
4. Obtain an access token from `AgentConfigurationService`.
5. Send a request with a 30-second timeout and a Bearer authorization header.
6. Reject non-success HTTP responses.
7. Parse `MeshID` and `ServerID` fields from the response.
8. Reject a response containing neither field.
9. Compare the response with the current file.
10. Write a changed response to a temporary `.msh.tmp` file and rename it into place.

The comparison preserves the existing file when both recognized identity fields are unchanged. The response may contain additional fields, but the refresh decision is based on `MeshID` and `ServerID`. The temporary-file write followed by rename avoids leaving a partially written `.msh` as the active configuration.

### Restarting the Agent

The normal path calls `ToolRestartService::restart_guarded` with the fixed tool identifier `meshcentral-agent`:

- `Restarted` is logged as a successful restart attempt.
- `Busy` is logged and does not force an overlapping operation.
- `NotInstalled` falls back to `ToolKillService::stop_tool`, allowing the operating-system supervisor to relaunch the process.
- Other errors are logged without crashing the watcher.

A restart is considered only an attempt to recover. The watcher deliberately retains the previous positive-health timestamp, so the agent must emit a new healthy marker before the session is considered restored.

## Backoff And Escalation

The base action cooldown is one hour. Consecutive failed heals increase the cooldown exponentially, capped at three shifts:

| Consecutive failed heals | Cooldown |
| ---: | ---: |
| 0 or 1 | 1 hour or 2 hours, according to the current counter |
| 2 | 4 hours |
| 3 or more | 8 hours maximum |

The implementation increments the failed-heal counter after each triggered heal and resets it when a healthy marker is observed. After five heals without a healthy marker, the missing-marker condition is disabled as a trigger by itself. This limits fleet-wide restart loops when the agent requires reinstalling or the upstream log wording changes.

The missing-configuration condition can still provide a direct signal when the installed agent lacks a valid `ServerID`; the five-heal guard specifically prevents continued healing based only on the absence of a positive log marker.

## Configuration And Timing Constants

The behavior is controlled by private constants in the implementation:

| Constant | Value | Meaning |
| --- | ---: | --- |
| `MESH_TOOL_ID` | `meshcentral-agent` | Installed-tool and process identifier. |
| `POLL_INTERVAL` | 30 seconds | Log polling interval. |
| `STUCK_DURATION` | 10 minutes | Time a failure may remain unresolved before healing. |
| `SILENCE_DURATION` | 90 minutes | Maximum tolerated total log silence. |
| `DISCONNECTED_DURATION` | 3 hours | Maximum time without a positive health marker. |
| `ACTION_COOLDOWN` | 1 hour | Base delay between heal attempts. |
| `MAX_COOLDOWN_BACKOFF_SHIFT` | 3 | Maximum exponential backoff shift. |
| `MAX_DISCONNECT_HEALS` | 5 | Missing-marker heal attempts before escalation stops. |
| `HTTP_TIMEOUT` | 30 seconds | Maximum `.msh` request duration. |
| `TAIL_BYTES` | 64 KiB | Log suffix inspected at startup. |
| `WATCHER_RESPAWN_DELAY` | 60 seconds | Delay after watcher exit or panic. |

## Failure Handling And Observability

The module uses tracing at different levels to distinguish expected transient states from actionable failures:

- `info` records watcher startup, `.msh` rewrites, current-file no-ops, and restart outcomes.
- `warn` records unhealthy-agent decisions, missing or unreadable `.msh` files, busy operations, fallback kills, and repeated unsuccessful heals.
- `error` records watcher exits, panics, refresh failures, restart failures, fallback-kill failures, and the five-heal escalation.
- `debug` records transient log-read failures, passive `.msh` scan errors, and unchanged refresh details.

The watcher is resilient to log read errors: it logs the error and continues polling. It is also resilient to service-level panics because the outer supervisor catches them and respawns the watcher.

## Operational Scenarios

### Server Session Lost

A failure line starts the stuck timer. If no healthy marker arrives for 10 minutes, the service refreshes the `.msh`, restarts the agent, and waits for a new authenticated-session marker. If the server remains unavailable, subsequent attempts back off rather than restarting every poll.

### `.msh` Missing Or Invalid

If the tool is registered as installed but no `.msh` exists, or the file cannot be read or has no `ServerID`, the service requests a replacement configuration. It derives a target path from the installed executable when necessary, writes the response atomically, and restarts the agent so it re-imports the file.

### Tool Update In Progress

When `ToolOps` reports that `meshcentral-agent` is busy, the watcher clears stale detection state and skips the evaluation. This prevents an update from being interpreted as a dead agent and avoids restarting a process that another lifecycle operation owns.

### Client Deactivated Or Host Suspended

While deactivated, the service does not contact the server or restart the tool. Reactivation resets timers. A long polling delay also resets timer state to avoid blaming the agent for a period when the host itself was asleep.

### Watcher Failure

An unexpected return or panic is logged by the supervisor. After 60 seconds, the watcher is recreated. The new watcher starts at the current log end, so stale history is not replayed as live failure input.

## Integration Boundaries

The Services Mesh Self Heal module is a library-provided client service rather than an independently deployed tenant service. The OpenFrame OSS Tenant consumes the OpenFrame client artifact and supplies the runtime environment, configuration, authentication material, tool registry, and process-management implementations.

The module's only server-side interaction is the authenticated `.msh` generation request. It does not expose an endpoint, publish a message, or persist a separate health ledger. Its durable operational inputs are the MeshCentral agent log, the installed-tool metadata, and the `.msh` file managed under the client application-support directory.

## Source And Ownership

- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- Source file: [mesh_self_heal_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/mesh_self_heal_service.rs)
- Consumed artifact: `openframe_agent_lib`
- Consumed artifact version in the tenant ecosystem: `v0.0.5`
- Primary type: `MeshSelfHealService`
- Public operations: `new`, `run`
