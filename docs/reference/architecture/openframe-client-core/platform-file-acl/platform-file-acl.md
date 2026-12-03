# Platform File Acl

Platform File Acl is the Windows-specific file-permission utility in the OpenFrame client. It exposes two asynchronous operations for preparing client files and protecting executable files:

- `ensure_writable` removes restrictive Windows attributes, takes ownership, and grants full access to built-in administrators and the local system account.
- `harden_executable` removes inherited permissions and applies an administrator-only security policy while retaining read and execute access for standard users.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of this repository's OpenFrame client. The source file is [file_acl.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/file_acl.rs).

## Purpose and Scope

Platform File Acl isolates Windows access-control operations from the rest of the client. Callers provide a filesystem path and await a `Result<()>`; the module does not expose ACL structures or require callers to construct platform-specific command lines.

The module has deliberately different behavior by operating system:

- On Windows, each operation invokes native command-line utilities through Tokio's asynchronous process API.
- On non-Windows targets, both operations are successful no-ops. This keeps cross-platform call sites uniform without attempting to apply Windows ACL semantics to Unix-like permission models.

The module does not perform path discovery, create files, validate that a path exists, or return command output. It logs the intended operation and warns when a Windows command cannot complete successfully, but it still returns success after the command attempts.

## Module Architecture

The module contains two public functions and no persistent state. Both functions accept a borrowed `Path`, convert it to a lossy string for Windows command arguments, and execute a fixed sequence of operating-system commands.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Acl["Platform File Acl"]
    Acl --> Writable["ensure_writable"]
    Acl --> Harden["harden_executable"]
    Writable --> Attr["attrib"]
    Writable --> Own["takeown"]
    Writable --> Grant["icacls"]
    Harden --> OwnAdmin["takeown"]
    Harden --> Restrict["icacls"]
```

### Public Operations

| Operation | Windows behavior | Non-Windows behavior | Failure behavior |
| --- | --- | --- | --- |
| `ensure_writable(path)` | Clears read-only, system, and hidden attributes; takes recursive ownership; grants full access | Returns `Ok(())` without changing the path | Logs warnings for command launch or non-zero-exit failures, then returns `Ok(())` |
| `harden_executable(path)` | Assigns Administrators ownership, removes inherited ACLs, and grants controlled access | Returns `Ok(())` without changing the path | Logs warnings for command launch or non-zero-exit failures, then returns `Ok(())` |

## Writable-Path Preparation

`ensure_writable` is intended for paths that the client must be able to modify, replace, or clean up. On Windows it performs three best-effort steps in order:

1. **Clear file attributes.** Runs `attrib -R -S -H /S /D` for the supplied path. This removes read-only, system, and hidden attributes and applies the operation to files and directories beneath the path.
2. **Take ownership.** Runs `takeown /F <path> /R /D Y`, recursively taking ownership and automatically answering the directory confirmation prompt.
3. **Grant full access.** Runs `icacls <path> /grant <Administrators SID>:F <SYSTEM SID>:F /T /C /Q`, recursively granting full access to the built-in Administrators group and LocalSystem account while continuing across errors and suppressing normal output.

Each command is attempted only when process creation succeeds. A command that exits unsuccessfully produces a warning containing the path. A process-launch error is also ignored by the `if let Ok(...)` pattern, so the function remains best effort.

```mermaid
flowchart TD
    Start["ensure_writable(path)"] --> Attributes["Clear read-only, system, and hidden attributes"]
    Attributes --> Ownership["Take recursive ownership"]
    Ownership --> Access["Grant full access to Administrators and LocalSystem"]
    Access --> Result["Return Ok"]
    Attributes -.-> Warning["Warn when command fails"]
    Ownership -.-> Warning
    Access -.-> Warning
```

## Executable Hardening

`harden_executable` applies a narrower policy for a client executable that should not be modified by ordinary users:

1. **Assign administrative ownership.** Runs `takeown /F <path> /A`, assigning ownership to the Administrators group.
2. **Remove inherited permissions.** Passes `/inheritance:r` to `icacls`, preventing permissions from flowing down from the parent directory.
3. **Replace explicit grants.** Passes `/grant:r` with these entries:
   - LocalSystem: full control.
   - Built-in Administrators: full control.
   - Built-in Users: read and execute.

The result is an administrator-maintained executable that standard users can run but cannot modify through the ACLs established by this operation. The function does not remove unrelated explicit entries beyond the replacement behavior requested by `/grant:r`, and it does not verify the resulting ACL after the command completes.

```mermaid
flowchart TD
    HardenStart["harden_executable(path)"] --> AdminOwner["Set Administrators ownership"]
    AdminOwner --> RemoveInheritance["Remove inherited permissions"]
    RemoveInheritance --> SystemAccess["Grant LocalSystem full control"]
    SystemAccess --> AdminAccess["Grant Administrators full control"]
    AdminAccess --> UserAccess["Grant Users read and execute"]
    UserAccess --> HardenResult["Return Ok"]
```

## Windows Command Interaction

The following sequence describes the command and logging behavior. The commands are launched asynchronously, but the function awaits each command before starting the next one, so the steps are ordered.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Acl as Platform File Acl
    participant Windows as Windows Utilities
    Caller->>Acl: ensure_writable(path)
    Acl->>Windows: Run attrib
    Windows-->>Acl: Exit status or launch error
    Acl->>Windows: Run takeown
    Windows-->>Acl: Exit status or launch error
    Acl->>Windows: Run icacls
    Windows-->>Acl: Exit status or launch error
    Acl-->>Caller: Ok or warning-backed Ok
    Caller->>Acl: harden_executable(path)
    Acl->>Windows: Run takeown with Administrators ownership
    Windows-->>Acl: Exit status or launch error
    Acl->>Windows: Run icacls with explicit ACL
    Windows-->>Acl: Exit status or launch error
    Acl-->>Caller: Ok or warning-backed Ok
```

## Error Handling and Observability

The functions use `anyhow::Result<()>` in their public signatures, but command failures are intentionally non-fatal:

- A successful process launch with a non-zero exit status emits a `warn!` message.
- A failure to launch a command is not converted into an error and does not emit a warning in the current implementation.
- Successful command execution emits an informational message describing the path and operation.
- The operation returns `Ok(())` after all applicable command attempts, even when one or more commands fail.

This behavior allows installation or update workflows to continue when a path is already accessible or a particular Windows utility cannot make a requested change. Callers that require proof of a hardened ACL must perform separate verification because Platform File Acl does not inspect the resulting security descriptor.

## Security Considerations

Platform File Acl operates on a caller-provided path and invokes privileged Windows utilities. Integrations should therefore:

- Pass only trusted, canonicalized paths under the intended client installation or staging directory.
- Use `ensure_writable` for controlled recovery or replacement workflows, not as a general-purpose permission escalation mechanism.
- Use `harden_executable` after placing the intended executable and before exposing it to standard users.
- Treat the returned success as completion of a best-effort attempt, not as confirmation that the ACL was applied.
- Capture warning logs in installation and update diagnostics so permission failures are visible to operators.

The module itself does not request elevation, check administrator privileges, inspect the current user, or validate that the target is an executable. Those responsibilities belong to the caller and the surrounding platform or installation workflow.

## Portability Model

Conditional compilation keeps Windows command dependencies out of non-Windows builds. The Windows implementations import Tokio's process command type and tracing macros inside the Windows-only blocks. The non-Windows implementations retain the same function names and signatures but discard the path argument and immediately return success.

```mermaid
flowchart TD
    Build["Build Target"] --> Decision{{"Windows target?"}}
    Decision -->|"Yes"| Native["Compile native command implementation"]
    Decision -->|"No"| NoOp["Compile successful no-op implementation"]
    Native --> Runtime["Uniform async Result API"]
    NoOp --> Runtime
```

## Integration Contract

Platform File Acl is a low-level helper rather than a standalone service. A typical integration follows this contract:

1. Determine the path using the client installation or update workflow.
2. Call `ensure_writable` before replacing, deleting, or repairing a protected Windows path.
3. Write or replace the executable.
4. Call `harden_executable` on the final executable path.
5. Continue with the caller's normal restart, service, or update flow.

The provided module definition does not include its callers, path validation policy, or post-operation verification. Those details should be documented by the integration that invokes the functions.

## Component Reference

| Symbol | Signature role | Responsibility |
| --- | --- | --- |
| `openframe-oss-lib.clients.openframe-client.src.platform.file_acl::ensure_writable` | Async function accepting `&Path` and returning `Result<()>` | Best-effort Windows attribute, ownership, and write-access preparation |
| `openframe-oss-lib.clients.openframe-client.src.platform.file_acl::harden_executable` | Async function accepting `&Path` and returning `Result<()>` | Best-effort Windows executable ACL hardening |

## Source and Version Context

Platform File Acl is assembled from the OpenFrame OSS Library's OpenFrame client source and consumed here through the `openframe_agent_lib` artifact. The repository ecosystem records the OpenFrame OSS Library dependency at version `v0.0.5` for the Cargo artifact. The source link above is pinned to the supplied source revision so implementation details can be compared directly with this documentation.
