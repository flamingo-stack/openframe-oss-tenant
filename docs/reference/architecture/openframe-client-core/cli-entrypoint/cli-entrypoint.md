# Cli Entrypoint

The Cli Entrypoint module is the command-line boundary for the OpenFrame client. It parses process arguments, configures the console, creates the Tokio runtime required by asynchronous client operations, and dispatches each supported command to the corresponding client subsystem.

The implementation is provided by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is consumed by this repository's OpenFrame client application. The source is [`clients/openframe-client/src/cli.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/cli.rs).

## Purpose and Scope

Cli Entrypoint is intentionally thin. It owns command-line grammar and top-level dispatch, while installation, authentication, health checks, service execution, permissions, restart, and uninstall behavior remain in dedicated command modules.

Its responsibilities are:

- Configure the process console before argument parsing.
- Parse the executable name, version, help text, subcommands, and installation arguments with `clap`.
- Translate `InstallArgs` into `InstallConfigParams`.
- Create one Tokio runtime for commands that need asynchronous work.
- Dispatch visible and service-manager commands.
- Preserve a legacy no-subcommand path for existing installations.
- Define small health-check support helpers for logging and automatic remediation.

It does not implement registration, token handling, service management, health-check rules, or platform-specific repair logic itself.

## Position in the Client

The module is part of the Rust OpenFrame client assembled by OpenFrame OSS Library. The published `openframe_agent_lib` dependency is pinned to version `v0.0.5` in this repository's dependency graph. The CLI is the process entry boundary; the selected command then enters the appropriate client subsystem.

```mermaid
flowchart LR
    User["Operator or Service Manager"] --> Binary["openframe-client binary"]
    Binary --> Entry["Cli Entrypoint run()"]
    Entry --> Install["Install command"]
    Entry --> Auth["Auth command"]
    Entry --> Doctor["Doctor command"]
    Entry --> Uninstall["Uninstall command"]
    Entry --> Service["Run as service"]
    Entry --> Permissions["Permission check"]
    Entry --> Restart["Restart service"]
    Entry --> Legacy["Legacy agent mode"]
```

## Public Entry Point

### `run`

`run()` is the module's public entry point:

1. Calls `crate::platform::configure_console()`.
2. Parses the process arguments with `Cli::parse()`.
3. Creates a Tokio runtime with `Runtime::new()`.
4. Matches the optional command.
5. Delegates to the selected command implementation.
6. Returns `Ok(())` after dispatch when runtime creation succeeds.

Argument parsing is performed by `clap`. Invalid arguments, missing values, and unknown subcommands are handled by the parser's normal command-line error and help behavior before dispatch occurs.

The dispatch match is terminated as a statement. The command modules receive the runtime or command-specific arguments, but this wrapper does not transform command results into a separate CLI result at this layer. Command implementations therefore remain responsible for their own operational error handling and process behavior.

## Command Model

The parser identifies the executable as `openframe-client`, obtains the version from the compile-time `OPENFRAME_VERSION` environment value, and exposes the following subcommands.

| Command | Visibility | Purpose | Delegate |
| --- | --- | --- | --- |
| `install` | Public | Install the OpenFrame client as a system service. | `install::run` |
| `auth` | Public | Authenticate an installed client with its tenant after a parameterless install. | `auth::run` |
| `doctor` | Public | Run an environment health check using configuration from the installed agent. | `healthcheck::run` |
| `uninstall` | Public | Uninstall the OpenFrame client service. | `uninstall::run` |
| `run-as-service` | Hidden | Start the client under a service manager. | `agent::run_as_service` |
| `check-permissions` | Hidden | Check whether the current process has the required permissions. | `permissions::run` |
| `restart-service` | Hidden | Stop and start the client service, primarily for applying feature flags. | `restart::run` |
| no subcommand | Compatibility path | Run the legacy client mode. | `agent::run_legacy` |

The hidden commands are still part of the parser's command model. They are omitted from normal help output because they are intended for service management or internal client workflows rather than routine operator use.

## Installation Arguments

`InstallArgs` is shared by the `install` and `auth` commands. It captures optional tenant, identity, logging, tagging, and remote-access settings.

| CLI option | Rust field | Meaning |
| --- | --- | --- |
| `--serverUrl` | `server_url` | Tenant or server URL used during setup. |
| `--initialKey` | `initial_key` | Initial enrollment key. |
| `--logKey` | `log_key` | Log-stream key. If absent, the key can be fetched after registration. |
| `--orgId` | `org_id` | Organization identifier. |
| `--userId` | `user_id` | User identifier associated with setup. |
| `--tag` | `tags` | Repeatable device tags. |
| `--remote-access-mode` | `remote_access_mode` | Remote-access mode applied after registration. Parsed as a `RemoteAccessMode` enum. |
| `--localMode` | `local_mode` | Enables local mode when the binary is built with the `local-mode` feature. |

`InstallArgs::to_params()` copies the parsed values into `InstallConfigParams`. The conversion is feature-aware: `local_mode` preserves the command-line value when the `local-mode` feature is enabled and is forced to `false` otherwise. This keeps the argument shape stable while preventing a non-enabled build from activating local mode.

```mermaid
flowchart TD
    Args["InstallArgs parsed by clap"] --> Convert["InstallArgs::to_params()"]
    Convert --> Params["InstallConfigParams"]
    Params --> InstallFlow["Installation configuration flow"]
    Args --> AuthFlow["Authentication command flow"]
```

## Dispatch Flow

Every invocation follows the same top-level sequence, including hidden service-manager invocations.

```mermaid
sequenceDiagram
    participant Process as "Process"
    participant Cli as "Cli Entrypoint"
    participant Parser as "Clap parser"
    participant Runtime as "Tokio runtime"
    participant Command as "Selected command module"

    Process->>Cli: Invoke run()
    Cli->>Cli: Configure console
    Cli->>Parser: Parse arguments
    Parser-->>Cli: Cli with optional command
    Cli->>Runtime: Create runtime
    Runtime-->>Cli: Runtime handle
    Cli->>Command: Dispatch command and arguments
    Command-->>Cli: Complete command workflow
    Cli-->>Process: Return top-level result
```

## Command-Specific Behavior

### Install and Auth

`install` and `auth` both accept `InstallArgs`. The entrypoint does not perform validation or registration directly; it passes the command arguments and runtime to the respective modules. The install path is intended to create or configure the client service. The auth path supports the second step after a parameterless installation.

### Doctor

`doctor` receives the shared Tokio runtime. The health-check module can use the CLI-level helper behavior defined in the same source file: pending remediations are detected, automatic healing is run through the runtime, and each result is printed as either fixed or failed. The currently represented remediation label is WebView2 Runtime installation.

The helper flow is:

```mermaid
flowchart TD
    Results["Health-check results"] --> Pending["Find pending remediations"]
    Pending -->|"None"| Return["Return without healing"]
    Pending -->|"One or more"| Notice["Print automatic-fix notice"]
    Notice --> Heal["Run healing through Tokio runtime"]
    Heal --> Print["Print fixed or failed outcome"]
```

### Uninstall

`uninstall` receives the runtime and delegates service removal to the uninstall command module. The entrypoint does not remove files or services itself.

### Run as Service

`run-as-service` bypasses the runtime and calls `agent::run_as_service()` directly. This reflects its role as a service-manager entry rather than an asynchronous command wrapper.

### Check Permissions

`check-permissions` also bypasses the runtime and calls `permissions::run()` directly. It is hidden because it is an internal or diagnostic operation.

### Restart Service

`restart-service` is hidden and has the explicit constant name `RESTART_SERVICE_SUBCOMMAND`. It receives the runtime and delegates to `restart::run`. The command exists for detached service restart workflows, including applying feature-flag changes.

### Legacy Mode

When no subcommand is present, the entrypoint invokes `agent::run_legacy(&rt)`. This compatibility branch allows an existing invocation style to continue operating without an explicit command.

## Logging and Remediation Helpers

The source also defines internal support functions used by command flows in the same compilation unit.

### Logging Initialization

- `init_logging()` initializes the normal logging stack.
- `init_file_logging()` initializes file-only logging.
- Both functions print a failure message to standard error and terminate the process with exit code `1` when initialization fails.

These helpers use the crate logging module and pass no explicit configuration values, allowing the logging subsystem to resolve its defaults.

### Automatic Healing

`heal_if_needed()` checks whether any health-check result has a pending remediation. When none exists, it returns immediately. When remediation is pending, it:

1. Prints a notice that automatic fixes are being attempted.
2. Blocks on the asynchronous healing operation using the supplied Tokio runtime.
3. Sends the resulting `HealResult` values to `print_heal_outcomes()`.

`print_heal_outcomes()` maps the remediation type to a human-readable label. A successful `HealOutcome::Healed` is printed with a positive marker, while `HealOutcome::Failed` includes the error text.

## Dependencies and Boundaries

```mermaid
flowchart TD
    Entry["Cli Entrypoint"] --> Clap["clap Parser"]
    Entry --> Tokio["Tokio Runtime"]
    Entry --> Platform["Platform console configuration"]
    Entry --> InstallModule["Install module"]
    Entry --> AuthModule["Auth module"]
    Entry --> HealthModule["Health-check module"]
    Entry --> AgentModule["Agent module"]
    Entry --> PermissionModule["Permissions module"]
    Entry --> RestartModule["Restart module"]
    Entry --> UninstallModule["Uninstall module"]
    HealthModule --> Doctor["Doctor checks and healing"]
    InstallModule --> Config["Installation configuration"]
    AgentModule --> Service["Client service lifecycle"]
```

The direct dependencies visible in the source are:

- `clap` for parser, argument, and subcommand declarations.
- `tokio` for the runtime used by asynchronous command workflows.
- `anyhow` for the public `Result` return type.
- The client crate's platform, logging, doctor, installation-configuration, and model modules.
- The command modules declared at the top of `cli.rs`: `agent`, `auth`, `healthcheck`, `install`, `permissions`, `restart`, and `uninstall`.

## Error and Exit Behavior

There are three distinct failure stages:

1. **Argument parsing:** `clap` handles malformed command lines and parser-generated help or version output.
2. **Runtime creation:** `Runtime::new()` can fail, and that error is returned from `run()`.
3. **Command execution:** The selected command owns its detailed operational behavior. The entrypoint does not add a second error translation layer around the dispatch statement.

Logging initialization failures are handled separately by the internal logging helpers, which write to standard error and call `process::exit(1)`.

## Operational Considerations

- Use `install` for initial service installation and `auth` when a parameterless installation must be associated with a tenant.
- Treat hidden commands as implementation-facing interfaces. Service managers and client workflows may depend on their exact names.
- Preserve the `restart-service` spelling when changing restart integrations; it is centralized in `RESTART_SERVICE_SUBCOMMAND`.
- Keep `InstallArgs::to_params()` aligned with `InstallConfigParams` when adding setup options.
- Respect the `local-mode` feature gate. A command-line field alone must not enable local mode in builds that do not compile that feature.
- Preserve the no-subcommand legacy path unless all existing launchers have been migrated.
- Avoid moving asynchronous work into the parser or argument-conversion layer. Runtime ownership and command delegation are deliberate boundaries.

## Source Reference

The authoritative implementation is in OpenFrame OSS Library at [`clients/openframe-client/src/cli.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/cli.rs). This repository consumes that client library through its `openframe_agent_lib` dependency.
