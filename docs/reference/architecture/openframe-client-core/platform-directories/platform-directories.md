# Platform Directories

The Platform Directories module provides the OpenFrame client with one cross-platform abstraction for filesystem locations, directory lifecycle, permissions, and tool artifacts. It is implemented in the OpenFrame OSS Library and runs as part of the repository's OpenFrame client artifact. The module hides operating-system differences across Windows, macOS, and Linux so higher-level client services can resolve stable locations for logs, application data, secured state, updates, and tool executables.

Source implementation: [OpenFrame OSS Library `directories.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/directories.rs).

## Purpose And Scope

Platform Directories centralizes filesystem policy for the client:

- Resolves system and user-specific directories.
- Creates required directories and parent paths.
- Applies platform-specific and module-specific permissions.
- Validates existence, permissions, ownership, and write access.
- Separates production directories from development-mode directories.
- Resolves tool folders, agent executables, and downloaded assets.
- Detects macOS application bundles and removes them during cleanup.
- Checks whether a tool artifact is present, including GUI application directories.
- Provides update staging paths that account for Windows script-blocking and antivirus constraints.

The module does not perform tool installation, service registration, or update orchestration itself. Those operations use its path and health-check APIs to decide where files belong and whether the client can safely access them.

## Architectural Position

The module belongs to the Rust client platform layer. The client core constructs a `DirectoryManager`, then passes it to services that manage registration, logging, tool assets, updates, diagnostics, and uninstall operations.

```mermaid
flowchart TD
    ClientCore["OpenFrame Client Core"] --> DirectoryManager["DirectoryManager"]
    DirectoryManager --> PathResolution["Platform Path Resolution"]
    DirectoryManager --> Lifecycle["Directory Creation And Health Checks"]
    DirectoryManager --> Permissions["Permission And Ownership Policy"]
    DirectoryManager --> ToolPaths["Tool And Asset Paths"]
    DirectoryManager --> BundleHandling["macOS Bundle Handling"]
    PathResolution --> Filesystem["Operating System Filesystem"]
    Lifecycle --> Filesystem
    Permissions --> Filesystem
    ToolPaths --> Filesystem
    BundleHandling --> Filesystem
```

The module consumes the platform permissions abstraction from the same client platform layer. It also uses the Rust `directories` crate for user-directory discovery and Tokio filesystem APIs for asynchronous artifact and bundle operations.

## Core Components

### `DirectoryManager`

`DirectoryManager` is the primary stateful abstraction. It stores four path values:

- `logs_dir`: the system or configured directory for client logs.
- `app_support_dir`: the root for OpenFrame application data and tool folders.
- `secured_dir`: the directory intended for administrator- or root-controlled data.
- `user_logs_dir`: an optional per-user log directory.

The default constructor, `new`, uses platform defaults. `with_custom_dirs` supports explicit paths, which is useful for tests, packaging, and controlled deployments. `with_user_logs_dir` keeps system paths for application data and secured state while adding a user-specific log path. `for_development` redirects all managed paths to the user log location to avoid requiring elevated permissions during local development.

The type implements `Default` by delegating to `new`.

### Standalone Directory Resolution Functions

The module exposes functions for resolving commonly used locations:

- `get_app_support_directory` returns the system application-data root.
- `get_logs_directory` returns the log root and honors the `OPENFRAME_LOG_DIR` environment override.
- `get_chat_logs_directory` resolves the per-user logs for the OpenFrame chat application.
- `get_secured_directory` returns the protected application-data location.
- `get_install_directory` returns the Windows installation root.
- `get_update_staging_directory` returns the update staging location.

The implementation uses compile-time operating-system branches, so only the relevant platform path logic is compiled for a target.

### Directory Lifecycle Operations

The lifecycle API consists of three complementary operations:

- `ensure_directories` creates required paths and applies permissions.
- `validate_permissions` confirms that paths exist, have expected Unix modes where applicable, and are writable.
- `fix_permissions` reapplies platform and module permission policy to existing paths.
- `perform_health_check` runs creation followed by validation.

Creation is recursive. Parent directories are created before the target directory, and a temporary `.write_test` file is used to verify actual write access. The temporary file is removed after the check.

Failures are represented by `DirectoryError`, including creation failures, permission denial, validation failures, permission-fix failures, and missing home-directory information. Permission-layer errors are converted into directory-layer errors so callers do not need to understand platform permission internals.

## Platform Path Policy

The following table describes the default paths encoded by the module. Paths can be overridden in selected cases through constructors or environment configuration.

| Purpose | Windows | macOS | Linux |
|---|---|---|---|
| Application support | `ProgramData/OpenFrame` or `C:\\ProgramData/OpenFrame` fallback | `/Library/Application Support/OpenFrame` | `/var/lib/openframe` |
| System logs | Application support plus `logs` | `/Library/Logs/OpenFrame` | `/var/log/openframe` |
| Secured data | Application support plus `secured` | `/Library/Application Support/OpenFrame/secured` | `/var/lib/openframe/secured` |
| Install root | `ProgramFiles/OpenFrame` or `C:\\Program Files/OpenFrame` fallback | Not defined by this function | Not defined by this function |
| Update staging | Install root plus `update` | System temporary directory | System temporary directory |
| User OpenFrame logs | Local application data plus `OpenFrame/Logs` | `~/Library/Logs/OpenFrame` | `~/.local/share/openframe/logs` |
| OpenFrame chat logs | `%LOCALAPPDATA%/com.openframe.chat/logs` equivalent | `~/Library/Logs/com.openframe.chat` | `~/.local/share/com.openframe.chat/logs` |

When `OPENFRAME_LOG_DIR` is set, `get_logs_directory` uses its value. The function attempts to create the directory if it does not exist, reports creation errors to standard error, and still returns the configured path.

```mermaid
flowchart LR
    Request["Resolve Directory"] --> Override{{"Log Override Set?"}}
    Override -->|"Yes"| Custom["OPENFRAME_LOG_DIR"]
    Override -->|"No"| Platform{{"Operating System"}}
    Platform -->|"Windows"| WindowsPath["ProgramData/OpenFrame/logs"]
    Platform -->|"macOS"| MacPath["/Library/Logs/OpenFrame"]
    Platform -->|"Linux"| LinuxPath["/var/log/openframe"]
    Custom --> Result["Return Path"]
    WindowsPath --> Result
    MacPath --> Result
    LinuxPath --> Result
```

## Permission Model

### Standard Directories

Logs and application-support directories use the shared `Permissions::directory()` policy and then undergo a writeability check. Platform-specific setup is applied when a directory is created or repaired:

- Windows relies on inherited operating-system permissions.
- macOS attempts recursive `root:admin` ownership and mode `755`.
- Linux applies mode `755` and attempts recursive `root:root` ownership.

The implementation deliberately treats ownership command failures differently from filesystem mode failures. On Unix, mode-setting errors are returned, while `chown` command status is not used as the sole failure condition. The subsequent validation step determines whether the resulting directory is acceptable.

### Secured Directory

The secured directory receives stricter handling outside development mode:

- Linux uses mode `700` and attempts `root:root` ownership.
- macOS validates root ownership and intentionally does not enforce the same mode check because user processes may need to read files.
- Windows trusts the administrator-created directory and the native permission model.

In development mode, the secured directory uses regular directory permissions and only needs to be writable by the current process. This allows local development without requiring root or administrator privileges.

```mermaid
flowchart TD
    Ensure["Ensure Secured Directory"] --> Development{{"Development Mode?"}}
    Development -->|"Yes"| Regular["Apply Regular Directory Permissions"]
    Development -->|"No"| Production["Apply Secured Permissions"]
    Production --> OperatingSystem{{"Operating System"}}
    OperatingSystem -->|"Linux"| LinuxSecure["Mode 700, Attempt root:root"]
    OperatingSystem -->|"macOS"| MacSecure["Root-Owned Directory Policy"]
    OperatingSystem -->|"Windows"| WindowsSecure["Administrator-Created Native Permissions"]
    Regular --> WriteCheck["Verify Write Access"]
    LinuxSecure --> Validate["Validate Ownership And Mode"]
    MacSecure --> Validate
    WindowsSecure --> Validate
    WriteCheck --> Complete["Directory Ready"]
    Validate --> Complete
```

## Health Check And Recovery Flow

`perform_health_check` is the preferred readiness operation. It first ensures all configured directories exist, then validates their permissions and write access. `fix_permissions` is available when paths exist but have drifted from policy; it does not create missing directories.

```mermaid
sequenceDiagram
    participant Service as Client Service
    participant Manager as DirectoryManager
    participant FS as Filesystem
    Service->>Manager: perform_health_check()
    Manager->>FS: Create missing directories
    Manager->>FS: Apply platform permissions
    Manager->>FS: Apply secured-directory policy
    Manager->>FS: Create and remove write-test file
    Manager->>FS: Validate existence, mode, ownership, and access
    alt Validation succeeds
        Manager-->>Service: Ok
    else Validation fails
        Manager-->>Service: DirectoryError
        Service->>Manager: fix_permissions()
        Manager->>FS: Reapply directory policies
    end
```

## Tool And Asset Path Resolution

Tool-related paths are rooted below the application-support directory and keyed by `tool_agent_id`:

- `get_tool_folder` returns the tool-specific directory.
- `get_agent_path` returns the default agent executable path.
- `get_tool_executable_path` returns an explicitly supplied executable when it is absolute, resolves relative paths below the tool folder, or falls back to the default agent filename.
- `get_asset_path` resolves an asset below the tool folder and appends `.exe` on Windows when the asset is marked executable and does not already have that extension.
- `tool_artifact_present` asynchronously checks that a regular artifact is a non-empty file. For GUI applications, a directory is also accepted.

The default agent filename is `agent.exe` on Windows and `agent` on other supported platforms. Absolute executable paths are preserved, which allows callers to use externally managed installations without relocating them into application support.

```mermaid
flowchart TD
    ToolRequest["Tool Path Request"] --> Kind{{"Requested Path Type"}}
    Kind -->|"Default Agent"| Agent["tool folder / agent or agent.exe"]
    Kind -->|"Executable Path"| Absolute{{"Absolute Path?"}}
    Absolute -->|"Yes"| Preserve["Use Supplied Path"]
    Absolute -->|"No"| JoinExecutable["tool folder / Supplied Path"]
    Kind -->|"Asset"| Executable{{"Executable Asset?"}}
    Executable -->|"Yes"| AddExtension["Add .exe On Windows If Needed"]
    Executable -->|"No"| KeepName["Keep Asset Filename"]
    AddExtension --> JoinAsset["tool folder / Asset"]
    KeepName --> JoinAsset
```

## macOS Application Bundles

`find_app_bundle_path` walks the ancestors of an executable path and returns the first ancestor whose extension is `.app`. This supports paths such as an application binary below `Contents/MacOS`. `is_app_bundle_path` provides a lightweight string check for whether a path contains `.app/`.

The asynchronous `remove_app_bundle` and `remove_app_bundle_path` functions are compiled for macOS only. They are idempotent: if no bundle can be found or the bundle has already been removed, they log the condition and return successfully. When a bundle exists, they remove it recursively and attach path context to filesystem errors.

## Development And Production Modes

`for_development` configures the logs, application-support, secured, and user-log paths to the same user-owned directory. This avoids privileged filesystem operations and makes the client easier to run from a developer workstation.

Production constructors preserve the distinction between:

- System-owned logs and application data.
- Administrator- or root-controlled secured state.
- Optional user-facing logs.

The distinction is detected internally by comparing `logs_dir` with `user_logs_dir`. Callers should use the constructors rather than manually reproducing this detection logic.

## Integration With The Client

Platform Directories is a foundational utility for the larger OpenFrame client runtime. Its outputs are consumed conceptually by the following client areas represented in the module tree:

- Logging and log shipping use system or user log paths.
- Tool installation, tool execution, and tool updates use tool folders, executable paths, asset paths, and update staging.
- Client update and cleanup flows use installation and staging locations and may remove macOS bundles.
- Configuration and machine-information services persist data below application-support or secured locations.
- Doctor checks use directory health and permission validation when diagnosing installation problems.
- Uninstall and migration flows use bundle detection and filesystem cleanup paths.

These integrations are consumers of the directory policy; Platform Directories remains responsible for path construction and filesystem readiness rather than service-level orchestration.

## Operational Considerations

### Privileges

System paths on macOS and Linux generally require elevated privileges to create or repair. A failed health check should be interpreted as an installation or permissions problem, not merely as a missing directory. Development mode is intended for non-privileged local execution.

### Environment Overrides

Only the log root has an environment override in this module: `OPENFRAME_LOG_DIR`. Custom application-support and secured paths must be supplied through `DirectoryManager::with_custom_dirs` by the embedding code.

### Validation Behavior

Validation checks actual write access by creating a temporary file. This is stronger than checking only metadata or permission bits, but it creates a short-lived filesystem entry and therefore requires a writable, functioning filesystem.

### Update Staging

Windows stages updates below the installation root, while non-Windows platforms use the system temporary directory. This platform difference is intentional and accommodates the client update workflow's Windows script-reading and antivirus constraints.

## Error Handling And Diagnostics

The module reports failures through `DirectoryError` variants:

- `CreateFailed` identifies a path that could not be created.
- `PermissionDenied` identifies a path that cannot be written or does not satisfy access policy.
- `ValidationFailed` identifies missing paths, incorrect modes, or ownership problems.
- `FixFailed` identifies a failure while applying permissions.
- `HomeDirectoryNotFound` represents an inability to resolve a user home directory, although the user-directory helper also provides a temporary-directory fallback.

Logging records directory creation, permission application, health-check progress, and macOS bundle cleanup. Consumers should preserve the error context when surfacing installation or diagnostic failures.

## Summary

Platform Directories is the filesystem policy boundary for the OpenFrame client. It combines operating-system-specific path resolution with explicit lifecycle, permission, and artifact checks. By using `DirectoryManager` and its constructors, client services can share consistent locations while retaining safe production permissions and a practical development mode.
