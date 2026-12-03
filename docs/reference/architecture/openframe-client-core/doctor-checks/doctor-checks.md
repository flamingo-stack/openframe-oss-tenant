# Doctor Checks

The Doctor Checks module provides the low-level environment, filesystem, privilege, and network probes used by the OpenFrame client doctor workflow. It is implemented in the OpenFrame OSS Library's Rust client and consumed by the `openframe-client` application in this repository.

The module does not orchestrate a complete diagnostic run or perform remediation. Instead, each public check returns a `CheckResult` that identifies a category, human-readable status, and—when appropriate—a diagnostic message. The surrounding Doctor Core module decides which checks to run and how to print or aggregate their results.

Source implementation: [OpenFrame OSS Library `checks.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/checks.rs).

## Purpose And Scope

Doctor Checks answers whether a host is ready for installation or normal client operation. Its checks cover:

- Required installation arguments.
- Administrator or root privileges.
- Directory and service configuration writability.
- Available disk capacity.
- DNS resolution and TCP reachability.
- TLS connectivity to the configured server.
- WebSocket upgrade reachability for the NATS-over-WebSocket path.
- Presence of a proxy configuration.
- Availability of the Windows Edge WebView2 Runtime.

The module is intentionally probe-oriented. It reports observed conditions and actionable hints, but it does not change permissions, install runtimes, modify proxy settings, or open firewall ports.

## Position In The Client Architecture

Doctor Checks is part of `openframe-client-core`, which is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The tenant repository packages the client application and its supporting services, while the library supplies the check implementations.

```mermaid
flowchart LR
    Cli["OpenFrame Client CLI"] --> Doctor["Doctor Core"]
    Doctor --> Checks["Doctor Checks"]
    Checks --> Args["Install Config Params"]
    Checks --> Permissions["Platform Permissions"]
    Checks --> Filesystem["Filesystem And Disks"]
    Checks --> Network["DNS TCP TLS WebSocket"]
    Checks --> Runtime["Windows WebView2 Registry"]
    Checks --> Results["Check Results"]
    Results --> Doctor
```

The related Doctor Core layer owns `CheckCategory`, `CheckResult`, `CheckStatus`, `DoctorReport`, and remediation metadata. Doctor Healing is a separate layer that can act on selected remediation results, such as a missing WebView2 Runtime. This document describes only the checks and their observations.

## Check Result Model

Every non-optional probe returns `CheckResult`. The checks use the following categories:

| Category | Checks | Typical meaning |
| --- | --- | --- |
| `Command` | `check_required_args` | Installation input is complete or incomplete. |
| `Admin` | `check_admin_privileges` | The process has the privileges needed for installation. |
| `Disk` | `check_dir_writable`, `check_disk_space`, `check_service_config_writable` | Required locations are writable and have enough free space. |
| `Network` | `check_dns_resolve`, `check_tcp_connect`, `check_tls_handshake`, `check_websocket_upgrade`, `check_proxy_env` | The configured service can be located and reached. |
| `Runtime` | `check_webview2_runtime` on Windows | The desktop chat runtime is available. |

The result severity is determined by the probe:

- **Pass** means the requested condition was observed.
- **Warn** means the check could not establish readiness, but the condition may be environmental or non-fatal.
- **Fail** means a required prerequisite is missing or a required endpoint is blocked.
- **Info** is used for advisory observations, such as detected proxy variables.
- **Optional result** means the function can return no result when the check does not apply, as with WebView2 on non-Windows systems or proxy detection when no proxy variables are set.

## Execution Flow

The checks are independent functions. Doctor Core can compose them into installation, authentication, or health-check flows without making the probes depend on one another.

```mermaid
flowchart TD
    Start["Doctor workflow starts"] --> Inputs["Read install parameters"]
    Inputs --> Required["Check required arguments"]
    Required --> Privileges["Check administrator privileges"]
    Privileges --> Storage["Check writable paths and disk space"]
    Storage --> Resolve["Resolve server host"]
    Resolve --> Tcp["Check TCP reachability"]
    Tcp --> Tls["Check HTTPS and TLS"]
    Tls --> WebSocket["Check WebSocket upgrade"]
    WebSocket --> Optional["Collect proxy and platform runtime observations"]
    Optional --> Report["Return CheckResult values"]
```

A failed or warned check does not cause the module to panic. Errors are converted into result messages so the caller can present a complete diagnostic report.

## Command And Privilege Checks

### Required Installation Arguments

`check_required_args(params: &InstallConfigParams) -> CheckResult` validates the three required installation values:

- `server_url`, reported as `--serverUrl`.
- `initial_key`, reported as `--initialKey`.
- `org_id`, reported as `--orgId`.

A value is considered missing when it is absent or contains only whitespace. The pass message confirms that all required arguments were supplied. The failure message lists every missing option and includes the expected `openframe-client install` command shape.

This check validates presence only. It does not validate URL syntax, key format, organization identifier format, or server availability; those concerns are handled by the network checks and later installation processing.

### Administrator Privileges

`check_admin_privileges() -> CheckResult` delegates privilege detection to the platform permission utility. It passes when the current process is administrative.

When the check fails, the remediation hint is platform-specific:

- On Windows, the user is told to run the installer as Administrator.
- On other platforms, the user is directed to run the install command with `sudo`.

The check does not attempt elevation itself.

## Filesystem And Disk Checks

### Writable Directory Probe

`check_dir_writable(path: &Path, label: &str) -> CheckResult` verifies that a target location can accept a file write.

Its behavior is:

1. Use the target path when it exists.
2. If it does not exist, walk its ancestors and select the first existing parent.
3. Fail if no accessible ancestor exists.
4. Write a temporary `.openframe_write_test` file.
5. Remove the temporary file after a successful write.
6. Return a disk pass or failure result.

The probe checks effective write access rather than merely inspecting permission bits. A failure message points to directory permissions, while a missing path message indicates that neither the target nor an ancestor could be used.

Because the temporary filename is fixed, concurrent invocations targeting the same directory may contend for the same probe file. The implementation ignores cleanup errors after a successful write.

### Disk Capacity

`check_disk_space(path: &Path, min_mb: u64) -> CheckResult` uses `sysinfo::Disks` to locate the mounted disk associated with the supplied path. When multiple mount points match the path prefix, it chooses the longest matching mount point.

The available capacity is converted to megabytes and compared with `min_mb`:

- At or above the threshold: pass, with free space displayed in gigabytes.
- Below the threshold: fail, with the available and recommended megabytes.
- No matching disk: fail because free space could not be determined.

The path-to-mount lookup is based on string prefixes. Callers should therefore provide a path that maps cleanly to the host's mount-point representation.

### Service Configuration Directory

`check_service_config_writable() -> CheckResult` selects the platform's service configuration directory and delegates to `check_dir_writable`:

| Platform | Directory used by the check |
| --- | --- |
| macOS | `/Library/LaunchDaemons` |
| Linux | `/etc/systemd/system` |
| Windows | The client installation directory followed by `bin` |

The Windows path is obtained through the platform directory abstraction. This keeps the check aligned with the actual installation location rather than hard-coding a Windows drive or directory.

## Network Checks

Network checks normalize the configured server address in a deliberately lightweight way. `strip_scheme` removes a leading `https://` or `http://`; hostnames without a port default to port `443` for DNS and TCP checks. HTTPS checks use `ensure_https`, which adds `https://` when no scheme is present.

```mermaid
sequenceDiagram
    participant Doctor as Doctor Core
    participant Checks as Doctor Checks
    participant DNS as DNS Resolver
    participant TCP as TCP Stack
    participant Server as OpenFrame Gateway

    Doctor->>Checks: check_dns_resolve(server_url)
    Checks->>DNS: Resolve host and port 443
    DNS-->>Checks: Address list or resolution error
    Doctor->>Checks: check_tcp_connect(server_url)
    Checks->>TCP: Connect with five second timeout
    TCP-->>Checks: Connection result
    Doctor->>Checks: check_tls_handshake(server_url, machine_id)
    Checks->>Server: HTTPS GET with ten second timeout
    Server-->>Checks: Response or TLS/connect error
    Doctor->>Checks: check_websocket_upgrade(server_url, machine_id)
    Checks->>Server: GET /ws/nats with upgrade headers
    Server-->>Checks: HTTP status or connection error
```

### DNS Resolution

`check_dns_resolve(server_url: &str) -> CheckResult` removes the URL scheme, adds `:443` when no port is present, and calls Rust's `ToSocketAddrs` resolution path.

A successful resolution requires at least one returned address. The result is a network pass. Resolution errors become a network failure with guidance to check DNS settings or the server URL.

This check does not connect to the server and does not prove that the returned address is reachable.

### TCP Connectivity

`check_tcp_connect(server_url: &str) -> CheckResult` resolves the normalized host and attempts each returned address with `TcpStream::connect_timeout` using a five-second timeout.

- Any successful address produces a network pass.
- If addresses resolve but all connections fail, the check returns a network warning.
- If address resolution fails, the check also returns a warning rather than a failure.

The warning advises checking outbound firewall access to the selected port. This severity allows later TLS and WebSocket checks to provide more specific diagnostics.

### TLS Handshake

`check_tls_handshake(server_url: &str, machine_id: Option<&str>) -> CheckResult` creates a `reqwest` client with a ten-second timeout and sends an HTTPS GET request to the configured URL.

If a machine identifier is available, the request includes the `MACHINE_ID_HEADER` header. The gateway's firewall may drop requests without this header, so this detail is important when interpreting a probe result.

The check passes when `reqwest` receives any response. A connection-class error produces a warning that mentions possible corporate proxy or certificate-authority configuration. Other request failures produce a warning that the server may not be running.

The probe establishes that an HTTPS request can be made; it does not authenticate the client or validate an application-level response body.

### WebSocket Upgrade

`check_websocket_upgrade(server_url: &str, machine_id: Option<&str>) -> CheckResult` targets the `/ws/nats` path and sends an HTTP request containing WebSocket upgrade headers:

- `Upgrade: websocket`
- `Connection: Upgrade`
- `Sec-WebSocket-Version: 13`
- A fixed `Sec-WebSocket-Key`

The same optional machine identifier header is applied as in the TLS check. The response is interpreted as follows:

| Response | Result |
| --- | --- |
| `101`, `400`, `401`, `403`, or `426` | Pass, because the endpoint is reachable and responded to the upgrade probe. |
| Any other HTTP status | Warning, because a proxy or endpoint returned an unexpected response. |
| Connection error | Failure, because a proxy or firewall appears to block the WebSocket path. |

A `401` or `403` is intentionally considered a pass: this unauthenticated probe is testing path and upgrade reachability, not authorization. The function sends a normal `reqwest` request with upgrade headers; it does not create a sustained WebSocket session.

### Proxy Environment Detection

`check_proxy_env() -> Option<CheckResult>` looks for these environment variables:

- `HTTP_PROXY`
- `HTTPS_PROXY`
- `http_proxy`
- `https_proxy`

If one or more are present, it returns an informational network result listing the detected variable names. It does not expose their values, validate the proxy URLs, or change client behavior. If none are present, it returns `None` so the caller can omit the advisory result.

## Windows Runtime Check

`check_webview2_runtime() -> Option<CheckResult>` is compiled with platform-specific behavior:

- On Windows, it examines the EdgeUpdate registry entries for the WebView2 client and returns a runtime result.
- On non-Windows platforms, it returns `None` because WebView2 is not required by those platform builds.

On Windows, the check looks in both the machine and current-user registry hives, and checks both the standard and WOW6432Node client paths. It reads the `pv` value and ignores empty values and `0.0.0.0`.

The result precedence is:

1. Machine-wide WebView2 found: pass.
2. Only per-user WebView2 found: warning with `InstallWebview2` remediation.
3. No WebView2 found: warning with `InstallWebview2` remediation.

The warning explains that the Tauri chat window requires WebView2 and that a per-user installation may not be available to other accounts or verifiable by the agent. The missing-runtime message points to Microsoft's Evergreen WebView2 Runtime documentation. Doctor Checks only reports the remediation; the separate Doctor Healing WebView2 component is responsible for installation behavior.

## Dependency Boundaries

```mermaid
flowchart TD
    Params["InstallConfigParams"] --> Required["Required argument check"]
    Permissions["Platform permission utilities"] --> Admin["Admin privilege check"]
    Paths["Platform directories"] --> ServiceDir["Service config directory"]
    ServiceDir --> Writable["Writable directory check"]
    Sysinfo["sysinfo Disks"] --> Space["Disk space check"]
    Resolver["ToSocketAddrs"] --> DNSCheck["DNS check"]
    TcpStack["TcpStream"] --> TcpCheck["TCP check"]
    Http["reqwest Client"] --> TlsCheck["TLS check"]
    Http --> WsCheck["WebSocket upgrade check"]
    MachineId["MACHINE_ID_HEADER"] --> TlsCheck
    MachineId --> WsCheck
    Registry["Windows EdgeUpdate registry"] --> Webview["WebView2 check"]
    Required --> Result["CheckResult"]
    Admin --> Result
    Writable --> Result
    Space --> Result
    DNSCheck --> Result
    TcpCheck --> Result
    TlsCheck --> Result
    WsCheck --> Result
    Webview --> Result
```

The module depends on abstractions and standard platform facilities rather than higher-level client services. In particular, it does not depend on authentication clients, registration clients, NATS publishers, or the installation service to perform its probes.

## Operational Interpretation

When diagnosing an installation or client startup problem, interpret results in progression:

1. **Command failure** means the invocation cannot be evaluated until required values are supplied.
2. **Admin failure** means installation may not be able to create services or write protected locations.
3. **Disk failure** means the target or service configuration location is unavailable, unwritable, or too full.
4. **DNS failure** indicates the configured host cannot be resolved.
5. **TCP warning** indicates that DNS may work but outbound access is blocked or unavailable.
6. **TLS warning** narrows the issue to HTTPS connectivity, certificate trust, proxy behavior, or server availability.
7. **WebSocket failure** specifically indicates that the `/ws/nats` path cannot be reached through the network path or proxy.
8. **WebView2 warning** is Windows-specific and affects the desktop chat window rather than the general network path.
9. **Proxy info** is advisory and should be correlated with TLS or WebSocket warnings rather than treated as a failure by itself.

The checks are designed to produce useful partial reports. A network failure in one probe should not prevent the caller from running the remaining independent checks.

## Security And Privacy Considerations

- Proxy values are not included in the informational result; only variable names are listed.
- The TLS and WebSocket probes may include the machine identifier header when supplied because the gateway may require it for routing or firewall admission.
- The WebSocket probe is unauthenticated and is used only to test reachability; accepted `401` and `403` responses do not grant access.
- The writable-directory check creates a short-lived file named `.openframe_write_test` and removes it after a successful write.
- The WebView2 check reads only the specific EdgeUpdate registry client locations needed to identify the runtime version.
- Error messages contain server host information and filesystem paths so operators can act on the result. Callers should apply their normal logging and report-sanitization policies when exporting diagnostic output.

## Limitations And Edge Cases

- URL parsing is intentionally simple. The checks remove only leading HTTP schemes and use basic host-and-port construction; callers should provide a conventional server URL.
- TCP connectivity does not prove TLS trust, HTTP routing, authentication, or WebSocket support.
- TLS success means a response was obtained, not that the response represented a successful application request.
- WebSocket support is inferred from a small accepted set of HTTP statuses rather than a fully negotiated WebSocket session.
- Disk matching uses mount-point string prefixes, which can be sensitive to path representation.
- A missing target directory is considered writable when an existing ancestor accepts the probe file; this validates the ability to create the target beneath that ancestor, not the final directory's future ownership or mode.
- WebView2 detection is compiled out on non-Windows platforms.
- Proxy detection reports environment presence only. It does not determine whether `reqwest` actually used or successfully connected through the proxy.

## Public API Summary

| Function | Return type | Responsibility |
| --- | --- | --- |
| `check_required_args` | `CheckResult` | Validate required install arguments. |
| `check_admin_privileges` | `CheckResult` | Verify administrative privileges. |
| `check_dir_writable` | `CheckResult` | Perform a write-and-remove probe in a target or existing ancestor directory. |
| `check_disk_space` | `CheckResult` | Compare mounted-disk free space with a minimum threshold. |
| `check_service_config_writable` | `CheckResult` | Check the platform service configuration location. |
| `check_dns_resolve` | `CheckResult` | Resolve the configured host. |
| `check_tcp_connect` | `CheckResult` | Attempt timed TCP connections to resolved addresses. |
| `check_tls_handshake` | `async CheckResult` | Send a timed HTTPS request, optionally with a machine identifier. |
| `check_websocket_upgrade` | `async CheckResult` | Probe the `/ws/nats` WebSocket upgrade path. |
| `check_webview2_runtime` | `Option<CheckResult>` | Detect Windows WebView2, or return no result when not applicable. |
| `check_proxy_env` | `Option<CheckResult>` | Report configured proxy environment variables. |

All implementation details and exact messages should be verified against the source implementation linked above when changing the diagnostic contract. Changes to result categories, severity, URL normalization, accepted WebSocket statuses, or platform paths can affect installation guidance and automated doctor reporting.
