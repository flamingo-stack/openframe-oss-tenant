# Tool Os Gate

Tool Os Gate is a small operating-system compatibility gate in the OpenFrame client. It evaluates download configurations against the device's current operating-system version and reports when a tool cannot be used because the device is below the configured minimum version.

The module is implemented in the OpenFrame OSS Library and runs as part of the `openframe-client` service in this repository. Its source is [`tool_os_gate.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_os_gate.rs).

## Purpose And Scope

Tool Os Gate provides two related pieces of behavior:

- `ToolChange`, an outcome enum representing a completed tool change or an unsupported operation with an explanatory message.
- `os_version_shortfall`, a pure compatibility check that detects whether the current device operating-system version is below the minimum required by the applicable download configuration.

The module does not download assets, install tools, select a tool version, or mutate client state. Those responsibilities remain with the surrounding client services, including the download configuration model and tool installation flow.

## Module Context

The module belongs to the `openframe-client-core` portion of the client library. It is consumed at runtime by this repository's client application through the `openframe_agent_lib` Cargo artifact supplied by the OpenFrame OSS Library.

The relevant inputs come from the client model layer:

- `DownloadConfiguration` describes an installable asset and its platform constraints, including `matches_current_os()` and an optional `min_os_version`.
- `OsVersionNumber` represents the detected operating-system version and supports ordering against the configured minimum.

The module's direct dependency relationship is shown below.

```mermaid
flowchart LR
    Config["DownloadConfiguration"] --> Gate["Tool Os Gate"]
    Version["OsVersionNumber"] --> Gate
    Gate --> Result["ToolChange or shortfall message"]
    Gate --> Client["OpenFrame Client Tool Flow"]
```

## Architecture Overview

Tool Os Gate is deliberately narrow. It sits between configuration and an operation that may change or install a tool. The caller supplies already-loaded download configurations and an optional current version. Tool Os Gate performs only the compatibility decision and returns either no shortfall or a human-readable reason.

```mermaid
flowchart TD
    App["OpenFrame Client"] --> Service["Tool Operation Service"]
    Service --> Gate["Tool Os Gate"]
    Gate --> Match["Find Applicable Configuration"]
    Match --> Minimum["Read Minimum OS Version"]
    Minimum --> Compare["Compare Current Version"]
    Compare --> Allowed["No Shortfall"]
    Compare --> Blocked["OS Version Shortfall"]
    Blocked --> Message["Formatted Explanation"]
```

The module has no network, filesystem, process, or platform API dependency in the provided implementation. It is therefore deterministic for a given configuration list and current version.

## Core Components

### Tool Change

`ToolChange` is a public Rust enum with two variants:

- `Done`: indicates that the associated tool change completed.
- `NotSupported(String)`: indicates that the requested change is unsupported and carries a reason string.

The provided source defines the type but does not show a constructor or a function in this module that returns it. Callers should treat the string in `NotSupported` as diagnostic or user-facing explanation text and should not assume a particular error-code format.

### OS Version Shortfall

`os_version_shortfall` has the following conceptual signature:

```rust
fn os_version_shortfall(
    configs: &[DownloadConfiguration],
    current: Option<&OsVersionNumber>,
) -> Option<String>
```

It returns:

- `Some(message)` when the applicable configuration requires a newer operating-system version than the device currently reports.
- `None` when the device meets the requirement or when the available inputs are insufficient to establish a shortfall.

The function uses the first configuration that both matches the current operating system and provides a minimum operating-system version. It then compares the optional current version with that minimum.

## Compatibility Decision Flow

The decision sequence is:

1. Iterate through the supplied `DownloadConfiguration` values in order.
2. Keep configurations for which `matches_current_os()` is true.
3. Select the first matching configuration with a present `min_os_version`.
4. If no such configuration exists, return `None`.
5. If `current` is `None`, return `None` because there is no detected version to compare.
6. Compare the current version with the minimum version.
7. Return a formatted shortfall message only when the current version is lower than the minimum.

```mermaid
flowchart TD
    Start["Receive Configurations and Current Version"] --> Find["Find First Matching Configuration with Minimum Version"]
    Find --> Found{{"Configuration Found?"}}
    Found -->|"No"| NoResult["Return None"]
    Found -->|"Yes"| Current{{"Current Version Present?"}}
    Current -->|"No"| NoResult
    Current -->|"Yes"| Compare["Compare Current with Minimum"]
    Compare --> Meets{{"Current Version Meets Minimum?"}}
    Meets -->|"Yes"| NoResult
    Meets -->|"No"| Shortfall["Return OS Shortfall Message"]
```

## Selection Semantics

Configuration order matters. The function does not evaluate every applicable configuration and does not choose the highest or lowest minimum version. It selects the first operating-system-matching configuration that has a minimum version.

This has several implications:

- A matching configuration without a minimum version is skipped while searching for a later matching configuration with one.
- A later configuration with a stricter minimum is not considered after an earlier eligible configuration has been selected.
- An empty configuration slice produces `None`.
- A list containing no configuration for the current operating system produces `None`.
- A matching configuration without a minimum, and no later eligible configuration, produces `None`.

## Version Comparison

The comparison is performed by the `OsVersionNumber` ordering implementation. Tool Os Gate does not parse version strings itself and does not define version precedence in the provided file. That means version parsing and comparison behavior belong to the model type and its implementation.

The gate reports a shortfall only for a strict lower-than comparison:

```text
current < minimum
```

Equal versions pass the gate. A current version greater than the minimum also passes.

## Shortfall Message

When a shortfall is detected, the function returns a message with this structure:

```text
needs <Operating System> <minimum> or later, this device runs <current>
```

The operating-system label is normalized for three known values:

| Configuration value, case-insensitive | Message label |
| --- | --- |
| `macos` | `macOS` |
| `windows` | `Windows` |
| `linux` | `Linux` |

For any other operating-system value, the original configuration string is used. The function lowercases only for matching these known display names; it does not otherwise canonicalize or validate the platform identifier.

## Example Outcomes

The following examples describe the observable behavior without depending on a particular serialized version format:

| Applicable configuration | Current version | Result |
| --- | --- | --- |
| No matching configuration | Any or absent | `None` |
| Matching configuration has no minimum | Any or absent | `None` |
| Minimum is `5`, current is absent | Absent | `None` |
| Minimum is `5`, current is `5` | `5` | `None` |
| Minimum is `5`, current is `6` | `6` | `None` |
| Minimum is `5`, current is `4` | `4` | A shortfall message |

## Interaction With Tool Operations

Tool Os Gate is best understood as a precondition check for operations that may install, update, or otherwise change a tool. A surrounding service can use the returned message to reject an operation or translate it into a `ToolChange::NotSupported` outcome.

The expected interaction is:

```mermaid
sequenceDiagram
    participant Operation as Tool Operation
    participant Gate as Tool Os Gate
    participant Config as Download Configuration
    participant Version as Current OS Version

    Operation->>Gate: Provide configs and current version
    Gate->>Config: Check applicable OS configuration
    Gate->>Version: Compare current version with minimum
    alt Version is sufficient
        Gate-->>Operation: No shortfall
        Operation->>Operation: Continue tool change
    else Version is too old
        Gate-->>Operation: Shortfall explanation
        Operation->>Operation: Reject or report unsupported change
    end
```

The exact caller and policy are outside the provided module. Tool Os Gate reports the compatibility fact; the caller decides whether to stop, defer, or expose the operation as unsupported.

## Error And Unknown-Input Behavior

The function is intentionally conservative about missing information:

- Missing current version is not treated as a failure or as an automatic incompatibility.
- Missing minimum version is not treated as a shortfall.
- An unsupported or unfamiliar operating-system label is preserved in the message rather than rejected by this module.
- No exception or error result is produced by the provided function. Its only signal is the presence or absence of a returned string.

Callers that require strict enforcement should perform separate validation when configuration completeness or current-version availability is mandatory.

## Testing Considerations

The source declares a test module in `tool_os_gate_tests.rs`. Based on the implementation, high-value tests should cover:

- No configurations.
- No operating-system match.
- A matching configuration without `min_os_version`.
- A later matching configuration with a minimum after an earlier matching configuration without one.
- Missing current version.
- Current version equal to the minimum.
- Current version above the minimum.
- Current version below the minimum.
- Display-name normalization for macOS, Windows, and Linux.
- Preservation of an unknown operating-system label.
- Ordering behavior when multiple matching configurations have minimum versions.

These cases verify both the compatibility rule and the first-eligible-configuration selection semantics.

## Operational Boundaries

Tool Os Gate does not own any of the following concerns:

- Detecting the device operating system.
- Persisting operating-system information.
- Downloading or extracting an asset.
- Installing, restarting, or uninstalling a tool.
- Acquiring operation locks.
- Publishing status messages.
- Selecting a fallback configuration after a shortfall.

Those concerns belong to the surrounding OpenFrame client modules and services. This module should remain a pure compatibility boundary so that its result can be tested independently and reused by tool-operation workflows.

## Source And Version Context

The implementation documented here comes from the OpenFrame OSS Library source used by the client. The repository ecosystem records the Rust `openframe_agent_lib` dependency at version `v0.0.5`. The source link identifies the exact library revision used for this documentation:

- [OpenFrame OSS Library Tool Os Gate source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_os_gate.rs)

Because the implementation is supplied by that library, changes to the upstream function or to `DownloadConfiguration` and `OsVersionNumber` can change the effective behavior of Tool Os Gate without a corresponding change in this repository's application wrapper.
