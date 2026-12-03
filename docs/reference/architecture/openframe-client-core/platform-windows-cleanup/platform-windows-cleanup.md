# Platform Windows Cleanup

## Overview

The Platform Windows Cleanup module removes the OpenFrame client binary after the running process exits. It is implemented in the OpenFrame OSS Library and executed by this repository's OpenFrame client through the `openframe_agent_lib` artifact.

The module addresses the Windows file-locking constraint that prevents a process from deleting or replacing its own executable. It creates a temporary PowerShell script in the update-staging directory, starts that script as a detached background process, and returns control to the caller. The script waits for the client process to terminate before deleting the binary and empty installation directories.

Source implementation: [OpenFrame OSS Library `windows_cleanup.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_cleanup.rs).

## Responsibilities

The module has two responsibilities:

- `generate_binary_cleanup_script` builds the PowerShell cleanup program and embeds the target paths and current process ID.
- `execute_binary_cleanup_script` prepares the staging directory, writes the generated script, and launches it without a visible window or inherited standard streams.

The cleanup is deliberately asynchronous. The Rust process only manages script creation and startup. The PowerShell process owns the post-exit wait, deletion retries, permission fallback, self-removal, and directory cleanup.

## Architecture

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Cleanup["Platform Windows Cleanup"]
    Cleanup --> Directories["Update Staging Directory"]
    Cleanup --> Generator["Script Generator"]
    Generator --> Script["Temporary PowerShell Script"]
    Cleanup --> Launcher["Detached PowerShell Launcher"]
    Launcher --> Script
    Script --> Process["Current Client Process"]
    Script --> Binary["Installed Client Binary"]
    Script --> Dirs["Empty Installation Directories"]
```

The module depends on the platform directory abstraction to obtain the update-staging directory. On Windows, it also uses the platform PowerShell resolver to select the executable used to run the script.

## Component Reference

### `generate_binary_cleanup_script`

`generate_binary_cleanup_script(install_path, current_pid, bin_dir, staging_dir) -> String` returns a complete PowerShell script as a string.

Its inputs are:

- `install_path`: path to the binary that must be removed.
- `current_pid`: process ID of the client that is still running when the script starts.
- `bin_dir`: optional binary directory. When present, the script can remove it after the binary has been deleted.
- `staging_dir`: directory containing the temporary cleanup script and the update staging files.

Before interpolation, paths are converted with `to_string_lossy` and single quotes are doubled. The generated script therefore uses single-quoted PowerShell literals while escaping embedded apostrophes in filesystem paths.

The generated script contains four operational phases:

1. Define the process ID, binary path, binary directory, and staging directory.
2. Wait for the client process to exit, with a maximum wait of 30 seconds and a final verification.
3. Delete the binary with retries and, if necessary, a `takeown` and `icacls` fallback.
4. Delete the script and remove empty staging and installation directories.

### `execute_binary_cleanup_script`

`execute_binary_cleanup_script(install_path, bin_dir) -> Result<()>` creates and starts the cleanup process.

The function performs these steps:

1. Reads the current process ID.
2. Obtains the update-staging directory through `get_update_staging_directory`.
3. Creates the staging directory if it does not exist.
4. Generates a UUID-based filename such as `openframe_binary_cleanup_<uuid>.ps1`.
5. Writes the generated script to that path.
6. Starts PowerShell with no profile, a hidden window, and execution-policy bypass.
7. Detaches standard input, output, and error by connecting them to null streams.
8. Returns success once the PowerShell process has been spawned.

On Windows, the launcher first requests `CREATE_NO_WINDOW` and `CREATE_BREAKAWAY_FROM_JOB`. If the process cannot break away from its job object because Windows returns access denied, it logs a warning and retries with `CREATE_NO_WINDOW` only. This allows cleanup to proceed in environments that do not permit job breakaway.

For non-Windows compilation paths, the implementation invokes `powershell.exe` directly. The module is primarily designed for Windows cleanup, while the fallback keeps the function compilable and executable in environments where that command is available.

## Cleanup Process

```mermaid
flowchart TD
    Start["Cleanup Requested"] --> Stage["Create Update Staging Directory"]
    Stage --> Generate["Generate PowerShell Script"]
    Generate --> Write["Write Temporary Script"]
    Write --> Spawn["Spawn Hidden Detached Process"]
    Spawn --> Wait["Wait for Client PID"]
    Wait --> Alive{"Client Still Running?"}
    Alive -->|"Yes, under 30 seconds"| Sleep["Sleep 500 Milliseconds"]
    Sleep --> Wait
    Alive -->|"Yes, after timeout"| Stop["Attempt Forced Process Stop"]
    Alive -->|"No"| Verify["Verify Process Is Gone"]
    Stop --> Verify
    Verify --> Gone{"Process Gone?"}
    Gone -->|"No"| Abort["Delete Script and Exit With Failure"]
    Gone -->|"Yes"| Delete["Delete Binary With Retries"]
    Delete --> Fallback{"Binary Still Present?"}
    Fallback -->|"Yes"| Permissions["Take Ownership and Grant Full Control"]
    Fallback -->|"No"| SelfDelete["Delete Cleanup Script"]
    Permissions --> SelfDelete
    SelfDelete --> Directories["Remove Empty Staging and Install Directories"]
    Directories --> Finish["Exit Successfully"]
```

## Binary Deletion Behavior

The script checks whether the target binary exists before attempting removal. Standard deletion uses up to five attempts. Between failed attempts, the delay increases exponentially and is capped at eight seconds.

If standard removal still fails and the file remains, the script attempts a privileged Windows fallback:

- `takeown` assigns ownership of the file to the administrators group.
- `icacls` grants `Everyone` full control recursively.
- The script waits briefly and retries forced removal.

The PowerShell script sets `$ErrorActionPreference` to `SilentlyContinue`, and most cleanup failures do not produce console output because the launcher redirects output and error streams to null. Rust-side failures are still returned for staging-directory creation, script-file creation, script writing, and process spawning.

## Directory Cleanup

The cleanup script removes directories only when they are empty. The helper `Remove-EmptyDir`:

- Treats an empty path as already removed.
- Treats a path that does not exist as already removed.
- Checks directory contents with force visibility so hidden files prevent removal.
- Retries removal up to three times with one-second delays.

The cleanup order is:

1. Delete the cleanup script from the staging directory.
2. Attempt to remove the binary directory.
3. Attempt to remove the update-staging directory.
4. If both directories were removed, attempt to remove their parent installation directory.

Non-empty directories remain intact. This prevents unrelated files or another update operation from being removed accidentally.

## Data Flow

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Rust as Cleanup Function
    participant Stage as Update Staging Directory
    participant PS as PowerShell Process
    participant FS as Windows File System

    Client->>Rust: Request binary cleanup
    Rust->>Rust: Read current process ID
    Rust->>Stage: Create staging directory
    Rust->>Rust: Generate script content
    Rust->>Stage: Write UUID-named script
    Rust->>PS: Spawn hidden detached process
    Rust-->>Client: Return success after spawn
    PS->>Client: Poll process ID
    Client-->>PS: Process exits
    PS->>FS: Remove binary with retries
    PS->>FS: Apply ownership and ACL fallback if needed
    PS->>Stage: Remove script and empty directories
    PS-->>PS: Exit
```

## Failure And Recovery Semantics

### Rust-Side Failures

The Rust function returns an error with context when it cannot:

- Create the update-staging directory.
- Create the temporary script file.
- Write the script contents.
- Start PowerShell.

The caller can use these errors to record that cleanup was not successfully scheduled.

### PowerShell-Side Failures

After the launcher has successfully started, cleanup is best effort. The script suppresses most errors and exits without reporting a detailed result to the Rust caller. If the client process cannot be confirmed as gone after the wait and forced-stop attempt, the script removes itself and exits with status `1` rather than risking deletion while the binary is still in use.

The binary deletion path can still fail after all retries and permission remediation. In that case, the script continues to self-delete and directory checks. A remaining binary or non-empty directory is therefore left for a later update or uninstall operation to handle.

## Security And Safety Considerations

- Paths are inserted into single-quoted PowerShell literals with embedded single quotes escaped.
- The script uses literal-path operations for the binary and directories, avoiding wildcard interpretation in those operations.
- The process ID is captured before the script is launched so the script can distinguish the current client from unrelated processes.
- The final process-existence check prevents normal deletion if the client is still alive.
- The `takeown` and `icacls` fallback is powerful and should be restricted to the intended binary path. It is only reached after ordinary deletion fails.
- The launcher uses execution-policy bypass for this generated, local script. This is a deployment requirement of the self-cleanup mechanism and should be considered when reviewing endpoint security policies.
- Standard output and error are discarded, so operational observability depends on the Rust log entries emitted before and during script startup.

## Integration Boundaries

The Platform Windows Cleanup module is a platform utility rather than a standalone service. It is expected to be called by update, replacement, or uninstall flows that need the current executable to disappear after shutdown. The module itself does not download updates, coordinate service state, or publish delivery results.

Those higher-level responsibilities remain outside this module. The cleanup boundary is the detached PowerShell process: once it starts successfully, the caller no longer controls the post-exit deletion sequence synchronously.

## Operational Checklist

When diagnosing a failed Windows binary cleanup, check the following:

1. The update-staging directory could be created and was writable.
2. The generated script was written completely.
3. PowerShell was available through the platform resolver.
4. The launcher was permitted to create a hidden process and, where applicable, break away from its job object.
5. The original client PID exited within the 30-second wait window.
6. The binary was not held by another process.
7. Endpoint security controls did not block `Remove-Item`, `takeown`, or `icacls`.
8. The staging and installation directories contained no unrelated files that intentionally prevented removal.

## Source And Ownership

The implementation documented here belongs to the OpenFrame OSS Library at versioned source revision `7a569d782b661df3a80986fb78063b66ec1c244b`. In OpenFrame OSS Tenant, it runs as part of the OpenFrame client artifact and is not reimplemented in the tenant repository.
