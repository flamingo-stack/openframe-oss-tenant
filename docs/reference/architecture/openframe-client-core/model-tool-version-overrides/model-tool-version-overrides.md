# Model Tool Version Overrides

## Overview

The Model Tool Version Overrides module provides a small, compile-time lookup table for tool-specific version overrides in the OpenFrame client. It is part of the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client.

The module exposes one public function, `lookup`, which maps a tool key to an embedded version string when the corresponding Cargo feature is enabled. If no override is compiled for the requested tool, the function returns `None`.

Source implementation: [OpenFrame OSS Library `tool_version_overrides.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_version_overrides.rs).

## Purpose And Scope

Model Tool Version Overrides centralizes exceptional version selection for built-in tools. It is intentionally narrower than general tool installation and update logic:

- It does not download, install, validate, or persist tool versions.
- It does not resolve arbitrary version strings at runtime.
- It does not provide a default version for unknown tools.
- It only returns versions that were embedded during compilation for enabled features.

This design allows a client build to pin selected tool agents independently while leaving all other tools on their normal version-resolution path.

## Architecture Overview

The module sits at the model layer of the Rust OpenFrame client. Callers provide a tool identifier, and the lookup function consults feature-gated match arms. The returned string is static because the value comes from a compile-time environment variable.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Lookup["lookup(tool_key)"]
    Lookup --> Features["Cargo Feature Gates"]
    Features --> Embedded["Compile-Time Environment Versions"]
    Lookup --> Result["Option of Static Version"]
    Embedded --> Result
```

The implementation belongs to the OpenFrame OSS Library source tree, while the behavior is consumed by the OpenFrame client shipped by OpenFrame OSS Tenant. The repository ecosystem identifies the upstream Rust dependency as `openframe_agent_lib` version `v0.0.5`.

## Public API

### `lookup`

Signature:

```rust
pub fn lookup(tool_key: &str) -> Option<&'static str>
```

Behavior:

| Input | Result |
| --- | --- |
| A recognized tool key with its feature enabled | `Some` containing the compile-time version string |
| A recognized tool key whose feature is disabled | `None` because its match arm is not compiled |
| An unknown tool key | `None` |

The `&'static str` return type means callers receive a borrowed value that remains valid for the lifetime of the process. No allocation or mutable module state is required.

## Supported Overrides

The current source defines four conditional mappings:

| Tool key | Required feature | Environment variable | Meaning |
| --- | --- | --- | --- |
| `CHAT_TOOL_AGENT_ID` | `openframe-chat-version` | `OPENFRAME_CHAT_VERSION` | OpenFrame chat tool agent version |
| `meshcentral-server` | `meshcentral-agent-version` | `MESHCENTRAL_AGENT_VERSION` | MeshCentral server agent version |
| `fleetmdm-server` | `fleetmdm-agent-version` | `FLEETMDM_AGENT_VERSION` | FleetMDM server agent version |
| `osqueryd` | `osquery-version` | `OSQUERY_VERSION` | osquery daemon version |

The chat tool key is obtained from the crate constant `crate::models::CHAT_TOOL_AGENT_ID`; the other keys are string literals. This gives the chat mapping a single source of identity within the crate while keeping the external tool names explicit in the match expression.

## Lookup Flow

Version selection is deterministic and happens in two stages: conditional compilation determines which mappings exist, and the runtime match selects one of those mappings by key.

```mermaid
flowchart TD
    Start["Receive tool key"] --> Match["Evaluate match expression"]
    Match --> Chat{"Chat feature compiled?"}
    Match --> Mesh{"MeshCentral feature compiled?"}
    Match --> Fleet{"FleetMDM feature compiled?"}
    Match --> Osquery{"osquery feature compiled?"}
    Chat -->|"yes and key matches"| ChatVersion["Return OPENFRAME_CHAT_VERSION"]
    Mesh -->|"yes and key matches"| MeshVersion["Return MESHCENTRAL_AGENT_VERSION"]
    Fleet -->|"yes and key matches"| FleetVersion["Return FLEETMDM_AGENT_VERSION"]
    Osquery -->|"yes and key matches"| OsqueryVersion["Return OSQUERY_VERSION"]
    Chat -->|"no or key differs"| None["Return None"]
    Mesh -->|"no or key differs"| None
    Fleet -->|"no or key differs"| None
    Osquery -->|"no or key differs"| None
```

Because disabled feature arms are removed at compile time, a disabled override is not represented as a runtime configuration entry. The fallback arm remains available for all unknown or unavailable keys.

## Compile-Time Configuration

Each supported override is guarded by a Cargo feature and obtains its value through Rust's `env!` macro. Consequently:

1. The feature must be enabled when the client is compiled.
2. The corresponding environment variable must be available to the compiler.
3. The value becomes part of the resulting binary.
4. Changing the environment variable requires rebuilding the client.

The module does not read process environment variables while the client is running. Runtime environment changes therefore cannot alter a value already embedded in a binary.

```mermaid
sequenceDiagram
    participant Build as "Client Build"
    participant Compiler as "Rust Compiler"
    participant Module as "Model Tool Version Overrides"
    participant Caller as "Client Caller"
    Build->>Compiler: Enable feature and provide version environment variable
    Compiler->>Module: Compile matching env! value into lookup
    Caller->>Module: Call lookup with tool key
    Module-->>Caller: Return Some(static version) or None
```

## Component Interaction

Model Tool Version Overrides is a leaf-style utility: it does not own installation or update operations. A higher-level client component can use its result while constructing download, installation, update, or tool-agent requests. Those operations remain responsible for deciding what to do when the result is `None`.

```mermaid
flowchart TD
    ToolIdentity["Tool Identity"] --> OverrideLookup["Model Tool Version Overrides"]
    OverrideLookup -->|"Some version"| VersionSelection["Use Explicit Tool Version"]
    OverrideLookup -->|"None"| NormalResolution["Continue Normal Resolution"]
    VersionSelection --> ToolOperation["Installation Or Update Operation"]
    NormalResolution --> ToolOperation
```

The module itself makes no assumptions about whether the caller is installing a tool, updating an existing tool, resolving a download asset, or reporting an installed version. That separation keeps version policy independent from side effects.

## Data And Ownership Model

The module has no persistent data structures and no mutable state. Its data model is limited to:

- An input tool key borrowed as `&str`.
- A compile-time version borrowed as `&'static str`.
- An `Option` indicating whether an override exists.

This produces a simple ownership boundary:

```mermaid
classDiagram
    class ToolVersionOverrides {
        <<module>>
        +lookup(tool_key: &str) Option~&'static str~
    }
    class ToolKey {
        +value: str
    }
    class StaticVersion {
        +value: str
        +lifetime: static
    }
    ToolVersionOverrides ..> ToolKey : accepts
    ToolVersionOverrides ..> StaticVersion : may return
```

No file, database, network, or service dependency is accessed by `lookup`.

## Failure And Fallback Behavior

The only negative result is `None`. It represents either an unknown key or a known key whose feature-gated mapping is absent from the current build. The caller must therefore treat `None` as “no compile-time override is available,” not as evidence that the tool is unsupported.

Recommended caller behavior is:

1. Call `lookup` with the canonical tool key.
2. If the result is `Some`, use that version as an explicit override.
3. If the result is `None`, continue with the caller's normal version-resolution policy.
4. Keep installation, download, and validation errors in the owning service rather than introducing them into this module.

## Extension Guidance

To add another override, maintain the existing pattern:

1. Define or reuse the tool's canonical key.
2. Add a dedicated Cargo feature.
3. Provide a build-time environment variable for the version.
4. Add a conditional match arm using `env!`.
5. Ensure the caller's normal path still handles `None`.
6. Add coverage for both the enabled mapping and the fallback behavior in the owning test suite.

The implementation should remain a pure lookup. Avoid adding runtime environment reads, network calls, filesystem access, or installation side effects here.

## Operational Considerations

- **Reproducibility:** The effective override is determined by build features and build-time environment values, so release pipelines should record both.
- **Auditability:** A version is embedded in the binary and cannot be changed without producing a new build.
- **Compatibility:** Unknown keys safely fall through to `None`, allowing new tools to use existing resolution logic until an explicit override is introduced.
- **Security:** The function does not fetch remote content or interpret user-provided values as commands. Validation of version format, if required, belongs to the consuming operation.
- **Portability:** The lookup itself is platform-independent; platform-specific behavior belongs to downstream tool installation and execution components.

## Summary

Model Tool Version Overrides is a compile-time policy boundary for selected OpenFrame client tools. Its `lookup` function provides a zero-allocation mapping from canonical tool keys to embedded versions when feature flags and build variables enable those mappings. Every other key receives `None`, leaving normal version resolution to the caller. This keeps version pinning explicit, deterministic, and separate from the client’s operational services.
