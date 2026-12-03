# Platform Windows Cleanup

Platform Windows Cleanup is the Windows-oriented post-exit cleanup utility used by the OpenFrame client. It creates a short-lived PowerShell script, starts that script in the background, and lets the script remove the client binary after the current process has terminated.

The module is implemented in the upstream OpenFrame OSS Library and consumed at runtime by the OpenFrame client in this repository through the `openframe_agent_lib` artifact. The verified implementation is available in [the OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_cleanup.rs).

## Purpose And Scope

The Platform Windows Cleanup module solves a Windows file-locking problem: a running executable generally cannot remove or replace itself. Instead of deleting the binary synchronously, the client delegates cleanup to a detached PowerShell process that waits for the client process to exit.

The module is intentionally narrow. It does not perform the update decision, download a replacement binary, install a Windows service, or determine the installation layout. Those responsibilities belong to other client components. This module receives the paths it needs and performs the final post-exit removal operation.

Its responsibilities are to:

- Generate a self-contained PowerShell cleanup script.
- Escape supplied paths for single-quoted PowerShell string literals.
- Place the temporary script in the client update-staging directory.
- Launch PowerShell without a visible window or inherited standard streams.
- Wait for the original process to exit, with a bounded timeout.
- Retry binary deletion and apply a Windows ownership and ACL fallback when necessary.
- Remove empty binary, staging, and parent installation directories.
- Delete the cleanup script after PowerShell has loaded it.

## Module Position

Platform Windows Cleanup sits at the boundary between the Rust client process and the Windows operating system. The Rust side prepares and launches the cleanup operation. The generated PowerShell side performs work that must occur after the Rust process has exited.

```mermaid
flowchart LR
    ClientUpdate["OpenFrame Client Update Or Uninstall Flow"] --> Cleanup["Platform Windows Cleanup"]
    Cleanup --> Staging["Update Staging Directory"]
    Cleanup --> PowerShell["Detached PowerShell Process"]
    PowerShell --> Wait["Wait For Client Exit"]
    Wait --> Binary["Remove Client Binary"]
    Binary --> Directories["Remove Empty Install Directories"]
```

The implementation belongs to the upstream `openframe_agent_lib` codebase at version `v0.0.5` as recorded by this repository's dependency metadata. The tenant repository packages and deploys the client artifact, while the cleanup behavior itself is supplied by the library.

## Core Components

### `generate_binary_cleanup_script`

`generate_binary_cleanup_script` is a pure script-generation function. It accepts:

- `install_path`: the executable path to remove.
- `current_pid`: the process identifier that must exit before deletion.
- `bin_dir`: an optional binary directory that may be removed if empty.
- `staging_dir`: the directory containing the generated script and update leftovers.

It returns a PowerShell source string. The function does not create files, start processes, or report operational errors.

Before interpolation, each path is converted with `to_string_lossy()` and single quotes are doubled. This protects the generated single-quoted PowerShell literals from being terminated by an apostrophe in a path. An absent binary directory becomes an empty string, which causes directory cleanup to be skipped safely.

### `execute_binary_cleanup_script`

`execute_binary_cleanup_script` orchestrates the operation. It:

1. Reads the current process identifier.
2. Obtains the update-staging directory through `get_update_staging_directory`.
3. Creates the staging directory if necessary.
4. Generates a UUID-based script filename.
5. Writes the generated PowerShell source to disk.
6. Resolves PowerShell on Windows with `get_powershell_path`.
7. Starts PowerShell in the background with hidden-window and bypassed-execution-policy arguments.
8. Returns success once the child process has been spawned.

The function returns an error when it cannot create the staging directory, create or write the script, or spawn PowerShell. It does not wait for cleanup completion; the detached script owns the post-exit work.

## Execution Flow

The lifecycle has two processes: the current OpenFrame client process and the detached PowerShell cleanup process.

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Rust as Cleanup Function
    participant Stage as Update Staging Directory
    participant PS as Detached PowerShell
    participant OS as Windows File System
    Client->>Rust: Request binary cleanup
    Rust->>Stage: Create staging directory
    Rust->>Rust: Generate UUID script and PowerShell source
    Rust->>Stage: Write cleanup script
    Rust->>PS: Spawn hidden detached process
    Rust-->>Client: Return success after spawn
    PS->>Client: Poll process identifier
    Client-->>PS: Exit
    PS->>OS: Retry removal of binary
    PS->>OS: Remove cleanup script
    PS->>OS: Remove empty bin and staging directories
    PS-->>PS: Exit
```

The returned `Result` describes setup and process-launch success, not whether the binary was eventually deleted. The script deliberately performs cleanup with a silent error policy, so failures after launch are handled inside the script rather than returned to the caller.

## Generated PowerShell Script

The generated script is configured with four values:

```powershell
$ProcessId = <current process identifier>
$BinaryPath = '<escaped executable path>'
$BinDir = '<escaped optional binary directory>'
$StagingDir = '<escaped update staging directory>'
```

The script sets `$ErrorActionPreference` to `SilentlyContinue`. Individual operations that need retry behavior override this with `-ErrorAction Stop` inside `try` blocks.

### Process Exit Wait

The script polls `Get-Process -Id` every 500 milliseconds for at most 30 seconds. If the process remains visible at the end of that window, it attempts a forced stop and waits another two seconds. It then performs a final process lookup.

If the process still exists after final verification, the script removes itself and exits with status `1`. This prevents the script from attempting to delete a binary that may still be executing.

### Binary Removal

When the binary path exists, the script attempts up to five removals. Retry delays use exponential backoff capped at eight seconds:

- Attempt 1: immediate retry window.
- Attempt 2: one-second delay.
- Attempt 3: two-second delay.
- Attempt 4: four-second delay.
- Attempt 5: eight-second delay before the final attempt.

If ordinary removal fails and the binary still exists, the script uses `takeown` and `icacls` to take ownership and grant `Everyone:F`, then retries removal. These commands are output-suppressed and are only a fallback after standard deletion fails.

### Script And Directory Removal

The script deletes itself through `$PSCommandPath` before checking directory emptiness. This ordering is important because the script is stored in the staging directory and must not make that directory appear non-empty.

The cleanup order is:

1. Remove the generated PowerShell script.
2. Remove the optional binary directory if it is empty.
3. Remove the staging directory if it is empty.
4. Remove the parent of the binary directory only when both the binary and staging directory cleanup succeeded.

`Remove-EmptyDir` treats a missing or empty path as successfully handled. Existing non-empty directories are left intact. Directory deletion is retried up to three times with one-second delays between attempts.

## Process Launch Details

On Windows, the launcher resolves the PowerShell executable with `get_powershell_path` and invokes it with:

```text
-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File <script path>
```

Standard input, output, and error are connected to `Stdio::null()`. The child is therefore non-interactive and does not inherit console output from the client.

The Windows process creation flags are significant:

- `CREATE_NO_WINDOW` prevents a console window from appearing.
- `CREATE_BREAKAWAY_FROM_JOB` attempts to let the cleanup process survive termination of the parent job object.

Some hosts deny job-object breakaway. When the spawn operation fails with Windows error `5` (`ERROR_ACCESS_DENIED`), the module logs a warning and retries with `CREATE_NO_WINDOW` only. Other spawn errors are propagated as failures.

For non-Windows compilation targets, the source contains a fallback that invokes `powershell.exe` with the same hidden, no-profile, and execution-policy arguments. The primary behavior and platform-specific process flags are Windows-specific.

## Component Interaction

```mermaid
flowchart TD
    Caller["Client Update Or Uninstall Caller"] --> Execute["execute_binary_cleanup_script"]
    Execute --> Directory["get_update_staging_directory"]
    Execute --> Generate["generate_binary_cleanup_script"]
    Execute --> Write["Write UUID-Named .ps1 File"]
    Execute --> Resolve["get_powershell_path On Windows"]
    Resolve --> Spawn["Spawn Hidden PowerShell"]
    Spawn --> Script["Generated Cleanup Script"]
    Script --> ProcessCheck["Check Original PID"]
    ProcessCheck --> DeleteBinary["Retry Binary Deletion"]
    DeleteBinary --> Permissions["takeown And icacls Fallback"]
    DeleteBinary --> RemoveScript["Delete Script"]
    Permissions --> RemoveScript
    RemoveScript --> RemoveDirs["Remove Empty Directories"]
```

The module has only one direct Rust dependency shown in the implementation: the directory helper that supplies the update-staging location. PowerShell supplies the process inspection, file deletion, ownership, ACL, and directory operations after launch.

## Error Handling And Observability

Rust-side setup failures are contextualized with messages such as:

- `Failed to create update staging directory`.
- `Failed to create binary cleanup script file`.
- `Failed to write binary cleanup script content`.
- `Failed to spawn binary cleanup script`.

The module logs informational events for the current PID, generated script path, selected PowerShell path, launch start, and successful launch. It logs a warning when job-object breakaway is denied and the fallback spawn mode is used.

Post-launch script failures are intentionally quiet. The script uses silent error handling and does not stream output back to the client. Consequently, a successful `execute_binary_cleanup_script` result means that the cleanup process was started, not that every cleanup action completed.

## Safety And Operational Considerations

### Path Handling

Paths are embedded into single-quoted PowerShell literals after apostrophe escaping. The implementation uses literal-path operations for most filesystem access, reducing wildcard interpretation risk. The `takeown` and `icacls` fallback receives the binary path as a command argument and is only reached after ordinary deletion fails.

### Bounded Waiting

The script does not wait indefinitely for the client process. The 30-second polling limit, forced-stop attempt, and final verification bound the handoff. If the process cannot be confirmed as gone, the binary is not targeted for deletion.

### Detached Execution

The client can return or terminate after spawning the script. The breakaway attempt addresses environments where child processes are terminated with their parent job. The fallback still attempts cleanup when breakaway is unavailable, although its lifetime is then governed by the host job behavior.

### Partial Cleanup

The script tolerates partial success. It may remove the binary while leaving non-empty directories, or leave the binary in place when permissions or locking prevent removal. It does not recursively delete installation directories; only empty directories are eligible for removal.

## Relationship To Adjacent Client Capabilities

Platform Windows Cleanup is commonly relevant to update and uninstall flows, but the supplied implementation does not call those flows directly. The surrounding client architecture contains separate capabilities for update launching, update-state tracking, binary writing, service management, and uninstall behavior. Those components determine when cleanup is needed and provide the installation paths; this module performs the deferred Windows-specific removal step.

In particular, the cleanup script complements binary replacement logic by allowing the currently running executable to be removed after exit. It should not be treated as a general-purpose filesystem cleanup service or as a replacement for update-state recovery.

## Maintenance Guidance

When changing this module:

- Preserve the bounded process wait and final verification before deleting the binary.
- Keep the generated script self-deleting before staging-directory emptiness checks.
- Escape every path inserted into a single-quoted PowerShell literal.
- Retain a no-window, non-interactive launch configuration.
- Treat job-object breakaway denial as a supported fallback case.
- Keep Rust setup errors contextualized so failures can be diagnosed before the client exits.
- Avoid changing the cleanup result semantics without updating callers: launch success does not imply deletion success.
- Test paths containing spaces and apostrophes, absent binary directories, locked binaries, non-empty staging directories, and hosts that deny job breakaway.

## Summary

Platform Windows Cleanup provides the deferred self-removal mechanism required by the OpenFrame client on Windows. `execute_binary_cleanup_script` prepares and launches a detached PowerShell process, while `generate_binary_cleanup_script` defines the bounded wait, retrying deletion, permission fallback, self-removal, and empty-directory cleanup behavior. The separation lets the Rust client exit cleanly while the generated script completes filesystem work that cannot safely occur while the client executable is still running.
