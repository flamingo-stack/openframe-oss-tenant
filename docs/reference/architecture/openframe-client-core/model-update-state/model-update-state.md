# Model Update State

## Overview

The Model Update State module defines the durable state record used by the OpenFrame client updater. It represents the target client version, the updater's current phase, boot-attempt history, update start time, and the latest failure reason.

The module is implemented in the Rust `openframe_agent_lib` artifact consumed by the OpenFrame client. Its source is [update_state.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/update_state.rs).

The model is intentionally small: it contains no update execution logic, filesystem persistence, process management, or retry policy. Those responsibilities belong to the client services around it, especially the update state service, update handler service, client update service, updater launcher, and update cleanup service named in the OpenFrame client module tree.

## Module Role

Model Update State is the state contract at the center of the client-update lifecycle:

- The update coordinator creates an `UpdateState` for a requested target version.
- Update handling code advances the `phase` with `set_phase`.
- The updater or boot-recovery path records boot attempts and failure details by mutating the record.
- The update state service persists and reloads the serialized record.
- Startup and cleanup logic can inspect the phase to decide whether an update completed, failed, or requires recovery.

```mermaid
flowchart LR
    Request["Update request"] --> State["UpdateState"]
    State --> Persistence["Update state service"]
    Persistence --> Disk["Serialized state file"]
    State --> Launcher["Updater launcher"]
    State --> Recovery["Update handler and recovery"]
    Recovery --> State
```

## Source Components

### `UpdatePhase`

`UpdatePhase` is a serializable enumeration of update lifecycle phases. Because the enum uses `serde(rename_all = "snake_case")`, its serialized values are lowercase snake-case strings.

| Phase | Meaning |
| --- | --- |
| `Validating` | The update request or target is being validated. This phase is retained for compatibility with older state files, although current clients no longer save phases before `UpdaterLaunched`. |
| `Downloading` | Update artifacts are being downloaded. |
| `Extracting` | Downloaded artifacts are being unpacked or extracted. |
| `PreparingUpdater` | The updater executable or launch environment is being prepared. |
| `UpdaterLaunched` | Control has been handed to the updater process. |
| `Completed` | The update finished successfully. |
| `Verifying` | The updated installation is being checked after launch or restart. |
| `RolledBack` | The update was reverted to a previous installation. |
| `Failed` | The update could not complete, and failure information may be available in `last_error`. |

The enum derives `Debug`, `Clone`, `Serialize`, `Deserialize`, `PartialEq`, and `Eq`. These traits support diagnostics, value transfer, persistence, deserialization, and deterministic comparisons in tests and lifecycle logic.

### `UpdateState`

`UpdateState` is the persisted aggregate for one client update attempt.

| Field | Type | Serialization behavior | Purpose |
| --- | --- | --- | --- |
| `target_version` | `String` | Required | Identifies the client version the update is intended to install. |
| `phase` | `UpdatePhase` | Required | Records the current lifecycle phase. |
| `boot_attempts` | `u32` | Defaults to `0` when absent | Counts boot or restart attempts associated with the update. |
| `started_at` | `Option<String>` | Defaults to `None` when absent | Stores the update start timestamp as an RFC 3339 string when available. |
| `last_error` | `Option<String>` | Defaults to `None` when absent | Stores the failure reason stamped by the updater script. |

The struct derives `Debug`, `Clone`, `Serialize`, and `Deserialize`. Unlike `UpdatePhase`, it does not derive equality traits, so callers should compare selected fields or deserialize into an appropriate test representation when full structural equality is required.

## Construction And Mutation

### `new`

`UpdateState::new(target_version)` creates the initial record with the following values:

- `target_version` set to the supplied version.
- `phase` set to `UpdatePhase::Validating`.
- `boot_attempts` set to `0`.
- `started_at` set to the current UTC time formatted with `to_rfc3339()`.
- `last_error` set to `None`.

The constructor establishes a complete, immediately serializable state record. It does not validate the version string, inspect the installed version, create a state file, or launch an updater.

### `set_phase`

`UpdateState::set_phase(phase)` replaces the current phase in place. It does not enforce transition ordering, increment boot attempts, set timestamps, clear errors, or persist the changed record. The caller is responsible for applying any transition policy and saving the updated value through the surrounding update state service.

```rust
let mut state = UpdateState::new(target_version);
state.set_phase(UpdatePhase::Downloading);
state.set_phase(UpdatePhase::UpdaterLaunched);
```

The example shows the mutation API only. Actual update orchestration, persistence, and process handoff are outside this model.

## Lifecycle Model

The enum contains the full vocabulary needed to represent both the historical pre-launch workflow and the post-launch recovery workflow. A typical current-client flow begins when an update is requested, reaches `UpdaterLaunched`, and then records verification or a terminal result.

```mermaid
stateDiagram-v2
    [*] --> Validating
    Validating --> Downloading
    Downloading --> Extracting
    Extracting --> PreparingUpdater
    PreparingUpdater --> UpdaterLaunched
    UpdaterLaunched --> Verifying
    Verifying --> Completed
    Verifying --> RolledBack
    Verifying --> Failed
    Downloading --> Failed
    Extracting --> Failed
    PreparingUpdater --> Failed
    Failed --> RolledBack
    Completed --> [*]
    RolledBack --> [*]
```

This diagram describes the representable lifecycle, not a transition validator. The model permits any phase to be assigned through `set_phase`; orchestration code must determine which transitions are valid for a particular update attempt.

## Persistence And Compatibility

The state record is designed for serde-based persistence. The optional fields use `#[serde(default)]`, which provides backward compatibility when older state files do not contain `boot_attempts`, `started_at`, or `last_error`.

Important compatibility properties are:

1. Older records can omit the optional fields and still deserialize.
2. Older records may contain pre-`UpdaterLaunched` phases such as `Validating`, `Downloading`, `Extracting`, and `PreparingUpdater`.
3. Phase values are serialized using snake-case names, so persisted data must use values such as `updater_launched` and `rolled_back`.
4. `started_at` is a string rather than a strongly typed time value, leaving timestamp parsing and validation to consumers.
5. `last_error` is descriptive state, not a typed error classification. Retryability and remediation decisions must be made by the update orchestration layer.

```mermaid
flowchart TD
    File["State file"] --> Decode["Deserialize UpdateState"]
    Decode --> Defaults["Apply serde defaults"]
    Defaults --> Inspect["Inspect phase and metadata"]
    Inspect --> Mutate["Update phase or recovery fields"]
    Mutate --> Encode["Serialize UpdateState"]
    Encode --> File
```

## Component Interaction

The surrounding OpenFrame client module tree identifies several consumers by responsibility. Model Update State provides their shared data contract rather than directly invoking them.

```mermaid
flowchart TD
    Coordinator["Client update service"] --> Create["UpdateState::new"]
    Create --> State["UpdateState"]
    State --> Phase["UpdateState::set_phase"]
    Phase --> Persist["Update state service"]
    Persist --> Launch["Updater launcher"]
    Launch --> Handler["Update handler service"]
    Handler --> Attempts["boot_attempts and last_error"]
    Attempts --> Persist
    Persist --> Cleanup["Update cleanup service"]
```

### Update State Service

The update state service is the persistence boundary named in the module tree. It is responsible for loading, saving, clearing, and checking whether an incomplete update exists. Model Update State supplies the serialized value that this service stores; it does not know the state-file path or storage format beyond serde compatibility.

### OpenFrame Client Update Service

The client update service coordinates reservation and application of a client update. It can use `UpdateState::new` to establish the target version and `set_phase` to describe progress, while leaving binary replacement and process handoff to platform-specific updater components.

### Update Handler Service

The update handler service deals with pending updates, boot attempts, failure handling, and publication of the running version. It is the natural owner for recovery-oriented fields such as `boot_attempts` and `last_error`, although the model itself only stores those values.

### Updater Launcher And Platform Components

Updater launcher components start the platform-specific updater. The state model records the handoff through `UpdaterLaunched`; it does not launch a process or modify an executable. Platform binary writers, update scripts, and cleanup services operate outside this module.

## Data Flow For A Client Update

```mermaid
sequenceDiagram
    participant Requester as Update coordinator
    participant Model as UpdateState
    participant Store as State service
    participant Updater as Updater process
    participant Handler as Boot handler
    Requester->>Model: Create target state
    Model-->>Requester: Validating state
    Requester->>Model: Set phase to updater_launched
    Requester->>Store: Save serialized state
    Store-->>Updater: State available for handoff
    Updater->>Store: Record terminal phase or failure
    Handler->>Store: Load state after restart
    Store-->>Handler: Phase, attempts, and error
    Handler->>Model: Update recovery fields
    Handler->>Store: Save recovered state
```

The sequence is intentionally conceptual. The model has no I/O methods, and the exact handoff mechanism is implemented by the surrounding client services and platform-specific components.

## Operational Semantics

### Successful Update

A successful update normally ends with `Completed` after the updated process has been launched and verified. Consumers should retain `target_version` as the identity of the requested release and use `started_at` for diagnostics or duration calculations.

### Failed Update

A failed update is represented by `Failed`, optionally accompanied by `last_error`. The error string is stamped by the updater script according to the source documentation. Consumers should treat it as diagnostic text rather than a stable machine-readable error code.

### Rollback

`RolledBack` communicates that the update was reverted. It is distinct from `Failed`: a rollback may be the recovery action taken after a failed verification or boot sequence. The model does not record the restored version separately, so consumers must obtain that information from the client version or installation metadata.

### Restart And Boot Attempts

`boot_attempts` supports post-update startup handling. Because it defaults to zero and is not changed by `set_phase`, the boot handler or updater must increment it explicitly when a boot attempt is recorded. This separation prevents an ordinary phase change from being mistaken for a process restart.

## Invariants And Caller Responsibilities

The model establishes initialization defaults but does not enforce business invariants. Callers should therefore ensure that:

- `target_version` identifies a meaningful update target before persistence.
- Phase changes are persisted when they need to survive process termination.
- `boot_attempts` is incremented only for the intended boot or restart events.
- `started_at` remains parseable RFC 3339 text when callers replace it.
- `last_error` is cleared or retained deliberately when retrying an update.
- Terminal states such as `Completed`, `RolledBack`, and `Failed` are not treated as interchangeable.
- State-file writes are performed atomically by the persistence layer where interruption could otherwise leave partial data.

## Testing Considerations

The source file includes a colocated test module at `update_state_tests.rs`. Tests for this module should cover:

- Construction defaults from `new`.
- RFC 3339 formatting and presence of `started_at` after construction.
- Phase replacement through `set_phase`.
- Serialization of every `UpdatePhase` variant using snake-case names.
- Deserialization when optional fields are absent.
- Round-trip serialization and deserialization of complete state records.
- Preservation of `last_error` and `boot_attempts` across a round trip.
- Compatibility with older records containing pre-launch phases.

## Boundaries

Model Update State does not provide:

- Downloading, extraction, or binary replacement.
- Version comparison or target-version validation.
- State-file path resolution or filesystem access.
- Process launching, service restart, or platform-specific updater behavior.
- Retry scheduling or rollback decision-making.
- Error taxonomy or localization.

Those concerns remain in the client update, updater launcher, platform, handler, cleanup, and persistence components surrounding the model.

## Summary

Model Update State is the serializable lifecycle record for OpenFrame client updates. `UpdatePhase` supplies the wire-compatible phase vocabulary, `UpdateState::new` creates a timestamped initial record, and `UpdateState::set_phase` provides controlled field mutation without embedding orchestration policy. Its defaulted optional fields make state files tolerant of older schemas, while its deliberately narrow scope lets update services own persistence, recovery, process management, and transition policy.
