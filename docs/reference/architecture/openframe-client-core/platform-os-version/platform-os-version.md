# Platform Os Version

The Platform Os Version module provides a small, platform-aware value object for identifying the operating system version and build of the machine running the OpenFrame client. It detects the value once, records the result for the lifetime of the process, and exposes a stable read-only reference to the rest of the client.

The implementation is part of the upstream `openframe_agent_lib` client library and is run by this repository's OpenFrame client. The source is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_version.rs).

## Purpose And Scope

Platform Os Version has three responsibilities:

- Represent a detected operating-system version and build.
- Select the native detection strategy for macOS or Windows at compile time.
- Cache the detection result so callers do not repeatedly invoke operating-system commands or read the Windows registry.

The module deliberately has a narrow scope. It does not determine whether an operating-system update is available, apply updates, or publish an OS report. Those concerns belong to the broader client platform and service layers, including the OS update and OS information reporting components listed in the module tree.

## Module Position

Platform Os Version belongs to the `openframe-client-core` platform layer. It depends directly on the shared `OsVersionNumber` model and the Rust standard library's one-time initialization primitive. On supported operating systems, it also uses the platform-specific detection mechanism supplied by the host.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Platform["Platform Os Version"]
    Platform --> Model["OsVersionNumber Model"]
    Platform --> MacOS["macOS sw_vers"]
    Platform --> Windows["Windows Registry"]
    Platform --> Cache["Process Lifetime Cache"]
```

The implementation is consumed as part of the upstream client library rather than being reimplemented in the tenant service. In the repository ecosystem, the client library is supplied through the `openframe_agent_lib` Cargo artifact at version `v0.0.5`.

## Core Types And Functions

### OsVersion

`OsVersion` is a public, cloneable, comparable value object with two fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `version` | `Option<OsVersionNumber>` | A parsed semantic operating-system version, when detection and parsing succeed. |
| `build` | `String` | The platform build identifier, or an empty string when it is unavailable. |

The type derives `Debug`, `Clone`, `Default`, `PartialEq`, and `Eq`. Its default state represents an unknown OS version: `version` is absent and `build` is empty.

### current

`current()` returns a `&'static OsVersion`. The first call initializes a private `OnceLock` by invoking platform detection. Later calls return the same value without repeating detection.

This API has two useful properties:

1. Callers receive a stable reference that can be shared without owning or reconstructing the result.
2. Detection failures are non-fatal to the client. The function returns the default unknown value after logging a warning.

## Detection Flow

Detection is selected through Rust conditional compilation:

- macOS builds call the macOS detector.
- Windows builds call the Windows detector.
- Other targets return `OsVersion::default()` without attempting platform-specific detection.

```mermaid
flowchart TD
    Start["Call current()"] --> Initialized{"Cache initialized?"}
    Initialized -->|"Yes"| ReturnCached["Return cached OsVersion"]
    Initialized -->|"No"| Target{"Target operating system"}
    Target -->|"macOS"| SwVers["Run /usr/bin/sw_vers"]
    Target -->|"Windows"| Registry["Read HKLM CurrentVersion"]
    Target -->|"Other"| Unknown["Use default unknown value"]
    SwVers --> ParseMac["Parse ProductVersion and BuildVersion"]
    Registry --> ParseWindows["Build version from registry values"]
    ParseMac --> Store["Log result and store in OnceLock"]
    ParseWindows --> Store
    Unknown --> Store
    Store --> ReturnCached
```

## macOS Detection

The macOS implementation executes `/usr/bin/sw_vers` and requires the command to complete successfully. Its standard output is parsed as key-value lines separated by a colon.

The parser recognizes:

- `ProductVersion`, converted to `OsVersionNumber` when parsing succeeds.
- `BuildVersion`, retained as the build string.

For example, output containing product version `15.6.1` and build `24G90` produces a value equivalent to:

```rust
OsVersion {
    version: Some(OsVersionNumber::from("15.6.1")),
    build: String::from("24G90"),
}
```

The detector returns the default unknown value and logs a warning when:

- The command cannot be started.
- The command exits unsuccessfully.
- The command succeeds but does not provide a usable product version or build value.

The parser ignores unrelated lines and trims whitespace around both keys and values. Empty values are treated as missing.

## Windows Detection

The Windows implementation opens this registry key under `HKEY_LOCAL_MACHINE`:

```text
SOFTWARE\Microsoft\Windows NT\CurrentVersion
```

It reads the following values:

| Registry value | Use |
| --- | --- |
| `CurrentMajorVersionNumber` | Major version component. |
| `CurrentMinorVersionNumber` | Minor version component. |
| `CurrentBuildNumber` | Build number and required input for the build string. |
| `UBR` | Update build revision, when present. |

When major, minor, and build values are available, the parsed version is assembled as `major.minor.build`. The build string is assembled as `build.ubr` when `UBR` is present. If the build number is empty, the UBR value itself is used as the build string. If UBR is absent, the trimmed build number is retained.

Failure to open the registry key produces the default unknown value and a warning. Failure to read `CurrentBuildNumber` is also logged and treated as an empty build number. The optional major, minor, and UBR values are read best-effort.

## Data Flow And Failure Semantics

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Current as current()
    participant Detector as Platform Detector
    participant Host as Host Operating System
    Caller->>Current: Request OS version
    Current->>Current: Check OnceLock
    alt Value is already cached
        Current-->>Caller: Return stable reference
    else First request
        Current->>Detector: Detect once
        Detector->>Host: Read command or registry
        Host-->>Detector: Version and build data, or failure
        Detector-->>Current: Parsed value or default unknown value
        Current->>Current: Log resolved value and cache it
        Current-->>Caller: Return stable reference
    end
```

The module treats detection as informational. A missing or malformed value does not prevent the client from starting. Instead, the result is partial or unknown:

- A missing version can coexist with a known build.
- A missing build produces an empty string.
- Unsupported targets always receive the default value.
- Warnings explain operational failures without changing the public return type.

The successful result is logged at info level after detection. The version is formatted through `OsVersionNumber` when present, while the build is logged as text.

## Caching And Concurrency

`OnceLock<OsVersion>` provides lazy, thread-safe, one-time initialization. The detector is not called during module loading; it runs only when `current()` is first requested. Once initialization completes, all callers observe the same immutable `OsVersion` value.

This design avoids repeated process launches on macOS and repeated registry access on Windows. It also means that changes to the host OS during the process lifetime are not reflected. A process restart is required to obtain a newly detected value.

## Testing Surface

The file includes a test module at `os_version_tests.rs`. The platform-independent parsing helpers are compiled for tests even when the test process is running on another target:

- `parse_sw_vers` can validate macOS command-output parsing.
- `windows_version` can validate Windows version and UBR composition.

This arrangement permits deterministic tests without requiring a macOS command or a live Windows registry. The platform-specific `detect` functions remain responsible for integrating those parsers with the host operating system.

## Integration Guidance

Consumers should call `current()` when they need a process-wide description of the client host and should treat missing fields as expected outcomes rather than exceptional states. In particular:

- Use `version` for structured comparisons only when it is `Some`.
- Use `build` for platform reporting or diagnostics, including when the structured version is unavailable.
- Do not invoke platform commands or access the Windows registry directly from higher-level client code.
- Do not assume that a non-empty version implies a non-empty build, or the reverse.

Platform Os Version supplies identity data that can be used by higher-level reporting and compatibility logic. It does not itself decide compatibility, enforce minimum versions, or coordinate update workflows.

## Operational Considerations

- **Logging:** Successful resolution is recorded at info level. Command, registry, and parsing-related failures are recorded at warning level.
- **Permissions:** Windows registry access targets a standard machine key. If access is denied or unavailable, detection degrades to an unknown value.
- **Portability:** Non-macOS and non-Windows targets compile successfully but intentionally report no detected version.
- **Stability:** The public result is immutable after first initialization, which makes it safe to reuse throughout the client process.
- **Diagnostics:** An empty `version` or `build` should be interpreted together with the warning logs emitted during detection.

## Source Reference

The authoritative implementation, including the platform-specific detectors and test-module declaration, is [openframe-client `os_version.rs` in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/os_version.rs).
