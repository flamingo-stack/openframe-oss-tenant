# Platform Os Version

## Overview

The Platform Os Version module provides a small, platform-aware value object for identifying the operating system version and build of the machine running the OpenFrame client. It exposes one cached entry point, `current()`, and keeps detection details behind platform-specific implementations.

The module is implemented in the OpenFrame OSS Library source file [`os_version.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_version.rs). The OpenFrame client consumes this library functionality at runtime. The implementation is intentionally conservative: unsupported platforms and detection failures return an empty `OsVersion` rather than preventing the client from starting.

## Responsibilities

- Represent an operating-system version as an optional structured version plus a build string.
- Detect macOS versions through `/usr/bin/sw_vers`.
- Detect Windows versions through the `HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion` registry key.
- Normalize platform-specific values into the same `OsVersion` shape.
- Resolve the value once per process and return the same immutable reference to subsequent callers.
- Log successful resolution and warn when platform probing fails.

The module does not update the operating system, query remote services, persist the result, or perform version comparison. Those concerns remain with callers and the surrounding client services.

## Architecture Overview

`OsVersion` is the public data model, while `current()` is the public access point. Detection is selected at compile time with Rust conditional compilation. macOS and Windows each use a private detector, and all other targets use the default empty value.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Current["current()"]
    Current --> Cache["Process-Local OnceLock"]
    Cache --> Detect["detect()"]
    Detect --> Mac["macOS Detector"]
    Detect --> Win["Windows Detector"]
    Detect --> Other["Unsupported Target"]
    Mac --> Result["OsVersion"]
    Win --> Result
    Other --> Result
    Result --> Cache
```

### Library Boundary

The module belongs to the OpenFrame OSS Library's Rust client implementation and is assembled into the OpenFrame client runtime. Its direct model dependency is `OsVersionNumber`, supplied by the client's models layer. The versioned library source associated with this documentation is pinned by the consuming tenant ecosystem at library release `7.0.11` for Maven libraries, while the Rust client artifact is published separately as `openframe_client` version `0.1.0`.

## Core Components

### `OsVersion`

`OsVersion` is a clonable, debuggable, defaultable, equality-comparable structure with two fields:

- `version: Option<OsVersionNumber>` — the parsed product or kernel version when it can be represented by the shared version-number type.
- `build: String` — the platform build identifier. It is empty when the build cannot be detected.

The optional version field distinguishes a known version from an unavailable or unparsable version. The build field uses an empty string as its unknown value.

### `current()`

`current()` returns `&'static OsVersion`. It initializes a private `OnceLock<OsVersion>` on the first call, invokes `detect()`, logs the resolved values, and then returns the cached result. Later calls do not repeat process execution or registry access.

This design provides:

- Stable results throughout one client process.
- No repeated operating-system probes.
- Thread-safe one-time initialization through the standard library's `OnceLock`.
- A static reference suitable for read-only reporting by multiple services.

### `detect()`

`detect()` is private and compile-time dispatched:

- On macOS, it calls the private `macos::detect()` implementation.
- On Windows, it calls the private `windows::detect()` implementation.
- On every other target, it returns `OsVersion::default()`.

Because the platform modules are conditionally compiled, unsupported targets do not carry platform-specific probing code into the binary.

## Platform Detection

### macOS Detection

The macOS detector executes `/usr/bin/sw_vers` and accepts the result only when the command completes successfully. It parses the command's standard output for these fields:

- `ProductVersion`, converted into `OsVersionNumber`.
- `BuildVersion`, retained as a string.

The parser trims keys and values, ignores unrelated lines, and treats missing or empty fields as unavailable. If command execution fails, the command exits unsuccessfully, or the output contains no useful fields, the detector logs a warning and returns an empty value or partially populated result as appropriate.

A typical normalized result is:

```text
version: 15.6.1
build: 24G90
```

### Windows Detection

The Windows detector opens the registry key `HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion` and reads:

- `CurrentMajorVersionNumber`.
- `CurrentMinorVersionNumber`.
- `CurrentBuildNumber`.
- `UBR`, when available.

The normalized version is constructed as `major.minor.build-number` when both kernel version components are present. The build string is constructed as `build-number.UBR` when `UBR` exists, or as `build-number` otherwise. If the build number is empty and `UBR` exists, the build string is the UBR value alone.

A typical normalized result is:

```text
version: 10.0.22631
build: 22631.3007
```

Failure to open the registry key returns the default value. Failure to read `CurrentBuildNumber` logs a warning and continues with an empty build number; optional values are allowed to be absent.

### Unsupported Targets

Targets other than macOS and Windows return `OsVersion::default()`. This means `version` is `None` and `build` is an empty string. The fallback is deliberate and avoids inventing a version for platforms that the detector does not support.

## Data Flow

```mermaid
flowchart TD
    Start["First call to current()"] --> Lock["Acquire OnceLock"]
    Lock --> Target{{"Target is macOS or Windows?"}}
    Target -->|"macOS"| Command["Run /usr/bin/sw_vers"]
    Target -->|"Windows"| Registry["Read CurrentVersion registry values"]
    Target -->|"Other"| Empty["Use default OsVersion"]
    Command --> ParseMac["Parse ProductVersion and BuildVersion"]
    Registry --> ParseWin["Build normalized version and build"]
    ParseMac --> Store["Store OsVersion"]
    ParseWin --> Store
    Empty --> Store
    Store --> Log["Log resolved values"]
    Log --> Return["Return cached static reference"]
```

On subsequent calls, the flow stops at the initialized `OnceLock` and returns the existing value. No operating-system command or registry read is repeated.

## Component Interaction

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant API as current()
    participant Cache as OnceLock
    participant Detector as Platform Detector
    participant OS as Operating System
    Caller->>API: Request current OS version
    API->>Cache: Get or initialize value
    alt Value is already initialized
        Cache-->>API: Cached OsVersion
    else First request
        Cache->>Detector: Detect once
        Detector->>OS: Probe platform metadata
        OS-->>Detector: Command output or registry values
        Detector-->>Cache: OsVersion or default value
        Cache->>Cache: Store immutable result
        Cache-->>API: Initialized OsVersion
    end
    API-->>Caller: Static read-only reference
```

The detector owns platform I/O, while the cache owns lifetime and reuse. Callers only depend on the normalized `OsVersion` shape and do not need to know whether the value came from a command, registry, or fallback.

## Processing States

```mermaid
stateDiagram-v2
    [*] --> Uninitialized
    Uninitialized --> Detecting: First current() call
    Detecting --> Resolved: Probe succeeds or returns partial data
    Detecting --> Empty: Probe fails or target is unsupported
    Resolved --> Cached
    Empty --> Cached
    Cached --> Cached: Later current() calls
```

The empty state is not a panic or a retry state. Once the result has been cached, the module does not automatically retry detection during the same process lifetime.

## Error Handling And Logging

The module follows a non-fatal detection policy:

- macOS command-start errors are logged with the underlying error.
- A non-successful `sw_vers` result logs trimmed standard error output.
- Missing macOS fields produce a warning when the parsed result is completely empty.
- Windows registry-open errors are logged and return the default value.
- Windows build-number read errors are logged and produce an empty build number.
- Missing optional Windows values are tolerated without failing detection.
- Unsupported targets silently use the default value because no probe is attempted.

On successful initialization, `current()` logs the optional version and build using the `Resolved OS version` message. The version is formatted through `OsVersionNumber` only for logging; the stored value remains structured.

## Concurrency And Lifecycle

`OnceLock` guarantees one-time initialization in a thread-safe manner. The returned `&'static OsVersion` is read-only from the caller's perspective, and the `OsVersion` value is never mutated after initialization.

This has two operational consequences:

1. Detection observes the operating system as it exists during the first call.
2. Tests or long-running processes that change external metadata after initialization must use a separate process or test the parsing helpers directly rather than expecting `current()` to refresh.

## Testable Parsing Boundaries

The implementation isolates platform-independent transformation logic in helper functions compiled for the relevant platform and tests:

- `parse_sw_vers(output: &str)` parses macOS command output.
- `windows_version(kernel_version, build_number, ubr)` assembles the Windows version and build values.

These helpers make malformed, incomplete, and variant platform input testable without executing `sw_vers` or requiring access to the Windows registry. The platform detectors remain thin adapters around operating-system I/O.

## Integration Guidance

Callers should treat both fields as potentially unavailable. A consumer should check `version` before performing structured version comparisons and should treat an empty `build` as unknown rather than as a meaningful build identifier.

The module is most useful when constructing client telemetry, OS information reports, update eligibility inputs, or diagnostic output. It does not itself publish data or decide whether an update is applicable.

## Summary

Platform Os Version centralizes OS metadata detection for the OpenFrame client. It provides a stable `OsVersion` value, uses native probes on macOS and Windows, falls back safely elsewhere, and caches the result for the lifetime of the process. Its narrow API and isolated parsing helpers keep platform-specific behavior out of higher-level client services while preserving useful diagnostics when detection is incomplete.
