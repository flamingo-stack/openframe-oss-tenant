# Service Adapter

The Service Adapter module provides the OpenFrame client with a single, cross-platform interface for installing, starting, stopping, and removing the client as an operating-system service. It translates a shared `ServiceConfig` into native service-manager metadata for macOS, Windows, and Unix-like systems.

The implementation is supplied by the `openframe-oss-lib` repository and consumed by the OpenFrame client. The source file for this module is [service_adapter.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service_adapter.rs).

## Purpose and Scope

Service Adapter isolates operating-system service-management details from the rest of the client. Callers configure the executable, identity, lifecycle behavior, logging, resource limits, and recovery policy once, then use the same manager methods regardless of the host platform.

The module is responsible for:

- Building stable service labels in the `com.openframe.<name>` namespace.
- Selecting the native service manager through the `service-manager` abstraction.
- Installing the client with the `run-as-service` argument.
- Configuring autostart, restart behavior, working directory, environment variables, and service identity.
- Translating logging and resource settings into platform-specific service configuration.
- Starting the service after a successful installation.
- Stopping a service before uninstalling it.
- Applying Windows Service Control Manager recovery actions when configured.

The module does not implement the client runtime itself. The configured executable must understand the `run-as-service` argument and provide the service process that the operating-system manager launches.

## Architectural Overview

`CrossPlatformServiceManager` is the public façade. `ServiceConfig` holds portable settings, while `RecoveryConfig` describes Windows-specific failure actions. The native `service-manager` implementation performs the final platform operation.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Manager["CrossPlatformServiceManager"]
    Manager --> Config["ServiceConfig"]
    Config --> Context["Service Install Context"]
    Manager --> Native["Native Service Manager"]
    Context --> Native
    Native --> Mac["macOS Launch Service"]
    Native --> Win["Windows Service Control Manager"]
    Native --> Unix["Unix Service Manager"]
    Manager --> Recovery["Windows Recovery Configuration"]
    Recovery --> Win
```

## Core Types

### ServiceConfig

`ServiceConfig` is the complete service definition. Its fields fall into several groups.

| Group | Fields | Purpose |
| --- | --- | --- |
| Basic identity | `name`, `display_name`, `description`, `exec_path` | Identifies the service and the executable to run. |
| Lifecycle | `run_at_load`, `keep_alive`, `restart_on_crash`, `restart_throttle_seconds` | Controls startup and restart behavior. |
| Environment | `working_directory`, `environment_vars` | Supplies the process working directory and environment. |
| Logging | `stdout_path`, `stderr_path` | Redirects standard output and error streams. |
| Process identity | `user_name`, `group_name` | Selects the account and group used by the service where supported. |
| Resource control | `file_limit`, `exit_timeout_seconds` | Configures open-file limits and shutdown timing where supported. |
| Process type | `is_interactive` | Maps to the macOS interactive process type. |
| Windows recovery | `recovery` | Adds SCM failure actions on Windows. |

The default configuration enables startup at load, keep-alive behavior, restart on crash, a ten-second restart throttle, and interactive process behavior. Identity strings and the executable path default to empty values, so callers should provide them before installation.

### RecoveryConfig

`RecoveryConfig` describes three Windows restart delays:

- `first_restart_secs` for the first failure.
- `second_restart_secs` for the second failure.
- `subsequent_restart_secs` for later failures.
- `reset_period_days` for resetting the failure count.
- `enable_on_non_crash_failures` to apply recovery actions to failures other than crashes.

The type is portable at the API level, but its operational effect is Windows-only. Other platforms ignore this configuration.

### CrossPlatformServiceManager

`CrossPlatformServiceManager` owns a `ServiceConfig` and exposes the service lifecycle API. It can be constructed incrementally or from a complete configuration:

- `new` creates a manager from a service name, display name, description, and executable path.
- `with_config` wraps an existing `ServiceConfig`.
- The setter methods mutate configuration and return `&mut Self`, allowing fluent setup.
- `install`, `start`, `stop`, and `uninstall` execute native service operations.

## Configuration Flow

The typical configuration flow is to create a manager, apply optional settings, and install it. Installation then starts the service automatically.

```mermaid
sequenceDiagram
    participant Caller
    participant Manager as CrossPlatformServiceManager
    participant Native as Native Service Manager
    participant Process as Client Process

    Caller->>Manager: new or with_config
    Caller->>Manager: Apply optional setters
    Caller->>Manager: install
    Manager->>Manager: Build service label
    Manager->>Native: Detect native manager
    Manager->>Manager: Build install context
    Manager->>Manager: Apply platform configuration
    Manager->>Native: Install service
    Native-->>Manager: Installation result
    Manager->>Native: Start service
    Native->>Process: Launch executable with run-as-service
    Process-->>Native: Running service process
    Native-->>Manager: Start result
    Manager-->>Caller: Result
```

## Service Identity and Launching

Every lifecycle operation derives the same label from the configured name:

```text
com.openframe.<lowercase service name>
```

The install context launches the configured executable with one argument:

```text
run-as-service
```

The configured `working_directory` is used when present. Otherwise, installation falls back to the client application-support directory returned by the platform directory subsystem. The configured environment-variable list is passed to the service manager as the service environment.

If no user is supplied, the implementation selects a platform default:

- macOS: `root`.
- Windows: `LocalSystem`.
- Other Unix-like systems: `root`.

Callers that need a different account should use `set_user`. Group selection is available through `set_group` where the native platform supports it.

## Platform Behavior

### macOS

On macOS, the adapter builds an XML property-list payload for the service manager. The payload can include:

- `Label` and `ProgramArguments`.
- `RunAtLoad`.
- `KeepAlive` behavior for crashed or unsuccessful processes.
- Standard output and error paths.
- Soft open-file limits.
- An interactive `ProcessType`.
- Restart throttling.
- `ExitTimeOut`, defaulting to ten seconds when not explicitly configured.
- User, group, and working-directory settings.

The executable path and `run-as-service` are represented as `ProgramArguments`. The generated label matches the label used by install, start, stop, and uninstall operations.

### Windows

On Windows, the adapter installs through the native service manager and uses `LocalSystem` by default. Windows restart recovery is applied after installation when `ServiceConfig.recovery` is present.

Recovery configuration creates three restart actions, one each for the first, second, and subsequent failures. It also configures the failure-count reset period. When `enable_on_non_crash_failures` is enabled, the Windows SCM is instructed to apply the actions to non-crash failures as well.

During uninstall, the adapter attempts to stop the service and waits for the process to terminate, polling for up to 60 seconds. Windows errors indicating that the service is already marked for deletion or does not exist are treated as successful removal states.

### Unix-Like Systems Other Than macOS

On other Unix-like systems, the adapter supplies advanced service options as serialized JSON. Depending on configuration, these options include:

- File-backed standard output and error logging.
- `LimitNOFILE` for the open-file limit.
- `Restart=on-failure`.
- `RestartSec` for restart throttling.

The portable restart policy is also set to `OnFailure` when `restart_on_crash` is enabled, or `Never` otherwise. The exact native service implementation is selected by the `service-manager` dependency.

## Lifecycle Operations

### Install

`install` performs the following steps:

1. Creates the normalized service label.
2. Detects the host's native service manager.
3. Resolves the working directory.
4. Copies the configured environment variables.
5. Selects the platform-appropriate restart policy.
6. Creates an installation context for the executable and `run-as-service`.
7. Applies platform-specific configuration.
8. Creates parent directories for configured log paths.
9. Installs the service.
10. Applies Windows recovery actions when applicable.
11. Starts the service.

Failures are wrapped with contextual error messages. Installation therefore fails if label creation, native-manager detection, service installation, recovery configuration, or the final start operation fails.

### Start

`start` rebuilds the service label, obtains the native service manager, creates a start context, and requests that the service manager launch the service.

### Stop

`stop` follows the same label and native-manager resolution path, then submits a stop context. It does not itself implement a polling loop; the Windows uninstall path adds that extra wait when needed.

### Uninstall

`uninstall` first attempts to stop the service. A stop failure is logged as a warning so cleanup can continue, which supports already-stopped services. It then removes platform-specific files, submits an uninstall context, and applies platform-specific handling for missing or already-deleted Windows services.

The adapter does not remove configured log files directly. It only creates their parent directories during installation; service-manager cleanup handles service registration removal.

## Configuration API

The setter methods update one field and return the manager for chained configuration:

| Method | Updated setting |
| --- | --- |
| `set_stdout_path` | Standard output destination. |
| `set_stderr_path` | Standard error destination. |
| `set_working_directory` | Service process working directory. |
| `set_user` | Service account name. |
| `set_group` | Service group name. |
| `set_restart_throttle` | Delay before a restart attempt. |
| `set_file_limit` | Maximum open-file limit where supported. |
| `set_exit_timeout` | Process exit timeout where supported. |

These methods do not install or validate the service immediately. Native validation occurs when `install`, `start`, `stop`, or `uninstall` is called.

## Error Handling and Observability

The module uses `anyhow::Result` and adds context at important integration boundaries, including service-label creation, native-manager detection, service installation, service start, service stop, service uninstall, and Windows recovery configuration.

It emits structured tracing messages for major lifecycle actions and configuration decisions:

- `debug` records the selected working directory and serialized platform configuration.
- `info` records installation, start, stop, uninstall, recovery configuration, and Windows process-wait progress.
- `warn` records non-fatal stop failures during uninstall, serialization failures for platform payloads, and incomplete Windows shutdown.

The adapter intentionally treats some cleanup conditions as non-fatal. In particular, uninstall can continue when stopping fails, and Windows service-not-found or already-marked-for-deletion responses are considered idempotent success states.

## Dependencies and Boundaries

The module combines the following implementation boundaries:

```mermaid
flowchart TD
    Config["ServiceConfig and RecoveryConfig"] --> Adapter["CrossPlatformServiceManager"]
    Adapter --> ServiceManager["service-manager crate"]
    Adapter --> Directories["Client Platform Directories"]
    Adapter --> Plist["macOS plist serialization"]
    Adapter --> Json["Linux advanced-options JSON"]
    Adapter --> Windows["Windows SCM recovery API"]
    ServiceManager --> Native["Operating-System Service Infrastructure"]
```

The surrounding OpenFrame client supplies the executable, configuration values, directories, and lifecycle triggers. Service Adapter supplies only the registration and control layer. Authentication, messaging, tool execution, logging pipelines, and client update workflows remain outside this module.

## Operational Considerations

- Configure a non-empty `name` and valid `exec_path` before installation.
- Ensure the selected service account can read and execute the binary and access its working directory.
- Ensure parent directories for log paths can be created by the installing process.
- Use `restart_on_crash` and the platform-specific recovery settings together when Windows failure handling needs distinct first, second, and subsequent delays.
- Treat `install` as an operation that both registers and starts the service.
- Treat `uninstall` as best-effort with respect to stopping an already-stopped service, but inspect the returned error for actual removal failures.
- Remember that `display_name` and `description` are part of the portable configuration, while the stable service-manager label is derived from `name`.

## Source Reference

The implementation documented here is the `service_adapter.rs` module in `openframe-oss-lib`, pinned in the supplied component snapshot. Refer to the [source implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service_adapter.rs) for exact signatures and platform-conditional behavior.
