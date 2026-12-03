# Device Data Fetcher

The Device Data Fetcher module is a small, synchronous system-information service used by the OpenFrame client. It collects the device identity and environment values that other client services can publish or use during registration and runtime reporting:

- A validated hostname
- The system IANA timezone
- The OpenFrame agent version
- A normalized operating-system label

The module is implemented by the `DeviceDataFetcher` type in the OpenFrame OSS Library's Rust client. In this repository, it runs as part of the `openframe-client` service through the pinned `openframe_agent_lib` dependency. The implementation source is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/device_data_fetcher.rs).

## Purpose And Scope

Device Data Fetcher provides a narrow abstraction over operating-system and process metadata APIs. It does not persist values, publish messages, contact the gateway, or modify host state. Callers decide when to collect the values and which downstream message or service should receive them.

Its design emphasizes graceful degradation:

- Hostname resolution tries the platform's standard hostname API first.
- macOS has additional `scutil` fallbacks when the standard lookup fails or returns an unusable value.
- Timezone lookup returns an optional value when the platform library cannot resolve it.
- Agent version lookup uses the compile-time `OPENFRAME_VERSION` value.
- Operating-system detection returns a stable wire-style label rather than exposing Rust target names.

## Module Position In The Client

Device Data Fetcher belongs to the service layer of `openframe-client`. It is a dependency of broader client workflows rather than an independent process.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> DeviceDataFetcher["Device Data Fetcher"]
    DeviceDataFetcher --> Hostname["Hostname"]
    DeviceDataFetcher --> Timezone["IANA Timezone"]
    DeviceDataFetcher --> Version["Agent Version"]
    DeviceDataFetcher --> OsType["Operating System Type"]
    Hostname --> Reporting["Registration And Reporting Workflows"]
    Timezone --> Reporting
    Version --> Reporting
    OsType --> Reporting
```

The module is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. The tenant repository consumes that library at version `v0.0.5` for the Rust client and also pins the related OpenFrame OSS Library Maven artifacts at version `7.0.11` for its JVM services.

## Architecture Overview

`DeviceDataFetcher` is intentionally stateless. Its constructor returns a zero-sized value, and the type implements `Clone` and `Default`, allowing it to be passed into client services without shared mutable state or lifecycle management.

```mermaid
flowchart TD
    Service["Client Service"] --> New["DeviceDataFetcher::new()"]
    New --> Fetch["Synchronous Collection"]
    Fetch --> Host["get_hostname()"]
    Fetch --> Zone["get_timezone()"]
    Fetch --> Agent["get_agent_version()"]
    Fetch --> Platform["get_os_type()"]
    Host --> HostResult["Optional Hostname"]
    Zone --> ZoneResult["Optional Timezone"]
    Agent --> AgentResult["Optional Version"]
    Platform --> PlatformResult["OS Label"]
```

There is no background task, cache, retry loop, network request, file write, or configuration object in this module. Every getter performs its collection logic when called.

## Public API

| Component | Return value | Responsibility |
| --- | --- | --- |
| `new` | `DeviceDataFetcher` | Creates the stateless fetcher. |
| `get_hostname` | `Option<String>` | Resolves and validates a host name, with macOS fallbacks. |
| `get_timezone` | `Option<String>` | Resolves the system timezone through the IANA timezone library. |
| `get_agent_version` | `Option<String>` | Returns the compile-time `OPENFRAME_VERSION` value. |
| `get_os_type` | `String` | Maps the compilation target to `WINDOWS` or `MAC_OS`. |


The methods take `&self`, so a caller can reuse one fetcher instance for multiple collections. The optional return values make lookup failure explicit to callers instead of forcing placeholder values into registration or reporting payloads.

## Hostname Resolution

`get_hostname` follows a layered resolution process.

1. It calls the `hostname` crate's system lookup.
2. It converts the result lossily to UTF-8, trims surrounding whitespace, and validates the resulting string.
3. If the value is invalid or the lookup fails, macOS builds try `/usr/sbin/scutil --get LocalHostName`.
4. A valid `LocalHostName` is normalized by appending `.local`.
5. If that also fails, macOS builds try `/usr/sbin/scutil --get ComputerName`.
6. If no candidate is valid, the method logs a warning and returns `None`.

The standard lookup is preferred because it reflects the kernel-level hostname. The `scutil` paths are compiled only for macOS and are not invoked on Windows or other targets.

```mermaid
flowchart TD
    Start["get_hostname()"] --> Kernel["Read Hostname From System API"]
    Kernel --> ValidKernel{{"Valid Hostname?"}}
    ValidKernel -->|"Yes"| ReturnKernel["Return Kernel Hostname"]
    ValidKernel -->|"No"| Macos{{"macOS Build?"}}
    Macos -->|"No"| NoHost["Log Warning And Return None"]
    Macos -->|"Yes"| LocalName["Run scutil LocalHostName"]
    LocalName --> ValidLocal{{"Valid LocalHostName?"}}
    ValidLocal -->|"Yes"| ReturnLocal["Append .local And Return"]
    ValidLocal -->|"No"| ComputerName["Run scutil ComputerName"]
    ComputerName --> ValidComputer{{"Valid ComputerName?"}}
    ValidComputer -->|"Yes"| ReturnComputer["Return ComputerName"]
    ValidComputer -->|"No"| NoHost
```

### Hostname Validation

The private `is_valid_hostname` helper rejects values that are not useful device names:

- Empty strings
- Values that parse as an IP address
- `localhost`
- `localhost.localdomain`

The validation is case-insensitive for the two localhost values. The implementation does not perform a DNS lookup or enforce a complete DNS hostname grammar. Its purpose is to prevent common placeholder and address values from being reported as the device hostname.

### macOS Fallback Details

The private `scutil_get` helper executes `scutil` with a requested key and accepts output only when:

- The process starts successfully
- The process exits successfully
- Standard output contains a non-empty trimmed value

Command failures, unsuccessful exit statuses, and empty output are logged and converted to `None`. The helper reads standard error for diagnostic logging but does not expose process details to callers.

## Timezone Collection

`get_timezone` delegates to `iana_time_zone::get_timezone()`. On success, it returns the resolved IANA identifier, such as a region-based timezone name, and emits a debug log. On failure, it emits a warning and returns `None`.

```mermaid
flowchart LR
    Caller["Caller"] --> TimezoneGetter["get_timezone()"]
    TimezoneGetter --> IanaLibrary["iana_time_zone"]
    IanaLibrary -->|"Success"| IanaValue["IANA Timezone String"]
    IanaLibrary -->|"Failure"| MissingValue["None"]
```

The module does not convert timezone identifiers, apply a default timezone, or infer a timezone from the hostname. Consumers must decide how to handle an unavailable value.

## Agent Version Reporting

`get_agent_version` reads the compile-time `OPENFRAME_VERSION` environment value with Rust's `env!` macro and returns it as an owned `String`.

This has two important operational consequences:

- The value must be available when the client is compiled.
- The method itself does not perform runtime environment validation or fallback handling.

The method's return type is optional for API consistency with the other device-data getters, but the source expression is compile-time required. A successfully built binary therefore always has a version value available from this method.

## Operating-System Classification

`get_os_type` uses compile-time target detection:

| Build target | Returned value |
| --- | --- |
| Windows | `WINDOWS` |
| Any non-Windows target handled by this implementation | `MAC_OS` |

The implementation explicitly checks `target_os = "windows"`; every other target follows the `MAC_OS` branch. This is a deliberate wire-level mapping in the current client code, but it means the method should be revisited before introducing a supported non-Windows target other than macOS.

```mermaid
flowchart TD
    OsGetter["get_os_type()"] --> WindowsCheck{{"Windows Target?"}}
    WindowsCheck -->|"Yes"| WindowsLabel["WINDOWS"]
    WindowsCheck -->|"No"| MacLabel["MAC_OS"]
```

## End-To-End Collection Flow

A typical caller can collect the four values independently. Because each getter is synchronous and independent, a failure in hostname or timezone resolution does not prevent collection of the version, operating-system label, or other available fields.

```mermaid
sequenceDiagram
    participant Service as Client Service
    participant Fetcher as Device Data Fetcher
    participant Host as Host OS
    participant Zone as Timezone Library
    Service->>Fetcher: Create fetcher
    Service->>Fetcher: get_hostname()
    Fetcher->>Host: Read kernel hostname
    Host-->>Fetcher: Candidate or error
    Fetcher-->>Service: Optional hostname
    Service->>Fetcher: get_timezone()
    Fetcher->>Zone: Resolve IANA timezone
    Zone-->>Fetcher: Timezone or error
    Fetcher-->>Service: Optional timezone
    Service->>Fetcher: get_agent_version()
    Fetcher-->>Service: Compiled version
    Service->>Fetcher: get_os_type()
    Fetcher-->>Service: WINDOWS or MAC_OS
```

## Logging And Failure Semantics

The module uses the `tracing` facade with three levels:

- `info`: successful hostname resolution and the agent version
- `debug`: successful timezone resolution
- `warn`: lookup failures, invalid hostname candidates, failed macOS commands, and exhausted hostname fallbacks

The getters do not return error types. Their failure contract is:

- `get_hostname`: `None` when every available hostname source fails validation or cannot be read
- `get_timezone`: `None` when the timezone library cannot resolve the system timezone
- `get_agent_version`: an available compile-time version for a successfully built binary
- `get_os_type`: always returns one of the implementation's normalized labels

This keeps device-data collection non-fatal for larger client workflows. Callers should preserve the distinction between an unavailable optional value and a valid value rather than replacing `None` with a misleading placeholder.

## Dependencies And Platform Boundaries

| Dependency or platform API | Used by | Role |
| --- | --- | --- |
| `hostname` crate | `get_hostname` | Reads the primary system hostname. |
| `iana_time_zone` crate | `get_timezone` | Resolves the host's IANA timezone. |
| `OPENFRAME_VERSION` | `get_agent_version` | Supplies the build-time agent version. |
| Rust target configuration | `get_os_type` | Selects the normalized operating-system label. |
| `/usr/sbin/scutil` | macOS hostname fallback | Reads `LocalHostName` and `ComputerName`. |
| `tracing` | All getters | Emits diagnostic and success logs. |

The `scutil` dependency is protected by a macOS compilation condition. Consequently, non-macOS builds do not contain or attempt to execute that fallback code.

## Integration Guidance

When integrating Device Data Fetcher into another client service:

1. Construct it with `DeviceDataFetcher::new()` or use `Default`.
2. Call only the getters needed by the target message or workflow.
3. Treat hostname and timezone as optional data.
4. Avoid interpreting `MAC_OS` as a generic Unix label; it is the implementation's non-Windows output.
5. Ensure the build pipeline defines `OPENFRAME_VERSION`.
6. Use the existing tracing configuration so lookup diagnostics are visible without converting normal lookup failures into process failures.

Device Data Fetcher should remain a collection boundary. Publishing, persistence, retry policy, and payload shaping belong to the calling service and its message models.

## Operational Considerations

### Availability

The module has no network or storage dependency. It can collect local values even when the client cannot connect to the OpenFrame platform.

### Permissions

The standard hostname and timezone lookups do not require administrator privileges. The macOS fallback invokes a read-only system utility and does not change system settings.

### Consistency

Values are collected at call time. Hostname and timezone can change while the client is running, so callers that publish periodic reports should choose an appropriate collection cadence rather than assuming the values are immutable.

### Observability

A missing hostname or timezone is observable through warning logs, while successful collection is visible at info or debug level. The module does not maintain counters or metrics itself.

## Limitations And Extension Points

The current implementation intentionally has a small scope, but maintainers should account for these boundaries when extending it:

- The operating-system mapping has only two output branches and defaults every non-Windows target to `MAC_OS`.
- Hostname validation excludes IP addresses and common localhost values but does not validate every hostname syntax rule.
- The macOS fallback depends on the absolute path `/usr/sbin/scutil`.
- Agent version retrieval is compile-time only and has no runtime override.
- There is no caching, so repeated calls repeat the underlying local lookups.
- There is no explicit error detail in the return types; diagnostics are available through tracing logs.

Any extension should preserve the module's stateless behavior and optional-value failure semantics unless the calling contracts are updated together.

## Source And Ownership

Device Data Fetcher is not implemented in the tenant repository itself. It is assembled at runtime from the OpenFrame OSS Library's `openframe_agent_lib` Rust artifact, which this repository consumes for the OpenFrame client. The authoritative implementation and platform-specific behavior are documented in the linked source file above.
