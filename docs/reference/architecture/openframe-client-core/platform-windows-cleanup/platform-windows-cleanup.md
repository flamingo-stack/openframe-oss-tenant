# Platform Windows Cleanup

## Overview

The Platform Windows Cleanup module removes an OpenFrame client binary after the running client process has exited. Windows normally prevents a process from deleting its own executable while that executable is running, so the module creates a detached PowerShell helper that outlives the client and performs the removal.

The module is implemented by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is used by the OpenFrame client supplied by this tenant. Its implementation is available in the [Windows cleanup source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_cleanup.rs).

The module has two public operations:

- `generate_binary_cleanup_script` builds the complete PowerShell script as an in-memory `String`.
- `execute_binary_cleanup_script` stages that script, starts it in the background, and returns without waiting for cleanup to finish.

## Module Responsibilities

The Platform Windows Cleanup module is deliberately narrow. It does not decide whether an update or uninstall should occur, manage service state, or report update status. Instead, it provides the final filesystem operation needed after another component has already decided that the current binary must be replaced or removed.

Its responsibilities are to:

1. Capture the current process identifier.
2. Resolve the update staging directory used for the temporary script.
3. Generate a script with safely quoted paths.
4. Launch PowerShell without a visible window or inherited standard streams.
5. Wait for the client process to terminate.
6. Retry deletion of the client binary.
7. Escalate file ownership and permissions when normal deletion fails.
8. Delete the temporary script and remove directories that are left empty.

## Architecture Overview

The module sits between the client update or uninstall workflow and the Windows filesystem. The caller supplies the executable path and, optionally, the binary directory. The module obtains the staging directory locally and delegates the delayed operation to PowerShell.

```mermaid
flowchart LR
    Caller["Client Update Or Uninstall Workflow"] --> Cleanup["Platform Windows Cleanup"]
    Cleanup --> Directory["Update Staging Directory"]
    Cleanup --> Script["Generated PowerShell Script"]
    Cleanup --> PowerShell["Detached PowerShell Process"]
    PowerShell --> Process["Running OpenFrame Process"]
    PowerShell --> Binary["OpenFrame Binary"]
    PowerShell --> Folders["Empty Install And Staging Directories"]
```

The implementation depends on the following nearby platform capabilities:

- The platform directory provider supplies `get_update_staging_directory`.
- The platform PowerShell provider supplies `get_powershell_path` on Windows.
- The Rust process API supplies the current process identifier and detached child-process creation.
- Windows `takeown` and `icacls` provide the last-resort permission path for a locked or ownership-protected binary.

## Public API

### `generate_binary_cleanup_script`

`generate_binary_cleanup_script(install_path, current_pid, bin_dir, staging_dir) -> String` produces a self-contained PowerShell script.

Inputs:

- `install_path`: The executable or binary path to remove.
- `current_pid`: The process identifier that must terminate before deletion.
- `bin_dir`: An optional binary directory. An absent value becomes an empty PowerShell string, disabling binary-directory cleanup.
- `staging_dir`: The directory containing the temporary cleanup script.

The function converts each path to a lossy string and doubles single quotes before embedding it in a single-quoted PowerShell literal. This prevents a path apostrophe from terminating the generated literal prematurely. It does not perform filesystem operations itself.

### `execute_binary_cleanup_script`

`execute_binary_cleanup_script(install_path, bin_dir) -> Result<()>` creates and starts the helper process.

The function performs these synchronous operations before returning:

1. Gets the current process ID.
2. Creates the update staging directory if necessary.
3. Generates a UUID-based script name in the form `openframe_binary_cleanup_<uuid>.ps1`.
4. Writes the generated script to disk.
5. Starts PowerShell with hidden-window, no-profile, and bypassed-execution-policy arguments.

It returns success when the helper process has been spawned, not when the binary has been deleted. Filesystem failures are wrapped with contextual error messages such as failure to create the staging directory, create the script, write its contents, or spawn PowerShell.

## Cleanup Process

The generated script executes in a fixed sequence. Its error action preference is `SilentlyContinue`, so individual cleanup failures do not normally produce output or prevent later cleanup steps from running.

```mermaid
flowchart TD
    Start["PowerShell Helper Starts"] --> Wait["Wait For Client Process"]
    Wait --> Verify["Verify Process Has Exited"]
    Verify -->|"Still Running After 30 Seconds"| Stop["Force Stop Process"]
    Verify -->|"Exited"| Delete["Delete Binary With Retries"]
    Stop --> Delete
    Delete -->|"Normal Delete Fails"| Permissions["Run Takeown And Icacls"]
    Permissions --> DeleteAgain["Retry Binary Delete"]
    Delete --> ScriptDelete["Delete Cleanup Script"]
    DeleteAgain --> ScriptDelete
    ScriptDelete --> Empty["Remove Empty Directories"]
    Empty --> Finish["Exit With Status 0"]
```

### Process Exit Wait

The helper polls the captured process ID every 500 milliseconds, for a maximum of 30 seconds. If the process disappears, the helper proceeds immediately. If the timeout expires, it attempts a forced `Stop-Process` and waits an additional two seconds.

A final process lookup protects the binary from being removed while the original process is still alive. If the process remains, the helper deletes itself and exits with status `1`.

### Binary Deletion

The helper checks whether the target binary exists and then attempts up to five forced `Remove-Item` operations. Between failed attempts, it uses exponential backoff capped at eight seconds:

- Attempt one has no preceding delay.
- Later attempts wait for one, two, four, and eight seconds as applicable.

If all normal attempts fail and the binary still exists, the helper invokes:

- `takeown /F <binary> /A` to assign ownership to the administrators group.
- `icacls <binary> /grant Everyone:F /T /C /Q` to grant full access.
- A final forced removal attempt.

The escalation is intentionally quiet. A failed escalation does not cause the helper to report a failure because the script continues to remove itself and perform directory cleanup.

### Script Self-Removal

The helper removes `$PSCommandPath` before checking directory emptiness. PowerShell has already read the script, so deleting the script at this point allows the staging directory to become empty and eligible for removal.

### Directory Cleanup

`Remove-EmptyDir` is a PowerShell helper used for each directory:

1. An empty path or a missing path is treated as already removed.
2. The directory is inspected with hidden items included.
3. Non-empty directories are retained.
4. Empty directories are removed with up to three attempts.
5. Failed attempts are separated by a one-second delay.

The script checks the optional binary directory first, then the staging directory. If both were successfully removed, it also attempts to remove the parent of the binary directory. This prevents removal of a higher-level install directory when either child still contains files.

## PowerShell Launching

On Windows, `execute_binary_cleanup_script` resolves the system PowerShell path and creates the child process with the Windows creation flags:

- `CREATE_NO_WINDOW` prevents a console window from appearing.
- `CREATE_BREAKAWAY_FROM_JOB` allows the helper to survive a parent process job object when the operating system permits it.

If breakaway is denied with Windows error `5` (`ERROR_ACCESS_DENIED`), the implementation logs a warning and retries without the breakaway flag. This fallback preserves cleanup behavior inside the existing job object.

The child receives these arguments:

```text
-NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File <script path>
```

Standard input, output, and error are all connected to `null`, making the cleanup process detached and silent from the caller's perspective.

The non-Windows compilation branch still invokes `powershell.exe` with the same script arguments. The generated script is Windows PowerShell-specific, so this branch is best understood as a portability or cross-compilation fallback rather than a native Unix cleanup implementation.

## Data And Resource Flow

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Rust as Cleanup Function
    participant Disk as Staging Directory
    participant PS as PowerShell Helper
    participant OS as Windows Process Manager
    participant FS as Install Filesystem

    Client->>Rust: Request cleanup for binary path
    Rust->>OS: Read current process ID
    Rust->>Disk: Create staging directory
    Rust->>Disk: Write UUID-named PowerShell script
    Rust->>PS: Spawn hidden detached process
    Rust-->>Client: Return after spawn
    PS->>OS: Poll captured client process ID
    OS-->>PS: Process exited or timeout reached
    PS->>FS: Retry forced binary deletion
    PS->>FS: Escalate with takeown and icacls if needed
    PS->>Disk: Delete its own script
    PS->>FS: Remove empty binary and staging directories
    PS-->>OS: Exit
```

## Failure Handling

There are two distinct failure surfaces.

### Rust-Side Failures

The Rust function returns an error when it cannot prepare or start cleanup, including when it cannot:

- Create the staging directory.
- Create the script file.
- Write script contents.
- Spawn PowerShell.

These errors include contextual messages and are logged around the preparation and launch stages.

### Helper-Side Failures

The helper is intentionally best effort. Its script suppresses most PowerShell errors and does not communicate the final deletion result back to the Rust caller. Consequently:

- A successful Rust result means that cleanup was launched, not that cleanup completed.
- A locked binary may remain if all deletion and permission attempts fail.
- A still-running process after the timeout causes the helper to self-delete and exit with status `1`.
- Missing directories are treated as successfully absent.
- Non-empty directories are preserved.

The Rust implementation logs the script path, selected PowerShell executable, process identifier, and successful launch. These messages provide the primary launch-time diagnostic trail; the detached helper itself emits no output through the parent process's standard streams.

## Security And Operational Considerations

The module has elevated operational behavior and should only be called from a trusted update or uninstall path.

- The generated script runs with `ExecutionPolicy Bypass`.
- The fallback deletion path can grant `Everyone:F` permissions on the target binary.
- `takeown` and `icacls` may require administrative privileges.
- Paths are embedded into a script, so single-quote escaping is essential and is performed before interpolation.
- The script uses literal-path operations for the primary file and directory removal paths, reducing wildcard interpretation risk.
- The UUID-based script name prevents ordinary name collisions in the staging directory.
- The staging directory must be writable by the client process.
- The cleanup script is intentionally stored in the update staging directory rather than the system temporary directory, matching the implementation's expectation that some endpoint tools may block scripts launched from system temporary locations.

## Integration Boundaries

The Platform Windows Cleanup module is a low-level platform primitive. A higher-level update, binary-writer, updater-launcher, uninstall, or service workflow is responsible for deciding when to call it and what path to provide. In particular, callers should ensure that:

1. The supplied install path identifies the binary that the current process is using.
2. The optional binary directory is the directory that may safely be removed after the binary is deleted.
3. The client is ready to terminate or has already initiated shutdown.
4. The caller does not assume that the returned `Result` represents completed deletion.
5. Any user-visible update state is recorded by the owning update workflow rather than by this module.

## Behavioral Summary

| Concern | Behavior |
| --- | --- |
| Execution model | Detached PowerShell helper |
| Process coordination | Polls the current PID, then verifies termination |
| Wait limit | Thirty seconds, followed by a force-stop attempt |
| Binary deletion | Up to five forced attempts with capped exponential backoff |
| Permission fallback | `takeown`, `icacls`, then another forced deletion |
| Script cleanup | Helper deletes its own script before directory checks |
| Directory cleanup | Removes only empty staging, binary, and eligible parent directories |
| Rust return point | Immediately after helper process creation |
| Helper output | Standard streams disconnected and PowerShell errors suppressed |

## Source Reference

The authoritative implementation is maintained in the OpenFrame OSS Library:

- [OpenFrame OSS Library Windows Cleanup Implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_cleanup.rs)
