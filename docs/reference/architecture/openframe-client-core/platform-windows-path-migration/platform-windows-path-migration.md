# Platform Windows Path Migration

## Overview

The Platform Windows Path Migration module performs a one-time, startup-safe repair of the Windows machine-wide `Path` environment variable. It corrects a registry type regression introduced when an earlier OpenFrame version wrote the value as `REG_SZ` instead of preserving its intended `REG_EXPAND_SZ` type.

The distinction matters when `Path` contains expandable variables such as `%SystemRoot%`. A `REG_EXPAND_SZ` value allows Windows and compatible process launchers to expand those variables. If the value is stored as `REG_SZ`, expansion can be lost and standard system utilities such as `ping.exe` or `ipconfig.exe` may no longer be found through the process search path.

The module exposes one public operation, `run`, from the upstream OpenFrame client library. The implementation is Windows-specific and uses the `winreg` crate to inspect and, when necessary, rewrite the machine environment registry value.

## Module Context

Platform Windows Path Migration belongs to the OpenFrame client platform layer. It is not a general-purpose path builder and it does not modify the textual entries in the path. Its responsibility is narrower: preserve the existing path text while restoring the registry metadata that tells Windows the text contains expandable environment variables.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library. The source file is available at [windows_path_migration.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_path_migration.rs).

At runtime, the module sits beside other platform services in the OpenFrame client. Those services may depend on normal Windows process lookup, but this module has no network, message-bus, service, or application-level data dependency.

## Responsibilities

The module has four responsibilities:

1. Open the machine environment registry key with read and write access.
2. Read the raw `Path` registry value and inspect its registry type.
3. Detect the specific repair condition: a `REG_SZ` value whose text contains a percent-delimited variable reference.
4. Rewrite the same UTF-16 path text as `REG_EXPAND_SZ`, while logging success or failure.

It deliberately does not:

- Add, remove, reorder, or normalize path entries.
- Expand variables itself.
- Change the user-level environment path.
- Broadcast an environment-change notification.
- Retry failed registry operations.
- Return an error to its caller.

## Architecture

The module is a small adapter between the OpenFrame client startup path and the Windows Registry. The caller invokes `run`; the module owns the registry access, type decision, UTF-16 conversion, and error containment.

```mermaid
flowchart LR
    Caller["OpenFrame Client Startup"] --> Runner["windows_path_migration::run"]
    Runner --> Registry["HKLM Environment Registry Key"]
    Registry --> RawPath["Raw Path Value"]
    RawPath --> Decision{{"REG_SZ with percent variable?"}}
    Decision -->|"No"| NoOp["No Change"]
    Decision -->|"Yes"| Rewrite["Write REG_EXPAND_SZ"]
    Rewrite --> Registry
    Runner --> Logs["Tracing Info or Warning"]
```

The parent client library supplies the caller and the platform module boundary. The Windows Registry supplies the persisted state. The `winreg` dependency supplies `RegKey`, `RegValue`, registry constants, and raw value access. The `tracing` dependency supplies informational and warning logs. The `anyhow` dependency provides the internal fallible operation used to consolidate registry and conversion failures.

## Registry Target

The target is the machine-level environment key:

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment
```

Within that key, the module reads the value named `Path`. The key is opened with both `KEY_READ` and `KEY_WRITE`, because the same invocation may need to inspect and repair the value.

The module does not use a fixed expected path string. It obtains the current raw bytes from Windows and preserves the decoded text when changing only the registry value type.

## Repair Condition

The repair is performed only when both conditions are true:

- The raw registry type is `REG_SZ`.
- The decoded path contains at least one percent character.

The second condition is a conservative indicator that the value may contain an environment-variable reference such as `%SystemRoot%`. If a `REG_SZ` path contains no percent character, the module leaves it unchanged because there is no evidence that expansion semantics are needed.

Any value whose type is already something other than `REG_SZ`, including the desired `REG_EXPAND_SZ`, is treated as already suitable and returns without writing. This makes repeated startup calls idempotent after a successful repair.

## Data Conversion

Windows stores the raw path as UTF-16 little-endian bytes terminated by a UTF-16 null character. The implementation converts the raw bytes as follows:

1. Group the byte buffer into two-byte chunks.
2. Interpret each complete chunk as a little-endian `u16`.
3. Decode the resulting units with lossy UTF-16 conversion.
4. Remove trailing null characters.
5. Copy the resulting path text into a new UTF-16 little-endian byte buffer.
6. Append a two-byte UTF-16 null terminator.

The text is not otherwise transformed. In particular, existing separators, variable names, quoting, duplicate entries, and ordering are retained.

## Execution Flow

```mermaid
sequenceDiagram
    participant Start as OpenFrame Client Startup
    participant Run as Path Migration Runner
    participant Reg as Windows Registry
    participant Trace as Tracing Logger
    Start->>Run: run()
    Run->>Reg: Open machine Environment key
    Reg-->>Run: Key handle or error
    Run->>Reg: Read raw Path value
    Reg-->>Run: Type and UTF-16 bytes
    alt Type is not REG_SZ
        Run-->>Start: Return without change
    else Type is REG_SZ
        Run->>Run: Decode path and inspect percent characters
        alt No percent character
            Run-->>Start: Return without change
        else Expandable variable detected
            Run->>Trace: Log repair start
            Run->>Reg: Write same text as REG_EXPAND_SZ
            Reg-->>Run: Success or error
            alt Write succeeds
                Run->>Trace: Log repair success
            else Write fails
                Run->>Trace: Log warning
            end
            Run-->>Start: Return
        end
    end
```

## Operational Behavior

### Already-Correct Installation

When the value is `REG_EXPAND_SZ`, `run` exits without changing it. This is the normal path after a successful migration and prevents unnecessary registry writes on every startup.

### Non-Expandable String

When the value is `REG_SZ` but contains no percent character, `run` also exits without changing it. The module treats the absence of a variable marker as evidence that the existing representation does not require this migration.

### Legacy Expandable String

When the value is `REG_SZ` and contains a percent character, the module logs that it is repairing the registry type, writes the preserved text as `REG_EXPAND_SZ`, and logs successful completion.

### Registry Access Failure

The entire operation is wrapped in an internal fallible closure. Failures opening the key, reading `Path`, decoding or preparing the value, or writing the replacement are caught by `run`. The function emits a warning containing the error and returns normally rather than propagating an error to the startup caller.

This behavior favors client startup continuity over making the migration a hard prerequisite. A failed migration may still leave Windows process lookup impaired, so the warning is the primary operational signal.

## Logging

The module uses two log levels:

- `info`: emitted immediately before changing `REG_SZ` to `REG_EXPAND_SZ` and after a successful write.
- `warn`: emitted when any part of the check or repair fails.

A no-op path produces no migration-specific log message. Operators should therefore distinguish silence from a failure warning: silence means that no repair was required or that the value did not meet the migration predicate.

## Safety And Idempotency

The migration is designed to be safe to call during every Windows client startup:

- It writes only the machine `Path` value.
- It changes the registry type only when the value is a legacy `REG_SZ` containing a possible variable reference.
- It preserves the decoded path text.
- It stops after the first successful repair.
- It does not recursively invoke process creation or service management.
- It does not modify unrelated registry values.

The implementation is not transactional across external observers. A process that reads the value during the rewrite may observe the old or new registry representation, depending on Windows registry behavior. The code also does not explicitly notify already-running processes, so processes that have already inherited an environment block may retain their previous environment until restarted.

## Failure Modes And Diagnostics

| Failure or condition | Result | Diagnostic signal |
| --- | --- | --- |
| Environment key cannot be opened | No repair | Warning with the registry error |
| `Path` value cannot be read | No repair | Warning with the registry error |
| Value type is already `REG_EXPAND_SZ` | No-op | No migration log |
| Value type is not `REG_SZ` | No-op | No migration log |
| `REG_SZ` value has no percent character | No-op | No migration log |
| Expandable `REG_SZ` is found | Type is rewritten | Informational start and success logs |
| Replacement write fails | Original value remains subject to Windows write semantics | Warning with the write error |

For diagnosis, inspect the OpenFrame client logs for the warning emitted by `run`, then verify the raw registry type and the presence of variable references in the machine-level `Path`. A successful repair should show an expandable string type while retaining the prior path text.

## Security And Permissions

The target is under `HKEY_LOCAL_MACHINE`, so the process must have sufficient permission to open the environment key for writing. Read-only access is sufficient to determine that a repair may be needed, but it is not sufficient to complete the migration.

Because the function logs the underlying error but does not expose it to its caller, deployment and service-installation diagnostics should ensure that the OpenFrame client has the required Windows privileges. The module does not attempt privilege elevation itself.

## Integration Considerations

The migration should run early enough in the Windows client lifecycle that later child processes can inherit a corrected environment. It is especially relevant before operations that locate system executables through `Path`, including script execution, health checks, installers, and tool management.

The module is independent of the client’s network configuration, authentication state, NATS connectivity, and remote command payloads. A registry repair can therefore be performed before those subsystems are fully initialized. Conversely, repairing the registry does not retroactively change environment blocks already captured by running processes.

## Testing And Verification Guidance

A focused test plan should cover the decision matrix rather than only the successful write:

1. A `REG_EXPAND_SZ` path remains unchanged.
2. A `REG_SZ` path without percent characters remains unchanged.
3. A `REG_SZ` path containing a variable marker becomes `REG_EXPAND_SZ`.
4. Existing UTF-16 path text, including non-ASCII characters, is preserved.
5. Missing keys and values produce warnings without terminating the client.
6. Insufficient write permissions produce warnings without an uncaught error.
7. A second invocation after successful repair performs no additional write.

Verification should use an isolated Windows test environment or a controlled registry fixture. Tests must avoid modifying a developer workstation’s machine-level environment path.

## Limitations

The module uses the presence of `%` as a heuristic rather than parsing environment-variable syntax. A literal percent character is therefore enough to trigger the repair attempt. The implementation also assumes that the raw registry bytes represent UTF-16 code units and ignores any incomplete trailing byte when forming two-byte chunks.

The module repairs the registry representation only. It does not validate whether referenced variables exist, whether each path entry points to a valid directory, or whether the resulting path is suitable for every child process. Those concerns remain outside the scope of Platform Windows Path Migration.

## Summary

Platform Windows Path Migration is a narrowly scoped compatibility repair for older OpenFrame client installations. Its `run` function checks the machine-level Windows `Path`, identifies expandable content stored with the wrong registry type, and rewrites only the type from `REG_SZ` to `REG_EXPAND_SZ` while preserving the path text. The operation is repeatable, guarded by a conservative predicate, and non-fatal when registry access or writing fails.
