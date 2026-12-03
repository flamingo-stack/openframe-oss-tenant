# Platform Os Version

The Platform Os Version module provides a single, process-wide view of the host operating system version and build identifier. It is implemented in the OpenFrame OSS Library's Rust client and runs as part of the OpenFrame client distributed by OpenFrame OSS Tenant.

The module deliberately treats operating-system detection as best effort. macOS and Windows use native platform mechanisms, while unsupported targets return an empty value. Detection is performed once, cached for the lifetime of the process, and recorded through structured logging.

## Module Identity

| Item | Value |
| --- | --- |
| Module | Platform Os Version |
| Runtime component | OpenFrame client |
| Implementation language | Rust |
| Library source | [OpenFrame OSS Library `os_version.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_version.rs) |
| Consumed artifact | `openframe_agent_lib` |
| Primary public entry point | `current()` |
| Main value type | `OsVersion` |

The source is supplied by the OpenFrame OSS Library rather than defined locally in OpenFrame OSS Tenant. The tenant's client runtime assembles and executes this library code.

## Responsibilities

Platform Os Version has four responsibilities:

1. Represent an optional parsed operating-system version and a build string.
2. Select the appropriate detector at compile time for macOS or Windows.
3. Normalize native command or registry data into the shared `OsVersion` shape.
4. Cache the resolved value so callers observe a stable result without repeating system inspection.

The module does not update the operating system, contact a server, persist data, or infer a version from the OpenFrame client binary version. It reports the host operating system only.

## Architecture Overview

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Current["current()"]
    Current --> Cache["Process-Local OnceLock Cache"]
    Cache --> Detect["Compile-Time Platform Detector"]
    Detect --> Mac["macOS sw_vers Detector"]
    Detect --> Win["Windows Registry Detector"]
    Detect --> Other["Unsupported Target Default"]
    Mac --> Value["OsVersion Value"]
    Win --> Value
    Other --> Value
    Value --> Log["Structured Resolution Log"]
    Value --> Caller
```

`current()` is the module boundary. On its first invocation, it initializes a static `OnceLock<OsVersion>` by calling the private detector. Subsequent invocations return the same reference and do not execute the platform-specific detection path again.

## Core Types And Functions

### `OsVersion`

`OsVersion` is a cloneable, comparable value object with two public fields:

- `version: Option<OsVersionNumber>` contains the parsed semantic-style operating-system version when it can be constructed.
- `build: String` contains the platform build identifier, or an empty string when unavailable.

The type derives `Default`, so an unknown result is represented as `version: None` and an empty `build`. It also derives `PartialEq` and `Eq`, which allows detection tests to compare complete results directly.

`OsVersionNumber` is supplied by the client model layer. Platform Os Version uses its parser rather than maintaining a second version grammar.

### `current()`

`current()` returns a shared static reference to the resolved `OsVersion`:

```rust
pub fn current() -> &'static OsVersion
```

The function uses `OnceLock` to provide lazy, one-time initialization. Resolution is therefore:

- lazy, because no platform command or registry read occurs until the first call;
- stable, because all callers receive the same cached value;
- thread-safe, because initialization is coordinated by `OnceLock`;
- non-fatal, because detector failures produce the default value instead of propagating an error.

After detection, the function logs the parsed version, when present, and the build string with the message `Resolved OS version`.

## Platform Detection

### macOS

On macOS, the detector executes `/usr/bin/sw_vers`. A successful command result is parsed as line-oriented key-value output. The parser searches for:

- `ProductVersion`, which is trimmed and parsed into `OsVersionNumber`;
- `BuildVersion`, which is trimmed and retained as the build string.

The parser ignores unrelated lines and accepts the fields in any order. Missing or empty fields become `None` or an empty string. If the command fails, exits unsuccessfully, or produces no usable version or build data, the detector logs a warning and returns the default `OsVersion`.

```mermaid
sequenceDiagram
    participant Client as Client Caller
    participant Current as current()
    participant Mac as macOS Detector
    participant Sw as sw_vers
    Client->>Current: Request host OS version
    Current->>Mac: Initialize OnceLock
    Mac->>Sw: Execute /usr/bin/sw_vers
    Sw-->>Mac: ProductVersion and BuildVersion
    Mac->>Mac: Parse and normalize fields
    Mac-->>Current: OsVersion or default
    Current-->>Client: Cached shared value
```

### Windows

On Windows, the detector opens the `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` registry key. It reads:

- `CurrentBuildNumber` for the build number;
- `UBR`, when available, for the update build revision;
- `CurrentMajorVersionNumber` and `CurrentMinorVersionNumber`, when available, for the major and minor version components.

The normalization helper combines the values as follows:

| Available data | `version` | `build` |
| --- | --- | --- |
| Major, minor, and build number | `major.minor.build` | `build.UBR` when `UBR` exists, otherwise `build` |
| Build number only | None | `build.UBR` when `UBR` exists, otherwise `build` |
| Empty build number with `UBR` | None | `UBR` |
| Registry key cannot be opened | None | Empty |

Registry read failures are handled independently. A missing `CurrentBuildNumber` is logged and treated as empty, while optional values are allowed to be absent without failing the complete detection operation.

### Unsupported Targets

Targets other than macOS and Windows use `OsVersion::default()`. This behavior is compiled into the binary through conditional compilation and avoids invoking platform-specific APIs on unsupported systems.

## Detection Flow

```mermaid
flowchart TD
    Start["First call to current()"] --> Init["Initialize OnceLock"]
    Init --> Target{{"Supported target?"}}
    Target -->|"macOS"| Command["Run /usr/bin/sw_vers"]
    Target -->|"Windows"| Registry["Read CurrentVersion registry key"]
    Target -->|"Other"| Default["Use default OsVersion"]
    Command --> CommandOk{{"Command succeeded?"}}
    CommandOk -->|"Yes"| ParseMac["Parse ProductVersion and BuildVersion"]
    CommandOk -->|"No"| WarnMac["Warn and use default"]
    Registry --> ParseWin["Combine version and build registry values"]
    ParseMac --> Resolve["Resolve OsVersion"]
    WarnMac --> Resolve
    ParseWin --> Resolve
    Default --> Resolve
    Resolve --> Cache["Store value in OnceLock"]
    Cache --> Return["Return shared reference"]
```

On later calls, execution bypasses the detector and proceeds directly from the initialized cache to the returned reference.

## Error Handling And Observability

Platform Os Version follows a graceful-degradation policy:

- command execution failures on macOS are warnings, not returned errors;
- unsuccessful `sw_vers` exits are reported with trimmed standard-error output;
- malformed or incomplete macOS output yields only the fields that can be parsed;
- registry access failures on Windows are logged and converted into missing data;
- unsupported operating systems return the default value without attempting detection.

This policy keeps host metadata from preventing the client from starting. Consumers should therefore treat an absent version or empty build as an unknown value, not as proof that the host has no operating-system version.

The resolution log includes the optional version using its string representation and the build using the normalized build string. Warning messages identify the failed operation, which supports troubleshooting without requiring a separate diagnostic protocol.

## Integration With The OpenFrame Client

Platform Os Version is a low-level platform utility in the OpenFrame client. It is complementary to higher-level client models and reporting services:

- `OsVersion` supplies normalized host metadata.
- The client model layer supplies `OsVersionNumber` and related operating-system report structures.
- Services that publish operating-system information can use the stable result without repeating platform detection.
- Update and device-reporting flows can distinguish a known version from an unknown one by checking `version` and `build` independently.

The module does not define a network subject or message envelope. Transport and publication concerns remain in the client services that consume this value.

## Caching And Lifecycle Considerations

The cache is process-scoped rather than machine-scoped. A newly started client process performs detection again, while a long-running process continues to report the value captured during its first call. This is appropriate for operating-system metadata that normally changes only across a reboot or upgrade.

Because the return type is `&'static OsVersion`, callers do not own or mutate the cached value. The derived `Clone` implementation can be used when an owned copy is needed.

A consequence of one-time initialization is that transient detection failures are also cached. If `sw_vers` or the Windows registry is temporarily unavailable during the first call, later calls in the same process continue to receive the default result. Recovery requires a new process; the module intentionally has no refresh operation.

## Testing Surface

The platform-specific parsing helpers are compiled for tests even when the test host is not the corresponding operating system:

- `parse_sw_vers` is available for macOS and tests;
- `windows_version` is available for Windows and tests.

This permits deterministic tests of normalization logic without invoking `/usr/bin/sw_vers` or depending on a particular Windows registry. The detector modules themselves remain conditionally compiled for their target operating systems.

Important test cases include:

- valid macOS output with both fields;
- reordered, missing, or empty macOS fields;
- invalid macOS version text;
- Windows values with and without `UBR`;
- missing major or minor Windows values;
- empty Windows build numbers;
- default behavior when platform data cannot be read.

## Operational Guidance

When using Platform Os Version in client behavior or reporting:

1. Treat `version: None` and an empty `build` as expected unknown states.
2. Do not assume that the build string has the same format on macOS and Windows.
3. Avoid using the build string as a semantic version; it is a platform-native identifier.
4. Do not add a polling loop around `current()`, because the result is intentionally cached.
5. Use the structured logs to diagnose detection failures rather than treating missing metadata as a client startup failure.

## Summary

Platform Os Version is a small, platform-aware metadata boundary for the OpenFrame client. It converts macOS command output and Windows registry values into a shared `OsVersion` representation, logs the outcome, and caches the result with thread-safe lazy initialization. Its failure-tolerant design ensures that unavailable host metadata degrades reporting quality without interrupting the client runtime.
