# Device Data Fetcher

The Device Data Fetcher module is a small, read-only Rust service component used by the OpenFrame client. It gathers identity and platform metadata from the local machine for use by higher-level client services and publishers. The module resolves the hostname, system timezone, agent version, and operating-system type without maintaining mutable state or making network calls.

The implementation is supplied by the OpenFrame OSS Library and runs as part of the client-side `openframe_agent_lib` artifact. The source is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/device_data_fetcher.rs).

## Responsibilities

The Device Data Fetcher provides four metadata operations:

- **Hostname resolution** through the operating-system hostname facility, with macOS-specific fallbacks.
- **Timezone detection** through the IANA timezone library.
- **Agent version reporting** from the compile-time `OPENFRAME_VERSION` value.
- **Operating-system classification** as `WINDOWS` or `MAC_OS`.

It intentionally does not persist values, contact OpenFrame services, publish messages, or update device state. Callers decide when to collect the values and which message or service should consume them.

## Module Position

The module belongs to the `openframe-client-core` service layer in the OpenFrame OSS Library. This repository consumes that client functionality through the pinned `openframe_agent_lib` Cargo artifact, version `v0.0.5`.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> DeviceDataFetcher["Device Data Fetcher"]
    DeviceDataFetcher --> HostnameSource["Kernel Hostname"]
    DeviceDataFetcher --> MacOSSource["macOS scutil Fallback"]
    DeviceDataFetcher --> TimezoneSource["IANA Timezone Library"]
    DeviceDataFetcher --> VersionSource["OPENFRAME_VERSION"]
    DeviceDataFetcher --> OsSource["Compile-Time OS Target"]
    DeviceDataFetcher --> MetadataConsumers["Client Metadata Consumers"]
```

The runtime-facing boundary is the `DeviceDataFetcher` value. Its constructor creates a stateless instance, and its methods perform local reads when called.

## Public API

### `new`

`new` constructs a `DeviceDataFetcher`. The type contains no fields, so construction does not read the operating system or perform validation. The type also implements `Default` by delegating to `new`.

### `get_hostname`

`get_hostname` returns an optional hostname string. Resolution follows this order:

1. Read the hostname using the platform hostname facility.
2. Trim the returned value.
3. Accept it only when it is non-empty, is not an IP address, and is not `localhost` or `localhost.localdomain`.
4. On macOS, query `LocalHostName` with `/usr/sbin/scutil` and append `.local`.
5. If that does not produce a valid value, query the macOS `ComputerName` value.
6. Return `None` when all sources fail or contain unusable values.

The method logs successful resolution at info level, rejected values and failures at warning level, and does not throw an error to the caller. An IP address is deliberately rejected because the method is intended to provide a device name rather than a network address.

### `get_timezone`

`get_timezone` uses the IANA timezone detector and returns the resolved timezone identifier, such as an operating-system-provided IANA name. A successful lookup is logged at debug level. If the detector fails, the method logs a warning and returns `None`.

The method does not synthesize a default timezone. This allows callers to distinguish an unavailable timezone from a successfully detected value.

### `get_agent_version`

`get_agent_version` returns the agent version compiled into the client through the `OPENFRAME_VERSION` environment value. Because the value is supplied through Rust's compile-time environment mechanism, this method returns an `Option<String>` for API consistency but does not contain a runtime failure branch in the implementation.

The resolved version is logged at info level.

### `get_os_type`

`get_os_type` maps the compile-time target to a protocol-facing string:

| Target condition | Returned value |
|---|---|
| Windows | `WINDOWS` |
| Any non-Windows target supported by this implementation | `MAC_OS` |

The current implementation treats every non-Windows build as `MAC_OS`. Callers and maintainers should therefore regard this as the module's existing wire classification, not as a general-purpose operating-system enumeration.

## Architecture and Dependencies

The module has a deliberately narrow dependency surface. It uses standard Rust facilities for string and IP-address validation, the `hostname` crate for the primary hostname lookup, `iana_time_zone` for timezone detection, and `tracing` for diagnostic output. The macOS fallback invokes the system `scutil` command only when the primary hostname lookup is unavailable or invalid.

```mermaid
flowchart TD
    Fetcher["DeviceDataFetcher"] --> HostnameCrate["hostname crate"]
    Fetcher --> TimezoneCrate["iana_time_zone crate"]
    Fetcher --> Tracing["tracing diagnostics"]
    Fetcher --> StdLib["Rust standard library"]
    Fetcher --> MacOSGate{{"macOS target?"}}
    MacOSGate -->|"yes"| Scutil["/usr/sbin/scutil"]
    MacOSGate -->|"no"| NoFallback["No macOS fallback"]
```

The macOS helper is compiled only for macOS. It executes `scutil --get` with a fixed key, checks the process exit status, trims standard output, and ignores empty output. It does not accept arbitrary shell input from callers.

## Data Flow

The module exposes local observations as optional or normalized values. No value is cached, so repeated calls perform repeated local lookups and can reflect changes made between calls.

```mermaid
flowchart TD
    Start["Caller requests device data"] --> Select["Select metadata method"]
    Select --> HostnamePath["Hostname lookup"]
    Select --> TimezonePath["Timezone lookup"]
    Select --> VersionPath["Compile-time version lookup"]
    Select --> OsPath["Compile-time OS classification"]
    HostnamePath --> Validate["Trim and validate hostname"]
    Validate --> HostnameResult["Optional hostname"]
    TimezonePath --> TimezoneResult["Optional IANA timezone"]
    VersionPath --> VersionResult["Agent version"]
    OsPath --> OsResult["WINDOWS or MAC_OS"]
    HostnameResult --> Consumer["Caller-owned message or service"]
    TimezoneResult --> Consumer
    VersionResult --> Consumer
    OsResult --> Consumer
```

## Hostname Resolution Process

Hostname resolution is the only operation with a multi-stage fallback process. The primary source is preferred because it avoids spawning a process and represents the kernel's current hostname. macOS-specific sources are used only after that source fails validation.

```mermaid
flowchart TD
    Begin["Begin hostname resolution"] --> Kernel["Read kernel hostname"]
    Kernel --> KernelValid{{"Valid non-IP hostname?"}}
    KernelValid -->|"yes"| ReturnKernel["Return kernel hostname"]
    KernelValid -->|"no"| MacOSCheck{{"macOS build?"}}
    MacOSCheck -->|"no"| ReturnNone["Return None"]
    MacOSCheck -->|"yes"| LocalName["Read LocalHostName"]
    LocalName --> LocalValid{{"Valid value?"}}
    LocalValid -->|"yes"| ReturnLocal["Append .local and return"]
    LocalValid -->|"no"| ComputerName["Read ComputerName"]
    ComputerName --> ComputerValid{{"Valid value?"}}
    ComputerValid -->|"yes"| ReturnComputer["Return ComputerName"]
    ComputerValid -->|"no"| ReturnNone
```

A hostname is considered invalid when it is empty, parses as an IP address, or equals `localhost` or `localhost.localdomain`, without regard to letter case. The validation is intentionally conservative so that device metadata does not report a loopback or address-like identity as the device name.

## Component Interaction

The module is a leaf-like metadata provider. Higher-level client services can compose its independent methods with registration, heartbeat, timezone, operating-system, or client-information workflows. Those consumers are outside the supplied component code, so this document describes the integration boundary rather than assigning a specific publisher to each method.

```mermaid
sequenceDiagram
    participant Runtime as OpenFrame Client Runtime
    participant Fetcher as Device Data Fetcher
    participant OS as Operating System
    participant Library as Local Metadata Libraries
    Runtime->>Fetcher: Construct with new
    Runtime->>Fetcher: Request hostname
    Fetcher->>OS: Read hostname
    OS-->>Fetcher: Candidate hostname or error
    Fetcher-->>Runtime: Optional validated hostname
    Runtime->>Fetcher: Request timezone
    Fetcher->>Library: Detect IANA timezone
    Library-->>Fetcher: Timezone or error
    Fetcher-->>Runtime: Optional timezone
    Runtime->>Fetcher: Request version and OS type
    Fetcher-->>Runtime: Version and normalized OS value
```

## Error Handling and Observability

The API communicates availability through return values rather than exceptions:

- `get_hostname` returns `Some` only for a validated name and otherwise returns `None`.
- `get_timezone` returns `Some` for a successful IANA lookup and otherwise returns `None`.
- `get_agent_version` returns the compile-time version.
- `get_os_type` always returns the module's normalized classification.

Diagnostic behavior is method-specific:

- `info` records successful hostname resolution and the agent version.
- `debug` records successful timezone resolution.
- `warn` records lookup failures, invalid hostname candidates, failed macOS commands, and complete hostname failure.

Because the module has no persistence or retry loop, retry policy belongs to the caller. A caller that needs eventual availability can invoke the relevant method again at an appropriate lifecycle point.

## Operational Considerations

- Hostname values can change during the process lifetime because they are read on demand.
- Timezone detection can fail on misconfigured or unsupported host environments; consumers must handle `None`.
- The version is fixed at build time and changes only when the client is rebuilt with a different `OPENFRAME_VERSION` value.
- OS classification is compile-time rather than runtime probing.
- On macOS, `scutil` must be available at `/usr/sbin/scutil` for fallback hostname resolution.
- The module performs no network access and has no configuration keys of its own.

## Maintenance Guidance

When extending this module, preserve the distinction between local observation and higher-level reporting. New methods should preferably remain side-effect-free and return explicit absence when a platform value cannot be obtained. Platform-specific code should remain behind compile-time gates, and any new externally visible value should be documented with its normalization and failure behavior.

Changes to hostname validation should be reviewed carefully because the current rules prevent loopback names and IP addresses from becoming device identities. Changes to `get_os_type` should also be coordinated with consumers that depend on the exact `WINDOWS` and `MAC_OS` strings.

## Source and Ownership

The implementation documented here is maintained in the OpenFrame OSS Library and is consumed by this repository's OpenFrame client. The authoritative source file is [device_data_fetcher.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/device_data_fetcher.rs).