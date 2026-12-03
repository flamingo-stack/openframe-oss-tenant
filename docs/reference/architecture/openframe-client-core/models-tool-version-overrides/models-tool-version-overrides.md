# Models Tool Version Overrides

The Models Tool Version Overrides module provides a compile-time lookup table for tool-agent version overrides in the OpenFrame client. It maps a known tool identifier to a version embedded in the client binary and returns no override for tools that are not enabled or not recognized.

The module contains one public function, `lookup`, and is implemented in the upstream OpenFrame OSS Library as part of the `openframe_agent_lib` client artifact. OpenFrame OSS Tenant runs this code through its client service images rather than defining a separate tenant-side implementation.

## Purpose And Scope

The Models Tool Version Overrides module solves a narrow version-resolution problem:

- A caller supplies a tool identifier such as `meshcentral-server`, `fleetmdm-server`, or `osqueryd`.
- The module checks whether the corresponding compile-time feature is enabled.
- If enabled, it returns the version embedded through an environment variable during compilation.
- If disabled or unknown, it returns `None`.

This design allows one client binary to support multiple optional tool integrations without making every version override available in every build. It also keeps version values immutable at runtime: changing an override requires rebuilding the artifact with a different environment value and the relevant feature enabled.

## Ownership And Runtime Context

| Item | Value |
| --- | --- |
| Implementation | OpenFrame OSS Library, `clients/openframe-client/src/models/tool_version_overrides.rs` |
| Artifact context | `openframe_agent_lib` / OpenFrame client |
| Consuming service | OpenFrame OSS Tenant client service |
| Public operation | `lookup(tool_key: &str) -> Option<&'static str>` |
| Configuration phase | Build time |
| Runtime storage | None; returned values are static string references |

The implementation source is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/tool_version_overrides.rs).

## Architecture Overview

The module sits between client-side tool-management code and the build configuration that supplies pinned tool versions. Tool installation and update flows can ask for an override without knowing how the value was compiled into the binary.

```mermaid
flowchart LR
    BuildConfig["Build Features And Version Environment"] -->|"Compile-time embedding"| OverrideTable["Models Tool Version Overrides"]
    ToolFlow["Client Tool Installation Or Update Flow"] -->|"lookup(tool_key)"| OverrideTable
    OverrideTable -->|"Some(static version)"| VersionResolver["Effective Version Resolution"]
    OverrideTable -->|"None"| DefaultResolution["Default Or Remote Version Resolution"]
    VersionResolver --> ToolFlow
    DefaultResolution --> ToolFlow
```

### Component Relationships

The module itself is intentionally independent of network clients, persistence, and operating-system-specific installation code. Its relationships are based on the returned value:

- Tool installation and download models can use the result when calculating an effective version.
- Tool update services can use the result to prefer a build-pinned version for selected tools.
- Tools without an override continue through the normal version-selection path.
- The client build pipeline supplies feature flags and environment variables; no runtime service supplies them.

The module tree identifies adjacent client concepts such as the tool installation message, download configuration, tool-agent update service, and GitHub download service. Those modules own installation or download behavior; Models Tool Version Overrides only supplies the optional version value.

## Lookup Contract

```rust
pub fn lookup(tool_key: &str) -> Option<&'static str>
```

### Input

`tool_key` is a borrowed string slice containing the canonical tool identifier used by the client. Matching is exact and case-sensitive. The function does not normalize whitespace, aliases, capitalization, or separators.

### Output

The function returns:

- `Some(version)` when the identifier matches a supported override and its feature is enabled.
- `None` when the identifier is unknown or the matching feature is not enabled.

The returned version is an `&'static str`, because enabled values come from compile-time environment expansion through Rust's `env!` macro. The function does not allocate and does not perform I/O.

## Supported Overrides

| Tool Identifier | Feature Gate | Build-Time Variable | Result When Enabled |
| --- | --- | --- | --- |
| `CHAT_TOOL_AGENT_ID` constant from the client models | `openframe-chat-version` | `OPENFRAME_CHAT_VERSION` | Embedded chat tool version |
| `meshcentral-server` | `meshcentral-agent-version` | `MESHCENTRAL_AGENT_VERSION` | Embedded MeshCentral agent version |
| `fleetmdm-server` | `fleetmdm-agent-version` | `FLEETMDM_AGENT_VERSION` | Embedded FleetMDM agent version |
| `osqueryd` | `osquery-version` | `OSQUERY_VERSION` | Embedded osquery version |

The chat entry is matched through the shared `CHAT_TOOL_AGENT_ID` model constant rather than a literal string. The remaining entries use literal tool identifiers.

The exact value for each row is not defined by this source file. It is supplied by the build environment, and the relevant feature must be enabled for the `env!` expression to participate in the compiled match arm.

## Resolution Flow

```mermaid
flowchart TD
    Start["Caller Provides Tool Identifier"] --> Match["Match Exact Tool Identifier"]
    Match --> ChatGate{{"Chat Feature Enabled?"}}
    Match --> MeshGate{{"MeshCentral Feature Enabled?"}}
    Match --> FleetGate{{"FleetMDM Feature Enabled?"}}
    Match --> OsqueryGate{{"osquery Feature Enabled?"}}
    Match --> Unknown["No Matching Arm"]
    ChatGate -->|"Yes"| ChatVersion["Return OPENFRAME_CHAT_VERSION"]
    ChatGate -->|"No"| NoOverride["Return None"]
    MeshGate -->|"Yes"| MeshVersion["Return MESHCENTRAL_AGENT_VERSION"]
    MeshGate -->|"No"| NoOverride
    FleetGate -->|"Yes"| FleetVersion["Return FLEETMDM_AGENT_VERSION"]
    FleetGate -->|"No"| NoOverride
    OsqueryGate -->|"Yes"| OsqueryVersion["Return OSQUERY_VERSION"]
    OsqueryGate -->|"No"| NoOverride
    Unknown --> NoOverride
```

The feature checks are compile-time conditional compilation directives. They are not runtime branches controlled by a configuration file or feature-flag message. Consequently, an executable built without a feature has no active override arm for that tool.

## Build-Time Behavior

Each enabled override uses `env!` to embed a required environment variable. This has two important consequences:

1. The variable must be present when the Rust crate is compiled. A missing required variable causes a build failure for an enabled feature rather than a runtime fallback.
2. The value becomes part of the compiled artifact. Changing it requires rebuilding the client artifact.

A build can therefore select a supported subset of overrides:

```text
Feature enabled                  Environment variable              Runtime result
-------------------------------  --------------------------------  ------------------------------
meshcentral-agent-version        MESHCENTRAL_AGENT_VERSION         meshcentral-server -> Some(value)
(no osquery-version feature)     OSQUERY_VERSION is not consulted  osqueryd -> None
```

The table is illustrative of the conditional behavior. The actual feature and environment-variable configuration belongs to the upstream client build configuration, not to this source file.

## Data Flow During Tool Version Resolution

```mermaid
sequenceDiagram
    participant ToolFlow as Tool Management Flow
    participant Lookup as Models Tool Version Overrides
    participant Build as Compiled Build Metadata
    participant Resolver as Effective Version Resolver

    ToolFlow->>Lookup: lookup(tool_key)
    Lookup->>Build: Read enabled static match arm
    Build-->>Lookup: Embedded version or no arm
    Lookup-->>ToolFlow: Some(version) or None
    ToolFlow->>Resolver: Apply override when present
    Resolver-->>ToolFlow: Effective tool version
```

The module does not contact a registry, query an API, read a file, or inspect the host operating system. Any remote or local version discovery happens in the caller's broader tool-management flow.

## Exact Matching And Fallback Semantics

The match expression defines the following semantics:

- Matching is exact. For example, `meshcentral-server` is distinct from `MeshCentral-server` and `meshcentral`.
- Unknown identifiers fall through to `_` and return `None`.
- A known identifier whose feature is disabled also returns `None`, because its conditional match arm is omitted from that build.
- The function does not distinguish between an unknown identifier and a known-but-disabled identifier at runtime.
- The function does not validate the contents of an embedded version string. Version-format validation, comparison, and compatibility checks remain the responsibility of downstream code.

This fallback behavior allows callers to use the function as an optional override lookup rather than having to know which client features were compiled into a particular distribution.

## Integration With Tool Management

The module is a supporting model used by the wider OpenFrame client. A typical integration is conceptually equivalent to the following flow:

1. A tool installation or update request identifies a tool.
2. The client asks `lookup` for a build-pinned version.
3. If a value is returned, the caller treats it as an available version override.
4. If `None` is returned, the caller uses its normal asset, package, or remote-version logic.
5. The selected version is passed to the appropriate download, installation, or update operation.

```mermaid
flowchart TD
    Request["Tool Installation Or Update Request"] --> Identify["Identify Canonical Tool Key"]
    Identify --> Lookup["Call lookup(tool_key)"]
    Lookup --> HasOverride{{"Override Available?"}}
    HasOverride -->|"Yes"| Pinned["Use Embedded Version"]
    HasOverride -->|"No"| Normal["Use Normal Version Selection"]
    Pinned --> Asset["Resolve Tool Asset"]
    Normal --> Asset
    Asset --> Install["Download Or Install Tool"]
```

The module should not be treated as the source of tool assets, download URLs, installation types, or deployment policy. It only answers whether a compiled version override exists for a key.

## Failure And Edge Cases

| Situation | Behavior | Operational Meaning |
| --- | --- | --- |
| Unknown tool key | Returns `None` | Continue with the caller's standard resolution path |
| Known key, feature disabled | Returns `None` | This binary does not provide an override for that tool |
| Enabled feature, missing build variable | Build fails | Correct the build environment before producing the artifact |
| Enabled feature, empty variable value | Returns the embedded empty string if compilation permits it | Downstream version validation must reject or handle it |
| Different capitalization or alias | Returns `None` | Use the canonical tool identifier |
| Runtime configuration changes | No effect | Rebuild the client to change an embedded value |

The source function has no error type because lookup misses are represented as the optional result `None`. Build-time configuration errors are handled by the compiler rather than by the function.

## Testing And Verification Guidance

Tests or build checks for this module should verify both feature configurations and lookup behavior:

- With each version feature enabled and its environment variable set, the corresponding canonical key returns `Some` with the expected value.
- With a feature disabled, the associated key returns `None`.
- An unknown key returns `None` in every build configuration.
- Near matches, aliases, and differently cased keys return `None` unless they are explicitly added as match arms.
- Enabling a feature without its required environment variable fails the build as expected.

Because the function is deterministic and side-effect free, unit tests do not need network services, filesystem fixtures, credentials, or running tool processes. Configuration-matrix tests are more valuable than runtime integration fixtures for this module.

## Maintenance Considerations

When adding a new override:

1. Define or confirm the canonical tool identifier.
2. Add a feature-gated match arm.
3. Choose a required build-time environment variable with a clear name.
4. Document the feature and variable in the build configuration and release process.
5. Add enabled and disabled configuration tests.
6. Confirm that callers interpret `None` as fallback rather than as a fatal installation error.

When removing or renaming an identifier, review the tool installation and update flows that produce the key. Exact matching means a rename can silently turn an override into a fallback unless all producers and configuration are updated together.

## Security And Reliability Notes

The module does not retrieve arbitrary versions from user input. Only identifiers compiled into the match expression can select an override, which limits the lookup surface. However, the build environment remains trusted input: an incorrect or compromised version variable is embedded into every artifact produced by that build.

Release pipelines should therefore:

- Set version variables from reviewed, reproducible build inputs.
- Record the feature configuration used for each client artifact.
- Verify the resulting embedded versions before distribution.
- Keep the fallback path safe when an override is absent.

## Summary

Models Tool Version Overrides is a small, deterministic boundary between build metadata and client tool-management logic. Its `lookup` function maps a fixed set of canonical tool identifiers to compile-time embedded versions when the corresponding features are enabled. All other cases return `None`, allowing the client to continue with normal version resolution. The module has no runtime dependencies, persistent state, network behavior, or platform-specific logic.