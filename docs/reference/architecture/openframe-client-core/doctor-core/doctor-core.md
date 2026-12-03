# Doctor Core

Doctor Core is the orchestration layer for OpenFrame Client diagnostics. It assembles low-level checks into reports for three operational moments: before installation, before authentication, and after installation. It also provides the result model and terminal presentation used by the client’s doctor workflows.

The module is implemented in the OpenFrame OSS Library client and consumed at runtime by the OpenFrame Client in this repository. The source for the implementation is [doctor/mod.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/mod.rs).

## Purpose And Scope

Doctor Core answers whether the local machine is ready for a requested client operation and explains what an operator should do when it is not. It deliberately separates diagnostics by lifecycle stage:

- **Pre-install diagnostics** validate installation prerequisites, including required parameters, administrator privileges, filesystem access, disk space, service configuration access, and connectivity to the configured server.
- **Parameterless pre-install diagnostics** validate only what a package-manager installation is about to use. They do not require tenant parameters, perform network checks, or check WebView2.
- **Authentication diagnostics** validate tenant parameters, local privileges, disk space, WebView2, and the network path before tenant-specific configuration is written.
- **Health checks** validate the installed client’s local privilege state, optional WebView2 runtime, persisted configuration, and network connectivity.

Doctor Core does not implement individual operating-system probes or automatic healing. Those responsibilities belong to the `doctor-checks` and `doctor-healing` modules in the upstream client. Doctor Core coordinates their results and exposes remediation metadata for a later healing step.

## Architecture Overview

Doctor Core sits between client entry points and platform-aware diagnostics. Its orchestration functions create ordered result lists, apply fail-fast boundaries where continuing would be misleading, and return a `DoctorReport` for presentation or further processing.

```mermaid
flowchart TD
    Entrypoints["Client Doctor Entry Points"] --> Core["Doctor Core"]
    Core --> Checks["Doctor Checks"]
    Core --> Directories["Directory Manager"]
    Core --> Service["Service Installation API"]
    Core --> MachineId["Machine ID Service"]
    Core --> Config["Persisted Initial Configuration"]
    Checks --> Platform["Platform And Network Probes"]
    Core --> Report["Doctor Report"]
    Report --> Output["Terminal Output And Callers"]
    Report --> Healing["Healing Metadata"]
```

### Upstream Runtime Context

The module is part of the Rust `openframe-client-core` implementation supplied by OpenFrame OSS Library. The tenant repository publishes the corresponding client artifact as `openframe_client` version `0.1.0` and consumes the upstream `openframe_agent_lib` artifact at version `v0.0.5` according to the repository dependency graph.

The implementation uses these neighboring client capabilities:

| Capability | Role In Doctor Core |
| --- | --- |
| `doctor-checks` | Performs argument, privilege, filesystem, disk, DNS, TCP, TLS, WebSocket, proxy, service-configuration, and WebView2 checks. |
| `platform-directories` | Supplies application-support, secured, and log directories and constructs the initial configuration path. |
| `service-core` | Provides the installation location used to validate the binary directory. |
| `services-machine-id` | Reads or creates the machine identifier sent during network diagnostics. |
| `doctor-healing` | Can consume `Remediation` values such as `InstallWebview2` after a failed or warning check. |

## Core Data Model

### Check Categories

`CheckCategory` classifies each result for reporting and operator interpretation:

- `Command`: command-line arguments and persisted configuration checks.
- `Admin`: administrator or elevated-privilege checks.
- `Runtime`: runtime prerequisites such as WebView2.
- `Disk`: writable directories and available disk space.
- `Network`: DNS, TCP, TLS, WebSocket, and proxy checks.

### Check Status

`CheckStatus` expresses the outcome of one diagnostic:

- `Pass`: the condition is satisfied.
- `Fail`: the operation should normally stop or be treated as unsuccessful.
- `Warn`: the condition is noteworthy but does not necessarily block the operation.
- `Info`: an informational state, such as an unauthenticated parameterless installation awaiting authentication.

### Remediation

`Remediation` identifies an automatic fix available to the healing subsystem. The current value is `InstallWebview2`, which allows a WebView2 runtime finding to carry an explicit healing action without embedding installation logic in Doctor Core.

### CheckResult

`CheckResult` is the unit of diagnostic output:

| Field | Type | Meaning |
| --- | --- | --- |
| `category` | `CheckCategory` | Broad area tested. |
| `status` | `CheckStatus` | Outcome of the test. |
| `name` | `String` | Human-readable check name. |
| `hint` | `Option<String>` | Operator guidance or failure detail. |
| `remediation` | `Option<Remediation>` | Optional automatic action. |

The constructors provide consistent result creation:

- `pass(category, name)` creates a successful result with no hint.
- `fail(category, name, hint)` creates a blocking result with guidance.
- `warn(category, name, hint)` creates a non-blocking result with guidance.
- `info(category, name)` creates an informational result.
- `with_remediation(remediation)` attaches a remediation and returns the updated result, supporting builder-style construction.

### DoctorReport

`DoctorReport` contains an ordered `Vec<CheckResult>` and a private lifecycle title. Its public behavior is:

- `has_failures()` returns `true` when at least one result has `CheckStatus::Fail`.
- `failure_count()` counts failed results.
- `warn_count()` counts warning results.
- `print()` renders the report with an `OpenFrame Doctor` heading, a lifecycle title, one status icon per result, and an indented hint when present.

The terminal icons are stable and intentionally simple:

| Status | Icon |
| --- | --- |
| Pass | `+` |
| Fail | `x` |
| Warn | `!` |
| Info | `i` |

## Diagnostic Entry Points

### `run_preinstall`

`run_preinstall` is asynchronous because it performs network checks. It follows this sequence:

1. Validate required installation arguments.
2. Stop immediately if argument validation fails.
3. Validate administrator privileges.
4. Stop immediately if privilege validation fails.
5. Check WebView2 when the platform check reports a result.
6. Create a `DirectoryManager`.
7. Validate the installation binary directory, application-support directory, secured directory, and logs directory as writable.
8. Require at least 200 units of available disk space in the application-support directory. The check receives `200` as its threshold.
9. Validate that service configuration can be written.
10. Resolve the configured server URL and obtain a best-effort local machine identifier.
11. Run DNS, TCP, TLS, WebSocket, and optional proxy checks.
12. Return a report titled `pre-install diagnostics`.

The machine identifier is created if it does not exist, allowing the eventual installation to reuse the same identifier. It is retained only when it can be represented as a valid HTTP header value.

### `run_preinstall_parameterless`

This synchronous entry point is designed for package-manager installation before tenant parameters exist. It performs:

1. Administrator privilege validation.
2. Installation binary directory writability validation.
3. The 200-unit application-support disk-space check.
4. Application-support, secured, and logs directory writability checks.
5. Service-configuration writability validation.

It intentionally omits required-argument checks, network checks, and WebView2 checks. Those checks belong to the later authentication stage, when tenant parameters and provisioned tools are available.

### `run_auth`

`run_auth` is asynchronous and protects the boundary before tenant-specific configuration is written. It performs:

1. Required argument validation.
2. Administrator privilege validation.
3. WebView2 runtime validation.
4. The 200-unit application-support disk-space check.
5. Network checks against the configured server URL.
6. Best-effort machine identifier creation and use in TLS and WebSocket checks.
7. Return of a report titled `authentication diagnostics`.

The ordering ensures that missing parameters and insufficient privileges are reported before network activity. It also checks WebView2 during authentication because the chat tool arrives after registration rather than during the initial package installation.

### `run_healthcheck`

`run_healthcheck` is asynchronous and evaluates an already-installed client:

1. Validate administrator privileges and stop on failure.
2. Check WebView2 when applicable.
3. Locate `initial_config.json` below the secured directory.
4. Read and parse the JSON configuration.
5. Record a pass when the file loads successfully.
6. Require a non-empty `server_host` string.
7. Use the server host and local machine identifier for network checks.
8. Return a report titled `health check`.

Configuration states are distinguished carefully:

- A missing configuration file is an `Info` result because a parameterless installation can legitimately await `auth`.
- Invalid JSON is a `Fail` result because the configuration is corrupted.
- A missing or empty `server_host` is a `Fail` result because network checks cannot be targeted.
- Permission errors, locked files, and other read failures are `Fail` results because the client cannot access an existing configuration.

## Diagnostic Flow

```mermaid
flowchart TD
    Start["Doctor Operation"] --> Mode{"Lifecycle Stage"}
    Mode -->|"Pre-install"| Pre["Validate Arguments And Privileges"]
    Mode -->|"Parameterless Pre-install"| Package["Validate Local Install Prerequisites"]
    Mode -->|"Authentication"| Auth["Validate Parameters And Privileges"]
    Mode -->|"Health Check"| Health["Validate Installed State"]
    Pre --> PreGate{""Preconditions Pass?""}
    PreGate -->|"No"| PreReport["Return Partial Report"]
    PreGate -->|"Yes"| PreLocal["Check Runtime, Disk, Directories, And Service Config"]
    PreLocal --> Network["Run Network Checks"]
    Package --> PackageReport["Return Local Prerequisite Report"]
    Auth --> AuthGate{""Preconditions Pass?""}
    AuthGate -->|"No"| AuthReport["Return Partial Report"]
    AuthGate -->|"Yes"| AuthLocal["Check WebView2 And Disk"]
    AuthLocal --> Network
    Health --> ReadConfig["Read And Parse Initial Configuration"]
    ReadConfig --> ConfigGate{""Configuration Available?""}
    ConfigGate -->|"No, Not Found"| Await["Return Informational Report"]
    ConfigGate -->|"Invalid Or Unreadable"| ConfigFail["Return Failure Report"]
    ConfigGate -->|"Yes"| Network
    Network --> Report["Return Doctor Report"]
```

## Network Check Pipeline

The private `run_network_checks` helper centralizes connectivity behavior for pre-install, authentication, and health-check flows:

1. Run `check_dns_resolve(server_url)`.
2. Stop the network sequence if DNS resolution fails.
3. Run `check_tcp_connect(server_url)`.
4. Run the asynchronous TLS handshake check, passing the optional machine identifier.
5. Run the asynchronous WebSocket upgrade check, also passing the machine identifier.
6. Evaluate proxy environment settings and append a proxy result when the check returns one.

This structure preserves the distinction between a DNS failure, transport failure, TLS failure, WebSocket failure, and proxy warning. It also prevents downstream connectivity probes from obscuring a DNS failure.

```mermaid
sequenceDiagram
    participant Caller as Doctor Caller
    participant Core as Doctor Core
    participant DNS as DNS Check
    participant TCP as TCP Check
    participant TLS as TLS Check
    participant WS as WebSocket Check
    participant Proxy as Proxy Check
    Caller->>Core: Run lifecycle diagnostics
    Core->>DNS: Resolve server host
    alt DNS fails
        DNS-->>Core: Failure result
        Core-->>Caller: Partial report
    else DNS succeeds
        DNS-->>Core: Pass result
        Core->>TCP: Test server connectivity
        TCP-->>Core: TCP result
        Core->>TLS: Perform TLS handshake
        TLS-->>Core: TLS result
        Core->>WS: Test WebSocket upgrade
        WS-->>Core: WebSocket result
        Core->>Proxy: Inspect proxy environment
        Proxy-->>Core: Optional proxy result
        Core-->>Caller: Complete report
    end
```

## Fail-Fast And Partial Reports

Doctor Core intentionally returns partial reports in several cases rather than attempting every possible check:

- Invalid required arguments prevent meaningful installation or authentication checks.
- Missing administrator privileges prevent operations that need elevated access.
- DNS failure makes subsequent network checks unreliable.
- A missing, corrupted, or unreadable configuration prevents a health check from determining the correct server target.

A partial report still preserves the checks already performed, so callers can display a precise reason for the early exit. `has_failures`, `failure_count`, and `warn_count` operate on the available results without requiring a complete diagnostic run.

## Report Presentation

`DoctorReport::print` is the module’s built-in human-readable renderer. It prints:

1. A blank line and the fixed `OpenFrame Doctor` heading.
2. The lifecycle-specific title.
3. Every result in insertion order.
4. A one-character status icon and check name.
5. An indented hint line when the result includes one.

Because the report retains ordered results rather than grouping them by category, output follows the operational sequence. This makes early failures and their immediate context visible to an operator.

## Remediation Integration

Doctor Core does not invoke healing directly. Instead, a check can return a `CheckResult` with `remediation: Some(Remediation::InstallWebview2)`. The healing module can inspect that metadata and decide whether to perform the installation.

This separation has two benefits:

- Diagnostic execution remains safe and observable: checks report state without silently changing the machine.
- Healing can be retried, marked pending, or reported independently from the original diagnostic run.

## Operational Scenarios

### Fresh Parameterized Installation

A parameterized install calls `run_preinstall` with `InstallConfigParams`. Argument and privilege failures stop the flow early. If local prerequisites pass, Doctor Core checks directories, disk capacity, service configuration, and the configured network path before installation proceeds.

### Package-Manager Installation

A package-manager install calls `run_preinstall_parameterless`. The client can validate local installation mechanics without pretending that tenant configuration or network connectivity is available. Authentication and WebView2 validation are deferred to `run_auth`.

### Authentication After Installation

The operator supplies tenant parameters to `run_auth`. Doctor Core validates them before tenant-specific data is written, checks the local runtime and available disk space, and confirms the server path through DNS, TCP, TLS, and WebSocket checks.

### Installed Client Awaiting Authentication

A health check that cannot find `initial_config.json` reports an informational waiting state rather than an error. This supports the intended lifecycle of a parameterless install followed by a later authentication command.

### Corrupt Installed Configuration

A health check that reads invalid JSON, finds no usable `server_host`, or cannot read the existing file returns a failure report. The result includes a specific configuration path and failure explanation where available, allowing the caller or operator to route the issue to configuration repair.

## Extension Guidance

When adding a new diagnostic:

1. Implement the platform-aware probe in `doctor-checks` when it requires operating-system or network behavior.
2. Choose the narrowest applicable `CheckCategory`.
3. Return one of the standard `CheckStatus` values.
4. Include a concise operator hint for warnings and failures.
5. Attach a `Remediation` only when a supported healing action exists.
6. Add the check to the lifecycle function where its prerequisites are available.
7. Preserve fail-fast boundaries when later checks depend on an earlier condition.
8. Keep report titles and result names stable because they are part of the operator-facing output.

## Summary

Doctor Core is a small but central policy layer. It converts low-level checks into lifecycle-aware diagnostics, carries actionable hints and remediation metadata, and presents consistent reports. Its most important design properties are explicit staging, conservative fail-fast behavior, best-effort machine identity reuse, and a clear distinction between an unauthenticated installation and a broken installation.
