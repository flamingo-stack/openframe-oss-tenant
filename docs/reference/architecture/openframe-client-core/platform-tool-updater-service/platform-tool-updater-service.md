# Platform Tool Updater Service

The Platform Tool Updater Service module implements the service-installation strategy for OpenFrame client tool updates. It downloads a replacement artifact, stops the installed service and related processes, protects the current executable with a backup when possible, writes or extracts the new artifact, starts the service again, and restores the previous binary when the update pipeline requests a rollback.

The implementation is provided by the OpenFrame OSS Library and runs inside this repository's OpenFrame client. The source file is [`service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/tool_updater/service.rs).

## Scope And Responsibilities

The Platform Tool Updater Service module is responsible for the update mechanics specific to an installed tool whose `Installation` is a service:

- Resolve the executable path from the tool's installation metadata and the agent directory layout.
- Download either an extracted executable or, on macOS, an archive representing an application bundle.
- Stop the service and terminate remaining managed processes before replacing the executable.
- Remove stale aside binaries and record processes that survive the stop operation.
- Create a rollback backup for ordinary executables.
- Write a replacement executable or extract a complete macOS `.app` bundle.
- Start the service after a successful update.
- Restore the backup and attempt to restart the service during rollback.
- Handle Windows cases where a pre-update process still holds the old executable.

It does not select the update policy, persist the broader update state, or decide which installation strategy should be constructed. Those responsibilities belong to the surrounding tool-updater orchestration and the other updater implementations.

## Position In The Update Architecture

`ServiceToolUpdater` implements the shared `ToolUpdater` contract. The contract separates downloading, preparation, application, finalization, and rollback so the orchestrator can use the same update pipeline for service, standard, and GUI-application installations.

```mermaid
flowchart LR
    Orchestrator["Tool updater orchestrator"] --> Factory["Updater factory"]
    Factory --> Service["ServiceToolUpdater"]
    Factory --> Standard["Standard updater"]
    Factory --> Gui["GUI application updater"]
    Service --> Contract["ToolUpdater lifecycle"]
    Standard --> Contract
    Gui --> Contract
    Contract --> Download["Download service"]
    Contract --> Process["Tool kill service"]
    Contract --> Files["Binary writer and directories"]
    Contract --> System["System service adapter"]
```

The module is part of the `openframe_agent_lib` client library at version `v0.0.5`, consumed by this repository's OpenFrame client service. Its implementation source remains in the OpenFrame OSS Library rather than in this repository.

## Core Types

### `ServiceToolUpdater`

`ServiceToolUpdater` owns a `ToolUpdaterDeps` value. Its constructor, `new`, stores those dependencies without performing I/O or changing the installed tool.

### `ToolUpdaterDeps`

The dependency bundle supplies the collaborators needed by the service strategy:

| Dependency | Role in this module |
| --- | --- |
| `GithubDownloadService` | Downloads executable artifacts and extracts macOS archives. |
| `ToolKillService` | Stops the installed service, terminates remaining processes, and starts the service-specific tool. |
| `DirectoryManager` | Resolves agent paths, tool folders, and application-bundle paths. |
| `ToolCommandParamsResolver` | Is carried by the shared dependency bundle for updater implementations; this file does not call it directly. |

### `UpdateContext`

Preparation returns an `UpdateContext` containing:

- `backup_path`: the optional path of the pre-update executable backup.
- `needs_restart`: whether the broader pipeline must restart the tool. The service implementation sets this to `false` because it explicitly starts the service during finalization.

## Update Lifecycle

The lifecycle is ordered deliberately. The existing process must be stopped before the executable is replaced, and cleanup must occur only after the replacement is known to be usable.

```mermaid
sequenceDiagram
    participant U as Update orchestrator
    participant S as ServiceToolUpdater
    participant D as Download service
    participant K as Tool kill service
    participant F as File and directory helpers
    participant SCM as System service
    U->>S: fetch(tool, config)
    S->>D: download artifact or archive
    D-->>S: fetched bytes
    U->>S: prepare(tool)
    S->>K: stop installed service
    S->>K: kill remaining managed processes
    S->>F: clear aside binary and create backup
    S-->>U: UpdateContext
    U->>S: apply(tool, config, fetched)
    S->>F: write executable or extract application bundle
    U->>S: finalize(tool, context)
    S->>SCM: start updated service
    S->>F: remove backup
    S-->>U: success
```

### Fetch

`fetch` delegates to `GithubDownloadService`:

- On Windows and on non-bundle installations, it calls `download_and_extract`, returning the extracted executable bytes.
- On macOS, when `target_file_name` contains `.app/`, it calls `download_archive` instead. The archive must remain intact because the application bundle is extracted as a whole during `apply`.

Fetching does not stop the service or modify local files. This keeps network and artifact preparation separate from the destructive part of the update.

### Prepare

`prepare` performs the pre-write phase:

1. Logs that preparation has started.
2. Requests a non-fatal service stop through `stop_installed_tool`.
3. Requests process termination by the tool-agent identifier through `stop_tool`. This also covers a process launched under an earlier standard-installation mode.
4. Waits two seconds to give the service and child processes time to exit.
5. Resolves the executable path.
6. Clears an aside binary, such as a previous `.old` file, and logs surviving processes.
7. Skips backup for a macOS application bundle because the bundle is protected and may be too large to copy.
8. Otherwise creates a binary backup.

Failure to stop or kill processes is logged as non-fatal during preparation. Backup failure is different: `backup_binary` errors are returned and prevent the update from proceeding without rollback protection.

### Apply

For an ordinary service executable, `apply` calls `binary_writer::write_executable` with the fetched bytes and the resolved executable path.

For a macOS `.app` bundle, `apply` instead:

1. Removes the old application bundle.
2. Resolves the tool folder.
3. Extracts the complete downloaded archive into that folder.
4. Applies executable permissions to the resolved executable when it exists.
5. Returns without changing the installation metadata.

The method returns `None` for the installation result in both paths. The existing service installation remains authoritative.

### Finalize

`finalize` starts the service when the installed tool is represented by `Installation::Service`. Before starting on Windows, it performs additional stale-process handling:

- It checks whether the aside binary can be cleared.
- If the old binary remains locked, it invokes orphan remediation before any start attempt.
- If the service is already active, it assumes service recovery may already have restarted it on the updated binary.
- If the service is stopped, it waits for the executable to become unlocked before starting it.

After the service-specific start succeeds, the backup is removed with `cleanup_backup`. A failure to start is returned with service context, while backup cleanup is delegated to the cleanup helper.

### Rollback

`rollback` restores the backed-up executable and attempts to start the service again. If no backup exists, which is expected for a protected macOS application bundle, it logs a warning and returns successfully because reinstalling from the server is required instead.

A failure to restore the backup is returned. A failure to restart the service after restoration is logged as non-fatal, allowing the caller to retain the primary rollback result while reporting the restart problem.

## Executable Path Resolution

`resolve_executable_path` uses the tool's agent path as the default. For a service installation with an explicit `executable_path`, it distinguishes two forms:

- An absolute Unix path, identified by a leading `/`.
- A path containing `:`, which accommodates Windows-style paths such as a drive-qualified path.
- Any other path, which is treated as relative to the parent of the agent path.

If the installation is not a service or has no explicit executable path, the agent path is used. This fallback allows the updater to operate with the same installed-tool record even when service metadata is incomplete.

```mermaid
flowchart TD
    Start["Resolve service executable path"] --> HasPath{"Service has explicit path?"}
    HasPath -->|"No"| Agent["Use agent path"]
    HasPath -->|"Yes"| Absolute{"Starts with slash or contains colon?"}
    Absolute -->|"Yes"| Direct["Use configured path directly"]
    Absolute -->|"No"| Relative["Join path to agent parent"]
    Agent --> Result["Resolved executable path"]
    Direct --> Result
    Relative --> Result
```

## Platform-Specific Behavior

### Windows

Windows service updates account for executable locks and service-control-manager behavior:

- `EXEC_UNLOCK_WAIT_SECS` bounds the wait for an executable to become writable.
- Finalization checks both the service state and the file lock. A service-control-manager state alone is not treated as proof that the old process has stopped.
- `remediate_orphaned_service` attempts to stop the service, kill the process by tool-agent identifier, clear the aside binary, wait for the executable lock to clear, and start the service.
- If a real tool process still survives, remediation leaves the service stopped rather than starting it against an uncertain image.
- If only a non-process holder remains, such as an antivirus scan, the service may still be started after logging the condition.

The remediation path is best effort. Its failures are logged, and it does not replace the primary update result with a secondary cleanup failure.

### macOS

macOS application bundles require whole-archive replacement:

- Fetch preserves the archive rather than returning only one extracted file.
- Preparation skips the binary backup for a `.app` path.
- Apply removes the old bundle and extracts the replacement into the tool folder.
- Executable permissions are restored for the resolved executable.
- Rollback cannot restore a local backup for this case and therefore reports that a server-side reinstall is required.

### Other Platforms

The ordinary path is platform-neutral at this module's abstraction level: download an extracted executable, stop the service and related processes, write the executable, start the service, and clean up the backup.

## Failure And Recovery Semantics

| Phase | Condition | Behavior |
| --- | --- | --- |
| Fetch | Download or extraction fails | Return the error; no local update has been applied. |
| Prepare | Service stop fails | Warn and continue to process termination. |
| Prepare | Process termination fails | Warn and continue. |
| Prepare | Backup fails | Return the error and do not continue to apply. |
| Apply | Binary write or bundle extraction fails | Return contextual error; the caller can request rollback. |
| Finalize | Updated service cannot start | Return contextual error after the replacement is in place. |
| Finalize on Windows | Old executable remains held | Attempt orphan remediation before starting. |
| Rollback | Backup is absent | Warn and return; reinstall from the server is required. |
| Rollback | Restore fails | Return the restore error. |
| Rollback | Service restart fails | Warn and return success for the rollback operation. |

The implementation uses contextual errors for operations that determine update correctness and structured logs for recoverable or best-effort conditions. Log records consistently include the `tool_id` field when a tool-specific operation is being reported.

## Concurrency And Safety Considerations

The module itself does not expose a lock or an update queue. It relies on the shared updater orchestration and tool-operation services to prevent competing operations. The preparation sequence reduces replacement races by stopping both the registered service and any remaining processes before writing the new executable.

Important safety properties are:

- Fetching does not mutate the installation.
- Ordinary executable updates create a backup before replacement.
- Service startup is deferred until finalization.
- Windows checks for a stale executable holder before starting.
- macOS bundle replacement is atomic at the archive-extraction strategy level from this module's perspective, but it does not provide a local rollback copy.
- Cleanup is attempted only after finalization or rollback handling reaches the relevant point.

## Integration Contract

An updater orchestrator using this module should provide a complete `ToolUpdaterDeps` value and invoke the lifecycle methods in this order:

```text
fetch -> prepare -> apply -> finalize
```

If `apply` or `finalize` fails after preparation created a backup, the orchestrator should invoke `rollback` with the same `UpdateContext`. The orchestrator should also preserve the installation record because this implementation returns `None` rather than a replacement `Installation`.

The strategy is selected for service installations by the shared tool-updater factory. Standard executable and GUI application updates use their own strategies because their process shutdown, replacement, and restart requirements differ.

## Observability

The module emits informational logs for the major state transitions:

- Preparing a service tool.
- Stopping the service.
- Killing remaining processes.
- Applying the update.
- Finalizing the update.
- Starting or restarting the service.
- Rolling back the update.

Warnings identify non-fatal stop failures, missing rollback backups, cleanup limitations, and orphan-remediation problems. Errors identify conditions that may leave the service stopped or prevent safe startup, including an old executable that remains held and a failed service start.

## Design Boundaries

The Platform Tool Updater Service module deliberately delegates several concerns:

- Artifact selection, URLs, and extraction details are handled by `GithubDownloadService`.
- Installation and tool path conventions are handled by `DirectoryManager` and `InstalledTool`.
- Process and service control are handled by `ToolKillService` and the platform system-service helpers.
- Binary replacement and lock waiting are handled by `binary_writer`.
- Backup lifecycle helpers are defined by the shared tool-updater core.
- Update sequencing, migration decisions, and persistent update state are handled outside this module.

This division keeps service-specific replacement behavior small while allowing the surrounding client to apply consistent update, migration, and reporting policies.
