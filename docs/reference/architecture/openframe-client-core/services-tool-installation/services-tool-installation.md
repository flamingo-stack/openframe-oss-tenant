# Services Tool Installation

## Introduction

The Services Tool Installation module installs, repairs, and reinstalls managed tools on an OpenFrame client host. It is implemented by `ToolInstallationService` in the OpenFrame OSS Library and runs as part of the Rust `openframe_client` artifact consumed by OpenFrame OSS Tenant.

The service coordinates the complete local lifecycle for a tool installation:

- Selects a download configuration for the current operating system.
- Rejects installations that require a newer operating-system version.
- Detects already-installed or partially installed tools and chooses a no-op, repair, or reinstall path.
- Stops running tools, services, and child processes before replacing files.
- Downloads the main executable and optional assets from GitHub or the Tool API.
- Runs an optional installer command with a five-minute execution limit.
- Verifies that service-based tools are actually running.
- Persists the installed-tool record.
- Starts the tool and its connection processing.
- Publishes installed-agent and installed-asset notifications.

The implementation is an orchestration service rather than a standalone downloader. Its behavior depends on the client’s directory, process, service, registry, persistence, networking, and messaging services.

## Ownership And Runtime Context

The implementation is supplied by the OpenFrame OSS Library at version `7.0.11` through the `openframe_agent_lib` Cargo dependency. The source used for this documentation is [`tool_installation_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_installation_service.rs).

Within the OpenFrame client, an incoming `ToolInstallationMessage` is reserved by the command-handling and delivery layers before `install_reserved` is called. The `ToolOpGuard` passed to that method represents the reserved tool operation. The method returns a `ToolChange` describing whether installation completed or was rejected because the operating system is unsupported.

## Architecture Overview

The module sits between installation messages and the platform-specific mechanisms that make a tool runnable. `ToolInstallationService` owns the orchestration policy, while specialized services perform downloading, path resolution, process termination, state persistence, and post-install startup.

```mermaid
flowchart LR
    Message["Tool Installation Message"] --> Gate["Operating System Gate"]
    Gate --> Install["Tool Installation Service"]
    Install --> Download["GitHub Download Service"]
    Install --> Assets["Tool API Client"]
    Install --> Paths["Directory Manager"]
    Install --> Kill["Tool Kill Service"]
    Install --> Commands["Command Parameter Resolvers"]
    Install --> Registry["Installed Tools Service"]
    Install --> Run["Tool Run Manager"]
    Install --> Connection["Tool Connection Processing"]
    Install --> Publish["Installed Agent Publisher"]
    Install --> Host["Managed Tool Host"]
```

### Primary Responsibilities

`ToolInstallationService` has three public construction or execution responsibilities:

| Component | Responsibility |
| --- | --- |
| `new` | Builds the service from its collaborators and ensures the secured directory structure exists. |
| `install_reserved` | Applies the operating-system gate, invokes the installation workflow, and returns a `ToolChange`. |
| `install_inner` | Executes the complete installation, repair, or reinstall workflow. This is private and is reached through `install_reserved`. |

The service also contains private helpers for selecting the installation mechanism, resolving executable paths, setting Unix permissions, and converting download metadata into the persisted `Installation` model.

## Collaborator Model

The constructor receives the following collaborators:

| Collaborator | Use During Installation |
| --- | --- |
| `GithubDownloadService` | Selects OS-specific download configurations and downloads or extracts the main tool and GitHub-hosted assets. |
| `ToolApiClient` | Retrieves server-generated or Tool API assets. |
| `ToolCommandParamsResolver` | Resolves placeholders in installation and uninstallation command arguments, and detects missing command assets. |
| `ToolUrlParamsResolver` | Resolves URL parameters before a Tool API asset request. |
| `InstalledToolsService` | Reads, updates, and saves the local installed-tool record. |
| `DirectoryManager` | Provides application-support, tool, executable, and asset paths and checks whether artifacts exist. |
| `ToolRunManager` | Starts the newly installed tool and preserves supervisor tracking during reinstall. |
| `ToolConnectionProcessingManager` | Starts connection processing for the newly installed tool. |
| `AgentConfigurationService` | Supplies the machine identifier used for installation notifications. |
| `InstalledAgentMessagePublisher` | Publishes installed-tool and installed-asset events. |
| `ToolKillService` | Stops tools, services, child processes, and asset processes before replacement. |
| `ToolConnectionService` | Removes stale connection state during reinstall. |
| `ToolOpGuard` | Marks the reserved tool operation held by the caller. The service receives it to preserve operation ownership while the asynchronous workflow runs. |

Construction calls `DirectoryManager::ensure_directories`. A failure is treated as unrecoverable at construction time because later installation steps require the secured directory layout.

## Installation Lifecycle

The normal path begins with a reserved installation message and ends after the tool is persisted, started, connected, and reported.

```mermaid
sequenceDiagram
    participant Listener as Command Listener
    participant Service as Installation Service
    participant Gate as OS Gate
    participant Download as Download Service
    participant Host as Tool Host
    participant Store as Installed Tools Store
    participant Publisher as Message Publisher
    Listener->>Service: install_reserved(message, operation guard)
    Service->>Gate: Check current OS against download configurations
    Gate-->>Service: Supported or not supported
    Service->>Download: Resolve current OS and effective version
    Download-->>Service: Selected download configuration
    Service->>Host: Stop processes and clear old installation
    Service->>Download: Download and install main executable
    Download-->>Service: Executable path
    Service->>Host: Download assets and run installer command
    Host-->>Service: Installation result
    Service->>Store: Save installed tool as Installed
    Service->>Host: Start tool and process its connection
    Service->>Publisher: Publish installed-agent message
    Service-->>Listener: ToolChange Done
```

### Operating-System Gate

Before any destructive action, `install_reserved` calls `os_version_shortfall` with the message’s download configurations and the current operating-system version. If a shortfall is returned, the service logs the reason and returns `ToolChange::NotSupported` without changing files or the installed-tool record.

This ordering is important: an unsupported tool must not stop an existing installation or remove its directory.

### Existing Installation Detection

For a non-reinstall request, the service first reads the existing `InstalledTool` record:

1. If no record exists, installation proceeds normally.
2. If the record is in `Installing`, the service treats it as an interrupted installation and repairs it.
3. If the record exists but the executable is missing, the service repairs the installation.
4. If a required command asset is missing, the service repairs the installation.
5. If the record and required artifacts are present, the request is a no-op.

The no-op check avoids requiring a download configuration for a repeated installation of a healthy tool.

## Reinstall And Cleanup Semantics

A reinstall is deliberately more destructive than a repair. The service resolves the new download configuration before stopping or deleting the existing installation, so invalid configuration fails before destructive work begins.

The reinstall sequence is:

1. Mark the existing record as `Installing`.
2. Stop the installed tool.
3. Run the configured uninstallation command when an executable and command arguments are available.
4. Enforce a five-minute timeout on that external command.
5. Stop processes again by executable path and then by the complete tool-directory path. The directory-wide stop catches child processes that may hold files open.
6. Remove the existing tool directory with retry behavior.
7. Delete stale tool-connection state.
8. Remove Fleet Orbit state when reinstalling.
9. Recreate the tool directory and continue with download.

The service intentionally does not clear `ToolRunManager` tracking during reinstall. The existing supervisor is expected to resume with the new binary. Clearing that entry could cause a second supervisor to start and create competing processes.

If a registry record is absent during a reinstall, the cleanup path still clears the on-disk directory after confirming that holders are stopped. If a service cannot be cleared, installation aborts rather than overwriting a live service. The installed record remains in `Installing`, allowing a later delivery attempt to retry.

## Download And Installation Types

The selected `DownloadConfiguration` determines how the main executable is installed:

| Installation Type | Main Installation Behavior | Persisted Model |
| --- | --- | --- |
| `Standard` | Downloads into the tool-specific application-support directory. | `Installation::Standard` with an optional executable path. |
| `Service` | Downloads into the tool-specific directory and associates the executable with a system service. | `Installation::Service` with a required service name and executable path. |
| `GuiApp` | On macOS, installs into `/Applications`; on other platforms, downloads into the tool directory and resolves an absolute executable path. | `Installation::GuiApp` with an executable path and optional bundle identifier. |

`resolve_executable_path` treats GUI application paths as already absolute. Standard and service paths are resolved through `DirectoryManager`, which keeps the persisted path consistent with the client’s platform layout.

For service installations, the service name can come from the resolved download configuration or the installation message. `build_installation` rejects a service configuration without a service name and rejects a GUI application configuration without an executable path.

## Asset Processing

A tool installation may include additional `Asset` entries. Each asset has a current-OS filename configuration and an `AssetSource`:

- `ToolApi` assets are downloaded through `ToolApiClient` after `ToolUrlParamsResolver` expands path parameters.
- `Github` assets use an OS-specific download configuration and the effective version override before extraction.

The service writes assets below the tool-specific asset directory. Existing artifacts are reused, except that Tool API assets are refreshed during reinstall because they may contain server-generated configuration such as a mesh configuration file.

Executable assets receive platform-appropriate treatment:

- On Unix, the service applies mode `0755`.
- On all platforms, it attempts to harden the executable through the file ACL layer.
- A running process associated with an executable asset is stopped before the asset is replaced.

Executable assets with a declared version produce an installed-asset notification. Asset notification failure is different from the final installed-agent notification: asset publication is part of asset processing and can fail the installation, while the final installed-agent publication is best effort.

## Installer Command Execution

After the main executable and assets are available, the message’s optional `installation_command_args` are resolved and executed using the installed executable. Before execution, the service stops matching tool processes and removes an existing service registration when the installation type is `Service`.

External installer commands have these safeguards:

- The child process uses `kill_on_drop`.
- The command is limited by `TOOL_COMMAND_TIMEOUT_SECS`, which is 300 seconds.
- Non-zero exit status returns an error containing the status, standard output, and standard error.
- A timeout returns an error and prevents the installation from being recorded as complete.
- On Windows, file-lock diagnostics are collected when process execution fails.

The same five-minute limit applies to the optional uninstallation command used before reinstall. A timed-out uninstallation is logged and the reinstall continues, but failure to clear the tool directory or service later aborts the reinstall safely.

## Service Verification And Persistence

For a service installation, a successful installer exit code is not sufficient. The service calls `verify_service_running` and only records the tool as installed after the system service is confirmed to be running. This prevents a stopped or wedged service from being represented as healthy.

The persisted `InstalledTool` contains:

- Tool agent and tool identifiers.
- Tool type and requested version.
- Run-command and tool-agent command arguments.
- Optional uninstallation command arguments.
- The resolved `Installation` variant.
- An initially empty asset list.
- `ToolRecordState::Installed`.

The record is saved through `InstalledToolsService`. If saving fails, the workflow returns an error instead of starting and reporting a tool whose local state cannot be recovered reliably.

## Post-Installation Activation

Once persistence succeeds, the service performs two activation steps:

1. `ToolRunManager::run_new_tool` starts or supervises the tool.
2. `ToolConnectionProcessingManager::run_new_tool` processes the connection for the newly installed tool.

On Windows GUI application installations, the service additionally attempts to register per-user logon autorun information and persist GUI launch arguments. These registry operations are warning-only and do not fail an otherwise successful installation.

The final installed-agent message is also best effort. If the machine identifier cannot be read, or publication fails, the service logs a warning but keeps the installation successful because the local tool is already installed and running.

## State And Failure Behavior

The workflow uses the installed-tool state to make interrupted operations recoverable:

- Existing tools are marked `Installing` before repair or reinstall cleanup.
- Any error before the final save leaves the operation incomplete rather than falsely recording `Installed`.
- A later installation message can repair a missing executable, missing asset, stale directory, or interrupted record.
- A service that cannot be stopped or cleared is not overwritten.
- A timed-out external command terminates its child process and returns control to the delivery layer.

The operation guard and surrounding delivery system are responsible for redelivery behavior. The installation service reports errors; it does not implement message acknowledgement or retry scheduling itself.

## Security And Reliability Considerations

The module protects the host and installation state through several controls:

- It validates operating-system support before destructive changes.
- It resolves and validates the current-OS download configuration before cleanup.
- It stops processes by executable and directory path to reduce file-lock races.
- It verifies service liveness before persisting success.
- It applies executable permissions only to assets marked executable.
- It uses hardened executable handling after writing assets.
- It bounds external command execution to prevent a hung installer from holding the tool-operation marker indefinitely.
- It preserves supervisor tracking during reinstall to avoid duplicate tool processes.
- It treats telemetry publication as secondary to local installation correctness at the final reporting step.

## Operational Scenarios

### New Standard Tool

A message with a supported Standard download configuration creates the tool directory, downloads the executable, runs any optional installer command, saves the installed record, starts the tool, and begins connection processing.

### Repeated Healthy Installation

A repeated non-reinstall message returns successfully without downloading when the installed record, executable, and required command assets are present.

### Interrupted Installation

If the installed record is `Installing`, or an expected artifact is missing, the service uses the normal installation path to repair the tool. It does not assume that a registry record proves that the binary is usable.

### Service Installation That Does Not Start

If the installer exits successfully but the service is not running, post-install verification fails. The tool is not recorded as `Installed`, preserving a retryable state.

### Unsupported Operating System

The service returns `ToolChange::NotSupported` before stopping the current tool or modifying its files.

### Installer Timeout

A command that runs longer than five minutes is terminated through `kill_on_drop`, reported as an error, and left out of the successful persistence path.

## Observability

The implementation uses structured tracing around the tool agent identifier and logs each major phase, including:

- OS shortfalls and no-op decisions.
- Repair and reinstall detection.
- Process and service cleanup.
- Download and asset paths.
- Installer command output and failures.
- Service verification.
- Persistence, startup, connection processing, and message publication.

When diagnosing an installation, correlate the tool agent identifier across client logs, installed-tool state, tool-operation delivery records, and the installed-agent message stream. On Windows, file-lock diagnostics are emitted for relevant process execution failures.

## Design Boundaries

This module does not define the remote API contract for creating installation messages, the delivery acknowledgement protocol, package-manager operations, or tool runtime supervision. Those concerns belong to the surrounding client services and the server-side OpenFrame modules represented in the module tree.

The module also does not implement a general rollback transaction. It minimizes destructive risk by resolving configuration first, stopping processes before replacement, verifying services after installation, and retaining `Installing` state for retry. A failed installation may therefore leave downloaded files or a partially populated directory, which the next repair or reinstall is expected to clean up.

## Summary

Services Tool Installation is the client-side installation coordinator for managed OpenFrame tools. Its central invariant is that a tool is not considered successfully installed until the executable and required assets are present, optional installation commands have completed, service installations are running, the installed record is persisted, and the runtime and connection managers have been notified. Its repair-aware state handling, process cleanup, platform-specific path resolution, and bounded command execution make installation repeatable across Standard, Service, and GUI application tools.