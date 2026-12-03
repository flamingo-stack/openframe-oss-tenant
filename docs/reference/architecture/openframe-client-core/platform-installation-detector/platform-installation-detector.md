# Platform Installation Detector

The Platform Installation Detector module identifies whether a managed tool is already installed as a system service. It is part of the OpenFrame client core supplied by the OpenFrame OSS Library and executed by this repository's OpenFrame client. The module exposes one public operation, `detect_actual_installation`, and delegates service-specific detection to platform-conditional code.

Source implementation: [installation_detector.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/installation_detector.rs).

## Purpose And Scope

The detector answers a narrow question: given a tool identifier, its download and installation configuration, and the client's directory manager, can the client confirm an existing service installation?

It currently:

- Handles configurations whose installation type is `Service`.
- Returns an `Installation::Service` record when the configured service is found.
- Derives the expected executable path through `DirectoryManager`.
- Uses macOS launch-daemon files and Windows services as detection signals.
- Returns `None` when the service name is absent, the service cannot be found, or the installation type is `GuiApp` or `Standard`.

It does not install, start, stop, repair, or remove services. It also does not perform detection for GUI applications or standard installations in the current implementation.

## Architectural Context

The module sits between tool installation metadata and operating-system service discovery. `DownloadConfiguration` supplies the installation mode, service name, and target filename. `DirectoryManager` resolves the executable path that should be associated with a detected service. The resulting `Installation` value can then be consumed by broader tool-management workflows.

The implementation is supplied by the `openframe_agent_lib` client artifact from the OpenFrame OSS Library. In this repository, the artifact is consumed through the OpenFrame client runtime; the repository's ecosystem metadata pins the related OpenFrame OSS Library Maven dependencies to version `7.0.11` and the client library dependency to `v0.0.5` where applicable.

```mermaid
flowchart LR
    Config["DownloadConfiguration"] --> Detector["detect_actual_installation"]
    Dirs["DirectoryManager"] --> Detector
    Detector --> Platform["Platform-specific service lookup"]
    Platform --> Result["Installation::Service or None"]
```

## Public API

### `detect_actual_installation`

Signature:

```rust
pub fn detect_actual_installation(
    tool_id: &str,
    config: &DownloadConfiguration,
    directory_manager: &DirectoryManager,
) -> Option<Installation>
```

Parameters:

- `tool_id`: Identifies the managed tool. It is used in diagnostic logging when a service is detected and when resolving the tool executable path.
- `config`: Provides the installation type, optional service name, and target filename.
- `directory_manager`: Resolves the expected executable path for the tool.

Return value:

- `Some(Installation::Service { ... })` when a supported service installation is detected.
- `None` when the installation type is not supported by this detector, the service name is missing, or no matching service is found.

The returned service record contains the configured service name and an executable path computed by `get_tool_executable_path`. The path is represented as a string after conversion from the platform path type.

## Detection Flow

The public function first dispatches on `config.installation_type`:

- `InstallationType::Service` calls the private service detector.
- `InstallationType::GuiApp` returns `None`.
- `InstallationType::Standard` returns `None`.

The service detector requires `config.service_name`. If the service name is not present, the `?` operator exits immediately with `None`.

```mermaid
flowchart TD
    Start["Receive tool configuration"] --> Type{"Installation type?"}
    Type -->|"Service"| Name["Read configured service name"]
    Type -->|"GuiApp"| NoGui["Return None"]
    Type -->|"Standard"| NoStandard["Return None"]
    Name --> Present{"Service name present?"}
    Present -->|"No"| NoName["Return None"]
    Present -->|"Yes"| Platform{"Supported platform?"}
    Platform -->|"macOS"| LaunchDaemon["Check launch daemon plist"]
    Platform -->|"Windows"| WindowsService["Check Windows service"]
    Platform -->|"Other Unix"| OtherUnix["No service lookup"]
    LaunchDaemon --> Found{"Service found?"}
    WindowsService --> Found
    OtherUnix --> Missing["Return None"]
    Found -->|"No"| Missing
    Found -->|"Yes"| Path["Resolve tool executable path"]
    Path --> Detected["Return Installation::Service"]
```

## Platform Behavior

### macOS

For a service installation, the detector constructs the launch-daemon path:

```text
/Library/LaunchDaemons/{service_name}.plist
```

It checks whether that path exists. An existing file is treated as evidence of the service installation. The detector then resolves the executable path using the configured tool identifier and target filename, logs the detection, and returns an `Installation::Service` value.

The macOS branch uses `std::path::Path` for the existence check. The implementation imports `Path` even in builds where the macOS-only branch is not compiled, so the import is explicitly permitted to remain unused on other targets.

### Windows

On Windows, the detector calls `crate::platform::system_service::service_exists(service_name)`. A positive result is treated as evidence that the configured Windows service exists. The detector then resolves the executable path, logs the detection, and returns an `Installation::Service` value.

This module relies on the platform system-service implementation for the Windows service lookup. It does not itself inspect service state, startup configuration, executable registration, or service health.

### Other Unix Platforms

On Unix platforms other than macOS, the service branch intentionally performs no lookup. The code references the inputs to avoid unused-variable warnings and returns `None`.

Consequently, a service may exist on another Unix platform without being recognized by this module. This is a limitation of the current implementation rather than evidence that the service is absent.

## Component Interaction

The detector has a small dependency surface:

| Component | Role | Interaction |
|---|---|---|
| `DownloadConfiguration` | Installation metadata | Selects the detection branch and supplies the service name and target filename. |
| `InstallationType` | Installation mode | Determines whether detection is attempted. |
| `DirectoryManager` | Client path abstraction | Produces the expected executable path for a detected tool. |
| `Installation` | Installation model | Carries the detected service name and executable path to callers. |
| `system_service::service_exists` | Windows platform adapter | Reports whether a named Windows service exists. |
| `tracing::info` | Diagnostic logging | Records successful service detections with the tool identifier. |

```mermaid
sequenceDiagram
    participant Caller
    participant Detector
    participant Config as DownloadConfiguration
    participant Platform as Platform lookup
    participant Dirs as DirectoryManager

    Caller->>Detector: detect_actual_installation(tool_id, config, directory_manager)
    Detector->>Config: Read installation_type and service_name
    Detector->>Platform: Check launch daemon or Windows service
    Platform-->>Detector: Found or not found
    alt Service found
        Detector->>Dirs: get_tool_executable_path(tool_id, target_file_name)
        Dirs-->>Detector: Executable path
        Detector-->>Caller: Installation::Service
    else Service not found or unsupported
        Detector-->>Caller: None
    end
```

## Data And Invariants

The detector preserves the configured service name when constructing the result. It does not discover or normalize a service name from the operating system.

The executable path is always derived from the `DirectoryManager` only after a matching service has been found. The detector passes the configured target filename as the optional filename argument. The resulting path is converted with `to_string_lossy`, so the returned value is a string representation even when the underlying platform path contains values that cannot be represented losslessly in UTF-8.

The detector uses `Option<Installation>` rather than an error result. Therefore, callers cannot distinguish from this function alone between:

- An unsupported installation type.
- A missing service name.
- An unsupported Unix platform.
- A service that is not present.

## Operational Logging

Successful detections emit an informational tracing event containing the tool identifier. The message identifies the detected service path or service name depending on the platform:

- macOS logs the launch-daemon path.
- Windows logs the Windows service name.

No log event is emitted for an absent service name, an unsupported installation type, an unsupported Unix platform, or a failed lookup.

## Failure And Edge Cases

- **Missing service name:** The service branch exits without attempting platform discovery.
- **GUI application:** The function returns `None`; GUI bundle detection belongs to another platform concern.
- **Standard installation:** The function returns `None`; the detector does not infer standard file-based installations.
- **Missing macOS plist:** The function returns `None` even if the executable exists elsewhere.
- **Missing Windows service:** The function returns `None` based on `service_exists`.
- **Other Unix operating systems:** No service check is performed.
- **Path conversion:** The executable path is returned using lossy string conversion, which may replace non-UTF-8 path data.
- **Service health:** Existence alone is sufficient for a positive result; running state and health are not checked here.

## Extension Guidance

Changes to this module should preserve the distinction between detecting an installation and managing it. A new platform detector should be added behind an appropriate compile-time target guard and should return the same `Option<Installation>` shape. If detection needs to report permissions, malformed metadata, or platform query failures, the API would need an explicit error model rather than silently mapping those conditions to `None`.

When adding support for another installation type, update the dispatch in `detect_actual_installation` and define the platform-specific evidence required to avoid treating an incomplete installation as present. Executable-path resolution should continue to use `DirectoryManager` so platform path rules remain centralized.

## Summary

Platform Installation Detector is a focused, platform-aware lookup used by the OpenFrame client to recognize existing service installations. It supports macOS launch daemons and Windows services, returns a normalized `Installation::Service` model with the expected executable path, and deliberately leaves GUI, standard, and non-macOS Unix detection to other components or future implementations.
