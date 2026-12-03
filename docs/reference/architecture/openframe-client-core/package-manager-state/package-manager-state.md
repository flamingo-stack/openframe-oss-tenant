# Package Manager State

The Package Manager State module classifies the operational state of a package manager on the client machine. It combines three signals:

- Whether the manager is supported on the current operating system.
- Whether the manager is detected as present, absent, or indeterminate.
- Whether a console user is currently present.

The module returns a small, serializable state vocabulary: `PRESENT`, `MISSING`, `UNSUPPORTED`, or `UNKNOWN`. It is implemented in the `openframe_agent_lib` Rust client library and runs as part of the OpenFrame client packaged by OpenFrame OSS Tenant.

## Scope And Ownership

The module is implemented by the OpenFrame OSS Library and consumed by this repository's client application. The source file is [`state.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/state.rs).

The module exposes two relevant public elements:

- `ManagerState`: the externally visible classification.
- `state_of`: the asynchronous decision function that produces a classification for a `ManagerId`.

The neighboring package-manager components provide the inputs and related operations. `ManagerId` identifies supported managers such as Brew, Choco, and Winget. `Presence` represents detection output, while `is_supported` evaluates platform support. Package adoption, package updates, reporting, and update-gate behavior are separate responsibilities and consume or publish package-manager information around this state decision.

## Architectural Role

Package Manager State is a decision boundary between low-level package-manager detection and higher-level client behavior. It does not install, update, or remove packages. Instead, it normalizes detection and platform capability into a stable result that can be reported or used by package-management workflows.

```mermaid
flowchart LR
    ManagerId["Manager Identifier"] --> Presence["Presence Detection"]
    ManagerId --> Support["Platform Support Check"]
    Console["Console User Signal"] --> State["Package Manager State"]
    Presence --> State
    Support --> State
    State --> Consumers["Package Reporting And Package Workflows"]
```

## Core Types

### Manager State

`ManagerState` is an enum with uppercase serialized names:

| Variant | Serialized Value | Meaning |
|---|---|---|
| `Present` | `PRESENT` | The manager is detected as available. |
| `Missing` | `MISSING` | The manager is supported, a console user is active, and the manager is not detected. |
| `Unsupported` | `UNSUPPORTED` | The manager is not supported on the current platform. |
| `Unknown` | `UNKNOWN` | The result cannot be determined safely, typically because no console user is present or detection itself is inconclusive. |

The type derives `Copy`, `Clone`, `Debug`, `PartialEq`, `Eq`, and `Serialize`. Serialization uses `serde` with `rename_all = "UPPERCASE"`, making the values suitable for transport in client reports and messages.

### Manager Identifier

`state_of` accepts a `ManagerId`. The currently defined identifiers are:

- `Brew`
- `Choco`
- `Winget`

The identifier is passed to both the presence detector and the support check, ensuring that the two input signals refer to the same package manager.

### Presence

Presence detection returns one of three values:

- `Present`: the manager was found.
- `Absent`: the manager was not found.
- `Unknown`: detection could not establish a reliable answer.

An absent manager is only classified as `MISSING` when the manager is supported and a console user is present. Otherwise, the module deliberately preserves uncertainty as `UNKNOWN`.

## Decision Algorithm

The public `state_of` function first converts its Boolean `console_user_present` argument into an internal session value. It then awaits `id.presence()` and evaluates `support::is_supported(id)` before passing all three signals to the internal resolver.

```mermaid
flowchart TD
    Start["state_of Called"] --> SessionCheck{{"Console User Present?"}}
    SessionCheck -->|"Yes"| Active["Session Active"]
    SessionCheck -->|"No"| NoSession["Session None"]
    Active --> Inputs["Collect Presence And Support"]
    NoSession --> Inputs
    Inputs --> PresentCheck{{"Presence Present?"}}
    PresentCheck -->|"Yes"| Present["Return PRESENT"]
    PresentCheck -->|"No"| SupportCheck{{"Manager Supported?"}}
    SupportCheck -->|"No"| Unsupported["Return UNSUPPORTED"]
    SupportCheck -->|"Yes"| PresenceCheck{{"Presence Absent?"}}
    PresenceCheck -->|"No, Unknown"| Unknown["Return UNKNOWN"]
    PresenceCheck -->|"Yes"| SessionResult{{"Session Active?"}}
    SessionResult -->|"Yes"| Missing["Return MISSING"]
    SessionResult -->|"No"| Unknown
```

## Resolution Rules

The resolver applies rules in precedence order. Presence takes precedence over support and session status when it is `Present`.

| Supported | Presence | Session | Result | Rationale |
|---|---|---|---|---|
| Either | `Present` | Either | `PRESENT` | A detected manager is available regardless of session state or support signal. |
| `false` | `Absent` or `Unknown` | Either | `UNSUPPORTED` | The platform does not support this manager. |
| `true` | `Absent` | Active | `MISSING` | A supported manager is not present while an interactive user session exists. |
| `true` | `Absent` | None | `UNKNOWN` | Absence cannot be treated as a definitive installation result without a console session. |
| `true` | `Unknown` | Either | `UNKNOWN` | Detection did not establish presence or absence. |

This ordering is significant. For example, a `Present` result remains `PRESENT` even if the support check returns false. That behavior reflects the resolver's explicit precedence rule: observed presence is stronger than the platform-support classification.

## Component Interaction

```mermaid
sequenceDiagram
    participant Caller as Package Workflow
    participant State as Package Manager State
    participant Manager as Manager Identifier
    participant Support as Support Module
    participant Detector as Presence Detector

    Caller->>State: state_of(manager, console_user_present)
    State->>State: Map Boolean To Session
    State->>Manager: presence()
    Manager->>Detector: Detect Manager Presence
    Detector-->>Manager: Presence
    State->>Support: is_supported(manager)
    Support-->>State: Supported Boolean
    State->>State: Resolve Presence, Support, And Session
    State-->>Caller: ManagerState
```

## API Behavior

### `state_of`

```text
state_of(id: ManagerId, console_user_present: bool) -> ManagerState
```

`state_of` is asynchronous because presence detection is asynchronous. Callers provide the package-manager identifier and the current console-user signal. The function owns the combination of detection, support evaluation, and state resolution, so callers do not need to duplicate the decision matrix.

The function does not expose an error result in the documented signature. An indeterminate presence result is represented explicitly as `UNKNOWN`, allowing callers to distinguish uncertainty from a failed operation or a missing manager.

### `ManagerState`

`ManagerState` is value-like and can be copied, compared, debug-printed, and serialized. Its uppercase wire representation should be treated as the stable integration form when the value crosses a reporting or messaging boundary.

## State Flow Through Package Management

Package Manager State sits alongside, rather than inside, package adoption and package update execution. A typical higher-level flow is:

```mermaid
flowchart TD
    Request["Package Workflow Request"] --> Identify["Select ManagerId"]
    Identify --> Evaluate["Evaluate Package Manager State"]
    Evaluate -->|"PRESENT"| Operate["Continue Package Operation"]
    Evaluate -->|"MISSING"| Provision["Consider Manager Provisioning Or Remediation"]
    Evaluate -->|"UNSUPPORTED"| Skip["Skip Unsupported Manager"]
    Evaluate -->|"UNKNOWN"| Report["Report Indeterminate State"]
    Operate --> Result["Publish Package Result"]
    Provision --> Result
    Skip --> Result
    Report --> Result
```

The precise action for each result belongs to the calling workflow. This module only establishes the classification and does not prescribe remediation.

## Invariants And Design Intent

- **Presence is authoritative when positive.** A detected manager is reported as `PRESENT` without requiring an active console session.
- **Unsupported is explicit.** A manager that is not supported is not reported as missing merely because it is absent.
- **No-session absence is cautious.** Without a console user, absence becomes `UNKNOWN`, avoiding a potentially misleading `MISSING` report.
- **Detection uncertainty is preserved.** `Presence::Unknown` maps to `UNKNOWN` when the manager is otherwise supported.
- **The result is serialization-friendly.** Uppercase enum values provide a compact, stable representation for client telemetry and package-manager reports.
- **The module is side-effect free at the resolution boundary.** The resolver classifies inputs; installation and update side effects are handled by other package-manager services.

## Testing Considerations

The source declares a colocated test module through `state_tests.rs`. Tests should cover the complete decision table, especially the precedence and uncertainty cases:

1. Every `Present` input returns `PRESENT` for both session values.
2. An unsupported manager returns `UNSUPPORTED` for absent and unknown presence.
3. A supported and absent manager returns `MISSING` with an active console user.
4. A supported and absent manager returns `UNKNOWN` without a console user.
5. A supported manager with unknown presence returns `UNKNOWN` for either session value.
6. Serialized values use uppercase names.

These cases protect the behavioral contract without coupling tests to package installation commands or platform-specific remediation.

## Operational Troubleshooting

When a report contains `UNKNOWN`, inspect the inputs before treating it as an installation failure:

- Confirm whether a console user was detected.
- Check whether the manager's presence detector can run in the current execution context.
- Distinguish `Presence::Unknown` from `Presence::Absent`.
- Verify that the `ManagerId` matches the package manager being reported.
- Confirm the platform-support rules used by `is_supported`.

A `MISSING` result is more specific than `UNKNOWN`: it means the manager is supported, detection returned absence, and a console user was present. An `UNSUPPORTED` result reflects platform capability rather than an installation attempt.

## Relationship To The OpenFrame Client

The module is part of the Rust OpenFrame client library consumed by the `openframe-client` client application. In this repository, that client is delivered as the `openframe-client` service image and deployed with the tenant stack. The Package Manager State module itself is supplied by the pinned `openframe_agent_lib` dependency from OpenFrame OSS Library, version `v0.0.5` according to the repository dependency graph.

For implementation details, consult the verified upstream [`state.rs` source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/state.rs). For package installation, update ordering, or report publication behavior, consult the corresponding package-manager services in the OpenFrame OSS Library rather than extending this state-classification module.
