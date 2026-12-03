# Mesh Self Heal Service

The Mesh Self Heal Service is a background reliability component of the OpenFrame client. It watches the MeshCentral agent log, identifies authentication or liveness failures, refreshes the agent's MeshCentral configuration when necessary, and restarts the agent through the shared tool-management path.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs inside the OpenFrame client shipped by this repository. The source of truth is [`mesh_self_heal_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/mesh_self_heal_service.rs).

## Purpose And Scope

MeshCentral agents can remain installed and produce log activity while no longer holding an authenticated server session. They can also retain a stale, incomplete, or missing `.msh` file, which prevents authentication even though the executable itself is present.

The Mesh Self Heal Service addresses those conditions by:

- Monitoring the MeshCentral agent log incrementally rather than repeatedly rereading the whole file.
- Recognizing positive health markers for multiple MeshCentral agent versions.
- Detecting a missing or unusable `ServerID` in the current `.msh` configuration.
- Fetching a replacement `.msh` document from the configured server.
- Rewriting the file atomically through a temporary file and rename.
- Restarting the `meshcentral-agent` through the guarded tool restart service.
- Falling back to a process stop when the tool is not present in the installed-tool registry.
- Suppressing actions during deactivation, tool updates, host suspension, and cooldown periods.
- Recovering from watcher exits and panics by logging the failure and respawning the watcher.

The service does not install the MeshCentral agent, establish the initial client registration, or replace the general tool lifecycle system. It is a supervisory layer that uses those existing services to restore a healthy MeshCentral session.

## Module Location And Public Components

The module is implemented at `clients/openframe-client/src/services/mesh_self_heal_service.rs` in the OpenFrame OSS Library. Its public surface is intentionally small:

| Component | Role |
| --- | --- |
| `MeshSelfHealService` | Holds the dependencies and owns the self-healing behavior. |
| `new` | Builds a service from directory, tool, configuration, deactivation, and HTTP dependencies. |
| `run` | Spawns the resilient background watcher and returns immediately. |

The continuous monitoring loop and the repair operations are private methods. This keeps callers dependent on a lifecycle entry point instead of on individual detection or repair details.

## Architectural Context

The service runs beside the OpenFrame client services and operates on the locally installed MeshCentral agent. It combines local state, server configuration, authentication credentials, and tool lifecycle operations.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Service["Mesh Self Heal Service"]
    Service --> Log["MeshCentral Agent Log"]
    Service --> Config["Initial Configuration Service"]
    Service --> AgentConfig["Agent Configuration Service"]
    Service --> Installed["Installed Tools Service"]
    Service --> Ops["Tool Operations"]
    Service --> Restart["Tool Restart Service"]
    Service --> Kill["Tool Kill Service"]
    Service --> Deactivation["Deactivation Service"]
    Service --> Server["MeshCentral Server"]
    Restart --> MeshAgent["meshcentral-agent"]
    Kill --> MeshAgent
    MeshAgent --> Log
```

### Dependency Responsibilities

- **Directory Manager** resolves the application-support directory and the installed tool executable path.
- **Installed Tools Service** determines whether `meshcentral-agent` is registered and installed, and provides its installation metadata.
- **Tool Operations** identifies whether the agent is busy with another operation, especially an update.
- **Tool Restart Service** performs a guarded restart and reports whether the tool was restarted, busy, or not installed.
- **Tool Kill Service** provides the fallback stop operation when no registry entry exists.
- **Initial Configuration Service** supplies the configured server host.
- **Agent Configuration Service** supplies the access token used to request a fresh `.msh` document.
- **Deactivation Service** prevents repair attempts while the client is intentionally suspended.
- **HTTP client** calls the MeshCentral configuration-generation route with a bounded timeout.

## Startup And Watcher Lifecycle

`run` clones the service and starts a Tokio task. The task repeatedly invokes the private watcher inside `AssertUnwindSafe(...).catch_unwind()`.

A normal watcher return is treated as unexpected. A panic is converted into a tracing error, including a string panic payload when available. In either case, the task waits 60 seconds and starts a new watcher. This prevents a single file-system, parsing, or integration failure from permanently disabling self-healing.

```mermaid
flowchart TD
    Start["run()"] --> Spawn["Spawn Tokio Task"]
    Spawn --> Watch["Start Watcher"]
    Watch --> Outcome{{"Watcher Returned Or Panicked?"}}
    Outcome -->|"No"| Loop["Continue Polling"]
    Outcome -->|"Yes"| LogFailure["Log Exit Or Panic"]
    LogFailure --> Delay["Wait 60 Seconds"]
    Delay --> Watch
```

The watcher derives the log path from the application-support directory:

`<app support directory>/meshcentral-agent/meshcentral-agent.log`

At startup it begins reading at the current end of the file so stale historical failures cannot immediately trigger a repair. It also examines the final 64 KiB of the log to seed the last known marker state and uses the file modification time to seed activity tracking.

## Health Signals And Detection Rules

The service uses positive evidence of a live authenticated session. The absence of a failure line is not enough because a busy or wedged process can continue writing unrelated output.

### Healthy Markers

Any of the following log fragments marks the agent as healthy:

- `Server fully authenticated`
- `Received CoreOk from server`
- `Server verified meshcore`

These markers cover the fork wording and the upstream wording used by different MeshCentral agent versions. When a healthy marker is observed, the service clears the stuck timer, clears the action timestamp, records the marker time, and resets the consecutive failed-heal count.

### Failure Marker

The failure marker is the shared prefix `Connection FAILED`. A line containing this text arms the stuck timer. A later healthy marker clears it.

### Repair Conditions

The watcher evaluates these conditions after each 30-second polling interval:

| Condition | Threshold Or Rule | Effect |
| --- | --- | --- |
| Missing server identity | Installed agent has no discoverable `.msh`, an unreadable `.msh`, or no `ServerID` field | Repair immediately, subject to cooldown. |
| Stuck connection | No successful connection after a failure marker for 10 minutes | Refresh configuration and restart. |
| Silent agent | No log activity for 90 minutes | Refresh configuration and restart. |
| Disconnected session | No recent healthy marker for 3 hours while the watcher has had enough time to observe one | Refresh configuration and restart. |
| Agent update in progress | Tool operations report the agent as busy | Do not repair; reset stale observation timers. |
| Client suspension | Deactivation service reports suspended | Do not poll or repair. |

The missing-`ServerID` check only acts when the installed-tool registry says the agent is fully installed. A transient directory scan failure is treated conservatively and does not cause a restart.

## Detection Data Flow

```mermaid
sequenceDiagram
    participant Watcher
    participant Deactivation
    participant Log
    participant ToolOps
    participant InstalledTools
    participant Repair

    Watcher->>Deactivation: Check suspension state
    Deactivation-->>Watcher: Active or suspended
    Watcher->>Log: Read new complete lines
    Log-->>Watcher: Health, failure, or activity lines
    Watcher->>ToolOps: Check whether agent is busy
    ToolOps-->>Watcher: Busy or available
    Watcher->>InstalledTools: Inspect installed agent and .msh state
    InstalledTools-->>Watcher: Installed, missing, or invalid state
    Watcher->>Watcher: Evaluate timers and marker state
    Watcher->>Repair: Heal when a condition is actionable
```

The log reader maintains a byte offset. If the file shrinks, the offset is reset to zero to accommodate truncation or rotation. Only complete lines ending in a newline are consumed, so a partially written line remains available for the next poll.

## Repair Workflow

All unhealthy branches converge on one private `heal` method. The service logs the reason, attempts to refresh the `.msh`, and restarts the agent even if the refresh fails. This is important because a restart alone may recover a transient process failure, while a successful refresh gives the restarted agent current server identity data.

```mermaid
flowchart TD
    Detect["Unhealthy Condition"] --> Cooldown["Arm Action Cooldown"]
    Cooldown --> Refresh["Refresh .msh"]
    Refresh --> RefreshResult{{"Configuration Changed?"}}
    RefreshResult -->|"Yes"| Write["Write Temporary File And Rename"]
    RefreshResult -->|"No"| Restart["Restart Agent"]
    RefreshResult -->|"Error"| Restart
    Write --> Restart
    Restart --> RestartResult{{"Restart Result"}}
    RestartResult -->|"Restarted"| Observe["Wait For Healthy Marker"]
    RestartResult -->|"Busy"| Observe
    RestartResult -->|"Not Installed"| Kill["Stop Process For Supervisor Relaunch"]
    RestartResult -->|"Error"| Observe
    Kill --> Observe
    Observe --> Backoff["Apply Failure Backoff If Needed"]
```

### Refreshing The `.msh` File

The refresh operation follows these steps:

1. Resolve an existing `.msh` file. If none exists, derive the expected path from the installed executable and use the same base name with an `.msh` extension.
2. Read the server host from the initial configuration.
3. Read the agent access token from the agent configuration service.
4. Issue an authenticated `GET` request to:

   `https://<configured host>/tools/agent/meshcentral-server/generate-msh?host=<configured host>`

5. Enforce a 30-second request timeout.
6. Reject non-success HTTP responses.
7. Parse `MeshID` and `ServerID` fields from the response. A response containing neither field is rejected.
8. Compare the new identity values with the current file. If neither value changed, leave the file untouched.
9. Write changed content to a sibling temporary path with an `.msh.tmp` suffix.
10. Rename the temporary file over the target path.

The comparison is field-aware: a response may provide one identity field without the other, and only supplied fields participate in the change decision. The service logs whether the mesh identity changed and whether the server identity was previously present and is present in the replacement.

The refresh operation does not expose the access token in logs. The token is sent in the `Authorization: Bearer` header.

### Restarting The Agent

The primary restart path is `ToolRestartService::restart_guarded("meshcentral-agent")`. Its outcomes are handled as follows:

- **Restarted:** report a successful restart.
- **Busy:** skip the restart because another operation owns the tool.
- **Not installed:** call `ToolKillService::stop_tool` so the operating-system supervisor can relaunch the process if appropriate.
- **Error:** log the failure and allow the watcher to continue under its cooldown rules.

## Timing, Cooldown, And Escalation

The service is deliberately conservative because a server outage or a changed log format could otherwise cause a fleet-wide restart loop.

- Poll interval: 30 seconds.
- Base action cooldown: 1 hour.
- Cooldown doubles for consecutive unsuccessful heals, up to a shift of three, resulting in a maximum 8-hour interval.
- The cooldown is armed before the repair starts, including when the operation is busy, fails, or is a no-op.
- A healthy marker resets the failed-heal count and clears the action timestamp.
- After five heals without a healthy marker, the missing-marker disconnect condition is disabled. Other conditions, such as a missing `ServerID`, can still produce a repair decision.

The service intentionally does not reset `last_healthy` after a repair. A restart must earn its success by producing a new healthy marker. This prevents a repeatedly failing agent from being considered recovered merely because it was restarted.

## Suspension And Update Safety

The service avoids acting on timers that aged while the host or client was unavailable for intentional reasons.

When deactivated, the watcher records that it was suspended and skips work. On reactivation it clears the stuck timer, restarts activity timing, and begins a new observation window.

The watcher also measures how long its polling sleep actually took. If the sleep exceeded five polling intervals, it treats the host as having been suspended and resets the relevant timers. This is particularly important on platforms where monotonic elapsed time includes host suspension.

When `ToolOps` reports that `meshcentral-agent` is busy, the service assumes an update or another managed operation is replacing the agent. It clears stale health observations and waits rather than restarting the tool during the operation.

## State Model

The watcher keeps state in memory for the lifetime of one watcher instance. It does not persist its timers or offsets as a separate self-heal state file.

| State | Meaning |
| --- | --- |
| `offset` | Byte position through which complete log lines have been consumed. |
| `last_marker_healthy` | Whether the most recent recognized marker in the seeded or newly read history was healthy. |
| `stuck_since` | Start time of an unresolved `Connection FAILED` condition. |
| `last_action` | Time at which the latest heal attempt was armed. |
| `last_activity` | Most recent observed log activity, seeded from file modification time when possible. |
| `last_healthy` | Time of the most recent positive healthy marker. |
| `watching_since` | Start of the current uninterrupted observation window. |
| `failed_heals` | Number of consecutive heal attempts without a healthy marker. |
| `was_suspended` | Whether the previous polling pass was skipped due to deactivation. |

A watcher restart reinitializes these values. The startup tail scan and file metadata seed enough context to avoid both immediate action on stale history and an unnecessarily long grace period for a log that has been silent for a substantial time.

## Failure Handling And Observability

The service uses structured tracing at different severities:

- **Debug:** transient log-read or directory-scan failures, unchanged configuration, and other non-actionable details.
- **Info:** watcher startup, successful configuration refresh, agent restart, and fallback decisions.
- **Warn:** detected unhealthy state, failed configuration refresh, missing `.msh` data, busy operations, and escalating backoff.
- **Error:** watcher exit or panic, failed restart, failed fallback kill, and exhaustion of the five-heal disconnect threshold.

The watcher is intentionally fail-open for uncertain observations in some cases. For example, a transient `.msh` directory scan error does not cause a restart. Conversely, a confirmed missing or unreadable configuration file is actionable when the agent is known to be installed.

## Security Considerations

The refresh request depends on the configured server URL and the agent access token. The request is made over HTTPS and authenticates with a bearer token. The service should therefore be initialized only after the client configuration and token services are ready.

The response body is written as configuration data only after the response has a successful status and contains at least one recognized identity field. The temporary-file-then-rename sequence avoids leaving a partially written `.msh` file at the path consumed by the agent.

The service logs paths, statuses, identity-presence transitions, and operational outcomes, but it does not log the bearer token or the full response body.

## Operational Scenarios

### Stale Or Missing `.msh`

If the installed MeshCentral agent has no `.msh`, cannot read it, or lacks `ServerID`, the service resolves the expected path, requests a new configuration, writes it when changed, and restarts the agent.

### Authentication Failure

A `Connection FAILED` line starts the stuck timer. If no healthy marker arrives within 10 minutes, the service refreshes the `.msh` and restarts the agent.

### Active But Disconnected Agent

If the log remains active but no positive healthy marker appears for three hours, the service treats the agent as lacking a server session and attempts repair. This branch is disabled after five unsuccessful heals to avoid repeated restarts when a marker has been renamed or the agent requires reinstallation.

### Silent Or Dead Agent

If no log activity is observed for 90 minutes, the service attempts the same repair path. The activity timer is seeded from the log modification time, so restarting the OpenFrame client does not automatically grant a completely silent agent a fresh 90-minute window.

### Server Outage

The `.msh` request can fail or time out after 30 seconds. The service still attempts the restart, then applies exponential cooldown to later failed repairs. This limits load during an outage while retaining eventual retry behavior.

### Agent Update

When the shared tool-operation state says the MeshCentral agent is busy, the service resets stale timers and does not interfere with the update. It resumes normal observation after the operation is no longer busy.

## Design Invariants

The implementation preserves several important invariants:

1. **Positive health is required.** A lack of failure text does not prove an authenticated session.
2. **Every repair path is rate-limited.** The action timestamp is set before repair work begins.
3. **A restart must prove recovery.** The healthy-marker timestamp is not refreshed by the restart itself.
4. **Updates are not interrupted.** Busy tool state suppresses self-healing.
5. **Suspension is not mistaken for failure.** Timers are reset after deactivation or host suspension.
6. **Configuration writes are replace-based.** A temporary file is renamed into place only after the response has been validated.
7. **Watcher failure is recoverable.** Exits and panics are logged and followed by a delayed respawn.
8. **Repeated marker failures stop escalating indefinitely.** Five unsuccessful disconnect heals disable that one detection branch.

## Integration Boundary

The Mesh Self Heal Service is a client-side service from the OpenFrame OSS Library, consumed by the OpenFrame client runtime in this repository. Its integration boundary is the `run` lifecycle method and the constructor dependency set. The service communicates with the rest of the client through the existing directory, configuration, installed-tool, deactivation, operation-lock, restart, and process-control abstractions rather than manipulating unrelated client state directly.

For source-level implementation details, consult [`mesh_self_heal_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/mesh_self_heal_service.rs).
