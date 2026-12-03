# Platform Binary Version

The Platform Binary Version module determines the semantic version reported by an OpenFrame client binary. It executes the binary with the `--version` argument, validates that the command completed successfully within a caller-supplied time limit, and extracts a version only from the expected `openframe-client <version>` output format.

The module is implemented in the OpenFrame OSS Library and runs as part of this repository's OpenFrame client. Its primary entry point is [`reported_version`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_version.rs).

## Purpose and Responsibilities

Platform Binary Version provides a guarded version-discovery operation for an executable on disk. Its responsibilities are deliberately narrow:

- Make the candidate binary executable before attempting to run it.
- On Windows, wait for a recently written executable to become unlocked.
- Launch the binary without providing standard input.
- Request its version through `--version`.
- Apply a caller-provided execution timeout.
- Prevent a timed-out child process from surviving the command future.
- Suppress a console window on Windows.
- Require a successful process exit.
- Accept only the `openframe-client` version line.
- Parse the version through the shared version-comparison utility.
- Return `None` for every operational, process, output, or validation failure.

It does not install binaries, replace files, compare versions, or persist the discovered version. Those concerns belong to the surrounding update and client-information flows.

## Module Context

The module is a small platform boundary in the OpenFrame client. It sits between executable-management code and higher-level services that need to identify the running or staged client version.

```mermaid
flowchart LR
    Caller["Client Update or Information Flow"] --> Version["Platform Binary Version"]
    Version --> Writer["Binary Writer Permissions and Unlock Checks"]
    Version --> Process["Version Process"]
    Version --> Parser["Shared Version Parser"]
    Process --> Binary["OpenFrame Client Binary"]
    Parser --> Result["Semantic Version or None"]
    Writer --> Process
```

The implementation imports the executable-permission and unlock helpers from the neighboring binary-writing platform code, and it delegates semantic-version parsing to the client's shared version comparator. These dependencies are used rather than reimplemented so that file permissions, update races, and version syntax remain consistent across the client.

## Public API

### `reported_version`

```text
reported_version(binary: &Path, limit: Duration) -> Option<Version>
```

`reported_version` is asynchronous and accepts:

- `binary`: The filesystem path of the executable to inspect.
- `limit`: The maximum duration allowed for the `--version` subprocess to produce output.

It returns:

- `Some(Version)`: The parsed semantic version when all checks succeed.
- `None`: When permissions cannot be prepared, the executable remains unavailable, the process fails or times out, the process exits unsuccessfully, output is invalid, or the output names a different binary.

The function does not expose detailed error variants. Diagnostic context is emitted through warning logs while callers receive a failure-safe optional result.

## Processing Flow

The operation follows a fixed sequence. Preparation occurs before process creation, and parsing occurs only after successful completion and exit-status validation.

```mermaid
flowchart TD
    Start["Receive Binary Path and Timeout"] --> Permissions["Set Executable Permissions"]
    Permissions --> PermissionCheck{{"Permissions Ready?"}}
    PermissionCheck -->|"No"| Failure["Warn and Return None"]
    PermissionCheck -->|"Yes"| PlatformCheck{{"Windows Build?"}}
    PlatformCheck -->|"Yes"| Unlock["Wait for Executable Unlock"]
    PlatformCheck -->|"No"| BuildCommand["Build --version Command"]
    Unlock --> BuildCommand
    BuildCommand --> Run["Run with Timeout"]
    Run --> RunCheck{{"Completed Without I/O Error or Timeout?"}}
    RunCheck -->|"No"| Failure
    RunCheck -->|"Yes"| ExitCheck{{"Process Exited Successfully?"}}
    ExitCheck -->|"No"| Failure
    ExitCheck -->|"Yes"| Parse["Parse First Non-Empty Output Line"]
    Parse --> FormatCheck{{"Name Is openframe-client and Version Is Valid?"}}
    FormatCheck -->|"No"| Failure
    FormatCheck -->|"Yes"| Success["Return Some Version"]
```

## Executable Preparation

Before launching the process, `reported_version` calls `set_executable_permissions`. This accommodates binaries that have just been downloaded or written and may not yet have the permissions required for execution.

If permission preparation fails, the function logs the path and error, then returns `None`. No process is started after this failure.

On Windows, the function additionally invokes `wait_until_executable_unlocked` with the service stop configuration's executable-unlock wait limit. This protects the version probe from a race in which an endpoint protection scanner or another process still holds a newly written executable. The wait is platform-gated and is not part of Unix-like builds.

## Process Invocation

The command is constructed from the supplied binary path and receives one argument:

```text
--version
```

The process setup has several safety properties:

- Standard input is connected to `Stdio::null`, so the probe cannot wait for interactive input.
- `kill_on_drop(true)` ensures the child is terminated if the command future is dropped, including timeout handling.
- Windows builds set `CREATE_NO_WINDOW`, preventing a visible console window during background version discovery.

The implementation captures standard output and does not use standard error as version input. A process that writes a version only to standard error therefore does not satisfy the contract.

## Timeout and Failure Semantics

The process output future is wrapped in Tokio's timeout facility using the caller-provided `limit`. The result is treated as a failure in each of these cases:

| Condition | Behavior |
| --- | --- |
| Permission setup fails | Warn and return `None` |
| Process creation or output collection fails | Warn and return `None` |
| Timeout expires | Warn and return `None` |
| Exit status is unsuccessful | Warn with status and output, then return `None` |
| Output is empty or malformed | Warn and return `None` |
| Output identifies another executable | Warn and return `None` |
| Version text is not accepted by the shared parser | Warn and return `None` |

This uniform optional-result contract allows update and reconciliation callers to treat an unavailable version as a failed probe without needing platform-specific process errors.

## Output Contract and Parsing

The parser reads the first non-empty, trimmed line from standard output. It then splits that line at the first whitespace boundary and requires the executable name to be exactly `openframe-client`.

The expected shape is:

```text
openframe-client 1.2.3
```

The version portion is trimmed and passed to `version_comparator::parse_version`. This means parsing follows the client's shared semantic-version rules rather than constructing a `semver::Version` directly from unvalidated text.

Older library builds could print a line beginning with `openframe-agent-lib`. The parser intentionally rejects that name because it does not identify the client binary version. This prevents a library package version from being mistaken for the executable version.

Additional output after the first non-empty line does not change the selected line. Conversely, output without a non-empty line, without whitespace separating the name and version, with the wrong name, or with an invalid version is rejected.

## Interaction Sequence

```mermaid
sequenceDiagram
    participant Caller as Client Flow
    participant Version as Platform Binary Version
    participant Writer as Binary Writer
    participant OS as Operating System
    participant Binary as Client Binary
    participant Parser as Version Comparator
    Caller->>Version: reported_version(path, limit)
    Version->>Writer: set executable permissions
    Writer-->>Version: success or failure
    alt Windows executable may be locked
        Version->>Writer: wait until executable is unlocked
        Writer-->>Version: wait complete
    end
    Version->>OS: spawn path with --version
    OS->>Binary: execute command
    Binary-->>OS: stdout and exit status
    OS-->>Version: output within limit or timeout
    alt command failed, timed out, or exited unsuccessfully
        Version-->>Caller: None
    else command succeeded
        Version->>Parser: parse accepted version text
        Parser-->>Version: Version or no match
        Version-->>Caller: Some(Version) or None
    end
```

## Failure Observability

Failures are reported with `tracing::warn!` messages. The logs include the binary path and, where useful, the underlying error, timeout duration, process status, or trimmed output. The function avoids exposing raw process errors through its return type, so logs are the primary way to distinguish:

- A binary that cannot be made executable.
- A process that cannot be started.
- A process that does not answer promptly.
- A process that exits with failure.
- A process that prints an unexpected identity or version format.

Callers should preserve enough surrounding context to identify which update, installation, or reconciliation operation requested the probe.

## Platform Behavior

### Windows

Windows builds include two additional safeguards:

1. They wait for the executable to be unlocked before starting it.
2. They set the Windows creation flag that prevents a console window from appearing.

The command and result contract remains the same as on other platforms.

### Unix-Like Platforms

Unix-like builds use the common command path without Windows creation flags. Executable permissions are still prepared through the shared binary-writer helper before invocation.

## Relationship to Client Updates

A version probe is useful when a client update flow needs to identify a staged, newly written, or currently installed binary. The Platform Binary Version module supplies only the observed version. A higher-level update service is responsible for deciding whether that version is expected, persisting client information, publishing status, or continuing with activation.

This separation keeps the probe deterministic:

```mermaid
flowchart TD
    Stage["Stage or Locate Binary"] --> Probe["Platform Binary Version"]
    Probe -->|"Some Version"| Reconcile["Higher-Level Version Reconciliation"]
    Probe -->|"None"| Recovery["Update Failure or Recovery Handling"]
    Reconcile --> Publish["Client Status or Inventory Publication"]
```

## Operational Considerations

- Choose a timeout appropriate for the executable and host environment. A very short limit can classify a slow startup as unavailable.
- Treat `None` as an unavailable or untrusted version, not as version `0.0.0`.
- Ensure the candidate path refers to the intended client executable. The strict executable-name check protects against accepting a compatible-looking version from another program.
- Retain warning logs when diagnosing update failures, because the API intentionally collapses multiple failure causes into `None`.
- Do not assume that successful process launch is sufficient. The function requires both a successful exit status and a parseable, correctly named output line.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library and consumed at runtime by this repository's OpenFrame client:

- Source file: [`binary_version.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/binary_version.rs)
- Core component: `openframe-oss-lib.clients.openframe-client.src.platform.binary_version::reported_version`
- Consumed artifact: `openframe_agent_lib`, pinned in this repository's dependency graph at version `v0.0.5`

The module has no independent persistent state, network endpoint, or database interaction. Its observable effects are executable permission preparation, optional process execution, warning logs, and the returned semantic version.
