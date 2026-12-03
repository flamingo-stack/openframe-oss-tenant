# Update Handler Service

The Update Handler Service is the OpenFrame Client component responsible for reconciling an on-disk client-update state with the binary that is currently running. It runs during client startup and coordinates update verification, crash-loop protection, rollback launching, delivery-result settlement, version publication, and cleanup.

The implementation is supplied by the `openframe_agent_lib` Rust artifact from OpenFrame OSS Library and is used by this repository's OpenFrame Client. The documented source is [update_handler_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_handler_service.rs).

## Purpose And Responsibilities

Update Handler Service has five closely related responsibilities:

- **Startup reconciliation:** Loads persisted update state and determines whether the running binary represents a successful update, an incomplete update, or a failed update.
- **Boot-attempt accounting:** Counts unresolved boots while an updater is launched or verification is in progress. Once the configured crash-loop threshold is reached, it marks the update failed and can launch a reserve rollback on supported platforms.
- **Outcome reporting:** Settles pending `CLIENT_UPDATE` deliveries through the result store, including the error reason for failed updates and applied sequence recording for successful updates.
- **Post-update finalization:** Promotes the updated binary to the last-known-good anchor, removes pre-swap files, updates client bookkeeping, prunes updater transcripts, and clears state.
- **Installed-version publication:** Publishes the compiled OpenFrame Client version to the installed-agent message channel, retrying transient publication failures.

The service does not download or install the update itself. Those operations are performed by the updater and update-launching components. Update Handler Service evaluates the result after a restart and performs the durable bookkeeping that makes the result observable and recoverable.

## Architectural Position

Update Handler Service sits at the boundary between startup lifecycle management, persistent update state, platform-specific updater launching, and backend-facing result publication.

```mermaid
flowchart LR
    Startup["Client Startup"] --> Handler["Update Handler Service"]
    Handler --> State["Update State Service"]
    Handler --> Info["OpenFrame Client Info Service"]
    Handler --> Cleanup["Update Cleanup Service"]
    Handler --> Lkg["Last-Known-Good Service"]
    Handler --> Result["Result Store"]
    Handler --> Publisher["Installed Agent Message Publisher"]
    Handler --> Config["Agent Configuration Service"]
    Handler --> Launcher["Platform Updater Launcher"]
    Result --> Backend["Backend Delivery Tracking"]
    Publisher --> Messaging["Installed-Agent Message Channel"]
    Launcher --> Restart["Client Restart"]
    Restart --> Startup
```

### Runtime Dependency

The service is part of the OpenFrame Client implementation in the OpenFrame OSS Library. In this repository's ecosystem, the client consumes the `openframe_agent_lib` Cargo artifact at version `v0.0.5`. The service therefore executes inside the client process rather than as an independent tenant service.

## Core Collaborators

| Collaborator | Role In Update Handling |
| --- | --- |
| `UpdateStateService` | Loads, saves, reads, and clears the persisted `UpdateState`, including the target version, phase, boot attempts, and last error. |
| `OpenFrameClientInfoService` | Records the client version and exposes `Updated` or `Failed` update status. |
| `UpdateCleanupService` | Removes pre-swap files and cleans temporary update artifacts after either success or failure. |
| `LastKnownGoodService` | Promotes a verified binary, provides rollback paths and boot-marker paths, and prunes updater transcripts. |
| `InstalledAgentMessagePublisher` | Publishes the running `openframe-client` version after startup. |
| `AgentConfigurationService` | Resolves the machine identifier used for delivery-sequence recording and installed-version publication. |
| `ResultStore` | Settles deliveries waiting for a restart and records successful applied sequences. |
| Platform updater launcher | Starts a reserve rollback on Windows and macOS when the crash-loop guard determines that an update cannot become healthy. |

## Lifecycle And State Model

The service consumes update states rather than creating the update transaction. The relevant phases are interpreted as follows:

- `UpdaterLaunched` and `Verifying` mean that an update is still expected to become the running version after a restart.
- Any other phase is treated as failed when the running version does not equal the target version.
- A target version equal to the compile-time `OPENFRAME_VERSION` is considered already resolved for crash-loop accounting.

```mermaid
stateDiagram-v2
    [*] --> NoState
    NoState --> Interrupted: Startup has no persisted state
    NoState --> Evaluating: Persisted state found
    Evaluating --> Success: Running version equals target
    Evaluating --> AwaitingVerification: Phase is UpdaterLaunched or Verifying
    Evaluating --> Failed: Other phase and versions differ
    AwaitingVerification --> BootCounted: Boot attempt below threshold
    AwaitingVerification --> CrashLoopFailure: Boot threshold reached
    BootCounted --> AwaitingVerification: State saved for next boot
    CrashLoopFailure --> RollbackLaunch: Windows or macOS
    CrashLoopFailure --> Failed: Other platform
    Success --> Finalized
    Failed --> Finalized
    Interrupted --> Finalized
    Finalized --> [*]
    RollbackLaunch --> Finalized
```

## Startup Reconciliation

### `handle_pending_update`

`handle_pending_update` is the primary startup reconciliation entry point.

1. It loads the persisted update state.
2. If no state exists, it settles a pending client-update delivery as failed with the message `interrupted by agent restart before the updater started`. This handles an update request that was interrupted before the updater could persist usable state.
3. If state exists, it logs the target version, phase, and boot-attempt count.
4. It compares the target version with the compile-time `OPENFRAME_VERSION`.
5. If the versions match, it invokes the success path.
6. If they differ and the phase is `UpdaterLaunched` or `Verifying`, it preserves the state for a later boot.
7. If they differ and the phase is anything else, it invokes the failure path.

The service intentionally does not declare an update successful merely because the updater launched. Success requires the running executable to report the target version.

## Boot Attempts And Crash-Loop Protection

### `record_boot_attempt`

`record_boot_attempt` protects the client from repeatedly booting an unverified update:

- With no persisted state, it returns successfully without changing anything.
- With a phase other than `UpdaterLaunched` or `Verifying`, it does not count the boot.
- If the target equals `OPENFRAME_VERSION`, it skips crash-loop accounting because the target is already running.
- If `boot_attempts` has reached `CRASH_LOOP_MAX_BOOT_ATTEMPTS`, it marks the update failed and attempts a reserve rollback.
- Otherwise, it increments `boot_attempts`, saves the state, and leaves the update pending for the next startup.

The threshold comparison occurs before incrementing the counter. Consequently, the configured constant defines the maximum number of unresolved attempts tolerated by the guard as represented in persisted state.

### Reserve Rollback

`launch_reserve_rollback` is private and is invoked only by the crash-loop path. Reserve rollback is currently attempted on Windows and macOS. It constructs `UpdaterParams` with:

- an empty `binary_path`, because the operation is rollback-only;
- the current executable as `target_exe`;
- the full service name;
- the update-state path;
- the failed target version;
- the last-known-good boot-marker path;
- the reserved last-known-good executable path;
- a new rollback transcript path; and
- `rollback_only` set to `true`.

On other platforms, the service logs that reserve rollback is not implemented and does not attempt to launch it. Failure to resolve the current executable or failure to launch the updater is logged without replacing the original update error.

## Successful Update Flow

An update succeeds when the persisted target version equals the running `OPENFRAME_VERSION`. The success path performs best-effort external bookkeeping while preserving critical state-service errors for the caller.

```mermaid
sequenceDiagram
    participant Boot as Client Startup
    participant Handler as Update Handler Service
    participant State as Update State Service
    participant Lkg as Last-Known-Good Service
    participant Info as Client Info Service
    participant Result as Result Store
    participant Cleanup as Update Cleanup Service

    Boot->>Handler: handle_pending_update()
    Handler->>State: load()
    State-->>Handler: target matches running version
    Handler->>Lkg: promote(target version)
    Handler->>Cleanup: remove pre-swap copy
    Handler->>Info: update version and mark Updated
    Handler->>Result: settle awaiting restart as Done
    Handler->>Result: record applied sequences
    Handler->>Cleanup: cleanup all update artifacts
    Handler->>Lkg: prune updater transcripts
    Handler->>State: clear()
    Handler-->>Boot: success
```

The success sequence is:

1. Promote the target version as the last-known-good anchor. If promotion fails, the previous anchor is retained and processing continues.
2. Remove the pre-swap copy.
3. Update the stored client version.
4. Set client update status to `Updated` for the target version.
5. Settle waiting client-update deliveries as `Done`.
6. For each settled delivery with a sequence, record that sequence as applied for the machine.
7. Run general update cleanup.
8. Retain only `UPDATER_TRANSCRIPTS_KEPT` updater transcripts.
9. Clear the persisted update state.

Failures in client-info updates, delivery reporting, cleanup, or transcript pruning are logged as warnings. Failure to clear the update state is returned from the success handler, because leaving completed state behind could cause repeated reconciliation.

## Failed Update Flow

`handle_failure` is used for an explicitly failed state and for a state whose phase is not valid for continued verification.

```mermaid
flowchart TD
    Start["Failed or invalid update state"] --> Log["Log target, phase, and last error"]
    Log --> Status["Set client status to Failed"]
    Status --> Delivery["Settle awaiting client-update delivery as Failed"]
    Delivery --> Cleanup["Clean update artifacts"]
    Cleanup --> Transcripts["Prune updater transcripts"]
    Transcripts --> Clear["Clear persisted update state"]
    Clear --> Done["Failure handling complete"]
```

The failure reason is taken from `UpdateState.last_error` when available. Otherwise, the service constructs a reason from the target version and phase. It then:

- marks client update status as `Failed`;
- settles the waiting delivery as failed with the selected reason;
- cleans update artifacts;
- prunes updater transcripts; and
- clears persisted update state.

As with success handling, client-info and delivery-reporting errors are logged rather than replacing the primary failure. Clearing the state remains a returned error.

## Delivery Result Settlement

`report_delivery` settles only deliveries waiting for the client restart associated with this update. Legacy updates without a matching delivery are harmless because the result store returns an empty set.

The settlement behavior is:

- `Done` is used for a successful version match.
- `Failed` is used for an interrupted, invalid, or failed update.
- A failed result carries the state error or a generated fallback reason.
- If settlement cannot be queued, the service logs that the backend will close the delivery on timeout.
- Successful settlements with no sequence require no further action.
- Successful settlements with a sequence are recorded through `record_applied_sequence` using the configured machine identifier.
- Failed results are not recorded as applied sequences.

This makes delivery reporting durable across the restart that completes the update while avoiding false-positive application records.

## Running-Version Publication

### `publish_running_version`

After startup, `publish_running_version` publishes the compile-time `OPENFRAME_VERSION` as an installed asset named `openframe-client`.

The method first resolves the machine identifier. If that succeeds, it attempts publication up to five times. Failed attempts before the final attempt wait one second before retrying. A missing machine identifier or five consecutive publication failures are logged and do not cause the method to return an error because the method has no result value.

```mermaid
flowchart LR
    Start["Startup"] --> Machine["Resolve machine identifier"]
    Machine -->|"Unavailable"| Log["Log warning and stop"]
    Machine -->|"Available"| Attempt["Publish running version"]
    Attempt -->|"Success"| Complete["Log success"]
    Attempt -->|"Failure and attempts remain"| Wait["Wait one second"]
    Wait --> Attempt
    Attempt -->|"Failure after five attempts"| Exhausted["Log final warning"]
```

## Error Handling And Durability

Update Handler Service distinguishes between errors that should stop state reconciliation and errors that should be logged while reconciliation continues.

### Returned Errors

The following operations can cause a handler method to return an error:

- loading update state;
- saving an incremented boot-attempt count;
- clearing update state; and
- errors propagated by the surrounding asynchronous service operations where the method uses `?`.

### Logged And Continued Errors

The service logs and continues when it cannot:

- promote the last-known-good anchor;
- update client version bookkeeping;
- set client update status;
- settle or queue a delivery result;
- resolve the machine identifier for applied-sequence recording;
- record an applied sequence;
- clean update artifacts;
- prune transcripts; or
- publish the running version after retries.

This policy favors recovery on the next startup and prevents secondary reporting failures from hiding the primary update outcome.

## Configuration And Persistent Data

The service relies on compile-time and persisted values rather than a separate runtime configuration surface.

| Value | Source | Use |
| --- | --- | --- |
| `OPENFRAME_VERSION` | Compile-time environment value | Determines whether the running binary matches the requested target. |
| `CRASH_LOOP_MAX_BOOT_ATTEMPTS` | Update configuration | Limits unresolved boots before failure handling and reserve rollback. |
| `UPDATER_TRANSCRIPTS_KEPT` | Update configuration | Controls how many updater transcripts remain after reconciliation. |
| `UpdateState.target_version` | Persisted update state | Identifies the version being verified. |
| `UpdateState.phase` | Persisted update state | Determines whether verification may continue. |
| `UpdateState.boot_attempts` | Persisted update state | Tracks unresolved startup attempts. |
| `UpdateState.last_error` | Persisted update state | Supplies the failure reason when available. |
| Machine identifier | Agent configuration | Associates delivery sequences and installed-version messages with a device. |

## Operational Observability

The service emits structured and human-readable tracing messages for the major transitions:

- state discovery and phase inspection;
- version matches and successful completion;
- unresolved boot attempts;
- crash-loop detection;
- rollback launch or launch failure;
- update status and delivery-reporting failures;
- cleanup and transcript-retention problems; and
- installed-version publication retries.

For an update that does not complete, the updater transcript in the client logs directory is the primary diagnostic artifact when `last_error` is absent or insufficient. The service retains only the configured number of transcripts after reconciliation.

## Platform Behavior

The core reconciliation logic is cross-platform, while reserve rollback is platform-gated:

- **Windows:** Reserve rollback can be launched through the platform updater launcher.
- **macOS:** Reserve rollback can be launched through the platform updater launcher.
- **Other platforms:** The crash-loop guard still marks the update failed and cleans state, but logs that reserve rollback is not implemented.

The handler delegates platform-specific executable replacement and restart mechanics to the updater launcher rather than embedding those operations in the service.

## Integration Considerations

When changing Update Handler Service, maintain these invariants:

1. Do not treat `UpdaterLaunched` as success; verify that the running version equals the target.
2. Preserve update state until the outcome is known or failure handling has completed.
3. Do not record failed delivery sequences as applied.
4. Keep last-known-good promotion separate from status reporting so a promotion error does not falsely report a successful anchor.
5. Retain enough updater transcripts to diagnose failures, subject to `UPDATER_TRANSCRIPTS_KEPT`.
6. Keep rollback-only launcher parameters distinct from normal update parameters.
7. Treat delivery and notification failures as secondary errors unless the durable state transition itself cannot be completed.

## Summary

Update Handler Service is the post-restart control point for OpenFrame Client updates. It compares persisted intent with the running binary, guards against crash loops, launches reserve rollback where supported, settles update deliveries, publishes the installed version, and finalizes or clears update artifacts. Its design combines durable state transitions with best-effort observability so that a failed notification or cleanup operation does not obscure the actual update result.
