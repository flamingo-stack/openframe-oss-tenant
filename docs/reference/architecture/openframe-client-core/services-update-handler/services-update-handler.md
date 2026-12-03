# Services Update Handler

The Services Update Handler module is the boot-time coordinator for OpenFrame Client self-updates. It runs inside the Rust client supplied by the `openframe_agent_lib` artifact and reconciles persisted updater state with the binary that is currently running.

The handler has three primary responsibilities:

- Detect whether an update completed, remains unresolved, or failed.
- Protect the client from repeated crash loops by counting unresolved boots and launching a reserve rollback when supported.
- Finalize update bookkeeping, delivery results, cleanup, and the published installed-agent version.

The implementation is supplied by the OpenFrame OSS Library at [update_handler_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_handler_service.rs). This repository runs that client as part of the `openframe-client` service and consumes the library at the pinned `openframe_agent_lib` version `v0.0.5`.

## Role In The Client

The Services Update Handler operates after a client restart or updater launch. The updater writes an `UpdateState` record before or during replacement, and the restarted client uses that record to decide what happened. The handler compares the persisted target version with the compile-time `OPENFRAME_VERSION` value of the running binary.

A matching version is treated as success. A non-matching version is retained for another boot when the state indicates that the updater was launched or verification is in progress. Other unresolved phases are treated as failures. Missing state means the client restarted before the updater was launched, which is reported as an interrupted update rather than as a stateful updater failure.

```mermaid
flowchart LR
    Updater["Updater"] --> State["Persisted Update State"]
    State --> Handler["Services Update Handler"]
    Handler --> Running["Running Client Binary"]
    Handler --> Success["Success Processing"]
    Handler --> Failure["Failure Processing"]
    Handler --> Pending["Pending Verification"]
    Success --> Cleanup["Cleanup and Bookkeeping"]
    Failure --> Cleanup
    Pending --> NextBoot["Next Client Boot"]
```

## Main Components

### UpdateHandlerService

`UpdateHandlerService` is a cloneable service object containing the collaborators required to process update state:

- `UpdateStateService` loads, saves, clears, and locates the persisted update state.
- `OpenFrameClientInfoService` stores the client version and update status exposed to the rest of the client.
- `UpdateCleanupService` removes swap copies and temporary update artifacts.
- `LastKnownGoodService` promotes a verified binary, provides rollback paths, and prunes updater transcripts.
- `InstalledAgentMessagePublisher` publishes the running client version through the messaging layer.
- `AgentConfigurationService` supplies the machine identifier used for delivery settlement and version publication.
- `ResultStore` settles update deliveries that are waiting for a restart and records successfully applied sequences.

The constructor, `new`, only assembles these dependencies. It does not load state or perform side effects.

### Update State And Phases

The handler consumes `UpdateState` and branches on its `UpdatePhase`. The important phases for boot reconciliation are:

- `UpdaterLaunched`: the updater was started, but the target binary has not yet been verified.
- `Verifying`: the client is still in the post-update verification window.
- Any other phase: the state is not a valid pending verification state and is handled as a failure unless the running version already matches the target.

The state also contains the target version, boot-attempt count, and an optional last error. The target version is compared with the compile-time `OPENFRAME_VERSION`, not with a value fetched from the network.

### Delivery Result Integration

`report_delivery` settles `CLIENT_UPDATE_DELIVERY_TYPE` entries that are waiting for a restart. It queues either `Done` or `Failed` with an optional error message. For successful settlements, it also records each delivery sequence against the configured machine identifier so the backend can recognize the applied client update.

A delivery-store failure is logged and does not abort the update reconciliation path. The backend is expected to close an unreported delivery on timeout.

## Lifecycle And Control Flow

The normal lifecycle is divided into boot accounting, pending-update handling, outcome processing, and version publication.

```mermaid
flowchart TD
    Boot["Client Boot"] --> Record["record_boot_attempt"]
    Record --> LoadState["Load Update State"]
    LoadState --> NoState["No State"]
    LoadState --> ActiveState["Updater Launched or Verifying"]
    LoadState --> OtherState["Other Phase"]
    NoState --> Interrupted["Report Interrupted Before Launch"]
    ActiveState --> Compare["Compare Target With Running Version"]
    OtherState --> HandlePending["handle_pending_update"]
    Compare --> Attempts["Increment Boot Attempts"]
    Attempts --> Guard["Crash Loop Threshold Reached?"]
    Guard -->|"No"| Save["Save Updated Attempt Count"]
    Guard -->|"Yes"| Fail["Mark Update Failed"]
    Fail --> Rollback["Launch Reserve Rollback When Supported"]
    Save --> HandlePending
    Interrupted --> Publish["publish_running_version"]
    HandlePending --> LoadAgain["Load State Again"]
    LoadAgain --> Missing["Missing State"]
    LoadAgain --> VersionMatch["Running Version Matches Target"]
    LoadAgain --> VersionDiffers["Running Version Differs"]
    Missing --> Interrupted
    VersionMatch --> Success["Handle Success"]
    VersionDiffers --> PhaseCheck["Pending Verification Phase?"]
    PhaseCheck -->|"Yes"| Retain["Keep State for Next Boot"]
    PhaseCheck -->|"No"| FailPending["Handle Failure"]
    Success --> Publish
    FailPending --> Publish
    Retain --> Publish
```

## Boot Attempt Accounting

`record_boot_attempt` protects against an update that repeatedly leaves the machine unable to reach a verified state.

1. The service loads persisted update state.
2. If no state exists, it returns successfully without accounting for a crash loop.
3. If the phase is not `UpdaterLaunched` or `Verifying`, it returns without changing state.
4. If the target version already equals the running `OPENFRAME_VERSION`, it skips crash-loop accounting because the update is effectively present.
5. If `boot_attempts` has reached `CRASH_LOOP_MAX_BOOT_ATTEMPTS`, the handler marks the update failed and attempts a reserve rollback.
6. Otherwise, it increments `boot_attempts`, persists the state, and allows normal pending-update handling to continue.

The threshold check occurs before incrementing the counter. Consequently, reaching the configured maximum on a subsequent boot triggers failure handling rather than another persisted attempt.

### Reserve Rollback

Reserve rollback is only attempted on Windows and macOS. The handler constructs `UpdaterParams` with:

- An empty updater binary path, because this is a rollback launch rather than a normal downloaded update.
- The current executable as the target executable.
- The full client service name.
- The persisted update-state path.
- The unresolved target version.
- The last-known-good boot marker and reserve path.
- A new rollback transcript path.
- `rollback_only` set to true.

Linux and other unsupported platforms log that reserve rollback is not implemented. Failures to resolve the current executable or launch the updater are logged and do not replace the already recorded update failure.

## Pending Update Resolution

`handle_pending_update` loads state and makes the main outcome decision.

### Missing State

When no update state exists, the handler settles a waiting client-update delivery as failed with the message that the client was interrupted by an agent restart before the updater started. It then returns successfully because there is no state record to process.

### Successful Update

When the running version equals the target version, `handle_success` performs the following operations:

1. Promotes the target version through `LastKnownGoodService`.
2. Removes the pre-swap executable copy.
3. Updates the stored client version.
4. Sets the client update status to `Updated` with the target version.
5. Settles waiting client-update deliveries as `Done`.
6. Records successfully applied delivery sequences when available.
7. Removes remaining update artifacts.
8. Prunes old updater transcripts according to `UPDATER_TRANSCRIPTS_KEPT`.
9. Clears persisted update state.

Several bookkeeping operations are best effort. Failure to promote the last-known-good anchor, update client information, or set the status is logged while the rest of the success path continues. State clearing remains part of the returned result and can still propagate an error.

### Still Pending

When the running version differs from the target and the phase is `UpdaterLaunched` or `Verifying`, the handler keeps the state and returns. This allows a later boot to continue crash-loop accounting and verification.

### Failed Update

For all other unresolved phases, `handle_failure` marks the update as failed. It chooses the persisted `last_error` when available, otherwise it builds a phase-specific fallback message. It then:

- Sets client update status to `Failed`.
- Settles waiting client-update deliveries as `Failed` with the failure reason.
- Cleans update artifacts.
- Prunes old updater transcripts.
- Clears persisted update state.

As with success handling, status publication and delivery settlement are logged when they fail, while cleanup and state clearing remain part of the main failure path.

```mermaid
sequenceDiagram
    participant Client as "Client Boot"
    participant Handler as "Services Update Handler"
    participant State as "Update State Service"
    participant Info as "Client Info Service"
    participant Lkg as "Last Known Good Service"
    participant Store as "Result Store"
    participant Cleanup as "Update Cleanup Service"

    Client->>Handler: handle_pending_update
    Handler->>State: load state
    State-->>Handler: target, phase, attempts
    alt running version matches target
        Handler->>Lkg: promote target
        Handler->>Info: update version and status
        Handler->>Store: settle delivery as Done
        Handler->>Cleanup: remove update artifacts
        Handler->>State: clear state
    else pending verification phase
        Handler-->>Client: retain state for next boot
    else failed phase
        Handler->>Info: set status Failed
        Handler->>Store: settle delivery as Failed
        Handler->>Cleanup: remove update artifacts
        Handler->>State: clear state
    end
```

## Running Version Publication

`publish_running_version` announces the currently running `openframe-client` version through `InstalledAgentMessagePublisher`.

The service first obtains the machine identifier from `AgentConfigurationService`. If that lookup fails, it logs the error and does not publish. Otherwise it publishes the fixed agent name `openframe-client` and the compile-time version. Publication is retried up to five times, with a one-second delay between failed attempts. A final failure is logged without failing the caller because this notification is informational and should not prevent the client from running.

```mermaid
flowchart TD
    Start["Publish Running Version"] --> Machine["Resolve Machine ID"]
    Machine -->|"Failure"| LogMachine["Log and Return"]
    Machine -->|"Success"| Attempt["Publish NATS Notification"]
    Attempt -->|"Success"| Done["Return"]
    Attempt -->|"Failure and Attempts Remain"| Delay["Wait One Second"]
    Delay --> Attempt
    Attempt -->|"Failure After Five Attempts"| LogPublish["Log Final Failure and Return"]
```

## Error Handling And Durability

The module deliberately separates critical state transitions from best-effort notifications:

- Loading and saving update state return errors to the caller.
- Clearing update state returns an error after success or failure processing.
- Delivery settlement, client-status updates, version publication, and last-known-good promotion are logged when unsuccessful so that one auxiliary failure does not prevent cleanup.
- Cleanup and transcript pruning are awaited before state is cleared.
- The result store records successful delivery sequences only after a `Done` settlement and only for deliveries that contain a sequence.

This design prevents stale update state from being silently discarded while keeping telemetry and backend acknowledgements from blocking local recovery.

## Dependencies And Collaboration Boundaries

The Services Update Handler does not download binaries, perform executable replacement, or manage operating-system services directly. Those responsibilities belong to adjacent client services in the same `openframe_agent_lib` client assembly:

- Update launching is delegated to the platform updater launcher.
- Persistent update state is owned by the update-state service.
- Last-known-good and rollback artifacts are owned by the last-known-good service.
- Temporary files and swap copies are owned by the update-cleanup service.
- Client-facing version and status bookkeeping is owned by the OpenFrame client information service.
- Backend delivery acknowledgements are owned by the result store.
- Installed-agent notifications are owned by the installed-agent message publisher.

The handler therefore acts as an orchestration boundary: it makes the update decision and sequences the collaborators, while each collaborator owns its storage, platform, or messaging details.

## Configuration And Constants

The behavior depends on constants and environment values supplied by the client library:

- `OPENFRAME_VERSION` identifies the binary currently running.
- `CRASH_LOOP_MAX_BOOT_ATTEMPTS` limits unresolved boots before failure handling and reserve rollback.
- `UPDATER_TRANSCRIPTS_KEPT` controls how many updater transcripts remain after reconciliation.
- `CLIENT_UPDATE_DELIVERY_TYPE` identifies deliveries waiting for the client restart outcome.
- `FULL_SERVICE_NAME` is used when constructing a reserve rollback launch.

The module does not expose a separate configuration file or command-line interface. These values are consumed through the services and compile-time configuration assembled by the OpenFrame Client.

## Operational Scenarios

### Update Completes Normally

The updater records a target version, the client restarts into that version, and `handle_pending_update` observes a version match. The handler promotes the binary as last-known-good, reports `Done`, cleans temporary files, prunes transcripts, and clears the state record.

### Update Requires Another Boot

The client starts with a version different from the target while the state is `UpdaterLaunched` or `Verifying`. The handler retains the record. On the next boot, `record_boot_attempt` increments the counter and the verification decision is retried.

### Update Enters A Crash Loop

After the configured number of unresolved boots, the handler records failure, settles the pending delivery as failed, cleans state, and launches a reserve rollback on supported platforms. The rollback launch itself is best effort and is separately logged.

### Restart Occurs Before Updater Launch

If the update state is absent when the handler checks it, the service reports an interrupted-before-launch failure for any waiting client-update delivery. No rollback is attempted because there is no persisted updater transaction to recover.

### Version Notification Is Temporarily Unavailable

If the installed-agent notification cannot be sent, the service retries five times. The client remains operational even if all attempts fail; a warning records the loss of the notification.

## Source And Maintenance Notes

The implementation documented here is maintained in the OpenFrame OSS Library rather than duplicated in this repository. When changing update reconciliation behavior, review the source file and the collaborating services together, especially the state phases, delivery ledger semantics, updater launcher parameters, and last-known-good paths.
