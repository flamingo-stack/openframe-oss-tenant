# Services Package Manager State

The Services Package Manager State module derives a normalized status for a package manager on the client machine. It combines three signals:

- The requested package manager identity.
- Whether that manager is detected on the host.
- Whether the manager is supported on the current operating system and execution context.

The result is a small, serializable state model used by package-manager reporting and update workflows. The implementation is part of the `openframe_agent_lib` client library consumed by the OpenFrame client in this repository.

[View the source implementation in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/state.rs)

## Module Scope

This module is intentionally a decision layer rather than a package-manager implementation. It does not install software, execute package-manager commands, or persist state. Instead, it translates lower-level presence and support checks into a stable `ManagerState` value.

The supported manager identities are defined by the package-manager core:

- `Brew`
- `Choco`
- `Winget`

Presence detection is delegated to the manager-specific logic. Support detection is delegated to the package-manager support logic. Keeping those concerns separate allows reporting and update code to consume one consistent state vocabulary.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Package Manager Caller"] --> StateOf["state_of"]
    StateOf --> ManagerId["ManagerId"]
    ManagerId --> Presence["Manager Presence Detection"]
    StateOf --> Support["Support Detection"]
    StateOf --> Session["Console User Signal"]
    Presence --> Resolve["State Resolution"]
    Support --> Resolve
    Session --> Resolve
    Resolve --> ManagerState["ManagerState"]
    ManagerState --> Consumer["Reports and Update Workflows"]
```

### Responsibilities

| Component | Responsibility |
| --- | --- |
| `ManagerId` | Identifies the package manager being evaluated. |
| `ManagerId::presence` | Determines whether the manager is present, absent, or indeterminate. |
| `support::is_supported` | Determines whether the manager is supported for the current platform. |
| `console_user_present` | Indicates whether an interactive console session is available. |
| `state_of` | Collects the signals asynchronously and delegates to the state decision logic. |
| `ManagerState` | Exposes the normalized result and its serialized representation. |

## Core Types

### `ManagerState`

`ManagerState` is a copyable, comparable, serializable enum with four values:

| Value | Meaning |
| --- | --- |
| `Present` | The manager was detected. Presence takes precedence over support and session status. |
| `Missing` | The manager is supported, was not detected, and an active console user session exists. |
| `Unsupported` | The manager is not supported in the current environment and was not positively detected. |
| `Unknown` | The available signals are insufficient to distinguish an actionable state. |

The enum uses uppercase serialization through Serde. For example, `Present` is serialized as `PRESENT`, and `Unknown` is serialized as `UNKNOWN`. This keeps wire-level values stable and visually distinct from Rust variant names.

### `ManagerId`

`ManagerId` identifies the manager passed to `state_of`. The currently exposed identities are `Brew`, `Choco`, and `Winget`. The identity determines which presence probe is used and which platform support rule is evaluated.

### `Presence`

The lower-level presence result has three values:

- `Present`: a manager installation was positively detected.
- `Absent`: the probe completed and did not find the manager.
- `Unknown`: the probe could not establish absence or presence.

`ManagerState` deliberately preserves the uncertainty represented by `Presence::Unknown` by returning `Unknown` unless a positive presence result has already established `Present`.

### Internal `Session`

The module converts the boolean `console_user_present` argument into an internal two-value session model:

- `Active` when a console user is present.
- `None` otherwise.

This prevents the public decision function from having to expose an implementation-specific session enum while still allowing the resolver to distinguish an actionable missing manager from an indeterminate one.

## Public API

### `state_of`

```rust
pub async fn state_of(id: ManagerId, console_user_present: bool) -> ManagerState
```

`state_of` is the module entry point. It performs the following operations:

1. Converts `console_user_present` into the internal session state.
2. Awaits `id.presence()` to run the manager-specific presence check.
3. Calls `support::is_supported(id)` for the current platform.
4. Resolves the collected signals into a `ManagerState`.
5. Returns the normalized state to the caller.

The function is asynchronous because at least one manager presence implementation can require asynchronous host inspection. Callers therefore need to await the result before publishing or acting on it.

## Decision Model

The resolver applies rules in a deliberate order. Positive detection is the strongest signal, followed by support, then the availability of an interactive session.

```mermaid
flowchart TD
    Start["Start With Manager Signals"] --> PresentCheck{"Manager Present?"}
    PresentCheck -->|"Yes"| Present["Return PRESENT"]
    PresentCheck -->|"No"| SupportedCheck{"Manager Supported?"}
    SupportedCheck -->|"No"| Unsupported["Return UNSUPPORTED"]
    SupportedCheck -->|"Yes"| PresenceCheck{"Presence Absent?"}
    PresenceCheck -->|"No, presence unknown"| Unknown["Return UNKNOWN"]
    PresenceCheck -->|"Yes"| SessionCheck{"Console User Present?"}
    SessionCheck -->|"Yes"| Missing["Return MISSING"]
    SessionCheck -->|"No"| Unknown
```

The equivalent precedence rules are:

1. Any `Presence::Present` result returns `ManagerState::Present`, even if support detection returns false or no console user is present.
2. If the manager is not supported and was not positively detected, the result is `ManagerState::Unsupported`.
3. A supported manager with `Presence::Absent` returns `ManagerState::Missing` only when a console user is present.
4. A supported manager with `Presence::Absent` and no console user returns `ManagerState::Unknown`.
5. `Presence::Unknown` returns `ManagerState::Unknown` for either session state when the manager was not positively detected.

## Decision Matrix

The following table shows the resolver behavior. `Present` is shown first because it short-circuits the other signals.

| Supported | Presence | Console User | Result |
| --- | --- | --- | --- |
| Either | `Present` | Either | `Present` |
| `false` | `Absent` | Either | `Unsupported` |
| `false` | `Unknown` | Either | `Unsupported` |
| `true` | `Absent` | Present | `Missing` |
| `true` | `Absent` | Absent | `Unknown` |
| `true` | `Unknown` | Either | `Unknown` |

This behavior avoids treating a manager as definitively missing when the host cannot provide the interactive context needed to make that conclusion. It also distinguishes an unsupported manager from a supported manager that is temporarily or operationally uncertain.

## Signal Collection Flow

```mermaid
sequenceDiagram
    participant Caller as Package Manager Caller
    participant State as State Resolver
    participant Manager as Manager Identity
    participant Support as Support Detector
    participant Resolver as Decision Logic

    Caller->>State: state_of(manager, console_user_present)
    State->>Manager: presence()
    Manager-->>State: Presence
    State->>Support: is_supported(manager)
    Support-->>State: supported boolean
    State->>Resolver: resolve(presence, supported, session)
    Resolver-->>State: ManagerState
    State-->>Caller: normalized state
```

## Integration With Package Manager Workflows

The module sits between host inspection and higher-level package-manager services:

- Package-manager update runners can use the result to decide whether an update operation is meaningful for a host.
- Package-manager report publishers can serialize the result as part of a machine or package-manager report.
- Report run managers can periodically refresh the state without duplicating platform-specific detection rules.
- Package adoption and update status flows can retain a distinction between unsupported, missing, and unknown environments.

These consumers should treat `Unknown` as uncertainty rather than as equivalent to `Missing` or `Unsupported`. In particular, a missing console session does not prove that a supported package manager is absent.

```mermaid
flowchart TD
    Host["Host Environment"] --> Detect["Presence and Support Signals"]
    Detect --> State["Services Package Manager State"]
    State --> Report["Package Manager Report Publisher"]
    State --> Update["Package Manager Update Runner"]
    State --> Adopt["Package Manager Adoption Flow"]
    Report --> Transport["Client Reporting Transport"]
    Update --> Outcome["Update or Deferred Outcome"]
    Adopt --> Outcome
```

## Operational Semantics

### Present Managers

A positively detected manager is reported as `PRESENT`. This is intentionally stronger than the support signal. A host may contain a manager that the current support policy does not classify as supported, but the state layer still reports the concrete fact that it is present.

### Missing Managers

`MISSING` is reserved for a supported manager that the presence probe reports as absent while a console user is available. This gives interactive workflows a sufficiently strong signal to consider installation or remediation.

### Unsupported Managers

`UNSUPPORTED` means that the manager is not supported by the current platform policy and no positive presence signal was received. It is not an indication that the manager is definitely absent when the presence probe reports `Present`; positive detection wins.

### Unknown Managers

`UNKNOWN` represents incomplete evidence. It occurs when:

- The manager is supported but no console user is present and the manager is absent.
- Presence detection itself returns `Unknown`.

Consumers should avoid destructive or irreversible actions based solely on this state. A later report with a different session or probe result may resolve the uncertainty.

## Error And Uncertainty Boundaries

The state module does not expose an error result. Instead, uncertainty is represented explicitly by `ManagerState::Unknown`. This keeps the public contract compact for reporting, but it means callers must preserve the semantic difference between an unknown state and a negative state.

The module also does not perform retries, caching, persistence, or logging. If a caller needs those behaviors, they belong around `state_of` or in the service that schedules and publishes package-manager reports.

## Testing Considerations

The source file includes a dedicated `state_tests` module. The most important test cases are the resolver boundaries:

- Presence overrides unsupported status.
- Unsupported managers become `Unsupported` when not present.
- Supported and absent managers become `Missing` only with an active console session.
- Supported and absent managers become `Unknown` without a console session.
- Unknown presence remains `Unknown` regardless of session state.
- Uppercase serialization matches the wire contract.

Testing should keep presence detection separate from decision testing. Manager-specific probes validate host inspection, while resolver tests validate the deterministic mapping of `(supported, presence, session)` to `ManagerState`.

## Maintenance Guidance

When changing this module:

1. Preserve the uppercase serialized values unless the wire contract is intentionally versioned.
2. Update the decision matrix and tests whenever a new manager state or signal is introduced.
3. Keep positive presence precedence explicit; changing it can alter reporting for managers installed outside the supported policy.
4. Treat session availability as an evidence boundary, not as proof that a manager is absent.
5. Keep manager-specific detection in the package-manager core rather than embedding platform checks in the state resolver.
6. Review report and update consumers when changing the meaning of `Unknown`, because those consumers may use it to defer work.

## Summary

Services Package Manager State provides the normalized decision point for package-manager availability. Its small state machine combines manager presence, platform support, and console-session availability to produce `Present`, `Missing`, `Unsupported`, or `Unknown`. The design favors explicit uncertainty and deterministic precedence, allowing reporting and package-management workflows to make consistent decisions without reimplementing host-detection logic.
