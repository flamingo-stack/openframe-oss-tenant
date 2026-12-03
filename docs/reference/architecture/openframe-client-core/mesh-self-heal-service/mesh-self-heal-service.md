# Mesh Self Heal Service

The Mesh Self Heal Service is a background recovery service for the MeshCentral agent managed by OpenFrame Client. It watches the MeshCentral agent log, establishes positive health from authenticated-session markers, detects stale or disconnected agents, refreshes the agent's `.msh` configuration when necessary, and restarts the agent through the shared guarded tool lifecycle.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs inside this repository's OpenFrame Client application. The source implementation is [mesh_self_heal_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/mesh_self_heal_service.rs).

## Purpose And Scope

The service addresses failures in which the MeshCentral agent is installed but cannot maintain an authenticated server session. Its recovery strategy is deliberately conservative:

- It observes the agent's log rather than treating process existence as proof of health.
- It recognizes several compatible healthy-marker strings used by different MeshCentral agent generations.
- It detects explicit connection failures, prolonged silence, and active logs without a recent authenticated-session marker.
- It checks whether the current `.msh` file is missing, unreadable, or missing `ServerID`.
- It obtains a fresh `.msh` payload from the configured server and atomically replaces the existing file when identity fields changed.
- It restarts the agent through `ToolRestartService`, falling back to a process kill when the tool is not in the installed-tool registry.
- It pauses during deactivation and tool updates, and applies cooldown and escalation limits to avoid restart loops.

The service does not install MeshCentral, register a device, or independently supervise every tool. Those responsibilities remain with the surrounding installation, registration, tool-operation, and service-management components.

## Module Placement And Runtime Ownership

The module is defined in the OpenFrame OSS Library under the Rust OpenFrame Client services namespace:

- Type: `MeshSelfHealService`
- Constructor: `new`
- Public lifecycle entry point: `run`
- Internal watcher: `watch`
- MeshCentral tool identifier: `meshcentral-agent`
- Library source: `clients/openframe-client/src/services/mesh_self_heal_service.rs`

In OpenFrame OSS Tenant, this code is consumed by the OpenFrame Client runtime through the `openframe_agent_lib` Cargo dependency. The tenant publishes the `openframe_client` Cargo artifact at version `0.1.0`, while the upstream library dependency is recorded at version `v0.0.5`.

## Architecture Overview

`MeshSelfHealService` coordinates configuration, filesystem, tool lifecycle, and deactivation collaborators. It owns no long-lived process handle for MeshCentral; instead, it uses the shared tool services to perform a guarded restart and lets the operating-system supervisor or client runtime bring the process back.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] -->|"run()"| HealService["Mesh Self Heal Service"]
    HealService -->|"poll and parse"| AgentLog["MeshCentral Agent Log"]
    HealService -->|"read installation and .msh"| ToolRegistry["Installed Tools Service"]
    HealService -->|"check update lock"| ToolOps["Tool Operations"]
    HealService -->|"check suspension"| Deactivation["Deactivation Service"]
    HealService -->|"refresh configuration"| ConfigServices["Initial and Agent Configuration"]
    HealService -->|"restart guarded"| RestartService["Tool Restart Service"]
    RestartService -->|"fallback kill"| KillService["Tool Kill Service"]
    HealService -->|"write .msh"| MeshConfig["MeshCentral .msh File"]
    HealService -->|"authenticated request"| Server["Configured OpenFrame Server"]
```

### Collaborators

| Collaborator | Role in self-healing |
| --- | --- |
| `DirectoryManager` | Resolves the application-support directory, the MeshCentral tool executable path, and the agent log directory. |
| `InstalledToolsService` | Confirms that `meshcentral-agent` is installed and obtains its executable metadata. |
| `ToolKillService` | Provides the process-kill fallback when a registry-based restart cannot be performed. |
| `ToolRestartService` | Performs the normal guarded restart and reports `Restarted`, `Busy`, or `NotInstalled`. |
| `InitialConfigurationService` | Supplies the configured server host used to build the `.msh` endpoint. |
| `AgentConfigurationService` | Supplies the bearer access token for the `.msh` refresh request. |
| `ToolOps` | Prevents the watcher from acting while the MeshCentral tool is being updated or otherwise occupied. |
| `DeactivationService` | Indicates that the agent is intentionally suspended and should not be restarted. |
| `reqwest::Client` | Performs the bounded HTTP request to the server's `.msh` generation endpoint. |

## Lifecycle

The `new` constructor stores all collaborators in a cloneable service value. The `run` method does not wait for the watcher to finish. It clones the service, spawns a Tokio task, and returns `Ok(())` after scheduling the task.

The spawned task repeatedly executes the watcher inside `AssertUnwindSafe(...).catch_unwind()`. Both normal watcher termination and panic are logged, followed by a 60-second delay before a new watcher is started. This prevents an unexpected panic from silently disabling self-healing.

```mermaid
stateDiagram-v2
    [*] --> Scheduled
    Scheduled --> Watching: run() spawns task
    Watching --> Watching: watch() completes normally
    Watching --> Watching: watch() panics
    Watching --> Waiting: log exit or panic is recorded
    Waiting --> Watching: 60-second respawn delay
```

## Health Detection Model

The watcher monitors the file at the application-support path for `meshcentral-agent/meshcentral-agent.log`. It starts reading at the current end of the file so stale history does not immediately trigger a recovery action. It also scans the most recent 64 KiB to seed the last observed marker state.

Health requires positive evidence. Absence of a failure line is not enough. The following markers are accepted:

- `Server fully authenticated`
- `Received CoreOk from server`
- `Server verified meshcore`

The first marker supports newer authentication-state output, while the latter two cover alternate MeshCentral agent wording. A line containing `Connection FAILED` arms the stuck timer unless a later healthy marker clears it.

### Detection Signals

| Signal | Threshold or condition | Meaning |
| --- | --- | --- |
| Explicitly stuck | No successful connect for 10 minutes after a failure marker | The agent reported a connection failure and has not recovered. |
| Silent | No log activity for 90 minutes | The process may be wedged or dead. |
| Disconnected | No healthy marker for 3 hours | The log may still be active, but the agent has not demonstrated a server session. |
| Invalid configuration | Installed tool has no readable `.msh` with `ServerID` | The agent cannot authenticate the configured server. |

The disconnected branch is limited to the first five unsuccessful heals. This protects against a changed log format or a server outage causing a fleet-wide restart loop.

```mermaid
flowchart TD
    Poll["Thirty-second poll"] --> Read["Read complete new log lines"]
    Read --> Healthy{{"Healthy marker found?"}}
    Healthy -->|"yes"| Reset["Clear stuck state, action time, and failed-heal count"]
    Healthy -->|"no"| Failure{{"Connection failure found?"}}
    Failure -->|"yes"| Arm["Start or retain stuck timer"]
    Failure -->|"no"| Gates["Evaluate suspension and update gates"]
    Reset --> Gates
    Arm --> Gates
    Gates --> Reason{{"Unhealthy condition remains?"}}
    Reason -->|"no"| Poll
    Reason -->|"yes"| Heal["Refresh .msh and restart agent"]
    Heal --> Backoff["Record heal and apply cooldown"]
    Backoff --> Poll
```

## Startup Seeding And Timer Safety

The watcher uses several safeguards to avoid false positives:

1. **Log offset starts at end of file.** Historical failure lines are not replayed as new events.
2. **Tail health is only a hint.** The last marker in the tail seeds whether the most recent known state was healthy, but `last_healthy` remains unset until a new healthy marker is observed. A newly started watcher therefore receives a grace period.
3. **Activity uses log modification time.** Existing silence is not erased by restarting the OpenFrame Client, but the credited staleness is capped so the watcher observes live monotonic silence before acting.
4. **File truncation is handled.** If the file becomes shorter than the saved offset, the watcher resets the offset to zero.
5. **Partial lines are retained.** New data is consumed only through the last newline, preventing a partially written log line from being parsed prematurely.
6. **Host suspension resets timers.** A poll that takes more than five poll intervals is treated as a host suspension. Timers are restarted instead of attributing sleep time to the agent.
7. **Intentional suspension is passive.** While `DeactivationService` reports suspension, polling continues but no health action is taken. Reactivation resets the relevant grace windows.
8. **Tool updates are passive.** If `ToolOps` reports the MeshCentral tool busy, stale observations are discarded so an update is not interrupted by a restart.

## Recovery Flow

Every unhealthy branch uses the same `heal` path. The service first attempts to refresh the `.msh`, then restarts the agent even if the refresh fails. This ordering ensures that a successful refresh is imported by the restarted process, while a transient server or filesystem problem does not prevent the restart attempt.

```mermaid
sequenceDiagram
    participant W as Watcher
    participant C as ConfigServices
    participant S as OpenFrameServer
    participant R as ToolRestartService
    participant K as ToolKillService
    participant A as MeshCentralAgent
    W->>C: Resolve .msh path and server host
    W->>C: Read access token
    W->>S: GET /tools/agent/meshcentral-server/generate-msh
    S-->>W: .msh payload with MeshID or ServerID
    W->>W: Compare MeshID and ServerID
    W->>W: Write temporary file and rename atomically when changed
    W->>R: restart_guarded(meshcentral-agent)
    alt Restarted
        R-->>W: Restarted
        R->>A: Restart through shared lifecycle
    else Not installed
        R-->>W: NotInstalled
        W->>K: stop_tool(meshcentral-agent)
        K->>A: Kill process for supervisor recovery
    else Busy or error
        R-->>W: Busy or error
        W->>W: Log and retain cooldown state
    end
    A-->>W: Emit a healthy log marker after reconnection
```

## `.msh` Refresh Behavior

The refresh path is implemented by `try_refresh_msh`:

1. Resolve an existing `.msh`, or derive the expected path from the installed executable by changing its extension to `.msh`.
2. Read the server host from initial configuration.
3. Build the HTTPS request to `/tools/agent/meshcentral-server/generate-msh` with the host query parameter.
4. Read the access token from agent configuration and send it as a bearer token.
5. Enforce a 30-second request timeout.
6. Reject non-success HTTP responses.
7. Parse `MeshID` and `ServerID` line fields from the response. A response containing neither field is rejected.
8. Compare the new identity fields with the current file.
9. Return without writing when both comparable fields are unchanged.
10. Write the new body to a sibling temporary file and rename it over the target `.msh` when a field changed.

The comparison is intentionally field-based. It preserves the existing file when the server returns an equivalent identity with unrelated textual differences, and it logs whether the mesh identity changed and whether `ServerID` transitioned between present and missing.

## Agent Restart Behavior

`restart_agent` delegates to `ToolRestartService::restart_guarded`:

- `Restarted`: records a successful restart attempt.
- `Busy`: logs that another operation owns the tool and skips the restart.
- `NotInstalled`: invokes `ToolKillService::stop_tool` as a fallback. The operating-system supervisor can then relaunch the process if configured to do so.
- Error: logs the failure without panicking the watcher.

A cooldown timestamp is set before entering the heal path. Therefore, busy outcomes, refresh errors, restart errors, and no-op refreshes all consume the current action window and cannot spin the 30-second poll loop.

## Cooldown And Escalation

The base action cooldown is one hour. Consecutive heals that do not produce a new healthy marker use exponential backoff, capped at three shifts:

| Failed-heal count | Cooldown |
| ---: | ---: |
| 0 or 1 | 1 hour or 2 hours, depending on the recorded count |
| 2 | 4 hours |
| 3 and later | 8 hours, capped |

A newly observed healthy marker resets the failed-heal count, clears the explicit failure timer, and removes the action timestamp. After five heals without a healthy marker, the missing-marker condition alone no longer triggers additional heals. The `.msh`-missing condition and other independent unhealthy signals can still be evaluated by the watcher.

## Data And Filesystem Boundaries

| Data or path | Access pattern | Purpose |
| --- | --- | --- |
| `meshcentral-agent.log` | Read metadata, tail bytes, and appended complete lines | Health and activity evidence. |
| Existing `.msh` file | Scan, read, compare, and replace | MeshCentral identity and server configuration. |
| Derived executable `.msh` path | Compute only when no `.msh` exists | Destination for recreating missing configuration. |
| Initial configuration | Read server URL | Selects the target OpenFrame server. |
| Agent configuration | Read access token | Authenticates the `.msh` generation request. |
| Installed-tool registry | Read installation state and executable path | Ensures configuration checks apply only to an installed tool. |
| Tool-operation state | Read busy status | Coordinates with updates and other tool operations. |
| Deactivation state | Read suspension status | Prevents recovery during intentional deactivation. |

The temporary refresh file uses the target's basename with a `.msh.tmp` extension and is renamed into place after the response has been written. This limits the chance that the agent reads a partially written configuration.

## Failure Handling And Observability

The service uses structured tracing at different severities:

- `info` records watcher startup, unchanged or rewritten `.msh` state, and restart outcomes.
- `warn` records unhealthy conditions, missing configuration, fallback process-kill behavior, and repeated failed heals.
- `error` records watcher panics or exits, HTTP refresh failures, restart failures, fallback-kill failures, and the five-heal escalation.
- `debug` records transient log-read, `.msh`-scan, and `.msh`-read failures that should not themselves cause a restart.

The watcher is intentionally tolerant of transient log-read and `.msh`-scan errors. It remains passive when a scan fails, reducing the chance that a temporary filesystem condition causes an otherwise healthy agent to bounce.

## Operational Invariants

Maintainers should preserve these invariants when changing the service:

- Health must remain positive-marker based; a busy log without an authenticated-session marker is not healthy.
- All recovery causes must continue through one guarded heal path.
- A `.msh` refresh must remain bounded by a request timeout and must not write a partial target file.
- Server identity fields must be validated before accepting a generated `.msh` response.
- Deactivation and tool-update gates must prevent disruptive actions.
- Cooldown must be armed before recovery work begins.
- Watcher panics must be visible in tracing and followed by delayed respawn.
- Log offsets must advance only through complete lines.
- Missing healthy markers must have an escalation limit so marker wording changes cannot create an indefinite restart loop.

## Testing Considerations

The source file includes a test module at `mesh_self_heal_service_tests.rs`, selected through Rust's `#[path]` attribute. Tests for this module should cover both pure detection behavior and asynchronous integration behavior, including:

- Parsing populated, empty, and missing `.msh` fields.
- Recognition of all supported healthy markers and the shared failure marker.
- Disconnection grace periods and cooldown backoff limits.
- Log truncation, partial trailing lines, and tail seeding.
- Missing or unreadable `.msh` files for installed and non-installed tools.
- Successful, unchanged, malformed, timed-out, and non-success `.msh` responses.
- Atomic replacement of changed `.msh` content.
- Restarted, busy, not-installed, and failed restart outcomes.
- Deactivation, host suspension, and tool-update suppression.
- Watcher recovery after a panic or unexpected exit.

## Summary

Mesh Self Heal Service is a bounded, evidence-driven recovery loop for MeshCentral connectivity. It combines log-based session health, `.msh` identity repair, guarded tool restart, deactivation awareness, update coordination, and exponential backoff. Its most important design choice is requiring a fresh authenticated-session marker after recovery, which makes the service capable of detecting silent or disconnected agents without turning transient infrastructure failures into an uncontrolled restart storm.
