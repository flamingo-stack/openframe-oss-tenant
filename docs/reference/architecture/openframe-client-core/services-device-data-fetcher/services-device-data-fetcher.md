# Services Device Data Fetcher

The Services Device Data Fetcher module is a small, platform-aware Rust component from the `openframe_agent_lib` artifact. It gathers identity and environment values that other OpenFrame Client services can attach to registration, heartbeat, inventory, or reporting workflows: the machine hostname, system timezone, agent version, and operating-system label.

The implementation is supplied by the OpenFrame OSS Library and is run by this repository's OpenFrame Client. The source file is [`device_data_fetcher.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/device_data_fetcher.rs).

## Purpose And Scope

The module provides a stateless `DeviceDataFetcher` value with a uniform API for collecting four device attributes:

- `get_hostname` resolves a usable host name, with additional macOS fallbacks.
- `get_timezone` resolves the system's IANA timezone.
- `get_agent_version` returns the build-time OpenFrame agent version.
- `get_os_type` maps the target platform to the wire labels `WINDOWS` or `MAC_OS`.

It does not persist the values, publish messages, manage credentials, or schedule collection. Those responsibilities belong to the surrounding OpenFrame Client services in the `openframe-client-core` module tree.

## Architectural Position

The module is part of the `openframe-client-core` service layer in the upstream library. This repository consumes that library through the pinned `openframe_agent_lib` Cargo dependency, version `v0.0.5`.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> Fetcher["DeviceDataFetcher"]
    Fetcher --> Hostname["Hostname Sources"]
    Fetcher --> Timezone["IANA Timezone Provider"]
    Fetcher --> Version["OPENFRAME_VERSION"]
    Fetcher --> Platform["Compile-Time Target Platform"]
    Fetcher --> DeviceServices["Device Reporting Services"]
    DeviceServices --> Messages["Client Registration, Heartbeat, And Inventory Data"]
```

The source file is owned by the OpenFrame OSS Library rather than this tenant repository. The tenant runtime assembles and executes the library's client functionality through its published artifact.

## Public API

### Constructor

`DeviceDataFetcher::new()` creates a fetcher. The type is stateless, so construction does not perform I/O or resolve any device data. `Default::default()` delegates to the same constructor.

### Hostname Retrieval

`get_hostname(&self) -> Option<String>` returns a hostname only when a valid value can be found.

The method first calls the platform hostname provider. A candidate is accepted when it is non-empty, is not an IP address, and is not the placeholder `localhost` or `localhost.localdomain`. Leading and trailing whitespace is removed before validation.

On macOS, if the primary lookup fails or produces an invalid value, the method tries the following commands in order:

1. `scutil --get LocalHostName`, appending `.local` to a non-empty result.
2. `scutil --get ComputerName`.

Each fallback value is validated using the same rules. If no candidate passes validation, the method logs the failure and returns `None`.

The implementation intentionally rejects IP addresses. This ensures that a network address is not reported as the device's logical hostname.

### Timezone Retrieval

`get_timezone(&self) -> Option<String>` delegates to the IANA timezone provider. A successful lookup returns the provider's timezone string, such as an IANA identifier. Provider errors are logged and converted to `None`.

### Agent Version Retrieval

`get_agent_version(&self) -> Option<String>` reads the compile-time `OPENFRAME_VERSION` environment value and returns it as a `String` inside `Some`.

This method is not a runtime environment lookup: the Rust `env!` macro embeds the value during compilation. A build that does not define `OPENFRAME_VERSION` cannot successfully compile this source as written.

### Operating-System Retrieval

`get_os_type(&self) -> String` uses compile-time target selection:

- Windows targets return `WINDOWS`.
- Every non-Windows target returns `MAC_OS`.

The current implementation therefore treats all non-Windows builds as `MAC_OS`, including targets that are not macOS. Consumers should preserve this behavior when interpreting the value, and maintainers should update the mapping if Linux or another operating system becomes a supported client target.

## Component Design

```mermaid
classDiagram
    class DeviceDataFetcher {
        +new() DeviceDataFetcher
        +get_hostname() Option~String~
        +get_timezone() Option~String~
        +get_agent_version() Option~String~
        +get_os_type() String
        -is_valid_hostname(name) bool
        -scutil_get(key) Option~String~
    }

    class HostnameProvider {
        +kernel_hostname()
        +macOS_scutil_fallbacks()
    }

    class TimezoneProvider {
        +get_timezone()
    }

    class BuildMetadata {
        +OPENFRAME_VERSION
    }

    class TargetConfiguration {
        +target_os
    }

    DeviceDataFetcher --> HostnameProvider : queries
    DeviceDataFetcher --> TimezoneProvider : queries
    DeviceDataFetcher --> BuildMetadata : reads
    DeviceDataFetcher --> TargetConfiguration : evaluates
```

`is_valid_hostname` is a private policy helper. It performs semantic filtering rather than DNS validation: it does not verify that the name resolves or that it conforms to every hostname grammar rule. `scutil_get` is compiled only for macOS and encapsulates command execution, exit-status handling, output trimming, and empty-output rejection.

## Data Collection Flow

```mermaid
flowchart TD
    Start["Request Device Attribute"] --> Choice{{"Which Attribute?"}}
    Choice -->|"Hostname"| Kernel["Read Kernel Hostname"]
    Kernel --> Valid["Validate Candidate"]
    Valid -->|"Valid"| HostnameResult["Return Hostname"]
    Valid -->|"Invalid Or Error"| MacCheck{{"macOS Build?"}}
    MacCheck -->|"Yes"| Local["Read LocalHostName And ComputerName"]
    Local --> LocalValid["Validate Fallback Candidate"]
    LocalValid -->|"Valid"| HostnameResult
    LocalValid -->|"No Candidate"| NoHostname["Return None"]
    MacCheck -->|"No"| NoHostname
    Choice -->|"Timezone"| Timezone["Read IANA Timezone"]
    Timezone --> TimezoneResult["Return Value Or None"]
    Choice -->|"Agent Version"| Build["Read Embedded Build Metadata"]
    Build --> VersionResult["Return Some Version"]
    Choice -->|"OS Type"| Target["Evaluate Target OS"]
    Target --> OsResult["Return WINDOWS Or MAC_OS"]
```

The methods are independent. A failure to resolve the hostname does not prevent timezone, version, or operating-system retrieval because each lookup is performed separately and returns its own result shape.

## Hostname Resolution Process

```mermaid
sequenceDiagram
    participant Caller
    participant Fetcher as DeviceDataFetcher
    participant Kernel as Hostname Provider
    participant Scutil as macOS scutil

    Caller->>Fetcher: get_hostname()
    Fetcher->>Kernel: Read system hostname
    Kernel-->>Fetcher: Candidate or error
    Fetcher->>Fetcher: Trim and validate candidate
    alt Candidate is valid
        Fetcher-->>Caller: Some(hostname)
    else Candidate is invalid or unavailable on macOS
        Fetcher->>Scutil: Read LocalHostName
        Scutil-->>Fetcher: Candidate or error
        Fetcher->>Fetcher: Append .local and validate
        alt LocalHostName is valid
            Fetcher-->>Caller: Some(hostname)
        else LocalHostName is invalid or unavailable
            Fetcher->>Scutil: Read ComputerName
            Scutil-->>Fetcher: Candidate or error
            Fetcher->>Fetcher: Validate ComputerName
            alt ComputerName is valid
                Fetcher-->>Caller: Some(hostname)
            else No valid candidate
                Fetcher-->>Caller: None
            end
        end
    else Candidate is invalid or unavailable on another target
        Fetcher-->>Caller: None
    end
```

The macOS fallback is conditional at compilation time. On non-macOS targets, no `scutil` process is launched and the method returns `None` after the primary provider fails or yields a rejected value.

## Logging And Failure Semantics

The module uses the `tracing` crate to make collection behavior observable:

- `info` records successful hostname resolution and the agent version.
- `debug` records successful timezone resolution.
- `warn` records provider failures, rejected hostname candidates, unsuccessful `scutil` commands, and complete hostname-resolution failure.

The methods do not panic for ordinary runtime lookup failures. Hostname and timezone failures become `None`, while operating-system detection always returns a string. The compile-time version requirement is the notable exception: missing `OPENFRAME_VERSION` is a build configuration failure rather than a recoverable runtime error.

## Integration Considerations

### Consumers

The fetcher is intended to be called by client services that construct device-facing reports or lifecycle messages. The module tree contains adjacent publishers for hostname, machine heartbeat, timezone, and operating-system information, but this component itself only supplies values; it does not define message subjects or publish to NATS.

### Platform Behavior

The implementation has explicit Windows and macOS behavior. Windows uses the normal hostname provider and reports `WINDOWS`. macOS can use `scutil` fallback names and reports `MAC_OS`. Other targets follow the non-Windows branch and currently report `MAC_OS` without macOS fallback commands.

### Configuration

No runtime configuration object is required. The only build-time input is `OPENFRAME_VERSION`. Hostname and timezone behavior depend on the operating system and the availability of the platform providers.

### Testing And Maintenance

Changes to hostname validation should preserve rejection of empty strings, IP addresses, `localhost`, and `localhost.localdomain`. Changes to platform handling should be reviewed together with every consumer that serializes or displays the `WINDOWS` and `MAC_OS` labels. If additional operating systems are supported, both `get_os_type` and the hostname fallback strategy should be extended deliberately rather than relying on the current non-Windows default.

## Dependency Summary

| Dependency Or Mechanism | Role | Failure Behavior |
| --- | --- | --- |
| Platform hostname provider | Primary hostname source | Logs a warning, then attempts macOS fallbacks where available |
| macOS `scutil` | Secondary hostname source | Skips failed or empty command results |
| `iana_time_zone` | System timezone source | Logs a warning and returns `None` |
| `OPENFRAME_VERSION` | Embedded agent build version | Missing value is a compile-time build failure |
| Rust target configuration | Operating-system label selection | Returns `WINDOWS` for Windows, `MAC_OS` otherwise |
| `tracing` | Diagnostic logging | Does not alter returned values |

## Source And Ownership

This module is implemented in the OpenFrame OSS Library's OpenFrame Client and consumed here through the `openframe_agent_lib` artifact. Consult the [upstream source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/device_data_fetcher.rs) when changing implementation details, platform behavior, or logging semantics.
