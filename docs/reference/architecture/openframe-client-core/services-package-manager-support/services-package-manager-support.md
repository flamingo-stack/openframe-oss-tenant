# Services Package Manager Support

## Introduction

The Services Package Manager Support module determines whether a package manager can be used on the current machine. It is a small, platform-aware capability gate within the OpenFrame client package-management services. Its public entry point, `is_supported`, accepts a `ManagerId` and returns a boolean verdict based on detected operating-system, architecture, Windows edition, product type, and build information.

The implementation is supplied by the `openframe_agent_lib` artifact consumed from OpenFrame OSS Library. The source file is [`support.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/support.rs).

The module currently evaluates three manager identities:

- **Brew**: enabled only for Apple Silicon macOS systems.
- **Winget**: enabled for qualifying Windows systems.
- **Choco**: always disabled because Chocolatey is not enabled.

## Module Role

Services Package Manager Support prevents higher-level package adoption, update, and reporting services from attempting operations that the local operating system cannot safely perform. It does not install package managers, execute package commands, or discover installed packages. Instead, it provides a deterministic support decision that other package-management services can consult before scheduling work.

The surrounding package-management area includes the following related responsibilities:

- Package-manager identity and presence modeling are handled by the package-manager core.
- Package adoption is coordinated by the package-manager adoption service.
- Package updates are coordinated by the package-manager update service and its order store.
- Package-manager state is represented by the package-manager state service.
- Capability reports are published by the package-manager report publisher and report run manager.
- Services Package Manager Support supplies the platform eligibility decision used by those workflows.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Package Management Workflow"] --> Gate["is_supported(ManagerId)"]
    Gate --> Cache["Cached OsSpec"]
    Cache --> Detect["Platform Detection"]
    Gate --> Brew["Brew Rules"]
    Gate --> Winget["Winget Rules"]
    Gate --> Choco["Choco Rule"]
    Brew --> Verdict["Supported or Unsupported"]
    Winget --> Verdict
    Choco --> Verdict
    Verdict --> Caller
    Cache --> Log["One-Time Capability Log"]
```

The decision path has four stages:

1. A caller supplies a `ManagerId`.
2. `current` obtains a process-wide `OsSpec`, detecting it once through `OnceLock`.
3. The manager-specific rule evaluates that specification.
4. `is_supported` converts the internal `Support` result into a boolean.

The detailed rejection reason is retained internally as a static string and is included in the one-time diagnostic log, but the public API exposes only `true` or `false`.

## Core API

### `is_supported`

```text
is_supported(id: ManagerId) -> bool
```

`is_supported` is the module's public API. It evaluates the supplied manager against the current host and returns:

- `true` when the manager is supported by the detected host configuration.
- `false` when the manager is unsupported, disabled, or cannot be considered eligible under the platform rules.

The function delegates to `support_of`, which preserves a reason for each unsupported result. The reason is useful for diagnostics through the module's one-time log entry, while callers receive a stable, simple capability check.

## Decision Model

### Host Specification

The internal `OsSpec` captures the inputs needed by the support rules:

| Field | Meaning |
| --- | --- |
| `os` | macOS, Windows, or another operating system. |
| `arch` | Apple Silicon ARM64, x86_64, or unknown architecture. |
| `product_type` | Windows workstation, Windows server, or unknown product type. |
| `edition_id` | Optional Windows edition identifier read from the registry. |
| `build` | Optional Windows build number read from the registry. |

The host specification is immutable after first detection. This means all manager decisions made during one process lifetime use the same environment snapshot, avoiding inconsistent results if registry values or process environment details change while the client is running.

### Manager Decision Matrix

| Manager | Operating-system requirement | Additional requirements | Result |
| --- | --- | --- | --- |
| Brew | macOS | ARM64 or unknown architecture | Supported on Apple Silicon and when architecture detection is inconclusive; x86_64 is rejected. |
| Winget | Windows | Build 17763 or later when a build is available; Microsoft Store-backed edition; server-specific build requirements | Supported only when all applicable checks pass. |
| Choco | Any | No enabled implementation | Always unsupported. |

An unknown operating system is not treated as a permissive match. It fails the macOS and Windows checks, so Brew and Winget are rejected. The only intentionally permissive unknown is the macOS architecture result, where an unknown architecture is accepted by the Brew rule.

## Brew Support

The Brew rule first requires macOS. It then applies the architecture policy:

- `Arm64` is supported.
- `X86_64` is unsupported because this module enables Homebrew only for Apple Silicon.
- `Unknown` is supported so that a failed architecture probe does not block the macOS path by default.

On macOS, the architecture probe calls `sysctlbyname` for `hw.optional.arm64`. A successful result of `1` produces `Arm64`; another successful value produces `X86_64`. If the system reports `ENOENT`, the implementation falls back to x86_64. Other operating-system errors produce `Unknown`.

## Winget Support

The Winget rule applies Windows-specific compatibility checks in this order:

1. The operating system must be Windows.
2. If a build number is available, it must be at least `17763`, corresponding to Windows 10 version 1809 or later.
3. The edition must not be one of the storeless editions:
   - `EnterpriseS`
   - `EnterpriseSN`
   - `IoTEnterprise`
   - `IoTEnterpriseS`
4. For Windows Server, the build must be at least `26100` unless the edition is `ServerRdsh`.

Missing build information does not fail the numeric build checks. This is deliberate: the implementation rejects known-incompatible builds while allowing an otherwise valid host when the build cannot be read. Edition comparisons are case-insensitive.

The server rule distinguishes server products from workstations. A server with a sufficiently new build is eligible, and `ServerRdsh` receives an explicit exception from the higher server-build threshold. An unknown product type is not treated as a server, so only the general Winget build and edition checks apply.

## Choco Support

Chocolatey is represented by `ManagerId::Choco`, but the support rule always returns an unsupported result with the reason `Chocolatey is not enabled`. This keeps Chocolatey visible to the common manager model without allowing package operations to proceed until an implementation is intentionally enabled.

## Platform Detection

```mermaid
flowchart TD
    Start["First support query"] --> Once["Initialize cached OsSpec"]
    Once --> Platform{"Target platform?"}
    Platform -->|"macOS"| Mac["Detect ARM64 capability with sysctl"]
    Platform -->|"Windows"| Win["Read architecture, product type, edition, and build from registry"]
    Platform -->|"Other"| Other["Use Other OS and unknown values"]
    Mac --> Snapshot["Store immutable OsSpec"]
    Win --> Snapshot
    Other --> Snapshot
    Snapshot --> Rules["Evaluate manager-specific rules"]
    Rules --> Result["Return boolean verdict"]
```

### macOS Detection

macOS detection sets the operating system to macOS, records the architecture result from the ARM capability probe, and leaves product type, edition, and build unset because they are not needed by the Brew rule.

### Windows Detection

Windows detection reads the following registry locations:

- `SYSTEM\\CurrentControlSet\\Control\\Session Manager\\Environment` for `PROCESSOR_ARCHITECTURE`.
- `SYSTEM\\CurrentControlSet\\Control\\ProductOptions` for `ProductType`.
- `SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion` for `EditionID` and `CurrentBuildNumber`.

The implementation maps `ARM64` and `AMD64` to known architecture values. It maps `WinNT` to workstation and `ServerNT` or `LanmanNT` to server. Unknown values and registry-read failures become unknown values rather than causing the process to fail.

### Other Operating Systems

On targets other than macOS and Windows, detection returns `Other` with unknown architecture, product type, edition, and build. Consequently, the currently implemented managers are unsupported on those targets.

## Caching and Logging

Host detection uses a static `OnceLock<OsSpec>`. The first call to `current` performs detection; subsequent calls reuse the same specification without repeating system calls or registry reads.

A separate `Once` ensures that `log_spec` runs only once. The log record contains:

- Operating system.
- Architecture.
- Product type.
- Edition identifier.
- Build number.
- The support verdict for every value in `ManagerId::ALL`.

The record is emitted at the `info` level with the message `Resolved package manager support`. This provides an operational explanation of the host capability snapshot without requiring every caller to log its own decision.

```mermaid
sequenceDiagram
    participant Caller as Package Service
    participant Support as Services Package Manager Support
    participant Cache as OnceLock
    participant Host as Operating System
    participant Log as Tracing
    Caller->>Support: is_supported(manager)
    Support->>Cache: current()
    Cache->>Host: Detect host specification on first call
    Host-->>Cache: OsSpec
    Support->>Log: Log all manager verdicts once
    Support-->>Caller: true or false
```

## Failure and Unknown-Value Policy

The module favors conservative platform matching while avoiding fatal errors during detection:

- An unsupported operating system rejects manager support.
- A known incompatible architecture rejects Brew support.
- Unknown macOS architecture permits Brew support.
- Missing Windows build information does not fail build thresholds.
- Unknown Windows edition does not match a storeless edition.
- Registry and system-call failures are represented as unknown fields where possible.
- Chocolatey remains disabled regardless of host details.

This policy makes the support function total and inexpensive: it always returns a boolean and does not expose registry or system-call errors to callers.

## Interaction With Package Management Workflows

Services Package Manager Support is a prerequisite-style capability check rather than an execution component. A typical package-management workflow is:

```mermaid
flowchart TD
    Request["Package operation requested"] --> Identify["Resolve ManagerId"]
    Identify --> Support["Check Services Package Manager Support"]
    Support -->|"Supported"| Operation["Adopt or update packages"]
    Support -->|"Unsupported"| Reject["Skip or report unsupported manager"]
    Operation --> State["Persist package operation state"]
    State --> Report["Publish package-manager report"]
```

The adoption, update, order, state, and reporting services own their respective workflows. This module only answers whether a selected manager is eligible on the current host. It should therefore remain free of package installation side effects, network calls, persistent state changes, and scheduling behavior.

## Thread Safety and Runtime Characteristics

- Detection is initialized exactly once with `OnceLock`.
- Logging is emitted exactly once with `Once`.
- `OsSpec` is immutable after initialization and can be shared by concurrent callers.
- Support evaluation is a pure calculation over the manager identity and cached specification.
- The normal post-initialization path performs no registry reads, system calls, or allocations for detection.
- The support decision is synchronous and suitable for use at workflow boundaries.

## Testing Considerations

The source conditionally includes a dedicated `support_tests.rs` test module. Tests for this module should exercise the rule function with constructed specifications rather than depending exclusively on the machine running the test suite. Important cases include:

- Brew on ARM64 macOS, x86_64 macOS, Windows, and another operating system.
- Winget on Windows below and above build `17763`.
- Storeless editions with different casing.
- Windows Server below and above build `26100`.
- The `ServerRdsh` server exception.
- Missing edition and build values.
- Unknown architecture and product type.
- Choco on every supported operating-system shape.
- Case-insensitive edition matching.

The process-wide cache in `current` should be tested separately from the pure manager rules so that test isolation does not depend on initialization order.

## Extension Guidance

When adding a package manager:

1. Add the manager identity to `ManagerId` and its complete manager list.
2. Add a dedicated rule function that accepts `OsSpec` and returns `Support` with a useful reason.
3. Keep detection fields platform-neutral and optional where a platform does not provide them.
4. Add the manager to the decision and logging tests.
5. Confirm that the result is consumed by the relevant adoption, update, or reporting workflow.
6. Preserve the one-time detection and logging behavior unless the platform requirements require a different lifecycle.

When changing a compatibility threshold or edition list, update both the rule tests and the operational explanation so that the public behavior and diagnostics remain aligned.

## Summary

Services Package Manager Support is the package-management capability gate for the OpenFrame client. It snapshots the host platform once, applies explicit Brew, Winget, and Choco policies, logs the complete verdict set once, and returns a simple boolean through `is_supported`. Its deliberately narrow responsibility keeps platform compatibility decisions separate from package discovery, installation, update ordering, state persistence, and report publication.
