# Models Feature Flags

## Introduction

The Models Feature Flags module defines the client-side representation and evaluation rules for remotely controlled OpenFrame client capabilities. It is implemented in the OpenFrame OSS Library's Rust client and consumed at runtime by this repository's OpenFrame client application.

The module separates three concerns:

- **Wire data**: `FeatureFlagsMessage` accepts a map of flag names to JSON values.
- **Persisted state**: `FeatureFlagsState` records the machine, update sequence, typed flags, and any delivery waiting for restart.
- **Runtime evaluation**: `FeatureFlags` resolves the typed flag map against the running client version and exposes membership checks through `is_enabled`.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library version `7.0.11`. See the verified source file in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/feature_flags.rs).

## Module Role

Models Feature Flags is a small domain-model module rather than a transport or persistence service. It does not fetch flags, publish messages, write state to disk, or restart the client. Those responsibilities belong to surrounding client services and command handlers. The module provides the stable types and deterministic rules those services use to interpret feature-flag updates.

At runtime, the feature-flags service can use these models to accept an update, retain its sequence and delivery metadata, resolve effective capabilities for the current binary, and answer feature checks. The module itself only performs the data modeling and resolution steps shown below.

```mermaid
flowchart LR
    Source["Remote Feature Flag Update"] --> Message["FeatureFlagsMessage"]
    Message --> State["FeatureFlagsState"]
    State --> Resolver["FeatureFlags::resolve"]
    Version["Running Client Version"] --> Resolver
    Resolver --> Runtime["FeatureFlags"]
    Runtime --> Check["FeatureFlags::is_enabled"]
    Check --> Client["Client Behavior"]
```

## Architecture Overview

```mermaid
flowchart TD
    subgraph models["Models Feature Flags"]
        Feature["Feature Enum"]
        Flag["FeatureFlag"]
        Message["FeatureFlagsMessage"]
        State["FeatureFlagsState"]
        Resolved["FeatureFlags"]
    end
    Delivery["DeliveryRef"] --> State
    Message --> State
    State --> Flag
    Feature --> Resolved
    Flag --> Resolved
    Version["Client Version"] --> Resolved
    Resolved --> Consumers["Client Services and Handlers"]
```

### Main Types

| Type | Purpose | Important behavior |
| --- | --- | --- |
| `Feature` | Enumerates supported capabilities. | Defines the canonical wire name and default for each capability. |
| `FeatureFlag` | Represents one typed flag value. | Combines `enabled` with a minimum supported client version. |
| `FeatureFlagsMessage` | Represents an incoming update payload. | Carries arbitrary JSON values keyed by flag name before a surrounding layer converts or validates them. |
| `FeatureFlagsState` | Represents serialized client-side flag state. | Stores `machine_id`, `sequence`, typed flags, and optional restart delivery metadata. |
| `FeatureFlags` | Represents the effective runtime set. | Stores only enabled known features in a `HashSet`. |

## Supported Features

`Feature::ALL` is the authoritative list used by `FeatureFlags::resolve`. It currently contains five capabilities:

| Feature | Wire name | Default | Intended capability area |
| --- | --- | --- | --- |
| `DeliveryToolInstallation` | `delivery-tool-installation` | Disabled | Delivery-driven tool installation. |
| `DeliveryClientUninstall` | `delivery-client-uninstall` | Disabled | Delivery-driven client removal. |
| `DeliveryClientUpdate` | `delivery-client-update` | Disabled | Delivery-driven client updates. |
| `PackageAutoUpdate` | `package-auto-update` | Disabled | Automatic package updates. |
| `OsUpdateReport` | `os-update-report` | Enabled | Operating-system update reporting. |

The wire names are deliberately stable string identifiers. Code should use `Feature::name()` rather than duplicating these strings. Adding a feature requires updating the enum, `Feature::ALL`, `name`, and `default_enabled`; otherwise resolution will not expose the new capability consistently.

## Data Model

### Incoming Feature Flag Message

`FeatureFlagsMessage` contains one field:

```rust
pub struct FeatureFlagsMessage {
    pub flags: BTreeMap<String, Value>,
}
```

The map preserves deterministic key ordering through `BTreeMap`, while `serde_json::Value` allows the message boundary to accept JSON-shaped values. The message type is therefore a transport-facing envelope, not the final runtime representation. A surrounding service is responsible for interpreting the values as `FeatureFlag` records before placing them in `FeatureFlagsState`.

### Persisted Feature Flag State

`FeatureFlagsState` is serializable and deserializable. Its fields are:

| Field | Type | Serialization behavior |
| --- | --- | --- |
| `machine_id` | `String` | Defaults to an empty string when absent. |
| `sequence` | `i64` | Required state sequence for the update. |
| `flags` | `BTreeMap<String, FeatureFlag>` | Stores typed flags by their wire name. |
| `awaiting_restart` | `Option<DeliveryRef>` | Omitted from serialized output when absent. |

`FeatureFlagsState` derives `Default`, so a new state starts with an empty machine identifier, sequence zero, no flags, and no pending restart delivery. The module does not itself enforce sequence ordering or persistence policy; those decisions remain with the feature-flags service and its surrounding delivery workflow.

### Individual Flag Records

`FeatureFlag` uses camel-case field names at the serialization boundary:

```json
{
  "enabled": true,
  "minVersion": "1.4.0"
}
```

The `enabled` value expresses the desired capability state. The `minVersion` value limits that state to clients whose running version is new enough to understand and safely use the capability.

## Resolution Semantics

`FeatureFlags::resolve` converts a typed flag map and a running client version into an effective `FeatureFlags` value. The algorithm considers every member of `Feature::ALL` and applies the following precedence:

1. Look up the feature by `Feature::name()`.
2. If no flag exists, use the feature's built-in default.
3. If a flag exists, evaluate its `enabled` value against `min_version`.
4. Insert the feature into the runtime `HashSet` only when the effective result is enabled.
5. Ignore unknown map keys because resolution iterates over the known feature list, not over arbitrary input keys.

```mermaid
flowchart TD
    Start["Resolve Flags"] --> Known["Iterate Feature::ALL"]
    Known --> Lookup["Look Up Canonical Feature Name"]
    Lookup --> Missing{{"Flag Present?"}}
    Missing -->|"No"| Default["Use Feature Default"]
    Missing -->|"Yes"| Dev{{"Development Version?"}}
    Dev -->|"Yes"| Direct["Use enabled"]
    Dev -->|"No"| Parse["Parse Running and Minimum Versions"]
    Parse --> Comparable{{"Both Versions Valid?"}}
    Comparable -->|"No"| Fallback["Use Feature Default"]
    Comparable -->|"Yes"| Compare["Compare Version Precedence"]
    Compare --> Minimum{{"Running Version Meets Minimum?"}}
    Minimum -->|"Yes"| Direct
    Minimum -->|"No"| Fallback
    Default --> Include{{"Effective Value Enabled?"}}
    Direct --> Include
    Fallback --> Include
    Include -->|"Yes"| Insert["Insert Feature"]
    Include -->|"No"| Next["Continue"]
    Insert --> Next
    Next --> Finish["Return FeatureFlags"]
```

### Version Gating

The private `FeatureFlag::effective` method applies version gating as follows:

- When the running version equals `DEV_CLIENT_VERSION`, the minimum-version check is bypassed and `enabled` is returned directly. This supports development-client testing without requiring a release-style version comparison.
- For normal versions, both the running version and `min_version` must be parseable by the shared version comparator.
- If both versions parse, the configured value is used only when the running version has precedence greater than or equal to the minimum version.
- If either version cannot be parsed, the feature's built-in default is used rather than trusting a potentially incompatible remote setting.

This fallback is intentionally conservative for features whose default is disabled, while preserving the enabled default for `OsUpdateReport`.

### Runtime Checks

`FeatureFlags::is_enabled` performs a membership lookup in the resolved `HashSet<Feature>`. It does not reparse versions or consult raw flag records. Consequently, callers should resolve a new `FeatureFlags` value whenever the running version or source state changes.

## Update And Restart Flow

The model types support a delivery-oriented update lifecycle, while the actual orchestration is handled outside this module. `FeatureFlagsState::awaiting_restart` can associate a pending `DeliveryRef` with a state update that cannot be considered fully applied until the client restarts.

```mermaid
sequenceDiagram
    participant Server as Feature Flag Source
    participant Handler as Feature Flags Handler
    participant State as Feature Flags State
    participant Resolver as Runtime Resolver
    participant Client as Client Runtime

    Server->>Handler: Send flags map
    Handler->>State: Decode and record sequence
    Handler->>Resolver: Resolve typed flags and running version
    Resolver-->>Client: Effective FeatureFlags
    Client->>Client: Check is_enabled before gated behavior
    alt Restart required
        Handler->>State: Store awaiting_restart delivery
        Client-->>Handler: Restart reported
        Handler->>State: Clear or settle pending delivery
    else No restart required
        Handler-->>Server: Report applied result
    end
```

The source code provided for this module does not define the handler's acknowledgment protocol or the persistence implementation. Those behaviors should be documented with the surrounding feature-flags service and delivery models when their source is available.

## Integration With the Client

The module tree identifies the following adjacent integration points:

- **Feature Flags Service**: Owns loading, applying, restart-waiting state, and restart reporting around these models.
- **Feature Flags Handler**: Receives feature-flag commands and delegates application to the service layer.
- **Delivery Models**: Supply `DeliveryRef`, which allows a state record to identify a delivery associated with a pending restart.
- **Version Comparator Utilities**: Supply `parse_version` and `precedence`, ensuring feature gating follows the client's shared version semantics.
- **Configuration Update Constants**: Supply `DEV_CLIENT_VERSION`, which identifies the development build that bypasses minimum-version gating.

These integrations are dependencies of the implementation, but Models Feature Flags remains independent of network clients, storage engines, and process-control APIs.

## Public API Reference

| API | Description |
| --- | --- |
| `Feature::ALL` | Lists every feature evaluated by the resolver. |
| `Feature::name` | Returns the stable wire name for a feature. |
| `Feature::default_enabled` | Returns the fallback state for a feature. |
| `FeatureFlags::resolve` | Builds effective runtime flags from typed records and a running version. |
| `FeatureFlags::is_enabled` | Tests whether a resolved feature is active. |
| `FeatureFlagsMessage` | Defines the incoming JSON-value flag envelope. |
| `FeatureFlagsState` | Defines serializable state for machine, sequence, flags, and restart metadata. |
| `FeatureFlag` | Defines one enabled state and minimum version pair. |

## Operational Considerations

### Adding A Feature

When introducing a new capability:

1. Add a variant to `Feature`.
2. Add it to `Feature::ALL`.
3. Assign its canonical wire name in `Feature::name`.
4. Choose a safe fallback in `Feature::default_enabled`.
5. Add tests for missing flags, valid minimum versions, invalid versions, and development-version behavior.
6. Coordinate the name and `minVersion` contract with the producer of `FeatureFlagsMessage`.

### Handling Unknown Flags

Unknown keys are retained only in the incoming message or state map. They are not included in the resolved runtime set because `resolve` iterates over the known `Feature::ALL` list. This allows newer servers to send flags that an older client does not understand without enabling unspecified behavior.

### Handling Invalid Versions

Invalid running or minimum versions do not cause resolution to fail. The resolver uses the feature default. This makes resolution total and prevents malformed configuration from activating a feature unexpectedly.

### Determinism And Safety

The use of `BTreeMap` provides stable ordering for serialized and traversed flag records, while `HashSet` provides efficient runtime membership checks. The resolver does not mutate the input map, and the effective runtime object contains only recognized features.

## Testing Focus

Tests for Models Feature Flags should cover the observable contract rather than implementation details:

- Every `Feature::ALL` member has a stable, unique wire name.
- Default states match the intended safe behavior.
- Missing flags resolve to their feature defaults.
- Enabled flags apply when the running version meets `minVersion`.
- Flags fall back to defaults when the running version is below the minimum.
- Malformed version strings fall back to defaults.
- The development client version uses the configured `enabled` value without minimum-version gating.
- Unknown flag names do not appear in the resolved feature set.
- Serialization uses `minVersion` and omits absent `awaitingRestart` state as configured by the derived serde behavior.

## Summary

Models Feature Flags is the typed boundary between remotely supplied capability configuration and the OpenFrame client behaviors that consume effective feature checks. Its central guarantee is deterministic, version-aware resolution: known features use explicit configuration only when compatible with the running client, while missing or malformed configuration falls back to a feature-specific default. Surrounding services provide transport, persistence, delivery, and restart orchestration; this module supplies the shared data contract and evaluation rules.
