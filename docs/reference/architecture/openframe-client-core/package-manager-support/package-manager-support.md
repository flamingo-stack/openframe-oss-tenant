# Package Manager Support

Package Manager Support is the platform-capability gate for package-management operations in the OpenFrame client. It answers whether a requested package manager can be used on the current machine, based on the detected operating system, CPU architecture, Windows product type, Windows edition, and Windows build number.

The module is implemented in the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client. Its source is [`support.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/support.rs).

## Purpose and Scope

The module exposes one public operation:

- `is_supported(id: ManagerId) -> bool` — returns `true` when the requested package manager is supported by the current host and `false` otherwise.

The decision logic currently covers three manager identifiers:

| Manager | Support policy |
| --- | --- |
| Brew | Supported only on Apple Silicon macOS. |
| Winget | Supported on eligible Windows workstation and server installations. |
| Choco | Always rejected because Chocolatey is not enabled. |

The module deliberately returns a boolean at its public boundary. Internally, it retains a reason for every unsupported result so that all manager verdicts can be emitted to the diagnostic log during the first capability resolution.

## Role in the Client

Package Manager Support sits below package-manager orchestration. The surrounding package-manager services decide what package operation to perform, while this module answers whether the selected backend is usable before that operation proceeds.

The most direct consumers in the supplied module tree are the package-manager core, package-adoption, package-update, reporting, state, and update-gate areas. Those areas are responsible for package identity, commands, lifecycle state, and reporting; Package Manager Support provides the host-compatibility predicate used to keep unsupported managers out of those flows.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> PackageFlow["Package Manager Flows"]
    PackageFlow --> Support["Package Manager Support"]
    Support --> Detect["Host Capability Detection"]
    Support --> Verdict["Manager Support Verdict"]
    Verdict --> PackageFlow
    PackageFlow --> Operation["Adopt or Update Operation"]
```

## Architecture Overview

The implementation has four logical layers:

1. **Public capability query** — `is_supported` accepts a `ManagerId` and converts the internal support verdict into a boolean.
2. **Manager dispatch** — `support_of` routes the request to the manager-specific policy for Homebrew, winget, or Chocolatey.
3. **Host specification** — `current` lazily detects and caches an `OsSpec` containing operating system, architecture, product type, edition, and build information.
4. **Observability** — the first capability resolution logs the host specification and the complete verdict map for every manager.

```mermaid
flowchart TD
    Query["is_supported(manager)"] --> Current["current()"]
    Current --> Cache["OnceLock<OsSpec>"]
    Cache --> Detect["Platform-specific detect()"]
    Query --> Dispatch["support_of(manager, spec)"]
    Dispatch --> Brew["brew(spec)"]
    Dispatch --> Winget["winget(spec)"]
    Dispatch --> Choco["Chocolatey disabled"]
    Brew --> Bool["Supported or unsupported"]
    Winget --> Bool
    Choco --> Bool
    Current --> Log["One-time diagnostic logging"]
```

## Host Specification

The private `OsSpec` structure is the normalized input to every support policy. It contains:

- `os` — `Mac`, `Windows`, or `Other`.
- `arch` — `Arm64`, `X86_64`, or `Unknown`.
- `product_type` — `Workstation`, `Server`, or `Unknown`.
- `edition_id` — an optional Windows edition identifier.
- `build` — an optional Windows build number.

The fields are intentionally optional where a platform does not provide a meaningful value. For example, macOS has no Windows edition or build, while non-Windows platforms use unknown product metadata.

### macOS Detection

On macOS, `detect` records the operating system and calls `macos_arch`. Architecture detection uses the `hw.optional.arm64` system query:

- A successful value of `1` produces `Arm64`.
- A successful non-`1` value produces `X86_64`.
- An `ENOENT` error is treated as `X86_64`.
- Other query failures produce `Unknown`.

The resulting product type, edition, and build fields are unset.

### Windows Detection

On Windows, `detect` reads the local machine registry:

| Registry area | Value | Normalized field |
| --- | --- | --- |
| `SYSTEM\\CurrentControlSet\\Control\\Session Manager\\Environment` | `PROCESSOR_ARCHITECTURE` | CPU architecture |
| `SYSTEM\\CurrentControlSet\\Control\\ProductOptions` | `ProductType` | Workstation or server classification |
| `SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion` | `EditionID` | Windows edition |
| `SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion` | `CurrentBuildNumber` | Numeric Windows build |

Architecture values `ARM64` and `AMD64` map to `Arm64` and `X86_64`. Product values `WinNT`, `ServerNT`, and `LanmanNT` map to workstation and server classifications. Missing or unrecognized values become `Unknown` rather than causing capability detection to fail.

### Other Operating Systems

On targets other than macOS and Windows, `detect` returns `Other` with unknown architecture and product metadata. This makes the result deterministic: Homebrew and winget are rejected by their operating-system checks.

## Support Policies

### Homebrew

The `brew` policy first requires macOS. It then applies the architecture rule:

- Intel `X86_64` macOS is unsupported.
- Apple Silicon `Arm64` macOS is supported.
- Unknown architecture is treated as supported once the operating system is known to be macOS.

This policy reflects the current client capability contract, which enables Homebrew only for Apple Silicon rather than for every macOS host.

### Winget

The `winget` policy applies the following checks in order:

1. The operating system must be Windows.
2. If a build number is known, it must be at least `17763`, corresponding to Windows 10 version 1809 or later.
3. The edition must not be one of the storeless editions:
   - `EnterpriseS`
   - `EnterpriseSN`
   - `IoTEnterprise`
   - `IoTEnterpriseS`
4. For Windows Server, editions other than `ServerRdsh` require build `26100` or later, corresponding to Windows Server 2025 or later.
5. If all checks pass, winget is supported.

Unknown build values do not fail the numeric checks. Unknown edition values do not match the excluded lists. This permits capability resolution when registry metadata is incomplete while still rejecting explicitly incompatible configurations.

Edition comparisons are case-insensitive. The server exception for `ServerRdsh` is also evaluated case-insensitively through the shared `edition_in` helper.

### Chocolatey

Chocolatey is explicitly disabled. The policy returns an unsupported verdict with the reason `Chocolatey is not enabled` for every host specification.

## Decision Flow

The following flow summarizes the public query and manager-specific decisions.

```mermaid
flowchart TD
    Start["Requested manager"] --> Host["Resolve cached host specification"]
    Host --> Kind{{"Manager kind?"}}
    Kind -->|"Brew"| Mac{{"macOS?"}}
    Mac -->|"No"| RejectBrew["Reject: Homebrew is macOS only"]
    Mac -->|"Yes"| Arm{{"Apple Silicon or unknown architecture?"}}
    Arm -->|"Yes"| AcceptBrew["Accept Homebrew"]
    Arm -->|"No"| RejectIntel["Reject: Intel macOS"]
    Kind -->|"Winget"| Win{{"Windows?"}}
    Win -->|"No"| RejectWin["Reject: winget is Windows only"]
    Win -->|"Yes"| Build{{"Build is eligible?"}}
    Build -->|"No"| RejectBuild["Reject: Windows build is too old"]
    Build -->|"Yes"| Store{{"Storeless edition?"}}
    Store -->|"Yes"| RejectStore["Reject: Microsoft Store is absent"]
    Store -->|"No"| Server{{"Ineligible server build?"}}
    Server -->|"Yes"| RejectServer["Reject: server build is too old"]
    Server -->|"No"| AcceptWin["Accept winget"]
    Kind -->|"Choco"| RejectChoco["Reject: Chocolatey is disabled"]
```

## Caching and Logging

Host detection is performed once per process through `OnceLock<OsSpec>`:

- The first call to `current` invokes the platform-specific `detect` function.
- Later calls reuse the same immutable `OsSpec`.
- Registry and system queries are therefore not repeated for each package-manager check.

A separate `Once` guards diagnostic logging. On the first resolution, `log_spec` evaluates every manager in `ManagerId::ALL`, stores the resulting `Support` values in a `BTreeMap`, and emits one structured `info` event containing:

- operating system;
- architecture;
- product type;
- Windows edition, when available;
- Windows build, when available; and
- the support verdict for each manager.

This produces a single consistent diagnostic snapshot and avoids repeatedly logging the same host capability information.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Query as is_supported
    participant Cache as OnceLock
    participant Detector as Platform Detector
    participant Logger as Structured Logger

    Caller->>Query: Request manager support
    Query->>Cache: Get host specification
    alt First request
        Cache->>Detector: Detect host capabilities
        Detector-->>Cache: Store OsSpec
        Cache->>Logger: Log host and all manager verdicts once
    else Subsequent request
        Cache-->>Query: Return cached OsSpec
    end
    Query-->>Caller: Return boolean verdict
```

## Failure Semantics and Conservative Defaults

The module does not expose internal failure reasons through `is_supported`; callers receive only a boolean. Internally, unsupported outcomes retain static explanations for logging and diagnosis.

Detection is designed to degrade to explicit unknown values rather than panic:

- Unrecognized macOS architecture becomes `Unknown`.
- Missing Windows registry keys produce unknown or absent metadata.
- Unrecognized Windows architecture or product type becomes `Unknown`.
- A non-numeric Windows build is ignored.
- Unsupported operating systems are represented as `Other`.

The policy-specific treatment of unknown data is important. Unknown architecture is accepted by the macOS Homebrew branch, while unknown operating system is rejected. Unknown Windows build and edition values do not independently reject winget, but explicit old builds and known incompatible editions do.

## Integration With Package Operations

Package Manager Support is a capability check, not an installer and not a package resolver. It does not:

- install or upgrade a package manager;
- execute package-manager commands;
- discover package versions;
- persist package state;
- publish package status; or
- select a package manager on behalf of the caller.

Those responsibilities belong to the surrounding package-manager and client service layers. A typical integration sequence is:

```mermaid
flowchart LR
    Request["Package operation request"] --> Identify["Resolve ManagerId"]
    Identify --> Supported["is_supported(manager)"]
    Supported -->|"false"| Report["Reject or report unsupported capability"]
    Supported -->|"true"| Prepare["Prepare package operation"]
    Prepare --> Execute["Run manager-specific operation"]
    Execute --> Status["Publish operation status"]
```

The check should occur before a manager-specific operation is started. Because host data is cached, repeated checks during adoption, update, reporting, or gate evaluation all use the same process-level capability snapshot.

## Operational Considerations

### Host Changes During Process Lifetime

The cached `OsSpec` does not refresh during the process lifetime. Changes made after the first capability query, such as a Windows upgrade or a change in registry metadata, are not reflected until the client process restarts.

### Architecture and Compatibility

The Homebrew rule is intentionally narrower than the operating-system check: macOS alone is insufficient because Intel macOS is rejected. For winget, architecture is recorded for diagnostics but is not itself a rejection criterion.

### Windows Server Handling

Windows Server receives an additional build requirement. The `ServerRdsh` edition is exempt from the server build threshold, while other known server product types must meet the newer build requirement when a build number is available.

### Diagnostics

When investigating an unexpected result, inspect the one-time `Resolved package manager support` log event. It includes both the normalized host facts and all manager verdicts, which helps distinguish an operating-system mismatch from an edition, build, or feature-policy rejection.

## Source Reference

The implementation documented here is maintained by the OpenFrame OSS Library and assembled into the OpenFrame client used by this repository:

- [Package Manager Support source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/support.rs)
