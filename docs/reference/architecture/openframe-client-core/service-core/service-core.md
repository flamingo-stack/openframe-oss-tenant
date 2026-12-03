# Service Core

The Service Core module is the lifecycle boundary for the OpenFrame Client daemon. It turns the client binary into a managed operating-system service, controls installation and removal, selects platform-specific service behavior, and starts the asynchronous client runtime only after local configuration is valid.

The implementation is provided by the `openframe_agent_lib` artifact in OpenFrame OSS Library. This repository consumes that library as part of the OpenFrame Client packaging flow. The source analyzed for this documentation is [service.rs in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service.rs).

## Responsibilities

Service Core has five primary responsibilities:

- Detect whether the client service is already installed.
- Install or upgrade the client binary and register a persistent operating-system service.
- Start the client with the correct platform entry point and runtime behavior.
- Uninstall the service and coordinate deregistration and cleanup.
- Restart an installed service after authentication configuration changes.

It deliberately delegates detailed concerns to neighboring library components: directory management, permissions, initial configuration, registration, deregistration, platform service adapters, and the client runtime itself. Service Core coordinates those components rather than duplicating their implementation.

## Architecture Overview

The `Service` type is intentionally stateless. Its associated functions provide lifecycle operations, while `Client` owns the actual long-running application behavior after the service has passed its environment and configuration gates.

```mermaid
flowchart TD
    Operator["Operator or Installer"] --> Service["Service Core"]
    Service --> Install["Install and Upgrade"]
    Service --> Run["Run and Start"]
    Service --> Uninstall["Uninstall"]
    Service --> Restart["Nudge Restart"]
    Install --> Adapter["Cross-Platform Service Manager"]
    Run --> Config["Initial Configuration"]
    Run --> Client["Client Runtime"]
    Uninstall --> Deregistration["Deregistration Service"]
    Service --> Directories["Directory Manager"]
    Service --> Permissions["Permission Utilities"]
    Adapter --> Windows["Windows SCM"]
    Adapter --> MacOS["macOS LaunchDaemon"]
    Adapter --> Linux["Linux systemd"]
```

## Public Surface

| Component | Role |
| --- | --- |
| `Service::new` | Creates the stateless service façade. |
| `Service::is_installed` | Checks for the platform-specific service registration. |
| `Service::install` | Validates directories, persists configuration, installs the binary, and registers the service. |
| `Service::uninstall` | Requires administrator privileges and removes the service through platform-specific cleanup. |
| `Service::run` | Executes common startup checks, waits for authentication when necessary, and starts `Client`. |
| `Service::run_as_service` | Enters Windows service dispatch or runs the asynchronous service directly on Unix-like systems. |
| `Service::nudge_restart` | Restarts an installed service so newly saved configuration is loaded immediately. |
| `Service::get_install_location` | Returns the standard executable path for the current operating system. |

The module also exposes `FULL_SERVICE_NAME`, whose value is `com.openframe.client`, and `REINSTALL_ENV`, whose value is `OPENFRAME_REINSTALL`. The latter prevents an upgrade-driven uninstall from deregistering the machine before the replacement installation is ready.

## Lifecycle States

The service can be understood as a small state machine. Installation and startup are separate: a parameterless installation may register the service before authentication has been completed.

```mermaid
stateDiagram-v2
    [*] --> NotInstalled
    NotInstalled --> Installing: install
    Installing --> Installed: service registration succeeds
    Installing --> NotInstalled: installation fails
    Installed --> AwaitingAuth: run without initial configuration
    AwaitingAuth --> Starting: configuration appears
    Installed --> Starting: run with configuration
    Starting --> Running: Client starts
    Running --> Stopping: stop or shutdown
    Stopping --> Installed: service stops
    Installed --> Uninstalling: uninstall
    Uninstalling --> NotInstalled: cleanup succeeds
    Running --> Recovering: process failure
    Recovering --> Starting: service manager restarts process
```

## Installation Flow

`Service::install` is asynchronous because it may invoke the existing binary, wait for cleanup, and perform process-management operations.

### Existing Installation Handling

When `is_installed` reports an existing service, installation performs an upgrade-oriented preparation sequence:

1. Read persisted machine information.
2. If it is missing, attempt to recover the machine ID and client secret from the existing agent configuration.
3. Persist recovered credentials when both values are non-empty.
4. Ask `MachineIdService` to preserve the machine identity.
5. Launch the installed binary with the `uninstall` command and set `OPENFRAME_REINSTALL=1`.
6. Continue even if the old uninstall returns a non-zero status, while logging the condition.
7. Wait three seconds for asynchronous cleanup before proceeding.

The reinstall environment marker is important. A normal uninstall should deregister the agent, but an upgrade must preserve its identity and registration data.

### Configuration Preparation

Before registering the operating-system service, the implementation:

- Creates a `DirectoryManager`.
- Runs its directory health check.
- Creates an `InstallationInitialConfigService`.
- Saves installation parameters unless the operation is parameterless.

For a parameterless installation, configuration is intentionally deferred to the `openframe-client auth` command. This allows deployment of the service before tenant credentials are available.

### Binary Installation

The current executable is copied to the standard installation location. If the target is already in use, the implementation:

1. Finds and terminates other processes running from the target path.
2. Retries the copy.
3. If necessary, moves the old binary aside as an `.exe.old` file and retries again.
4. Restores the old binary if the final copy fails and restoration is possible.

On Unix-like systems, the installed binary receives executable permissions equivalent to `rwxr-xr-x`. On Windows, the containing directory is added to the system `PATH`, preserving the original registry value type and broadcasting an environment-change notification.

### Service Registration Configuration

The service is registered with the following shared settings:

| Setting | Value or behavior |
| --- | --- |
| Service name | `client` |
| Full service identifier | `com.openframe.client` |
| Display name | `OpenFrame Client Service` |
| Startup | Load at boot and keep alive |
| Crash handling | Restart on crash with a ten-second throttle |
| Working directory | Application support directory |
| Standard output | `logs/daemon_output.log` |
| Standard error | `logs/daemon_error.log` |
| Open file limit | 4096 |
| Exit timeout | 10 seconds |
| Interactive mode | Enabled in the service configuration |
| Windows recovery | First restart after 10 seconds, second after 60 seconds, subsequent restarts after 300 seconds |
| Recovery reset | One day of clean operation |

The configured service account is platform-dependent: `LocalSystem` on Windows, `root:wheel` on macOS, and `root:root` on Linux.

## Platform Integration

Service Core uses compile-time platform selection for the service entry point and installation path, while `CrossPlatformServiceManager` abstracts service registration details.

```mermaid
flowchart LR
    ServiceCore["Service Core"] --> Manager["Cross-Platform Service Manager"]
    Manager --> Win["Windows Service Control Manager"]
    Manager --> Mac["macOS LaunchDaemon"]
    Manager --> Sys["Linux systemd"]
    ServiceCore --> WinEntry["Windows Service Dispatcher"]
    WinEntry --> WinMain["Windows Service Main"]
    WinMain --> Tokio["Tokio Runtime"]
    Mac --> Direct["Direct Async Runtime"]
    Sys --> Direct
```

### Windows

`run_as_service` calls the Windows service dispatcher with `com.openframe.client`. The dispatcher invokes the service main function, which:

- Registers a control handler for stop and shutdown events.
- Reports a running status to the Service Control Manager.
- Creates a Tokio runtime.
- Runs `Service::run` in a task.
- Waits for either service completion or a stop signal.
- Reports a clean or failed stopped status.

The recovery policy is configured during installation. Windows `PATH` updates use raw registry values so expandable values such as `%SystemRoot%` retain their registry type.

### macOS and Linux

On non-Windows platforms, `run_as_service` creates a Tokio runtime and directly blocks on `Service::run`. The service manager supplies the operating-system registration and restart behavior. The standard executable location is `/usr/local/bin/openframe-client` on both macOS and Linux.

## Startup and Authentication Gate

`Service::run` is the common runtime entry point. It first chooses normal or development directories based on the presence of `OPENFRAME_DEV_MODE`, checks logging capabilities, and performs a directory health check.

If initial configuration is absent, the service does not construct `Client` and crash-loop. Instead, it polls at the configured awaiting-auth interval until configuration is written. Corrupt configuration is reported with an instruction to rerun `openframe-client auth`.

Once configuration exists, the service constructs `Client` and awaits `Client::start`.

```mermaid
sequenceDiagram
    participant SCM as Service Manager
    participant Core as Service Core
    participant Dirs as Directory Manager
    participant Config as Initial Configuration
    participant Client as Client Runtime
    SCM->>Core: Start service
    Core->>Dirs: Select directories and run health check
    Core->>Config: Check configuration
    alt configuration is absent
        Core->>Core: Poll until auth writes configuration
        Config-->>Core: Configuration detected
    else configuration is present
        Config-->>Core: Configuration available
    end
    Core->>Client: Construct client
    Core->>Client: Start asynchronous runtime
    Client-->>Core: Completion or failure
    Core-->>SCM: Stop status
```

This gate also explains `nudge_restart`. Configuration is read when `Client` is constructed; restarting the service forces a new construction and applies credentials written by a later authentication command.

## Uninstallation Flow

`Service::uninstall` first verifies administrative privileges through `PermissionUtils::is_admin`. It refuses to proceed without administrator or root access.

For a normal uninstall, it initializes `DeregistrationService` and passes it to the platform cleanup implementation so the agent can be deregistered after the service has stopped reporting. When `OPENFRAME_REINSTALL=1`, deregistration is skipped because the operation is part of an upgrade.

The method also removes a legacy executable alias before dispatching to the platform-specific uninstall path. The provided implementation contains explicit Windows and macOS cleanup calls; the service adapter and platform modules own the details of stopping the service, removing registration, and deleting installed artifacts.

## Restart Semantics

`Service::nudge_restart` is deliberately conservative:

1. Return successfully when the service is not installed.
2. Attempt to stop the service.
3. If stopping fails, leave the service running and return successfully because the awaiting-auth poll can still observe the configuration.
4. Start the service again only when this method successfully stopped it.
5. Return an error only if the stopped service cannot be started.

This avoids starting a service that an operator intentionally stopped and avoids converting a harmless stop failure into an unnecessary outage.

## Dependencies and Collaborators

The module coordinates the following components from OpenFrame Client Core:

- **Directory management:** resolves application support, log, installation, and secured directories and performs health checks.
- **Permission utilities:** checks administrative status and capabilities such as service management and system-directory writes.
- **Initial configuration:** builds installation configuration, detects whether authentication has completed, and identifies corrupt configuration data.
- **Agent configuration and registration:** preserves machine credentials during upgrades and performs registration-related persistence.
- **Machine identity:** keeps the machine ID stable across replacement installations.
- **Deregistration:** performs best-effort removal from the tenant during normal uninstall.
- **Platform service management:** installs, starts, stops, and removes Windows, macOS, or Linux service registrations.
- **Client runtime:** owns the long-running management, monitoring, messaging, update, and tool operations after startup.

These collaborators are not reimplemented by Service Core. Their contracts are consumed through the Rust APIs imported in `service.rs`.

## Error and Recovery Behavior

Errors are returned with context using `anyhow`, allowing callers and logs to identify the failed lifecycle stage. Important failure conditions include:

- Directory health-check failure.
- Invalid or unavailable initial configuration.
- Failure to copy or replace the installed binary.
- Failure to register the operating-system service.
- Missing administrator privileges during uninstall.
- Failure to stop and restart the service after configuration changes.
- Failure to create the Windows service runtime or dispatcher.

The service manager provides automatic process recovery for crashes. The Windows entry point separately reports service exit codes, and the common startup path logs capability deficiencies without necessarily refusing to run. This distinction supports restricted service accounts while still surfacing missing permissions.

## Operational Considerations

- Run installation and uninstallation with the privileges required to write system directories and register services.
- Use `openframe-client auth` after a parameterless installation to write tenant configuration.
- Treat `OPENFRAME_DEV_MODE` as a development-only switch because it changes directory selection from system locations to user-oriented locations.
- Inspect the configured daemon output and error logs when startup or service registration fails.
- Preserve the machine-information store during upgrades; deleting it can force loss of the existing machine identity.
- Do not manually start a second copy from the installed path while an upgrade is replacing the binary, because file locks can trigger the process-termination and binary-sidecar path.

## Source Reference

The implementation documented here is maintained in OpenFrame OSS Library:

- [Service Core implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service.rs)

The source library is consumed by OpenFrame OSS Tenant through the OpenFrame Client packaging and service deployment flow.
