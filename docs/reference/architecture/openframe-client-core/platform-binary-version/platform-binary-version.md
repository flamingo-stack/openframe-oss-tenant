# Platform Binary Version

The Platform Binary Version module provides the OpenFrame client with a bounded, defensive way to discover the version reported by an installed client binary. Its public operation, `reported_version`, prepares the executable, invokes it with `--version`, validates the process result, and converts the first non-empty output line into a semantic version.

The implementation runs in the upstream OpenFrame OSS Library's Rust client code and is assembled into this repository's OpenFrame client runtime through the `openframe_agent_lib` Cargo dependency. The source for the implementation is [binary_version.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_version.rs).

## Module Role

Platform Binary Version is a small infrastructure boundary between the OpenFrame client and a locally installed executable. It does not infer a version from a filename, configuration file, or package manager. Instead, it treats the binary's own `--version` response as the authoritative runtime report and returns a parsed `semver::Version` only when the complete probe succeeds.

The module is designed for update and reconciliation paths that need to identify the version of a binary on disk. Its failure contract is intentionally simple: every inability to establish a valid client version produces `None`, while warnings retain diagnostic context in the client logs.

## Architecture Overview

```mermaid
flowchart LR
    Caller["Client version consumer"] -->|"reported_version(binary, limit)"| Probe["Platform Binary Version"]
    Probe --> Permissions["Executable permissions"]
    Probe -->|"Windows only"| Unlock["Executable unlock wait"]
    Probe --> Process["Child process: --version"]
    Process --> Output["Standard output"]
    Output --> Parser["Client name and semantic version parser"]
    Parser --> Result["Option<Version>"]
    Probe --> Logs["Tracing warnings"]
```

The module has one public entry point and one private parsing helper:

- `reported_version` coordinates preparation, process execution, timeout enforcement, exit-status validation, output parsing, and warning emission.
- `parse_reported_version` recognizes the output format emitted by the client command-line framework: `openframe-client <version>`.

The implementation depends on adjacent platform and utility capabilities supplied by the same upstream client library:

- `set_executable_permissions` makes the target executable before invocation.
- On Windows, `wait_until_executable_unlocked` avoids starting a freshly written executable while another process still holds it.
- `version_comparator::parse_version` converts the version token into a semantic version.
- Tokio supplies asynchronous process execution and timeout handling.
- `tracing::warn` records non-fatal probe failures.

## Public API

### `reported_version`

```rust
pub async fn reported_version(binary: &Path, limit: Duration) -> Option<Version>
```

| Input | Meaning |
| --- | --- |
| `binary` | Path to the executable whose version should be queried. |
| `limit` | Maximum duration allowed for the `--version` process operation. |

The function returns:

- `Some(Version)` when the executable can be prepared and run, exits successfully, writes a recognizable client version, and that version parses successfully.
- `None` when preparation fails, the process cannot be started, the process exceeds the supplied limit, exits unsuccessfully, produces invalid UTF-8-free-but-unrecognized output, prints a different program name, or reports an invalid semantic version.

The output bytes are decoded with `String::from_utf8_lossy`, so malformed UTF-8 does not panic the probe. It can still prevent successful recognition if the resulting text does not contain the expected client version line.

## Version Probe Flow

```mermaid
flowchart TD
    Start["Receive binary path and time limit"] --> Permissions["Set executable permissions"]
    Permissions --> PermissionCheck{{"Permissions succeeded?"}}
    PermissionCheck -->|"No"| NonePermission["Warn and return None"]
    PermissionCheck -->|"Yes"| PlatformCheck{{"Running on Windows?"}}
    PlatformCheck -->|"Yes"| Unlock["Wait for executable unlock"]
    PlatformCheck -->|"No"| Build["Build child command"]
    Unlock --> Build
    Build --> Run["Run binary with --version"]
    Run --> TimeoutCheck{{"Completed within limit?"}}
    TimeoutCheck -->|"No"| NoneTimeout["Warn and return None"]
    TimeoutCheck -->|"Process error"| NoneStart["Warn and return None"]
    TimeoutCheck -->|"Yes"| StatusCheck{{"Exit status succeeded?"}}
    StatusCheck -->|"No"| NoneStatus["Warn and return None"]
    StatusCheck -->|"Yes"| Parse["Parse first non-empty output line"]
    Parse --> FormatCheck{{"Name is openframe-client and version parses?"}}
    FormatCheck -->|"No"| NoneFormat["Warn and return None"]
    FormatCheck -->|"Yes"| Success["Return Some(Version)"]
```

### Preparation

Before constructing the child process, `reported_version` calls `set_executable_permissions`. This makes permission repair part of the version probe rather than assuming that an update or installation path has already configured the file correctly. A preparation error is logged with the binary path and returned as `None`.

On Windows, the function then waits for the executable to become available. The wait uses `EXEC_UNLOCK_WAIT_SECS` from the client configuration's service-stop support. This protects the probe from racing with antivirus scanning or another process that still holds a newly written executable.

### Process Construction

The child process is created from the supplied path and receives one argument, `--version`. Standard input is disconnected with `Stdio::null`, and `kill_on_drop(true)` ensures that the child is not left running if the asynchronous command future is dropped.

On Windows, the process receives the `CREATE_NO_WINDOW` creation flag. Version discovery therefore does not open a visible console window when the client runs in a graphical or service context.

### Timeout And Exit Handling

The command's `output` future is wrapped in Tokio's `timeout` using the caller-provided `limit`.

- A successful command execution yields the process status and captured standard output.
- A process creation or collection error is logged and returns `None`.
- A timeout is logged with the configured duration and returns `None`.
- A non-success exit status is logged with the status and trimmed output and returns `None`.

The timeout is an operational safeguard: an unresponsive executable cannot block the caller indefinitely. Because the command is configured with `kill_on_drop(true)`, dropping the timed-out process future also requests cleanup of the child process.

## Output Parsing Contract

The private parser reads only standard output. It trims each line, selects the first non-empty line, and splits that line at the first whitespace boundary. The expected shape is:

```text
openframe-client <semantic-version>
```

The executable name must be exactly `openframe-client`. This exact-name check prevents a related binary from being accepted accidentally. In particular, the implementation rejects the historical `openframe-agent-lib` name, which could otherwise look like a valid version report but does not identify the client binary.

The version token is passed to `version_comparator::parse_version`. Consequently, the parser does not return a version merely because the token is present; it must also satisfy the shared semantic-version parsing rules.

Only the first non-empty line is considered. Additional lines, diagnostic text, or version-like values later in the output do not change the result. If there is no non-empty line, the executable name is not `openframe-client`, or semantic-version parsing fails, the function logs a warning and returns `None`.

## Failure Semantics

| Failure condition | Behavior |
| --- | --- |
| Target permissions cannot be set | Warn, return `None`, do not start the process. |
| Windows executable remains temporarily locked | Wait using the configured unlock interval, then continue with the probe. |
| Process cannot be spawned or output cannot be collected | Warn, return `None`. |
| Process does not finish before `limit` | Warn, return `None`. |
| Process exits unsuccessfully | Warn with status and trimmed output, return `None`. |
| Standard output has no non-empty line | Warn, return `None`. |
| First line names another binary | Warn, return `None`. |
| Version token is not accepted by the shared parser | Warn, return `None`. |

This uniform failure result lets callers treat an unavailable or untrustworthy version as an unknown version. Callers should not interpret `None` as proof that the binary is absent: the file may exist but be non-executable, locked, unresponsive, incorrectly named, or incompatible with the expected output contract.

## Platform Behavior

### Unix-Like Systems

The common path sets executable permissions, constructs the command, disables standard input, and runs the binary without a platform-specific creation flag. Output is captured asynchronously and evaluated against the common parsing contract.

### Windows

The Windows path adds two safeguards:

1. It waits for the executable to be unlocked after permission preparation, reducing races with freshly written update binaries and file scanners.
2. It sets `CREATE_NO_WINDOW`, avoiding a console window for the short-lived version process.

The result type and parsing rules remain the same across platforms, which keeps version reconciliation independent of the host operating system.

## Integration With Client Lifecycle

Platform Binary Version belongs to the OpenFrame OSS Library's `openframe-client` platform layer. In this repository, that library is consumed as the `openframe_agent_lib` Cargo artifact, pinned by the repository ecosystem metadata at version `v0.0.5`.

The module is especially relevant at boundaries where a binary may have just been installed, replaced, or restarted. A caller can use the returned version to reconcile persisted client information or validate an update result, while the module itself remains narrowly focused on probing the executable. File replacement, update staging, service orchestration, and persisted client metadata are separate concerns and are not performed by `reported_version`.

```mermaid
sequenceDiagram
    participant Consumer as Client lifecycle consumer
    participant Probe as Platform Binary Version
    participant File as Local executable
    participant Child as Version process
    Consumer->>Probe: Request version with path and limit
    Probe->>File: Ensure executable permissions
    Probe->>File: Wait for unlock on Windows
    Probe->>Child: Start path with --version
    Child-->>Probe: Exit status and stdout
    Probe->>Probe: Validate status and parse first line
    Probe-->>Consumer: Some(Version) or None
```

## Operational Considerations

- **Use a finite limit.** The API requires a `Duration`; callers should choose a limit appropriate for a local executable while preserving responsiveness.
- **Treat `None` as unknown.** The function intentionally collapses several failure modes into one return value and emits warnings for diagnosis.
- **Keep the output contract stable.** Changing the binary's displayed name or moving the version to a later output line makes the probe fail, even if the executable itself runs correctly.
- **Prefer standard output for the version line.** The implementation does not parse standard error.
- **Avoid side effects in the version command.** The child receives no input and is expected to terminate promptly after reporting its version.
- **Account for replacement races.** Update code should allow the platform probe's permission and unlock preparation to complement, rather than duplicate, executable replacement safeguards.

## Source And Ownership

Platform Binary Version is implemented by the upstream OpenFrame OSS Library rather than by a local application module in this repository. The source file, including its tests referenced by the Rust module, is available at [binary_version.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_version.rs). Changes to parsing, timeout behavior, or platform process configuration should therefore be reviewed as changes to the shared client library contract consumed by OpenFrame OSS Tenant.
