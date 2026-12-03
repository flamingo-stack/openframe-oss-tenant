# Services Feature Flags

The Services Feature Flags module manages feature-flag state for the OpenFrame client agent. It loads the last persisted flag set, resolves the flags that are effective for the running client version, validates and persists updates received through the delivery system, and records whether a client restart is required before a change can take effect.

The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library. In this repository, the module runs as part of the OpenFrame client. The implementation source is [feature_flags_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/feature_flags_service.rs).

## Purpose And Responsibilities

Services Feature Flags has five closely related responsibilities:

1. **Restore state at startup.** `FeatureFlagsService::load` reads the persisted state from a supplied path and falls back to default state when the file is missing, invalid, or quarantined by the filesystem helper.
2. **Resolve effective behavior.** The stored flag definitions are resolved against the client version, so a flag is effective only when its definition is compatible with that version and enabled according to the feature-flag model.
3. **Validate incoming updates.** `apply` accepts only flag values that deserialize as `FeatureFlag` values and contain a parseable semantic-version minimum.
4. **Persist delivery progress.** Each accepted update stores the machine identity, sequence number, flag definitions, and, when necessary, the delivery reference that is waiting for a restart.
5. **Report restart completion.** `restart_reported` clears the pending restart marker only after the client has reported that the restart-dependent update was handled.

The module does not expose an HTTP endpoint and does not itself restart the process. It is a local state-and-decision service used by the surrounding client lifecycle and command or delivery processing code.

## Architectural Context

The service belongs to the services layer of `openframe-client-core`. Its direct implementation dependencies are model types, filesystem persistence helpers, and semantic-version parsing. The client receives a feature-flag message through its delivery path; the service converts that message into durable local state and exposes the resulting decision to the caller.

```mermaid
flowchart LR
    Delivery["Feature flag delivery"] --> Apply["FeatureFlagsService apply"]
    Apply --> Validate["Deserialize and validate flags"]
    Validate --> Resolve["Resolve for client version"]
    Resolve --> Persist["Atomic JSON persistence"]
    Persist --> State["FeatureFlagsState"]
    State --> Restart["Restart decision"]
    State --> Access["Effective flags access"]
    Models["FeatureFlags and delivery models"] --> Apply
    Version["Client version"] --> Resolve
    Filesystem["Filesystem helpers"] --> Persist
```

### Artifact And Runtime Ownership

| Concern | Implementation | Role In This Module |
| --- | --- | --- |
| Service implementation | `openframe_agent_lib`, from OpenFrame OSS Library | Provides `FeatureFlagsService` and `FlagsApplied` |
| Flag definitions | `FeatureFlag` and `FeatureFlags` | Represent definitions and resolve effective flags |
| Durable state | `FeatureFlagsState` | Stores flags, sequence, machine identity, and restart status |
| Incoming update | `FeatureFlagsMessage` | Carries the flag values supplied to `apply` |
| Delivery correlation | `DeliveryRef` | Identifies the update that is waiting for restart |
| File access | `read_json_or_quarantine` and `atomic_write` | Restores state safely and replaces it atomically |
| Version compatibility | `parse_version` | Rejects definitions without a valid semantic-version minimum |

The repository consumes the OpenFrame OSS Library Maven artifacts at version `7.0.11` and the `openframe_agent_lib` Cargo artifact at version `v0.0.5`. The implementation shown here is the source file from the OpenFrame OSS Library revision linked above.

## Core Components

### FeatureFlagsService

`FeatureFlagsService` owns the complete local feature-flag lifecycle. It contains four important pieces of state:

- `path`: the file used for durable feature-flag state.
- `version`: the running client version used during resolution.
- `running`: the effective `FeatureFlags` snapshot calculated when the service is loaded.
- `state`: a mutex-protected `FeatureFlagsState` containing the persisted definitions and delivery metadata.

The effective `running` snapshot is established during construction and is returned by `flags`. Incoming updates are persisted and replace the protected state, but the code does not mutate `running` in place. Consequently, an update that changes the effective result is represented as restart-required rather than applied immediately to the current process.

### FlagsApplied

`FlagsApplied` communicates the outcome of an update:

| Variant | Meaning |
| --- | --- |
| `Unchanged` | Resolving the incoming definitions for the current client version produces the same effective flags as the current process snapshot. |
| `RestartRequired` | The resolved result differs from the current snapshot, so the persisted configuration must be picked up by a later client restart. |

### Feature-Flag Model Family

The service assembles the following model concepts from the client library:

- `FeatureFlag`: one flag definition. The implementation requires it to deserialize successfully and to contain a parseable `minVersion` value.
- `FeatureFlags`: the collection of definitions after resolution for a client version.
- `FeatureFlagsMessage`: the incoming update, represented as named JSON values before validation.
- `FeatureFlagsState`: the durable state record, including the last sequence, registration identity, and optional restart marker.
- `DeliveryRef`: the delivery identity retained when a restart is needed.

The detailed field declarations for these model types are not included in the supplied component source. This module should therefore be treated as the authority for lifecycle and persistence behavior, not for undocumented wire-field details.

## Lifecycle And State Transitions

```mermaid
stateDiagram-v2
    [*] --> Loaded
    Loaded --> Loaded: "load valid state"
    Loaded --> Defaults: "read or parse failure"
    Defaults --> Loaded: "construct service"
    Loaded --> PersistedUnchanged: "apply resolves to current flags"
    Loaded --> AwaitingRestart: "apply changes effective flags"
    PersistedUnchanged --> PersistedUnchanged: "persist update"
    AwaitingRestart --> AwaitingRestart: "persist update with delivery reference"
    AwaitingRestart --> Loaded: "restart_reported clears marker"
    PersistedUnchanged --> Loaded: "restart or reload"
```

The state machine describes logical service behavior rather than a process-control mechanism. `load` always constructs a usable service. A failed read does not abort construction; it logs a warning and uses default state. An update that changes effective flags is durable immediately, while activation is deferred until a restart.

## Loading Persisted State

`FeatureFlagsService::load(path, version)` performs the following steps:

1. Calls `read_json_or_quarantine` for the supplied path.
2. Uses the parsed `FeatureFlagsState`, or its default value if the file contents cannot be parsed.
3. On a read or quarantine error, logs the path and falls back to default state, with all features treated as off by the service's documented fallback behavior.
4. Resolves the recovered flag definitions against `version` through `FeatureFlags::resolve`.
5. Logs the stored sequence, definitions, and effective result.
6. Returns a service whose effective snapshot is ready for consumers through `flags`.

The use of quarantine-aware reading prevents a corrupt state file from repeatedly blocking startup. The service does not attempt to repair a malformed flag definition during loading; resolution is delegated to the feature-flag model.

## Applying An Update

`apply(machine_id, delivery, sequence, message)` is the update boundary. Its processing flow is:

```mermaid
flowchart TD
    Start["Receive FeatureFlagsMessage"] --> Iterate["Iterate named flag values"]
    Iterate --> Decode{"Deserializes as FeatureFlag?"}
    Decode --> Version{"minVersion parses?"}
    Decode --> Ignore["Log and ignore invalid value"]
    Version --> Ignore
    Version --> Keep["Keep validated flag"]
    Keep --> More{"More values?"}
    Ignore --> More
    More --> Iterate
    More --> Compare["Resolve candidate flags for client version"]
    Compare --> Same{"Matches running snapshot?"}
    Same --> Unchanged["Select Unchanged"]
    Same --> Changed["Select RestartRequired"]
    Unchanged --> Record["Build FeatureFlagsState"]
    Changed --> Record
    Record --> Write["Atomic write"]
    Write --> Replace["Replace mutex-protected state"]
    Replace --> Result["Return FlagsApplied"]
```

### Validation Rules

For each entry in `message.flags`, the service:

- Deserializes the JSON value into `FeatureFlag`.
- Requires `parse_version(&flag.min_version)` to succeed.
- Inserts only valid entries into a new `BTreeMap`.
- Logs and ignores every entry that fails either check.

Invalid entries do not fail the entire update. They are excluded from the candidate map, allowing the remainder of the message to be persisted. The service does not report a per-flag error to the caller based on the supplied implementation.

### Restart Determination

The candidate map is resolved with the current client `version` and compared with the service's `running` snapshot:

- Equal effective values produce `FlagsApplied::Unchanged`.
- Different effective values produce `FlagsApplied::RestartRequired`.

The persisted state always receives the new sequence and validated definitions. For `RestartRequired`, it also receives a clone of `delivery` in `awaiting_restart`. For `Unchanged`, the restart marker is absent.

### Persistence Ordering

Persistence occurs before the in-memory protected state is replaced. If `atomic_write` or serialization fails, `apply` returns the error and the protected state remains unchanged. If persistence succeeds, the new state is installed under the mutex and the outcome is returned.

This ordering gives the local file priority as the durable source of truth: a caller cannot observe a successful in-memory update that was not written successfully.

## Sequence And Registration Boundaries

`applied_sequence(machine_id)` returns the sequence stored in `FeatureFlagsState` only when the stored machine identity equals the supplied identity. If the identities differ, it logs that the state belongs to another registration and returns `0`.

This behavior protects a newly registered machine from treating an old registration's sequence as already applied. The method intentionally accepts any sequence after an identity change by resetting the comparison baseline to zero.

```mermaid
sequenceDiagram
    participant Listener as "Delivery listener"
    participant Service as "FeatureFlagsService"
    participant Disk as "Feature flag state file"
    Listener->>Service: "applied_sequence(machine ID)"
    Service-->>Listener: "Stored sequence or zero"
    Listener->>Service: "apply(machine ID, delivery, sequence, message)"
    Service->>Service: "Validate and resolve definitions"
    Service->>Disk: "Atomic write state"
    Disk-->>Service: "Write result"
    Service-->>Listener: "Unchanged or RestartRequired"
    Listener->>Service: "awaiting_restart()"
    Service-->>Listener: "Optional DeliveryRef"
    Listener->>Service: "restart_reported()"
    Service->>Disk: "Atomically clear restart marker"
```

## Restart Coordination

`awaiting_restart()` reads the mutex-protected state and returns a clone of the optional `DeliveryRef`. The returned reference allows the surrounding delivery or result pipeline to correlate the restart-dependent update without exposing mutable internal state.

`restart_reported()` clones the current state, clears `awaiting_restart`, persists the clone, and replaces the protected state only after persistence succeeds. If persistence fails, the marker remains set in memory and on disk, allowing the restart result to be retried rather than being acknowledged prematurely.

The service does not decide when or how the process restarts. Its contract is to make the requirement durable and to clear that requirement when the surrounding lifecycle reports completion.

## Concurrency And Error Handling

The mutable `FeatureFlagsState` is protected by a `Mutex`. All reads and writes shown in the implementation recover from mutex poisoning with `PoisonError::into_inner`, so a poisoned lock does not directly prevent access to the last available state.

Persistence failures are returned as `anyhow::Result` values with context containing the target path. Startup read failures are handled locally with a warning and defaults, while update and restart-report persistence failures are returned to the caller because those operations must not be acknowledged as complete without durable state.

The effective `running` snapshot is immutable after construction. This design separates:

- **Current process behavior:** the snapshot exposed by `flags`.
- **Next-start behavior:** validated definitions stored in `FeatureFlagsState`.
- **Delivery coordination:** sequence, machine identity, and optional `DeliveryRef`.

## Operational Considerations

- Keep the state path writable by the client process. Both update application and restart acknowledgement depend on atomic replacement of that file.
- Treat a missing or corrupt state file as a safe default startup condition rather than as evidence that a remote update was received.
- Use the machine identity when comparing sequences, especially across deregistration and re-registration flows.
- Do not assume that a successful `apply` means the new effective flags are active. Check for `RestartRequired` and coordinate the restart through the surrounding client lifecycle.
- Preserve the pending delivery reference until `restart_reported` succeeds, because it is the durable correlation point for the restart-dependent update.
- Remember that invalid flag entries are ignored individually. A successful update can therefore contain fewer definitions than the incoming message.

## Public API Summary

| API | Behavior |
| --- | --- |
| `load(path, version) -> FeatureFlagsService` | Restores state, resolves the effective snapshot, and constructs the service. |
| `flags() -> &FeatureFlags` | Returns the effective flags selected for the running client version at load time. |
| `applied_sequence(machine_id) -> i64` | Returns the stored sequence for the same machine identity, otherwise zero. |
| `apply(machine_id, delivery, sequence, message) -> Result<FlagsApplied>` | Validates, resolves, persists, and records an incoming update. |
| `awaiting_restart() -> Option<DeliveryRef>` | Returns the delivery reference whose update still requires restart handling. |
| `restart_reported() -> Result<()>` | Durably clears the pending restart marker. |

## Testing Boundary

The source file declares a colocated test module through `feature_flags_service_tests.rs`. The supplied component excerpt does not include those tests, so exact cases and assertions are not documented here. Based on the implementation, important test areas are startup fallback, semantic-version validation, unchanged versus restart-required resolution, machine-identity sequence handling, atomic persistence failures, and restart-marker clearing.

## Related Runtime Modules

Services Feature Flags participates in the wider `openframe-client-core` runtime alongside delivery processing, result storage, client configuration, and restart coordination. Those modules are present in the supplied module tree, but no generated documentation files or verified local documentation paths were provided for them. They are therefore referenced by module role here rather than through links that could point to nonexistent files.
