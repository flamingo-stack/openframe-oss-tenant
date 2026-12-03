# Service Adapter

The Service Adapter module provides a platform-neutral interface for installing, starting, stopping, and uninstalling the OpenFrame client as an operating-system service. It is implemented in the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client application.

The module centralizes service metadata, process lifecycle policy, logging paths, identity settings, resource limits, and platform-specific recovery behavior. Callers configure a `CrossPlatformServiceManager`, then use the same lifecycle methods regardless of whether the client is running on macOS, Windows, or Linux.

Source implementation: [OpenFrame OSS Library `service_adapter.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service_adapter.rs)

## Module Responsibilities

The Service Adapter is responsible for:

- Representing service metadata and process settings through `ServiceConfig`.
- Representing Windows Service Control Manager failure actions through `RecoveryConfig`.
- Translating the shared configuration into the native service manager's installation context.
- Generating the service label `com.openframe.<lowercase-name>`.
- Passing the client executable the `run-as-service` argument.
- Selecting platform defaults for service identity, working directory, restart behavior, and logging.
- Creating parent directories for configured standard output and standard error files.
- Applying platform-specific configuration for macOS launch services and Unix service managers.
- Applying Windows recovery actions after installation when recovery configuration is present.
- Providing consistent `start`, `stop`, and `uninstall` operations.

The module does not implement the client process itself. The configured executable is expected to understand the `run-as-service` argument; the Service Adapter only registers and controls that executable with the operating system.

## Architecture Overview

```mermaid
flowchart TD
    Caller["OpenFrame Client Service Layer"] --> Manager["CrossPlatformServiceManager"]
    Manager --> Config["ServiceConfig"]
    Manager --> Native["Native Service Manager"]
    Config --> Context["Service Installation Context"]
    Context --> Native
    Native --> Platform["macOS, Windows, or Linux Service"]
    Manager --> Lifecycle["Start, Stop, or Uninstall"]
    Lifecycle --> Native
    Config --> Recovery["RecoveryConfig"]
    Recovery --> Windows["Windows SCM Recovery Actions"]
```

The client-facing abstraction is `CrossPlatformServiceManager`. It owns a `ServiceConfig` and delegates operating-system integration to the `service_manager` crate's native manager. The adapter uses `ServiceInstallCtx`, `ServiceStartCtx`, `ServiceStopCtx`, and `ServiceUninstallCtx` to perform the corresponding operations.

## Core Types

### `ServiceConfig`

`ServiceConfig` is the complete declarative description of the service. Its fields fall into the following groups.

| Group | Fields | Purpose |
| --- | --- | --- |
| Basic service information | `name`, `display_name`, `description`, `exec_path` | Identifies the service and selects the executable to run. |
| Process control | `run_at_load`, `keep_alive`, `restart_on_crash`, `restart_throttle_seconds` | Controls startup and restart behavior. |
| Environment | `working_directory`, `environment_vars` | Supplies the process working directory and environment. |
| Logging | `stdout_path`, `stderr_path` | Routes standard output and standard error to files when supported. |
| Identity | `user_name`, `group_name` | Selects the account and group used by the service. |
| Resource control | `file_limit`, `exit_timeout_seconds` | Applies file-descriptor and shutdown-time limits where supported. |
| Process type | `is_interactive` | Maps to the macOS interactive process type. |
| Windows recovery | `recovery` | Adds Windows SCM failure actions after installation. |

The default configuration has the following important behavior:

- The service is configured to run at load.
- The service is kept alive and restarted after a crash.
- The restart throttle defaults to 10 seconds.
- The process is interactive by default.
- No custom working directory, environment variables, log paths, user, group, resource limits, or Windows recovery policy are set.

`ServiceConfig` can be supplied directly with `CrossPlatformServiceManager::with_config`, or callers can use `CrossPlatformServiceManager::new` to set the required name, display name, description, and executable path while retaining the defaults.

### `RecoveryConfig`

`RecoveryConfig` describes Windows failure actions:

- `first_restart_secs` delays the restart after the first failure.
- `second_restart_secs` delays the restart after the second failure.
- `subsequent_restart_secs` delays later restarts.
- `reset_period_days` controls when the SCM failure counter resets.
- `enable_on_non_crash_failures` also treats qualifying non-crash failures as recovery events.

The recovery configuration is Windows-specific. It is ignored on other platforms.

### `CrossPlatformServiceManager`

`CrossPlatformServiceManager` owns the active configuration and exposes the module's lifecycle API:

- `new` creates a manager from the four primary service values.
- `with_config` creates a manager from a complete `ServiceConfig`.
- `install` registers and starts the service.
- `start` starts an already-installed service.
- `stop` stops the service.
- `uninstall` stops and removes the service.

The fluent setters mutate the owned configuration and return a mutable reference to the manager:

- `set_stdout_path`
- `set_stderr_path`
- `set_working_directory`
- `set_user`
- `set_group`
- `set_restart_throttle`
- `set_file_limit`
- `set_exit_timeout`

This allows configuration to be assembled before invoking `install`.

## Installation Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Adapter as Service Adapter
    participant Native as Native Service Manager
    participant OS as Operating System

    Caller->>Adapter: Configure service
    Caller->>Adapter: install()
    Adapter->>Adapter: Build service label
    Adapter->>Native: Detect native manager
    Adapter->>Adapter: Resolve working directory and identity
    Adapter->>Adapter: Build installation context
    Adapter->>Adapter: Apply platform-specific options
    Adapter->>Adapter: Create log directories
    Adapter->>Native: Install service
    Native->>OS: Register service
    Adapter->>Native: Apply Windows recovery when configured
    Adapter->>Native: Start service
    Native->>OS: Launch executable with run-as-service
    Native-->>Caller: Installation result
```

### Label Construction

Every lifecycle operation derives the same label from the configured service name:

```text
com.openframe.<lowercase-name>
```

The label is parsed into a `ServiceLabel`. If it cannot be created, the operation returns an error with context describing the label creation failure.

### Executable Invocation

The installation context uses the configured `exec_path` as the program and passes one argument:

```text
run-as-service
```

The service therefore starts through the client's service-mode entry point rather than through a platform-specific wrapper command.

### Working Directory and Identity

The installation working directory is the configured `working_directory`. If no directory is configured, the adapter uses the client's application-support directory.

The service account is selected in this order:

1. The configured `user_name`, when present.
2. `root` on macOS and other Unix platforms.
3. `LocalSystem` on Windows.

The configured group is represented in platform-specific configuration where the platform supports it.

### Environment and Startup

The adapter copies `environment_vars` into the installation context. The service's autostart value comes from `run_at_load`. The shared restart policy is selected as follows:

- On Windows, the generic service-manager restart policy is `Never`; Windows recovery actions are applied separately because the Windows service manager cannot encode the required restart policy through the generic installation context.
- On non-Windows platforms, `restart_on_crash` selects `OnFailure`; otherwise the policy is `Never`.

## Platform Behavior

### macOS

On macOS, the adapter builds an XML property-list configuration and places it in the installation context. The generated configuration can include:

- The service label.
- Program arguments containing the executable and `run-as-service`.
- `RunAtLoad`.
- `KeepAlive` settings that distinguish successful exits from crashes.
- Standard output and standard error paths.
- A soft file limit through `NumberOfFiles`.
- An interactive process type.
- A restart throttle.
- An exit timeout, defaulting to 10 seconds when no explicit value is provided.
- `AbandonProcessGroup` set to false.
- User and group names.
- A working directory.

The property list is serialized to XML. Serialization failures are logged as warnings rather than returned directly from platform-specific configuration assembly.

### Windows

On Windows, the adapter installs through the native service manager and then optionally configures Service Control Manager recovery actions. The recovery configuration creates three restart actions: first failure, second failure, and subsequent failures. Each action has its own delay.

During uninstallation, the adapter:

1. Attempts to stop the service.
2. Waits up to 60 seconds for the process to terminate.
3. Removes the service.

The uninstallation path treats Windows error codes 1072, meaning the service is already marked for deletion, and 1060, meaning the service does not exist, as successful idempotent outcomes. Other uninstallation errors are returned.

The Windows process-stop wait polls the service status every 500 milliseconds. A timeout is reported if the service remains active for the full 60-second period.

### Linux and Other Unix Platforms

On Unix platforms other than macOS, platform-specific options are serialized as a JSON object in the installation context. Supported options include:

- Standard output file configuration.
- Standard error file configuration.
- `LimitNOFILE` for the configured file limit.
- `Restart` set to `on-failure` when crash restarting is enabled.
- `RestartSec` set to the configured restart throttle.

The generic Unix path uses the native service manager selected by the `service_manager` crate. The adapter does not hard-code a single init system in its public API.

## Lifecycle Operations

### Install

`install` performs the complete registration sequence:

1. Construct the service label.
2. Detect the native service manager.
3. Resolve the working directory.
4. Copy environment variables.
5. Select the generic restart policy.
6. Build the installation context.
7. Apply platform-specific settings.
8. Create parent directories for configured log files.
9. Install the service.
10. Apply Windows recovery actions when configured.
11. Start the newly installed service.

Because installation ends by calling `start`, a successful result indicates that both registration and the start request completed successfully.

### Start

`start` creates a `ServiceStartCtx` using the derived service label and delegates to the native manager. It is appropriate for restarting an installed service after it has been stopped.

### Stop

`stop` creates a `ServiceStopCtx` using the same label and delegates to the native manager. Errors are returned to the caller; the uninstall operation separately treats a stop failure as a warning because the service may already be stopped.

### Uninstall

`uninstall` first attempts to stop the service, removes platform-specific files through the adapter hook, and then submits a `ServiceUninstallCtx`. The current file-removal hook performs no explicit deletion because the service manager is responsible for service registration cleanup.

## Configuration And Data Flow

```mermaid
flowchart LR
    Input["Caller Configuration"] --> ServiceConfig["ServiceConfig"]
    RecoveryConfig["RecoveryConfig"] --> ServiceConfig
    ServiceConfig --> Label["Service Label"]
    ServiceConfig --> InstallCtx["ServiceInstallCtx"]
    ServiceConfig --> PlatformConfig["Platform Configuration"]
    InstallCtx --> NativeManager["Native Service Manager"]
    PlatformConfig --> NativeManager
    NativeManager --> Registered["Registered Service"]
    Registered --> Process["Client Process"]
    Process --> Logs["Configured Log Files"]
```

The configuration is kept in memory until an operation is invoked. Installation then splits it into three related outputs:

- A service label used for identity and all later lifecycle operations.
- A generic installation context used by the service-manager abstraction.
- Platform-specific settings encoded as macOS property-list XML or Unix JSON options.

## Logging And File Preparation

When `stdout_path` or `stderr_path` is configured, `install` attempts to create each path's parent directory before registering the service. Directory creation is intentionally best effort: failures are ignored by the directory-preparation helper, while the service installation itself remains responsible for reporting later platform errors.

The adapter emits diagnostic messages through `tracing`, including:

- The selected working directory.
- Installation, start, stop, and uninstall operations.
- Platform-specific serialization failures.
- Windows recovery configuration.
- Non-fatal stop and process-termination issues during uninstallation.

## Error Handling And Idempotency

The module uses `anyhow::Result` and adds operation-specific context to errors such as failure to create a label, detect a native manager, install a service, start a service, stop a service, or configure Windows recovery.

Uninstallation is intentionally tolerant of common already-absent states:

- A stop failure is logged as a warning so cleanup can continue.
- On Windows, an already-deleted or already-marked-for-deletion service is treated as uninstalled.
- Failure to stop a Windows process within the wait period is logged as a warning before the uninstall request proceeds.

Installation and lifecycle start or stop operations are not silently converted into success when the native manager reports an error.

## Relationship To The Client Runtime

The Service Adapter is a low-level platform integration module within the OpenFrame client. The surrounding service layer decides when the client should be installed, run, restarted, or removed, while the Service Adapter translates those decisions into native service-manager operations.

The adapter is therefore complementary to the client service core:

- The service core coordinates application-level service behavior.
- The Service Adapter owns operating-system registration and lifecycle calls.
- Platform modules provide supporting paths, permissions, process, and system-service behavior used by the wider client runtime.
- The configured executable remains responsible for the actual OpenFrame client runtime after it is launched with `run-as-service`.

## Operational Considerations

- Use a stable `name`; changing it changes the derived operating-system service label.
- Set explicit output and error paths when service-hosted logging must be persisted outside the service manager's default behavior.
- Set `working_directory` when the client depends on a directory other than the application-support directory.
- Configure `user_name` and `group_name` deliberately because the platform defaults are privileged accounts.
- Use `recovery` on Windows when restart delays and reset behavior must be controlled by SCM.
- Treat `install` as a start operation as well as a registration operation.
- Call `stop` before maintenance that requires the client process to be inactive.
- Use `uninstall` for removal so the adapter can perform its platform-specific stop and cleanup sequence.

## API Summary

| Component | Role |
| --- | --- |
| `CrossPlatformServiceManager::new` | Creates a manager from basic service metadata and an executable path. |
| `CrossPlatformServiceManager::with_config` | Creates a manager from a complete service configuration. |
| `CrossPlatformServiceManager::install` | Registers, configures, and starts the service. |
| `CrossPlatformServiceManager::start` | Starts an installed service. |
| `CrossPlatformServiceManager::stop` | Stops an installed service. |
| `CrossPlatformServiceManager::uninstall` | Stops and removes an installed service. |
| `set_stdout_path`, `set_stderr_path` | Configure standard output and error destinations. |
| `set_working_directory` | Configure the process working directory. |
| `set_user`, `set_group` | Configure the service identity. |
| `set_restart_throttle` | Configure restart delay behavior. |
| `set_file_limit` | Configure the open-file limit where supported. |
| `set_exit_timeout` | Configure the shutdown timeout where supported. |
| `ServiceConfig` | Stores cross-platform service metadata and policy. |
| `RecoveryConfig` | Stores Windows SCM failure-action settings. |
