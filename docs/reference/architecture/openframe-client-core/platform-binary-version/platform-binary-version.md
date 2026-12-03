# Platform Binary Version

## Overview

The Platform Binary Version module reports the semantic version of an OpenFrame client executable by launching the binary with the `--version` argument and validating its first non-empty output line. It is a small, asynchronous platform utility used by the OpenFrame client to verify or reconcile the version of a binary before it is treated as a runnable client artifact.

The implementation is supplied by the `openframe_agent_lib` client library in the OpenFrame OSS Library. In this repository, that library is consumed at version `v0.0.5` for the Rust client artifact. The source implementation is available in [binary_version.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_version.rs).

## Responsibilities

The module has one public operation:

- `reported_version(binary: &Path, limit: Duration) -> Option<Version>` runs the executable, applies the applicable permission and locking safeguards, enforces a caller-provided timeout, and returns a parsed `semver::Version` when the executable reports a valid OpenFrame client version.

The module deliberately returns `None` for operational and validation failures rather than exposing process, decoding, or parser errors to callers. Each failure path emits a warning containing enough context to diagnose the binary path and failure category.

## Position in the Client Architecture

Platform Binary Version belongs to the platform layer of `openframe-client-core`. It sits below higher-level client services that need to inspect an installed or newly staged executable, including client information reconciliation and update handling. The module does not persist version data, publish a message, or modify the binary contents.

```mermaid
flowchart LR
    UpdateService["Client Update Orchestration"] --> VersionService["Client Information Reconciliation"]
    VersionService --> BinaryVersion["Platform Binary Version"]
    BinaryVersion --> BinaryWriter["Binary Permission and Lock Helpers"]
    BinaryVersion --> Executable["OpenFrame Client Executable"]
    BinaryVersion --> Comparator["Version Comparator"]
    BinaryVersion --> Tokio["Tokio Process and Timeout Runtime"]
```

The surrounding update or reconciliation service supplies the executable path and time limit. Platform Binary Version owns only the observation step: it asks the executable to identify itself and converts the response into a semantic version.

## Component Structure

### Public Entry Point

`reported_version` is asynchronous and accepts two inputs:

| Input | Role |
| --- | --- |
| `binary: &Path` | Filesystem path to the executable whose version should be reported. |
| `limit: Duration` | Maximum time allowed for the `--version` process invocation. |

The result is `Some(Version)` only when all preconditions and validation checks succeed. Otherwise, the result is `None`.

### Internal Parsing Helper

The file contains a private `parse_reported_version` helper. It parses the first non-empty, trimmed output line and expects the line to have this shape:

```text
openframe-client <semantic-version>
```

The helper rejects output from other names, including the legacy `openframe-agent-lib` name, and delegates semantic-version parsing to `crate::utils::version_comparator::parse_version`.

### External Helpers and Runtime Facilities

| Dependency | Use |
| --- | --- |
| `set_executable_permissions` | Ensures the target can be executed before spawning it. |
| `wait_until_executable_unlocked` | On Windows, waits for a freshly written executable to become available after scanner or file-lock contention. |
| `version_comparator::parse_version` | Converts the reported version text into `semver::Version`. |
| `tokio::process::Command` | Spawns the executable asynchronously. |
| `tokio::time::timeout` | Bounds the process-output operation by the supplied duration. |
| `tracing::warn` | Records permission, process, timeout, exit-status, and parsing failures. |

## Execution Flow

The operation performs preparation, execution, status validation, and output parsing in that order.

```mermaid
flowchart TD
    Start["Caller Provides Binary and Time Limit"] --> Permissions["Set Executable Permissions"]
    Permissions --> PermissionCheck{{"Permissions Ready?"}}
    PermissionCheck -->|"No"| PermissionFailure["Warn and Return None"]
    PermissionCheck -->|"Yes"| WindowsGate["Windows Unlock Wait, When Applicable"]
    WindowsGate --> Spawn["Spawn Binary with --version"]
    Spawn --> TimedRun["Capture Process Output Within Limit"]
    TimedRun --> RunCheck{{"Process Completed?"}}
    RunCheck -->|"No, Error or Timeout"| RunFailure["Warn and Return None"]
    RunCheck -->|"Yes"| StatusCheck{{"Exit Status Successful?"}}
    StatusCheck -->|"No"| StatusFailure["Warn and Return None"]
    StatusCheck -->|"Yes"| Parse["Parse First Non-Empty Output Line"]
    Parse --> VersionCheck{{"OpenFrame Client Version?"}}
    VersionCheck -->|"No"| ParseFailure["Warn and Return None"]
    VersionCheck -->|"Yes"| Success["Return Some Version"]
```

## Process Invocation Semantics

Before launching the executable, the module:

1. Calls `set_executable_permissions` asynchronously.
2. Returns `None` if permissions cannot be applied.
3. On Windows, waits for the executable to be unlocked for the configured service-stop interval. This protects the start attempt after an update has written a replacement executable while security scanning may still hold the file.
4. Constructs a Tokio command for the supplied path and adds `--version`.
5. Disconnects standard input with `Stdio::null()` so the version probe cannot wait for interactive input.
6. Enables `kill_on_drop(true)`, ensuring the child is terminated if the command future is dropped.
7. On Windows, sets `CREATE_NO_WINDOW` so a version probe does not open a console window.

The process is run through `timeout(limit, cmd.output())`. The timeout covers the asynchronous command-output future. A timeout, spawn or collection error, or unsuccessful exit status produces `None`.

## Output Contract

Only standard output is used for version parsing. The implementation converts stdout with lossy UTF-8 decoding, so invalid UTF-8 does not itself cause a decoding error. It then:

1. Trims each line.
2. Selects the first non-empty line.
3. Splits that line at the first whitespace boundary.
4. Requires the command name to be exactly `openframe-client`.
5. Parses the remaining text using the shared version comparator.
6. Returns the resulting `semver::Version` only if parsing succeeds.

The parser does not search later lines for a valid client version. If the first non-empty line is absent, has another program name, or contains an invalid version, the result is `None`.

```mermaid
sequenceDiagram
    participant Caller
    participant Probe as Platform Binary Version
    participant Binary as OpenFrame Client Binary
    participant Parser as Version Comparator
    Caller->>Probe: reported_version(path, limit)
    Probe->>Binary: Execute --version
    Binary-->>Probe: Exit status and stdout
    Probe->>Parser: Parse first non-empty version token
    Parser-->>Probe: Semantic version or parse failure
    Probe-->>Caller: Some(Version) or None
```

## Failure Handling

| Failure condition | Behavior |
| --- | --- |
| Permissions cannot be applied | Logs the path and error, then returns `None`. |
| Binary cannot be spawned or output cannot be collected | Logs the process error, then returns `None`. |
| Binary exceeds `limit` | Logs the path and duration, then returns `None`. The timeout also prevents an indefinitely running probe. |
| Binary exits unsuccessfully | Logs the exit status and trimmed stdout, then returns `None`. |
| stdout is empty or contains no non-empty line | Logs that no client version was printed, then returns `None`. |
| First line is not prefixed by `openframe-client` | Rejects the output, including legacy `openframe-agent-lib` output, and returns `None`. |
| Version text is not accepted by the shared parser | Logs that no client version was printed, then returns `None`. |

This behavior makes the function safe for update and startup decision points: an untrusted, unavailable, stale, or malformed executable cannot be reported as a valid client version.

## Platform Considerations

### Windows

Windows has two additional safeguards:

- A file-unlock wait addresses the transition from a freshly written update executable to a runnable executable.
- The `CREATE_NO_WINDOW` creation flag prevents the short-lived probe from displaying a console window.

### Unix-Like Platforms

On Unix-like systems, the common permission preparation still runs, but the Windows-specific unlock wait and process creation flag are not compiled into the binary. The same command, timeout, exit-status, and output parsing rules apply.

## Integration With Version-Aware Services

The module is most useful when a caller needs to compare the version actually exposed by an executable with a version stored in client state or an update record. The probe itself does not perform that comparison. A typical integration is:

```mermaid
flowchart TD
    Candidate["Installed or Staged Binary"] --> Probe["reported_version"]
    Probe --> Result{{"Version Available?"}}
    Result -->|"No"| Recovery["Treat Candidate as Unverified"]
    Result -->|"Yes"| Compare["Compare With Client or Update State"]
    Compare --> Current["Record or Publish Confirmed Version"]
    Compare --> Mismatch["Continue Update or Reconciliation Handling"]
```

Consequently, callers should preserve the distinction between:

- `Some(version)`: the executable ran successfully and identified itself as `openframe-client` with a parseable semantic version.
- `None`: the executable could not be verified, regardless of whether the cause was permissions, locking, process execution, timeout, exit status, or output format.

## Operational Observability

All diagnostics use warning-level tracing. The messages identify the binary path and the relevant failure category. Successful probes do not emit a log entry from this module. Consumers that need success or failure metrics should record them at the service boundary, where the result can be correlated with update state and the reason for invoking the probe.

The function does not expose stderr in its return value. When a process exits unsuccessfully, the warning includes trimmed stdout, which may be empty even when the executable wrote a useful diagnostic to stderr.

## Maintenance Notes

- Keep the expected executable name aligned with the name emitted by the client CLI. Changing the CLI banner or `--version` format requires updating this parser.
- Preserve the timeout when adding process behavior; version probing occurs in lifecycle and update paths where a hung child could block progress.
- Keep permission preparation before process creation, especially for downloaded or atomically replaced binaries.
- Treat `None` as an unverified version rather than as a default version. Fabricating a fallback would make update reconciliation unsafe.
- Changes to the shared version comparator may affect which client outputs are accepted, even though the platform module itself remains unchanged.

## Summary

Platform Binary Version is the executable identity boundary for the OpenFrame client. It converts a bounded, platform-aware `--version` process invocation into an optional semantic version, while rejecting binaries that cannot be safely executed, complete, exit successfully, or identify themselves as `openframe-client`. Higher-level client services can use this result to make update and reconciliation decisions without duplicating process management or output validation logic.
