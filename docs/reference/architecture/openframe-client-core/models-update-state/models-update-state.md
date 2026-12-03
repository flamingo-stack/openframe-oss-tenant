# Models Update State

The Models Update State module defines the durable, serializable record used to describe an OpenFrame client update. It is implemented in the `openframe_agent_lib` artifact from OpenFrame OSS Library and run by this repository's `clients/openframe-client` component.

The model deliberately keeps update progress small and explicit: it identifies the requested target version, records the current lifecycle phase, tracks boot attempts, and preserves timing and failure information. The update workflow can therefore resume, verify, diagnose, or roll back an update without reconstructing state from log output.

Source: [update_state.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/update_state.rs).

## Module Position

Models Update State is a model-layer module within the Rust OpenFrame client. It is adjacent to the client update, updater-launcher, update-handler, and cleanup components in the supplied module tree. Those neighboring components provide the operational workflow; Models Update State provides the shared value object that represents workflow progress.

```mermaid
flowchart LR
    UpdateRequest["Client Update Request"] --> StateModel["Models Update State"]
    StateModel --> Persistence["Update State Persistence"]
    Persistence --> UpdateHandler["Update Handler"]
    Persistence --> Updater["Updater Launcher"]
    UpdateHandler --> StateModel
    Updater --> StateModel
    StateModel --> Reporting["Client Update Reporting"]
```

The module does not download artifacts, replace binaries, launch processes, or perform rollback itself. Its responsibility is to model those operations' observable state in a form that can be serialized and exchanged between the client process and the updater process.

## Responsibilities

Models Update State has four primary responsibilities:

- Identify the requested destination through `target_version`.
- Represent lifecycle progress through `UpdatePhase`.
- Preserve restart-related information through `boot_attempts`.
- Preserve diagnostic metadata through `started_at` and `last_error`.

The implementation also provides two small state-transition operations:

- `new(target_version)` creates an initial state for a requested version.
- `set_phase(phase)` changes the current lifecycle phase without changing unrelated metadata.

## Data Model

### Update Phase

`UpdatePhase` is a serializable and comparable enumeration. Serde serializes each variant using snake-case names, making the wire and file representation stable and language-neutral.

| Phase | Meaning |
| --- | --- |
| `Validating` | The requested update is being checked before work begins. This phase is retained for compatibility with older state files, although newer clients no longer save phases before `UpdaterLaunched`. |
| `Downloading` | Update artifacts are being obtained. |
| `Extracting` | Downloaded content is being unpacked or expanded. |
| `PreparingUpdater` | The updater execution environment is being prepared. |
| `UpdaterLaunched` | Control has been handed to the updater process. |
| `Completed` | The update completed successfully. |
| `Verifying` | The updated installation is being checked after launch or replacement. |
| `RolledBack` | The update was reverted to a previous installation. |
| `Failed` | The update reached a terminal failure state. |

The phase list expresses the state vocabulary, not an executor. In particular, `set_phase` does not enforce ordering, perform validation, or trigger side effects.

### Update State Fields

| Field | Type | Serialization behavior | Purpose |
| --- | --- | --- | --- |
| `target_version` | `String` | Required | Version the client is attempting to install. |
| `phase` | `UpdatePhase` | Required | Current update lifecycle phase. |
| `boot_attempts` | `u32` | Defaults to `0` when absent | Number of startup attempts associated with the update. |
| `started_at` | `Option<String>` | Defaults to `None` when absent | RFC 3339 timestamp captured when the state is created. |
| `last_error` | `Option<String>` | Defaults to `None` when absent | Failure reason written by the updater script or another update-stage owner. |

The optional fields use `#[serde(default)]`. This is important for reading state files produced before those fields existed: missing values become safe defaults rather than causing deserialization to fail.

## Construction and Mutation

### Creating State

`UpdateState::new` accepts the target version and initializes a predictable starting record:

- `phase` is `Validating`.
- `boot_attempts` is `0`.
- `started_at` is set to the current UTC time in RFC 3339 format.
- `last_error` is empty.

The constructor records time at creation rather than requiring callers to supply a clock value. This ensures every newly created state has a start timestamp while keeping the call site small.

```rust
let mut state = UpdateState::new("7.2.0".to_owned());
state.set_phase(UpdatePhase::Downloading);
```

### Changing Phase

`UpdateState::set_phase` replaces only the `phase` field. It does not reset `last_error`, increment `boot_attempts`, update `started_at`, or otherwise interpret the transition. Callers responsible for the broader workflow must update those fields when their stage requires it.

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
    Validating --> Failed
    Downloading --> Failed
    Extracting --> Failed
    PreparingUpdater --> Failed
    UpdaterLaunched --> Failed
    RolledBack --> [*]
    Completed --> [*]
    Failed --> [*]
```

The diagram shows the conceptual update lifecycle. The Rust type itself permits assigning any enum value through `set_phase`; the operational workflow determines which transitions are valid in a particular execution.

## Persistence and Recovery Flow

The model is designed to cross process and restart boundaries. A typical update flow is:

1. The client creates an `UpdateState` for the target version.
2. The state is serialized to the update-state store.
3. Update work advances the `phase` as stages complete.
4. The updater may stamp `last_error` when a stage fails.
5. A restarted client reads the state and uses the phase, attempt count, and error metadata to decide whether to verify, retry, or roll back.
6. A successful or rolled-back update can remain represented by a terminal phase until cleanup removes or archives the state.

```mermaid
sequenceDiagram
    participant Client as Client Process
    participant State as Models Update State
    participant Store as State Store
    participant Updater as Updater Process
    Client->>State: new(target_version)
    Client->>State: set_phase(Downloading)
    Client->>Store: Serialize state
    Store-->>Updater: Read persisted state
    Updater->>State: set_phase(UpdaterLaunched)
    Updater->>Store: Save progress or failure metadata
    Store-->>Client: Load state after restart
    Client->>State: set_phase(Verifying)
    Client->>Store: Save terminal phase
```

The state model does not prescribe the storage format beyond its Serde representation. File paths, atomic writes, quarantine behavior, cleanup, and restart policy belong to the surrounding update-state and filesystem services in the client.

## Compatibility Considerations

### Serialized Names

`UpdatePhase` uses `rename_all = "snake_case"`. Serialized phase values are therefore expected to use names such as `preparing_updater` and `updater_launched`, rather than Rust's `PreparingUpdater` and `UpdaterLaunched` spellings.

Changing a variant name or its serialized spelling would affect persisted state and any updater process that reads it. Such changes require an explicit migration or backward-compatible deserialization strategy.

### Older State Files

The source comments document that older clients may still save phases before `UpdaterLaunched`, even though newer clients no longer save those phases. The enum retains `Validating`, `Downloading`, `Extracting`, and `PreparingUpdater` so those older state files remain representable.

The `boot_attempts`, `started_at`, and `last_error` defaults likewise provide tolerance for state files that predate those fields. Defaults should be treated as absence of historical information, not as proof that no boot attempt or failure occurred.

### Equality and Cloning

`UpdatePhase` derives `PartialEq` and `Eq`, allowing exact phase comparisons in recovery and tests. Both `UpdatePhase` and `UpdateState` derive `Clone`, which permits callers to snapshot state before applying a transition or passing it across an ownership boundary. `Debug` supports diagnostics, while `Serialize` and `Deserialize` support persistence and process communication.

## Error and Failure Semantics

`last_error` is an optional, free-form string. The model does not classify errors, normalize messages, or distinguish retryable from permanent failures. Consumers should combine `last_error` with `phase`, `boot_attempts`, and their own policy when deciding what to do next.

A failure can therefore be represented in two complementary ways:

- `phase: Failed` communicates the lifecycle outcome.
- `last_error: Some(...)` communicates the diagnostic reason.

The type permits a phase change without changing the error field. This supports workflows that retain the original failure while moving into a later verification or recovery stage, but it also means callers must intentionally clear or replace stale error text when beginning a new update attempt.

## Component Interaction Boundaries

The supplied module tree places Models Update State near these related responsibilities:

- The client update service reserves and applies client updates.
- The update handler processes pending updates, boot attempts, and failures.
- The updater launcher starts the platform-specific updater.
- Update cleanup removes temporary or obsolete update artifacts.
- The client information service records the externally visible client update status.
- The result-store and delivery components provide durable delivery behavior for broader client operations.

These relationships describe architectural neighbors, not APIs defined by this module. Models Update State remains intentionally independent: it contains no platform-specific process code, filesystem calls, network clients, logging setup, or persistence implementation.

```mermaid
flowchart TD
    Request["Update Request"] --> Service["Client Update Service"]
    Service --> Model["Models Update State"]
    Model --> Store["Update State Service"]
    Service --> Launcher["Updater Launcher"]
    Launcher --> Handler["Update Handler"]
    Handler --> Store
    Store --> Model
    Handler --> Info["Client Information Service"]
    Service --> Cleanup["Update Cleanup Service"]
```

## Testing Focus

The source file includes a test module in `update_state_tests.rs`. Tests for this module should concentrate on stable contract behavior:

- A new state has the requested target version.
- A new state starts in `Validating` with zero boot attempts.
- A new state has a populated RFC 3339 `started_at` value.
- A new state has no initial error.
- `set_phase` changes only the phase.
- Every phase round-trips through Serde using its snake-case representation.
- Missing defaulted fields deserialize successfully.
- Equality and cloning preserve the expected values.

Integration tests around persistence should additionally verify that state written by one client or updater process can be read by the other, and that old state files remain readable.

## Operational Guidance

When extending this module:

1. Treat enum variants and serialized field names as persisted compatibility contracts.
2. Prefer additive fields with `serde(default)` when older state files must remain readable.
3. Keep operational side effects outside the model.
4. Update recovery logic whenever a new phase is introduced.
5. Document whether a new phase is terminal, resumable, or informational.
6. Preserve the distinction between lifecycle status and diagnostic text.
7. Use UTC RFC 3339 timestamps for new time fields so state remains portable across hosts and processes.

Models Update State is intentionally small, but it is a critical boundary between the long-running client workflow and the updater's restart and recovery behavior. Changes should therefore be reviewed as persistence and compatibility changes, not only as local Rust model changes.
