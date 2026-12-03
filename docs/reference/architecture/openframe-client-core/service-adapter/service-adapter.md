# Service Adapter

The Service Adapter module provides the OpenFrame client with a single service-management API across macOS, Windows, and other Unix-like systems. It translates a platform-neutral `ServiceConfig` into the native service-manager representation, installs the client executable as a background service, starts and stops it, and removes the service during uninstallation.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. In this repository it is used by the OpenFrame client runtime, which invokes the executable with the `run-as-service` argument when the operating system launches the installed service.

[View the source implementation in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/service_adapter.rs)

## Purpose And Scope

Service Adapter isolates operating-system service lifecycle details from the rest of the client. Callers configure a service once and use the same operations regardless of the host platform:

- Construct a manager with `new` or `with_config`.
- Adjust logging, identity, working-directory, restart, and resource settings through fluent setters.
- Install and automatically start the service.
- Start or stop an existing service.
- Stop and uninstall a service, including platform-specific cleanup behavior.

The module does not implement the client workload itself. The installed service launches the configured executable with `run-as-service`; the client service runtime is responsible for interpreting that mode. Service Adapter also does not provide a status or health-query API.

## Architecture Overview

The module uses the `service_manager` crate as the common boundary to native service managers. Platform-specific configuration is serialized into the installation context only where the target platform supports it.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Manager["CrossPlatformServiceManager"]
    Manager --> Config["ServiceConfig"]
    Config --> Context["ServiceInstallCtx"]
    Manager --> Native["Native ServiceManager"]
    Context --> Native
    Native --> Mac["macOS launchd"]
    Native --> Win["Windows SCM"]
    Native --> Unix["Unix service manager"]
    Native --> Process["Client Executable with run-as-service"]
```

### Main Types

#### `CrossPlatformServiceManager`

The primary façade. It owns a `ServiceConfig` and exposes lifecycle operations plus fluent configuration methods. Each lifecycle method derives the service label, obtains the native manager, creates the relevant context, and delegates to `service_manager`.

#### `ServiceConfig`

The platform-neutral configuration object. It contains identity, process, environment, logging, account, resource, and restart settings. `Default` supplies the normal client-service defaults:

- Run at load: enabled.
- Keep alive: enabled.
- Restart on crash: enabled.
- Restart throttle: 10 seconds.
- Interactive process: enabled.
- Working directory, environment variables, log paths, user, group, file limit, exit timeout, and Windows recovery: unset.

`keep_alive` is part of the configuration model, but the shown installation path does not read it directly. On macOS, the generated plist expresses keep-alive behavior as `SuccessfulExit=false` and `Crashed=true`.

#### `RecoveryConfig`

Windows-specific failure-action settings. It defines delays for the first, second, and subsequent restarts, a reset period in days, and whether recovery actions also apply to non-crash failures.

## Service Identity And Launch Contract

Every service receives the label:

```text
com.openframe.<lowercase service name>
```

The label is used consistently for installation, start, stop, and uninstallation. The installation context launches the configured executable with one argument:

```text
run-as-service
```

The effective service account is selected in this order:

1. `ServiceConfig.user_name`, when explicitly configured.
2. `root` on macOS and other Unix-like systems.
3. `LocalSystem` on Windows.

The configured group is retained for platform-specific configuration, but the common `ServiceInstallCtx` carries the selected username.

## Configuration Model

| Area | Configuration | Behavior |
| --- | --- | --- |
| Identity | `name`, `display_name`, `description` | Defines service identity and descriptive metadata. The normalized `name` determines the native label. |
| Executable | `exec_path` | Program launched by the service manager. |
| Startup | `run_at_load` | Controls automatic startup in the installation context. |
| Recovery | `restart_on_crash`, `restart_throttle_seconds` | Enables failure restart behavior where the platform adapter supports it. |
| Working directory | `working_directory` | Uses the configured path or the client application-support directory. |
| Environment | `environment_vars` | Passes key-value pairs to the service installation context. |
| Logging | `stdout_path`, `stderr_path` | Configures output destinations and creates their parent directories when possible. |
| Identity | `user_name`, `group_name` | Selects the service account and platform-specific group setting. |
| Resources | `file_limit`, `exit_timeout_seconds` | Configures open-file and shutdown limits where supported. |
| Process type | `is_interactive` | Maps to the macOS `Interactive` process type when enabled. |
| Windows recovery | `recovery` | Adds Windows SCM failure actions after installation. |

The fluent setters mutate the owned configuration and return `&mut Self`, allowing chained setup before calling a lifecycle operation:

- `set_stdout_path` and `set_stderr_path` configure output files.
- `set_working_directory` selects the process directory.
- `set_user` and `set_group` select service identity values.
- `set_restart_throttle` controls the restart delay.
- `set_file_limit` configures the open-file limit.
- `set_exit_timeout` configures the shutdown timeout.

## Installation Flow

`install` performs the following sequence:

1. Builds the normalized `com.openframe.*` service label.
2. Detects the native service-management implementation.
3. Resolves the working directory, defaulting to the application-support directory.
4. Copies configured environment variables into the installation context.
5. Selects the restart policy. Windows uses `RestartPolicy::Never` in the common context because recovery is applied through Windows SCM after installation. Non-Windows targets use `OnFailure` or `Never` based on `restart_on_crash`.
6. Creates a `ServiceInstallCtx` for the executable and `run-as-service` argument.
7. Adds platform-specific options.
8. Attempts to create parent directories for configured log paths.
9. Installs the service through the native manager.
10. On Windows, applies `RecoveryConfig` failure actions when supplied.
11. Starts the newly installed service.

```mermaid
flowchart TD
    Start["install()"] --> Label["Build normalized service label"]
    Label --> Detect["Detect native service manager"]
    Detect --> Resolve["Resolve working directory and environment"]
    Resolve --> Policy["Select restart policy"]
    Policy --> Context["Build installation context"]
    Context --> Platform["Apply platform-specific settings"]
    Platform --> Logs["Create log parent directories"]
    Logs --> Install["Install service"]
    Install --> Recovery{{"Windows recovery configured?"}}
    Recovery -->|"Yes"| Apply["Apply SCM failure actions"]
    Recovery -->|"No"| StartService["Start service"]
    Apply --> StartService
    StartService --> Done["Return success"]
```

Any failure before the final start is returned as an error with contextual information. Because installation ends by calling `start`, a successful return means the service was installed and the start request succeeded.

## Platform Adaptation

### macOS

The adapter builds an XML plist and places it in `ServiceInstallCtx.contents`. The plist can include:

- `Label` and `ProgramArguments`.
- `RunAtLoad`.
- A `KeepAlive` dictionary that restarts after crashes and does not treat a successful exit as a keep-alive condition.
- Standard output and error paths.
- `SoftResourceLimits.NumberOfFiles`.
- `ProcessType=Interactive` when configured.
- `ThrottleInterval` for crash restart throttling.
- `ExitTimeOut`, defaulting to 10 seconds when no explicit value is provided.
- `UserName`, `GroupName`, and `WorkingDirectory` when configured.
- `AbandonProcessGroup=false`.

The service account defaults to `root` unless an explicit user is configured.

### Windows

The common installation context deliberately uses no restart policy. After installation, `RecoveryConfig` is translated into three Windows SCM restart actions: first failure, second failure, and subsequent failures. The reset period is converted from days to seconds. When requested, recovery actions are enabled for non-crash failures as well as crashes.

During uninstallation, the adapter waits up to 60 seconds for the service process to stop. Windows errors indicating that a service is already marked for deletion or does not exist are treated as successful end states. Other uninstall errors are returned.

The default service account is `LocalSystem` unless `user_name` is set.

### Other Unix-Like Systems

The adapter serializes advanced options as JSON in `ServiceInstallCtx.contents`. Supported options include:

- File-backed standard output and error paths.
- `LimitNOFILE` for the configured file limit.
- `Restart=on-failure` and `RestartSec` when crash restart is enabled.

The default service account is `root` unless explicitly overridden.

## Lifecycle Operations

### `start`

Creates the service label, detects the native manager, creates a `ServiceStartCtx`, and delegates to the manager. It does not verify application health after the manager accepts the start request.

### `stop`

Creates a `ServiceStopCtx` and delegates to the native manager. Errors are returned directly with service-operation context.

### `uninstall`

Attempts to stop the service first and logs a warning if stopping fails, allowing cleanup to continue. On Windows it additionally waits for process termination. It then creates a `ServiceUninstallCtx`, removes platform-specific files through the adapter hook, and delegates uninstallation. The current file-removal hook performs no direct file deletion because cleanup is delegated to the service manager.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Adapter as Service Adapter
    participant Native as Native Service Manager
    participant Proc as Client Service Process
    Caller->>Adapter: uninstall()
    Adapter->>Native: stop(service label)
    Native-->>Adapter: stop result
    Adapter->>Proc: wait for termination on Windows
    Proc-->>Adapter: stopped or timeout
    Adapter->>Native: uninstall(service label)
    Native-->>Adapter: uninstall result
    Adapter-->>Caller: success or contextual error
```

## Error Handling And Operational Notes

- Service labels and native-manager discovery are validated before lifecycle requests proceed.
- Errors from native installation, start, stop, and uninstallation are wrapped with operation context.
- Log-directory creation is best effort: failures from `create_dir_all` are ignored. Operators should ensure configured log parents are writable if log delivery is required.
- Platform-specific serialization failures are logged as warnings rather than returned from `apply_platform_specific_config`. The native manager may therefore receive a context without those optional advanced settings.
- `install` starts the service immediately; callers should not assume installation is a passive registration operation.
- `uninstall` is intentionally tolerant of a failed stop and, on Windows, of already-deleted or already-pending-deletion services.
- `start` and `stop` do not perform an explicit existence check or wait for a steady-state health signal.
- The Windows process-stop wait has a fixed 60-second call-site timeout.

## Component Inventory

| Component | Responsibility |
| --- | --- |
| `CrossPlatformServiceManager::new` | Creates a manager with required identity and executable values plus defaults. |
| `CrossPlatformServiceManager::with_config` | Creates a manager from a complete `ServiceConfig`. |
| `ServiceConfig` | Stores portable service settings. |
| `RecoveryConfig` | Stores Windows SCM failure-action settings. |
| `set_stdout_path` / `set_stderr_path` | Configure service output destinations. |
| `set_working_directory` | Configure the process working directory. |
| `set_user` / `set_group` | Configure service identity. |
| `set_restart_throttle` | Configure restart delay. |
| `set_file_limit` | Configure the open-file limit. |
| `set_exit_timeout` | Configure shutdown timeout. |
| `install` | Installs and starts the service. |
| `start` | Starts an installed service. |
| `stop` | Stops an installed service. |
| `uninstall` | Stops and removes an installed service. |
| `apply_windows_recovery` | Applies Windows SCM failure actions when compiled for Windows. |

## Relationship To The Client Runtime

Service Adapter is an infrastructure boundary used by the OpenFrame client’s service lifecycle. The neighboring client service layer coordinates higher-level installation and execution behavior, while Service Adapter handles the native registration contract and lifecycle calls. The adapter’s only application-specific launch convention is the `run-as-service` argument and the `com.openframe.*` label namespace; all other process behavior remains in the client executable and its service runtime.

## Dependency And Delivery Context

The implementation comes from OpenFrame OSS Library and is consumed through the `openframe_agent_lib` Cargo artifact. The adapter relies on these implementation-level dependencies visible in the source:

- `service_manager` for portable installation, start, stop, and uninstall contexts.
- `anyhow` for contextual error propagation.
- `tracing` for lifecycle diagnostics.
- `plist` for macOS launch configuration.
- `serde_json` for Unix advanced-option serialization.
- `windows_service` for Windows SCM recovery actions.

In the tenant deployment, the OpenFrame client is packaged as one of the client-facing runtime components. This module does not expose network endpoints, persistence schemas, or message subjects; its boundary is local operating-system service management.
