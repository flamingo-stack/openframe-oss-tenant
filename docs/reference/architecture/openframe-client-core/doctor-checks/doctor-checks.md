# Doctor Checks

The Doctor Checks module provides focused preflight diagnostics for the OpenFrame client. It validates installation prerequisites, local permissions, storage availability, name resolution, transport connectivity, proxy configuration, and the Windows WebView2 runtime. Each check returns a shared `CheckResult`, allowing the Doctor subsystem to present consistent pass, warning, failure, and informational outcomes.

The implementation is part of the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is consumed by the OpenFrame client in this repository. Source reference: [checks.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/checks.rs).

## Purpose and Scope

Doctor Checks is a diagnostic layer rather than an installer or repair engine. It answers whether the current machine and installation inputs satisfy conditions that the client needs before installation, authentication, health checks, or normal operation.

The module covers four broad areas:

- **Command validation:** required installation arguments are present and non-blank.
- **Host readiness:** administrative privileges, writable directories, service configuration storage, and available disk space.
- **Network readiness:** DNS resolution, TCP reachability, TLS negotiation, WebSocket upgrade behavior, and proxy detection.
- **Runtime readiness:** the Windows Edge WebView2 Runtime, when running on Windows.

Remediation text is included in failed or warning results when an operator can take a meaningful corrective action. Actual remediation is owned by the broader Doctor healing functionality, not by these checks.

## Architecture Overview

```mermaid
flowchart LR
    Inputs["Install configuration and server URL"] --> Checks["Doctor Checks"]
    Checks --> Local["Local system probes"]
    Checks --> Network["Network probes"]
    Checks --> Runtime["Platform runtime probes"]
    Local --> Result["CheckResult"]
    Network --> Result
    Runtime --> Result
    Result --> Report["Doctor report and presentation"]
    Result --> Healing["Optional Doctor healing"]
```

The module depends on shared Doctor types such as `CheckCategory`, `CheckResult`, and `Remediation`. It also uses client platform services for privilege detection, installation paths, and the machine identifier header. The report and healing layers consume the results; they are not implemented here.

## Check Inventory

| Function | Category | Outcome behavior | Main evidence |
| --- | --- | --- | --- |
| `check_required_args` | Command | Pass or fail | `server_url`, `initial_key`, and `org_id` |
| `check_admin_privileges` | Admin | Pass or fail | Current process privileges |
| `check_dir_writable` | Disk | Pass or fail | Temporary write probe |
| `check_service_config_writable` | Disk | Pass or fail | Platform service configuration directory |
| `check_disk_space` | Disk | Pass or fail | Available space on the matching mounted disk |
| `check_dns_resolve` | Network | Pass or fail | Address resolution for the server host |
| `check_tcp_connect` | Network | Pass or warning | Five-second TCP connection attempt |
| `check_tls_handshake` | Network | Pass or warning | HTTPS request using a ten-second client timeout |
| `check_websocket_upgrade` | Network | Pass, warning, or fail | HTTP WebSocket upgrade probe at `/ws/nats` |
| `check_proxy_env` | Network | Optional information result | Common HTTP proxy environment variables |
| `check_webview2_runtime` | Runtime | Optional pass or warning | Windows EdgeUpdate registry entries |

Functions that return `Option<CheckResult>` intentionally return `None` when the check is not applicable or has no condition to report. In particular, WebView2 is only checked on Windows, and proxy detection is silent when no supported proxy variable is set.

## Command And Privilege Checks

### Required Installation Arguments

`check_required_args` validates the `InstallConfigParams` values used by the installation flow. It treats a missing value and a value containing only whitespace as equivalent.

The required inputs are:

- `--serverUrl`, identifying the OpenFrame server.
- `--initialKey`, providing the initial installation credential.
- `--orgId`, identifying the organization.

When all values are present, the function returns a command-category pass result. Otherwise it returns one failure containing the missing argument names and a complete usage hint. The check does not validate URL syntax, credential validity, or organization existence; those concerns belong to later stages.

### Administrative Privileges

`check_admin_privileges` delegates to the platform permission utility. A privileged process produces an admin-category pass result. An unprivileged process produces a failure with platform-specific guidance:

- Windows operators are told to run the installer as Administrator.
- Unix-like operators are told to run the install command with `sudo`.

This check is intentionally independent of any particular installation path. It verifies the capability needed by subsequent installation and service-registration operations.

## Filesystem And Storage Checks

### Writable Directory Probe

`check_dir_writable` checks a requested path using the following strategy:

1. Use the requested path if it exists.
2. Otherwise walk its ancestors and select the first existing directory.
3. Fail if neither the path nor any ancestor exists.
4. Write a temporary `.openframe_write_test` file.
5. Remove the probe after a successful write.
6. Return a failure when the write cannot be completed.

The result label identifies the logical disk check and the caller-provided label. The failure message displays the requested path, which helps distinguish an inaccessible target from an inaccessible parent.

The probe tests effective write access rather than only inspecting permission bits. As a result, it can detect restrictions caused by ownership, ACLs, read-only mounts, or other filesystem policy.

### Service Configuration Directory

`check_service_config_writable` obtains the platform-specific service configuration directory and delegates to `check_dir_writable`:

- macOS: `/Library/LaunchDaemons`
- Linux: `/etc/systemd/system`
- Windows: the client installation `bin` directory

This keeps platform path selection separate from the generic write-probe behavior.

### Disk Space

`check_disk_space` uses `sysinfo::Disks` to locate the mounted disk whose mount point is the longest matching prefix of the requested path. It converts available bytes to megabytes and compares the result with the caller-provided `min_mb` threshold.

The check passes when available space meets or exceeds the threshold. It fails when space is below the threshold or when no matching disk can be identified. Successful labels display free space in gigabytes, while low-space diagnostics retain megabyte precision and include the recommended minimum.

```mermaid
flowchart TD
    Path["Requested path"] --> Exists{"Path or parent exists?"}
    Exists -->|"No"| Missing["Fail: no accessible path"]
    Exists -->|"Yes"| Write["Write temporary probe"]
    Write --> Writable{"Write succeeds?"}
    Writable -->|"No"| Permission["Fail: directory is not writable"]
    Writable -->|"Yes"| Cleanup["Remove temporary probe"]
    Cleanup --> Space["Find matching mounted disk"]
    Space --> Threshold{"Available space meets threshold?"}
    Threshold -->|"Yes"| Pass["Pass"]
    Threshold -->|"No"| Low["Fail: low disk space"]
```

## Network Checks

### Host Normalization

The network checks share small normalization helpers:

- `strip_scheme` removes an `https://` or `http://` prefix.
- `ensure_https` adds `https://` when the caller provides only a host.
- `strip_port` formats a host for human-readable messages.

For DNS and TCP checks, a host without a port is assigned port `443`. A supplied port is retained. These helpers are intentionally lightweight and do not perform full URL parsing.

### DNS Resolution

`check_dns_resolve` converts the normalized server host into a socket address and asks the operating system resolver for at least one address. A successful result is a network pass. Resolution errors and empty results produce a failure with guidance to verify DNS settings or the server URL.

This check confirms name resolution only. It does not prove that the resolved endpoint is reachable or that it serves OpenFrame traffic.

### TCP Connectivity

`check_tcp_connect` resolves the target and attempts a TCP connection to each returned address, using a five-second timeout per attempt. A single successful connection is sufficient for a pass.

TCP failure is represented as a warning rather than a hard failure because network policy, firewalls, proxies, and transient conditions can prevent a direct socket probe even when higher-level connectivity may still work. Resolution failure during this check also produces a warning.

### TLS Handshake

`check_tls_handshake` creates a `reqwest` client with a ten-second timeout and sends a request to the normalized HTTPS URL. When a machine identifier is available, the request includes the client-specific `MACHINE_ID_HEADER`; the gateway firewall requires this header for probe requests to reach the gateway.

The result interpretation is:

- A completed request is a TLS pass, regardless of the HTTP response status.
- A connection error is a warning that highlights TLS or corporate CA issues.
- Other request errors produce a warning that the server may not be running or reachable.
- Failure to construct the HTTP client also produces a warning.

The function tests transport establishment, not authentication or endpoint authorization.

### WebSocket Upgrade

`check_websocket_upgrade` probes the server's `/ws/nats` endpoint using an HTTPS-based URL and sends the standard WebSocket upgrade headers, including a fixed test key and version `13`. The machine identifier header is added when available.

The endpoint is intentionally probed without authentication. Any of the following statuses is treated as evidence that the path is reachable and the upgrade request was processed:

- `101 Switching Protocols`
- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `426 Upgrade Required`

An unexpected HTTP status produces a warning, while a connection error produces a failure indicating that a proxy or firewall may be blocking WebSocket traffic. This distinction allows the diagnostic output to separate endpoint reachability from successful authenticated WebSocket negotiation.

```mermaid
sequenceDiagram
    participant Doctor as Doctor Checks
    participant Resolver as Operating System Resolver
    participant Server as OpenFrame Server
    Doctor->>Resolver: Resolve server host
    Resolver-->>Doctor: One or more addresses
    Doctor->>Server: TCP connect with timeout
    Server-->>Doctor: Connection result
    Doctor->>Server: HTTPS request with machine ID when available
    Server-->>Doctor: TLS or HTTP result
    Doctor->>Server: WebSocket upgrade probe to /ws/nats
    Server-->>Doctor: 101, expected rejection, or connection error
    Doctor-->>Doctor: Convert observations to CheckResult values
```

### Proxy Environment Detection

`check_proxy_env` inspects `HTTP_PROXY`, `HTTPS_PROXY`, `http_proxy`, and `https_proxy`. It does not expose proxy values, preserving the diagnostic output from leaking credentials commonly embedded in proxy URLs. When one or more variables are present, it returns an informational network result listing only the variable names.

When no supported variable is present, it returns `None`. The check does not determine whether the proxy is valid, reachable, authenticated, or actually selected by the HTTP client.

## Windows Runtime Check

`check_webview2_runtime` is compiled with platform-specific behavior:

- On Windows, it checks the EdgeUpdate registry entries for the WebView2 client in both the local-machine and current-user hives.
- On non-Windows platforms, it returns `None` because WebView2 is not required by the platform implementation.

The Windows lookup checks both the standard and `WOW6432Node` client paths and reads the `pv` value. Empty values and `0.0.0.0` are ignored.

The outcome rules are:

1. A machine-wide version produces a runtime pass.
2. A per-user-only version produces a warning and an `InstallWebview2` remediation.
3. No version produces a warning and the same remediation.

The warning explains that the Tauri chat window requires WebView2 and that a per-user installation may not be available to other accounts or verifiable by the OpenFrame agent.

## Result Semantics And Error Policy

Doctor Checks uses the shared `CheckResult` constructors rather than defining a second result model. This provides a consistent interface to report generation and healing:

- **Pass:** the required condition was observed.
- **Fail:** the condition is missing or a prerequisite cannot be established.
- **Warn:** the check found a potentially blocking or ambiguous condition, but the broader workflow may still proceed.
- **Info:** useful environmental context was detected without indicating a fault.
- **Optional result:** `None` means the check is not applicable or has nothing to report.

The module favors actionable diagnostics over low-level error propagation. Filesystem, resolver, socket, HTTP-client construction, and request failures are converted into categorized results with operator-facing messages. Sensitive values such as proxy URLs and initial credentials are not included in the generated messages.

## Process Flow

```mermaid
flowchart TD
    Start["Doctor run starts"] --> Args["Validate required install arguments"]
    Args --> Privileges["Check administrative privileges"]
    Privileges --> Filesystem["Check service directory and target storage"]
    Filesystem --> Disk["Check available disk space"]
    Disk --> Proxy["Report proxy environment if present"]
    Proxy --> DNS["Resolve server host"]
    DNS --> TCP["Probe TCP port"]
    TCP --> TLS["Probe TLS transport"]
    TLS --> WebSocket["Probe /ws/nats upgrade"]
    WebSocket --> WebView["Check WebView2 when applicable"]
    WebView --> Report["Aggregate CheckResult values"]
```

The exact ordering of checks is controlled by the Doctor core orchestration functions. The diagram describes the logical progression and dependencies among observations, not a promise that every caller executes every check in this order.

## Integration Boundaries

Doctor Checks is most closely associated with these neighboring areas in the OpenFrame client module tree:

- **Doctor core:** owns check categories, result aggregation, report printing, and health-check or preinstall orchestration.
- **Doctor healing:** can use failed results and remediation metadata to perform supported repairs.
- **Configuration and installation services:** provide `InstallConfigParams`, server URLs, and installation paths.
- **Platform permissions and directories:** provide privilege detection, service paths, and platform-specific filesystem behavior.
- **Client services:** define the machine identifier header required by gateway-facing probes.

These boundaries keep checks observable and composable. A check does not install WebView2, alter proxy settings, change permissions, or repair network policy; it reports evidence for the caller or a separate healing operation.

## Operational Considerations

- Run the administrative and writable-directory checks in the same privilege context used for installation; checking from a different shell can produce misleading results.
- Interpret TCP warnings alongside TLS and WebSocket results. A blocked direct TCP probe does not necessarily mean an HTTP proxy cannot provide connectivity.
- Treat a successful TLS request as transport success, not as proof that credentials or authorization are correct.
- A WebSocket status such as `401` or `403` is considered useful reachability evidence because the probe intentionally omits authentication.
- On Windows, prefer a machine-wide WebView2 installation when the client can be launched by multiple accounts or as a service.
- Disk-space thresholds are supplied by callers, so the same check can support different installation or health-check policies.

## Source And Ownership

The implementation documented here is supplied by the OpenFrame OSS Library at version `7.0.11` through the `openframe_agent_lib` client artifact. The repository's OpenFrame client assembles and runs that library code. For implementation details, consult the verified upstream source link in the introduction; for orchestration and report semantics, consult the Doctor core implementation associated with the client module tree.
