# Model Remote Access Mode

The Model Remote Access Mode module defines the device-level remote-access override that can be preset by an installation command. It is a small Rust model shared by the OpenFrame client: the enum provides the supported policy values, while conversion methods keep persisted configuration and backend messages aligned with the backend wire format.

The implementation is part of the upstream `openframe_agent_lib` artifact consumed by OpenFrame OSS Tenant. The source file is [remote_access_mode.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/remote_access_mode.rs).

## Purpose and Scope

Model Remote Access Mode has three responsibilities:

- Represent the four supported remote-access policies as a typed, copyable Rust enum.
- Serialize and deserialize those policies using the backend's `SCREAMING_SNAKE_CASE` names.
- Convert persisted backend names into known enum values without accepting unknown modes.

The module does not make an access decision, contact a server, persist files, or start a remote-access session. Those responsibilities belong to the client services and listeners that consume this model, especially the remote-access mode service, initial configuration service, remote-access client, and remote-access message listener.

## Module Position

The model sits in the OpenFrame client model layer. Installation and configuration code can use it to carry a requested override, while remote-access coordination code can use the same representation when interpreting or sending mode values.

```mermaid
flowchart LR
    Install["Install Command"] --> Mode["RemoteAccessMode"]
    Config["Initial Configuration"] --> Mode
    Mode --> Serialize["Serde Wire Conversion"]
    Serialize --> Backend["Backend Configuration"]
    Backend --> Deserialize["from_wire_name"]
    Deserialize --> Mode
    Mode --> RemoteClient["Remote Access Client"]
    Mode --> Listener["Remote Access Message Listener"]
```

The model is supplied by the `openframe_agent_lib` client library and runs as part of the OpenFrame client consumed by this repository. The module tree also identifies the surrounding `openframe-client-core` areas that use the model conceptually: configuration, remote-access client, remote-access listener, and remote-access mode service.

## Supported Modes

`RemoteAccessMode` declares four unit variants:

| Variant | Wire name | Meaning at the model level |
| --- | --- | --- |
| `ApprovalRequired` | `APPROVAL_REQUIRED` | Remote access requires an approval step. |
| `NotifyOnly` | `NOTIFY_ONLY` | Remote access is represented as notification-only behavior. |
| `SilentAccess` | `SILENT_ACCESS` | Remote access may proceed without an approval prompt. |
| `DenyAccess` | `DENY_ACCESS` | Remote access is denied by the override. |

The enum is intentionally closed. A value received from configuration is either one of these four known variants or is rejected by `from_wire_name` as `None`.

## Type Definition

The enum derives the following traits and integrations:

- `Debug` and `Clone` support diagnostics and inexpensive duplication.
- `Copy` allows a mode value to be passed by value without ownership transfers.
- `PartialEq` and `Eq` support exact comparisons in policy and configuration logic.
- `ValueEnum` integrates the type with `clap` command-line parsing.
- `Serialize` and `Deserialize` integrate the type with `serde` and JSON configuration.

The `serde` attribute `rename_all = "SCREAMING_SNAKE_CASE"` defines the canonical serialized representation. It applies consistently to JSON serialization and deserialization, so the enum's wire names are uppercase with underscores rather than Rust's PascalCase variant names.

## Wire-Name Conversion

### `wire_name`

`wire_name(self) -> String` converts a known enum value to the backend name. Internally it serializes the enum with `serde_json::to_value`, extracts the resulting string, and returns an owned `String`.

Because every current variant is a unit enum variant and the serialization configuration maps it to a string, failure to obtain a string is treated as an invariant violation and triggers `expect`. This method therefore provides a total conversion for the variants represented by the type.

### `from_wire_name`

`from_wire_name(name: &str) -> Option<Self>` parses a persisted backend name by deserializing a JSON string value. It returns:

- `Some(mode)` for a recognized canonical wire name.
- `None` for an unknown name or a name with the wrong spelling or casing.

The method does not normalize input. Callers that receive user-provided or externally supplied text should not assume that lowercase, PascalCase, whitespace-padded, or otherwise transformed values will be accepted.

```mermaid
flowchart TD
    Input["Persisted Name"] --> Parse["from_wire_name"]
    Parse --> Known{"Known Wire Name?"}
    Known -->|"Yes"| Value["Some(RemoteAccessMode)"]
    Known -->|"No"| Unknown["None"]
    Value --> Policy["Client Policy or Configuration Logic"]
    Unknown --> Fallback["Caller Handles Unknown Mode"]
```

## Serialization Contract

The effective serialization contract is:

```json
{
  "remoteAccessMode": "SILENT_ACCESS"
}
```

The property name in this example is illustrative of a containing configuration object; the module itself serializes the enum value, not a configuration structure. The canonical enum values are:

```text
APPROVAL_REQUIRED
NOTIFY_ONLY
SILENT_ACCESS
DENY_ACCESS
```

Round trips preserve the mode:

```mermaid
sequenceDiagram
    participant Config as Configuration
    participant Mode as RemoteAccessMode
    participant Json as JSON or Wire Value
    Config->>Mode: Select a known variant
    Mode->>Json: Serialize with SCREAMING_SNAKE_CASE
    Json-->>Config: Persist or transmit wire name
    Config->>Mode: from_wire_name(name)
    Mode-->>Config: Some(original mode) or None
```

## Runtime Relationships

Model Remote Access Mode is a value object rather than a service. Its relationships are therefore data-flow relationships:

| Consumer or related area | Role of the model |
| --- | --- |
| Installation configuration | Carries a mode preset supplied by an install command. |
| Initial configuration service | Reads, saves, or clears the configured remote-access override through the client configuration lifecycle. |
| Remote-access mode service | Coordinates the runtime handling of the configured mode. |
| Remote-access client | Uses typed mode information when communicating device-mode changes. |
| Remote-access message listener | Receives remote-access-related messages and can translate wire values into typed state. |
| CLI parsing | Uses the `clap::ValueEnum` implementation to parse command-line values into the enum. |
| JSON and persisted configuration | Uses the `serde` implementation and canonical uppercase wire names. |

These surrounding components own lifecycle and transport behavior. Model Remote Access Mode only defines the value vocabulary and conversion boundary.

## Processing Flow

A typical installation or configuration flow is:

```mermaid
flowchart TD
    Start["Installation or Configuration Input"] --> Cli["CLI Value Parsing"]
    Cli --> Typed["Typed RemoteAccessMode"]
    Typed --> Persist["Persist Canonical Wire Name"]
    Persist --> Startup["Client Startup or Reconfiguration"]
    Startup --> Read["Read Stored Name"]
    Read --> Convert["from_wire_name"]
    Convert --> Valid{"Conversion Succeeded?"}
    Valid -->|"Yes"| Apply["Pass Mode to Remote-Access Logic"]
    Valid -->|"No"| Handle["Handle Unknown Configuration"]
    Apply --> End["Mode Available to Runtime"]
    Handle --> End
```

The model provides the conversion boundary in both directions. It does not define what the runtime should do after an unknown value is returned; that policy belongs to the caller. This separation allows callers to choose an appropriate response, such as rejecting configuration, reporting diagnostics, or applying a higher-level default.

## Error and Compatibility Behavior

The most important compatibility rule is that wire names are exact. Adding a new backend mode requires coordinated changes:

1. Add a new `RemoteAccessMode` variant.
2. Ensure its serialized representation matches the backend contract.
3. Update any CLI-facing help or configuration documentation.
4. Update callers that enumerate or compare all modes.
5. Add tests for serialization and `from_wire_name` behavior.

Until the client knows a newly introduced backend name, `from_wire_name` returns `None`. This is safer than silently mapping an unknown policy to an existing mode, because remote-access behavior has security implications.

The reverse conversion is stricter in a different way: `wire_name` assumes that a valid enum variant serializes to a JSON string. If the representation is changed from unit variants or the serde contract is altered, the `expect` invariant must be revisited.

## Testing Considerations

The source file includes a test module in `remote_access_mode_tests.rs`. Tests for this module should cover at least:

- Every variant serializes to its expected uppercase wire name.
- Every canonical wire name parses back to the expected variant.
- Round-trip conversion preserves each variant.
- Unknown names return `None`.
- Case changes, whitespace changes, and Rust variant spellings are not accidentally accepted unless the backend contract explicitly changes.
- The CLI integration continues to expose all supported values through `ValueEnum`.

A representative conceptual test matrix is:

| Input | Expected result |
| --- | --- |
| `ApprovalRequired` via `wire_name` | `APPROVAL_REQUIRED` |
| `NOTIFY_ONLY` via `from_wire_name` | `Some(NotifyOnly)` |
| `SILENT_ACCESS` via `from_wire_name` | `Some(SilentAccess)` |
| `DENY_ACCESS` via `from_wire_name` | `Some(DenyAccess)` |
| `UNKNOWN_MODE` via `from_wire_name` | `None` |
| `silent_access` via `from_wire_name` | `None` |

## Maintenance Guidance

When changing this module, preserve the distinction between three representations:

- Rust identifiers such as `SilentAccess`.
- CLI values governed by `clap::ValueEnum`.
- Backend and persisted values such as `SILENT_ACCESS`.

The serde rename rule is the authoritative mapping for JSON and backend wire values. Avoid duplicating string literals in callers when `wire_name` or `from_wire_name` can provide the conversion. Keep unknown-value handling explicit at service boundaries, and treat mode additions as a compatibility change across installation, configuration, remote-access messaging, and backend contracts.

## Source and Ownership

- **Implementation:** `openframe-oss-lib/clients/openframe-client/src/models/remote_access_mode.rs`
- **Owning artifact:** `openframe_agent_lib`, consumed by the OpenFrame client
- **Source revision documented here:** `7a569d782b661df3a80986fb78063b66ec1c244b`
- **Primary type:** `RemoteAccessMode`
- **Conversion methods:** `wire_name` and `from_wire_name`
