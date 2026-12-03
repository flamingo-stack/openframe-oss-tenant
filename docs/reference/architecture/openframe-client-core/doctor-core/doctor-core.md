# Doctor Core

Doctor Core is the diagnostic orchestration layer for the OpenFrame client. It coordinates pre-install validation, pre-authentication validation, and post-install health checks, then presents the results as a structured `DoctorReport`. The module is implemented in the `openframe_agent_lib` client library and runs as part of the OpenFrame client consumed by this tenant repository.

Its responsibilities are deliberately narrow:

- Validate command-line installation parameters and required privileges.
- Verify local storage, service configuration, and available disk capacity.
- Validate connectivity from DNS resolution through TCP, TLS, and WebSocket upgrade.
- Detect the WebView2 runtime needed by the chat window.
- Represent results consistently as pass, failure, warning, or informational messages.
- Advertise safe automatic remediation through the Doctor Healing subsystem.

The source for this module is [Doctor Core in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/mod.rs). The tenant consumes the library artifact `openframe_agent_lib` at version `v0.0.5`.

## Module Role

Doctor Core is a policy and orchestration boundary rather than a low-level system probe. The `doctor::checks` module performs individual checks, while Doctor Core determines which checks belong to each lifecycle phase, their order, and when execution should stop. The `doctor::healing` module consumes remediation metadata attached to failed or warned checks.

```mermaid
flowchart LR
    Entry["Install, Auth, or Health Check Entry Point"] --> Core["Doctor Core"]
    Core --> Checks["Diagnostic Checks"]
    Checks --> Report["Doctor Report"]
    Report --> Output["Human-Readable Output"]
    Report --> Healing["Doctor Healing"]
    Healing --> Runtime["WebView2 Installer"]
    Core --> Local["Directories, Permissions, Config, Machine ID"]
    Core --> Network["DNS, TCP, TLS, WebSocket"]
```

## Architecture Overview

The module exposes five principal data types and three groups of orchestration functions.

### Result Model

- `CheckCategory` classifies a result as `Command`, `Admin`, `Runtime`, `Disk`, or `Network`.
- `CheckStatus` classifies the outcome as `Pass`, `Fail`, `Warn`, or `Info`.
- `Remediation` identifies an automatic fix. The current remediation is `InstallWebview2`.
- `CheckResult` combines category, status, display name, optional operator hint, and optional remediation.
- `DoctorReport` owns the ordered result list and a phase title used when printing.

The constructors on `CheckResult` enforce the expected shape of each status:

- `pass` creates a successful result without a hint.
- `fail` creates a blocking or actionable failure with a hint.
- `warn` creates a non-blocking concern with a hint.
- `info` creates contextual information without a hint.
- `with_remediation` adds a healing action without changing the result status.

```mermaid
classDiagram
    class CheckCategory {
        Command
        Admin
        Runtime
        Disk
        Network
    }
    class CheckStatus {
        Pass
        Fail
        Warn
        Info
    }
    class Remediation {
        InstallWebview2
    }
    class CheckResult {
        category
        status
        name
        hint
        remediation
        pass()
        fail()
        warn()
        info()
        with_remediation()
    }
    class DoctorReport {
        results
        title
        has_failures()
        failure_count()
        warn_count()
        print()
    }
    CheckResult --> CheckCategory
    CheckResult --> CheckStatus
    CheckResult --> Remediation
    DoctorReport "1" o-- "many" CheckResult
```

## Diagnostic Phases

### Pre-Install Diagnostics

`run_preinstall` accepts `InstallConfigParams` and validates everything needed before a configured installation can proceed:

1. Required arguments: `--serverUrl`, `--initialKey`, and `--orgId`.
2. Administrative privileges.
3. WebView2 availability when the platform check applies.
4. Installation binary directory writability.
5. At least 200 MB of free space on the application-support volume.
6. Writability of the application-support, secured, and logs directories.
7. Writability of the service configuration directory.
8. DNS resolution, TCP reachability, TLS handshake, and WebSocket upgrade for the configured server.
9. Proxy environment detection as informational context.

Required-argument and administrator checks short-circuit the phase. If either fails, later checks are not run because the installation cannot make useful progress. Network checks also stop after DNS resolution fails.

### Parameterless Pre-Install Diagnostics

`run_preinstall_parameterless` is used when a package-manager installation has not received tenant parameters yet. It checks only the local operations that the current installation step is about to perform:

- Administrator access.
- Installation directory writability.
- At least 200 MB of free disk space.
- Application-support, secured, and logs directory writability.
- Service configuration directory writability.

It intentionally does not check tenant arguments, network access, or WebView2. Those checks move to the authentication phase, after tenant parameters and tool provisioning context exist.

### Authentication Diagnostics

`run_auth` validates the parameters and network path used to connect the device:

1. Required arguments.
2. Administrator access.
3. WebView2 runtime availability.
4. At least 200 MB of free application-support disk space.
5. DNS, TCP, TLS, WebSocket, and proxy checks.

This phase does not require that installation-time directories remain writable. It is designed for a client that may have been installed earlier, for example from a package manager or a pre-provisioned image.

### Health Check

`run_healthcheck` reads the persisted configuration from the secured directory and then checks administrative access, WebView2, and network connectivity.

Configuration handling is explicit:

- A readable and valid `initial_config.json` produces a pass result.
- A missing file produces an informational result indicating that authentication is still pending. This is expected after a parameterless install.
- Invalid JSON produces a failure indicating corruption.
- A missing or empty `server_host` produces a failure.
- Other read errors, including permission failures, produce a failure.

The machine ID is loaded or created before network checks so the diagnostic request uses the same identity the agent will send during installation or authentication.

## Check Execution Flow

The network pipeline is ordered from the least protocol-specific test to the most application-specific test.

```mermaid
flowchart TD
    Start["Start Network Checks"] --> Dns["Resolve Server DNS"]
    Dns --> DnsDecision{{"DNS Resolution Passed?"}}
    DnsDecision -->|"No"| Stop["Stop Network Checks"]
    DnsDecision -->|"Yes"| Tcp["Connect to TCP Port"]
    Tcp --> Tls["Perform HTTPS TLS Request"]
    Tls --> Ws["Request WebSocket Upgrade"]
    Ws --> Proxy["Report Proxy Environment"]
    Proxy --> Complete["Append Results to Doctor Report"]
```

### Local Checks

- `check_required_args` reports all missing tenant arguments in one result and includes an installation usage hint.
- `check_admin_privileges` uses the platform permission utility. Its hint differs by operating system: Windows instructs the operator to run as Administrator, while other systems suggest `sudo`.
- `check_dir_writable` writes and removes a `.openframe_write_test` probe. If the target does not exist, it searches for an existing ancestor and tests that location.
- `check_disk_space` selects the most specific mounted volume containing the target path and compares available space against the requested minimum.
- `check_service_config_writable` applies the writable-directory check to the platform service configuration directory.
- `check_webview2_runtime` distinguishes machine-wide installation from per-user installation and from absence. Per-user and absent runtime states are warnings, not failures, and carry `InstallWebview2` remediation.

### Network Checks

- `check_dns_resolve` strips the URL scheme, supplies port 443 when necessary, and requires at least one resolved socket address.
- `check_tcp_connect` attempts each resolved address with a five-second timeout. Failure is a warning because a later TLS or WebSocket check may still provide more specific information.
- `check_tls_handshake` normalizes the endpoint to HTTPS, creates a ten-second HTTP client, and sends a request with the machine ID header when one is available. Connection failures are warnings because they may indicate a corporate proxy or missing CA certificate.
- `check_websocket_upgrade` probes `/ws/nats` with the WebSocket upgrade headers. Status codes `101`, `400`, `401`, `403`, and `426` are treated as evidence that the endpoint supports or understands the upgrade path. Other responses are warnings, while a blocked request is a failure.
- `check_proxy_env` reports detected `HTTP_PROXY`, `HTTPS_PROXY`, and lowercase equivalents as informational context. It does not reject proxy configurations.

## Report Semantics

`DoctorReport` preserves check order, which makes output follow the lifecycle sequence rather than category order. `has_failures`, `failure_count`, and `warn_count` provide machine-readable summaries for callers deciding whether to continue or display additional guidance.

`print` renders the title and each result using compact status markers:

| Status | Marker | Meaning |
| --- | --- | --- |
| Pass | `+` | The check succeeded. |
| Fail | `x` | The operation is blocked or a required condition is unavailable. |
| Warn | `!` | The condition may prevent a feature from working, but execution can continue. |
| Info | `i` | Context for the operator, such as detected proxy variables or pending authentication. |

Hints are printed beneath the result that owns them. The report does not itself retry checks, mutate configuration, or automatically invoke healing.

## Healing Integration

Healing is opt-in through remediation metadata. A check can attach `Remediation::InstallWebview2` with `with_remediation`. The Doctor Healing subsystem then:

1. Calls `pending` to collect unique remediation values from the report.
2. Calls `heal` to execute each action once.
3. Returns `HealResult` values containing the remediation and either `Healed` or `Failed` with an error string.
4. Logs the start and outcome of each action.

```mermaid
sequenceDiagram
    participant Core as Doctor Core
    participant Report as Doctor Report
    participant Healing as Doctor Healing
    participant Installer as WebView2 Installer
    Core->>Report: Attach warning with remediation
    Core-->>Report: Return ordered results
    Report->>Healing: pending(results)
    Healing->>Installer: install()
    Installer-->>Healing: Healed or Failed
    Healing-->>Core: Return HealResult list
```

The separation is important: diagnostics describe the current machine state, while healing performs a potentially privileged or network-backed change. A failed healing action does not rewrite the original check result; callers can rerun the diagnostics to verify whether the condition changed.

## Data And State Boundaries

Doctor Core reads or probes the following state without owning it:

- `InstallConfigParams` supplies server URL and tenant arguments.
- `DirectoryManager` supplies platform-specific application-support, secured, logs, and service-related paths.
- `Service` supplies the installation location.
- `MachineIdService` supplies the stable local machine identity used in network requests.
- `initial_config.json` supplies the persisted `server_host` during health checks.
- Operating-system permission, filesystem, DNS, TCP, TLS, and WebSocket facilities supply live observations.

The module does create a machine ID as a best-effort side effect when one is absent, because the diagnostic identity should match the identity used by the agent. It filters out IDs that cannot be represented as an HTTP header value. Other checks are observational, aside from their temporary writable-file probe.

## Failure And Continuation Policy

The phase-specific short-circuit rules are part of the module contract:

- Missing required arguments stop configured pre-install and auth diagnostics.
- Missing administrator privileges stop all three major phases.
- Failed DNS resolution stops the remaining network checks.
- TCP and TLS problems are generally warnings so the report can expose additional context.
- A blocked WebSocket upgrade is a failure because the client depends on that transport path.
- Missing post-install configuration is informational, not a failure, because parameterless installation intentionally defers authentication.

This policy lets operators distinguish an invalid invocation from an unavailable dependency and from a not-yet-configured client.

## Operational Guidance

When extending Doctor Core:

1. Add a focused probe in `doctor::checks` when the behavior is reusable independently of a lifecycle phase.
2. Return a `CheckResult` with a stable display name and an actionable hint.
3. Use `Fail` only when the phase cannot reasonably continue or a required client capability is unavailable.
4. Use `Warn` for conditions that may be environment-specific or recoverable.
5. Attach a `Remediation` only when the healing subsystem has a corresponding safe action.
6. Preserve the existing ordering and short-circuit behavior unless the lifecycle contract changes.
7. Rerun the relevant phase after healing rather than assuming that a healing action succeeded.

## Source And Ownership

Doctor Core is supplied at runtime by the OpenFrame OSS Library's `openframe_agent_lib` artifact. The tenant repository packages the resulting OpenFrame client alongside its other service images and deployment configuration; the diagnostic implementation itself remains in the upstream library source linked above. Changes to this module should therefore be reviewed as library behavior changes and validated against the client installation and authentication flows that invoke it.
