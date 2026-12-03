# Update Handler Service

The Update Handler Service is the OpenFrame client component responsible for reconciling client-update state across process restarts. It runs in the Rust client supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library, pinned by this repository to version `7.0.11`.

The service determines whether a staged client update succeeded, failed, or still needs verification. It records boot attempts, protects against crash loops, promotes a successful binary to the last-known-good position, cleans up update artifacts, settles pending delivery results, and publishes the version of the running client.

## Purpose and Scope

An OpenFrame client update is not complete when an updater writes a new binary. The new process must boot and report that it is running the requested version. The Update Handler Service supplies this post-restart reconciliation step.

Its responsibilities are:

- Load and interpret persisted `UpdateState` records.
- Track boot attempts while an update is in the `UpdaterLaunched` or `Verifying` phase.
- Detect when the running binary matches the requested target version.
- Mark a completed update as successful and promote its last-known-good binary.
- Mark an incomplete or invalid update as failed.
- Settle the pending client-update delivery in the local result store.
- Record the applied delivery sequence after a successful update.
- Remove temporary update files and prune old updater transcripts.
- Launch a reserve rollback on supported desktop platforms after a crash-loop threshold is reached.
- Publish the running client version through the installed-agent message publisher.

The implementation is provided by [`update_handler_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_handler_service.rs).

## Runtime Context

The service is part of the `openframe-client-core` module assembled from OpenFrame OSS Library. This repository runs that client as one of its published service images, but the update reconciliation logic itself executes locally on the client host rather than in a server-side OpenFrame service.

The service collaborates with these client subsystems:

| Dependency | Role in update handling |
| --- | --- |
| `UpdateStateService` | Persists and loads the update phase, target version, boot attempts, and error information. |
| `OpenFrameClientInfoService` | Stores the installed version and exposes the user-visible update status. |
| `UpdateCleanupService` | Removes pre-swap binaries and other temporary update artifacts. |
| `LastKnownGoodService` | Promotes a verified binary, supplies rollback paths, and prunes updater transcripts. |
| `InstalledAgentMessagePublisher` | Publishes the running client version to the messaging system. |
| `AgentConfigurationService` | Resolves the machine identifier and configuration values. |
| `ResultStore` | Settles client-update deliveries waiting for a restart and records successful delivery sequences. |
| Platform updater launcher | Starts a reserve rollback when the crash-loop guard is tripped. |

## Architecture Overview

```mermaid
flowchart LR
    StateService["Update State Service"] --> Handler["Update Handler Service"]
    ClientInfo["Client Info Service"] --> Handler
    Cleanup["Update Cleanup Service"] --> Handler
    LastGood["Last-Known-Good Service"] --> Handler
    Config["Agent Configuration Service"] --> Handler
    ResultStore["Result Store"] --> Handler
    Handler --> Publisher["Installed-Agent Publisher"]
    Handler --> Launcher["Platform Updater Launcher"]
    Handler --> ClientInfo
    Handler --> Cleanup
    Handler --> LastGood
    Handler --> ResultStore
```

`UpdateHandlerService` is a lightweight orchestration layer. It does not download update assets or replace the executable itself. Those operations belong to the updater and update-launching components. The handler evaluates the persisted outcome after the client starts again and coordinates the durable bookkeeping that follows.

## Main Data Model

The handler consumes `UpdateState`, whose relevant fields are visible through the service behavior:

- `target_version`: the version the updater was expected to install.
- `phase`: the stage at which the update was persisted, especially `UpdaterLaunched` and `Verifying`.
- `boot_attempts`: the number of starts that have occurred while the target remains unresolved.
- `last_error`: the updater-provided failure reason, when available.

The currently running version is compiled into the client as `OPENFRAME_VERSION`. Version equality is the primary success condition: when the running version equals `target_version`, the update is considered complete.

The service uses `ClientUpdateStatus` for client bookkeeping and `DeliveryResult` for delivery settlement. Successful client-update deliveries are identified with `CLIENT_UPDATE_DELIVERY_TYPE`.

## Update Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NoState
    NoState --> Interrupted: handle_pending_update
    NoState --> NoState: record_boot_attempt
    [*] --> Pending
    Pending --> Verifying: target differs from running version
    Pending --> Succeeded: target equals running version
    Verifying --> Verifying: boot attempt below limit
    Verifying --> Failed: unsupported or terminal phase
    Verifying --> Rollback: boot attempt limit reached
    Succeeded --> Cleaned
    Failed --> Cleaned
    Rollback --> Cleaned
    Cleaned --> [*]
    Interrupted --> [*]
```

The state diagram describes the handler's reconciliation model rather than the complete updater implementation. A pending state can survive multiple process starts. The handler leaves unresolved `UpdaterLaunched` and `Verifying` records in place so the next boot can account for another attempt.

## Construction and Dependencies

`UpdateHandlerService::new` receives all collaborators explicitly and stores them in a cloneable service value. The constructor accepts:

- `UpdateStateService`
- `OpenFrameClientInfoService`
- `UpdateCleanupService`
- `LastKnownGoodService`
- `InstalledAgentMessagePublisher`
- `AgentConfigurationService`
- An `Arc<ResultStore>`

This dependency-injection shape keeps update policy in the handler while allowing persistence, cleanup, messaging, and platform behavior to remain in their respective services.

## Boot Attempt Accounting

`record_boot_attempt` performs crash-loop accounting after a restart:

1. Load the persisted update state.
2. Return successfully when no state exists.
3. Ignore states outside `UpdaterLaunched` and `Verifying`.
4. Ignore a state whose target equals the compiled running version, because it is no longer an unresolved update.
5. If `boot_attempts` has reached `CRASH_LOOP_MAX_BOOT_ATTEMPTS`, treat the update as failed and request a reserve rollback.
6. Otherwise increment `boot_attempts` and persist the updated state.

The threshold comparison occurs before incrementing. Therefore, the handler first records the allowed attempts, then treats the next unresolved boot as a crash-loop failure according to the configured limit.

A target that already equals `OPENFRAME_VERSION` is deliberately excluded from crash-loop accounting. This avoids repeatedly penalizing a state record that points at the binary already running.

## Pending Update Reconciliation

`handle_pending_update` is the central post-start decision point.

```mermaid
flowchart TD
    Start["Load persisted update state"] --> HasState{{"State exists?"}}
    HasState -->|"No"| Interrupted["Report interrupted-before-launch failure"]
    HasState -->|"Yes"| Compare["Compare target version with running version"]
    Compare -->|"Equal"| Success["Handle successful update"]
    Compare -->|"Different"| Phase["Inspect update phase"]
    Phase -->|"UpdaterLaunched or Verifying"| Keep["Keep state for next boot"]
    Phase -->|"Other phase"| Failure["Handle failed update"]
```

When there is no persisted state, the handler assumes the process restarted before the updater could launch. It attempts to settle the waiting delivery with the explicit error text `interrupted by agent restart before the updater started` and then returns without failing the service call.

When state exists, the handler compares `target_version` with `OPENFRAME_VERSION`:

- Equal versions invoke the success path.
- Different versions in `UpdaterLaunched` or `Verifying` remain pending for a later boot.
- Different versions in any other phase invoke the failure path.

## Successful Update Path

`handle_success` performs the following operations:

1. Log that the running binary matches the target.
2. Ask `LastKnownGoodService` to promote the target version. A promotion failure is logged, but does not abort the rest of success processing; the previous anchor is retained.
3. Remove the pre-swap executable copy.
4. Update the stored client version.
5. Set client update status to `Updated` with the target version.
6. Settle the pending client-update delivery as `Done`.
7. Run broad update cleanup.
8. Retain only the configured number of updater transcripts.
9. Clear the persisted update state.

Bookkeeping and cleanup failures from the client-info and last-known-good operations are logged as warnings so that a non-essential bookkeeping problem does not prevent the state from being finalized. Clearing the update state remains part of the returned result and can cause the operation to report an error if state removal fails.

## Failed Update Path

`handle_failure` is public so that crash-loop detection and ordinary phase reconciliation can share the same failure behavior.

The failure path:

1. Logs the target, phase, and recorded error, or a fallback explanation when no error was recorded.
2. Sets client update status to `Failed` with the target version.
3. Settles the pending client-update delivery as `Failed` with the recorded or synthesized reason.
4. Cleans temporary update artifacts.
5. Prunes old updater transcripts.
6. Clears the persisted update state.

Failures while setting client status or settling the delivery are logged and do not prevent cleanup and state clearing from proceeding. The updater transcript remains the primary diagnostic source when `last_error` is absent.

## Crash-Loop Protection and Reserve Rollback

When unresolved boot attempts reach `CRASH_LOOP_MAX_BOOT_ATTEMPTS`, `record_boot_attempt` calls `handle_failure` and then invokes the private reserve-rollback flow.

Reserve rollback is currently launched only on Windows and macOS. On other platforms the service logs that reserve rollback is not implemented and returns. On supported platforms it constructs `UpdaterParams` with:

- The current executable as the rollback target.
- The service name from `FULL_SERVICE_NAME`.
- The persisted update-state path.
- The target version that failed verification.
- The last-known-good boot marker.
- The reserved last-known-good binary path.
- A new rollback transcript path.
- `rollback_only` set to `true`.

The launcher is invoked asynchronously. A launch failure is logged rather than returned from `record_boot_attempt`, because the update has already been classified as failed and the service cannot guarantee that a rollback process will start.

```mermaid
sequenceDiagram
    participant Client as "Client Startup"
    participant Handler as "Update Handler Service"
    participant State as "Update State Service"
    participant Lkg as "Last-Known-Good Service"
    participant Launcher as "Updater Launcher"

    Client->>Handler: record_boot_attempt
    Handler->>State: load state
    State-->>Handler: unresolved update
    Handler->>State: save incremented boot attempt
    Client->>Handler: record_boot_attempt
    Handler->>State: load state at threshold
    Handler->>Handler: handle_failure
    Handler->>Lkg: resolve rollback paths
    Handler->>Launcher: launch reserve rollback
    Launcher-->>Client: restart for rollback
```

## Delivery Settlement

`report_delivery` settles deliveries of type `CLIENT_UPDATE_DELIVERY_TYPE` that are waiting for the client restart. It delegates to `ResultStore::delivery_settle_awaiting_restart`.

If settlement fails, the handler logs that the backend will close the delivery on timeout. If no deliveries were settled, it stops. For a successful result, it additionally:

1. Resolves the machine identifier through `AgentConfigurationService`.
2. Iterates over settled deliveries.
3. Skips deliveries without a sequence.
4. Records each applied sequence through `ResultStore::record_applied_sequence`.

Applied-sequence recording is intentionally limited to `Done` results. Failed and interrupted deliveries are settled but are not recorded as applied updates.

## Running-Version Publication

`publish_running_version` announces the compiled client version through `InstalledAgentMessagePublisher`.

The method first resolves the machine identifier. It then publishes an `openframe-client` record containing the machine identifier and `OPENFRAME_VERSION`. Publication is retried up to five times, with a one-second delay between unsuccessful attempts. A missing machine identifier or five failed publication attempts produce warnings and do not panic or return a result.

This publication is separate from client-update delivery settlement: settlement confirms a particular update request, while the installed-agent publication reports the version currently running on the machine.

## Error Handling and Durability

The service follows a deliberate error-handling policy:

- State loading, state saving, and state clearing are returned as `Result` values because they control reconciliation correctness.
- Messaging, status bookkeeping, last-known-good promotion, cleanup, transcript pruning, and rollback launch failures are generally logged and allowed to degrade independently.
- Missing update state is treated as an interrupted pre-launch update rather than as a fatal service error.
- Update state is cleared after success or failure so stale records do not trigger repeated reconciliation.
- Last-known-good promotion is attempted before cleanup, preserving a recovery anchor if promotion fails.

The result is a restart-tolerant workflow: a client can restart during an update, retain enough state to decide what happened, and either continue verification, finalize success, or fail safely with diagnostics.

## Operational Observability

The service emits structured or formatted tracing messages for:

- Loaded update state and its phase.
- Boot-attempt increments and crash-loop detection.
- Success and failure decisions.
- Last-known-good promotion failures.
- Client-info update failures.
- Delivery settlement and applied-sequence recording.
- Cleanup and transcript-retention stages.
- Reserve rollback support and launch failures.
- Running-version publication retries.

For an unresolved or failed update, operators should inspect the updater transcript in the client logs directory, especially when `last_error` is not present in `UpdateState`.

## Public API Summary

| Component | Behavior |
| --- | --- |
| `UpdateHandlerService::new` | Builds the handler from update, state, messaging, configuration, and result-store collaborators. |
| `record_boot_attempt` | Accounts for an unresolved update after startup and triggers failure or rollback when the crash-loop threshold is reached. |
| `handle_pending_update` | Reconciles persisted state against the running binary version. |
| `handle_failure` | Marks an update failed, reports the delivery result, cleans artifacts, prunes transcripts, and clears state. |
| `publish_running_version` | Publishes the running `openframe-client` version with bounded retries. |

The success handler, delivery helper, and reserve rollback helper are internal implementation details invoked by these public operations.

## Integration Boundaries

The Update Handler Service should be understood as the finalization boundary of the client-update pipeline:

- The updater launcher starts the replacement or rollback process.
- The client starts and invokes reconciliation.
- The update-state service provides durable phase information.
- The handler decides success, pending verification, or failure.
- The last-known-good service preserves the recovery target.
- The result store communicates the outcome of the update request.
- The installed-agent publisher reports the version visible to the rest of OpenFrame.

No server-side endpoint is defined in the provided component. The service communicates with the wider platform through the client result store and installed-agent messaging abstractions supplied by the OpenFrame client library.

## Source and Versioning

- Implementation: [`openframe-oss-lib/clients/openframe-client/src/services/update_handler_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/update_handler_service.rs)
- Consumed artifact: `openframe_agent_lib`, supplied by OpenFrame OSS Library at the repository's pinned library release line `7.0.11`.
- Local module identity: `openframe-oss-lib.clients.openframe-client.src.services.update_handler_service`.
