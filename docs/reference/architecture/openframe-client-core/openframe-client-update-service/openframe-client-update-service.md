# Openframe Client Update Service

The Openframe Client Update Service coordinates safe, self-updating replacement of the running OpenFrame client binary. It receives an update message, prevents conflicting tool and package operations, selects and downloads the correct release asset, validates the staged executable, persists recovery state, and launches a platform-specific updater that performs the replacement during service shutdown.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs inside this repository's OpenFrame client. The documented source is [`openframe_client_update_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_update_service.rs).

## Purpose And Scope

The Openframe Client Update Service is the orchestration boundary for client binary updates. It does not itself replace the executable. Instead, it prepares a verified update and delegates the service stop, binary swap, restart, and rollback-capable boot flow to the platform updater launcher.

Its responsibilities are to:

- Accept one update request at a time.
- Defer an update when tool execution or package upgrades are active.
- Validate and canonicalize the requested semantic version.
- Ignore requests for the version already running.
- Optionally reject downgrades below the last-known-good version.
- Select the download configuration matching the current operating system.
- Download and extract the release binary.
- Stage the binary in the update staging directory under a UUID-based name.
- Probe the staged binary version and reject a clear mismatch.
- Persist update state before launching the updater.
- Stop tool supervision before the service is replaced.
- Detect an updater that exits before stopping the service and recover locally.
- Report update status and clear or retain recovery state according to the outcome.

## Position In The Client Architecture

The service sits between message handling and platform-specific update execution. A command or message handler can reserve the update slot before calling `apply`. The service then coordinates download, state, safety checks, and updater launch while collaborating with the client information, tool supervision, download, and recovery services.

```mermaid
flowchart LR
    Message["OpenFrame Client Update Message"] --> Reserve["reserve()"]
    Reserve --> Apply["apply()"]
    Apply --> Download["Github Download Service"]
    Apply --> Info["Client Info Service"]
    Apply --> Lkg["Last Known Good Service"]
    Apply --> State["Update State Service"]
    Apply --> Tools["Tool Run Manager"]
    Apply --> Ops["Tool Operations And Package Upgrades"]
    Download --> Stage["Update Staging Directory"]
    Stage --> Verify["Staged Binary Version Probe"]
    Verify --> Launcher["Platform Updater Launcher"]
    Launcher --> State
    Launcher --> Handler["Update Handler Service"]
    Handler --> Lkg
```

The service is part of the client implementation supplied by the OpenFrame OSS Library at version `7.0.11` in this repository's ecosystem. The library source link above is the authoritative implementation reference for this module.

## Core Types And Entry Points

### OpenFrame Client Update Service

`OpenFrameClientUpdateService` is a cloneable orchestration object. Its constructor receives the collaborators required for update coordination:

- `OpenFrameClientInfoService` records the current version and update status.
- `GithubDownloadService` selects, downloads, and extracts release assets.
- `UpdateStateService` persists the update phase and error state used across boots.
- `LastKnownGoodService` supplies rollback and boot-marker paths.
- `ToolRunManager` parks or stops tool supervision during replacement.
- `ToolOps` reports active tool operations.
- `InProgressView` reports active package upgrades.
- `UpdateHandlerService` finishes early updater failures.
- An internal `Arc<AtomicBool>` prevents overlapping update requests.

### Update Launch

`UpdateLaunch` communicates the result of `apply`:

- `Launched` means the update workflow reached the updater launcher.
- `Skipped` means no replacement was needed or the request was safely ignored, such as when the requested version is already running or a downgrade is refused.

### Update Guard

`UpdateGuard` is an internal RAII lock. `reserve` acquires it with an atomic compare-and-exchange. The guard remains alive through the asynchronous launch and early-exit watch. Dropping it releases the update slot and logs that the update lock was released.

## Reservation And Concurrency Control

`reserve` is the admission step. It trims the requested version and then attempts to acquire the service-wide update slot.

The reservation rules are:

1. If another update owns the slot, the request fails as a duplicate or concurrent update.
2. If the request names the currently running version, the guard is returned without parking tools because `apply` will skip it.
3. For a different version, the service marks client update pending in `ToolRunManager`.
4. If a tool operation is active, reservation fails so the delivery mechanism can redeliver the request later.
5. If a package upgrade is active, reservation also fails and the update is deferred.
6. If no conflict exists, the guard is returned to the caller.

This two-stage design closes the race between accepting a message and beginning the download. `apply` performs a second busy check after downloading because a conflicting operation may start while the asset is being fetched.

```mermaid
flowchart TD
    Start["Update Request"] --> Lock{{"Update Slot Available?"}}
    Lock -->|"No"| Duplicate["Reject Duplicate Request"]
    Lock -->|"Yes"| Version{{"Already Running Version?"}}
    Version -->|"Yes"| Reserved["Return Guard For No-Op Check"]
    Version -->|"No"| Pending["Mark Client Update Pending"]
    Pending --> Busy{{"Tool Or Package Work Active?"}}
    Busy -->|"Yes"| Defer["Reject And Allow Redelivery"]
    Busy -->|"No"| Reserved
```

## Update Application Flow

`apply` runs under the guard returned by `reserve`. It validates the message, creates canonical version state, updates status bookkeeping, and invokes the actual update execution path.

### Version Validation

The basic validation accepts a non-empty string beginning with an ASCII digit or `v`. Remaining characters must be ASCII alphanumeric characters or semantic-version separators: `.`, `-`, or `+`. The string is then parsed by the shared version comparator, which supports forms such as `1.2.3`, `v1.2.3`, prereleases, and build metadata.

The parsed version is converted back to a canonical string for update state and status reporting. A malformed version causes `apply` to return an error before downloading anything.

### Already-Running Version

The requested version is compared with the compiled `OPENFRAME_VERSION` value. When they match, the service clears the client-update-pending marker and returns `UpdateLaunch::Skipped`.

### Downgrade Protection

When `ALLOW_DOWNGRADE` is disabled, the service loads the last-known-good anchor. If the requested version has lower precedence than that anchor, the service refuses the request, clears the pending marker, and returns `Skipped`.

If the anchor cannot be loaded or cannot be parsed, the service logs a warning and continues rather than blocking the update solely on unavailable anchor metadata. This behavior is distinct from a valid, explicitly refused downgrade.

### Status Bookkeeping

Before execution, the service attempts to set `ClientUpdateStatus::Updating` with the canonical target version. A bookkeeping failure is logged but does not prevent the update from continuing.

If execution fails, the service attempts to:

- Set the status to `ClientUpdateStatus::Failed`.
- Clear persisted update state so stale data cannot trigger a later crash-loop response.
- Return the error so the message delivery system can retry.

## Download, Staging, And Verification

The private execution path performs the replacement preparation in a fixed order.

1. `GithubDownloadService::find_config_for_current_os` selects an asset configuration for the current operating system.
2. `download_and_extract` retrieves and extracts the binary bytes.
3. The service obtains the current executable path.
4. `stage_binary` creates the update staging directory if needed.
5. The extracted bytes are written to a filename containing a UUID and the configured target filename.
6. `binary_version::reported_version` probes the staged executable within `STAGED_VERSION_PROBE_TIMEOUT_SECS`.
7. A clearly reported version mismatch causes the staged file to be removed and the update to fail.

If the staged binary does not expose a readable version within the probe behavior, the service installs it as unverified and logs a warning. It rejects only a binary that clearly reports a version different from the requested semantic version.

The UUID-based staging name prevents another process from knowing the path before the staging operation returns. The service therefore writes directly to the new path rather than requiring an atomic rename or an explicit filesystem sync in this method.

```mermaid
sequenceDiagram
    participant Handler as "Message Handler"
    participant Service as "Openframe Client Update Service"
    participant Download as "Github Download Service"
    participant State as "Update State Service"
    participant Launcher as "Updater Launcher"
    participant Tools as "Tool Run Manager"

    Handler->>Service: reserve(update message)
    Service-->>Handler: Update Guard
    Handler->>Service: apply(message, guard)
    Service->>Download: find config for current OS
    Download-->>Service: Download configuration
    Service->>Download: download and extract
    Download-->>Service: Binary bytes
    Service->>Service: Stage binary and verify version
    Service->>State: Save UpdaterLaunched state
    Service->>Launcher: Launch updater with paths and target version
    Launcher-->>Service: Launched updater handle
    Service->>Tools: Signal shutdown
    Service-->>Handler: UpdateLaunch::Launched
```

## Updater Launch Contract

After verification, the service builds `UpdaterParams` for the platform-specific launcher. The parameters include:

- The staged binary path.
- The currently running executable path.
- `FULL_SERVICE_NAME` for service control.
- The update state file path.
- The canonical target version.
- The boot-marker path.
- The reserved last-known-good path.
- A target-version-specific transcript path.
- `rollback_only: false` for a normal forward update.

Immediately before launch, the service checks for newly started tool or package work. If a conflict is found, it removes the staged binary and returns an error so the request can be redelivered.

The state phase is set to `UpdatePhase::UpdaterLaunched` and saved before invoking `updater_launcher::launch_updater`. If state persistence or launcher startup fails, the staged binary is removed. Once launch succeeds, `ToolRunManager::signal_shutdown` prevents tool run loops from starting new processes while the service is being stopped and replaced.

## Early Updater Failure Handling

The platform launcher may provide an exit watch. `watch_updater_exit` keeps the update guard alive while waiting for that process. This is important because the updater is expected to stop the client as its first real action. If it exits unsuccessfully while the client remains alive, the service handles the failure without waiting for a boot that will never occur.

The early-failure path:

1. Removes the staged binary unless it is already absent.
2. Reads the persisted update state.
3. Handles missing state as a possible uninstall or already-completed cleanup case.
4. Reconstructs a state object if the state is corrupt or unreadable.
5. Marks the state as failed when no terminal failed or rolled-back phase exists.
6. Records that the updater exited before stopping the service.
7. Delegates failure completion to `UpdateHandlerService`.
8. Clears the client-update-pending marker.
9. Resumes tool supervision after the failed update.

A successful updater exit observed while the current service is still running is logged as unusual, but the state is left for the next boot because the updater may have completed a transition that has not yet been reflected in the current process.

```mermaid
stateDiagram-v2
    [*] --> Reserved
    Reserved --> Downloading
    Downloading --> Staged
    Staged --> Verified
    Staged --> Failed
    Verified --> StateSaved
    StateSaved --> UpdaterLaunched
    UpdaterLaunched --> ServiceStopping
    UpdaterLaunched --> EarlyFailure
    EarlyFailure --> Failed
    ServiceStopping --> Replaced
    Replaced --> BootValidation
    BootValidation --> Completed
    BootValidation --> RolledBack
    Failed --> [*]
    Completed --> [*]
    RolledBack --> [*]
```

## Failure And Retry Semantics

The service deliberately distinguishes safe skips from operational failures:

| Condition | Result | Cleanup Or Follow-Up |
| --- | --- | --- |
| Duplicate update already owns the slot | Error | Existing update retains the slot |
| Tool operation or package upgrade is active | Error | Request is expected to be redelivered |
| Invalid version | Error | No download or staged file is created |
| Requested version already runs | `Skipped` | Pending marker is cleared |
| Valid downgrade below the anchor | `Skipped` | Pending marker is cleared |
| No matching OS download configuration | Error | Update does not launch |
| Download or extraction failure | Error | Failure status is attempted |
| Staged binary reports another version | Error | Staged binary is removed |
| State save failure | Error | Staged binary is removed |
| Updater launch failure | Error | Staged binary is removed |
| Updater exits before service stop | Error handling path | State is failed, tools resume |
| Updater reaches launch successfully | `Launched` | Service shutdown and boot-time handling continue |

The implementation logs failures and returns them rather than silently treating a failed update as complete. The surrounding delivery system can therefore retry failed requests, while the persisted state and last-known-good paths support boot-time recovery and rollback handled by adjacent client services.

## Operational Invariants

Maintainers should preserve these invariants when changing the service:

- Never launch two client updates concurrently.
- Keep the update guard alive until the updater has either taken over or its early exit has been handled.
- Do not stop the service before the staged binary and update state are ready.
- Verify a staged binary when its version can be read, and never install a clearly mismatched version.
- Remove staged artifacts when preparation or launch fails.
- Keep tool supervision from starting new work during the replacement window.
- Clear pending-update state on safe skips and aborted updates.
- Preserve the distinction between a refusal, a retryable failure, and a successfully launched update.
- Treat update-status persistence as important observability, but do not let a status-write failure block a safe update attempt.

## Configuration And Persistent Artifacts

The service consumes the following configuration or derived values:

- `ALLOW_DOWNGRADE` controls whether the last-known-good downgrade guard is active.
- `STAGED_VERSION_PROBE_TIMEOUT_SECS` bounds the staged executable version probe.
- `OPENFRAME_VERSION` identifies the version compiled into the running client.
- `FULL_SERVICE_NAME` identifies the service passed to the updater.
- The platform directory module supplies the update staging directory.
- `UpdateStateService` supplies the state file used by the updater and subsequent boot handling.
- `LastKnownGoodService` supplies boot-marker, last-known-good, and transcript paths.

The staged binary is temporary. The update state, boot marker, last-known-good executable path, and updater transcript are the durable coordination artifacts used across the service replacement and next boot.

## Testing Considerations

Tests for this module should cover both reservation and execution boundaries:

- Duplicate reservations and release of the update guard.
- Deferral while a tool operation is active.
- Deferral while a package upgrade is active.
- Version formats with and without a `v` prefix.
- Invalid characters and malformed semantic versions.
- Same-version no-op behavior.
- Downgrade refusal relative to a valid last-known-good anchor.
- Missing or malformed anchors and their non-blocking behavior.
- Matching, mismatching, and unreadable staged binary versions.
- Cleanup after download, staging, state-save, and launcher failures.
- Early updater exit with missing, corrupt, unreadable, failed, and rolled-back state.
- Resumption of tool supervision after an early failure.

The source file declares a colocated test module named `openframe_client_update_service_tests`, making that test module the natural location for behavior-specific coverage.

## Summary

Openframe Client Update Service is a guarded update coordinator rather than a binary replacement implementation. Its safety model combines atomic admission control, operation conflict detection, semantic-version validation, optional downgrade protection, staged executable verification, durable update state, and platform-specific updater delegation. Once the updater is launched, the client stops tool supervision and lets the updater own service replacement and boot-time recovery. Early launcher failures are handled in-process so the client can report the failure, clean temporary artifacts, and resume normal tool supervision without requiring a successful restart.
