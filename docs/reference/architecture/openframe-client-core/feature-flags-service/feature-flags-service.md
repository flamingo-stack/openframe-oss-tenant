# Feature Flags Service

The Feature Flags Service manages client-side feature configuration for the OpenFrame client. It loads the last persisted state, resolves the flags that are effective for the running client version, accepts versioned flag updates from the control plane, and records whether a restart is required before the new configuration can take effect.

The implementation runs in the Rust OpenFrame client supplied by the `openframe_agent_lib` artifact. In this repository, the client is consumed from the OpenFrame OSS Library at version `v0.0.5`.

## Responsibilities

The Feature Flags Service has five responsibilities:

1. Load persisted feature state during client startup.
2. Resolve raw flag definitions into the effective `FeatureFlags` set for the current client version.
3. Validate and persist incoming `FeatureFlagsMessage` values.
4. Track the delivery associated with a configuration change that requires a restart.
5. Expose the applied sequence for the current machine registration so duplicate or stale deliveries can be coordinated by higher-level delivery processing.

The service does not itself restart the client and does not mutate its in-memory effective flags after `apply`. A changed configuration becomes effective when the client starts again and calls `load`.

## Ownership And Source

The service is implemented by `FeatureFlagsService` in the OpenFrame OSS Library:

[Feature Flags Service source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/feature_flags_service.rs)

The surrounding data model is defined by the library's feature-flag model module. The service uses `FeatureFlags`, `FeatureFlag`, `FeatureFlagsMessage`, `FeatureFlagsState`, and `DeliveryRef` from that model layer.

## Architecture Overview

The service separates three representations of feature configuration:

- **Raw state**: the persisted `FeatureFlagsState`, including the machine registration, sequence, raw flag definitions, and optional restart delivery.
- **Effective state**: the in-memory `FeatureFlags` set resolved for the client version.
- **Incoming message**: a `FeatureFlagsMessage` containing dynamically typed JSON values that must be converted into validated `FeatureFlag` values.

```mermaid
flowchart LR
    ControlPlane["Control Plane"] -->|"FeatureFlagsMessage"| Service["FeatureFlagsService"]
    Service -->|"Validate and resolve"| Models["Feature Flag Models"]
    Service -->|"Atomic JSON write"| StateFile["Feature Flags State File"]
    StateFile -->|"Load at startup"| Service
    Service -->|"Effective flags"| Client["OpenFrame Client Services"]
    Service -->|"Restart delivery"| Delivery["Delivery Processing"]
```

## Core Types

### FeatureFlagsService

`FeatureFlagsService` owns the service state:

| Field | Purpose |
| --- | --- |
| `path` | Filesystem path used for persisted JSON state. |
| `version` | Running client version used for minimum-version evaluation. |
| `running` | Effective `FeatureFlags` resolved at load time. |
| `state` | Mutex-protected persisted state, including sequence and restart status. |

The effective flags are intentionally stored separately from the mutable persisted state. This allows the service to acknowledge and persist a new configuration while deferring activation until a controlled restart.

### FeatureFlag

Each raw flag contains:

- `enabled`: whether the flag is requested to be enabled.
- `min_version`: the minimum client version for which the flag can be effective.

The service requires `min_version` to parse as a semantic version before accepting the flag.

### FeatureFlags

`FeatureFlags` is the resolved set of known `Feature` values. Resolution considers the configured flag, the running client version, and the feature's default behavior.

Known feature names are:

| Feature | Wire name | Default |
| --- | --- | --- |
| Tool installation delivery | `delivery-tool-installation` | Disabled |
| Client uninstall delivery | `delivery-client-uninstall` | Disabled |
| Client update delivery | `delivery-client-update` | Disabled |
| Package auto-update | `package-auto-update` | Disabled |
| Operating system update report | `os-update-report` | Enabled |

A missing flag falls back to the feature default. A supplied flag is effective only when its enabled value and minimum-version constraint permit it.

### FeatureFlagsMessage

`FeatureFlagsMessage` is the incoming transport model. Its `flags` field is a map from wire names to JSON values. Because values arrive as generic JSON, `apply` deserializes each entry into `FeatureFlag` and rejects malformed entries.

### FeatureFlagsState

The persisted state contains:

| Field | Purpose |
| --- | --- |
| `machine_id` | Registration identity for which the sequence was applied. |
| `sequence` | Monotonic delivery sequence associated with the accepted configuration. |
| `flags` | Validated raw flag definitions. |
| `awaiting_restart` | The delivery reference that must be settled after restart, when activation changed. |

## Startup And Loading

`FeatureFlagsService::load` performs the startup path:

1. Read the JSON state file through `read_json_or_quarantine`.
2. Use the parsed state, or a default empty state when the file is absent, invalid, or unreadable.
3. Resolve the raw flags against the supplied client version.
4. Log the loaded sequence, raw flags, and effective flags.
5. Construct the service with the resolved flags and mutex-protected state.

If reading fails, the service logs a warning and uses a safe fallback in which all features are off according to the default empty state. A corrupt file is handled by the shared filesystem utility, which may quarantine it rather than allowing malformed state to remain in place.

```mermaid
flowchart TD
    Start["Client startup"] --> Read["Read state JSON"]
    Read --> Valid{{"State readable and parseable?"}}
    Valid -->|"Yes"| Parsed["Use persisted state"]
    Valid -->|"No"| Empty["Use default empty state"]
    Parsed --> Resolve["Resolve flags for running version"]
    Empty --> Resolve
    Resolve --> Ready["Expose effective flags"]
```

## Applying A New Configuration

`FeatureFlagsService::apply` accepts a machine identifier, a delivery reference, a sequence, and a `FeatureFlagsMessage`.

### Validation

For each incoming map entry, the service:

1. Attempts to deserialize the JSON value into `FeatureFlag`.
2. Verifies that `min_version` is a valid semantic version using `parse_version`.
3. Inserts valid entries into a new ordered map.
4. Logs and ignores entries that do not contain a valid boolean-enabled flag and semantic minimum version.

Invalid entries do not fail the whole update. The resulting persisted configuration contains only accepted flags.

### Change Detection

The service resolves the validated map against the current client version and compares it with the `running` effective set:

- `FlagsApplied::Unchanged` means the effective feature set is the same as the currently running set.
- `FlagsApplied::RestartRequired` means the effective feature set would differ and a restart is needed before activation.

The comparison is based on effective flags, not merely on raw JSON. Consequently, a raw update that changes metadata without changing the effective set is classified as unchanged.

### Persistence And Activation

The service persists a new `FeatureFlagsState` before replacing the mutex-protected state. When a restart is required, the state records the supplied `DeliveryRef` in `awaiting_restart`; otherwise that field is empty.

The `running` field is not replaced by `apply`. This is the key activation boundary: the client continues using the previously resolved flags until the next startup load.

```mermaid
flowchart TD
    Incoming["Incoming feature flag message"] --> Convert["Deserialize each value"]
    Convert --> Semver["Validate minimum version"]
    Semver --> Accepted["Build validated flag map"]
    Accepted --> Compare["Resolve against running client version"]
    Compare --> Same{{"Effective set unchanged?"}}
    Same -->|"Yes"| NoRestart["Persist without restart delivery"]
    Same -->|"No"| Restart["Persist awaiting restart delivery"]
    NoRestart --> Write["Atomic state write"]
    Restart --> Write
    Write --> Memory["Replace mutable persisted state"]
    Memory --> Result["Return FlagsApplied"]
```

## Sequence Tracking

`applied_sequence(machine_id)` returns the persisted sequence only when the persisted `machine_id` matches the requested machine identifier.

When the identifiers differ, the service logs that the state belongs to another registration and returns `0`. This prevents a sequence from a previous registration from being treated as already applied to the current registration.

The method locks the state mutex and recovers from a poisoned mutex with `PoisonError::into_inner`, preserving access to the last available state rather than propagating a lock-poisoning failure.

## Restart Coordination

The service exposes two restart-related methods.

### awaiting_restart

`awaiting_restart()` returns a clone of the pending `DeliveryRef`, if a previously applied configuration changed the effective feature set. The delivery reference lets surrounding delivery handling correlate the restart requirement with the original command.

### restart_reported

`restart_reported()` clears `awaiting_restart` and persists the updated state atomically. It does not resolve or activate flags itself; activation occurs when the process restarts and loads the state again.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> AwaitingRestart: apply changes effective flags
    Running --> Running: apply leaves effective flags unchanged
    AwaitingRestart --> AwaitingRestart: apply another changed configuration
    AwaitingRestart --> Running: restart_reported
    Running --> Running: load after restart resolves persisted flags
```

## End-To-End Interaction

The typical control-plane-to-client lifecycle is:

1. A feature flag delivery reaches the client through the command and delivery processing layers.
2. The delivery handler constructs a `FeatureFlagsMessage` and calls `apply`.
3. The service filters malformed entries and persists the accepted state.
4. The caller observes `Unchanged` or `RestartRequired`.
5. If a restart is required, the delivery remains associated with `awaiting_restart`.
6. Client restart causes `load` to resolve the persisted configuration for the current binary version.
7. After successful restart reporting, the caller invokes `restart_reported` to clear the pending delivery reference.

```mermaid
sequenceDiagram
    participant Controller as "Control Plane"
    participant Handler as "Feature Flags Handler"
    participant Service as "FeatureFlagsService"
    participant Disk as "State File"
    participant Client as "Client Process"

    Controller->>Handler: "Deliver FeatureFlagsMessage"
    Handler->>Service: "apply(machine, delivery, sequence, message)"
    Service->>Service: "Validate and resolve flags"
    Service->>Disk: "Persist state atomically"
    Service-->>Handler: "Unchanged or RestartRequired"
    alt "Restart required"
        Handler-->>Client: "Schedule or request restart"
        Client->>Service: "load(path, version)"
        Service->>Disk: "Read persisted state"
        Disk-->>Service: "FeatureFlagsState"
        Service->>Service: "Resolve effective flags"
        Client->>Service: "restart_reported()"
        Service->>Disk: "Clear awaiting restart atomically"
    else "No restart required"
        Handler-->>Client: "Continue with current flags"
    end
```

## Persistence And Failure Behavior

### Atomic Writes

Both `apply` and `restart_reported` use the shared `atomic_write` utility. The service serializes state as pretty JSON and includes the configured path in write errors. Persisting before updating the mutex-protected state avoids reporting an in-memory change that could not be recovered after a process failure.

### Read Failures

A load failure does not prevent client construction. The service logs the path and error, falls back to `FeatureFlagsState::default`, and resolves the safe default feature set.

### Invalid Flag Entries

Malformed JSON values and values with invalid semantic minimum versions are ignored individually. The service logs the flag name and value, then continues processing the remaining entries.

### Mutex Poisoning

State locks use `unwrap_or_else(PoisonError::into_inner)`. This permits recovery of the contained state after a panic in another thread. Filesystem and serialization errors remain ordinary `Result` failures because they affect whether durable state can be trusted.

## Integration Boundaries

The Feature Flags Service is part of the OpenFrame client service layer and relies on these neighboring concerns:

- **Feature flag models** define wire names, defaults, effective-version evaluation, and the persisted schema.
- **Delivery processing** supplies `DeliveryRef`, machine identity, and sequence values, and consumes the restart outcome.
- **Shared filesystem utilities** provide JSON reading, corrupt-file quarantine, and atomic writes.
- **Version comparison utilities** validate semantic minimum versions.
- **Client startup and restart orchestration** invoke `load` so persisted changes become active.
- **Feature-gated client services** read the `FeatureFlags` result to decide whether capabilities such as tool installation delivery, client updates, package auto-updates, or operating-system update reporting are enabled.

These boundaries keep configuration storage and activation bookkeeping separate from the services that consume the resulting feature decisions.

## Operational Considerations

- Treat the state file as client-owned durable state. It must be writable by the client service account.
- A changed raw configuration is not proof that a restart is needed; only a changed effective set produces `RestartRequired`.
- A pending `DeliveryRef` should not be cleared until the surrounding restart workflow has reported success.
- When diagnosing unexpected sequence behavior, verify that the requested machine identifier matches the persisted registration identifier.
- When diagnosing disabled features, inspect both the raw flag and the running client version because `min_version` can make an enabled flag ineffective.
- The service's startup fallback is deliberately conservative: unreadable configuration must not enable optional behavior accidentally.

## Summary

The Feature Flags Service is a durable, version-aware activation gate for the OpenFrame client. It validates remote flag definitions, resolves them against client version and feature defaults, persists accepted state atomically, and coordinates restart-required deliveries without activating new behavior mid-process. Its separation of persisted configuration from the currently running effective set provides predictable rollout behavior and safe recovery across restarts.
