# Tool Os Gate

The Tool Os Gate module is a small compatibility decision point in the OpenFrame client. It determines whether a tool download configuration is compatible with the device's current operating-system version before a tool change proceeds. The module is implemented in the OpenFrame OSS Library and executed by this repository's OpenFrame client through the `openframe_agent_lib` client code.

The module exposes two core concepts:

- `ToolChange`, a result enum representing whether a tool operation completed or was rejected as unsupported.
- `os_version_shortfall`, a compatibility helper that reports when the current device is below a configured minimum operating-system version.

Source implementation: [Tool Os Gate source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_os_gate.rs).

## Purpose And Scope

Tool Os Gate provides a focused guard for operating-system version requirements. It does not download assets, install tools, inspect the host operating system, or publish an operational result. Instead, it evaluates already-parsed download configurations and returns an optional human-readable reason when the selected configuration cannot run on the current device.

The module is intentionally conservative:

- It considers only configurations that match the current operating system.
- It requires a minimum operating-system version on the matching configuration.
- It requires a current operating-system version from the caller.
- It returns no shortfall when any required compatibility input is unavailable.
- It preserves the configured operating-system name for unknown platforms while normalizing known names for user-facing messages.

## Architectural Position

Tool Os Gate sits between tool configuration selection and tool installation or update execution. The surrounding client services are responsible for obtaining configurations, determining the current operating-system version, and acting on the decision. The gate itself remains stateless and deterministic for a given configuration list and current version.

```mermaid
flowchart LR
    ConfigSource["Tool Download Configurations"] --> Gate["Tool Os Gate"]
    HostInfo["Current OS Version"] --> Gate
    Gate --> Decision["Compatible or OS Version Shortfall"]
    Decision --> Installer["Tool Installation or Update Flow"]
    Decision --> Report["Unsupported Result or User-Facing Reason"]
```

The module is part of the `openframe-client-core` capability set in the OpenFrame OSS Library. In this repository, it is used at runtime by the OpenFrame client applications and related tool-management services. The broader tool lifecycle includes installation, updates, execution, restart, and uninstall operations; Tool Os Gate only supplies the operating-system compatibility check for that lifecycle.

## Core Components

### Tool Change

`ToolChange` is an enum with two states:

| Variant | Meaning |
| --- | --- |
| `Done` | The associated tool change completed successfully. |
| `NotSupported(String)` | The operation is not supported, with a reason explaining the incompatibility. |

The enum provides a common result vocabulary for callers that need to distinguish successful tool changes from supportedness failures. The provided implementation file defines the enum, while `os_version_shortfall` supplies the specific operating-system shortfall text that can be used by a caller when constructing a rejection result.

### OS Version Shortfall

`os_version_shortfall` accepts:

- A slice of `DownloadConfiguration` values.
- An optional current `OsVersionNumber`.

Its return value is `Option<String>`:

- `Some(message)` means a matching configuration requires a newer operating-system version.
- `None` means no shortfall was found or the gate did not have enough information to evaluate one.

The function selects the first configuration that both matches the current operating system and declares a minimum version. It then compares the supplied current version with that minimum. When the current version is lower, it returns a message in the form `needs <OS> <minimum> or later, this device runs <current>`.

## Decision Flow

```mermaid
flowchart TD
    Start["Receive Configurations And Current Version"] --> Match["Find First Configuration Matching Current OS"]
    Match --> Minimum{{"Minimum OS Version Present?"}}
    Minimum -->|"No"| NoShortfall["Return No Shortfall"]
    Minimum -->|"Yes"| Current{{"Current OS Version Present?"}}
    Current -->|"No"| NoShortfall
    Current -->|"Yes"| Compare["Compare Current Version With Minimum"]
    Compare --> Meets{{"Current Version Meets Minimum?"}}
    Meets -->|"Yes"| NoShortfall
    Meets -->|"No"| Message["Return OS Version Shortfall Message"]
```

## Detailed Behavior

### Configuration Selection

The function iterates through the supplied configurations and filters them using `DownloadConfiguration::matches_current_os()`. It then selects the first matching configuration whose `min_os_version` is present.

This means that:

1. Configurations for other operating systems are ignored.
2. A matching configuration without a minimum version does not produce a comparison by itself.
3. The first matching configuration with a minimum version determines the check.
4. The function does not merge or compute the strictest minimum across all matching configurations.

Callers should therefore provide an ordered configuration list when order has semantic meaning. If multiple matching entries can exist, the ordering determines which minimum version is evaluated.

### Version Presence

The current version is optional because callers may not be able to identify or parse the host version. If it is absent, the function returns `None` rather than treating the device as incompatible. This avoids inventing a failure reason from incomplete system information.

The minimum version is also optional in each download configuration. A configuration without a minimum version does not participate in the shortfall check.

### Version Comparison

`OsVersionNumber` supplies the comparison semantics. Tool Os Gate uses the type's ordering directly and reports a shortfall only when the current version is less than the configured minimum. Equal versions and newer versions pass this check.

The gate does not perform string parsing, normalization, or platform-specific comparison itself. Those responsibilities belong to the operating-system version model and the code that constructs `OsVersionNumber` values.

### Operating-System Display Names

The configured operating-system identifier is normalized only for the returned message:

| Configured value, case-insensitive | Display value |
| --- | --- |
| `macos` | `macOS` |
| `windows` | `Windows` |
| `linux` | `Linux` |
| Any other value | The configured value as supplied |

This formatting improves messages for known platforms without preventing the library from handling an unknown or future platform identifier.

## End-To-End Interaction

The following sequence describes the expected interaction with surrounding client code. The caller obtains platform-specific download metadata and current host information, invokes the gate, and decides whether to continue with a tool operation.

```mermaid
sequenceDiagram
    participant Caller as Tool Lifecycle Caller
    participant Config as Download Configuration
    participant System as OS Version Provider
    participant Gate as Tool Os Gate
    participant Action as Tool Change Action

    Caller->>Config: Load candidate download configurations
    Caller->>System: Read current OS version
    Caller->>Gate: Evaluate configurations and current version
    Gate->>Config: Check current OS match
    Gate->>Gate: Compare current version with minimum
    alt Version is sufficient
        Gate-->>Caller: No shortfall
        Caller->>Action: Continue installation or update
        Action-->>Caller: Complete tool change
    else Version is below minimum
        Gate-->>Caller: Return shortfall message
        Caller->>Action: Reject unsupported tool change
        Action-->>Caller: Report NotSupported reason
    end
```

## Inputs And Outputs

| Input or output | Type | Role |
| --- | --- | --- |
| Candidate configurations | `DownloadConfiguration` slice | Supplies OS matching and minimum-version metadata. |
| Current version | Optional `OsVersionNumber` | Represents the device's detected OS version. |
| Shortfall result | Optional string | Explains why the current OS is too old, when applicable. |
| Tool operation result | `ToolChange` | Allows a caller to represent completion or unsupported operation. |

The module has no direct network, filesystem, process, or persistence responsibilities. It therefore has no independent configuration, credentials, or external service endpoint.

## Integration With Tool Lifecycle Services

Tool Os Gate is most relevant to the client components that manage tool assets and changes:

- Download configuration handling supplies the candidate assets and their platform requirements.
- Tool installation and update services can use the shortfall message before downloading or replacing an asset.
- Tool operation coordination can convert the message into `ToolChange::NotSupported`.
- Tool result and reporting services can propagate the reason to the control plane or local diagnostics.
- OS information providers supply the `OsVersionNumber` used by the comparison.

These responsibilities remain outside this module. Keeping them separate allows the gate to be reused by installation and update paths without coupling compatibility logic to transport or process management.

## Failure And Edge Cases

### No Matching Configuration

When no configuration matches the current operating system, the function returns `None`. The function does not state that the tool is supported; it only states that no OS version shortfall was identified. The caller must decide how to handle the absence of a usable configuration.

### Matching Configuration Without A Minimum

When a matching configuration has no minimum version, that configuration cannot establish a shortfall. If no later matching configuration with a minimum version is found, the result is `None`.

### Missing Current Version

When the current version is `None`, the function returns `None`. Callers that require a definitive compatibility decision should perform a separate system-information or diagnostics check before proceeding.

### Older Current Version

When the current version is below the minimum, the result contains a platform-aware message. The comparison is strict, so the minimum version itself is accepted.

### Unknown Operating System Name

An unknown OS name is retained in the diagnostic message. This preserves information for future platforms and avoids silently labeling an unfamiliar platform as a known one.

## Testing Considerations

The implementation declares a colocated test module through `tool_os_gate_tests.rs`. Tests for this module should cover both the enum and the compatibility helper, including:

- Matching configurations with current versions below, equal to, and above the minimum.
- Configurations for non-matching operating systems.
- Matching configurations without a minimum version.
- Missing current operating-system versions.
- Multiple matching configurations and first-match behavior.
- Case-insensitive display normalization for macOS, Windows, and Linux.
- Preservation of unknown operating-system names.
- Exact formatting of the returned shortfall message.

Because the helper is pure with respect to its inputs, these cases can be tested without network services, filesystem fixtures, or process control.

## Operational Guidance

When integrating Tool Os Gate into a tool change path:

1. Build or load the candidate `DownloadConfiguration` values before invoking the gate.
2. Supply the best available `OsVersionNumber` rather than reconstructing version comparisons in the caller.
3. Treat `Some(message)` as an explicit compatibility rejection.
4. Do not treat `None` as proof that a usable asset exists; separately validate that a matching downloadable configuration was selected.
5. Preserve the returned message when presenting diagnostics or constructing a `NotSupported` result.
6. Keep configuration ordering intentional when multiple matching entries are possible.

## Dependency And Ownership Boundary

Tool Os Gate is source-owned by the OpenFrame OSS Library and consumed by the OpenFrame client in this repository. Its direct code dependencies are the library's `DownloadConfiguration` model and `OsVersionNumber` model. The module does not depend on the Java services, database modules, gateway, or deployment manifests listed elsewhere in the OpenFrame platform.

The runtime relationship is:

```mermaid
flowchart TD
    Library["OpenFrame OSS Library"] --> Client["OpenFrame Client"]
    Client --> ConfigModel["DownloadConfiguration Model"]
    Client --> VersionModel["OsVersionNumber Model"]
    Client --> Gate["Tool Os Gate"]
    Gate --> ToolFlow["Tool Installation Or Update Flow"]
```

This boundary is important when changing the module: compatibility behavior should remain independent of transport and persistence concerns, while changes to the model comparison or configuration matching contracts should be reviewed together with the gate.

## Summary

Tool Os Gate is a deterministic operating-system compatibility guard for OpenFrame client tool changes. It identifies the first applicable download configuration with a minimum OS version, compares that requirement with the current device version, and returns a normalized diagnostic when the device is too old. It deliberately leaves asset selection, system discovery, installation, reporting, and recovery to surrounding services, making it a small and testable compatibility boundary within the client architecture.
