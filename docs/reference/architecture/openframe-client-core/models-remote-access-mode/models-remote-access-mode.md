# Models Remote Access Mode

## Overview

The Models Remote Access Mode module defines the strongly typed remote-access override that the OpenFrame client can receive during installation and persist in its configuration. It is implemented in the OpenFrame OSS Library's `openframe_agent_lib` client code and runs as part of this repository's `clients/openframe-client` runtime.

The module has one enum and two conversion methods:

- `RemoteAccessMode` represents the supported device-access policies.
- `wire_name` converts a mode to the backend and persisted configuration name.
- `from_wire_name` converts a persisted backend name back into a client enum value.

Source: [remote_access_mode.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/remote_access_mode.rs)

## Purpose And Scope

Remote access mode is an installation-time policy override. The client needs to carry the policy across several boundaries without losing its meaning:

1. A command-line installation option can select a mode.
2. Client configuration can serialize the mode for persistence.
3. Backend-facing messages and configuration can use the backend's canonical name.
4. A later client startup can deserialize the persisted name.

The module deliberately limits this boundary to four known policies. It does not decide whether a remote-access request is allowed, display approval UI, or perform a remote session. Those responsibilities belong to the surrounding remote-access client, listener, and service components in the module tree.

## Architecture Overview

The module is a small contract model between installation/configuration code and remote-access runtime code. It depends on standard Rust serialization and command-line enum support rather than implementing policy logic itself.

```mermaid
flowchart LR
    Install["Install Command"] --> Mode["RemoteAccessMode"]
    Mode --> Persist["Persisted Configuration"]
    Persist --> Parse["from_wire_name"]
    Parse --> Mode
    Mode --> Wire["wire_name"]
    Wire --> Backend["Backend Configuration Name"]
    Mode --> Runtime["Remote Access Runtime"]
```

### Runtime Ownership

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library at version `v0.0.5`, consumed by this repository's OpenFrame client. The model is therefore library-owned, while its values are used by the client runtime assembled in this repository.

The closest related components listed in the module tree are:

- `remote-access-client`, which exposes the client operation for changing a device mode.
- `remote-access-mode-service`, which starts the service responsible for handling mode changes.
- `initial-configuration-service`, which reads, saves, and clears the configured remote-access mode.
- `listener-remote-access`, which receives remote-access messages and starts the relevant listener flow.

These components provide the surrounding behavior; Models Remote Access Mode provides the shared value representation.

## Data Model

`RemoteAccessMode` is declared as a Rust enum with the following traits:

- `Debug` for diagnostic output.
- `Clone` and `Copy` for inexpensive value passing.
- `PartialEq` and `Eq` for exact comparisons.
- `ValueEnum` from `clap` for command-line enum parsing.
- `Serialize` and `Deserialize` from `serde` for configuration and message encoding.

The enum uses `#[serde(rename_all = "SCREAMING_SNAKE_CASE")]`. Consequently, the serialized names are stable uppercase identifiers rather than Rust's PascalCase variant names.

| Rust Variant | Wire And Persisted Name | Meaning |
|---|---|---|
| `ApprovalRequired` | `APPROVAL_REQUIRED` | Remote access requires an approval step. |
| `NotifyOnly` | `NOTIFY_ONLY` | Remote access is represented as notification-only behavior. |
| `SilentAccess` | `SILENT_ACCESS` | Remote access is allowed without an approval notification in this model. |
| `DenyAccess` | `DENY_ACCESS` | Remote access is denied. |

The enum itself does not contain additional fields. A mode is a complete policy value, and there is no embedded device identifier, expiration, approval token, or session state.

## Serialization Contract

### `wire_name`

`wire_name(self) -> String` returns the canonical backend name for a mode. Internally, it serializes the enum through `serde_json`, extracts the resulting string, and returns an owned `String`.

Because every `RemoteAccessMode` variant is a unit variant and the `SCREAMING_SNAKE_CASE` rule produces a string, the implementation treats failure to obtain a string as an invariant violation and panics with the message `a unit variant serializes to a string`.

The method is appropriate when code needs to:

- Persist a selected mode in initial configuration.
- Construct a backend-facing value.
- Log or compare the canonical wire representation.

```rust
let mode = RemoteAccessMode::ApprovalRequired;
assert_eq!(mode.wire_name(), "APPROVAL_REQUIRED");
```

### `from_wire_name`

`from_wire_name(name: &str) -> Option<Self>` parses a persisted or backend-provided name. It wraps the input in a JSON string and delegates deserialization to `serde_json`.

- A recognized canonical name returns `Some(RemoteAccessMode::...)`.
- An unknown name, including an unsupported future value, returns `None`.
- The method does not panic for invalid input.

```rust
assert_eq!(
    RemoteAccessMode::from_wire_name("SILENT_ACCESS"),
    Some(RemoteAccessMode::SilentAccess),
);
assert_eq!(RemoteAccessMode::from_wire_name("UNKNOWN_MODE"), None);
```

The parser is intentionally strict. The documented wire names are uppercase values generated by the enum's serde representation; callers should not assume that lowercase, kebab-case, or Rust variant names are accepted.

## Conversion Flow

The normal conversion path is a lossless round trip for supported values.

```mermaid
flowchart TD
    Input["CLI Or Persisted Text"] --> Parse["from_wire_name"]
    Parse -->|"recognized name"| Value["RemoteAccessMode Value"]
    Parse -->|"unknown name"| Unknown["None"]
    Value --> Serialize["wire_name"]
    Serialize --> Output["Canonical SCREAMING_SNAKE_CASE Text"]
```

For every supported variant, the following relationship holds conceptually:

```text
from_wire_name(mode.wire_name()) == Some(mode)
```

This makes the type suitable for configuration persistence while preserving a clear failure signal when a stored value is no longer understood by the running client.

## Command-Line Integration

The `ValueEnum` derive makes the enum compatible with `clap` value parsing. The installation command can therefore expose the enum's variants as a constrained option instead of accepting arbitrary text.

The model owns the allowed value set and serialization behavior. The command-line entrypoint and installation configuration service own argument handling, validation messaging, and persistence orchestration. Keeping those responsibilities separate prevents command-line syntax from becoming a second, inconsistent policy representation.

At the model boundary, the important distinction is:

- Command-line parsing produces a typed `RemoteAccessMode`.
- Configuration serialization produces a canonical wire name.
- Configuration loading produces `Option<RemoteAccessMode>` when a name may be unknown.

## Component Interaction

The following interaction describes how the model participates in installation and runtime mode changes. It reflects the responsibilities named in the module tree; the enum itself performs only conversion.

```mermaid
sequenceDiagram
    participant Installer as Install Command
    participant Config as Initial Configuration Service
    participant Model as Remote Access Mode
    participant Runtime as Remote Access Mode Service
    participant Client as Remote Access Client
    Installer->>Model: Parse selected mode with ValueEnum
    Model-->>Installer: Typed mode
    Installer->>Config: Save mode
    Config->>Model: Call wire_name
    Model-->>Config: Canonical persisted name
    Runtime->>Config: Read configured name
    Config->>Model: Call from_wire_name
    Model-->>Config: Mode or None
    Client->>Model: Convert requested mode for transport
    Model-->>Client: Canonical wire name
```

## Failure Handling And Compatibility

`from_wire_name` returning `None` is the compatibility boundary for unknown values. Callers should handle that result explicitly rather than silently selecting a default policy. A default could weaken or unexpectedly change the device's access posture when a newer server introduces a mode that an older client does not understand.

Recommended caller behavior is to:

1. Treat an unknown name as invalid configuration or an unsupported server value.
2. Record enough context for diagnosis without exposing credentials or session data.
3. Avoid applying a different access policy implicitly.
4. Surface the failure through the surrounding configuration or remote-access service.

By contrast, `wire_name` assumes a valid enum value and therefore has no unknown-variant case to return. Its internal expectation is guaranteed by the enum's unit-variant definition and serde representation.

## Testing Considerations

The source file includes a test module at `remote_access_mode_tests.rs`. Tests for this module should preserve the following contract:

- Every variant serializes to its expected `SCREAMING_SNAKE_CASE` name.
- Every canonical name parses to the corresponding variant.
- Each variant round-trips through `wire_name` and `from_wire_name`.
- Unknown names return `None`.
- The enum remains comparable and copyable as required by callers.
- Command-line parsing continues to accept only the supported enum values through `clap::ValueEnum`.

A useful table-driven test shape is:

```rust
let cases = [
    (RemoteAccessMode::ApprovalRequired, "APPROVAL_REQUIRED"),
    (RemoteAccessMode::NotifyOnly, "NOTIFY_ONLY"),
    (RemoteAccessMode::SilentAccess, "SILENT_ACCESS"),
    (RemoteAccessMode::DenyAccess, "DENY_ACCESS"),
];

for (mode, name) in cases {
    assert_eq!(mode.wire_name(), name);
    assert_eq!(RemoteAccessMode::from_wire_name(name), Some(mode));
}
```

## Operational Guidance

When adding or changing a mode, update all parts of the contract together:

1. Add or modify the enum variant.
2. Confirm its `clap` spelling and user-facing installation behavior.
3. Confirm the serde wire name.
4. Update backend and configuration consumers that interpret the value.
5. Add round-trip and unknown-value tests.
6. Consider older clients that will return `None` for the new value.

Do not use this model as a substitute for authorization checks. A successfully parsed mode only says that the client recognizes the requested policy name; enforcement remains the responsibility of the remote-access runtime and backend authorization flow.

## Summary

Models Remote Access Mode is the canonical typed vocabulary for device remote-access policy overrides in the OpenFrame client. Its four enum variants are exposed to installation commands through `clap`, serialized to stable `SCREAMING_SNAKE_CASE` names through `serde`, and parsed defensively from persisted names through `from_wire_name`. The module is intentionally small: it defines the contract, while configuration, remote-access services, listeners, and clients apply that contract at runtime.
