# Package Manager State

The Package Manager State module classifies the operational state of a package manager on the client machine. It combines three signals: the manager's detected presence, whether the manager is supported on the current platform, and whether a console user is currently present.

The module is implemented in the OpenFrame OSS Library's Rust client and is consumed at runtime by this repository's OpenFrame client. Its source is available in [`state.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/state.rs).

## Purpose And Scope

Package Manager State provides a small, deterministic decision layer for package-manager discovery and reporting. It does not install, remove, or update packages. Instead, it answers whether a manager is:

- **Present**: The manager was detected, regardless of support or user-session state.
- **Missing**: The manager is supported, was not detected, and an interactive console user is present.
- **Unsupported**: The manager is not supported on the current operating system or platform.
- **Unknown**: The available signals are insufficient to distinguish a missing manager from an unavailable user session, or presence detection itself is inconclusive.

The resulting enum is serializable with uppercase wire values: `PRESENT`, `MISSING`, `UNSUPPORTED`, and `UNKNOWN`.

## Architectural Context

The module sits between package-manager detection and higher-level package-manager reporting or orchestration. The `ManagerId` and `Presence` types come from the package-manager core module, while platform support is evaluated by the package-manager support module.

```mermaid
flowchart LR
    ManagerId["Manager Identifier"] --> StateOf["state_of()"]
    Presence["Presence Detection"] --> StateOf
    Support["Platform Support Check"] --> StateOf
    Console["Console User Signal"] --> StateOf
    StateOf --> ManagerState["Manager State"]
    ManagerState --> Report["Package Manager Reporting"]
    ManagerState --> Update["Package Manager Operations"]
```

The implementation is part of the `openframe_agent_lib` Rust artifact supplied by the OpenFrame OSS Library. In this repository, the client application assembles that library functionality into the OpenFrame client runtime.

## Core Types

### ManagerState

`ManagerState` is the public result type:

| Variant | Serialized Value | Meaning |
| --- | --- | --- |
| `Present` | `PRESENT` | Presence detection succeeded. This result takes precedence over support and session signals. |
| `Missing` | `MISSING` | The manager is supported, absent, and a console user is available. |
| `Unsupported` | `UNSUPPORTED` | The manager is not supported on the current platform. |
| `Unknown` | `UNKNOWN` | Presence is inconclusive, or the manager is absent while no console user is available. |

The enum derives `Debug`, `Clone`, `Copy`, `PartialEq`, `Eq`, and `Serialize`. The `Serialize` implementation applies uppercase names through `serde`'s `rename_all = "UPPERCASE"` attribute.

### ManagerId

`ManagerId` identifies the package-manager implementation being evaluated. The supported identifiers exposed by the package-manager core are:

- `Brew`
- `Choco`
- `Winget`

The state module does not inspect these identifiers directly. It passes the identifier to presence detection and support evaluation.

### Presence

`Presence` represents the result of manager discovery:

- `Present`: The executable or manager installation was detected.
- `Absent`: The manager was not detected.
- `Unknown`: Detection could not establish a reliable result.

### Session

The module derives an internal session value from the `console_user_present` boolean passed to `state_of`:

- `true` becomes `Session::Active`.
- `false` becomes `Session::None`.

`Session` is private because callers only need to provide the presence of a console user and consume the resulting `ManagerState`.

## Public API

### state_of

```text
async fn state_of(id: ManagerId, console_user_present: bool) -> ManagerState
```

`state_of` is the asynchronous entry point. It performs two evaluations before resolving the final state:

1. It queries the selected manager's presence through `id.presence().await`.
2. It checks platform support through `support::is_supported(id)`.
3. It converts the console-user boolean into an internal session state.
4. It passes all three signals to the deterministic resolver.

The function is asynchronous because presence detection can require platform-specific or external work. The support check and final resolution are synchronous from the caller's perspective.

### resolve

```text
fn resolve(presence: Presence, supported: bool, session: Session) -> ManagerState
```

`resolve` is private and contains the complete classification policy. Keeping the policy separate from asynchronous signal collection makes precedence explicit and allows the decision table to be tested independently.

## Resolution Rules

The state decision follows this precedence order:

1. A present manager is always `Present`.
2. A manager that is not supported is `Unsupported`, unless it was detected as present.
3. A supported but absent manager is `Missing` when a console user is active.
4. A supported but absent manager is `Unknown` when no console user is present.
5. An unknown presence result is always `Unknown`.

The complete decision table is:

| Supported | Presence | Console User | Result |
| --- | --- | --- | --- |
| Either | `Present` | Either | `Present` |
| `false` | `Absent` | Either | `Unsupported` |
| `false` | `Unknown` | Either | `Unsupported` |
| `true` | `Absent` | Present | `Missing` |
| `true` | `Absent` | Not present | `Unknown` |
| `true` | `Unknown` | Either | `Unknown` |

The first row is intentionally dominant. If the manager is positively detected, the module reports `Present` even when the support predicate says the manager is unsupported. This reflects observed presence as the strongest signal and prevents a contradictory support classification from hiding an installed manager.

## State Resolution Flow

```mermaid
flowchart TD
    Start["Start state evaluation"] --> Detect["Await manager presence"]
    Detect --> Present{"Presence is PRESENT?"}
    Present -->|"Yes"| PresentState["Return PRESENT"]
    Present -->|"No"| Support["Evaluate platform support"]
    Support --> Supported{"Manager is supported?"}
    Supported -->|"No"| UnsupportedState["Return UNSUPPORTED"]
    Supported -->|"Yes"| PresenceKnown{"Presence is ABSENT?"}
    PresenceKnown -->|"No"| UnknownState["Return UNKNOWN"]
    PresenceKnown -->|"Yes"| Session{"Console user present?"}
    Session -->|"Yes"| MissingState["Return MISSING"]
    Session -->|"No"| SessionUnknown["Return UNKNOWN"]
```

## Data Flow And Integration

The module is a read-only classifier. It receives an identifier and session context, obtains detection and support signals, and emits a serializable state. It does not mutate package-manager configuration or maintain persistent state.

```mermaid
sequenceDiagram
    participant Caller
    participant State as Package Manager State
    participant Detector as Manager Presence Detector
    participant Support as Support Resolver
    Caller->>State: state_of(manager, console_user_present)
    State->>Detector: presence()
    Detector-->>State: Presence
    State->>Support: is_supported(manager)
    Support-->>State: supported boolean
    State->>State: resolve presence, support, and session
    State-->>Caller: ManagerState
```

Typical consumers can use the result to decide whether to expose package-management capabilities, report inventory, or continue with package adoption and update workflows. The state module itself remains independent of those workflows.

## Behavior By Scenario

### Installed Manager

When presence detection returns `Present`, the result is `Present`. No further signal changes that outcome. This applies even if the manager is not listed as supported by the current platform support policy.

### Supported Manager That Is Not Installed

When the manager is supported and presence detection returns `Absent`, an active console-user session produces `Missing`. This is the clearest indication that installation or remediation may be appropriate.

### Supported Manager Without An Interactive Session

When the manager is supported but absent and no console user is present, the result is `Unknown`, not `Missing`. The distinction avoids treating an unattended or service context as proof that the manager is missing.

### Unsupported Manager

When support evaluation returns `false` and the manager is not positively detected, the result is `Unsupported`. This lets higher-level code avoid offering operations that are not valid for the current platform.

### Inconclusive Detection

When presence detection returns `Unknown`, the result is `Unknown` for both active and inactive sessions. A support signal alone cannot establish whether the manager is installed.

## Error And Uncertainty Model

The module does not expose an error return. Uncertainty is represented explicitly through `ManagerState::Unknown`:

- No console user is present, so absence cannot be safely confirmed.
- Presence detection returns `Unknown`.

Callers should treat `Unknown` as an indeterminate state rather than as equivalent to `Missing` or `Unsupported`. This is especially important for background services, boot-time checks, and machines without an active desktop session.

## Testing Considerations

The source declares a colocated test module through `state_tests.rs`. The decision logic is well suited to table-driven tests covering every combination of:

- Supported and unsupported manager identifiers.
- `Present`, `Absent`, and `Unknown` presence values.
- Active and inactive console-user sessions.

Tests should verify the precedence rule that `Present` wins over support status, the distinction between `Missing` and `Unknown` for absent managers, and uppercase serialization of every public state.

## Operational Guidance

When integrating this module into a higher-level workflow:

1. Select the `ManagerId` that corresponds to the target package-manager implementation.
2. Supply an accurate console-user signal rather than assuming that a running service implies an interactive session.
3. Await `state_of` before making package-management decisions.
4. Handle all four states explicitly.
5. Avoid initiating installation or update work solely from `Unknown`.
6. Preserve the uppercase serialized values when forwarding state through APIs, events, or reports.

## Source And Ownership

The implementation belongs to the OpenFrame OSS Library's `openframe_agent_lib` artifact, version `v0.0.5` as consumed by this repository. The client runtime uses the library implementation; this module documentation therefore describes library behavior as it operates inside the OpenFrame client rather than a tenant-local reimplementation.
