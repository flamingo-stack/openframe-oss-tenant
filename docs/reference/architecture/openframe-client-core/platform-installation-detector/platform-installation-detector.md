# Platform Installation Detector

The Platform Installation Detector identifies whether a managed tool is already installed as a platform service. It is a small, platform-aware component in the OpenFrame client runtime. The detector receives a tool identifier, its download and installation configuration, and a `DirectoryManager`, then returns an `Installation` model when the configured service can be found.

The implementation is provided by the OpenFrame OSS Library's `openframe_agent_lib` artifact and is run by the OpenFrame client in this repository. The source is [installation_detector.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/installation_detector.rs).

## Purpose And Scope

The Platform Installation Detector answers a narrow operational question:

> Does the configured service installation already exist on this machine?

It does not install, start, stop, repair, or remove a service. It also does not inspect the executable on disk directly. When a service is found, it constructs an `Installation::Service` value and derives the expected executable path through the supplied `DirectoryManager`.

The detector currently supports service detection on macOS and Windows. Non-service installation types and non-macOS Unix targets return no detection result in the provided implementation.

## Module Context

The detector belongs to the OpenFrame client platform layer. Its inputs come from the tool installation model and platform directory abstraction, while its result is consumed by higher-level tool installation and reconciliation code.

```mermaid
flowchart LR
    Config["Download Configuration"] --> Detector["Platform Installation Detector"]
    Directories["Directory Manager"] --> Detector
    Detector --> Installation["Installation Model"]
    Installation --> Reconciliation["Tool Installation Reconciliation"]
    Platform["Operating System"] --> Detector
```

The implementation is part of the upstream `openframe_agent_lib` client library at version `v0.0.5`, which this repository consumes for client runtime behavior. The detector's source file is therefore maintained outside this repository, while the resulting behavior is part of the client deployed by this repository.

## Core API

### `detect_actual_installation`

`detect_actual_installation` is the public entry point:

```text
fn detect_actual_installation(
    tool_id: &str,
    config: &DownloadConfiguration,
    directory_manager: &DirectoryManager,
) -> Option<Installation>
```

Its parameters have these roles:

| Parameter | Role |
| --- | --- |
| `tool_id` | Identifies the managed tool for diagnostic logging and executable-path resolution. |
| `config` | Supplies the installation type, optional service name, and target executable filename. |
| `directory_manager` | Resolves the expected tool executable path when a service is detected. |

The return value is optional:

- `Some(Installation::Service { ... })` means the configured service was found.
- `None` means the installation type is unsupported by this detector, the service name is missing, or the platform-specific service lookup did not find a match.

## Detection Algorithm

The public function dispatches on `config.installation_type`.

```mermaid
flowchart TD
    Start["Start Detection"] --> Type{"Installation Type?"}
    Type -->|"Service"| Service["Detect Service"]
    Type -->|"GUI App"| NoGui["Return None"]
    Type -->|"Standard"| NoStandard["Return None"]
    Service --> Name{"Service Name Present?"}
    Name -->|"No"| NoName["Return None"]
    Name -->|"Yes"| Platform{"Target Platform"}
    Platform -->|"macOS"| Plist["Check LaunchDaemon Plist"]
    Platform -->|"Windows"| WindowsService["Check Windows Service"]
    Platform -->|"Other Unix"| OtherUnix["No Service Lookup"]
    Plist --> Found{"Service Found?"}
    WindowsService --> Found
    OtherUnix --> NoMatch["Return None"]
    Found -->|"No"| NoMatch
    Found -->|"Yes"| Path["Resolve Tool Executable Path"]
    Path --> Result["Return Installation::Service"]
```

### Installation Type Dispatch

The detector handles the three installation types represented by the provided model:

| Installation Type | Behavior |
| --- | --- |
| `Service` | Delegates to the platform-specific service detector. |
| `GuiApp` | Returns `None`; GUI application detection is not implemented here. |
| `Standard` | Returns `None`; standard file-based detection is not implemented here. |

This dispatch is intentionally conservative. A missing result does not necessarily prove that a tool is absent; it means that this component did not recognize an installation using its supported checks.

## Platform-Specific Behavior

### macOS

For a service installation, the detector builds the LaunchDaemon path:

```text
/Library/LaunchDaemons/{service_name}.plist
```

It checks whether that path exists. If it exists, the detector logs the tool identifier and plist path, resolves the expected executable path through `DirectoryManager::get_tool_executable_path`, and returns an `Installation::Service` containing:

- The configured service name.
- The resolved executable path as a string.

The macOS check identifies the service by the presence of its LaunchDaemon plist. It does not validate plist contents, process state, launch status, or executable existence in this function.

### Windows

On Windows, the detector delegates service existence checking to `crate::platform::system_service::service_exists(service_name)`. If the service exists, it logs the tool identifier and service name, resolves the expected executable path through the directory manager, and returns an `Installation::Service` with the same two fields as the macOS path.

The Windows branch checks service registration rather than whether the service is currently running. Service lifecycle operations remain the responsibility of the platform system-service layer.

### Other Unix Targets

On Unix targets other than macOS, the service branch deliberately performs no lookup. It references the arguments only to avoid unused-variable warnings and returns `None`.

This means Linux and other non-macOS Unix systems require a future platform-specific implementation if service installation detection is needed there.

## Result Construction

The successful result has the following conceptual shape:

```text
Installation::Service {
    service_name: configured_service_name,
    executable_path: resolved_tool_executable_path,
}
```

The executable path is resolved only after the platform-specific service check succeeds. This avoids producing a service installation record for a service that was not found and keeps path construction centralized in `DirectoryManager`.

```mermaid
sequenceDiagram
    participant Caller
    participant Detector
    participant OS
    participant Dirs
    Caller->>Detector: detect_actual_installation(tool_id, config, directories)
    Detector->>Detector: Inspect installation type
    Detector->>OS: Check service registration or LaunchDaemon plist
    OS-->>Detector: Exists or does not exist
    alt Service exists
        Detector->>Dirs: Resolve tool executable path
        Dirs-->>Detector: Executable path
        Detector-->>Caller: Installation::Service
    else Service is absent
        Detector-->>Caller: None
    end
```

## Dependencies And Collaborators

The detector relies on a small set of models and platform services:

| Collaborator | Contribution |
| --- | --- |
| `DownloadConfiguration` | Provides `installation_type`, `service_name`, and `target_file_name`. |
| `Installation` | Represents the detected installation, specifically the `Service` variant. |
| `InstallationType` | Selects service, GUI application, or standard detection behavior. |
| `DirectoryManager` | Computes the expected executable path for the managed tool. |
| `system_service::service_exists` | Checks Windows service registration. |
| `tracing::info` | Records successful detection events. |
| `std::path::Path` | Checks the macOS LaunchDaemon plist path. |

The detector does not make network requests, persist state, invoke shell commands, or modify the filesystem. Its observable side effects are limited to informational logging and any path-resolution behavior encapsulated by `DirectoryManager`.

## Process States And Outcomes

The following table describes the meaningful outcomes from the caller's perspective:

| Condition | Outcome | Interpretation |
| --- | --- | --- |
| Installation type is `GuiApp` | `None` | This detector does not identify GUI app installations. |
| Installation type is `Standard` | `None` | This detector does not identify standard installations. |
| Installation type is `Service` but `service_name` is absent | `None` | There is no service identity to query. |
| macOS plist is absent | `None` | The expected LaunchDaemon registration was not found. |
| Windows service is absent | `None` | The named Windows service was not found. |
| Non-macOS Unix target | `None` | No service lookup is implemented for that target. |
| Supported service exists | `Some(Installation::Service)` | A service installation record can be used by higher-level reconciliation. |

A `None` result should therefore be treated as “not detected by this strategy,” not as a universal assertion that no installation exists.

## Integration With Tool Installation

The detector is most useful during tool installation reconciliation. A higher-level caller can use the result to distinguish a previously registered service from a missing service before deciding whether to install or update a tool.

```mermaid
flowchart TD
    Request["Tool Installation Request"] --> Config["Read Download Configuration"]
    Config --> Detect["Detect Actual Installation"]
    Detect --> Existing{"Existing Service Detected?"}
    Existing -->|"Yes"| Reconcile["Reconcile Existing Installation"]
    Existing -->|"No"| Install["Use Installation Workflow"]
    Reconcile --> Verify["Continue With Tool State Handling"]
    Install --> Verify
```

The detector itself does not define the subsequent action. This separation keeps platform discovery independent from installation, update, and service lifecycle policies.

## Logging And Observability

Successful service detections emit an informational tracing event containing the `tool_id`:

- On macOS, the event includes the detected LaunchDaemon plist path.
- On Windows, the event includes the detected service name.

No success log is emitted by this function when detection returns `None`. Callers that need to explain an unsuccessful detection must add context at a higher layer, because the detector intentionally collapses several causes into the same optional result.

## Platform And Build Considerations

The implementation uses conditional compilation:

- The macOS code is compiled only for `target_os = "macos"`.
- The Windows code is compiled only for `windows`.
- The fallback Unix block is compiled for Unix targets other than macOS.

This design prevents platform-specific APIs from being compiled into incompatible targets. It also means platform behavior must be evaluated with a build artifact targeting the platform under investigation; inspecting behavior on one operating system does not validate the other branches.

## Limitations And Extension Points

The current implementation has several deliberate boundaries:

1. GUI application detection always returns `None`.
2. Standard installation detection always returns `None`.
3. Non-macOS Unix service detection is not implemented.
4. macOS detection checks plist presence, but not service health or plist validity.
5. Windows detection checks service registration, but not running state or executable validity.
6. The executable path is derived from configuration and directory rules rather than read from the service registration itself.
7. Missing service names are handled as an ordinary negative result rather than an error.

Potential extensions should preserve the existing optional-result contract unless callers are deliberately migrated. A new platform detector should also keep discovery separate from lifecycle operations and should use `DirectoryManager` for path conventions rather than duplicating directory logic.

## Maintenance Guidance

When changing this module, verify the following behaviors on the relevant target platform:

- Service configurations with and without a service name.
- Existing and missing macOS LaunchDaemon plists.
- Existing and missing Windows services.
- Service configurations whose executable filename differs from the default.
- `GuiApp` and `Standard` configurations.
- Non-macOS Unix compilation and runtime behavior.
- Informational logs for successful detection.

The authoritative implementation is maintained in the OpenFrame OSS Library source linked above. Changes to this behavior may require updating the pinned upstream library consumed by the OpenFrame client runtime.
