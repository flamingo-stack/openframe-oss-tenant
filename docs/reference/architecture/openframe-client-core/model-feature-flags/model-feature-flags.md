# Model Feature Flags

The Model Feature Flags module defines the feature-toggle vocabulary and resolution rules used by the OpenFrame client. It converts server-provided flag data into a compact, typed runtime view that client services can query before processing deliveries, package updates, client updates, or operating-system reports.

The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed by this repository's OpenFrame client. See the [feature flags source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/feature_flags.rs) for the authoritative implementation.

## Purpose and Scope

Model Feature Flags has four responsibilities:

- Define the finite set of features understood by the client.
- Provide stable wire names and built-in defaults for those features.
- Deserialize a flag update message and persist the resolved state, including its sequence and restart dependency.
- Resolve server configuration against the running client version and expose constant-time enabled checks.

The module is a domain model rather than a transport or persistence layer. It does not fetch flags, publish messages, write state to disk, or restart the client. Those responsibilities belong to surrounding client services, including the feature-flags service and command handlers represented elsewhere in the client module tree.

## Architecture Overview

The model separates externally received data, persisted state, per-feature rules, and the runtime query object.

```mermaid
flowchart LR
    Server["Feature Flag Source"] --> Message["FeatureFlagsMessage"]
    Message --> State["FeatureFlagsState"]
    State --> Rules["BTreeMap of FeatureFlag Rules"]
    Rules --> Resolve["FeatureFlags::resolve"]
    Version["Running Client Version"] --> Resolve
    Resolve --> Runtime["FeatureFlags Runtime View"]
    Runtime --> Query["is_enabled Feature Query"]
```

### Main Types

| Type | Role | Important data |
| --- | --- | --- |
| `Feature` | Closed set of supported client capabilities | Five enum variants, stable names, and defaults |
| `FeatureFlagsMessage` | Incoming flag payload | A `BTreeMap<String, serde_json::Value>` named `flags` |
| `FeatureFlagsState` | Serializable client-side state | Machine identity, sequence, typed flags, and optional restart reference |
| `FeatureFlag` | Rule for one named feature | `enabled` and `minVersion` values |
| `FeatureFlags` | Resolved runtime view | A `HashSet<Feature>` containing enabled features |

## Supported Features

`Feature::ALL` is the canonical enumeration of supported flags. The current feature set is:

| Feature | Wire name | Default |
| --- | --- | --- |
| `DeliveryToolInstallation` | `delivery-tool-installation` | Disabled |
| `DeliveryClientUninstall` | `delivery-client-uninstall` | Disabled |
| `DeliveryClientUpdate` | `delivery-client-update` | Disabled |
| `PackageAutoUpdate` | `package-auto-update` | Disabled |
| `OsUpdateReport` | `os-update-report` | Enabled |

The wire names are part of the protocol contract. A server-provided map key must exactly match the value returned by `Feature::name()` to override a known feature. Unknown keys are retained in the serialized state map but are ignored when constructing the typed runtime view.

### Default Policy

The defaults are deliberately conservative for operations that install, remove, or update software. Operating-system update reporting is enabled by default. When a feature is absent from the supplied map, `FeatureFlags::resolve` uses this built-in policy.

```mermaid
flowchart TD
    Feature["Known Feature"] --> Present{{"Rule Present?"}}
    Present -->|"No"| Default["Use Feature Default"]
    Present -->|"Yes"| Version["Evaluate Minimum Version"]
    Version --> Eligible{{"Running Version Eligible?"}}
    Eligible -->|"No"| Default
    Eligible -->|"Yes"| Configured["Use Rule Enabled Value"]
    Default --> Result["Resolved Runtime State"]
    Configured --> Result
```

## Message and State Representation

### Incoming Messages

`FeatureFlagsMessage` represents an incoming payload with a `flags` map. Values are initially represented as `serde_json::Value`, which keeps the transport boundary flexible. The typed `FeatureFlag` representation is used by `FeatureFlagsState` after the surrounding service validates or converts the message contents.

This distinction allows the message model to mirror an external payload while the persisted state model provides a stable, typed representation for resolution.

### Persisted State

`FeatureFlagsState` is serializable and deserializable. Its fields are:

- `machine_id`: machine identity associated with the state. It defaults to an empty string when absent during deserialization.
- `sequence`: ordering value used by the surrounding delivery or state-management logic.
- `flags`: ordered map from wire name to `FeatureFlag`.
- `awaiting_restart`: optional `DeliveryRef` identifying a delivery whose effect requires a client restart. The field is omitted during serialization when it is absent.

The map uses `BTreeMap`, giving serialized state deterministic key ordering. The state derives equality, which supports comparison in persistence and service-level tests.

### Per-Feature Rules

`FeatureFlag` uses camel-case field names at the serialization boundary. Its logical fields are:

- `enabled`: whether the feature should be active when the client is eligible.
- `minVersion`: the minimum client version for which the rule applies. In Rust code, this is stored as `min_version` and serialized using the module's `camelCase` naming rule.

The rule does not independently determine whether a feature exists. Resolution always starts from `Feature::ALL`, so only known features become queryable runtime capabilities.

## Version-Aware Resolution

`FeatureFlags::resolve` accepts the typed flag map and the running client version. It iterates over every member of `Feature::ALL`, looks up the feature's wire name, and applies the following decision process:

1. If no rule exists, use the feature's default.
2. If a rule exists and the running version meets or exceeds `min_version`, use the rule's `enabled` value.
3. If either version cannot be parsed, fall back to the feature's default.
4. If the running version equals the development-client sentinel, bypass minimum-version gating and use the rule's `enabled` value directly.
5. Add the feature to the runtime `HashSet` only when the final result is enabled.

Version comparison is delegated to the client's shared version-comparator utilities, specifically `parse_version` and `precedence`. This keeps feature resolution consistent with other client version decisions.

```mermaid
sequenceDiagram
    participant Service as Feature Flags Service
    participant State as Feature Flags State
    participant Resolver as Feature Flags Resolver
    participant Comparator as Version Comparator
    participant Consumer as Client Consumer
    Service->>State: Receive or load typed rules
    Service->>Resolver: resolve flags and running version
    Resolver->>Resolver: Iterate through Feature::ALL
    Resolver->>Comparator: Parse running and minimum versions
    Comparator-->>Resolver: Comparable versions or parse failure
    Resolver->>Resolver: Apply default or configured enabled value
    Resolver-->>Service: FeatureFlags runtime view
    Service-->>Consumer: Query is_enabled(feature)
```

### Development Version Behavior

The resolver treats the configured development-client version specially. When the running version equals `DEV_CLIENT_VERSION`, a valid `FeatureFlag` uses its `enabled` value without requiring the running version to satisfy `min_version`. This supports development and testing against rules that may target a released client version.

This bypass does not change the behavior for missing rules or malformed version values: missing features still use their defaults, and a rule must still be present for its configured `enabled` value to be considered.

## Runtime Queries

The resolved `FeatureFlags` type stores only enabled features in a `HashSet`. Consumers call `is_enabled(feature)` with a typed `Feature` value. This design provides:

- Compile-time restriction to known feature identifiers.
- Fast membership checks.
- No repeated parsing or version comparison during normal client operations.
- A clear separation between configuration resolution and feature use.

A consumer should resolve flags when configuration changes or when state is loaded, then pass the resulting runtime view to the service that needs to gate behavior. Consumers should not recreate wire-name strings or duplicate the minimum-version policy.

## End-to-End Processing Flow

```mermaid
flowchart TD
    Input["Incoming Flags Payload"] --> Decode["Decode Message Values"]
    Decode --> Typed["Build Typed Feature Flag State"]
    Typed --> Ordered["Track Sequence and Machine Identity"]
    Ordered --> Restart["Track Optional Restart Delivery"]
    Restart --> Resolve["Resolve Against Running Version"]
    Resolve --> Enabled["Store Enabled Features"]
    Enabled --> Gate["Gate Client Operations"]
    Gate --> Delivery["Tool Installation, Client Update, or Uninstall"]
    Gate --> Package["Package Auto Update"]
    Gate --> Report["Operating-System Update Report"]
```

The model itself stops at the resolved runtime state. Applying the state to operations, persisting it, acknowledging deliveries, and honoring `awaiting_restart` are responsibilities of the surrounding feature-flags service and command-processing components.

## Integration Boundaries

### Feature Flags Service

The module tree identifies a feature-flags service with operations for loading flags, applying updates, inspecting flags, tracking applied sequences, and reporting restart state. Model Feature Flags supplies that service with the types and pure resolution operations needed to implement those workflows:

- `FeatureFlagsState` is suitable for loaded or persisted state.
- `FeatureFlagsMessage` represents the incoming payload boundary.
- `FeatureFlags::resolve` creates the effective runtime policy.
- `FeatureFlags::is_enabled` supplies consumer queries.
- `FeatureFlagsState::awaiting_restart` carries restart-related delivery context.

### Command Handlers

The client tree also identifies a feature-flags command handler. That handler is expected to translate a command or delivery into service operations. The model does not know about command acknowledgement, retries, transport subjects, or process lifecycle decisions.

### Related Client Models

`FeatureFlagsState` refers to `DeliveryRef`, which is defined in the client's delivery model. The optional reference allows feature-flag application to be associated with a delivery without coupling the feature model to the delivery-processing implementation.

## Invariants and Edge Cases

- **Closed feature vocabulary:** Only variants listed in `Feature::ALL` can be enabled in the runtime set.
- **Unknown map entries:** Unknown keys do not cause a runtime feature to appear because resolution only iterates over known features.
- **Missing rules:** Missing entries use the feature-specific default.
- **Invalid versions:** If the running or minimum version cannot be parsed, resolution uses the feature-specific default rather than guessing eligibility.
- **Equal versions:** A running version equal to `min_version` is eligible because the comparison accepts equality.
- **Older versions:** An older running version cannot use the configured rule value and falls back to the default.
- **Disabled rules:** A valid, eligible rule can explicitly disable a feature even when its default is enabled.
- **Development builds:** The development sentinel bypasses the minimum-version comparison for present rules.
- **Deterministic state:** `BTreeMap` provides stable ordering for state representation, while `HashSet` provides efficient runtime membership checks.
- **Restart metadata:** `awaiting_restart` is optional and omitted from serialized output when not needed.

## Maintenance Guidance

When adding a feature, update the feature model as one cohesive change:

1. Add a new `Feature` variant.
2. Add it to `Feature::ALL`.
3. Add its stable wire name in `name()`.
4. Define its default in `default_enabled()`.
5. Add or update resolution and serialization tests.
6. Update the server-side producer and the client consumer that use the new wire name.

Do not add a feature only to the enum. Resolution deliberately depends on `Feature::ALL`; a variant omitted from that array will never be resolved or exposed as enabled.

When changing version behavior, preserve the fallback behavior for malformed versions and verify the development-client exception. Version policy changes can affect every feature because all rules pass through the same `FeatureFlag::effective` method.

## Summary

Model Feature Flags is the typed policy layer for client-side feature gating. It defines five stable capabilities, preserves server and persistence metadata, applies minimum-version and default rules, and exposes an efficient typed query API. Its implementation is part of OpenFrame OSS Library's `openframe_agent_lib` artifact at version `v0.0.5`, while this repository runs it as part of the OpenFrame client.