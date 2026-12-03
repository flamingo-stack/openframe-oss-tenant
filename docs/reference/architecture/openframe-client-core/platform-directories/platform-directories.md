# Platform Directories

## Overview

The Platform Directories module provides the OpenFrame client with a cross-platform filesystem boundary for application data, logs, secured state, tool assets, update staging, and macOS application bundles. It is implemented by the `DirectoryManager` and related path and permission functions in the `openframe_agent_lib` artifact from the OpenFrame OSS Library.

The module hides operating-system differences between Windows, macOS, and Linux while preserving the security distinctions between ordinary client data and administrator-only data. It is used by client installation, tool management, logging, update, health-check, and uninstall workflows.

The implementation source is [`directories.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/directories.rs).

## Responsibilities

Platform Directories has five main responsibilities:

- Resolve platform-specific application support, log, secured, user-log, installation, and update paths.
- Create required directories and their parent directories when they do not exist.
- Apply and validate platform-appropriate permissions and ownership.
- Derive executable, asset, tool, and macOS application-bundle paths.
- Provide health checks and cleanup-oriented helpers for tool artifacts and application bundles.

It is a filesystem and policy module, not a storage abstraction. It does not serialize application state, upload logs, or install services; those workflows call it to obtain safe and predictable paths.

## Architectural Context

The module runs inside the Rust OpenFrame client supplied by `openframe_agent_lib`. The consuming client uses it as a shared platform service for several higher-level concerns:

- Client configuration and logging use the resolved application and log directories.
- Tool installation and tool updates use tool folders, executable paths, asset paths, and update staging.
- Startup and diagnostics use directory creation, permission validation, and health checks.
- macOS-specific installation and uninstall flows use application-bundle discovery and removal.
- Development builds can use user-owned directories instead of privileged system locations.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Directories["Platform Directories"]
    Directories --> Paths["Path Resolution"]
    Directories --> Lifecycle["Directory Lifecycle"]
    Directories --> Security["Permissions And Ownership"]
    Directories --> Artifacts["Tool And Bundle Artifacts"]
    Paths --> Filesystem["Operating-System Filesystem"]
    Lifecycle --> Filesystem
    Security --> Filesystem
    Artifacts --> Filesystem
```

## Platform Path Model

### Application Support

`get_app_support_directory` returns the system-level root for OpenFrame application data:

| Platform | Default path | Purpose |
| --- | --- | --- |
| Windows | `%ProgramData%\\OpenFrame`, falling back to `C:\\ProgramData\\OpenFrame` | Shared application support data |
| macOS | `/Library/Application Support/OpenFrame` | Shared application support data |
| Linux | `/var/lib/openframe` | Service and application state |

### Logs

`get_logs_directory` first checks `OPENFRAME_LOG_DIR`. When the variable is set, its value becomes the log directory and the implementation attempts to create it. Creation failures are reported to standard error, but the configured path is still returned.

Without an override, the defaults are:

| Platform | Default path |
| --- | --- |
| Windows | The application support directory followed by `logs` |
| macOS | `/Library/Logs/OpenFrame` |
| Linux | `/var/log/openframe` |

The separate `get_chat_logs_directory` function resolves logs for the OpenFrame chat application from a supplied home directory:

| Platform | Chat log path |
| --- | --- |
| Windows | `AppData/Local/com.openframe.chat/logs` |
| macOS | `Library/Logs/com.openframe.chat` |
| Linux | `.local/share/com.openframe.chat/logs` |

### Secured Data

`get_secured_directory` returns a protected child of the application support root on Windows and platform-specific system paths on macOS and Linux:

- Windows: application support followed by `secured`.
- macOS: `/Library/Application Support/OpenFrame/secured`.
- Linux: `/var/lib/openframe/secured`.

In production mode, the secured directory receives stronger checks than ordinary directories. On Linux and other Unix targets, the expected mode is `700` and ownership must be root-owned. On macOS, ownership by root is checked. Windows relies on system permissions inherited when the directory is created by an administrator.

### User And Development Logs

`DirectoryManager::with_user_logs_dir` retains the normal system directories while also configuring a per-user log directory. The user directory is derived through `directories::BaseDirs`:

- Windows: the local data directory followed by `OpenFrame/Logs`.
- macOS: the home directory followed by `Library/Logs/OpenFrame`.
- Linux: the home directory followed by `.local/share/openframe/logs`.
- Fallback: the system temporary directory followed by `OpenFrame/Logs`.

`DirectoryManager::for_development` uses that user directory for logs, application support, and secured data. This avoids requiring administrator or root privileges during local development. The mode is inferred when the configured logs directory equals the configured user logs directory.

### Installation And Update Staging

`get_install_directory` is available on Windows and resolves `%ProgramFiles%\\OpenFrame`, falling back to `C:\\Program Files\\OpenFrame`. `get_update_staging_directory` uses the Windows installation directory followed by `update` on Windows. On non-Windows systems it uses the process temporary directory.

The Windows update location is intentionally under the installation root because script-blocking security tools may prevent PowerShell from reading updater scripts from a system temporary directory.

## Directory Manager

`DirectoryManager` stores four path values:

- `logs_dir`: system or custom logs.
- `app_support_dir`: application data and tool assets.
- `secured_dir`: protected state.
- `user_logs_dir`: optional per-user logs.

The constructors define the intended operating mode:

| Constructor | Behavior |
| --- | --- |
| `new` | Uses all platform defaults and no per-user log directory. |
| `with_custom_dirs` | Uses explicitly supplied log, application support, and secured paths. |
| `with_user_logs_dir` | Uses platform defaults and additionally creates a user-log path. |
| `for_development` | Uses the user-log path for all managed directories. |

The accessor methods `logs_dir`, `app_support_dir`, `secured_dir`, and `user_logs_dir` expose the selected paths without transferring ownership. When no user-log path is configured, `user_logs_dir` falls back to the system log path.

## Directory Lifecycle

`perform_health_check` is the normal aggregate operation. It first calls `ensure_directories`, then `validate_permissions`. The two-phase design ensures that missing directories are created before their permissions and writability are checked.

```mermaid
flowchart TD
    Start["Health Check Requested"] --> Ensure["Ensure Required Directories"]
    Ensure --> Ordinary["Create Logs And Application Support"]
    Ordinary --> Secured["Create Or Update Secured Directory"]
    Secured --> UserLogs{{"User Logs Configured?"}}
    UserLogs -->|"Yes"| CreateUser["Create And Check User Logs"]
    UserLogs -->|"No"| Validate["Validate Permissions"]
    CreateUser --> Validate
    Validate --> OrdinaryValidation["Validate Ordinary Directory Modes And Writability"]
    OrdinaryValidation --> SecuredValidation["Validate Secured Ownership And Access"]
    SecuredValidation --> Result{{"Checks Pass?"}}
    Result -->|"Yes"| Success["Health Check Succeeds"]
    Result -->|"No"| Failure["Return Directory Error"]
```

### Ensuring Ordinary Directories

For each ordinary directory, the private creation path:

1. Creates missing parents with `create_dir_all`.
2. Creates the target directory.
3. Applies platform-specific ownership and mode behavior through `set_directory_permissions`.
4. Applies the shared `Permissions::directory()` policy.
5. Attempts to create and remove a temporary `.write_test` file.

Existing directories are not recreated, but their shared permissions are reapplied and their writability is checked.

### Ensuring the Secured Directory

The secured-directory path differs by mode:

- Production mode applies `set_secured_directory_permissions` when creating or refreshing the directory.
- Development mode uses ordinary directory permissions to avoid privileged access requirements.
- Existing production directories are re-secured during directory creation checks.

### Repairing Permissions

`fix_permissions` repairs ordinary directories and the secured directory without recreating them. Missing paths produce a validation error. Ordinary paths receive platform-specific permissions followed by the shared directory policy. The secured path receives development or production treatment according to the manager configuration.

## Permission And Ownership Policy

The module delegates shared permission policy to `Permissions` from the client platform permissions layer and adds operating-system-specific behavior locally.

| Area | Windows | macOS | Linux and other Unix targets |
| --- | --- | --- | --- |
| Ordinary directory | Relies on inherited system permissions | Attempts `root:admin` ownership and mode `755` | Applies mode `755` and attempts `root:root` ownership |
| Secured directory | Relies on administrator-created system permissions | Requires root ownership; default permissions otherwise remain in use | Applies mode `700` and attempts `root:root` ownership |
| Permission validation | Checks existence and writability | Checks ordinary policy and root ownership for secured data | Checks mode, ownership, and writability |

Ownership commands are attempted on Unix platforms but their exit statuses are not independently converted into errors. Filesystem permission-setting failures are returned as `DirectoryError::FixFailed`.

The writeability probe is deliberately cross-platform: it creates `.write_test` with truncation enabled and removes it afterward. A failed probe becomes `DirectoryError::PermissionDenied`.

## Tool And Asset Paths

Tool-related paths are always rooted in `app_support_dir` unless the caller supplies an absolute executable path.

```mermaid
flowchart TD
    ToolId["Tool Agent ID"] --> ToolFolder["Application Support / Tool ID"]
    ToolFolder --> DefaultAgent["Default Agent Executable"]
    ToolFolder --> Asset["Named Asset"]
    ExecutableInput{{"Executable Path Absolute?"}} -->|"Yes"| Absolute["Use Supplied Absolute Path"]
    ExecutableInput -->|"No"| ToolFolder
```

The relevant operations are:

- `get_tool_folder` returns the tool-specific directory.
- `get_agent_path` returns the default agent executable in that directory.
- `get_tool_executable_path` honors an absolute caller-provided path, otherwise resolves a relative path within the tool directory, or uses the default agent name.
- `get_asset_path` resolves an asset within the tool directory and adds `.exe` on Windows when the asset is executable and lacks the extension.
- `tool_artifact_present` asynchronously checks metadata. A regular file must be non-empty; a GUI application may instead be represented by a directory.

The default agent filename is `agent.exe` on Windows and `agent` elsewhere.

## macOS Application Bundles

The module recognizes macOS application bundles by walking executable-path ancestors and finding a path whose extension is `app`:

- `find_app_bundle_path` returns the enclosing bundle path when one exists.
- `is_app_bundle_path` performs a lightweight string check for `.app/`.
- `remove_app_bundle` and `remove_app_bundle_path`, compiled only for macOS, remove the discovered bundle asynchronously with `tokio::fs::remove_dir_all`.

Removal is idempotent for missing bundles. If no bundle can be found, the helper logs a warning and returns success rather than failing the uninstall flow.

```mermaid
sequenceDiagram
    participant Updater as Tool Or Update Workflow
    participant Dirs as Platform Directories
    participant FS as Filesystem
    Updater->>Dirs: Resolve executable or asset path
    Dirs->>FS: Read metadata or inspect ancestors
    FS-->>Dirs: Path metadata
    alt macOS application bundle found
        Dirs->>FS: Remove enclosing app bundle
        FS-->>Dirs: Removal result
    else ordinary executable
        Dirs-->>Updater: Return resolved path
    end
    Dirs-->>Updater: Return success or filesystem error
```

## Error Model

The module defines `DirectoryError` with path-aware variants:

- `CreateFailed`: a parent or target directory could not be created.
- `PermissionDenied`: the directory exists but cannot be written or does not meet access expectations.
- `ValidationFailed`: a required directory, mode, ownership, or configuration invariant is invalid.
- `FixFailed`: applying platform-specific or shared permissions failed.
- `HomeDirectoryNotFound`: the user's home directory could not be determined.

`PermissionError` from the platform permissions layer is converted into a `DirectoryError`, preserving the broad failure category while making it usable by directory lifecycle operations.

## Operational Flows

### Production Startup

A production client normally constructs `DirectoryManager::new`, runs `perform_health_check`, and then exposes paths to logging, configuration, tool, and update services. The health check may require elevated privileges when system directories do not exist or have incorrect ownership.

### Local Development

A developer can construct `DirectoryManager::for_development`. All managed directories then use a user-writable location, and secured-directory validation is relaxed to writability. This avoids changing system ownership or modes while preserving the same directory-manager API.

### Tool Installation And Update

Tool workflows resolve a tool folder and executable or asset path. Before installation or replacement, they can use `tool_artifact_present` and the directory lifecycle operations to verify that the destination exists and is writable. Update workflows use `get_update_staging_directory` for temporary replacement artifacts.

### Uninstall

Uninstall workflows can use the path accessors for ordinary cleanup and the macOS bundle helpers for GUI applications. Bundle removal treats an already-removed bundle as a successful outcome, supporting retry-safe cleanup.

## Integration Boundaries

Platform Directories is closely related to, but distinct from, the following client areas named in the module tree:

- The platform permissions layer supplies reusable permission capabilities and policies.
- Logging modules consume log-directory paths and may stream or ship files elsewhere.
- Tool updater and installation modules consume tool folders, executable paths, asset paths, and update staging paths.
- Service and uninstall modules coordinate process and service lifecycle but do not own the directory policy.
- Configuration and machine-information services persist data through their own serialization mechanisms while relying on platform paths.

These boundaries keep path policy centralized and prevent each service from implementing separate Windows, macOS, and Linux rules.

## Design Considerations

- **Compile-time platform selection:** `cfg` branches keep unsupported platform behavior out of each build and make defaults explicit.
- **Privilege separation:** ordinary data uses standard directory permissions, while secured data receives stronger ownership and mode checks.
- **Development safety:** development mode avoids privileged system paths without changing callers.
- **Idempotent setup:** creation and health-check methods can be called repeatedly; existing directories are repaired or validated.
- **Absolute-path preservation:** callers can provide an absolute executable path without it being rewritten under application support.
- **GUI artifact flexibility:** non-empty files and GUI application directories are both recognized as valid tool artifacts.
- **Best-effort ownership commands:** ownership changes are attempted where applicable, while direct permission-setting failures remain actionable errors.

## Source And Version Context

The implementation documented here is supplied by the OpenFrame OSS Library and consumed at runtime through the client artifact `openframe_agent_lib`. In this repository's dependency graph, the OpenFrame OSS Library dependency is pinned to version `7.0.11`; the provided source link identifies the exact implementation revision used for this documentation.
