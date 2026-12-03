# Platform Directories

The Platform Directories module provides the OpenFrame Client with a cross-platform filesystem layout and the safeguards needed to use it reliably. It resolves application support, logging, secured, update-staging, per-user, and tool-specific paths for Windows, macOS, and Linux. It also creates missing directories, applies platform-appropriate permissions, validates write access, repairs permissions, and handles macOS application bundles.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is used at runtime by the OpenFrame Client. The source for this module is [directories.rs in the OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/directories.rs).

## Responsibilities

Platform Directories has five primary responsibilities:

- Resolve system and user filesystem locations without exposing operating-system-specific details to callers.
- Maintain directories required for logs, application data, secured state, updates, and installed tool assets.
- Apply and validate permissions appropriate to ordinary and administrator-only data.
- Provide development and custom-directory modes that avoid requiring system-level access.
- Support platform-specific installation behavior, including executable naming and macOS `.app` bundle cleanup.

## Position in the Client Architecture

The module is a low-level platform service. Client services can ask for a logical location such as a tool folder or secured directory instead of assembling paths themselves. Directory creation and permission checks are centralized in `DirectoryManager`, while the surrounding client services remain responsible for the data written into those locations.

```mermaid
flowchart TD
    ClientServices["OpenFrame Client Services"] --> DirectoryManager["DirectoryManager"]
    DirectoryManager --> PathResolution["Platform Path Resolution"]
    DirectoryManager --> DirectoryLifecycle["Create, Validate, and Repair"]
    DirectoryManager --> ToolPaths["Tool and Asset Paths"]
    DirectoryManager --> BundleHandling["macOS App Bundle Handling"]
    PathResolution --> Filesystem["Operating System Filesystem"]
    DirectoryLifecycle --> Filesystem
    ToolPaths --> Filesystem
    BundleHandling --> Filesystem
```

## Runtime Model

`DirectoryManager` stores four pieces of state:

- `logs_dir`: the system or configured location for client logs.
- `app_support_dir`: the application data root, including per-tool folders.
- `secured_dir`: the location for administrator-controlled or sensitive data.
- `user_logs_dir`: an optional per-user log location.

The default constructor uses platform-specific system paths. `with_custom_dirs` allows callers such as tests or controlled deployments to provide all three primary paths. `with_user_logs_dir` keeps system application and secured paths but adds a user-specific logging location. `for_development` maps all primary paths to the user log location, which avoids privileged writes and treats the secured location as a regular development directory.

```mermaid
flowchart LR
    Constructor["DirectoryManager Constructor"] --> ModeDecision{{"Selected Mode?"}}
    ModeDecision -->|"Default"| SystemPaths["System Application, Log, and Secured Paths"]
    ModeDecision -->|"Custom"| CustomPaths["Caller-Provided Paths"]
    ModeDecision -->|"User Logs"| MixedPaths["System Paths Plus User Logs"]
    ModeDecision -->|"Development"| UserPaths["User Paths for All Categories"]
    SystemPaths --> ManagerState["DirectoryManager State"]
    CustomPaths --> ManagerState
    MixedPaths --> ManagerState
    UserPaths --> ManagerState
```

## Platform Path Layout

The following paths are compiled or selected according to the target operating system. Values that depend on the environment are resolved at runtime.

| Purpose | Windows | macOS | Linux |
| --- | --- | --- | --- |
| Application support | `ProgramData/OpenFrame` or the `ProgramData` override | `/Library/Application Support/OpenFrame` | `/var/lib/openframe` |
| System logs | Application support plus `logs` | `/Library/Logs/OpenFrame` | `/var/log/openframe` |
| Secured data | Application support plus `secured` | `/Library/Application Support/OpenFrame/secured` | `/var/lib/openframe/secured` |
| Install root | `ProgramFiles/OpenFrame` or `C:\\Program Files\\OpenFrame` | Not defined by this function | Not defined by this function |
| Update staging | Install root plus `update` | Process temporary directory | Process temporary directory |
| User logs | Local application data plus `OpenFrame/Logs` | Home plus `Library/Logs/OpenFrame` | Home plus `.local/share/openframe/logs` |
| Chat logs | Home plus `AppData/Local/com.openframe.chat/logs` | Home plus `Library/Logs/com.openframe.chat` | Home plus `.local/share/com.openframe.chat/logs` |

### Log Directory Override

`get_logs_directory` checks `OPENFRAME_LOG_DIR` before applying operating-system defaults. If the override does not exist, the function attempts to create it. Creation failures are reported to standard error, but the configured path is still returned so the caller can decide how to handle the later health check.

### Fallback User Location

The user-log resolver uses `directories::BaseDirs`. If a home or local-data directory cannot be determined, it falls back to a temporary directory containing `OpenFrame/Logs`. This keeps development and user-scoped logging available even when the operating system does not expose the expected user directories.

## Directory Lifecycle

`perform_health_check` is the main lifecycle operation. It first calls `ensure_directories`, then calls `validate_permissions`. This ordering makes the operation suitable for startup or installation checks: missing directories are created before their state is evaluated.

```mermaid
sequenceDiagram
    participant Caller
    participant Manager as DirectoryManager
    participant FS as Filesystem
    participant Perm as Permission Layer
    Caller->>Manager: perform_health_check()
    Manager->>Manager: ensure_directories()
    Manager->>FS: Create logs and application directories
    Manager->>Perm: Apply ordinary directory permissions
    Manager->>FS: Create secured directory
    Manager->>Perm: Apply secured permissions
    Manager->>Manager: validate_permissions()
    Manager->>FS: Check metadata and temporary write access
    Manager-->>Caller: Success or DirectoryError
```

### Creating Ordinary Directories

`ensure_directories` creates the logs directory, application support directory, and optional user logs directory with `create_directory_with_permissions`. That helper:

1. Creates missing parent directories.
2. Creates the requested directory.
3. Applies platform-specific ownership and mode settings when the directory is newly created.
4. Applies the shared `Permissions::directory()` policy.
5. Creates and removes a temporary `.write_test` file to verify write access.

Existing directories are not recreated, but their shared permission policy is reapplied and their write access is checked.

### Creating Secured Directories

The secured directory follows a separate path because its access policy is stricter. In production mode, new and existing secured directories receive administrator-only handling. In development mode, the module deliberately uses ordinary directory permissions so local development does not require elevated privileges.

### Validation and Repair

`validate_permissions` verifies that managed directories exist, have the expected Unix mode where applicable, and are writable. The secured validation additionally checks administrator-only properties:

- Windows relies on the system permissions inherited from an administrator-created directory.
- macOS checks that the directory is owned by root and intentionally does not require the Linux mode check.
- Linux and other Unix targets expect mode `700` and root ownership.

`fix_permissions` reapplies ordinary permissions and secured-directory permissions without creating missing directories. A missing path therefore remains a validation failure rather than being silently created by a repair operation.

## Permission Strategy

The module separates portable policy from operating-system implementation:

- Windows relies on the system security model and permissions inherited from administrator-created directories.
- macOS uses `root:admin` ownership and mode `755` for ordinary system directories when setting permissions. Secured directories are checked for root ownership, while user processes can still read files according to the platform's intended behavior.
- Linux applies mode `755` to ordinary directories and attempts to set `root:root` ownership. Secured directories use mode `700` and root ownership.
- The shared `Permissions` type, imported from the client permissions subsystem, applies the common directory policy and provides metadata-based permission inspection on Unix systems.

The implementation treats failed ownership commands differently from failed filesystem operations: ownership commands are attempted, while the explicit mode operation and shared permission application return errors when they cannot be completed. Final validation and the write probe provide a second line of defense.

## Tool and Asset Paths

Tool assets are rooted below the application support directory. The path helpers provide consistent handling for installed tool agents:

| Function | Result |
| --- | --- |
| `get_tool_folder(tool_agent_id)` | The tool's application-support subdirectory. |
| `get_agent_path(tool_agent_id)` | The default agent executable inside that tool folder. |
| `get_tool_executable_path(tool_agent_id, executable_path)` | An absolute caller-provided path, a tool-relative path, or the default agent path. |
| `get_asset_path(tool_agent_id, asset_filename, is_executable)` | A tool-relative asset path, adding `.exe` on Windows for executable assets when needed. |
| `tool_artifact_present(path, is_gui_app)` | An asynchronous existence and usability check for a non-empty file or, for GUI tools, a directory artifact. |

The default agent filename is `agent.exe` on Windows and `agent` on other platforms. A caller-provided absolute executable path is returned unchanged; relative paths are placed under the selected tool's folder.

```mermaid
flowchart TD
    ToolId["Tool Agent ID"] --> ToolFolder["Application Support / Tool Folder"]
    ToolFolder --> AgentPath["Default Agent Executable"]
    ToolFolder --> AssetPath["Named Asset"]
    AssetPath --> WindowsRule{{"Windows Executable?"}}
    WindowsRule -->|"Yes and no .exe"| AddExtension["Append .exe"]
    WindowsRule -->|"No"| KeepName["Keep Asset Name"]
    AddExtension --> ArtifactCheck["Asynchronous Artifact Check"]
    KeepName --> ArtifactCheck
    AgentPath --> ArtifactCheck
```

## macOS Application Bundle Support

The module recognizes an executable embedded in a macOS application bundle by walking its ancestors and finding the first path whose extension is `app`. `find_app_bundle_path` converts a path such as an executable below `Contents/MacOS` into the bundle root. `is_app_bundle_path` provides a lightweight string check for paths containing `.app/`.

The asynchronous `remove_app_bundle` and `remove_app_bundle_path` functions are compiled only for macOS. They are idempotent: if no bundle can be found, or the bundle has already been removed, they log the condition and return success. When a bundle exists, they remove it recursively and add contextual error information if removal fails.

## Error Handling

`DirectoryError` gives callers structured failure categories:

- `CreateFailed`: a directory or parent could not be created.
- `PermissionDenied`: the path exists but the write probe or administrator-only check failed.
- `ValidationFailed`: the path is missing or its metadata does not meet the expected policy.
- `FixFailed`: applying platform or shared permissions failed.
- `HomeDirectoryNotFound`: reserved for failures to determine a user home directory.

The error carries the relevant path where available and implements `Display` and `Error`, allowing it to be logged or propagated through higher-level client services. Permission-layer errors are converted into directory errors so callers do not need to understand the lower-level permission subsystem.

## Operational Guidance

### Production Startup

Use `DirectoryManager::new()` followed by `perform_health_check()` during service startup or installation. A successful result means the managed directories exist, the shared directory policy was applied, the secured path passed its platform-specific checks, and the current process can write to the required locations.

### Development and Testing

Use `DirectoryManager::for_development()` when running without administrator privileges. For isolated tests, use `with_custom_dirs` with temporary directories. Custom paths should still be passed through `perform_health_check` so directory creation, permission application, and write probing are exercised consistently.

### Troubleshooting

1. Check whether `OPENFRAME_LOG_DIR` redirects logs to an unexpected location.
2. Confirm that the process has permission to create the platform-specific application support path.
3. Inspect the secured directory separately because it uses a stricter policy than ordinary directories.
4. Call `fix_permissions` only after confirming that the directories exist and the process has sufficient authority.
5. On macOS, verify that an executable path actually contains an `.app` ancestor before expecting bundle removal.

## API Surface Summary

### Path Resolution Functions

`get_app_support_directory`, `get_logs_directory`, `get_chat_logs_directory`, `get_secured_directory`, `get_install_directory`, and `get_update_staging_directory` expose operating-system-aware locations. The install-directory function is Windows-only; the other functions provide target-specific implementations as compiled by the client.

### Permission Functions

`set_directory_permissions` and `set_secured_directory_permissions` implement the platform-specific portions of permission handling. `DirectoryManager::validate_permissions` checks state, while `DirectoryManager::fix_permissions` attempts to restore it.

### Directory Manager Functions

`new`, `with_custom_dirs`, and `with_user_logs_dir` construct managers for different runtime contexts. `for_development` creates the non-privileged configuration. `perform_health_check` is the combined create-and-validate operation; `ensure_directories`, `validate_permissions`, and `fix_permissions` expose its individual lifecycle stages. Accessors return the configured logs, application support, secured, and effective user-log paths.

### Tool and Bundle Functions

`get_tool_folder`, `get_agent_path`, `get_tool_executable_path`, `get_asset_path`, and `tool_artifact_present` support tool installation and execution. `find_app_bundle_path`, `is_app_bundle_path`, `remove_app_bundle`, and `remove_app_bundle_path` support macOS GUI application lifecycle operations.

## Design Constraints

- Paths are resolved locally and are not portable across operating systems; callers should use the helpers rather than persist assumptions about absolute locations.
- Permission semantics differ between Windows, macOS, and Linux, so a successful operation on one platform does not imply identical metadata on another.
- Health checks require write access, not merely path existence.
- Development mode intentionally relaxes secured-directory handling and must not be treated as a production security configuration.
- Update staging defaults to the system temporary directory on non-Windows platforms, while Windows uses the installation tree to accommodate published antivirus exclusions.
- Tool artifact checks treat non-empty files as valid and allow directories only when the tool is explicitly a GUI application.

## Summary

Platform Directories is the filesystem boundary for the OpenFrame Client. It centralizes path resolution, directory lifecycle management, permission enforcement, tool asset layout, and macOS bundle handling. Its principal abstraction, `DirectoryManager`, gives higher-level client components a consistent API while preserving the security and installation conventions required by each supported operating system.
