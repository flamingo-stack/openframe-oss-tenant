# Models Remote Access Mode

The Models Remote Access Mode module defines the client-side value object used to represent a device's remote-access override. It is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client through the `openframe_agent_lib` artifact, pinned here at version `v0.0.5`.

The model has two responsibilities:

- Represent the supported remote-access policies as a strongly typed Rust enum.
- Convert between Rust values, command-line values, and the persisted backend wire format.

The implementation source is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/remote_access_mode.rs).

## Purpose And Scope

A remote-access mode is an installation-time or configuration-time override for how remote access to a device should be handled. The enum deliberately models policy, rather than implementing remote-access transport or session management.

The module does not:

- Establish a remote-access session.
- Approve or deny an individual connection.
- Persist configuration directly.
- Call the backend.
- Apply operating-system permissions.

Those responsibilities remain with surrounding client services. In the supplied module tree, the most relevant integration points are the remote-access client, the remote-access message listener, the initial configuration service, and the remote-access mode service.

## Supported Modes

| Rust Variant | Wire Name | Policy Meaning |
| --- | --- | --- |
| `ApprovalRequired` | `APPROVAL_REQUIRED` | A remote-access request requires explicit approval. |
| `NotifyOnly` | `NOTIFY_ONLY` | A remote-access event is reported to the user without expressing a blocking approval requirement. |
| `SilentAccess` | `SILENT_ACCESS` | Remote access is allowed without an interactive notification or approval step. |
| `DenyAccess` | `DENY_ACCESS` | Remote access is denied by the configured override. |

The policy meanings in the table describe the semantic intent implied by the variant names. Enforcement is performed by the consuming services and backend, not by this model itself.

## Module Architecture

The module is a small boundary model between three representations:

1. A Rust enum used by client code.
2. A command-line value accepted through Clap's `ValueEnum` support.
3. A serialized backend or installation-configuration value using uppercase snake case.

```mermaid
flowchart LR
    Cli["Install Command"] -->|"ValueEnum parsing"| Mode["RemoteAccessMode"]
    Config["Initial Configuration"] -->|"from_wire_name"| Mode
    Mode -->|"wire_name"| Persisted["Persisted Configuration"]
    Mode -->|"Serialize"| Backend["Backend Message Or Request"]
    Backend -->|"Deserialize"| Mode
```

The enum is copied by value and contains no data-bearing fields. This keeps it inexpensive to pass through configuration and service boundaries while preserving compile-time validation of supported policies.

## Type Definition

`RemoteAccessMode` is declared with the following traits:

- `Debug`: supports diagnostic output.
- `Clone` and `Copy`: allows inexpensive value duplication.
- `PartialEq` and `Eq`: supports deterministic comparisons.
- `ValueEnum`: integrates with Clap command-line parsing.
- `Serialize` and `Deserialize`: integrates with Serde-based configuration and messages.

The enum uses Serde's `rename_all = "SCREAMING_SNAKE_CASE"` rule. Consequently, the serialized representation of each variant is the uppercase wire name listed above.

```rust
use clap::ValueEnum;
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Copy, PartialEq, Eq, ValueEnum, Serialize, Deserialize)]
#[serde(rename_all = "SCREAMING_SNAKE_CASE")]
pub enum RemoteAccessMode {
    ApprovalRequired,
    NotifyOnly,
    SilentAccess,
    DenyAccess,
}
```

The source type has no `Default` implementation. A caller must therefore choose a mode explicitly or handle the absence of a configured mode in its own service logic.

## Serialization Contract

### Wire Name Generation

`wire_name(self) -> String` serializes the enum value through Serde and extracts the resulting string. For example, `RemoteAccessMode::SilentAccess` produces `SILENT_ACCESS`.

The method returns an owned `String`, which is suitable for configuration persistence and message construction. It assumes that a unit enum variant always serializes to a JSON string. The implementation treats any violation of that invariant as an internal programming error and panics with the message `a unit variant serializes to a string`.

```rust
let mode = RemoteAccessMode::ApprovalRequired;
assert_eq!(mode.wire_name(), "APPROVAL_REQUIRED");
```

### Wire Name Parsing

`from_wire_name(name: &str) -> Option<Self>` accepts a persisted backend name and deserializes it as a JSON string value. Known names return `Some(RemoteAccessMode)`. Unknown names, including unsupported future values, return `None` rather than causing a panic.

```rust
assert_eq!(
    RemoteAccessMode::from_wire_name("DENY_ACCESS"),
    Some(RemoteAccessMode::DenyAccess),
);
assert_eq!(RemoteAccessMode::from_wire_name("UNKNOWN_MODE"), None);
```

This asymmetry is intentional: generating a wire name from a known enum value is expected to be infallible, while reading persisted data must tolerate values that this client version does not understand.

## Command-Line Integration

Because the enum derives `ValueEnum`, Clap can use it as a typed argument for installation or configuration commands. The command layer can reject unsupported values before they reach the configuration service.

The exact command option and command syntax are outside the supplied component code. The model only supplies the typed value and the accepted enum vocabulary; command construction and user-facing help remain the responsibility of the CLI entrypoint and installation configuration components.

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Model
    participant Config

    User->>CLI: Select a remote-access mode
    CLI->>Model: Parse a ValueEnum value
    Model-->>CLI: RemoteAccessMode or validation error
    CLI->>Config: Save the selected mode
    Config->>Model: Convert persisted name when loading
    Model-->>Config: Known mode or None
```

## Runtime Relationships

The model participates in the wider OpenFrame client without owning the surrounding workflows.

### Initial Configuration

The initial configuration service exposes operations for saving and reading remote-access mode data, including `get_remote_access_mode` and `clear_remote_access_mode`. It is the natural persistence boundary for the model:

- A configured `RemoteAccessMode` can be converted to its wire name with `wire_name` before persistence.
- A stored name can be converted back with `from_wire_name` when the client starts.
- `None` from `from_wire_name` allows the service to distinguish an unknown value from a supported policy.

### Remote-Access Mode Service

The remote-access mode service starts the runtime behavior associated with the configured policy. The model supplies that service with a validated policy value; it does not start the service or perform policy enforcement.

### Remote-Access Client

The remote-access client exposes device-mode operations through `set_device_mode` and reports a `DeviceModeOutcome`. A caller can use `RemoteAccessMode` as the typed input used to request or represent a device mode, while the client remains responsible for communication with the remote API.

### Remote-Access Message Listener

The remote-access message listener receives remote-access-related messages and starts its subscription loop. If messages contain mode names, this model provides the conversion boundary from serialized values to typed client values. Message routing, subscription management, and error handling remain outside this module.

```mermaid
flowchart TD
    Install["Installation Or CLI"] --> Config["Initial Configuration Service"]
    Config -->|"RemoteAccessMode"| Mode["Models Remote Access Mode"]
    Mode --> Client["Remote Access Client"]
    Mode --> Service["Remote Access Mode Service"]
    Listener["Remote Access Message Listener"] -->|"Serialized mode"| Mode
    Client --> Backend["Remote Access API"]
    Service --> Policy["Runtime Policy Handling"]
```

## Data Flow And Failure Handling

The normal data flow is:

1. A caller chooses a supported policy through typed configuration or a CLI argument.
2. The enum is serialized to an uppercase snake-case wire name.
3. The initial configuration service or a client API persists or transmits that name.
4. On a later read, the name is parsed back into the enum.
5. The consuming service applies the resulting policy.

Unknown incoming names are the principal modeled failure case. `from_wire_name` returns `None`, allowing the caller to decide whether to ignore the value, clear it, report a configuration problem, or apply a broader recovery policy. The model itself does not select a fallback mode.

```mermaid
flowchart TD
    Start["Incoming Configuration"] --> Parse["from_wire_name"]
    Parse --> Known{{"Known mode?"}}
    Known -->|"Yes"| Apply["Pass typed mode to consumer"]
    Known -->|"No"| Handle["Caller handles unknown value"]
    Apply --> Runtime["Remote-access behavior"]
    Handle --> EndState["Service-defined recovery"]
```

## Compatibility Considerations

The wire names are part of the compatibility contract between the client, persisted installation configuration, and backend services. Renaming a variant or changing the Serde naming rule would change the serialized value and could make existing configuration unreadable.

When adding a new mode:

1. Add a new enum variant.
2. Confirm its generated `SCREAMING_SNAKE_CASE` name is accepted by all communicating services.
3. Update CLI help and validation where the enum is exposed.
4. Update runtime policy handling in the remote-access mode service.
5. Add round-trip and unknown-value tests.

When removing or renaming a mode, consider previously persisted values and older clients. The current parser intentionally returns `None` for values unknown to this client, so compatibility behavior must be designed by the caller rather than assumed by the model.

## Testing Guidance

The source file includes a dedicated test module through `remote_access_mode_tests.rs`. Tests for this module should verify:

- Every variant serializes to the expected wire name.
- Every expected wire name parses to the corresponding variant.
- Unknown and malformed names return `None`.
- Serialization and parsing round-trip for every supported variant.
- Clap accepts the intended command-line spellings when the enum is used as a `ValueEnum` argument.

A representative round-trip property is:

```rust
for mode in [
    RemoteAccessMode::ApprovalRequired,
    RemoteAccessMode::NotifyOnly,
    RemoteAccessMode::SilentAccess,
    RemoteAccessMode::DenyAccess,
] {
    assert_eq!(RemoteAccessMode::from_wire_name(&mode.wire_name()), Some(mode));
}
```

## Operational Boundaries

Models Remote Access Mode is a library model, not an independently deployed service. In this repository it is supplied by the OpenFrame OSS Library dependency and runs inside the OpenFrame client process. Its behavior is therefore affected by:

- The version of the `openframe_agent_lib` artifact consumed by the client.
- The configuration persistence behavior of the initial configuration service.
- The remote-access API and message contracts used by the remote-access client and listener.
- The policy enforcement implemented by the remote-access mode service.

The module has no network endpoints, background tasks, storage handles, or environment-variable requirements of its own.

## Summary

Models Remote Access Mode provides a stable, typed vocabulary for device remote-access policy. Its `RemoteAccessMode` enum gives callers compile-time values, Clap integration for installation commands, Serde integration for messages and configuration, and explicit conversion helpers for the backend wire contract. Unknown persisted values are surfaced as `None`, keeping compatibility and recovery decisions in the services that own those workflows.
