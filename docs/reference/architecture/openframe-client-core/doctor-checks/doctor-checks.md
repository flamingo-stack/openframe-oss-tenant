# Doctor Checks

Doctor Checks is the diagnostic check layer for the OpenFrame client. It evaluates installation prerequisites, local permissions and storage, network reachability, proxy configuration, and the Windows WebView2 runtime. Each applicable check returns a `CheckResult`, allowing the broader Doctor workflow to present a consistent report with pass, warning, failure, informational, and remediation outcomes.

The implementation is supplied by the OpenFrame OSS Library artifact `openframe_agent_lib` and runs as part of this repository's OpenFrame client. The source file is [`checks.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/doctor/checks.rs).

## Purpose And Scope

Doctor Checks provides small, focused probes rather than a single monolithic diagnostic operation. The checks are designed to answer four operational questions:

1. **Can the requested installation proceed?** Required arguments, administrator privileges, service configuration access, and writable directories are examined.
2. **Can the host store and run the client?** Disk availability and write access are verified.
3. **Can the client reach the OpenFrame server?** DNS, TCP, TLS, and WebSocket upgrade behavior are tested.
4. **Are platform prerequisites visible?** Proxy environment variables and, on Windows, the Edge WebView2 Runtime are detected.

The module does not perform authentication, registration, healing, or installation itself. Those responsibilities belong to the surrounding Doctor, authentication, registration, configuration, and healing components in the OpenFrame client module tree.

## Architecture Overview

Doctor Checks is a leaf diagnostic module. It consumes installation parameters, platform permission helpers, operating-system services, and network libraries, then emits normalized results consumed by the Doctor orchestration layer.

```mermaid
flowchart TD
    DoctorCore["Doctor Core"] --> Checks["Doctor Checks"]
    Checks --> InstallParams["Installation Configuration Parameters"]
    Checks --> Permissions["Platform Permission Utilities"]
    Checks --> Filesystem["Filesystem And Disk APIs"]
    Checks --> Resolver["DNS And Socket Resolver"]
    Checks --> Http["HTTP Client"]
    Checks --> Registry["Windows Registry"]
    Checks --> Results["Check Result"]
    Results --> Report["Doctor Report"]
```

The module is part of the Rust client supplied by the OpenFrame OSS Library. The repository consumes the corresponding client library artifact at the version recorded for this service, while the implementation and source ownership remain in the linked library file.

## Check Categories

Every result is assigned one of the categories exposed by Doctor Core:

| Category | Checks | Operational concern |
| --- | --- | --- |
| `Command` | Required arguments | Whether the install command contains the required values |
| `Admin` | Administrator privileges | Whether the process has sufficient elevation |
| `Disk` | Writable directories, disk space, service configuration | Whether local paths can be written and have enough capacity |
| `Network` | DNS, TCP, TLS, WebSocket, proxy detection | Whether the client can reach and communicate with the server |
| `Runtime` | WebView2 on Windows | Whether the chat-window runtime is available |

The checks use the result constructors supplied by Doctor Core, including pass, fail, warn, and info outcomes. `check_webview2_runtime` may also attach a remediation requesting WebView2 installation.

## Installation And Host Checks

### Required Arguments

`check_required_args` accepts `InstallConfigParams` and validates three values:

- `server_url`, exposed to users as `--serverUrl`
- `initial_key`, exposed as `--initialKey`
- `org_id`, exposed as `--orgId`

A value is considered missing when it is absent or contains only whitespace. The check passes when all three values are present. Otherwise it returns a command failure listing the missing arguments and shows the expected install command shape.

This check validates presence only. It does not validate URL syntax, key authenticity, organization existence, or server availability; those concerns are covered by later checks or by installation and authentication services.

### Administrator Privileges

`check_admin_privileges` delegates elevation detection to `PermissionUtils::is_admin`. A successful test returns an administrative pass. A failed test returns a platform-specific remediation hint:

- Windows users are directed to run the installer as Administrator.
- Unix-like users are directed to run the install command with `sudo`.

The check does not attempt to elevate the current process. It reports the missing capability so the caller can stop or ask the operator to restart the command with appropriate privileges.

### Writable Directory Checks

`check_dir_writable` verifies that a target path can be written to without requiring the target directory to already exist. Its behavior is:

1. Use the target path if it exists.
2. Otherwise walk ancestors until it finds an existing directory.
3. Fail if no accessible ancestor exists.
4. Write a temporary `.openframe_write_test` file.
5. Remove the probe after a successful write.
6. Return a disk pass or failure with a permissions-oriented diagnostic.

The probe is intentionally small and temporary. A successful result proves that the selected directory or an existing parent accepted a write at check time; it does not guarantee that later operations will have sufficient quota, unchanged permissions, or exclusive access.

### Service Configuration Directory

`check_service_config_writable` selects the platform-specific service configuration directory and delegates to `check_dir_writable`:

| Platform | Directory checked |
| --- | --- |
| macOS | `/Library/LaunchDaemons` |
| Linux | `/etc/systemd/system` |
| Windows | The client installation directory's `bin` child |

This check is important for installation and service-management flows because the client may need to create or update service configuration artifacts.

### Disk Space

`check_disk_space` uses `sysinfo::Disks` to find the longest matching mounted path for the supplied location. It compares available space, converted to megabytes, with the caller-provided `min_mb` threshold.

- At or above the threshold, it returns a disk pass and reports free space in gigabytes.
- Below the threshold, it returns a disk failure and reports both the available and recommended amounts.
- If no matching disk can be identified, it returns a disk failure explaining that available space could not be determined.

Matching the longest mount point helps select the most specific filesystem when mount points overlap. The check measures available space at diagnostic time and does not reserve capacity for the installation.

## Network Checks

Network checks deliberately progress from inexpensive reachability tests to protocol-level probes. This makes failures easier to interpret: name resolution, transport reachability, TLS, and WebSocket upgrade are reported separately.

```mermaid
flowchart LR
    ServerUrl["Server URL"] --> Dns["DNS Resolution"]
    Dns --> Tcp["TCP Connection"]
    Tcp --> Tls["TLS Handshake"]
    Tls --> WebSocket["WebSocket Upgrade"]
    WebSocket --> NetworkResult["Network Check Result"]
    MachineId["Optional Machine ID"] --> Tls
    MachineId --> WebSocket
```

### URL Normalization

The checks use small internal helpers:

- `strip_scheme` removes an `https://` or `http://` prefix for host and diagnostic formatting.
- `strip_port` removes the suffix after the first colon for display purposes.
- `ensure_https` preserves an explicit scheme and otherwise prefixes the URL with `https://`.

The helpers are formatting and request-construction utilities. They do not perform complete URL validation. In particular, callers should provide a server value in the format expected by the client configuration layer.

### DNS Resolution

`check_dns_resolve` removes the URL scheme and adds port `443` when the remaining value does not contain a colon. It then calls `ToSocketAddrs` and passes when at least one address is returned.

A failure reports the host and recommends checking DNS settings or the server URL. DNS failure is a hard failure because subsequent network checks cannot reliably identify a destination.

### TCP Connectivity

`check_tcp_connect` resolves the same host-and-port representation used by the DNS check, then attempts each returned address with a five-second connection timeout.

- If any address connects, the check passes.
- If addresses resolve but none accepts a connection, the check warns about firewall or outbound-port access.
- If address resolution fails, the check warns that the host cannot be resolved for the TCP probe.

TCP problems are warnings rather than failures because an environment may intentionally restrict direct transport while still supporting access through a proxy or a different network path.

### TLS Handshake

`check_tls_handshake` normalizes the server URL to HTTPS and creates a `reqwest` client with a ten-second timeout. It sends a GET request and, when supplied, adds the machine identifier using the `MACHINE_ID_HEADER` header.

The response status is not interpreted as an application-level success condition. A response means the TLS connection was established, so any response received by the request is treated as a successful handshake. Connection errors produce warnings that distinguish likely certificate or corporate-proxy issues from general server connectivity problems.

The machine identifier is included because the platform firewall can drop requests that do not carry this header. This makes the probe representative of the client's actual gateway path rather than a generic HTTPS test.

### WebSocket Upgrade

`check_websocket_upgrade` probes the `/ws/nats` path using HTTPS and sends an HTTP WebSocket upgrade request. It includes:

- `Upgrade: websocket`
- `Connection: Upgrade`
- `Sec-WebSocket-Version: 13`
- A fixed `Sec-WebSocket-Key`
- The optional machine identifier header

The check treats status `101`, `400`, `401`, `403`, and `426` as evidence that the endpoint is reachable and understood the upgrade request sufficiently to respond. Authentication is intentionally omitted; even an authorization response proves that the route is reachable.

Unexpected HTTP statuses produce a warning. Connection errors produce a failure because they indicate that a proxy, firewall, or intermediary blocked the WebSocket path. This distinction is useful because ordinary HTTPS access can work while WebSocket forwarding remains disabled.

## Runtime And Environment Checks

### WebView2 Runtime

`check_webview2_runtime` is compiled only for Windows and returns an optional result. On non-Windows platforms it returns `None`, indicating that the check is not applicable rather than successful or failed.

On Windows, the check reads the EdgeUpdate client version value `pv` from the WebView2 client registry key. It checks both the 32-bit-on-64-bit path and the standard path in each of these hives:

- `HKEY_LOCAL_MACHINE`
- `HKEY_CURRENT_USER`

The outcomes are:

| Detection result | Outcome |
| --- | --- |
| Machine-wide version found | Runtime pass |
| Only per-user version found | Runtime warning with install remediation |
| No valid version found | Runtime warning with install remediation |

Empty values and `0.0.0.0` are ignored. A per-user installation is reported as insufficient because the OpenFrame agent cannot verify that it is available to other accounts. A missing installation includes the Microsoft WebView2 Evergreen Runtime vendor URL in the diagnostic message.

### Proxy Environment Detection

`check_proxy_env` looks for these environment variables:

- `HTTP_PROXY`
- `HTTPS_PROXY`
- `http_proxy`
- `https_proxy`

If none are present, it returns `None`. If one or more are present, it returns an informational network result naming the detected variables. It does not expose proxy values, modify the environment, or test whether the proxy is reachable.

Returning `None` for no proxy and for non-Windows WebView2 keeps optional checks distinguishable from checks that ran and passed.

## Result And Control Flow

The module returns three forms of result behavior:

1. **Required result:** Most checks always return `CheckResult`, including checks that fail. This lets Doctor Core count and print their outcomes consistently.
2. **Optional result:** Proxy detection and WebView2 detection may return `None` when the check is not applicable or has no notable condition.
3. **Asynchronous result:** TLS and WebSocket checks are `async` because they use asynchronous HTTP requests.

```mermaid
sequenceDiagram
    participant Caller
    participant Checks
    participant Platform
    participant Network
    participant Doctor
    Caller->>Checks: Run local or network check
    Checks->>Platform: Read permissions, paths, or registry
    Checks->>Network: Resolve, connect, or send HTTP probe
    Platform-->>Checks: Local observation
    Network-->>Checks: Network observation
    Checks-->>Doctor: CheckResult or optional result
    Doctor-->>Caller: Report status and remediation
```

The checks do not aggregate results themselves. Aggregation, failure counting, warning counting, printing, and selection of preinstall or healthcheck flows are responsibilities of Doctor Core's report and orchestration functions.

## Failure Interpretation

| Symptom | Likely meaning | Suggested operator action |
| --- | --- | --- |
| Missing command arguments | Installation input is incomplete | Supply `--serverUrl`, `--initialKey`, and `--orgId` |
| Admin failure | The process lacks required elevation | Re-run with the platform's administrative mechanism |
| Write failure | Target directory or an existing parent is not writable | Correct permissions or choose a permitted installation location |
| Low disk space | The selected filesystem is below the requested threshold | Free space before continuing |
| DNS failure | The server host cannot be resolved | Verify the URL and host DNS configuration |
| TCP warning | The host resolves but the port is unreachable | Check firewall and outbound port policy |
| TLS warning | TLS or server connection could not be established | Check certificates, proxy CA trust, and server availability |
| WebSocket failure | The `/ws/nats` route is blocked | Configure the intermediary to permit WebSocket upgrades |
| WebView2 warning | Windows chat runtime is missing or only per-user | Install or repair a machine-wide WebView2 Runtime |
| Proxy info result | Proxy-related environment variables are configured | Confirm that the proxy supports the client's HTTPS and WebSocket traffic |

## Security And Operational Considerations

- The required-argument check reports which values are missing but does not echo supplied secrets such as the initial key.
- Proxy detection reports variable names rather than proxy values, reducing accidental exposure in diagnostic output.
- TLS and WebSocket probes may send the machine identifier header. Callers should treat that identifier as diagnostic identity data and use the same handling rules as normal client requests.
- The writable-directory probe creates a predictable temporary filename, `.openframe_write_test`. The implementation removes it after a successful probe, but a pre-existing file or concurrent process can affect the result.
- WebSocket probing intentionally does not authenticate. HTTP authorization responses are considered useful reachability evidence, not proof that the client is authorized for normal operation.
- Network timeouts are bounded at five seconds for TCP and ten seconds for HTTP-based probes so diagnostics do not wait indefinitely on unavailable infrastructure.

## Integration Boundaries

Doctor Checks is most closely related to these module-tree areas:

- **Doctor Core:** Defines `CheckCategory`, `CheckResult`, report aggregation, status counting, printing, and the flows that invoke diagnostics.
- **Configuration Core and Installation Initial Configuration Service:** Supply installation values, including `InstallConfigParams`.
- **Platform Permissions:** Provides administrative-capability detection through `PermissionUtils`.
- **Platform Directories and Service Core:** Consume the local path and service configuration assumptions validated here.
- **Doctor Healing and WebView2 Healing:** Can act on remediation outcomes, especially the `InstallWebview2` remediation.
- **Authentication and Registration Clients:** Run after prerequisite checks when the host and server are ready for client enrollment.

These relationships describe the module's role in the supplied client architecture; the implementation in this file remains limited to observation and result construction.

## API Summary

| Function | Return type | Purpose |
| --- | --- | --- |
| `check_required_args` | `CheckResult` | Validate required installation arguments |
| `check_admin_privileges` | `CheckResult` | Verify administrative privileges |
| `check_dir_writable` | `CheckResult` | Probe write access to a path or existing ancestor |
| `check_disk_space` | `CheckResult` | Compare available space with a minimum threshold |
| `check_service_config_writable` | `CheckResult` | Probe the platform service configuration directory |
| `check_dns_resolve` | `CheckResult` | Resolve the configured server host |
| `check_tcp_connect` | `CheckResult` | Test TCP reachability with a five-second timeout |
| `check_tls_handshake` | `async CheckResult` | Test HTTPS connectivity and optional machine identity forwarding |
| `check_websocket_upgrade` | `async CheckResult` | Test reachability of the `/ws/nats` upgrade endpoint |
| `check_webview2_runtime` | `Option<CheckResult>` | Detect machine-wide or per-user WebView2 on Windows |
| `check_proxy_env` | `Option<CheckResult>` | Report configured HTTP proxy environment variables |

## Maintenance Guidance

When extending Doctor Checks:

1. Keep each probe focused on one observable prerequisite.
2. Assign the result to the most specific existing `CheckCategory`.
3. Prefer a diagnostic message that explains both the observed condition and the next operator action.
4. Avoid leaking credentials, proxy values, or other sensitive configuration into result text.
5. Preserve platform gating for platform-specific checks.
6. Use bounded timeouts for all network operations.
7. Decide explicitly whether a condition is a failure, warning, informational result, or not-applicable `None`.
8. Keep aggregation and remediation execution in Doctor Core and Doctor Healing rather than embedding those responsibilities in an individual check.
