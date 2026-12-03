# Service Core

The Service Core module is the lifecycle boundary for the OpenFrame Client background service. It installs the client binary, registers it with the host operating system, starts the client runtime, waits for initial authentication when configuration is not yet available, and removes the service during uninstall. It is implemented in the upstream `openframe_agent_lib` artifact and consumed by the OpenFrame Client application in this repository.

Source implementation: [service.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service.rs)

## Purpose And Scope

Service Core provides one platform-independent API over three service managers:

- Windows Service Control Manager, using the `com.openframe.client` service identifier.
- macOS `launchd`, using a LaunchDaemon registration.
- Linux `systemd`, using a system service registration.

The module does not implement the client’s message processing, telemetry, tool management, or authentication protocols itself. Instead, it prepares the operating-system process boundary and then delegates the running workload to `Client::new()` and `Client::start()`. The surrounding client services supply registration, configuration, machine identity, deregistration, directory management, permissions, and platform-specific service-adapter behavior.

```mermaid
flowchart LR
    Installer["Client Installer"] --> ServiceCore["Service Core"]
    ServiceCore --> Binary["Installed Client Binary"]
    ServiceCore --> Adapter["Cross-Platform Service Manager"]
    Adapter --> Windows["Windows SCM"]
    Adapter --> MacOS["macOS LaunchDaemon"]
    Adapter --> Linux["Linux systemd"]
    ServiceCore --> Client["Client Runtime"]
    Client --> Services["Client Services"]
    Services --> Messaging["Remote Management And Monitoring"]
```

## Module Responsibilities

Service Core owns the following responsibilities:

1. Determine whether the client service is installed.
2. Select the standard binary location for the current operating system.
3. Validate and prepare client directories before installation or startup.
4. Persist installation configuration before registering the service.
5. Copy or replace the executable at the standard installation location.
6. Build a service configuration with restart, logging, identity, and resource-limit settings.
7. Register, start, stop, and remove the operating-system service through the service adapter.
8. Preserve machine identity during reinstall and avoid deregistration during an intentional reinstall.
9. Wait safely for authentication after a parameterless installation rather than entering a crash loop.
10. Start the client runtime with the correct directory and privilege context.

## Public Interface

The public interface is exposed through the `Service` type and a small set of constants.

| Component | Role |
| --- | --- |
| `Service::new` | Creates the stateless service façade. |
| `Service::is_installed` | Checks the platform-specific service registration. |
| `Service::install` | Installs or replaces the client and registers the service. |
| `Service::uninstall` | Removes the service and invokes platform cleanup. |
| `Service::run` | Performs startup checks and launches the client runtime. |
| `Service::run_as_service` | Enters the platform service process boundary. |
| `Service::nudge_restart` | Restarts an installed service after configuration changes. |
| `Service::get_install_location` | Returns the standard executable path. |
| `FULL_SERVICE_NAME` | Shared service identifier: `com.openframe.client`. |
| `REINSTALL_ENV` | Internal reinstall marker: `OPENFRAME_REINSTALL`. |

`Service` contains no instance state. Its constructor exists to provide a conventional service object while lifecycle operations are implemented as associated functions.

## Architecture Overview

```mermaid
flowchart TD
    Command["CLI Service Command"] --> Entry["Service::run_as_service"]
    Entry --> PlatformEntry["Platform Service Entry Point"]
    PlatformEntry --> Run["Service::run"]
    Run --> Directory["Directory Manager"]
    Run --> Permission["Permission Utilities"]
    Run --> AuthGate["Initial Configuration Gate"]
    AuthGate --> ClientNew["Client::new"]
    ClientNew --> ClientStart["Client::start"]
    ClientStart --> Runtime["Client Background Runtime"]
    Install["Service::install"] --> InitialConfig["Initial Configuration Service"]
    Install --> BinaryInstall["Executable Installation"]
    Install --> ServiceConfig["Service Configuration"]
    ServiceConfig --> Adapter["Cross-Platform Service Manager"]
    Adapter --> Platform["Operating System Service Manager"]
```

### Upstream Artifact Boundary

The module is part of `openframe_agent_lib`, the Rust client artifact supplied by OpenFrame OSS Library. The tenant repository packages and runs the client application, while the upstream library supplies the service implementation and its supporting client services. The dependency is pinned in this repository’s ecosystem metadata as `openframe_agent_lib` version `v0.0.5`.

The most important supporting components referenced by Service Core are:

- `InstallationInitialConfigService`, which creates and saves initial configuration during a parameterized install.
- `InitialConfigurationService`, which reports whether the client has been authenticated and provides the awaiting-authentication gate.
- `AgentConfigurationService` and `AgentRegistrationService`, which preserve registration credentials across replacement installs.
- `MachineIdService`, which keeps machine identity aligned with persisted machine information.
- `DeregistrationService`, which performs best-effort platform deregistration during ordinary uninstall.
- `DirectoryManager`, which supplies application, log, secured, and working directories.
- `PermissionUtils`, which checks administrative capabilities and service-management permissions.
- `CrossPlatformServiceManager`, which translates `ServiceConfig` into the native service registration.
- `Client`, which owns the long-running OpenFrame Client runtime after Service Core has completed startup checks.

## Installation Flow

`Service::install` is deliberately replacement-safe. If an existing service is found, it first protects registration data, launches the old binary’s uninstall operation, waits for cleanup, and then installs the new binary.

```mermaid
flowchart TD
    Start["Install Requested"] --> Existing{{"Already Installed?"}}
    Existing -->|"Yes"| Preserve["Read Or Backfill Machine Info"]
    Preserve --> KeepId["Keep Machine Identity"]
    KeepId --> OldPath["Resolve Existing Binary"]
    OldPath --> OldUninstall["Launch Old Binary Uninstall"]
    OldUninstall --> WaitCleanup["Wait For Cleanup"]
    Existing -->|"No"| Health["Run Directory Health Check"]
    WaitCleanup --> Health
    Health --> Config{{"Parameterless Install?"}}
    Config -->|"No"| SaveConfig["Build And Save Initial Configuration"]
    Config -->|"Yes"| Copy["Copy Binary To Install Location"]
    SaveConfig --> Copy
    Copy --> ServiceSettings["Build Service Configuration"]
    ServiceSettings --> Register["Register Native Service"]
    Register --> Complete["Installation Complete"]
```

### Existing Installation Handling

When `is_installed` returns true, the module:

1. Reads persisted machine information.
2. If the persisted store is absent, attempts to recover the machine ID and client secret from the existing agent configuration.
3. Writes recovered credentials to the persisted machine-information store when both values are non-empty.
4. Calls `MachineIdService::keep_with_machine_info` so a replacement does not acquire an unintended identity.
5. Launches the installed binary with the `uninstall` command and sets `OPENFRAME_REINSTALL=1`.
6. Continues with installation even when the old uninstall returns a non-zero status, while logging the failure.
7. Waits three seconds for asynchronous cleanup to finish.

The reinstall marker is significant during uninstall: it suppresses platform deregistration, preventing a normal replacement operation from removing the client’s server-side registration.

### Configuration Before Registration

The directory health check runs before configuration and service registration. For a parameterized installation, `InstallationInitialConfigService::build_and_save` writes the initial tenant and client settings before the operating-system service is registered. For a parameterless installation, configuration is intentionally deferred to the authentication command.

This ordering prevents a service from being registered with an incomplete configuration and gives the first service start a stable configuration boundary.

### Binary Placement

The current executable is copied to the standard installation location unless it is already running from that location. If the destination is locked, the module:

1. Finds processes whose executable path matches the destination.
2. Excludes its own process.
3. Attempts to terminate matching leftover processes.
4. Retries the copy.
5. On another failure, moves the old binary aside as an `.exe.old` file, retries the copy, and restores the old file if the final copy fails.

Unix installations receive executable permissions of `rwxr-xr-x`. Windows installations also add the binary directory to the machine `PATH`, preserving the existing registry value type and broadcasting an environment-change notification.

## Service Configuration

The service registration is built from a common `ServiceConfig` with platform-specific account settings.

| Setting | Value Or Behavior |
| --- | --- |
| Internal name | `client` |
| Display name | `OpenFrame Client Service` |
| Description | `OpenFrame client service for remote management and monitoring` |
| Start behavior | Run at load |
| Availability | Keep alive and restart after crashes |
| Restart throttle | 10 seconds |
| Working directory | Application support directory |
| Standard output | `logs/daemon_output.log` |
| Standard error | `logs/daemon_error.log` |
| File limit | 4096 |
| Exit timeout | 10 seconds |
| Interactive flag | Enabled |
| Windows account | `LocalSystem` |
| macOS account | `root`, group `wheel` |
| Linux account | `root`, group `root` |

Windows additionally receives a recovery policy with restart delays of 10 seconds after the first failure, 60 seconds after the second failure, and 300 seconds for subsequent failures. The failure counter resets after one day of clean operation, and recovery is enabled for non-crash failures as well.

## Startup And Runtime Flow

`Service::run` is the common runtime entry point on all platforms. It selects normal or development directories, checks log capabilities, validates directories, performs platform maintenance, waits for configuration if necessary, and then starts the client.

```mermaid
sequenceDiagram
    participant OS as Operating System
    participant Service as Service Core
    participant Config as Initial Configuration
    participant Client as Client Runtime
    participant Remote as OpenFrame Services
    OS->>Service: Start registered service
    Service->>Service: Select normal or development directories
    Service->>Service: Check permissions and directory health
    Service->>Config: Check authentication configuration
    alt Configuration is missing
        Service->>Service: Poll until authentication writes configuration
        Config-->>Service: Configuration detected
    else Configuration is present
        Config-->>Service: Continue startup
    end
    Service->>Client: Construct client
    Client->>Client: Start background services
    Client->>Remote: Connect and exchange management data
    Remote-->>Client: Commands, updates, and status requests
```

### Directory Selection

When `OPENFRAME_DEV_MODE` is present, Service Core uses `DirectoryManager::for_development`, allowing local development without writing to system installation directories. Otherwise, it uses the normal system-wide directory manager.

The module checks whether the process can read and write system logs. Lack of log-write capability is reported as a warning rather than an immediate startup failure. Directory health, however, is mandatory: a failed health check returns an error and prevents the client from starting.

On Windows, startup also repairs a potentially corrupted `PATH` registry value, refreshes the Apps & Features entry, and removes a legacy alias. These maintenance actions make upgrades and older installations converge toward the current layout.

### Awaiting-Authentication Gate

A parameterless installation registers the service before tenant configuration exists. `Service::run` handles this state explicitly:

- It creates `InitialConfigurationService`.
- If configuration is absent, it logs that authentication is required.
- If configuration is corrupt, it reports that the operator must replace it by running the authentication command.
- It polls at the configured awaiting-authentication interval.
- It proceeds only after configuration becomes available.

This gate avoids constructing `Client` with incomplete settings and prevents a crash loop immediately after installation.

## Platform Entry Points

`Service::run_as_service` selects the native process entry behavior.

```mermaid
flowchart LR
    RunAs["Service::run_as_service"] --> Platform{{"Operating System"}}
    Platform -->|"Windows"| Dispatcher["Windows Service Dispatcher"]
    Dispatcher --> Main["Windows Service Main"]
    Main --> Tokio["Tokio Runtime"]
    Tokio --> Run["Service::run"]
    Platform -->|"macOS"| MacRuntime["Tokio Runtime"]
    Platform -->|"Linux"| LinuxRuntime["Tokio Runtime"]
    MacRuntime --> Run
    LinuxRuntime --> Run
```

### Windows

The Windows path registers a service control handler under `com.openframe.client`, reports the service as running, creates a Tokio runtime, and runs `Service::run` in a spawned task. Stop and shutdown control events send a shutdown signal. The dispatcher waits for either the service task to complete or the shutdown signal, then reports a stopped status with either a success or service-specific failure code.

### macOS And Linux

On Unix-like platforms, `run_as_service` creates a Tokio runtime and directly blocks on `Service::run`. The native service manager remains responsible for process supervision, startup, restart, and termination.

## Restart And Configuration Changes

`Service::nudge_restart` exists for configuration changes made after the service is already installed. It first returns successfully when no service is installed. When installed, it attempts to stop the service and starts it again only if the stop operation succeeded.

If stopping fails, the method leaves the service running and returns success because the awaiting-authentication poll can still observe newly written configuration. If the service was stopped successfully but cannot be started again, the method returns an error so the operator can intervene.

This behavior prevents an accidental restart attempt from turning a running client into a stopped client.

## Uninstallation Flow

Uninstallation requires administrative or root privileges. The module resolves the installation path, removes legacy aliases, and delegates platform-specific cleanup to the uninstall helpers.

For an ordinary uninstall, it initializes `DeregistrationService` and passes it into the platform flow so the client can deregister after the service has stopped heartbeating. If deregistration initialization fails, the module logs a warning and continues with local cleanup. When `OPENFRAME_REINSTALL=1`, deregistration is skipped so the replacement installation retains the existing server-side identity.

The service adapter and platform uninstall implementations are responsible for removing the native registration and completing operating-system-specific cleanup. Service Core supplies the lifecycle decision and the identity-preservation rules.

## Installation Locations And Identifiers

| Platform | Executable Location | Registration Check |
| --- | --- | --- |
| macOS | `/usr/local/bin/openframe-client` | `/Library/LaunchDaemons/com.openframe.client.plist` |
| Linux | `/usr/local/bin/openframe-client` | `/etc/systemd/system/com.openframe.client.service` |
| Windows | Client installation directory, `bin/openframe-client.exe` | Windows service manager lookup for `com.openframe.client` |

The full service identifier is intentionally consistent across platforms. Native registration files and service-manager records may differ, but lifecycle operations use the same logical name.

## Error Handling And Operational Signals

Service Core uses contextual errors for failures that prevent a safe lifecycle transition, including:

- Directory health-check failures.
- Failure to initialize initial configuration.
- Failure to determine the current executable.
- Failure to create the installation directory.
- Failure to copy or restore the executable.
- Failure to construct or install the native service.
- Failure to create the runtime or start the service after a deliberate stop.

Other conditions are recoverable and logged as warnings, such as missing persisted machine information, inability to terminate a stale process, missing log-write capability, unsuccessful old-version uninstall during replacement, or failure to register the Windows Apps & Features entry.

The distinction is important: errors stop a transition that would leave the client unusable, while warnings allow installation or startup to continue with reduced functionality or deferred repair.

## Security And Privilege Considerations

Service installation and removal modify system directories, service registrations, executable permissions, and, on Windows, the machine `PATH`. The module therefore checks capabilities before service operations and requires administrator or root privileges for uninstallation.

The runtime does not treat missing log-write capability as authorization to stop the client. Instead, it records a warning and continues, allowing deployments with restricted logging permissions to operate when the core application directories are healthy.

The Windows registry helpers preserve the original `PATH` registry value type, including expandable string values. This avoids changing the semantics of existing environment variables while adding or removing the client’s binary directory.

## Failure Recovery And Upgrade Safety

Several mechanisms make the service resilient during upgrades:

- Native service managers keep the process alive and restart it after failures.
- Windows recovery delays avoid an immediate tight restart loop.
- Installation preserves machine credentials before old files are removed.
- Locked executable handling terminates stale processes and uses an aside file as a fallback.
- Reinstall operations suppress deregistration.
- Missing initial configuration causes a controlled wait instead of repeated failed starts.
- Restart nudging restarts only a service that the method successfully stopped.
- Startup cleanup repairs legacy aliases and Windows path state.

Together these behaviors make Service Core both an installation boundary and an operational recovery boundary for the OpenFrame Client.

## Extension Points

Changes to this module should be coordinated with the following contracts:

- `ServiceConfig` and `CrossPlatformServiceManager` for native service registration fields.
- `DirectoryManager` for installation, working, logging, and secured paths.
- `InitialConfigurationService` and `InstallationInitialConfigService` for configuration timing.
- `AgentRegistrationService`, `AgentConfigurationService`, and `MachineIdService` for identity preservation.
- Platform uninstall and system-service helpers for stop, start, deregistration, and cleanup semantics.
- `Client::new` and `Client::start` for the runtime startup contract.

When modifying installation or restart behavior, preserve the distinction between an ordinary uninstall and a reinstall. Changing that boundary can unintentionally deregister an active machine or create a new identity during an upgrade.

## Summary

Service Core gives the OpenFrame Client a consistent lifecycle across Windows, macOS, and Linux. It combines executable deployment, native service registration, configuration readiness, identity preservation, privilege checks, restart behavior, and graceful cleanup. Once those responsibilities are complete, the module hands control to the client runtime, allowing the rest of the OpenFrame Client services to perform remote management and monitoring work.
