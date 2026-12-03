# Models Tool Version Overrides

## Overview

The Models Tool Version Overrides module provides a small, compile-time lookup table for tool version overrides in the OpenFrame client. Its single public function, `lookup`, maps a tool identifier to a version embedded in the client binary when the corresponding Cargo feature is enabled.

The module is implemented in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client applications through the `openframe_agent_lib` artifact. The implementation is intentionally conservative: unsupported tool identifiers and disabled feature mappings return `None` rather than a fallback version.

Source implementation: [tool_version_overrides.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_version_overrides.rs).

## Purpose and Responsibilities

The module has one responsibility:

- Resolve a supported tool key to an immutable version string compiled into the client.

It does not download assets, inspect the host operating system, parse external configuration, or compare semantic versions. Those concerns belong to the surrounding client installation and update flows. The returned value is a static string slice, so a successful lookup does not allocate or require runtime storage.

## Architecture

Models Tool Version Overrides sits at the model layer of the OpenFrame client. Build configuration determines which mappings exist, while callers provide the tool key at runtime.

```mermaid
flowchart LR
    BuildConfig["Cargo features and environment"] --> Compile["Rust compilation"]
    Compile --> OverrideModel["Models Tool Version Overrides"]
    ClientFlow["Client installation or update flow"] --> Lookup["lookup(tool key)"]
    Lookup --> OverrideModel
    OverrideModel --> Result["Optional static version"]
    Result --> ClientFlow
```

The implementation is upstream library code rather than tenant-specific application logic. This repository supplies and runs client applications that consume the library artifact. The dependency is pinned through the repository's OpenFrame OSS Library integration; the module's behavior is therefore determined by the library source and the feature and environment values used when the client is built.

## Public API

### `lookup`

```rust
pub fn lookup(tool_key: &str) -> Option<&'static str>
```

`lookup` accepts a tool identifier and returns:

- `Some(version)` when the identifier is recognized and its Cargo feature is enabled.
- `None` when the identifier is not recognized or its feature-gated arm is not compiled into the binary.

The returned version has a `'static` lifetime because it originates from the `env!` macro and is embedded in the executable at compile time.

## Supported Overrides

The source defines the following mappings:

| Tool key | Required feature | Compile-time environment variable | Result |
|---|---|---|---|
| The OpenFrame chat tool-agent identifier | `openframe-chat-version` | `OPENFRAME_CHAT_VERSION` | The configured chat tool version |
| `meshcentral-server` | `meshcentral-agent-version` | `MESHCENTRAL_AGENT_VERSION` | The configured MeshCentral agent version |
| `fleetmdm-server` | `fleetmdm-agent-version` | `FLEETMDM_AGENT_VERSION` | The configured FleetMDM agent version |
| `osqueryd` | `osquery-version` | `OSQUERY_VERSION` | The configured osquery version |

The chat mapping uses the shared `crate::models::CHAT_TOOL_AGENT_ID` constant rather than duplicating its literal identifier. The other mappings use explicit string keys.

The exact set of mappings in a binary depends on enabled features. A mapping that is present in source may be absent from a particular build when its feature is disabled.

## Lookup Flow

```mermaid
flowchart TD
    Start["Receive tool key"] --> Match["Match against compiled mappings"]
    Match --> Chat{{"Chat mapping enabled?"}}
    Match --> Mesh{{"MeshCentral mapping enabled?"}}
    Match --> Fleet{{"FleetMDM mapping enabled?"}}
    Match --> Osquery{{"osquery mapping enabled?"}}
    Chat -->|"Yes and key matches"| ChatVersion["Read OPENFRAME_CHAT_VERSION"]
    Mesh -->|"Yes and key matches"| MeshVersion["Read MESHCENTRAL_AGENT_VERSION"]
    Fleet -->|"Yes and key matches"| FleetVersion["Read FLEETMDM_AGENT_VERSION"]
    Osquery -->|"Yes and key matches"| OsqueryVersion["Read OSQUERY_VERSION"]
    ChatVersion --> Some["Return Some(static version)"]
    MeshVersion --> Some
    FleetVersion --> Some
    OsqueryVersion --> Some
    Chat -->|"No or key does not match"| Fallback["Return None"]
    Mesh -->|"No or key does not match"| Fallback
    Fleet -->|"No or key does not match"| Fallback
    Osquery -->|"No or key does not match"| Fallback
```

The decision nodes represent compile-time conditional compilation and key matching. Disabled mappings are removed before runtime; they are not evaluated as runtime configuration branches.

## Compile-Time Configuration

Each supported mapping is guarded by a Cargo feature:

```rust
#[cfg(feature = "meshcentral-agent-version")]
"meshcentral-server" => Some(env!("MESHCENTRAL_AGENT_VERSION")),
```

The `env!` macro requires the named environment variable to be available during compilation. Consequently:

1. The feature must be enabled for the mapping to be compiled.
2. The matching environment variable must be defined for that build.
3. The value is embedded in the resulting binary and is not read from the host at lookup time.
4. Changing the deployment environment after compilation does not change the returned version.

This makes the function deterministic for a given binary and build configuration. It also means release pipelines must treat feature selection and version environment variables as part of the artifact's build inputs.

## Integration With Tool Installation and Updates

The lookup function is a model-level input to broader client behavior. A typical integration uses the tool key to determine whether a build-time override exists before selecting or validating an asset version.

```mermaid
sequenceDiagram
    participant Flow as Client installation or update flow
    participant Model as Models Tool Version Overrides
    participant Asset as Tool asset selection
    participant Installer as Tool installer
    Flow->>Model: lookup(tool key)
    alt Override exists
        Model-->>Flow: Some(static version)
        Flow->>Asset: Select or validate overridden version
    else No override
        Model-->>Flow: None
        Flow->>Asset: Continue with ordinary asset version resolution
    end
    Asset-->>Flow: Resolved asset
    Flow->>Installer: Install or update selected asset
```

The module does not define the asset format, operating-system matching, download behavior, installation state, or restart behavior. Those responsibilities remain in the surrounding client models and services. In particular, an override result should be treated as a version selection signal, not as proof that an asset is available or compatible with the current operating system.

## Return Semantics and Edge Cases

### Recognized key with enabled feature

The function returns `Some` containing the value compiled from the corresponding environment variable.

### Recognized key with disabled feature

The feature-gated match arm is absent from the binary. The lookup falls through to the wildcard arm and returns `None`.

### Unknown key

Any key not represented by a compiled mapping returns `None`.

### Missing compile-time environment variable

Because the implementation uses `env!`, a missing required variable is a build-time error when its feature is enabled. It is not converted into a runtime `None`.

### Empty version value

The function embeds the environment variable's text as supplied by the build. Validation of whether an empty or otherwise malformed version is acceptable is outside this module and must be handled by the caller or build pipeline.

### Static lifetime

Successful results are borrowed from compile-time embedded data and have a `'static` lifetime. Callers can retain the returned reference without owning or freeing a version string.

## Operational and Build Considerations

- Keep feature names and environment variable names aligned. Enabling a feature without supplying its variable prevents compilation.
- Record the feature set and version variables used for release builds so the resulting client can be reproduced and audited.
- Do not expect runtime environment changes to alter an already-built client.
- Treat `None` as an explicit absence of an override. Callers should preserve their normal version-resolution path rather than assuming an error.
- When adding a new tool mapping, define its stable key, add a feature gate, add a required compile-time variable, and update tests and release-build configuration together.
- Avoid silently changing an existing tool key, because callers and remotely delivered tool messages may depend on the established identifier.

## Testing Strategy

Tests for this module should focus on observable lookup behavior and build configuration:

1. Verify each enabled mapping returns the expected embedded value.
2. Verify an unrelated tool key returns `None`.
3. Verify a known mapping is absent when its feature is disabled, where the project's feature-matrix test setup supports that check.
4. Verify the build fails clearly when an enabled mapping's required environment variable is missing.
5. Verify the returned value remains a borrowed static string and does not require allocation.

Feature-matrix tests are especially important because conditional compilation changes the match table itself. A test run using only the default feature set cannot establish that every release feature is configured correctly.

## Extension Guidelines

When introducing another override:

1. Choose a stable tool key that matches the identifier used by the client tool lifecycle.
2. Add a dedicated Cargo feature rather than making the mapping unconditional.
3. Name a dedicated compile-time environment variable with an unambiguous prefix.
4. Add the guarded match arm beside the other overrides.
5. Configure the variable in every build job that enables the feature.
6. Add coverage for both the enabled and fallback behavior where practical.
7. Document the new mapping in the supported-overrides table.

The wildcard arm should remain the safe default. New mappings should not change the behavior of unrelated tool keys.

## Summary

Models Tool Version Overrides is a deterministic, compile-time version override mechanism for the OpenFrame client. Its `lookup` function provides a small, allocation-free interface between build-time release metadata and runtime tool installation or update flows. Feature gates control which overrides are available, `env!` embeds their values into the binary, and `None` preserves normal resolution for unsupported or unconfigured tools.
