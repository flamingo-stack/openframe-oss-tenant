# Package Manager Support

Package Manager Support is the platform-capability gate for the OpenFrame client’s package-manager services. It answers whether a requested package manager can be used on the current machine, using operating system, CPU architecture, Windows product type, Windows edition, and Windows build information.

The module is implemented in the OpenFrame OSS Library and runs in this repository through the OpenFrame client artifact. Its source is [`support.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/support.rs).

## Purpose and Scope

The module exposes one public decision function:

- `is_supported(id: ManagerId) -> bool` — returns `true` when the requested package manager is supported by the current platform specification.

The implementation deliberately separates capability resolution from package installation. It does not install, configure, or invoke a package manager. Instead, it provides an early compatibility decision for the package-manager workflow.

The current policy covers three manager identifiers:

| Manager | Supported conditions |
| --- | --- |
| Brew | macOS only, with Apple Silicon treated as supported. An Intel macOS host is rejected. |
| Winget | Windows only, subject to Windows build, edition, and server-product checks. |
| Choco | Always rejected because Chocolatey is not enabled by this implementation. |

## Position in the Client

Package Manager Support is a child of the OpenFrame client’s package-manager services. It relies on `ManagerId` from the package-manager core model and is intended to be consumed by adjacent package-manager operations such as package adoption, package updates, state inspection, and reporting.

Those operations are represented in the supplied module tree by the package-manager core, adoption, update, state, reporting, and update-gate modules. The support module remains intentionally small: it converts local platform facts into a stable boolean capability result, while orchestration and status reporting remain outside its boundary.

```mermaid
flowchart LR
    Caller["Package manager caller"] --> Support["Package Manager Support"]
    Support --> ManagerId["ManagerId"]
    Support --> Detect["Cached platform detection"]
    Detect --> Policy["Manager policy"]
    Policy --> Verdict["Supported or unsupported"]
    Verdict --> Caller
    Support -.-> Adopt["Package adoption"]
    Support -.-> Update["Package updates"]
    Support -.-> Report["Package manager reporting"]
```

## Architecture

### Decision Components

The implementation has four logical layers:

1. **Public façade** — `is_supported` accepts a `ManagerId` and compares the manager-specific decision with `Support::Supported`.
2. **Manager dispatch** — `support_of` routes `Brew`, `Winget`, and `Choco` to their policies.
3. **Platform specification** — `OsSpec` contains normalized operating system, architecture, product type, edition, and build values.
4. **Platform policy** — `brew` and `winget` evaluate the normalized specification and return either `Supported` or `Unsupported` with a diagnostic reason.

```mermaid
flowchart TD
    IsSupported["is_supported(id)"] --> Current["current()"]
    Current --> OsSpec["OsSpec"]
    IsSupported --> Dispatch["support_of(id, spec)"]
    Dispatch --> Brew["brew(spec)"]
    Dispatch --> Winget["winget(spec)"]
    Dispatch --> Choco["Chocolatey policy"]
    Brew --> Support["Support verdict"]
    Winget --> Support
    Choco --> Support
    Support --> Boolean["Boolean result"]
```

### Cached Resolution

`current()` uses `OnceLock<OsSpec>` to detect the platform only once per process. A separate `Once` ensures that the resolved platform and all manager verdicts are logged only once. Repeated calls to `is_supported` therefore reuse the same immutable platform specification rather than repeatedly querying the operating system.

This caching makes the result process-stable. Changes to the host’s registry values, operating system state, or runtime environment after the first resolution are not re-read by this module.

## Platform Detection

### macOS

On macOS, detection sets the operating system to `Mac`, leaves product type and Windows-specific fields unset, and determines architecture through the `hw.optional.arm64` system control value:

- A value of `1` produces `Arm64`.
- A successful non-ARM result produces `X86_64`.
- `ENOENT` is treated as `X86_64`.
- Other query failures produce `Unknown`.

The Homebrew policy accepts `Arm64` and `Unknown`, but rejects `X86_64`. Consequently, an architecture-detection failure is permissive for Homebrew, while a confirmed Intel result is not.

### Windows

On Windows, detection reads the following values from the local machine registry:

| Registry location | Value | Normalized field |
| --- | --- | --- |
| `SYSTEM\\CurrentControlSet\\Control\\Session Manager\\Environment` | `PROCESSOR_ARCHITECTURE` | `Arch` |
| `SYSTEM\\CurrentControlSet\\Control\\ProductOptions` | `ProductType` | `ProductType` |
| `SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion` | `EditionID` | `edition_id` |
| `SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion` | `CurrentBuildNumber` | `build` |

The architecture mapping recognizes `ARM64` and `AMD64`; other values or read failures become `Unknown`. Product type maps `WinNT` to `Workstation`, `ServerNT` and `LanmanNT` to `Server`, and other values or failures to `Unknown`. The edition is retained as a string when available, and the build number is parsed as an unsigned integer when possible.

### Other Operating Systems

On targets other than macOS and Windows, detection returns `Other` with unknown architecture and product type and no edition or build. This causes both platform-specific managers to be rejected: Homebrew is macOS-only and winget is Windows-only.

```mermaid
flowchart TD
    Start["First support query"] --> Target{"Target operating system?"}
    Target -->|"macOS"| Mac["Read ARM capability"]
    Target -->|"Windows"| Registry["Read Windows registry"]
    Target -->|"Other"| Other["Create Other and Unknown fields"]
    Mac --> Spec["Build OsSpec"]
    Registry --> Spec
    Other --> Spec
    Spec --> Evaluate["Evaluate manager policy"]
```

## Manager Policies

### Homebrew

The Homebrew policy applies these rules in order:

1. Reject every non-macOS operating system.
2. Reject confirmed `X86_64` architecture.
3. Accept `Arm64` and `Unknown` architecture.

The implementation’s policy is therefore narrower than a generic statement that Homebrew runs on macOS: it specifically enables Apple Silicon and does not enable confirmed Intel macOS hosts.

### Winget

The winget policy applies these rules in order:

1. Reject every non-Windows operating system.
2. Reject a known Windows build below `17763`, corresponding to the minimum Windows 10 1809 build required by the implementation.
3. Reject storeless editions: `EnterpriseS`, `EnterpriseSN`, `IoTEnterprise`, and `IoTEnterpriseS`. Edition matching is case-insensitive.
4. For server products, reject a known build below `26100` unless the edition is `ServerRdsh`. This represents the Windows Server 2025-or-later requirement used by the implementation, with the multi-session exception.
5. Accept the remaining Windows specifications.

Unknown build values do not trigger a build-based rejection. Likewise, an unknown product type does not enter the server-specific restriction.

### Chocolatey

Chocolatey is represented by `ManagerId::Choco`, but `support_of` always returns `Unsupported("Chocolatey is not enabled")`. This is an explicit feature policy rather than an environmental detection result.

## Decision Flow

```mermaid
flowchart TD
    Query["ManagerId query"] --> DetectOnce["Resolve cached OsSpec"]
    DetectOnce --> Kind{"Manager kind?"}
    Kind -->|"Brew"| MacOnly{"macOS?"}
    MacOnly -->|"No"| RejectBrew["Reject Homebrew"]
    MacOnly -->|"Yes"| ArmCheck{"Architecture is X86_64?"}
    ArmCheck -->|"Yes"| RejectIntel["Reject Homebrew"]
    ArmCheck -->|"No"| AcceptBrew["Accept Homebrew"]
    Kind -->|"Winget"| WinOnly{"Windows?"}
    WinOnly -->|"No"| RejectWin["Reject winget"]
    WinOnly -->|"Yes"| BuildCheck{"Known build below 17763?"}
    BuildCheck -->|"Yes"| RejectBuild["Reject winget"]
    BuildCheck -->|"No"| EditionCheck{"Storeless edition?"}
    EditionCheck -->|"Yes"| RejectStore["Reject winget"]
    EditionCheck -->|"No"| ServerCheck{"Restricted server build?"}
    ServerCheck -->|"Yes"| RejectServer["Reject winget"]
    ServerCheck -->|"No"| AcceptWin["Accept winget"]
    Kind -->|"Choco"| RejectChoco["Reject Chocolatey"]
```

## Diagnostics and Observability

Internally, policies return `Support`, whose unsupported variant carries a static reason. The public API reduces that result to a boolean, so callers that use `is_supported` receive no reason directly.

On the first platform resolution, `log_spec` evaluates every identifier in `ManagerId::ALL` and emits one structured informational log entry containing:

- detected operating system,
- detected architecture,
- detected product type,
- Windows edition when available,
- Windows build when available, and
- the verdict for each manager.

This gives operators a single startup-time record of the capability decision without producing a log entry for every subsequent support check.

## Error and Unknown-Value Behavior

The module favors explicit rejection for incompatible operating systems and known incompatible values, while preserving compatibility when a fact cannot be determined:

- Unknown macOS architecture is accepted by the Homebrew policy.
- Unknown Windows build does not fail a build threshold check.
- Unknown Windows edition does not match a blocked edition or the `ServerRdsh` exception.
- Unknown Windows product type does not receive server-specific restrictions.
- Unsupported operating systems are rejected before manager-specific checks.

These choices mean that an unknown value is not uniformly safe or unsafe. The result depends on which policy consumes the value.

## Runtime and Testing Considerations

The implementation is compiled conditionally for macOS, Windows, and all other targets. Platform-specific detection code is therefore selected at compile time rather than by branching over every operating system at runtime.

The source declares a sibling test module at `support_tests.rs` under the same package-manager service directory. Policy tests should focus on the pure decision boundary represented by `support_of`, `brew`, `winget`, and edition matching, while platform-integration coverage should validate registry and system-control-value detection separately.

When changing a threshold, blocked edition, architecture rule, or manager enablement policy, update both the policy tests and the structured diagnostic expectations. The most important regression cases are:

- Intel versus Apple Silicon macOS,
- non-macOS Homebrew requests,
- Windows build `17763` boundary behavior,
- Windows Server build `26100` boundary behavior,
- storeless Windows editions with case variations,
- the `ServerRdsh` exception, and
- Chocolatey remaining explicitly disabled.

## Relationship to Package Manager Workflows

Package Manager Support is a prerequisite-oriented capability check, not a workflow coordinator. A typical higher-level flow is:

1. A package adoption or update request identifies a `ManagerId`.
2. The package-manager workflow checks support using `is_supported`.
3. Unsupported managers are prevented from entering manager-specific work.
4. Supported managers continue into package discovery, adoption, update ordering, execution, and status publication.
5. Reporting components publish the resulting package-manager state through the client’s existing delivery and messaging infrastructure.

The supplied component tree identifies these adjacent responsibilities as Package Manager Adopt, Package Manager Package Update, Package Manager Package Update Orders, Package Manager Package Update Status, Package Manager State, Package Manager Report Publisher, and Package Manager Report Run Manager. Their orchestration is outside this module’s implementation boundary.

## Source and Ownership

Package Manager Support is supplied by the OpenFrame OSS Library and consumed by the OpenFrame client in this repository. The implementation source is available at:

- [Package Manager Support source in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/package_manager/support.rs)

The library source is pinned by this repository’s ecosystem metadata to the `openframe_agent_lib` Cargo dependency version `v0.0.5`. The public capability contract documented here is the `is_supported` function and the `ManagerId` values it dispatches.
