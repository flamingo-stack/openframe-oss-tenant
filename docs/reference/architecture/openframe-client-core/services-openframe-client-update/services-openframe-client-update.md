# Services Openframe Client Update

The Services Openframe Client Update module coordinates safe, self-updating of the OpenFrame client process. It receives a requested client version, prevents concurrent updates and conflicting tool activity, downloads the platform-specific binary, verifies the staged artifact when possible, persists update state, and launches a platform-specific updater that replaces the running executable.

This module is implemented in the OpenFrame OSS Library and consumed at runtime by the tenant's `openframe-client` service through the `openframe_agent_lib` artifact. The implementation is maintained in [openframe_client_update_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_update_service.rs).

## Purpose And Scope

Services Openframe Client Update is the orchestration boundary for an OpenFrame client binary update. It does not itself replace the running executable. Instead, it prepares and validates the update, records the hand-off state, and delegates replacement and restart work to the platform-specific updater launcher.

The module is responsible for:

- Accepting one update request at a time.
- Deferring updates while tool operations or package upgrades are active.
- Treating a request for the currently running version as a no-op.
- Validating and canonicalizing semantic versions.
- Rejecting downgrades when the last-known-good policy disallows them.
- Selecting and downloading the configuration matching the current operating system.
- Staging the downloaded binary in the update staging directory.
- Comparing the staged binary's reported version with the requested version when the binary exposes one.
- Persisting an `UpdaterLaunched` state before handing control to the updater.
- Stopping tool supervision before the service is shut down for replacement.
- Detecting an updater that exits before it stops the service and recovering the failed-update state.

The module does not define the update message schema, download archive formats, platform replacement scripts, or boot-time rollback policy. Those concerns are supplied by adjacent client modules in the same library.

## Runtime Context

The tenant publishes and deploys the OpenFrame client service as part of the OpenFrame OSS Tenant. The client update implementation is supplied by the pinned `openframe_agent_lib` dependency from OpenFrame OSS Library. The tenant's deployment configuration names the resulting client image as `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-client`.

At runtime, the update service collaborates with these responsibilities:

| Responsibility | Collaborating Component | Role In The Update |
| --- | --- | --- |
| Update request data | `OpenFrameClientUpdateMessage` | Supplies the requested version and candidate download configurations. |
| Current client metadata | `OpenFrameClientInfoService` | Reads the current version and records `Updating` or `Failed` status. |
| Artifact retrieval | `GithubDownloadService` | Selects the current-OS asset, downloads it, and extracts the binary. |
| Update state | `UpdateStateService` | Saves the hand-off state consumed by the updater and later boot handling. |
| Rollback anchor | `LastKnownGoodService` | Supplies the version anchor and paths used for boot markers and rollback. |
| Tool coordination | `ToolRunManager` and `ToolOps` | Parks tool supervision, detects conflicts, and resumes after early failure. |
| Package coordination | `InProgressView` | Prevents replacement while a package upgrade is active. |
| Replacement | `updater_launcher` | Starts the platform-specific updater process. |
| Failure completion | `UpdateHandlerService` | Processes an updater failure before the client service has stopped. |
| Binary inspection | `binary_version` | Optionally reports the version embedded in the staged binary. |

## Architecture Overview

```mermaid
flowchart LR
    Message["OpenFrame Client Update Message"] --> Service["OpenFrame Client Update Service"]
    Service --> Info["Client Info Service"]
    Service --> Download["GitHub Download Service"]
    Service --> State["Update State Service"]
    Service --> Lkg["Last Known Good Service"]
    Service --> Tools["Tool Run Manager"]
    Service --> Ops["Tool Operations"]
    Service --> Launcher["Platform Updater Launcher"]
    Launcher --> Process["Updater Process"]
    Process --> Binary["Running Client Binary"]
    Service --> Handler["Update Handler Service"]
    Handler --> Recovery["Failure Recovery"]
```

The service is a coordinator rather than a standalone updater. Its collaborators provide persistence, artifact acquisition, process coordination, and platform-specific execution. This separation allows the same orchestration flow to be used on supported platforms while the launcher and update scripts implement platform-specific replacement behavior.

## Core Types And Operations

### `OpenFrameClientUpdateService`

`OpenFrameClientUpdateService` owns the dependencies required for a client update and an `Arc<AtomicBool>` update slot. Its constructor, `new`, injects the client information, download, state, last-known-good, tool, package, and failure-handling services.

The update slot is process-local and protects the interval from acceptance of an update request through completion of the updater hand-off. A private `UpdateGuard` clears the slot when dropped, including when an error path returns early.

### `UpdateLaunch`

`UpdateLaunch` communicates whether the update was launched or skipped:

- `Launched` means the staged binary passed the applicable checks and an updater process was started.
- `Skipped` means the request was safely ignored, such as when it names the running version or violates the downgrade policy.

### `new`

`new` constructs the service and initializes the update slot as available. It does not perform I/O, inspect the current executable, or reserve an update.

### `reserve`

`reserve` is the admission-control phase. It trims the requested version, acquires the update slot, and marks client update work as pending through `ToolRunManager`.

A request is rejected when:

- Another update already owns the slot.
- A tool operation is active.
- A package upgrade is active.

The running-version case is intentionally allowed to acquire a guard without parking tool operations because `apply` will turn it into a no-op. If a conflicting operation is detected, the caller can allow message redelivery to retry the update after the conflict clears.

### `apply`

`apply` performs validation and orchestration under a guard returned by `reserve`. It validates the requested version, parses it as semantic version data, skips the current version, applies the last-known-good downgrade guard, records update status, and invokes the internal execution flow.

An execution failure causes the service to:

1. Set the client update status to `Failed`.
2. Clear persisted update state so an old attempt cannot trigger boot crash-loop handling.
3. Return an error so the delivery system can retry the update.

Status bookkeeping is intentionally non-blocking: failure to write `Updating` or `Failed` is logged, but does not prevent the update flow from continuing or report success from being hidden by a metadata error.

## Update Lifecycle

The update lifecycle has two phases: reservation and application. Reservation protects against overlap and identifies conflicts before downloading. Application performs artifact work and launches the updater.

```mermaid
flowchart TD
    Receive["Receive Update Request"] --> Reserve["Reserve Update Slot"]
    Reserve --> Duplicate{{"Another Update Active?"}}
    Duplicate -->|"Yes"| Reject["Reject For Redelivery"]
    Duplicate -->|"No"| Conflict["Check Tool And Package Activity"]
    Conflict --> Busy{{"Conflicting Work Active?"}}
    Busy -->|"Yes"| Defer["Defer And Redeliver"]
    Busy -->|"No"| Validate["Validate And Parse Version"]
    Validate --> Current{{"Already Running Version?"}}
    Current -->|"Yes"| Skip["Clear Pending Flag And Skip"]
    Current -->|"No"| Downgrade["Apply Last Known Good Guard"]
    Downgrade --> Download["Select And Download Current OS Asset"]
    Download --> Stage["Stage Binary"]
    Stage --> Verify["Verify Staged Version When Available"]
    Verify --> Persist["Persist Updater Launched State"]
    Persist --> Launch["Launch Platform Updater"]
    Launch --> Shutdown["Signal Tool Shutdown"]
    Shutdown --> Replace["Updater Stops Service And Replaces Binary"]
```

## Version Safety

### Input Validation And Canonicalization

The service first applies a lightweight format check. A version must be non-empty, begin with an ASCII digit or `v`, and contain only ASCII alphanumeric characters, dots, hyphens, or plus signs. The value is then parsed through the shared version comparator.

The parsed semantic version is converted back to a canonical string for update state and status reporting. This makes equivalent forms such as a supported prefixed version and its normalized representation consistent in persisted state.

### Current-Version No-Op

`is_running_version` compares the parsed request with the build-time `OPENFRAME_VERSION` value. A matching request is skipped without downloading or replacing the binary. The pending client-update marker is cleared before returning `Skipped`.

### Last-Known-Good Downgrade Guard

When `ALLOW_DOWNGRADE` is disabled, the service loads the last-known-good anchor. If the requested version has lower precedence than the anchor, the request is skipped. If the anchor cannot be loaded or cannot be parsed, the service logs a warning and continues rather than blocking a potentially recoverable update.

This policy protects against accidentally installing an older client after a successful version has been established, while still allowing the update pipeline to operate when the anchor is unavailable.

### Staged Binary Verification

After extraction, the service probes the staged binary for a reported version with a bounded timeout controlled by `STAGED_VERSION_PROBE_TIMEOUT_SECS`.

- If the binary reports the requested version, staging continues.
- If it clearly reports a different version, the staged file is removed and the update fails before service shutdown.
- If no version can be read before the probe completes, the binary is installed as unverified and the event is logged.

The verification is deliberately asymmetric: inability to inspect a binary does not reject it, while a clear version mismatch does.

## Artifact Staging And Handoff

`stage_binary` creates the update staging directory and writes the extracted bytes to a UUID-based filename prefixed with `openframe-update-`. The unique filename prevents consumers from observing a path before the write operation returns and avoids requiring an atomic rename for this handoff.

The updater receives an `UpdaterParams` value containing:

- The staged binary path.
- The current executable path.
- The full service name.
- The update-state file path.
- The target version.
- The boot-marker path.
- The last-known-good path.
- A new transcript path.
- A flag indicating that this is not a rollback-only launch.

The state is saved with phase `UpdaterLaunched` immediately before the launcher is invoked. This ordering gives the updater the state it needs while ensuring that a failed state save cannot leave an orphaned staged binary without a corresponding error path.

```mermaid
sequenceDiagram
    participant S as Update Service
    participant D as Download Service
    participant V as Binary Version Probe
    participant U as Updater Launcher
    participant C as Client Service
    S->>D: Select current OS configuration
    D-->>S: Extracted binary bytes
    S->>S: Write UUID-named staged binary
    S->>V: Probe staged version
    V-->>S: Matching, mismatching, or unavailable
    S->>S: Save UpdaterLaunched state
    S->>U: Launch with replacement parameters
    U-->>S: Process handle and optional exit watch
    S->>C: Signal tool supervision shutdown
    U->>C: Stop service and replace executable
    C-->>U: Restart under the new binary
```

## Concurrency And Deferral

There are two layers of concurrency protection:

1. The atomic update slot prevents duplicate deliveries from starting overlapping client updates.
2. Tool and package coordination prevents replacement while work that depends on the current client or installed tools is active.

`ToolRunManager::mark_client_update_pending` tells tool supervision that a client replacement is pending. After the updater is launched, `signal_shutdown` prevents new tool processes from starting during service shutdown.

The service checks for conflicts both during reservation and after downloading. The second check closes the race in which a tool operation or package upgrade begins while the client binary is being downloaded. In that case, the staged binary is removed and the request is deferred for redelivery.

## Early Updater Exit Handling

The normal updater path stops the service, replaces the executable, and allows the next boot to complete update handling. An updater that exits unsuccessfully while the current service remains alive indicates a failure before the replacement handoff completed.

When an exit watch is available, `watch_updater_exit` retains the update guard until the updater process exits. On an unsuccessful early exit, `handle_updater_early_exit`:

1. Removes the staged binary when it still exists.
2. Reads the persisted update state.
3. Creates a fallback state when the state is corrupt or unreadable.
4. Records `Failed` and an explanatory error if no terminal phase was already recorded.
5. Delegates failure completion to `UpdateHandlerService`.
6. Clears the client-update-pending marker.
7. Resumes tool supervision after the failed update.

A successful updater exit while the client remains alive is treated as unusual. The service leaves the state for the next boot because the updater may have completed work asynchronously or the process may be in an unexpected lifecycle state.

## Failure And Recovery Model

The service uses cleanup at each boundary where the update has not yet become externally committed:

| Failure Point | Cleanup Or Recovery |
| --- | --- |
| Duplicate update | Return an error and retain the existing update owner. |
| Tool or package conflict | Return an error for later redelivery. |
| Invalid version | Return an error without downloading. |
| Downgrade refusal | Clear the pending marker and return `Skipped`. |
| Download or extraction failure | Return an error and leave no staged handoff. |
| Staging write failure | Return an error before launch. |
| Staged version mismatch | Remove the staged binary and return an error. |
| State save failure | Remove the staged binary and return an error. |
| Launcher failure | Remove the staged binary and return an error. |
| Early updater failure | Remove the staged binary, record failure, clear pending state, and resume tools. |
| Update execution failure | Mark status failed, clear update state, and allow delivery retry. |

The state service, last-known-good service, and update handler work together to distinguish a failed pre-replacement attempt from a boot-time failure after replacement. This module handles the former and prepares the data required for the latter.

## Configuration And Environment Contracts

The implementation reads two update-policy constants from the client update configuration:

- `ALLOW_DOWNGRADE` controls whether the last-known-good comparison may reject older versions.
- `STAGED_VERSION_PROBE_TIMEOUT_SECS` bounds the staged-binary version probe.

The build environment supplies `OPENFRAME_VERSION`, which identifies the version of the currently running client for no-op detection.

The service also depends on platform services to provide the update staging directory, current executable path, service identity, updater launcher, and binary version inspection. These are runtime contracts rather than routes or externally exposed API endpoints.

## Operational Observability

The service emits structured tracing events for the major lifecycle boundaries, including:

- Update request receipt and update-slot acquisition.
- Duplicate or deferred requests.
- Version validation, downgrade refusal, and current-version skips.
- Current and target version information.
- Download, extraction, staging, and verification results.
- State-save and updater-launch failures.
- Early updater exits and recovery actions.
- Release and resumption of the update lock.

Operational investigation should correlate these events with the update state file, updater output transcript, client information status, and the delivery system's retry behavior. A failed update is intentionally surfaced to the delivery layer so a redelivered message can retry after transient download, process, or coordination failures.

## Design Invariants

The implementation preserves several important invariants:

- At most one live update owns the update slot in a client process.
- The running client is not replaced by a request for its own version.
- A clearly mismatched staged binary is never installed.
- The updater receives a persisted state file before it is launched.
- Tool supervision is stopped before service shutdown is requested.
- A conflict discovered during download causes deferral rather than unsafe replacement.
- Failure before replacement removes temporary artifacts and resumes normal tool supervision.
- Status-recording failures do not prevent the update attempt itself from proceeding.
- The update guard is released even when asynchronous work fails or returns early.

## Integration Boundaries

Services Openframe Client Update is one part of the broader OpenFrame client lifecycle. It relies on adjacent responsibilities for:

- Client metadata and update status persistence.
- Download configuration and archive extraction.
- Update state recovery and boot handling.
- Last-known-good promotion and rollback evidence.
- Tool execution locking and supervision.
- Platform-specific binary replacement and service management.

Those responsibilities should remain separate from this coordinator. Changes to message fields, update-state phases, updater parameters, staging paths, or delivery retry semantics should be reviewed together because they form the handoff contract across process boundaries.

## Source And Version Context

- Implementation source: [OpenFrame OSS Library `openframe_client_update_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/openframe_client_update_service.rs)
- Consumed runtime artifact: `openframe_agent_lib`, supplied by OpenFrame OSS Library at the tenant's pinned dependency version.
- Tenant service using the module: `openframe-client`.
- Tenant container image name: `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-client`.
