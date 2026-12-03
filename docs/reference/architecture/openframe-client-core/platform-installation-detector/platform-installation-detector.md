# Platform Installation Detector

The Platform Installation Detector module determines whether a managed tool is already installed as a platform service. It receives a tool identifier, a download configuration, and a directory manager, then applies the platform-specific service-detection strategy selected at compile time.

The module is part of the OpenFrame client library and is supplied at runtime by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. Its single public operation is `detect_actual_installation`.

## Purpose and Scope

The Platform Installation Detector answers a narrow question: can the client identify an existing installation for the requested tool using the configured installation type and the operating system's service facilities?

Its behavior is intentionally conservative:

- Service installations are inspected using platform-specific checks.
- GUI application and standard installations currently produce no detected installation.
- A service configuration without a service name cannot be detected.
- A positive detection returns an `Installation::Service` value with the configured service name and the executable path calculated by the `DirectoryManager`.
- A negative or unsupported detection returns `None`.

The module detects state; it does not install, start, stop, remove, or repair a service.

## Module Position

The module belongs to the OpenFrame client platform layer. It consumes the tool's `DownloadConfiguration`, uses the platform `DirectoryManager` to derive the expected executable location, and returns the installation model used by the client’s installed-tool and update flows.

```mermaid
flowchart LR
    Config["Download Configuration"] --> Detector["Platform Installation Detector"]
    Tool["Tool Identifier"] --> Detector
    Directories["Directory Manager"] --> Detector
    Detector --> Installation["Installation Service Value"]
    Detector --> NoMatch["No Detection"]
    Detector -.-> Logging["Tracing Information"]
```

The implementation is provided by the OpenFrame OSS Library source file [installation_detector.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/installation_detector.rs).

## Public API

### `detect_actual_installation`

```rust
pub fn detect_actual_installation(
    tool_id: &str,
    config: &DownloadConfiguration,
    directory_manager: &DirectoryManager,
) -> Option<Installation>
```

#### Inputs

| Input | Role |
| --- | --- |
| `tool_id` | Identifies the managed tool. It is used for executable-path resolution and included in successful service-detection logs. |
| `config` | Supplies the `InstallationType`, optional service name, and target file name. |
| `directory_manager` | Resolves the expected executable path for a detected service. |

#### Output

The function returns one of two outcomes:

- `Some(Installation::Service { ... })` when a configured service is found on a supported platform.
- `None` when the installation type is not currently detectable, the service name is absent, or the platform check does not find the service.

A successful result contains:

- `service_name`: a clone of the configured service name.
- `executable_path`: the tool executable path calculated from `tool_id` and `config.target_file_name`, represented as a string.

## Detection Decision Tree

The public function delegates by installation type. Only the service branch has an implementation in the provided source.

```mermaid
flowchart TD
    Start["detect_actual_installation"] --> Type["Read installation type"]
    Type -->|"Service"| Service["Detect configured service"]
    Type -->|"GUI application"| Gui["Return None"]
    Type -->|"Standard"| Standard["Return None"]
    Service --> Name["Read optional service name"]
    Name -->|"Missing"| Missing["Return None"]
    Name -->|"Present"| Platform["Run target-platform check"]
    Platform -->|"Found"| Path["Resolve executable path"]
    Platform -->|"Not found"| NotFound["Return None"]
    Path --> Result["Return Installation Service"]
```

## Service Detection

The private `detect_service` helper first obtains `config.service_name`. Because the field is optional, the function exits immediately with `None` when no service name is configured. This prevents platform checks from using an invalid or incomplete service identity.

When a service name is available, compilation selects the platform-specific implementation.

### macOS

On macOS, the detector constructs the launch-daemon path:

```text
/Library/LaunchDaemons/{service_name}.plist
```

It checks whether that path exists. If the file exists, the detector logs the discovery, resolves the configured tool executable path, and returns an `Installation::Service` value.

The existence test identifies the launch daemon by its plist file. The function does not inspect whether the daemon is currently loaded or running.

### Windows

On Windows, the detector calls the platform service helper `service_exists(service_name)`. If the helper reports that the service exists, the detector logs the discovery, resolves the configured tool executable path, and returns an `Installation::Service` value.

The detector checks service existence only. It does not verify service runtime state, startup configuration, or executable health.

### Other Unix Platforms

On Unix platforms other than macOS, the service branch deliberately performs no detection. The compiled branch consumes the parameters and returns `None` after the platform-specific sections complete.

This means that the current implementation does not report existing service installations on those platforms, even when a service name is configured.

## Platform Interaction Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Detector as Platform Installation Detector
    participant Config as Download Configuration
    participant Platform as Platform Service API
    participant Dirs as Directory Manager

    Caller->>Detector: detect_actual_installation(tool_id, config, directories)
    Detector->>Config: Read installation type
    alt installation type is Service
        Detector->>Config: Read optional service name
        alt service name is missing
            Detector-->>Caller: None
        else service name is present
            Detector->>Platform: Check service or launch-daemon existence
            alt service exists
                Detector->>Dirs: Resolve tool executable path
                Dirs-->>Detector: Executable path
                Detector-->>Caller: Installation Service
            else service does not exist
                Detector-->>Caller: None
            end
        end
    else installation type is GUI application or Standard
        Detector-->>Caller: None
    end
```

## Data and Control Dependencies

### Download Configuration

`DownloadConfiguration` controls the initial branch through `installation_type`. For service installations, the detector also reads:

- `service_name`, which identifies the operating-system service or launch daemon.
- `target_file_name`, which contributes to the expected executable path.

The detector does not alter the configuration.

### Directory Manager

`DirectoryManager` supplies `get_tool_executable_path(tool_id, Some(&config.target_file_name))`. The resulting path is converted with `to_string_lossy` and stored as `Some(String)` in the returned installation record.

Consequently, a positive detection reports the path the client expects for the tool. It does not derive the path from the service manager’s registration metadata.

### Installation Model

The result uses the shared `Installation` model and currently constructs only its service variant:

```rust
Installation::Service {
    service_name,
    executable_path: Some(exec_path),
}
```

GUI and standard installation variants are not produced by this detector in the supplied implementation.

### Platform Service Facilities

The operating-system check is selected with Rust conditional compilation:

- `target_os = "macos"`: checks a launch-daemon plist path.
- `target_os = "windows"`: calls the platform service existence helper.
- `all(unix, not(target_os = "macos"))`: performs no detection.

This compile-time separation keeps unsupported platform APIs out of builds that cannot use them.

## Detailed Processing Flow

```mermaid
flowchart TD
    A["Receive tool ID, configuration, and directory manager"] --> B{"Installation type is Service?"}
    B -->|"No"| C["Return None"]
    B -->|"Yes"| D["Extract service name"]
    D --> E{"Service name exists?"}
    E -->|"No"| C
    E -->|"Yes"| F{"Supported service check finds a match?"}
    F -->|"No"| C
    F -->|"Yes"| G["Log detected service"]
    G --> H["Resolve expected executable path"]
    H --> I["Build Installation Service result"]
    I --> J["Return Some installation"]
```

## Logging Behavior

Successful service detections emit an informational tracing event containing the `tool_id` and the detected service location:

- On macOS, the logged location is the launch-daemon plist path.
- On Windows, the logged location is the Windows service name.

No success log is emitted for GUI, standard, missing-name, unsupported-platform, or not-found outcomes by this module.

## Failure and Edge-Case Behavior

| Situation | Result | Notes |
| --- | --- | --- |
| Installation type is `Service`, and `service_name` is absent | `None` | The optional service name is required for detection. |
| macOS plist does not exist | `None` | The detector does not search alternate plist locations. |
| Windows service does not exist | `None` | The detector relies on the platform service helper. |
| Unix platform other than macOS | `None` | No service detection path is implemented in this source. |
| Installation type is `GuiApp` | `None` | GUI application detection is not implemented here. |
| Installation type is `Standard` | `None` | Standard installation detection is not implemented here. |
| Service is found | `Some(Installation::Service)` | The executable path is derived from the directory manager, not read from service metadata. |

The function has no mutable state, does not perform network access, and does not modify the filesystem. Its principal observable effects are platform service existence checks and informational logging on successful detection.

## Relationship to the Client Lifecycle

The detector is a platform utility for code that needs to reconcile a configured tool with the local machine. It should be understood as a read-only discovery step that can support higher-level decisions such as whether a service-backed tool is already present or where the client expects its executable to reside.

Installation, service lifecycle management, executable replacement, and tool update orchestration are separate responsibilities in the OpenFrame client platform and service layers. The Platform Installation Detector supplies only the detected installation value and does not perform those operations itself.

## Operational Considerations

- Keep the configured service name synchronized with the platform registration name. A mismatch produces a false negative.
- Ensure the `DirectoryManager` is configured for the same installation layout used by the tool. A detected service can still be paired with an incorrect expected executable path if directory configuration is inconsistent.
- Treat `None` as “not detected by this strategy,” not as proof that no installation exists. GUI, standard, and non-macOS Unix service detection are intentionally absent from this implementation.
- Platform-specific behavior should be tested on the target operating system because conditional compilation changes the code path.

## Source Reference

The implementation documented here is defined in the OpenFrame OSS Library at [clients/openframe-client/src/platform/installation_detector.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/installation_detector.rs). The module is consumed by the OpenFrame OSS Tenant through the OpenFrame client artifact dependency.
