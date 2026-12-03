# Openframe Client Update Service

The Openframe Client Update Service coordinates self-updates for the OpenFrame client agent. It receives an update message, prevents conflicting work, downloads the operating-system-specific client binary, validates the requested and staged versions, persists restart and rollback state, and launches a platform-specific updater process.

This module is implemented in the OpenFrame OSS Library client and runs as part of this repository's OpenFrame client application. The implementation is supplied by the `openframe_agent_lib` Cargo artifact. The pinned artifact version recorded for this repository is `v0.0.5`.

Implementation source: [OpenFrame Client Update Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_update_service.rs)

## Purpose and Scope

The Openframe Client Update Service owns the orchestration boundary between an update request and the external updater that replaces the running client process. Its responsibilities are:

- Accepting one update attempt at a time.
- Deferring updates while tool operations or package upgrades are active.
- Ignoring requests for the version already running.
- Rejecting malformed versions before any download or shutdown work.
- Preventing downgrades when the last-known-good policy disallows them.
- Selecting and downloading the asset matching the current operating system.
- Staging the downloaded executable in the update staging directory.
- Comparing the staged executable's reported version with the requested version when that information is available.
- Persisting update state before the updater is launched.
- Passing restart, service, state, boot-marker, last-known-good, and transcript paths to the platform-specific updater.
- Handling an updater that exits before it stops the client service.
- Updating client status and resuming tool supervision after an early failure.

The service does not perform the final executable swap itself. That work belongs to the updater launched through the platform updater-launcher abstraction.

## Architectural Position

The service is part of the client runtime rather than a server-side API. An update message enters through the client's command and delivery infrastructure, reaches `OpenFrameClientUpdateService`, and is translated into a local staged executable plus updater parameters.

```mermaid
flowchart LR
    Message["OpenFrame Client Update Message"] --> Reserve["reserve()"]
    Reserve --> Apply["apply()"]
    Apply --> Download["Github Download Service"]
    Download --> Stage["Update Staging Directory"]
    Stage --> Verify["Staged Version Check"]
    Verify --> State["Update State Service"]
    State --> Launch["Platform Updater Launcher"]
    Launch --> Service["Running Client Service"]
    Launch --> Binary["Staged Client Binary"]
    Launch --> Recovery["Update Handler Service"]
```

The implementation assembles several services from the OpenFrame OSS Library. The current repository consumes those library components at runtime; it does not redefine their internals in this module.

## Component Relationships

`OpenFrameClientUpdateService` is constructed with the following collaborators:

| Collaborator | Role in an update |
| --- | --- |
| `OpenFrameClientInfoService` | Reads the current client version and records `Updating` or `Failed` status. |
| `GithubDownloadService` | Selects the current-OS download configuration and downloads and extracts the binary. |
| `UpdateStateService` | Provides the state-file path and persists update phases before launch. |
| `LastKnownGoodService` | Supplies the downgrade anchor, boot-marker path, reserved last-known-good path, and transcript path. |
| `ToolRunManager` | Marks a client update as pending, stops tool run loops before shutdown, and resumes supervision after an early failure. |
| `ToolOps` | Indicates whether an active tool operation blocks the update. |
| `InProgressView` for package upgrades | Indicates whether a package upgrade currently blocks the update. |
| `UpdateHandlerService` | Finishes recovery handling when the updater exits before the service is stopped. |
| Platform updater launcher | Starts the detached updater process with `UpdaterParams`. |
| `binary_version` | Probes the staged executable for a reported version. |
| `version_comparator` | Parses and compares requested, running, anchored, and staged versions. |

```mermaid
flowchart TD
    Service["OpenFrame Client Update Service"] --> Info["Client Info Service"]
    Service --> Downloads["GitHub Download Service"]
    Service --> StateSvc["Update State Service"]
    Service --> Good["Last Known Good Service"]
    Service --> Tools["Tool Run Manager"]
    Service --> Operations["Tool Operations"]
    Service --> Packages["Package Upgrade Activity"]
    Service --> Handler["Update Handler Service"]
    Service --> Launcher["Platform Updater Launcher"]
    Service --> Version["Version Comparator and Binary Probe"]
```

## Public Types and Methods

### `UpdateLaunch`

`UpdateLaunch` reports whether `apply` started the external update process:

- `Launched` means validation and preparation completed and the updater was launched.
- `Skipped` means the request required no update, such as a request for the already running version or a refused downgrade.

### `OpenFrameClientUpdateService::new`

`new` receives all runtime collaborators and initializes an atomic update flag to `false`. The flag is shared by cloned service instances, so duplicate deliveries cannot start overlapping live updates.

### `OpenFrameClientUpdateService::reserve`

`reserve` claims the update slot and returns an `UpdateGuard`. The guard remains active until it is dropped. Its purpose is to cover the interval from accepting an update request through updater completion or early-exit handling.

The method also marks the client update as pending unless the requested version is already running. It then checks whether a tool operation or package upgrade is active. If either is active, the method returns an error so the delivery mechanism can defer or redeliver the request.

### `OpenFrameClientUpdateService::apply`

`apply` performs validation, policy checks, download, staging, state persistence, and updater launch. It requires the guard returned by `reserve`, which makes the reservation explicit in the call sequence.

### `UpdateGuard`

`UpdateGuard` is an internal lock guard. Acquisition uses an atomic compare-and-exchange operation. Dropping the guard releases the update slot and logs that the lock was released.

## Reservation and Concurrency Control

The update slot protects against duplicate message delivery and against a second update request arriving while the first updater is still associated with the current process.

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Reserved: reserve succeeds
    Available --> Rejected: another update is active
    Reserved --> Deferred: tool or package work is busy
    Reserved --> Applying: no conflicting work
    Deferred --> [*]: delivery is retried
    Applying --> UpdaterStarted: updater launch succeeds
    Applying --> Failed: validation or preparation fails
    UpdaterStarted --> Available: guard released after updater exit handling
    Failed --> Available: guard dropped
    Rejected --> [*]
```

There are two related forms of coordination:

1. **Update-level exclusion.** `update_in_progress` permits only one reserved update at a time.
2. **Work-level exclusion.** `ToolOps::any_busy` and the package-upgrade `InProgressView` prevent replacement while client-managed work may still be using the current executable or related resources.

The service checks work activity both during reservation and again after downloading. This closes the race in which a tool operation begins while the client binary is being downloaded.

## Update Processing Flow

The normal processing sequence is:

1. Trim the requested version from `OpenFrameClientUpdateMessage`.
2. Acquire the update slot.
3. Mark client update work as pending unless the requested version is already running.
4. Validate the basic version shape.
5. Parse the version using the shared version comparator.
6. Canonicalize the version through semantic-version serialization.
7. Skip the request if it names the currently running build.
8. If downgrades are disabled, compare the request with the last-known-good anchor and skip lower versions.
9. Record the current version for diagnostics when client information is available.
10. Set client status to `Updating`; status bookkeeping errors are logged but do not block the update.
11. Select the download configuration for the current operating system.
12. Download and extract the binary.
13. Stage the binary using a UUID-based file name.
14. Probe the staged binary's version. A clearly different version is rejected; an unavailable version is treated as unverified and allowed to proceed.
15. Check again for tool or package activity.
16. Set the update phase to `UpdaterLaunched` and save the state file.
17. Launch the platform-specific updater.
18. Signal tool-run shutdown and watch for an early updater exit.
19. Return `UpdateLaunch::Launched` after the updater launch succeeds.

```mermaid
flowchart TD
    Start["Receive Update Message"] --> Lock["Acquire Update Slot"]
    Lock --> Conflict{"Update Slot Available?"}
    Conflict -->|"No"| Duplicate["Reject Duplicate"]
    Conflict -->|"Yes"| Busy["Check Tool and Package Activity"]
    Busy --> BusyDecision{"Conflicting Work Active?"}
    BusyDecision -->|"Yes"| Defer["Reject for Redelivery"]
    BusyDecision -->|"No"| Validate["Validate and Parse Version"]
    Validate --> Current{"Already Running?"}
    Current -->|"Yes"| Skip["Clear Pending Flag and Skip"]
    Current -->|"No"| Downgrade["Apply Downgrade Policy"]
    Downgrade --> Download["Select, Download, and Extract"]
    Download --> Stage["Stage Binary"]
    Stage --> Probe["Probe Staged Version"]
    Probe --> Recheck["Recheck Conflicting Work"]
    Recheck --> Save["Save Updater-Launched State"]
    Save --> Launch["Launch Platform Updater"]
    Launch --> Shutdown["Signal Tool Shutdown"]
    Shutdown --> Watch["Watch for Early Exit"]
```

## Version Safety

### Requested Version Validation

`is_valid_version` applies a basic character-level check before semantic-version parsing. A non-empty value must begin with an ASCII digit or `v`; the remainder may contain ASCII letters, digits, periods, hyphens, and plus signs. `parse_version` then delegates to the shared comparator, which supports versions such as `1.2.3`, `v1.2.3`, prereleases, and build metadata.

The canonical semantic-version string is used for persisted update state and client update status, while log messages retain the requested value where useful.

### Already-Running Version

The service compares the parsed requested version with the build version compiled into the running client. If they match, `apply` clears the pending-update marker and returns `Skipped` without downloading or stopping the service.

### Downgrade Protection

When `ALLOW_DOWNGRADE` is disabled, the service loads the last-known-good version. A requested version with lower semantic precedence is skipped. If the anchor cannot be loaded or cannot be parsed, the service logs a warning and does not apply the downgrade guard for that attempt.

### Staged Binary Verification

After extraction, `verify_staged_version` asks the platform binary-version probe to report the staged executable's version within `STAGED_VERSION_PROBE_TIMEOUT_SECS`. The outcomes are:

- Matching version: continue.
- Clearly different version: remove the staged binary and fail the update before service shutdown.
- No readable version: log a warning and install the binary as unverified.

This is intentionally a refusal-on-conflict check rather than a requirement that every executable expose a readable version.

## Download and Staging

`GithubDownloadService::find_config_for_current_os` chooses one entry from the message's download configurations. The selected configuration supplies the operating-system match and target file name.

The extracted bytes are written under the directory returned by `get_update_staging_directory`. The generated name includes a UUID and the configured target file name. This prevents a predictable path from being consumed before staging has completed and avoids collisions between attempts.

Staging failures, extraction failures, and version mismatches happen before the updater is launched. These failures remove the staged file when applicable and leave the running client in place.

## Updater Launch Contract

Before launch, the service creates `UpdaterParams` with the following information:

| Parameter | Purpose |
| --- | --- |
| Staged binary path | Input executable for the replacement operation. |
| Current executable path | Target process binary to replace. |
| Full service name | Service identity used by the updater while stopping and restarting the client. |
| Update state path | Persistent state consumed across restart. |
| Target version | Canonical version being installed. |
| Boot-marker path | Marker used by boot and crash-loop handling. |
| Last-known-good path | Destination or reservation used to maintain rollback material. |
| Transcript path | Per-version updater output or recovery transcript. |
| Rollback-only flag | Set to `false` for this forward update. |

The service saves `UpdatePhase::UpdaterLaunched` before invoking `launch_updater`. This ordering ensures that the external updater has a state file even if the current process is stopped immediately after launch.

The updater is responsible for the final platform-specific lifecycle. The client service signals tool shutdown after launch so tool run loops do not start new processes while the client is stopping.

## Early Updater Exit Handling

The launcher may return an exit watch. When present, the service spawns a task that keeps the update guard alive and observes the updater process.

The updater is expected to stop the client as its first meaningful action. Therefore, an unsuccessful exit while the client remains alive indicates a failure before the swap. In that case the service:

1. Removes the staged binary unless it is already absent.
2. Reads the persisted update state.
3. Creates a fallback state if the state is corrupt or unreadable.
4. Records `UpdatePhase::Failed` and an explanatory error when no terminal failure or rollback phase exists.
5. Delegates recovery to `UpdateHandlerService::handle_failure`.
6. Clears the client-update-pending marker.
7. Resumes tool supervision.

A successful exit while the current process remains alive is logged as an unusual condition and leaves update state for the next boot to process. A missing state file is treated as a case where the client may have been uninstalled; no additional recovery is attempted.

```mermaid
sequenceDiagram
    participant Bus as Update Delivery
    participant Service as Update Service
    participant Download as Download Service
    participant State as State Service
    participant Launcher as Updater Launcher
    participant Handler as Update Handler
    participant Tools as Tool Run Manager

    Bus->>Service: reserve(message)
    Service->>Service: acquire update guard
    Service->>Download: select and download asset
    Download-->>Service: extracted binary
    Service->>State: save UpdaterLaunched state
    Service->>Launcher: launch updater parameters
    Launcher-->>Service: launched process and exit watch
    Service->>Tools: signal shutdown
    Launcher-->>Service: early failure exit
    Service->>Handler: handle failed update state
    Service->>Tools: clear pending and resume supervision
```

## Failure and Retry Semantics

`apply` treats update failures as retryable delivery failures rather than successful processing:

- It records `ClientUpdateStatus::Failed` when possible.
- It clears update state to avoid feeding stale information into boot crash-loop protection.
- It returns the original error so the NATS delivery path can retry the update.
- It removes staged artifacts for failures that occur after staging and before a successful launch.

Status updates are deliberately non-blocking bookkeeping. A failure to set `Updating` or `Failed` is logged, but it does not replace the primary download, validation, or launch result.

The service also handles a busy condition by returning an error instead of waiting indefinitely. This allows the surrounding delivery system to redeliver after the conflicting tool operation or package upgrade has finished.

## State and Recovery Boundaries

The service participates in a larger update lifecycle through these state boundaries:

- **Before launch:** update state is created with the canonical target version.
- **Immediately before launch:** phase is set to `UpdaterLaunched` and persisted.
- **During restart:** the updater and boot-time update handlers consume the state file, boot marker, last-known-good path, and transcript path.
- **Before a normal boot completes:** the last-known-good service can promote a healthy update.
- **On an early failure:** this service records failure and invokes the update handler without waiting for a restart.

The service does not itself decide that a newly booted version is healthy. That responsibility belongs to the update and last-known-good lifecycle around it.

## Operational Observability

The implementation emits structured tracing at the major decision points:

- Requested, current, canonical, and target versions.
- Duplicate, busy, already-running, and downgrade-skipped decisions.
- Download, extraction, staging, and staged-version verification results.
- State persistence and updater launch failures.
- Early updater exit status and recovery outcomes.
- Tool shutdown, pending-marker clearing, and supervision-resume failures.

Operators diagnosing an update should correlate the client log with the updater transcript path supplied in `UpdaterParams`. A missing or corrupt update state is significant because it changes whether the early-exit handler can reconstruct the failed attempt.

## Security and Safety Properties

The service includes several safety controls around replacing a running agent:

- Only one update can hold the shared update slot.
- Tool and package activity are checked before and after download.
- The staged binary is written to a dedicated update staging directory.
- The staged executable is rejected when its reported version clearly differs from the requested version.
- The service persists state before handing control to an external updater.
- Downgrades can be blocked against a last-known-good anchor.
- Tool execution is shut down before the running client is replaced.
- Early updater failures attempt to remove staged artifacts and resume normal tool supervision.

These controls reduce the risk of replacing the client while it is executing related work, installing an unintended build, or losing the recovery context needed after a restart.

## Integration Notes

The service is normally reached through the OpenFrame client command and delivery layers. The relevant neighboring responsibilities in the supplied module tree are:

- Client update message modeling provides `OpenFrameClientUpdateMessage`.
- Client information modeling and persistence expose `ClientUpdateStatus` and the current version.
- Update-state modeling provides `UpdatePhase` and `UpdateState`.
- Platform updater-launcher modules provide OS-specific launch behavior.
- Update handler and last-known-good services cover restart-time recovery and rollback.
- Tool run and tool operation services provide quiescing and resume behavior.

Those responsibilities are intentionally kept outside this service so that update orchestration remains independent from platform-specific binary replacement and from the individual tool execution implementations.

## Constraints and Design Trade-Offs

- A version probe that cannot determine the staged binary version is allowed to proceed. This preserves compatibility with binaries that do not expose a probeable version, while still rejecting an explicit mismatch.
- The service does not wait for busy operations. Returning an error delegates scheduling to message redelivery and avoids holding an update lock for an unbounded period.
- Client status persistence is best effort. Operational status must not prevent a valid update from being installed.
- The update state is cleared on an `apply` failure, because stale state could incorrectly trigger boot crash-loop handling on a later start.
- The update guard spans updater observation where an exit watch exists, preventing a redelivered request from overlapping early-exit recovery.

## Summary

The Openframe Client Update Service is the client-side transaction coordinator for self-update. It combines message-level idempotence, work quiescing, semantic-version policy, OS-specific download selection, staged-binary verification, persistent restart state, platform updater launch, and early-failure recovery. The final replacement is delegated to the platform updater, while this service protects the running client and restores normal supervision when preparation or launch fails.
