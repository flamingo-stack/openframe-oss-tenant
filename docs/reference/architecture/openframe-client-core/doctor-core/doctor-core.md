# Doctor Core

Doctor Core is the diagnostic orchestration layer for the OpenFrame client. It turns platform, configuration, filesystem, runtime, and network probes into a structured `DoctorReport` that can be printed for operators or inspected by installation and authentication flows.

The module is implemented in the OpenFrame OSS Library and consumed by this repository through the OpenFrame client artifact. The source reviewed for this documentation is [doctor/mod.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/mod.rs).

## Purpose and Scope

Doctor Core answers three operational questions:

1. **Can the client be installed?** `run_preinstall` and `run_preinstall_parameterless` validate the local machine before installation work begins.
2. **Can the client authenticate and begin provisioning?** `run_auth` validates tenant parameters, local prerequisites, and connectivity before tenant-specific configuration is written.
3. **Is an installed client healthy?** `run_healthcheck` validates local privileges, runtime prerequisites, persisted configuration, and access to the configured server.

The module does not itself implement each operating-system probe. It coordinates the check functions in the Doctor checks submodule, obtains paths and machine identity from platform and service components, and exposes results to callers. Automatic repair is represented by `Remediation` and is handled by the Doctor healing submodule.

## Position in the Client

Doctor Core belongs to the `openframe-client-core` library. It sits between command or service entry points and lower-level platform, configuration, and diagnostic implementations.

```mermaid
flowchart TD
    EntryPoints["Client installation, authentication, or health commands"] --> DoctorCore["Doctor Core"]
    DoctorCore --> CheckFunctions["Doctor checks"]
    DoctorCore --> DirectoryManager["Platform directories"]
    DoctorCore --> ServiceLocation["Client service installation location"]
    DoctorCore --> MachineId["Machine ID service"]
    DoctorCore --> Report["Doctor report"]
    Report --> Console["Operator-facing output"]
    DoctorCore -.-> Healing["Doctor healing"]
    Healing --> RuntimeFix["Supported automatic remediation"]
```

The module is part of the library dependency graph rather than a tenant-side Java service. The repository consumes `openframe_agent_lib` from OpenFrame OSS Library at the pinned Cargo version recorded for this deployment.

## Core Data Model

### Check Category

`CheckCategory` classifies a result into one of five operational areas:

| Category | Meaning | Typical checks |
| --- | --- | --- |
| `Command` | Input or persisted configuration can be read and interpreted | Required arguments, configuration loading, `server_host` |
| `Admin` | The process has the privileges needed for the requested operation | Administrative privilege check |
| `Runtime` | A required local runtime is available | WebView2 runtime |
| `Disk` | Required paths are writable and have enough capacity | Directory writability, service configuration writability, disk space |
| `Network` | The configured endpoint is reachable and supports required protocols | DNS, TCP, TLS, WebSocket, proxy environment |

### Check Status

`CheckStatus` gives each result an operator-facing severity or state:

- `Pass` means the check completed successfully.
- `Fail` means the requested operation should not proceed or the client cannot be considered healthy.
- `Warn` records a condition that may require attention without being a hard stop.
- `Info` records useful state that is not an error, such as an unauthenticated parameterless installation waiting for authentication.

### Check Result

`CheckResult` is the atomic diagnostic record:

| Field | Type | Description |
| --- | --- | --- |
| `category` | `CheckCategory` | Operational area of the check |
| `status` | `CheckStatus` | Outcome or severity |
| `name` | `String` | Human-readable check label |
| `hint` | `Option<String>` | Optional explanation or operator guidance |
| `remediation` | `Option<Remediation>` | Optional automatic repair that can be attempted |

The constructors provide a consistent way to build results:

- `pass(category, name)` creates a successful result without a hint.
- `fail(category, name, hint)` creates a blocking result with guidance.
- `warn(category, name, hint)` creates a non-blocking warning with guidance.
- `info(category, name)` creates informational output.
- `with_remediation(remediation)` attaches a repair action to an existing result.

### Remediation

`Remediation` currently contains `InstallWebview2`. A check can identify a missing or unusable WebView2 runtime and annotate its result so the healing path can offer or perform the supported repair. Doctor Core records the remediation; it does not perform the installation itself.

### Doctor Report

`DoctorReport` contains an ordered `Vec<CheckResult>` and an internal title describing the execution mode. Result order is meaningful: early prerequisite checks run before dependent checks, and some failures intentionally stop the remaining pipeline.

The report exposes these summary operations:

- `has_failures()` returns whether any result has `CheckStatus::Fail`.
- `failure_count()` counts failed results.
- `warn_count()` counts warnings.
- `print()` renders a stable console report headed by `OpenFrame Doctor` and the mode title.

The printed status markers are `+` for pass, `x` for fail, `!` for warning, and `i` for information. Hints are printed on the line below the associated result.

## Diagnostic Modes

### Pre-Install Diagnostics

`run_preinstall(params)` is asynchronous because it performs network probes. It is the broadest pre-install pipeline.

The sequence is:

1. Run `check_required_args(params)`.
2. Stop immediately if required arguments fail.
3. Run `check_admin_privileges()`.
4. Stop immediately if administrative privileges fail.
5. Add a WebView2 result when `check_webview2_runtime()` reports one.
6. Resolve application-support, secured, and logs directories through `DirectoryManager`.
7. Resolve the client installation location through `Service::get_install_location()` and check its parent directory with `check_dir_writable`.
8. Require at least 200 units of disk capacity in the application-support directory through `check_disk_space`.
9. Check the application-support, secured, and logs directories for writability.
10. Check whether service configuration can be written with `check_service_config_writable()`.
11. Obtain or reuse a local machine ID on a best-effort basis.
12. Run DNS, TCP, TLS, WebSocket, and proxy checks against the supplied server URL.

This mode produces the title `pre-install diagnostics`. A failure in a later disk or network check is recorded in the report rather than immediately terminating the entire run.

### Parameterless Pre-Install Diagnostics

`run_preinstall_parameterless()` is synchronous and deliberately narrower. It supports package-manager installation before tenant parameters exist.

It checks administrative privileges, installation-directory writability, application-support disk capacity, application-support/secured/log directories, and service configuration writability. It does **not** check required arguments, network access, or WebView2. Those checks belong to the later authenticated flow because this installation stage has no tenant endpoint and does not yet provision the chat tool.

A failed administrative privilege check stops the mode early. Otherwise, all local checks are collected under the `pre-install diagnostics` title.

### Authentication Diagnostics

`run_auth(params)` is asynchronous and runs while the user can respond to failures. Its sequence is intentionally different from full pre-install diagnostics:

1. Validate required arguments and stop on failure.
2. Validate administrative privileges and stop on failure.
3. Check the WebView2 runtime because the chat tool is provisioned immediately after registration.
4. Check for 200 units of free disk capacity in application support.
5. Run the network pipeline against the supplied server URL.

It does not repeat directory-writability or service-configuration checks. Those belong to installation and may have occurred earlier, including on a pre-provisioned image. The report title is `authentication diagnostics`.

### Post-Install Health Check

`run_healthcheck()` is asynchronous and validates an installed client without requiring command-line parameters.

The sequence is:

1. Check administrative privileges and stop on failure.
2. Check WebView2 and append a result when applicable.
3. Read `initial_config.json` from the secured directory.
4. Parse the file as JSON.
5. Require a non-empty `server_host` string.
6. Create or reuse the local machine ID on a best-effort basis.
7. Run the network pipeline against the configured server host.

Configuration outcomes are intentionally distinct:

- A valid file produces `Config: initial_config.json loaded` and continues.
- Invalid JSON produces a command-category failure identifying a corrupted configuration file.
- A missing file produces an informational result telling the operator to run `openframe-client auth` with tenant parameters. This is expected after a parameterless install and is not treated as a failure.
- Other read errors, including permission or I/O errors, produce a command-category failure.
- A missing or empty `server_host` produces a command-category failure and stops before network checks.

The report title is `health check`.

## Network Check Pipeline

The shared `run_network_checks` helper centralizes endpoint validation for pre-install, authentication, and health-check modes.

```mermaid
flowchart TD
    Start["Configured server URL"] --> Dns["DNS resolution"]
    Dns --> DnsDecision{{"DNS passes?"}}
    DnsDecision -->|"No"| Stop["Record failure and stop network checks"]
    DnsDecision -->|"Yes"| Tcp["TCP connectivity"]
    Tcp --> Tls["TLS handshake"]
    Tls --> WebSocket["WebSocket upgrade"]
    WebSocket --> Proxy["Proxy environment check"]
    Proxy --> Complete["Append network results to report"]
```

The DNS check is a gate: when it fails, TCP, TLS, WebSocket, and proxy checks are not attempted. When DNS succeeds, the helper appends TCP connectivity, TLS handshake, WebSocket upgrade, and proxy-environment results. The machine ID is passed to TLS and WebSocket checks when a valid local ID is available, allowing the probes to reflect the identity the agent is expected to send.

`local_machine_id` uses `MachineIdService::new(dir_manager).get_or_create()`. Errors are ignored as best effort, and IDs that cannot be represented as an HTTP header value are discarded. This prevents diagnostic setup from failing solely because a local identity cannot be prepared.

## Process Flows

### Installation and Authentication

```mermaid
sequenceDiagram
    participant Caller as "Client caller"
    participant Doctor as "Doctor Core"
    participant Local as "Local platform services"
    participant Endpoint as "Configured server"
    Caller->>Doctor: run_preinstall(params)
    Doctor->>Local: Validate arguments, privileges, paths, and disk
    Doctor->>Endpoint: Resolve DNS and probe protocols
    Doctor-->>Caller: pre-install diagnostics report
    Caller->>Doctor: run_auth(params)
    Doctor->>Local: Validate auth prerequisites and runtime
    Doctor->>Endpoint: Probe server with machine identity
    Doctor-->>Caller: authentication diagnostics report
```

### Health Check

```mermaid
sequenceDiagram
    participant Caller as "Health command"
    participant Doctor as "Doctor Core"
    participant Disk as "Secured configuration"
    participant Endpoint as "Configured server"
    Caller->>Doctor: run_healthcheck()
    Doctor->>Disk: Read and parse initial_config.json
    alt Config is missing
        Doctor-->>Caller: Info report awaiting authentication
    else Config is invalid or unreadable
        Doctor-->>Caller: Failure report with configuration hint
    else Config is valid
        Doctor->>Endpoint: Run network checks for server_host
        Doctor-->>Caller: Health check report
    end
```

## Failure and Short-Circuit Behavior

Doctor Core uses early returns for prerequisites that make later checks meaningless:

- Required-argument failure stops `run_preinstall` and `run_auth`.
- Administrative privilege failure stops every diagnostic mode.
- DNS failure stops the shared network pipeline.
- Configuration corruption, unreadability, or a missing `server_host` stops `run_healthcheck` before endpoint checks.
- A missing `initial_config.json` is an informational terminal state, not a failure, because parameterless installation is intentionally unauthenticated.

Other checks are accumulated. For example, a writable-directory failure does not prevent the remaining local directories or network checks from being reported in `run_preinstall`.

## Integration Boundaries

Doctor Core relies on the following client components:

| Component | Role in Doctor Core |
| --- | --- |
| Doctor checks | Implements argument, privilege, runtime, filesystem, and protocol probes such as `check_required_args`, `check_admin_privileges`, `check_dir_writable`, `check_disk_space`, `check_service_config_writable`, `check_webview2_runtime`, `check_dns_resolve`, `check_tcp_connect`, `check_tls_handshake`, `check_websocket_upgrade`, and `check_proxy_env` |
| Doctor healing | Consumes remediation metadata and exposes healing outcomes for supported automatic fixes |
| Installation initial configuration service | Supplies `InstallConfigParams`, including the server URL and tenant-related inputs |
| Platform directory management | Resolves application-support, secured, and log paths |
| Client service | Resolves the expected installation location and service configuration context |
| Machine ID service | Creates or retrieves the identity used by network diagnostics and later agent traffic |
| JSON and HTTP dependencies | Parse persisted configuration and validate machine IDs for HTTP header use |

The module is intentionally a coordinator. Platform-specific behavior, network mechanics, and repair procedures remain behind these boundaries, which keeps report construction consistent across operating systems.

## Operational Guidance

- Use `run_preinstall` when tenant parameters are available and installation prerequisites plus endpoint reachability must be validated.
- Use `run_preinstall_parameterless` for package-manager installation before tenant configuration exists.
- Use `run_auth` immediately before registration or provisioning so failures are visible while a user can correct them.
- Use `run_healthcheck` after installation or during support diagnostics.
- Use `has_failures()` for the process-level success decision, while retaining the full `results` vector for diagnostics and support output.
- Treat `Info` as a meaningful state, not as success: a parameterless installation awaiting authentication still needs the authentication command before it can connect to a tenant.
- Preserve result ordering when presenting or processing reports because prerequisite failures explain why later checks may be absent.

## Source and Version Context

Doctor Core is defined in the OpenFrame OSS Library source linked above and runs as part of this repository's OpenFrame client. The repository's dependency graph identifies the client library artifact as `openframe_agent_lib`; the exact source revision documented here is included in the source link. The surrounding OpenFrame client also contains separate Doctor checks and Doctor healing modules, but their implementation details are intentionally kept behind the interfaces used by Doctor Core.
