# Service Core

Service Core is the lifecycle boundary for the OpenFrame client daemon. It turns the client binary into a platform-managed service, installs and removes that service, chooses platform-specific paths, coordinates first-run configuration, and starts the asynchronous client runtime.

The implementation is provided by the OpenFrame OSS Library artifact `openframe_agent_lib` and consumed by this repository's OpenFrame client. The source is [`clients/openframe-client/src/service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service.rs).

## Purpose And Responsibilities

Service Core owns the outer lifecycle of the client process rather than the business workflows executed after the client starts. Its responsibilities are:

- Detect whether the client service is already registered.
- Install the client executable into a standard, system-wide location.
- Persist initial configuration before registering the operating-system service.
- Register a service with restart, logging, identity, and resource-limit settings.
- Start the client directly or through the operating-system service dispatcher.
- Wait safely when a parameterless installation has not been authenticated yet.
- Stop and uninstall the service with administrator or root privileges.
- Preserve machine identity during upgrades and avoid deregistration during reinstall.
- Restart an installed service after authentication configuration changes.

Service Core delegates platform-specific service registration to `CrossPlatformServiceManager` and delegates the long-running client behavior to `Client::new` and `Client::start`. It therefore acts as an orchestration layer between installation, platform integration, configuration, and the client runtime.

## Module Context

The module is part of the Rust `openframe-client-core` tree. It works with adjacent capabilities supplied by the same client library:

- **Service Adapter** supplies `ServiceConfig`, `RecoveryConfig`, and `CrossPlatformServiceManager`.
- **Directory management** supplies installation, application-support, log, and secured-directory locations.
- **Initial configuration** determines whether the client can start and provides the awaiting-authentication gate.
- **Agent configuration and registration services** preserve machine credentials across replacement installs.
- **Platform service helpers** stop and start registered services and perform platform-specific uninstall work.
- **Permission handling** checks service-management and system-directory capabilities.
- **Client runtime** performs the actual OpenFrame agent work after Service Core has completed startup checks.

The broader client library also supplies authentication, NATS messaging, execution, tool management, health checks, logging, update handling, and reporting. Those workflows run after `Service::run` creates and starts the client; Service Core does not duplicate their implementation.

## Architecture Overview

```mermaid
flowchart LR
    Installer["Installer Or CLI"] --> Service["Service Core"]
    Service --> Config["Initial Configuration"]
    Service --> Directories["Directory Manager"]
    Service --> Adapter["Cross-Platform Service Manager"]
    Adapter --> Windows["Windows Service"]
    Adapter --> MacOS["macOS LaunchDaemon"]
    Adapter --> Linux["Linux systemd"]
    Service --> Client["OpenFrame Client Runtime"]
    Client --> Messaging["Messaging And Management Workflows"]
```

### Main Types And Constants

`Service` is a stateless orchestration type. Its methods are associated functions, so a caller does not need to retain a service object between lifecycle operations. `Default` creates the same zero-sized value as `Service::new`.

The service identity is centralized in the following constants:

- `SERVICE_NAME`: the short service name, `client`.
- `FULL_SERVICE_NAME`: the cross-platform identifier, `com.openframe.client`.
- `DISPLAY_NAME`: the human-readable Windows display name, `OpenFrame Client Service`.
- `DESCRIPTION`: the service description used during registration.
- `REINSTALL_ENV`: the environment marker used to distinguish reinstall cleanup from a real uninstall.

Windows recovery delays are also centralized: 10 seconds after the first failure, 60 seconds after the second, and 300 seconds for subsequent failures. The failure counter is reset after one day of clean operation.

## Lifecycle Operations

### Detecting Installation

`Service::is_installed` checks the service registration using the native convention for each supported operating system:

| Platform | Detection strategy |
| --- | --- |
| Windows | Queries the service manager for `com.openframe.client`. |
| macOS | Checks `/Library/LaunchDaemons/com.openframe.client.plist`. |
| Linux | Checks `/etc/systemd/system/com.openframe.client.service`. |

This method is intentionally independent of the binary path. A registration can exist even when the expected executable has been removed, so installation and repair logic can report and recover from that condition separately.

### Installation

`Service::install` performs an upgrade-safe installation in several phases.

1. **Handle an existing installation.** If the service is already installed, the method attempts to preserve registration credentials. It first reads persisted machine information. For older clients that did not create that store, it falls back to the agent configuration and writes a `PersistedMachineInfo` record when valid machine and client-secret values are available.
2. **Preserve machine identity.** `MachineIdService::keep_with_machine_info` ensures the machine identity survives replacement of the installed client.
3. **Uninstall the previous copy.** The existing binary is asked to run `uninstall` with `OPENFRAME_REINSTALL=1`. The marker prevents normal platform deregistration during a replacement install. Installation continues after a non-zero uninstall result so that a partially broken older installation does not permanently block repair.
4. **Check directories.** A `DirectoryManager` health check verifies that required application-support and logging locations are usable.
5. **Build initial configuration.** For a parameterized install, `InstallationInitialConfigService::build_and_save` persists the tenant and installation parameters before the service is registered. For a parameterless install, configuration is intentionally deferred to the `auth` command.
6. **Copy the executable.** The current executable is copied to the platform-specific installation location. If the target is locked, Service Core finds and terminates other processes running from that path, retries the copy, and may move the old binary aside before retrying again.
7. **Apply executable and shell integration.** Unix installations receive executable permissions. Windows installations add the binary directory to the machine PATH while preserving the existing registry value type and broadcasting an environment change notification.
8. **Construct service configuration.** Service Core creates a `ServiceConfig` with the executable path, working directory, log files, service identity, restart behavior, file limit, exit timeout, and recovery policy.
9. **Register the service.** `CrossPlatformServiceManager::with_config` installs the service using the operating-system adapter. Windows also refreshes the Apps & Features registration.

The service is configured to start at load, remain alive, restart after crashes, write standard output and error to the client log directory, and use the application-support directory as its working directory.

```mermaid
flowchart TD
    Start["Install Requested"] --> Existing{{"Already Installed?"}}
    Existing -->|"Yes"| Preserve["Preserve Machine Information"]
    Preserve --> OldUninstall["Uninstall Previous Copy With Reinstall Marker"]
    Existing -->|"No"| Health["Check Directory Health"]
    OldUninstall --> Health
    Health --> InitialConfig{{"Parameterized Install?"}}
    InitialConfig -->|"Yes"| SaveConfig["Build And Save Initial Configuration"]
    InitialConfig -->|"No"| Copy["Copy Client Binary"]
    SaveConfig --> Copy
    Copy --> Register["Register Platform Service"]
    Register --> Complete["Installation Complete"]
```

### Installation Location

`Service::get_install_location` returns the standard executable path:

| Platform | Location |
| --- | --- |
| macOS | `/usr/local/bin/openframe-client` |
| Linux | `/usr/local/bin/openframe-client` |
| Windows | The platform installation directory followed by `bin/openframe-client.exe`. |

The same location is used for service registration and for later update, uninstall, and legacy-alias cleanup operations.

### Running The Service

`Service::run_as_service` is the process entry point used when the client is launched by the operating system.

- It checks for service-management or system-directory capabilities and logs a warning if neither is available. The warning does not prevent startup because a specialized service account may still be valid.
- It identifies the current mode as Windows Service, macOS LaunchDaemon, or Linux systemd.
- On Windows, it starts the Windows service dispatcher with `FULL_SERVICE_NAME` and uses the registered service entry point.
- On macOS and Linux, it creates a Tokio runtime and directly blocks on `Service::run`.

On Windows, the service entry point registers a control handler, reports the service as running, creates a Tokio runtime, and races the client task against the SCM shutdown signal. Stop and shutdown controls cause graceful termination and a stopped status. Runtime creation failures, task failures, and panics are reported to the SCM with a service-specific failure code.

```mermaid
sequenceDiagram
    participant SCM as Operating System Service Manager
    participant Entry as Service Entry Point
    participant Core as Service Core
    participant Client as Client Runtime
    SCM->>Entry: Start com.openframe.client
    Entry->>SCM: Report running
    Entry->>Core: Run asynchronous service core
    Core->>Core: Check directories and configuration
    Core->>Client: Construct and start client
    SCM->>Entry: Stop or shutdown
    Entry->>Core: Send shutdown signal
    Core-->>Entry: Finish service task
    Entry->>SCM: Report stopped
```

### Starting The Client Core

`Service::run` executes common startup logic on every platform:

1. Selects normal system directories or development-mode user directories when `OPENFRAME_DEV_MODE` is present.
2. Checks permissions related to system-log access and warns when log writing is unavailable.
3. Performs a directory health check before constructing the client.
4. On Windows, repairs a potentially corrupted PATH registry type and refreshes the Apps & Features entry.
5. Removes a legacy installation alias.
6. Creates `InitialConfigurationService` and checks whether tenant configuration exists.
7. If configuration is missing, waits by polling at `AWAITING_AUTH_POLL_SECS` rather than constructing a client that would fail and enter a crash loop.
8. Constructs `Client` and awaits `Client::start`.

The awaiting-authentication behavior is important for parameterless installation. The service can be installed first, then remain idle until `openframe-client auth` writes valid configuration. A corrupt configuration is reported with an explicit instruction to replace it through authentication.

```mermaid
stateDiagram-v2
    [*] --> StartupChecks
    StartupChecks --> AwaitingAuth: Configuration missing
    StartupChecks --> ClientStarting: Configuration available
    AwaitingAuth --> AwaitingAuth: Poll for configuration
    AwaitingAuth --> ClientStarting: Configuration detected
    ClientStarting --> Running: Client starts successfully
    ClientStarting --> Failed: Construction or startup fails
    Running --> Stopped: Shutdown requested
    Failed --> [*]
    Stopped --> [*]
```

### Restart Nudge

`Service::nudge_restart` applies newly saved configuration without requiring an operator to manually restart the service.

- If the service is not installed, it returns successfully without doing anything.
- It stops the service only when it can confirm that the stop operation succeeded.
- If stopping fails, it leaves the service running and relies on the awaiting-authentication poll to observe the newly written configuration.
- If stopping succeeds, it starts the service again and reports an error only if the restart fails.

This avoids accidentally starting a service that an operator explicitly stopped and ensures that configuration is reread because the client loads configuration during construction.

### Uninstallation

`Service::uninstall` requires administrator or root privileges. It then:

1. Creates the directory manager and determines the installed binary path.
2. Creates a deregistration service unless `OPENFRAME_REINSTALL=1` is present.
3. Removes the legacy alias.
4. Delegates platform-specific cleanup to the Windows or macOS uninstall implementation.

Deregistration is intentionally performed as part of the normal uninstall flow, after the service is stopped and can no longer heartbeat. Reinstall cleanup skips deregistration so the replacement installation retains the machine's server-side identity.

## Platform Service Configuration

The service configuration assembled by Service Core has the following operational properties:

| Property | Value or behavior |
| --- | --- |
| Service name | `client`, with full identifier `com.openframe.client` |
| Display name | `OpenFrame Client Service` |
| Start behavior | Starts at load and remains alive |
| Crash handling | Restarts on crash with throttling |
| Working directory | Application-support directory |
| Standard output | `logs/daemon_output.log` under the managed log directory |
| Standard error | `logs/daemon_error.log` under the managed log directory |
| File descriptor limit | 4096 |
| Exit timeout | 10 seconds |
| Windows account | `LocalSystem` |
| macOS account | `root` in group `wheel` |
| Linux account | `root` in group `root` |
| Interactive flag | Enabled in the shared service configuration |

The cross-platform adapter translates these values to launchd, systemd, or the Windows Service Control Manager. Service Core does not embed those platform-specific registration formats; it supplies the normalized configuration and delegates installation, start, stop, and removal.

## Data And Control Flow

The following flow shows the important boundaries during a normal installation followed by startup.

```mermaid
flowchart TD
    Parameters["Install Parameters"] --> Initial["Initial Configuration Service"]
    Initial --> Disk["Managed Configuration Files"]
    Binary["Current Client Binary"] --> Installed["Standard Installation Location"]
    Installed --> ServiceManager["Operating System Service Manager"]
    Disk --> Startup["Service Core Startup Gate"]
    ServiceManager --> Startup
    Startup --> ClientFactory["Client Constructor"]
    ClientFactory --> Runtime["Client Runtime"]
    Runtime --> AgentServices["Authentication, Registration, Messaging, And Management"]
    Runtime --> Logs["Managed Logs And Metrics"]
```

## Error Handling And Recovery

Service Core favors safe continuation where an operation is recoverable and fails explicitly where proceeding would be unsafe.

- A failed machine-info read during upgrade is logged and does not prevent installation.
- A failed old uninstall is logged, then installation continues to support repair of damaged installations.
- A failed directory health check stops installation or startup.
- A missing configuration does not fail the service; it enters the awaiting-authentication state.
- A corrupt configuration is logged and remains blocked until authentication replaces it.
- A locked target binary triggers process cleanup and copy retries before returning an error.
- Missing administrator privileges stop uninstallation immediately.
- A failed service stop during `nudge_restart` is non-fatal because the running process can observe configuration later.
- A failed service start after a successful stop is returned to the caller because the service is no longer running.
- Windows service task failures are reflected in the SCM status and logged with the underlying error.

## Security And Privilege Boundaries

Installation and service execution require access to system directories and service-management APIs. Service Core uses `PermissionUtils` to inspect capabilities rather than assuming that every invocation has full administrator privileges. Uninstallation explicitly requires administrator or root access because it removes system service registration and installed files.

The service identity is platform-dependent and intentionally elevated for system management. Configuration and machine credentials are handled by the client configuration and registration services; Service Core only coordinates their use during installation and replacement. The `OPENFRAME_REINSTALL` marker is narrowly scoped to replacement cleanup so that a normal uninstall still deregisters the device.

## Operational Considerations

### Parameterless Installation

A parameterless installation is valid but does not start client workflows immediately. The service remains installed and waits for configuration. Operators must run the client authentication flow with tenant parameters. Once configuration is detected, the service constructs the client and continues normally.

### Development Mode

Setting `OPENFRAME_DEV_MODE` changes directory selection to user-oriented development directories. This allows the service core to run without using the normal system installation and support locations, while preserving the same configuration gate and client startup sequence.

### Upgrade Safety

The installation sequence protects continuity in three ways:

1. It backfills persisted machine information for older installations when possible.
2. It keeps the machine ID associated with that persisted information.
3. It marks the old uninstall as a reinstall so the server does not observe a replacement as a deliberate device deregistration.

### Windows Binary Replacement

Windows may keep the installed executable open. Service Core identifies processes whose executable path matches the target, excludes its own process, attempts termination, waits briefly, and retries the copy. If the file remains locked, it moves the existing binary to an `.exe.old` aside path, copies the new binary, and removes the aside file after success. If the final copy fails, it attempts to restore the original path.

## Public API Summary

| API | Role |
| --- | --- |
| `Service::new` | Creates the stateless service orchestrator. |
| `Service::is_installed` | Detects platform service registration. |
| `Service::install` | Performs upgrade-safe installation and service registration. |
| `Service::uninstall` | Performs privileged service and installation removal. |
| `Service::run` | Runs startup checks, configuration gating, and the client runtime. |
| `Service::run_as_service` | Bridges the process to the native service mechanism. |
| `Service::nudge_restart` | Restarts an installed service after configuration changes. |
| `Service::get_install_location` | Returns the standard binary path for the current platform. |

## Relationship To The Rest Of The Client

Service Core should remain focused on lifecycle orchestration. Changes to the following concerns belong in their specialized components:

- Authentication and registration belong in the agent authentication, configuration, and registration services.
- NATS connectivity and message publication belong in the NATS connection and publisher services.
- Tool installation, execution, updates, and package management belong in their respective client services.
- Log parsing, rotation, shipping, and metrics belong in the logging modules.
- Platform-specific filesystem, process, permission, and service details belong in platform modules and the Service Adapter.

This separation lets the same service lifecycle operate across Windows, macOS, and Linux while the client runtime supplies the platform-independent OpenFrame management behavior.

## Source Reference

The implementation documented here is maintained in the OpenFrame OSS Library at [`clients/openframe-client/src/service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service.rs), versioned in the dependency used by OpenFrame OSS Tenant.
