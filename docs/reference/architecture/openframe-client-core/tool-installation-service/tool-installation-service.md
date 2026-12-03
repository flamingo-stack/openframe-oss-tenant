# Tool Installation Service

The Tool Installation Service is the OpenFrame client component responsible for turning a remote tool-installation request into a runnable, persisted, and connected local tool. It coordinates platform-aware downloads, executable and configuration assets, process cleanup, installation commands, service verification, registry persistence, tool startup, connection processing, and installed-version reporting.

The implementation is provided by the `openframe_agent_lib` client library consumed by OpenFrame client applications. The source file is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_installation_service.rs).

## Purpose And Scope

The service handles the complete installation boundary for three installation modes:

- **Standard**: a conventional executable stored under the client application-support directory.
- **Service**: an executable installed and managed as an operating-system service.
- **GUI application**: an application bundle or GUI executable with platform-specific placement and, on Windows, autorun registration.

Its public entry point is `install_reserved`, which accepts a `ToolInstallationMessage` and a `ToolOpGuard`. The operation guard represents the caller's serialized tool operation. The method rejects unsupported operating systems before invoking the internal installation workflow and returns a `ToolChange` describing whether the change completed or was not supported.

The service does not itself define the remote message schema, download configuration model, installed-tool registry, or process supervisor. Instead, it orchestrates those collaborating services and models.

## Architectural Position

The service sits between command delivery and the local operating system. A remote installation message supplies the desired tool, version, download configurations, optional assets, command arguments, and installation metadata. The service resolves that request for the current machine, performs guarded filesystem and process operations, records the result, and starts the normal runtime and connection flows.

```mermaid
flowchart LR
    Message["Tool Installation Message"] --> Service["Tool Installation Service"]
    Service --> Download["GitHub Download Service"]
    Service --> ToolApi["Tool API Client"]
    Service --> Commands["Command And URL Resolvers"]
    Service --> Processes["Tool Kill Service"]
    Service --> Registry["Installed Tools Service"]
    Service --> Files["Directory Manager"]
    Service --> Runtime["Tool Run Manager"]
    Service --> Connections["Tool Connection Processing Manager"]
    Service --> Publisher["Installed Agent Message Publisher"]
    Service --> OperatingSystem["Local Operating System"]
```

## Collaborating Components

### Request And Configuration Models

`ToolInstallationMessage` is the installation request. The service uses its tool-agent identifier, tool identifier and type, requested version, effective version, run arguments, optional service name, installation and uninstallation arguments, download configurations, and optional assets.

`DownloadConfiguration` describes a platform-specific downloadable tool artifact. Its installation type, target filename, service name, bundle identifier, link, and version override determine how the artifact is selected and recorded.

`AssetSource` distinguishes assets downloaded from the Tool API from assets downloaded from GitHub. `LocalFilenameConfig` selects an asset filename for the current operating system.

`InstalledTool`, `Installation`, and `ToolRecordState` provide the durable local representation. The final record stores the requested version, executable identity, run and lifecycle arguments, installation mode, and an `Installed` state.

### Download And Asset Retrieval

`GithubDownloadService` selects a configuration for the current operating system, applies version overrides, downloads tool binaries, extracts archives when needed, and saves the primary artifact. `ToolApiClient` supplies server-generated assets such as tool-specific configuration files.

`ToolCommandParamsResolver` expands command arguments that contain tool-specific values. `ToolUrlParamsResolver` expands parameters in Tool API asset paths before retrieval.

### Local State And Process Control

`DirectoryManager` creates application directories, calculates tool and asset paths, finds executable paths, and checks whether artifacts already exist. `InstalledToolsService` reads and updates the installed-tool registry.

`ToolKillService` stops installed tools, processes associated with an executable or asset, and processes under a tool directory. `ToolRunManager` starts or resumes the tool's runtime supervisor. `ToolConnectionProcessingManager` initializes connection processing after a successful installation.

`ToolOpGuard` and the surrounding command-delivery system serialize tool operations. The implementation also uses a five-minute timeout for external install and uninstall commands so a hung subprocess cannot hold an operation indefinitely.

### Reporting And Identity

`AgentConfigurationService` supplies the machine identifier. `InstalledAgentMessagePublisher` reports the installed tool and executable asset versions after installation. Reporting failures are logged without making an otherwise successful tool installation fail.

## Installation Lifecycle

The main workflow resolves platform compatibility first, then avoids destructive work until it has selected a valid download configuration. Existing installations are either recognized as complete, repaired, or explicitly reinstalled.

```mermaid
flowchart TD
    Start["Receive Reserved Installation"] --> Gate{{"Supported Operating System?"}}
    Gate -->|"No"| Unsupported["Return Not Supported"]
    Gate -->|"Yes"| Inspect["Inspect Existing Tool Record And Artifacts"]
    Inspect --> Existing{{"Complete Installation And Assets Present?"}}
    Existing -->|"Yes, No Reinstall"| NoOp["Return Without Download"]
    Existing -->|"No Or Reinstall"| Resolve["Resolve Current-OS Download Configuration"]
    Resolve --> Cleanup["Stop Processes And Clear Old State"]
    Cleanup --> Download["Download Primary Tool And Assets"]
    Download --> Command["Run Optional Installation Command"]
    Command --> Verify["Verify Service When Applicable"]
    Verify --> Persist["Persist Installed Tool Record"]
    Persist --> StartTool["Start Tool Runtime"]
    StartTool --> Connect["Start Connection Processing"]
    Connect --> Publish["Publish Installed Tool Information"]
    Publish --> Done["Complete"]
```

## Entry Point And Guards

### `new`

The constructor receives the download, API, resolver, registry, directory, runtime, connection, configuration, and publisher dependencies. It creates the `ToolKillService` internally and calls `DirectoryManager::ensure_directories` before returning. Failure to establish the secured directory is treated as unrecoverable during construction because later installation steps depend on those directories.

### `install_reserved`

`install_reserved` performs the operating-system gate by passing the request's download configurations and the current OS version to `os_version_shortfall`. If a shortfall exists, it logs the reason and returns `ToolChange::NotSupported` without modifying local installation state. Otherwise, it delegates to `install_inner` and returns `ToolChange::Done` after the inner workflow succeeds.

The operation guard is retained in the method signature even though the implementation does not inspect it directly. Its presence ensures the caller's operation-lifecycle contract remains active while the asynchronous installation executes.

## Existing Installation Handling

Before resolving or downloading the artifact, the service checks the installed-tool registry.

- A present record with a complete executable and all required command assets causes a repeated non-reinstall request to become a no-op.
- A record in `Installing` state is treated as an interrupted installation and repaired.
- A missing executable or missing command asset causes repair rather than a no-op.
- A reinstall marks the record as `Installing`, attempts to stop the existing tool, runs its optional uninstall command, removes the old tool directory, removes its connection record, and clears Fleet Orbit state.
- The runtime tracking entry is intentionally retained during reinstall so the existing supervisor can resume with the replacement binary instead of creating a second supervisor.

Download configuration resolution occurs before destructive cleanup. This prevents an invalid or unsupported request from deleting a usable installation.

## Platform And Installation Modes

The resolved `InstallationType` controls download placement, executable-path resolution, cleanup, and final registry representation.

### Standard Installation

Standard tools are downloaded into the tool-specific application-support directory. The final executable path is resolved through `DirectoryManager::get_tool_executable_path`, and the record uses `Installation::Standard`.

### Service Installation

Service tools use the standard download location but also require a service name from the download configuration or installation message. Before installation, the service attempts to clear the old service and verifies that it is no longer active. After the installation command completes, `verify_service_running` must confirm that the service is running before the registry is marked `Installed`.

If the service cannot be cleared or does not start successfully, the operation fails and the record remains suitable for retry rather than falsely reporting a healthy installation.

### GUI Application Installation

On macOS, GUI applications are downloaded to `/Applications`, and the returned executable path is absolute within the application bundle. On other platforms, the application is downloaded below the tool-specific application-support directory and its path is made absolute before it is recorded.

On Windows, a successfully recorded GUI application also receives an autorun registration and persisted launch configuration. Failure to register autorun is logged as a warning and does not invalidate the installation record.

## Process And Filesystem Safety

The service stops processes before replacing files or running lifecycle commands. Reinstall cleanup targets the whole tool directory, not only the main executable, so child processes and locked helper binaries are addressed. A service installation is not overwritten while its previous service remains active.

External uninstall and installation commands use a five-minute timeout and `kill_on_drop`. A timeout terminates the spawned process and returns an error for the installation command. During pre-reinstall uninstall, a timeout is logged and the reinstall continues because the old installation is being replaced; subsequent process cleanup still runs.

Executable assets receive platform-appropriate permissions. On Unix-like systems, the service sets mode `0755`; it then invokes executable hardening through the platform ACL helper. Non-executable assets are written without executable permissions.

## Primary Artifact And Asset Flow

The primary tool artifact is resolved and downloaded before optional assets. Assets are independently checked and downloaded only when absent, except that Tool API assets are refreshed during reinstall. GitHub assets use their own current-OS configuration and version override.

```mermaid
sequenceDiagram
    participant Request as Installation Request
    participant Service as Tool Installation Service
    participant GitHub as GitHub Download Service
    participant API as Tool API Client
    participant Disk as Local Filesystem
    participant Report as Installed Agent Publisher
    Request->>Service: Provide tool, version, configurations, and assets
    Service->>GitHub: Select current-OS primary configuration
    GitHub-->>Service: Resolved primary configuration
    Service->>GitHub: Download and save primary artifact
    GitHub-->>Service: Executable path
    loop Each configured asset
        Service->>Service: Select current-OS filename configuration
        alt Tool API asset
            Service->>API: Fetch resolved asset path
            API-->>Service: Asset bytes
        else GitHub asset
            Service->>GitHub: Download and extract asset
            GitHub-->>Service: Asset bytes
        end
        Service->>Disk: Write asset and apply executable permissions
        Service->>Report: Publish executable asset version when present
    end
```

## Installation Command And Verification

If `installation_command_args` is present, the service resolves the arguments, stops remaining processes, removes an existing service when applicable, and executes the tool executable with the resolved arguments. A non-zero exit status returns an error containing the status, standard output, and standard error. A process-start failure is wrapped with installation context, and a timeout returns an explicit five-minute timeout error.

When no command arguments are supplied, the download is considered sufficient for the command phase. Service installations still require post-install service verification regardless of whether an installation command was supplied.

## Persistence, Startup, And Reporting

After the artifact, assets, and optional installation command succeed, the service constructs an `InstalledTool` record. The record includes:

- Tool-agent and tool identifiers.
- Tool type and requested version.
- Run arguments and tool-agent identifier arguments.
- Optional uninstall arguments.
- The resolved `Standard`, `Service`, or `GuiApp` installation description.
- An initially empty asset list.
- `ToolRecordState::Installed`.

The record is saved before runtime startup. The service then calls `ToolRunManager::run_new_tool` and `ToolConnectionProcessingManager::run_new_tool`. Failure in either step fails the installation operation after persistence, allowing the caller's delivery and retry mechanisms to handle the incomplete post-install phase.

Finally, the service attempts to publish the installed-agent message using the machine identifier. Missing machine identity or publication failure is logged but does not roll back the local installation.

## Failure And Retry Semantics

The implementation favors explicit failure before recording a healthy installation:

- Unsupported operating systems return `NotSupported` without changing state.
- Missing current-OS download or asset configuration fails with contextual error text.
- Failure to stop processes, clear a service, remove a directory, download an artifact, execute an installation command, or verify a service prevents successful completion.
- Existing records are marked `Installing` before repair or reinstall work, so interrupted operations can be recognized and retried.
- A missing binary or command asset triggers repair even when the registry contains an installed record.
- Installed-agent publication is best effort and does not cause a rollback.

These rules separate installation health from telemetry delivery: local state and runtime startup are required, while the final report is advisory.

## Operational Observability

The service uses structured tracing with the tool-agent identifier attached to the reserved installation operation. Informational logs identify configuration resolution, downloads, cleanup, command execution, service verification, persistence, startup, and publication. Warnings identify recoverable cleanup, process, permission, registration, or reporting problems.

When running on Windows, command-execution failures can include file-lock diagnostics. This is especially relevant during reinstall, where locked child processes can prevent directory removal.

## Security And Integrity Considerations

The service limits command execution to the resolved tool executable and arguments supplied through the installation message after parameter processing. It stops existing processes before replacing binaries, applies executable permissions only to assets marked executable, and invokes executable hardening. Service verification prevents a successful installer exit code from being mistaken for a running service.

The implementation does not itself validate the trust policy of remote download sources. Source selection, URL construction, and version selection are delegated to the download configuration, GitHub download service, Tool API client, and parameter resolvers. Changes to those collaborators should therefore be reviewed together with this service.

## Extension And Maintenance Guidance

Changes to installation behavior should preserve the following invariants:

1. Resolve and validate the current-OS download before destructive cleanup.
2. Keep the installed-tool record in `Installing` state until all required installation and service checks succeed.
3. Stop the complete process tree before removing or replacing a tool directory.
4. Keep the existing runtime supervisor during reinstall when it is designed to resume with the replacement binary.
5. Apply version overrides consistently to primary artifacts and GitHub assets.
6. Treat executable asset publication and installed-agent publication as reporting operations after local installation state is valid.
7. Retain the external-command timeout so a hung installer cannot hold the tool operation indefinitely.

The implementation source remains the authoritative reference for exact Rust signatures, platform conditional compilation, and collaborator construction details.
