# Feature Flags Service

The Feature Flags Service is the client-side persistence and evaluation component for runtime feature configuration. It loads feature flags from disk, resolves the flags that apply to the running client version, accepts ordered flag updates, and records whether a restart is required before new behavior can take effect.

The implementation is supplied by the OpenFrame OSS Library's Rust client library and runs as part of this repository's OpenFrame client. The source is [Feature Flags Service](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/feature_flags_service.rs).

## Purpose and Scope

Feature Flags Service provides four related capabilities:

- **Startup recovery:** Reads the persisted feature-flag state and derives the effective flags for the current client version.
- **Version-aware evaluation:** Uses each flag's minimum supported version when determining whether it is active.
- **Durable update handling:** Validates and atomically persists updates together with a machine identity, sequence number, and delivery reference.
- **Restart coordination:** Distinguishes an update that is already effective from one that requires a client restart, and retains the delivery reference until restart completion is reported.

It is not an HTTP endpoint or a standalone server. It is an in-process service used by the OpenFrame client runtime. The module tree places it beside the client command handlers, delivery models, result-store services, and client lifecycle services, which are the surrounding areas responsible for receiving commands and reporting outcomes.

## Position in the OpenFrame Client

This module is part of the `openframe-client-core` library supplied by the OpenFrame OSS Library. The tenant repository consumes the corresponding Rust client artifact as `openframe_agent_lib` version `v0.0.5`; the feature-flag implementation itself is maintained in the library source rather than duplicated in the tenant repository.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> Client["OpenFrame Client"]
    Client --> Service["Feature Flags Service"]
    Service --> Models["Feature Flags Models"]
    Service --> Storage["Atomic JSON Storage"]
    Service --> Versions["Version Comparator"]
    Service --> Delivery["Delivery Reference"]
    Command["Feature Flags Command"] --> Service
    Service --> Restart["Client Restart Coordination"]
```

The direct code-level dependencies are:

| Dependency | Role in Feature Flags Service |
| --- | --- |
| `FeatureFlag` | Represents one validated flag entry received from a message. |
| `FeatureFlags` | Holds the effective flag set and resolves raw definitions for a client version. |
| `FeatureFlagsMessage` | Carries an incoming map of flag names to serialized values. |
| `FeatureFlagsState` | Persists flags, registration identity, sequence, and restart status. |
| `DeliveryRef` | Identifies the delivery associated with an update that is waiting for restart. |
| `read_json_or_quarantine` | Reads the state file and provides corruption handling during startup. |
| `atomic_write` | Writes state durably without exposing a partially written JSON file. |
| `parse_version` | Verifies that a flag contains a parseable semantic minimum version. |

## Internal Architecture

`FeatureFlagsService` contains immutable runtime inputs and synchronized mutable state:

- `path` identifies the JSON file used for persistence.
- `version` is the running client version used during flag resolution.
- `running` is the effective `FeatureFlags` set loaded at startup. It is exposed through `flags()` and is not replaced by `apply()` until a new client process starts.
- `state` is a mutex-protected `FeatureFlagsState` containing the last persisted update and restart bookkeeping.

```mermaid
flowchart TD
    Service["FeatureFlagsService"] --> Path["State File Path"]
    Service --> Version["Running Client Version"]
    Service --> Running["Effective Running Flags"]
    Service --> State["Mutex-Protected Feature Flags State"]
    State --> Identity["Machine Identity"]
    State --> Sequence["Applied Sequence"]
    State --> Definitions["Raw Flag Definitions"]
    State --> Pending["Awaiting Restart Delivery"]
```

The separation between `running` and persisted `state.flags` is intentional. An update can be stored successfully while the currently running process continues using its existing effective flags. When the process restarts, `load()` resolves the persisted definitions against the new process version and makes them effective.

## Lifecycle

### Startup Load

`FeatureFlagsService::load(path, version)` performs the following steps:

1. Attempts to read and parse `FeatureFlagsState` from `path` with `read_json_or_quarantine`.
2. Uses the parsed state, or a default state when the file is absent, invalid, or cannot be read.
3. Resolves the stored flag definitions against `version`.
4. Stores the resolved set in `running` and the complete state in the mutex.
5. Logs the client version, sequence, raw flags, and effective flags.

If loading fails, the service logs a warning and starts with all features disabled. The implementation therefore favors a safe disabled state over using an uncertain or corrupt configuration.

```mermaid
flowchart TD
    Start["Client Starts"] --> Read["Read Feature Flags JSON"]
    Read --> Valid{{"State Readable?"}}
    Valid -->|"Yes"| Parse["Use Parsed State"]
    Valid -->|"No"| Default["Use Default State"]
    Parse --> Resolve["Resolve Flags for Running Version"]
    Default --> Resolve
    Resolve --> Ready["Expose Effective Flags"]
```

### Applying an Update

`apply(machine_id, delivery, sequence, message)` accepts a complete incoming flag map rather than incrementally mutating individual entries.

For each entry, the service attempts to deserialize the value as `FeatureFlag`. It retains only entries that can be deserialized and whose `minVersion` parses as a semantic version. Invalid entries are ignored and logged with the flag name and value.

After validation, the service resolves the candidate map against the running client version and compares it with `running`:

- `FlagsApplied::Unchanged` means the candidate effective flags equal the current effective flags.
- `FlagsApplied::RestartRequired` means the candidate effective flags differ from the current effective flags.

The service then builds a new `FeatureFlagsState`, persists it, replaces the in-memory state, and returns the result. Persistence occurs before the mutex-protected state is replaced, so a storage failure is returned to the caller and does not silently advance the in-memory state.

```mermaid
flowchart TD
    Message["Feature Flags Message"] --> Entries["Iterate Flag Entries"]
    Entries --> Decode["Deserialize FeatureFlag"]
    Decode --> VersionCheck["Parse minVersion"]
    VersionCheck --> Valid{{"Valid Definition?"}}
    Valid -->|"No"| Ignore["Log and Ignore Entry"]
    Valid -->|"Yes"| Candidate["Add to Candidate Map"]
    Ignore --> Compare["Resolve Candidate for Running Version"]
    Candidate --> Compare
    Compare --> Equal{{"Effective Flags Changed?"}}
    Equal -->|"No"| Unchanged["Return Unchanged"]
    Equal -->|"Yes"| Restart["Mark Restart Required"]
    Unchanged --> Persist["Persist New State"]
    Restart --> Persist
    Persist --> Memory["Replace Synchronized State"]
```

### Restart Reporting

When `apply()` detects a change in effective behavior, it stores the supplied `DeliveryRef` in `awaiting_restart`. This allows the surrounding client lifecycle and delivery-processing code to associate the pending update with the restart that must complete it.

`restart_reported()` clears that reference only after the cleared state has been persisted. If persistence fails, the pending reference remains in memory and on disk, allowing the caller to retry rather than losing acknowledgement state.

## Public API

| Component | Behavior |
| --- | --- |
| `FeatureFlagsService::load` | Constructs the service from a state-file path and running client version. Performs startup recovery and flag resolution. |
| `FeatureFlagsService::flags` | Returns the effective flags currently used by this process. |
| `FeatureFlagsService::applied_sequence` | Returns the persisted sequence for the supplied machine identity. Returns `0` when the state belongs to a different registration. |
| `FeatureFlagsService::apply` | Validates, evaluates, persists, and records a new flag message. Returns `Unchanged` or `RestartRequired`. |
| `FeatureFlagsService::awaiting_restart` | Returns a clone of the delivery reference waiting for restart, if one exists. |
| `FeatureFlagsService::restart_reported` | Persists the state with restart waiting cleared. |
| `FlagsApplied` | Describes whether applying the candidate definitions changes effective behavior. |

## Sequence and Registration Safety

The persisted sequence is scoped to a machine identity. `applied_sequence(machine_id)` returns the saved sequence only when the stored `machine_id` matches the requested identity. If the client has been re-registered and the persisted state belongs to another identity, the service logs that mismatch and returns `0`, allowing the new registration to accept an appropriate sequence instead of inheriting progress from the old registration.

`apply()` stores the new machine identity and sequence together with the flag definitions. This makes the identity and ordering metadata part of the same atomic state transition as the flags.

```mermaid
sequenceDiagram
    participant Server as Feature Flag Sender
    participant Handler as Client Command Handler
    participant Service as Feature Flags Service
    participant Disk as State File
    participant Runtime as Client Runtime
    Server->>Handler: Feature flags message
    Handler->>Service: apply machine, delivery, sequence, flags
    Service->>Service: Validate and resolve candidate flags
    Service->>Disk: Atomic state write
    Disk-->>Service: Persisted
    Service-->>Handler: Unchanged or RestartRequired
    Handler->>Runtime: Continue or schedule restart
    Runtime->>Service: restart_reported
    Service->>Disk: Clear pending delivery atomically
```

## Persistence and Failure Behavior

The state file is written with `atomic_write`, which protects readers from observing a partially serialized state. JSON serialization errors and filesystem failures are returned through `anyhow::Result` with context that includes the state-file path.

The service uses two different failure policies for two different phases:

- **Startup read failure:** Log a warning and use a default state, resulting in all features being off.
- **Update or restart persistence failure:** Return the error and do not claim that the state transition completed.

The mutex uses `PoisonError::into_inner` when recovering from a poisoned lock. This keeps the service able to inspect or replace state after a prior thread panic, while durable writes remain the boundary for reporting successful transitions.

## State Model

The service's observable state can be summarized as follows:

```mermaid
stateDiagram-v2
    [*] --> Loaded
    Loaded --> Loaded: apply unchanged definitions
    Loaded --> AwaitingRestart: apply changed effective definitions
    AwaitingRestart --> Loaded: restart_reported succeeds
    AwaitingRestart --> AwaitingRestart: persistence failure
    Loaded --> Loaded: invalid entries ignored
    [*] --> Loaded: missing or corrupt file uses defaults
```

A restart-required update does not modify `running`. The current process continues with the flags it loaded, while the persisted state records the candidate definitions and the delivery that must be settled after restart. The next process start resolves those definitions and exposes them through `flags()`.

## Operational Considerations

- Keep the state-file path stable across client restarts so pending updates and sequence information can be recovered.
- Treat `RestartRequired` as a lifecycle signal, not as an indication that persistence failed.
- Call `restart_reported()` only after the client has completed the restart path associated with the update.
- Investigate warnings about invalid `minVersion` or non-boolean flag values; those entries are intentionally excluded from the candidate map.
- A state file belonging to a different machine identity is not reused for sequence acknowledgement.
- The effective behavior depends on the client version supplied to `load()` and `apply()` evaluation, so version changes can alter which persisted flags resolve as enabled after startup.

## Testing Surface

The source file declares a colocated test module in `feature_flags_service_tests.rs`. The key behaviors that should remain covered are:

- Loading a missing, unreadable, or corrupt state file into a safe default.
- Resolving persisted flags against the running version.
- Ignoring malformed flag values and invalid semantic minimum versions.
- Distinguishing unchanged effective flags from restart-required changes.
- Persisting machine identity, sequence, definitions, and delivery reference together.
- Returning sequence `0` for a different machine identity.
- Clearing the pending restart reference only after successful persistence.

## Summary

Feature Flags Service is the durable boundary between remotely delivered feature configuration and the OpenFrame client's running behavior. It validates incoming definitions, evaluates them against the client version, records ordered delivery state atomically, and defers behavior changes that require a restart. Its fail-closed startup behavior and explicit restart bookkeeping make feature rollout recoverable without allowing malformed or partially written configuration to become active.
