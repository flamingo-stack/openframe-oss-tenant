# Tool Installation Service

The Tool Installation Service installs, repairs, and reinstalls managed tools on an OpenFrame client. It is implemented in the `openframe_agent_lib` artifact consumed from the OpenFrame OSS Library and runs inside the repository's client applications. The service coordinates platform-aware downloads, asset retrieval, process and service shutdown, installation commands, installed-tool persistence, tool startup, connection processing, and installation-status publication.

The implementation documented here is [`tool_installation_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/tool_installation_service.rs). This repository pins the corresponding OpenFrame OSS Library dependencies at version `7.0.11`; the Rust client library is delivered as `openframe_agent_lib` version `v0.0.5` in the repository ecosystem.

## Purpose And Responsibilities

The Tool Installation Service is the orchestration boundary for a tool installation request. Its responsibilities are to:

- Reject installations that are incompatible with the current operating-system version.
- Resolve the correct download configuration and effective tool version before destructive work begins.
- Detect already-installed tools and repair incomplete or inconsistent installations.
- Stop running tools, child processes, and services before replacing files.
- Remove old installation state during an explicit reinstall.
- Download the primary tool executable and any additional assets.
- Resolve command and URL parameters before invoking commands or requesting assets.
- Run optional installation commands with a five-minute process timeout.
- Verify that service-type tools are actually running before recording them as installed.
- Persist the resulting `InstalledTool` record with an `Installed` state.
- Start the tool and begin tool-connection processing.
- Publish installed-agent and executable-asset information for downstream inventory and orchestration.

The service does not own the complete command-listener lifecycle or the persistent result ledger. Those concerns remain with the surrounding client services that deliver the installation message and settle its outcome.

## Position In The Client Architecture

The service is part of the OpenFrame client core, which is supplied by the OpenFrame OSS Library. An installation message enters through the client command-listener path and is eventually handled by the tool-installation command handler. The handler supplies a `ToolInstallationMessage` and an operation guard to `install_reserved`.

```mermaid
flowchart LR
    CommandListener["Command Listener"] --> Handler["Tool Installation Handler"]
    Handler --> Service["Tool Installation Service"]
    Service --> Download["Download Services"]
    Service --> Platform["Platform Process And Service Controls"]
    Service --> Registry["Installed Tools Registry"]
    Service --> Runtime["Tool Runtime And Connection Processing"]
    Service --> Publisher["Installed Agent Publisher"]
    Service --> Result["Command Outcome And Delivery Handling"]
```

The principal implementation is upstream of this repository, while the tenant repository supplies the runtime configuration, deployment manifests, and applications that run the client and its companion services.

## Service Construction

`ToolInstallationService::new` receives the collaborators required for the complete workflow:

| Collaborator | Role in installation |
| --- | --- |
| `GithubDownloadService` | Selects an OS-specific download and downloads or extracts the main tool and GitHub-hosted assets. |
| `ToolApiClient` | Retrieves assets whose source is the tool API. |
| `ToolCommandParamsResolver` | Resolves placeholders in install and uninstall command arguments and detects missing command assets. |
| `ToolUrlParamsResolver` | Resolves placeholders in tool-API asset paths. |
| `InstalledToolsService` | Reads, updates, and saves installed-tool records. |
| `DirectoryManager` | Creates directories and derives executable, asset, and tool-folder paths. |
| `ToolRunManager` | Starts the installed tool and preserves supervisor state across reinstall. |
| `ToolConnectionProcessingManager` | Processes the connection for a newly installed tool. |
| `AgentConfigurationService` | Supplies the machine identifier used for publication. |
| `InstalledAgentMessagePublisher` | Publishes installed executable and agent version information. |
| `ToolKillService` | Stops processes, assets, and services before replacement or installation. |
| `ToolConnectionService` | Removes stale connection state during reinstall. |

Construction also calls `DirectoryManager::ensure_directories`. A failure to establish the secured directory is treated as unrecoverable during construction and is unwrapped rather than returned as a service-construction error.

## Installation Entry Point

`install_reserved` is the reserved-operation entry point. It performs the operating-system gate, invokes the internal installation workflow, and translates a successful workflow into `ToolChange::Done`.

```mermaid
flowchart TD
    Start["Installation Message"] --> Gate{"Current OS Supported?"}
    Gate -->|"No"| Unsupported["Return ToolChange::NotSupported"]
    Gate -->|"Yes"| Install["Run install_inner"]
    Install --> Success["Return ToolChange::Done"]
    Install --> Failure["Return Error For Delivery Handling"]
```

The operation guard is passed into `install_reserved` as `_op`. Its presence associates the operation with the client-wide tool-operation coordination mechanism. The method itself relies on the guard's lifetime and the surrounding delivery system to prevent conflicting operations and to support redelivery after failure.

## Installation State Machine

The service uses the installed-tool record to distinguish a complete installation from an interrupted or repairable operation.

```mermaid
stateDiagram-v2
    [*] --> Unknown
    Unknown --> Installing: install or reinstall begins
    Installed --> Installing: repair or reinstall
    Installing --> Installed: download, command, verification, and persistence succeed
    Installing --> Installing: failure leaves operation retryable
    Installed --> Installed: complete binary and assets cause no-op
    Installing --> [*]: delivery layer retries or abandons operation
    Installed --> [*]
```

An existing record is not sufficient to declare success. The service checks both the expected tool artifact and any command asset required by the record. Missing files trigger repair. A record already in `Installing` is treated as an interrupted installation and is repaired rather than skipped.

## Detailed Installation Flow

### 1. Resolve Preconditions

Before changing files, the service:

1. Checks the current OS version against the message's download configurations.
2. Logs and returns `ToolChange::NotSupported` if no configuration supports the current OS.
3. Computes the tool's effective version, including a message-level version override.
4. Looks up the installed-tool record.
5. Resolves the current-OS download configuration and applies the requested version override.

Resolving the download configuration before destructive work is important. A missing or incompatible download is reported without stopping the existing tool or deleting its directory.

### 2. Skip Or Repair Existing Installations

For a non-reinstall request, a fully valid installation is a no-op. The service verifies:

- The installed record is not an incomplete `Installing` record.
- The expected executable or application artifact exists.
- Any command asset referenced by the tool is present.

If all checks pass, the service returns without downloading or restarting the tool. If a record exists but a binary or asset is missing, the service marks the record as `Installing` when possible and continues through the normal installation path.

### 3. Prepare A Reinstall

For an explicit reinstall, the service performs a controlled replacement:

1. Marks the existing record as `Installing`.
2. Stops the installed tool and waits briefly for termination.
3. Runs the recorded uninstall command, when present.
4. Applies the same five-minute timeout to the uninstall command.
5. Cleans up processes that may remain after uninstall.
6. Stops every process under the tool directory, including child processes.
7. Removes the old tool directory with retry behavior.
8. Deletes the old tool connection record.
9. Removes Fleet or Orbit state associated with the tool.

The existing `ToolRunManager` tracking entry is intentionally retained. The supervisor can resume with the new binary; clearing that entry could create two supervisors competing for the same tool database or other exclusive resource.

If there is no installed record but a reinstall was requested, the service still removes stale on-disk state after confirming that relevant processes and services are clear.

### 4. Stop Leftover Processes And Services

Before downloading, the service derives a provisional `Installation` value from the selected installation type:

- `Service` uses the configured service name and the default executable path.
- `GuiApp` uses the default executable path and optional bundle identifier.
- `Standard` uses the default executable path.

`ToolKillService` stops the matching installation and, for non-standard installations, also performs a broader tool-pattern cleanup. For services, `service_clear_for_install` must confirm that the service is no longer active. If a service remains active, installation aborts while the record remains in `Installing`, allowing a later delivery attempt to retry safely instead of overwriting a live service.

### 5. Download The Primary Tool

The service creates a tool-specific directory beneath the application-support directory and downloads the main tool using `install_from_download_config`:

| Installation type | Download behavior |
| --- | --- |
| `Standard` | Download and save beneath the tool directory. |
| `Service` | Download and save beneath the tool directory, then install or start the configured service. |
| `GuiApp` on macOS | Download to `/Applications` and resolve the executable inside the application bundle. |
| `GuiApp` on other platforms | Download beneath the tool directory and resolve an absolute executable path. |

The final executable path is normalized by `resolve_executable_path`. GUI application paths are already absolute. Standard and service paths are resolved through `DirectoryManager`.

### 6. Download Additional Assets

Each message asset is processed independently. The service:

1. Selects a local filename configuration for the current OS.
2. Calculates the destination through `DirectoryManager::get_asset_path`.
3. Downloads the asset only when it is absent, except that Tool API assets are refreshed during reinstall.
4. Stops an executable asset before replacing it.
5. Retrieves Tool API assets through `ToolApiClient` after resolving URL parameters.
6. Retrieves GitHub assets through an OS-specific download configuration and version override.
7. Writes the bytes to the local asset path.
8. Sets executable permissions on executable assets on Unix-like systems.
9. Applies executable hardening through the platform ACL helper.
10. Publishes the asset's installed version when the asset is executable and has a version.

Already-present assets are retained during ordinary installation, but executable asset-version messages are still published. This allows inventory publication even when no asset download is necessary.

### 7. Run The Installation Command

If the message includes installation command arguments, the service resolves them, stops conflicting processes, and removes an existing service registration when the target is a service. It then executes the downloaded executable with `kill_on_drop` enabled and a hard timeout of 300 seconds.

A successful process exit is required. On failure, the returned error includes the process status and captured standard output and standard error. On Windows, file-lock diagnostics are collected for process execution errors to aid troubleshooting.

If no installation command is supplied, the service skips this phase. A tool may therefore be considered installable using only its downloaded executable and assets, subject to the later service verification rule.

### 8. Verify And Persist

For service installations, `verify_service_running` must confirm that the service is running. A command that exits successfully but leaves the service stopped does not produce an installed record.

The service then creates an `InstalledTool` record containing the tool identifiers, requested version, run and uninstall arguments, resolved installation descriptor, and `Installed` state. The record is saved through `InstalledToolsService`.

The persisted record starts with an empty `assets` vector in this implementation. Asset files and executable-asset publication are handled separately from the primary installed-tool record.

### 9. Start And Publish

After persistence, the service:

1. Starts the tool through `ToolRunManager::run_new_tool`.
2. Starts connection processing through `ToolConnectionProcessingManager::run_new_tool`.
3. Publishes the installed agent and version using the configured machine identifier.

Failure to start the tool or process its connection fails the installation workflow. Failure to publish the final installed-agent message is logged but does not fail an otherwise completed installation. Failure to obtain the machine identifier is handled in the same best-effort manner for the final publication.

On Windows, GUI applications additionally receive an autorun registration and persisted launch configuration. The OpenFrame chat tool receives a background launch argument so it starts in the tray.

## Component Interaction

```mermaid
sequenceDiagram
    participant Handler as Command Handler
    participant Install as Tool Installation Service
    participant Download as Download Services
    participant Kill as Tool Kill Service
    participant Store as Installed Tools Service
    participant Run as Tool Run Manager
    participant Connection as Connection Processing
    participant Publish as Installed Agent Publisher

    Handler->>Install: install_reserved(message, operation guard)
    Install->>Install: Check OS support and resolve configuration
    Install->>Store: Read installed-tool record
    Install->>Kill: Stop old tool, assets, and services
    Install->>Download: Download executable and assets
    Install->>Install: Run bounded installation command
    Install->>Install: Verify service when required
    Install->>Store: Save InstalledTool
    Install->>Run: Start newly installed tool
    Install->>Connection: Process new tool connection
    Install->>Publish: Publish installed version
    Install-->>Handler: Done, NotSupported, or error
```

## Data And Control Contracts

### `ToolInstallationMessage`

The message supplies the installation intent. The service uses its tool and agent identifiers, requested version, optional service name, installation and uninstallation arguments, run arguments, OS-specific download configurations, and optional assets. Its effective-version helpers determine the version used for downloads while the original message version is retained in the installed record.

### `DownloadConfiguration`

A selected configuration describes the target operating system, installation type, download link, target filename, and optional service or application metadata. `GithubDownloadService` uses it to download and extract the main executable or an asset.

### `Installation`

The persisted installation descriptor is one of `Standard`, `GuiApp`, or `Service`. It records the resolved executable path and, where applicable, the application bundle identifier or service name. This descriptor is also used to stop a previous installation and to verify a newly installed service.

### `InstalledTool`

The record is the durable representation of a successful installation. The state transition to `Installed` occurs only after downloads, commands, service verification, and record persistence have completed. An existing record in `Installing` signals an interrupted operation that should be repaired.

### `ToolChange`

The reserved entry point reports either `Done` or `NotSupported`. Other failures are returned as errors so the command delivery and result-handling layers can apply their retry or failure policy.

## Failure And Retry Semantics

The service is designed to fail before destructive work whenever possible and to preserve enough state for retry when an operation is interrupted.

| Failure area | Behavior |
| --- | --- |
| Unsupported OS | Returns `NotSupported` without installing. |
| Missing current-OS download configuration | Returns an error before stopping or deleting the existing installation. |
| Interrupted prior installation | Repairs the installation when the record is `Installing` or expected files are absent. |
| Uninstall command timeout | Logs the timeout and continues the reinstall after process cleanup. |
| Installation command timeout | Returns an error after terminating the command. |
| Active service cannot be cleared | Aborts before replacement and leaves the record in `Installing`. |
| Service does not start after install | Returns an error and does not persist an `Installed` record. |
| Installed-agent publication failure | Logs the failure without invalidating the completed installation. |
| Tool start or connection-processing failure | Returns an error because the installed runtime is not ready for normal operation. |

The external command timeout is intentionally capped at 300 seconds. This prevents a hung installer or uninstaller from holding the tool-operation marker indefinitely and allows message redelivery to make progress.

## Platform Behavior

### Standard Installations

Standard tools are downloaded into the tool-specific application-support directory. The executable path is derived from the configured or default target path. The service does not require a system-service registration or a GUI bundle.

### Service Installations

Service tools use a configured service name. The service is stopped and cleared before replacement, and the installation command may register or configure the service. Post-install verification requires the service to be running before the record is marked `Installed`.

### GUI Applications

On macOS, GUI applications are downloaded to `/Applications` and represented by an absolute executable path inside the application bundle. On other platforms, the application is downloaded into the tool-specific directory and its resolved path is made absolute.

On Windows, GUI applications receive a machine-level autorun registration and a persisted launch configuration. This permits the application to launch at each user's logon.

### Executable Assets

Executable assets receive platform-appropriate permissions and ACL hardening. Unix-like systems receive mode `0755`; Windows uses the platform ACL helper. An executable asset is also published with its version when one is supplied by the installation message.

## Observability

The service emits structured tracing around the tool agent identifier and logs each major phase, including:

- OS incompatibility and no-op decisions.
- Repair and reinstall detection.
- Process and service cleanup.
- Download and asset destinations.
- Installation-command output and failures.
- Service verification.
- Persistence, startup, connection processing, and publication.

The `install_reserved` operation is instrumented with the tool agent identifier. Sensitive collaborator details are excluded from instrumentation through `skip_all`.

## Operational Invariants

Maintainers should preserve these invariants when changing the service:

1. Resolve a usable download configuration before destructive reinstall work.
2. Do not overwrite a live service that could not be stopped and cleared.
3. Keep the tool-run supervisor tracking entry during reinstall so a second supervisor is not spawned.
4. Do not mark a service installation as installed until the service is verified as running.
5. Keep external installation and uninstallation commands bounded by the hard timeout.
6. Treat missing binaries, assets, and interrupted `Installing` records as repairable states.
7. Keep final installed-agent publication best effort, because publication failure does not undo a valid local installation.
8. Use the resolved executable path when constructing the persisted installation descriptor.
9. Stop executable assets before replacing them.
10. Preserve the distinction between unsupported operating systems and retryable installation failures.

## Dependency Summary

The Tool Installation Service belongs to the OpenFrame client core supplied by the OpenFrame OSS Library. Its direct runtime dependencies are the client-side download, API, configuration, process-control, directory, persistence, runtime, connection, and publication services listed in [Service Construction](#service-construction). The tenant repository consumes the upstream library rather than redefining this Rust implementation locally.

At the repository level, the client runtime is deployed alongside OpenFrame services and infrastructure. The installation workflow itself primarily communicates with the configured tool API and download sources, while status and inventory publication use the client messaging infrastructure configured by the surrounding OpenFrame client.

## Source And Scope

This documentation describes the supplied `ToolInstallationService` implementation and its visible collaborators from the provided module tree. Exact message subjects, external API routes, deployment values, and delivery retry policies belong to the surrounding client and service modules and are intentionally not invented here. For implementation details, consult the verified upstream source file linked at the beginning of this document.
