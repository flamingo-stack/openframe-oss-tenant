# Models Feature Flags

## Overview

The Models Feature Flags module defines the typed feature-toggle model used by the OpenFrame client. It converts remotely delivered flag values into a small, stable set of client capabilities, applies per-feature default behavior, and gates activation by the client version declared in each flag.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by the OpenFrame client bundled in OpenFrame OSS Tenant. Its source is [feature_flags.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/feature_flags.rs).

The model layer does not fetch flags, persist them, or apply operational side effects. Those responsibilities belong to the surrounding feature-flag service and command/listener components. This module supplies the messages, persisted state shape, feature catalog, and deterministic resolution logic that those components use.

## Responsibilities

The Models Feature Flags module is responsible for:

- Defining the supported feature catalog through `Feature`.
- Providing the wire name and built-in default for every supported feature.
- Representing incoming, loosely typed flag payloads with `FeatureFlagsMessage`.
- Representing persisted or exchanged resolved-state metadata with `FeatureFlagsState`.
- Representing an individual server-provided flag with `FeatureFlag`.
- Resolving server flags into an efficient `FeatureFlags` set.
- Enforcing minimum client-version gates.
- Providing a simple `is_enabled` query for downstream client behavior.

It intentionally does not define feature rollout storage, message transport, restart execution, or the handlers that react to a feature-flag command.

## Architecture Overview

The module sits between an external feature-flag payload and client services that need to decide whether an operation is allowed. The feature-flag service can retain the sequence and restart metadata in `FeatureFlagsState`, while operational code queries the compact `FeatureFlags` result.

```mermaid
flowchart LR
    Server["Feature Flag Source"] --> Message["FeatureFlagsMessage"]
    Message --> Raw["BTreeMap of Raw Values"]
    Raw --> Flags["FeatureFlag Records"]
    Flags --> Resolve["FeatureFlags::resolve"]
    Version["Running Client Version"] --> Resolve
    Defaults["Feature Defaults"] --> Resolve
    Resolve --> Enabled["Resolved Feature Set"]
    Enabled --> Query["FeatureFlags::is_enabled"]
    Query --> Services["Client Services"]
    State["FeatureFlagsState"] -.-> Service["Feature Flag Service"]
    Service -.-> Flags
```

## Feature Catalog

`Feature` is a copyable, hashable enumeration of the capabilities currently understood by the client. `Feature::ALL` is the authoritative iteration list used by resolution; adding a feature requires adding it to this array, its `name` mapping, and its `default_enabled` mapping.

| Feature variant | Wire name | Default | Intended capability |
|---|---|---:|---|
| `DeliveryToolInstallation` | `delivery-tool-installation` | Disabled | Delivery-driven tool installation. |
| `DeliveryClientUninstall` | `delivery-client-uninstall` | Disabled | Delivery-driven client uninstall. |
| `DeliveryClientUpdate` | `delivery-client-update` | Disabled | Delivery-driven client update. |
| `PackageAutoUpdate` | `package-auto-update` | Disabled | Automatic package updates. |
| `OsUpdateReport` | `os-update-report` | Enabled | Operating-system update reporting. |

The wire names are stable protocol identifiers. They are not Rust enum names and should be used when constructing or inspecting remote flag maps.

### Feature Naming

`Feature::name` returns a static string for each supported feature. Resolution looks up exactly this string in the supplied `BTreeMap`. Consequently, spelling and hyphenation are part of the compatibility contract.

### Default Behavior

`Feature::default_enabled` supplies the fallback when a flag is absent or cannot be evaluated against a valid version. Four delivery and package-update capabilities default to disabled. Operating-system update reporting defaults to enabled.

Defaults are applied per feature, rather than as a single global fallback, so an incomplete server payload remains deterministic and safe.

## Data Models

### Feature Flags Message

`FeatureFlagsMessage` is the inbound message envelope:

- `flags`: a `BTreeMap<String, serde_json::Value>` containing raw values keyed by feature wire name.

The raw value map allows the transport boundary to accept serialized payloads before the application converts entries into typed `FeatureFlag` records. This type does not itself validate, resolve, or filter the values.

### Feature Flag

`FeatureFlag` is the typed configuration for one feature:

- `enabled`: the desired on or off state.
- `min_version`: the minimum client version for which the flag is applicable.

The type derives serialization and deserialization with camel-case field names. Its serialized fields are therefore `enabled` and `minVersion`.

The private `effective` method combines these fields with the running client version and a feature default. It returns the configured `enabled` value only when the version comparison succeeds and the running version is at least the configured minimum.

### Feature Flags State

`FeatureFlagsState` represents the state associated with a flag update:

- `machine_id`: identifies the client machine. It defaults to an empty string when absent during deserialization.
- `sequence`: identifies the update sequence and supports ordered application.
- `flags`: maps wire names to typed `FeatureFlag` values.
- `awaiting_restart`: optionally stores a `DeliveryRef` when an update must wait for a restart. The field is omitted during serialization when it is `None`.

The state derives serialization, deserialization, equality, cloning, and a default implementation. The state model carries update bookkeeping; `FeatureFlags` carries the runtime query result.

### Resolved Feature Flags

`FeatureFlags` stores enabled features in a `HashSet<Feature>`. This keeps runtime checks independent of string keys and makes `is_enabled` a membership query.

The type derives `Default`, so an empty resolved set is available when no features are enabled. It does not expose the internal set for mutation; callers obtain it through `resolve` and inspect it through `is_enabled`.

## Resolution Algorithm

`FeatureFlags::resolve` accepts a map of typed flags and the running client version. It iterates over every member of `Feature::ALL` and applies the following rules:

1. Look up the feature's canonical wire name.
2. If no flag exists, use the feature's default.
3. If a flag exists, compare the running version with `min_version`.
4. Enable the feature only if both versions parse and the running version is not lower than the minimum, unless the development-version override applies.
5. Insert enabled features into the resulting `HashSet`.

Unknown keys in the input map are not included because resolution only iterates over the known catalog. This allows newer servers to send additional flags without automatically activating behavior that this client does not understand.

```mermaid
flowchart TD
    Start["Start Resolution"] --> Each["Iterate Feature::ALL"]
    Each --> Lookup["Look Up Canonical Wire Name"]
    Lookup --> Present{{"Flag Present?"}}
    Present -->|"No"| Default["Use Feature Default"]
    Present -->|"Yes"| Dev{{"Development Version?"}}
    Dev -->|"Yes"| Configured["Use enabled Value"]
    Dev -->|"No"| Parse["Parse Running and Minimum Versions"]
    Parse --> Valid{{"Both Versions Valid?"}}
    Valid -->|"No"| Fallback["Use Feature Default"]
    Valid -->|"Yes"| Minimum{{"Running Version Meets Minimum?"}}
    Minimum -->|"Yes"| Configured
    Minimum -->|"No"| Fallback
    Default --> Add{{"Effective Value Enabled?"}}
    Configured --> Add
    Fallback --> Add
    Add -->|"Yes"| Insert["Insert Feature"]
    Add -->|"No"| Next["Continue"]
    Insert --> Next
    Next --> More{{"More Features?"}}
    More -->|"Yes"| Each
    More -->|"No"| Result["Return FeatureFlags"]
```

## Version Gating

Version gating uses the shared version-comparator utilities `parse_version` and `precedence`. The configured flag is effective only when:

- the running version parses successfully,
- the minimum version parses successfully, and
- the running version has precedence greater than or equal to the minimum version.

If either version cannot be parsed, resolution falls back to the feature default rather than trusting the remote `enabled` value. This fail-safe behavior prevents malformed or incompatible version metadata from unexpectedly enabling a feature.

The development client version is a deliberate exception. When the running version equals the library's `DEV_CLIENT_VERSION`, the minimum-version check is bypassed and the configured `enabled` value is used directly. This supports development and local testing while leaving released clients subject to compatibility gates.

```mermaid
sequenceDiagram
    participant Input as Flag Input
    participant Resolver as Resolver
    participant Comparator as Version Comparator
    participant Client as Client Service
    Input->>Resolver: Provide feature flag and running version
    Resolver->>Resolver: Check development-version override
    alt Development version
        Resolver->>Client: Return configured enabled value
    else Released version
        Resolver->>Comparator: Parse and compare versions
        alt Valid and running version meets minimum
            Comparator-->>Resolver: Accept configured enabled value
            Resolver->>Client: Return effective value
        else Invalid or below minimum
            Comparator-->>Resolver: Reject configured value
            Resolver->>Client: Return feature default
        end
    end
```

## Runtime Interaction

The surrounding `services-feature-flags` component is the expected consumer of the model. It can load state, apply a flag update, expose the current flags, report whether a restart is awaited, and record the applied sequence. The listener command handlers provide the event-driven entry point for feature-flag messages. These components are outside this module, but the model establishes their shared data contract.

A typical runtime flow is:

1. A feature-flag update arrives in the client message pipeline.
2. The payload is represented as `FeatureFlagsMessage` or converted into `FeatureFlagsState`.
3. The service validates and orders the update using its sequence and machine metadata.
4. Typed flags are passed to `FeatureFlags::resolve` with the current client version.
5. The service records whether a restart is required using `awaiting_restart` when applicable.
6. Feature-specific services call `is_enabled` before performing gated work.

```mermaid
flowchart TD
    Incoming["Incoming Feature Flag Update"] --> Service["Feature Flags Service"]
    Service --> State["Load or Update FeatureFlagsState"]
    State --> Resolve["Resolve Against Running Version"]
    Resolve --> Runtime["Resolved FeatureFlags"]
    Runtime --> Delivery["Delivery Operations"]
    Runtime --> Package["Package Update Operations"]
    Runtime --> OsReport["OS Update Reporting"]
    State --> Restart{{"Restart Required?"}}
    Restart -->|"Yes"| Pending["Record awaiting_restart"]
    Restart -->|"No"| Applied["Keep Applied State"]
```

## Public API Summary

| Item | Role |
|---|---|
| `Feature` | Enumerates supported capabilities. |
| `Feature::ALL` | Defines the complete catalog traversed during resolution. |
| `Feature::name` | Returns the stable wire identifier. |
| `Feature::default_enabled` | Returns the safe fallback for a feature. |
| `FeatureFlagsMessage` | Holds raw incoming flag values. |
| `FeatureFlagsState` | Holds machine, sequence, typed flags, and restart metadata. |
| `FeatureFlag` | Defines one feature's configured state and minimum version. |
| `FeatureFlags` | Holds the resolved enabled-feature set. |
| `FeatureFlags::resolve` | Computes effective features for a running client version. |
| `FeatureFlags::is_enabled` | Tests whether one known feature is enabled. |

## Operational Considerations

### Compatibility

Treat feature wire names, serialized field names, and `Feature::ALL` as protocol surface. Renaming a wire name or changing a default changes behavior for clients that receive partial, old, or future payloads.

### Safe Failure

Malformed version data disables a configured feature unless that feature's default is enabled. Missing flags also use defaults. This is safer than treating malformed remote data as permission to activate new behavior.

### Unknown Features

Unknown map entries are ignored by resolution. Supporting a new feature requires a client implementation and an explicit addition to the `Feature` catalog; sending a new key alone cannot activate behavior.

### Restart Coordination

`awaiting_restart` is optional and references `DeliveryRef`, allowing the surrounding service to distinguish a flag update that is applied immediately from one whose effect is deferred until restart. The model records this state but does not restart the client.

### Testing Focus

Tests for this module should cover:

- every feature's canonical wire name;
- every feature's default;
- absent flags;
- unknown flag keys;
- enabled and disabled configured values;
- valid minimum-version matches;
- running versions below the minimum;
- malformed running or minimum versions;
- the development-version override; and
- serialization and deserialization of camel-case `FeatureFlag` fields and optional restart metadata.

## Dependency Boundary

The module directly depends on:

- `serde` and `serde_json` for wire and state serialization;
- the sibling delivery model for `DeliveryRef`;
- the client configuration's development-version constant; and
- shared version-comparison utilities for parsing and precedence.

At the repository level, this code is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact, pinned by OpenFrame OSS Tenant at version `v0.0.5`. The tenant runs the model as part of its OpenFrame client service rather than reimplementing the feature-flag rules locally.

## Summary

Models Feature Flags provides the typed policy boundary for client capabilities. It keeps the supported feature set explicit, applies predictable defaults, honors minimum client versions, preserves update metadata, and exposes a small runtime query API. The surrounding client services are responsible for transport, persistence, restart handling, and side effects; this module makes their feature decisions consistent and version-aware.
