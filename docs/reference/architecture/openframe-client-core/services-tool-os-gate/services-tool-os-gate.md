# Services Tool Os Gate

The Services Tool Os Gate module is a small compatibility gate in the OpenFrame client. It evaluates whether a downloadable tool asset can run on the device's current operating-system version before a tool change proceeds. The module is implemented in the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client.

The gate has two responsibilities:

- Represent the result of a tool change with `ToolChange`.
- Detect an operating-system version shortfall with `os_version_shortfall`.

Source implementation: [OpenFrame OSS Library `tool_os_gate.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_os_gate.rs).

## Module Scope

Services Tool Os Gate does not download assets, install tools, compare arbitrary version strings, or perform operating-system discovery. It receives those inputs from adjacent client services and returns a human-readable incompatibility reason when the selected asset requires a newer operating-system version.

The module works with two model concepts:

- `DownloadConfiguration`, which describes an asset's target operating system and optional minimum operating-system version.
- `OsVersionNumber`, which represents the current device version.

The module is therefore a policy boundary between asset selection and a later tool installation or update operation.

## Architecture Overview

Services Tool Os Gate sits inside the OpenFrame client service layer. Download configurations are filtered for the current operating system, and the current operating-system version is compared with the selected configuration's minimum version.

```mermaid
flowchart LR
    AssetService["Tool Asset Orchestrator"] --> Configs["DownloadConfiguration List"]
    DeviceInfo["Current Device OS"] --> Version["OsVersionNumber"]
    Configs --> Gate["Services Tool Os Gate"]
    Version --> Gate
    Gate --> Decision["ToolChange Decision"]
    Decision --> Install["Installation or Update Flow"]
```

The implementation is part of the Rust client artifact supplied by OpenFrame OSS Library rather than a Java service in this repository. The tenant repository consumes the related client artifact at version `0.0.5` through the `openframe_agent_lib` Cargo dependency.

## Core Components

### Tool Change

`ToolChange` is an outcome enum with two variants:

- `Done`: the requested tool change completed or is considered acceptable by the caller.
- `NotSupported(String)`: the requested change is not supported, with a message explaining the limitation.

The enum derives `Debug`, `PartialEq`, and `Eq`, making it suitable for diagnostics and deterministic unit-test assertions. The enum itself does not perform the operating-system check; callers decide when a gate result should become a `ToolChange` outcome.

### Os Version Shortfall

`os_version_shortfall` has the following conceptual contract:

```text
os_version_shortfall(configurations, current_version) -> optional_reason
```

It returns `Some(reason)` only when all of the following are true:

1. At least one configuration matches the current operating system.
2. The first matching configuration has a minimum operating-system version.
3. A current device version is available.
4. The current version is lower than the configured minimum.

The returned message follows this form:

```text
needs <Operating System> <minimum version> or later, this device runs <current version>
```

Operating-system names are normalized for the recognized values `macos`, `windows`, and `linux`, producing `macOS`, `Windows`, and `Linux`. Other values retain the spelling supplied by the configuration.

## Decision Flow

```mermaid
flowchart TD
    Start["Receive Download Configurations and Current OS Version"] --> Match["Find Configuration Matching Current OS"]
    Match -->|"No match"| NoReason["Return No Shortfall"]
    Match -->|"Match found"| Minimum["Read Minimum OS Version"]
    Minimum -->|"No minimum"| NoReason
    Minimum -->|"Minimum found"| Current["Read Current OS Version"]
    Current -->|"Unavailable"| NoReason
    Current -->|"Available"| Compare["Compare Current Version With Minimum"]
    Compare -->|"Current Meets Minimum"| NoReason
    Compare -->|"Current Is Older"| Reason["Return Shortfall Message"]
```

The implementation uses the first matching configuration that also exposes a minimum version. This means configuration ordering matters when multiple entries match the current operating system. A caller that needs a different precedence policy must order or preselect configurations before invoking the gate.

## Data Flow

```mermaid
sequenceDiagram
    participant Orchestrator as Tool Asset Orchestrator
    participant Gate as Services Tool Os Gate
    participant Config as DownloadConfiguration
    participant Version as OsVersionNumber

    Orchestrator->>Gate: Pass configurations and current version
    Gate->>Config: Check matches_current_os()
    Config-->>Gate: Matching configuration
    Gate->>Config: Read min_os_version
    Config-->>Gate: Minimum version or none
    Gate->>Version: Compare current version with minimum
    Version-->>Gate: Older or compatible
    Gate-->>Orchestrator: Optional shortfall reason
```

## Operating-System Matching

The gate delegates operating-system matching to `DownloadConfiguration::matches_current_os()`. This keeps platform detection and asset-selection rules outside the gate. Services Tool Os Gate only consumes the matching result and applies the minimum-version constraint.

The gate does not treat a missing current version as a failure message. If the caller cannot provide an `OsVersionNumber`, the function returns no shortfall. This behavior avoids asserting incompatibility when the required comparison data is unavailable, but callers remain responsible for deciding whether missing version information should block a larger operation.

## Version Comparison

The comparison is performed through the ordering implemented by `OsVersionNumber`. The gate asks whether the current version is less than the minimum version:

- Current version lower than minimum: return a shortfall message.
- Current version equal to or greater than minimum: return no shortfall.

Version parsing and normalization are outside this module. The gate assumes that the supplied `OsVersionNumber` values are already valid and comparable.

## Integration With Tool Operations

Services Tool Os Gate is best understood as a precondition check for tool installation, update, or asset replacement. A typical higher-level flow is:

```mermaid
flowchart TD
    Request["Tool Change Request"] --> Assets["Resolve Candidate Assets"]
    Assets --> Gate["Services Tool Os Gate"]
    Gate -->|"No shortfall"| Lock["Acquire Tool Operation Guard"]
    Lock --> Apply["Install or Update Tool"]
    Gate -->|"Shortfall"| Unsupported["Return ToolChange::NotSupported"]
    Apply --> Done["Return ToolChange::Done"]
```

The gate does not acquire locks or stop running processes. Those concerns belong to neighboring tool-operation services. Keeping the check pure and input-driven makes it reusable before potentially disruptive operations.

## Edge Cases And Behavior

### No Matching Configuration

When no configuration matches the current operating system, the function returns `None`. The caller must distinguish this case from a configuration that explicitly supports the operating system but requires a newer version.

### Matching Configuration Without a Minimum

A matching configuration without `min_os_version` produces no shortfall. Such a configuration imposes no minimum-version restriction through this module.

### Missing Current Version

When `current` is `None`, the function returns `None`, even if the selected configuration specifies a minimum version.

### Multiple Matching Configurations

The function selects the first matching configuration that has a minimum version. It does not calculate the maximum minimum version across all matching configurations.

### Unknown Operating-System Label

Only three labels receive display-name normalization: `macos`, `windows`, and `linux`, using case-insensitive matching. Unknown labels are included in the diagnostic message as supplied by the configuration.

## Error And Result Semantics

`os_version_shortfall` communicates its result through `Option<String>` rather than an exception or a specialized error type:

| Result | Meaning |
| --- | --- |
| `None` | No operating-system shortfall was detected, or the required comparison inputs were not available. |
| `Some(message)` | The device version is below the minimum required by the selected matching configuration. |

`ToolChange::NotSupported(String)` is the richer operation-level representation available to callers that need to convert a shortfall into a tool-change outcome. The conversion is not performed inside the provided implementation.

## Testing Considerations

The source file declares a colocated test module at `tool_os_gate_tests.rs`. Tests for this module should cover:

- A current version below the configured minimum.
- A current version equal to the minimum.
- A current version above the minimum.
- No matching operating-system configuration.
- A matching configuration without a minimum version.
- A missing current version.
- Case normalization for macOS, Windows, and Linux labels.
- Preservation of unknown operating-system labels.
- Selection behavior when multiple matching configurations are present.
- Equality and debug behavior of `ToolChange` variants.

Because the gate is input-driven and has no visible I/O in the provided implementation, these cases can be tested without network access, filesystem state, or a running tool process.

## Operational Guidance

When integrating this gate into a tool workflow:

1. Resolve the candidate download configurations before calling the gate.
2. Supply the current `OsVersionNumber` from the client platform layer when available.
3. Treat a returned shortfall message as a compatibility decision, not as a download failure.
4. Preserve the message when converting the result into `ToolChange::NotSupported` so operators can see both the required and detected versions.
5. Ensure configuration ordering is intentional when more than one matching configuration can contain a minimum version.

## Dependency Boundaries

Services Tool Os Gate depends directly on the client model layer:

- `DownloadConfiguration` provides operating-system matching and minimum-version metadata.
- `OsVersionNumber` provides comparable current-version values.

It does not directly depend on network clients, NATS publishers, service managers, filesystem helpers, or platform-specific executors. Those dependencies belong to the broader OpenFrame client around this gate.

## Source And Ownership

The implementation documented here is maintained in the OpenFrame OSS Library and consumed by the OpenFrame OSS Tenant client. The source file and revision documented for this module are available at the verified upstream link:

[OpenFrame OSS Library `tool_os_gate.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_os_gate.rs)
