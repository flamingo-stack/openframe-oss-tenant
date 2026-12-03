# Models Update State

## Introduction

The Models Update State module defines the durable state record used by the OpenFrame client updater. It captures the version being installed, the updater's current lifecycle phase, the number of boot attempts, the time the update started, and the most recent failure reported by the updater script.

The module is implemented in the `openframe_agent_lib` client library and is consumed at runtime by this repository's OpenFrame client. Its source is [update_state.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/update_state.rs).

## Purpose And Scope

Models Update State is a small serialization model rather than an update executor. It provides:

- `UpdatePhase`, an enumerated vocabulary for update progress and outcome.
- `UpdateState`, the persisted record for one target-version update.
- `new`, a constructor that initializes a state record for validation.
- `set_phase`, a mutator for advancing or changing the recorded phase.

The module does not download artifacts, launch the updater, verify binaries, perform rollback, or persist files itself. Those operations are represented by state values and are performed by surrounding updater and state-service components.

## Architecture Overview

Models Update State sits between update orchestration and durable state handling. The update service or updater script changes the phase and records diagnostic information, while a separate state service can serialize and recover the record.

```mermaid
flowchart LR
    Orchestrator["Update Orchestrator"] -->|"creates and changes state"| Model["Models Update State"]
    Model -->|"serializable record"| StateStore["Update State Persistence"]
    Updater["Updater Script"] -->|"stamps phase and error"| Model
    Model -->|"target version and outcome"| Recovery["Startup Recovery"]
```

The code supplied for this module establishes the model boundary. The surrounding component names in the client module tree indicate the likely integration points:

- The client update service coordinates update application and launch behavior.
- The update state service loads, saves, clears, and checks for incomplete updates.
- The update handler service reacts to pending updates, boot attempts, and failures.
- The update cleanup service removes temporary update artifacts after completion or failure.

Those services own orchestration and persistence responsibilities; Models Update State supplies the shared data contract.

## Core Data Model

### Update Phase

`UpdatePhase` is a serializable Rust enum with snake-case wire names. It contains the following values:

| Phase | Meaning in the update lifecycle |
| --- | --- |
| `Validating` | The update is being checked before work begins. This is the initial phase created by `new`. |
| `Downloading` | Update content is being obtained. |
| `Extracting` | Downloaded content is being unpacked. |
| `PreparingUpdater` | The updater environment or launch inputs are being prepared. |
| `UpdaterLaunched` | Control has been handed to the updater process. |
| `Completed` | The update operation reported completion. |
| `Verifying` | The updated installation is being checked after launch or replacement. |
| `RolledBack` | The update was reverted. |
| `Failed` | The update failed and may have an associated error message. |

The source comment notes that current clients no longer save phases before `UpdaterLaunched`, although older state files can still contain `Validating`, `Downloading`, `Extracting`, and `PreparingUpdater`. Keeping these variants allows the deserializer to represent legacy records.

### Update State

`UpdateState` contains five public fields:

| Field | Type | Serialization behavior | Role |
| --- | --- | --- | --- |
| `target_version` | `String` | Required | Version the client is attempting to install. |
| `phase` | `UpdatePhase` | Required | Current update lifecycle phase. |
| `boot_attempts` | `u32` | Defaults to `0` when absent | Number of startup or boot attempts associated with the update. |
| `started_at` | `Option<String>` | Defaults to `None` when absent | RFC 3339 timestamp set when a new state is created. |
| `last_error` | `Option<String>` | Defaults to `None` when absent | Failure reason stamped by the updater script. |

The model derives `Debug`, `Clone`, and `Serialize`/`Deserialize`. `PartialEq` and `Eq` are also derived for `UpdatePhase`, which supports direct phase comparisons in orchestration and tests. `UpdateState` itself does not derive equality in the supplied implementation.

## State Initialization

`UpdateState::new(target_version)` initializes a state record as follows:

1. Copies the supplied target version into `target_version`.
2. Sets `phase` to `UpdatePhase::Validating`.
3. Sets `boot_attempts` to zero.
4. Records the current UTC time as an RFC 3339 string in `started_at`.
5. Leaves `last_error` empty.

```mermaid
flowchart TD
    Input["Target Version"] --> Construct["UpdateState::new"]
    Construct --> Version["target_version = input"]
    Construct --> Phase["phase = Validating"]
    Construct --> Attempts["boot_attempts = 0"]
    Construct --> Started["started_at = current UTC RFC 3339"]
    Construct --> Error["last_error = None"]
```

The constructor does not validate the version string or access the filesystem. Validation of the target and persistence of the resulting record belong to the caller.

## Phase Transitions

`set_phase` replaces the current phase with the supplied `UpdatePhase`. It does not enforce an allowed transition graph, update timestamps, reset boot attempts, or clear an error.

This makes the model deliberately permissive: callers can represent normal progress, terminal outcomes, verification, and recovery states without embedding orchestration policy in the data type.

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
    UpdaterLaunched --> Failed
    Downloading --> Failed
    Extracting --> Failed
    PreparingUpdater --> Failed
    Failed --> RolledBack
```

The diagram describes the lifecycle vocabulary exposed by the enum, not a transition policy enforced by the implementation. Because `set_phase` accepts any enum variant, callers can also restore or migrate a state directly to a phase required by their recovery logic.

## Serialization And Compatibility

The model derives Serde serialization and deserialization, so its field names and enum values form a persisted data contract.

`#[serde(rename_all = "snake_case")]` on `UpdatePhase` produces wire values such as `validating`, `updater_launched`, and `rolled_back`. The `#[serde(default)]` attributes on `boot_attempts`, `started_at`, and `last_error` make those fields optional when reading older or partial state records:

```json
{
  "target_version": "2.4.0",
  "phase": "updater_launched"
}
```

When this record is deserialized, omitted optional/defaulted fields become `boot_attempts: 0`, `started_at: None`, and `last_error: None`. The required `target_version` and `phase` fields still need to be present for a valid record.

A newly constructed state is conceptually represented as:

```json
{
  "target_version": "2.4.0",
  "phase": "validating",
  "boot_attempts": 0,
  "started_at": "2026-01-15T12:00:00Z",
  "last_error": null
}
```

The timestamp shown is illustrative. The implementation obtains the actual value from `chrono::Utc::now()` and formats it with `to_rfc3339()`.

## Runtime Interaction

The module participates in update recovery through a compact state flow:

```mermaid
sequenceDiagram
    participant Service as Update Service
    participant State as Models Update State
    participant Store as State Persistence
    participant Updater as Updater Script
    participant Handler as Update Handler

    Service->>State: Create target-version state
    State-->>Service: Validating state with start time
    Service->>State: Set phase
    Service->>Store: Save serialized state
    Store-->>Updater: State available for updater handoff
    Updater->>State: Record outcome phase and error
    State->>Store: Save updated state
    Handler->>Store: Load state during startup
    Store-->>Handler: Phase, attempts, and diagnostics
    Handler->>State: Set recovery or terminal phase
    Handler->>Store: Save or clear state
```

The model itself does not expose `load`, `save`, `clear`, or file-path operations. Those responsibilities are associated with the surrounding update state service in the client architecture.

## Error And Recovery Semantics

`last_error` is an optional free-form string. The source documentation identifies it as the failure reason stamped by the updater script. The model does not classify errors, normalize messages, or automatically set `phase` to `Failed` when `last_error` is populated.

`boot_attempts` is an unsigned counter with a default of zero. The model stores the count but does not increment it. A startup or recovery handler is responsible for deciding when an attempt occurred and persisting the updated value.

The combination of `phase`, `boot_attempts`, and `last_error` supports recovery decisions such as:

- Detecting that an update was handed off but the new client has not completed verification.
- Retaining a failure explanation across process restarts.
- Distinguishing a completed update from one that was rolled back or remains incomplete.
- Applying retry or cleanup policy outside the model.

These decisions are intentionally not encoded in `UpdateState`.

## Invariants And Non-Responsibilities

The implementation establishes only a small set of invariants:

- A newly created record has a target version.
- A newly created record starts in `Validating`.
- A newly created record has zero boot attempts.
- A newly created record has a UTC RFC 3339 start timestamp.
- A phase change replaces the previous phase exactly once through `set_phase`.

The following are not enforced by this module:

- Target-version format or ordering.
- Monotonic phase progression.
- Whether terminal phases may be changed later.
- Maximum boot attempts.
- Error-message format.
- Timestamp parsing or timestamp monotonicity.
- File locking, atomic writes, corruption quarantine, or retention.

## Testing Considerations

The source file includes a test module through `update_state_tests.rs`. Tests for this module should focus on the observable model contract:

- `new` stores the requested target version.
- `new` selects `Validating` and zero boot attempts.
- `new` supplies a non-empty RFC 3339 start timestamp.
- `new` leaves `last_error` unset.
- `set_phase` replaces the current phase.
- Enum serialization uses snake-case values.
- Deserialization applies defaults to omitted optional fields.
- Legacy pre-`UpdaterLaunched` phase values remain readable.

Tests should avoid treating the model as an updater implementation. Download, process launch, persistence, retry, and rollback behavior belong to their respective surrounding services.

## Operational Summary

Models Update State is the serialized checkpoint for OpenFrame client updates. It gives the updater ecosystem a stable vocabulary for progress and outcome while leaving execution policy to higher-level services. Its compatibility-oriented defaults allow older state files to be read without requiring every historical field, and its explicit phase model lets startup recovery distinguish an in-progress handoff from verification, completion, rollback, and failure.
