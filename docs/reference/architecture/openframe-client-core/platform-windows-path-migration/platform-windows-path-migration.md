# Platform Windows Path Migration

## Overview

The Platform Windows Path Migration module performs a one-time, repeat-safe repair of the machine-wide Windows `Path` registry value. It addresses a compatibility problem introduced when an earlier OpenFrame version wrote the value as `REG_SZ` instead of preserving `REG_EXPAND_SZ`.

The module is a platform-specific component of the OpenFrame client core supplied by the OpenFrame OSS Library. The OpenFrame OSS Tenant consumes that client functionality through the `openframe_agent_lib` artifact. Its only public operation is `run`, which checks the registry and repairs the value when the exact migration conditions are met.

The implementation source is [windows_path_migration.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_path_migration.rs).

## Purpose And Scope

Windows environment registry values have a type that controls how environment-variable references are interpreted. A machine `Path` value stored as `REG_EXPAND_SZ` can contain references such as `%SystemRoot%`. If the same value is stored as `REG_SZ`, those references are not expanded in the expected way, which can prevent the client or managed tools from finding standard system executables such as `ping.exe` and `ipconfig.exe`.

The module repairs only the registry value type and preserves the path text. It does not:

- Add or remove individual path entries.
- Normalize path separators or casing.
- Change user-level environment variables.
- Broadcast an environment-change notification.
- Install, restart, or reconfigure a Windows service.
- Repair arbitrary registry values.

## Architecture Overview

The module is intentionally small and has no persistent migration state. The registry itself is the state store: once `Path` is `REG_EXPAND_SZ`, subsequent calls exit without writing.

```mermaid
flowchart LR
    ClientStartup["OpenFrame Client Startup"] --> Run["windows_path_migration::run"]
    Run --> Registry["HKLM\\SYSTEM\\CurrentControlSet\\Control\\Session Manager\\Environment"]
    Registry --> Read["Read Raw Path Value"]
    Read --> Decision{{"REG_SZ with % reference?"}}
    Decision -->|"No"| NoOp["No Change"]
    Decision -->|"Yes"| Repair["Write REG_EXPAND_SZ"]
    Repair --> Registry
    Run --> Log["Tracing Info or Warning"]
```

The startup relationship is shown as the module's intended runtime role. The provided component defines the migration operation; the exact caller and startup ordering are outside this module's implementation.

## Public Interface

### `run`

`openframe_oss_lib.clients.openframe_client.src.platform.windows_path_migration::run` has no parameters and returns no value. It performs the following operation:

1. Opens the predefined `HKEY_LOCAL_MACHINE` root.
2. Opens the machine environment key with read and write access.
3. Reads the raw `Path` registry value.
4. Returns without modification unless the value type is `REG_SZ`.
5. Decodes the raw bytes as a UTF-16 little-endian string and removes trailing null characters.
6. Returns without modification if the decoded path contains no percent sign.
7. Re-encodes the path as UTF-16 little-endian with a terminating null character.
8. Writes the same text as a `REG_EXPAND_SZ` value.

The function intentionally absorbs failures. Registry access, decoding-related processing, and writing occur inside an `anyhow::Result` boundary. A failure is logged with `warn!`; it is not propagated to the caller.

## Migration Decision Logic

The migration is gated by two conditions:

| Condition | Result |
| --- | --- |
| `Path` is not `REG_SZ` | Exit successfully without writing. |
| `Path` is `REG_SZ` but contains no `%` | Exit successfully without writing. |
| `Path` is `REG_SZ` and contains `%` | Rewrite it as `REG_EXPAND_SZ`. |
| Any registry operation fails | Log a warning and stop. |

The percent-sign check is deliberately conservative. It treats the presence of `%` as evidence that expansion semantics may matter, without attempting to parse or validate every environment-variable reference.

## Data Flow

```mermaid
sequenceDiagram
    participant Startup as Client Startup
    participant Migration as Path Migration
    participant Registry as Windows Registry
    participant Trace as Tracing
    Startup->>Migration: run()
    Migration->>Registry: Open HKLM environment key
    Registry-->>Migration: Read and write handle
    Migration->>Registry: Read raw Path value
    Registry-->>Migration: Type and UTF-16 bytes
    alt Value is already expandable
        Migration-->>Startup: Return without write
    else Value is REG_SZ without percent reference
        Migration-->>Startup: Return without write
    else Value is REG_SZ with percent reference
        Migration->>Trace: Log repair start
        Migration->>Registry: Write same text as REG_EXPAND_SZ
        Registry-->>Migration: Write result
        Migration->>Trace: Log repair success
        Migration-->>Startup: Return
    else Registry operation fails
        Migration->>Trace: Log warning with error
        Migration-->>Startup: Return
    end
```

## Registry Representation

The implementation uses `winreg` to access the following machine-level key:

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment
```

It reads `Path` with `get_raw_value`, rather than reading it as a pre-converted string. This preserves access to the original registry type and raw UTF-16 bytes. The replacement value is constructed explicitly as:

- `vtype`: `REG_EXPAND_SZ`
- `bytes`: UTF-16 little-endian encoded path text followed by two zero bytes

The path text is retained after decoding and trimming only trailing null characters. No individual path segment is altered.

## Idempotency And Safety

The operation is safe to invoke on every client startup under the conditions represented by the implementation:

- A correctly typed `REG_EXPAND_SZ` value is not rewritten.
- A `REG_SZ` value without a percent sign is not rewritten.
- A repaired value becomes `REG_EXPAND_SZ`, so the next invocation takes the no-op path.
- The migration does not maintain a separate marker file or database record.
- The function logs both the attempted repair and successful completion.

The migration requires write access to the machine environment key. If the process lacks sufficient privileges, or if the key or value is unavailable, the warning path preserves client startup by returning normally.

## Failure Handling And Observability

Failures are handled at the outer operation boundary:

1. The inner closure returns an `anyhow::Result` from registry operations.
2. The outer function checks the result.
3. Any error is emitted through `tracing::warn!` with the error text.
4. No error is returned from `run` and no retry loop is performed by this component.

Successful repairs emit two informational records:

- `Repairing PATH registry type: REG_SZ -> REG_EXPAND_SZ`
- `PATH registry type repaired successfully`

A warning indicates that the migration could not complete, but the provided implementation does not classify the cause beyond the formatted error. Operators troubleshooting a failed migration should inspect client logs and verify machine-level registry permissions and the existence of the environment key.

## Runtime And Permission Considerations

This module is Windows-specific and depends on the Windows registry and the `winreg` crate. It should be invoked only in a Windows execution path. The required access is:

- Read access to inspect the raw value and its type.
- Write access to replace the raw value type.

Because the target is under `HKEY_LOCAL_MACHINE`, ordinary non-elevated execution may not be able to perform the repair. The module is designed to degrade to a warning rather than prevent the client from continuing.

The migration changes machine environment metadata. Processes that have already loaded their environment block may not observe the repaired expansion behavior until they create a new process. The component itself does not provide a process-environment refresh mechanism or restart behavior.

## Relationship To The OpenFrame Client Core

Platform Windows Path Migration sits alongside other platform-specific client facilities in the OpenFrame client core, including Windows execution, service management, update launching, cleanup, and directory handling. Its responsibility is narrower than those facilities: it corrects one legacy registry representation before normal client and tool operations rely on system command resolution.

The module does not implement command execution itself. Its value is preventative: restoring expandable machine `Path` semantics helps downstream Windows processes resolve system utilities when they inherit the machine environment.

## Operational Scenarios

### Already Correct

The registry value is `REG_EXPAND_SZ`. The module exits without writing or emitting repair messages.

### Legacy Expandable Path

The registry value is `REG_SZ` and includes a reference such as `%SystemRoot%`. The module preserves the path text and changes only its registry type to `REG_EXPAND_SZ`.

### Literal Path

The registry value is `REG_SZ` but contains no percent sign. The module assumes no expansion repair is necessary and leaves the value untouched.

### Inaccessible Registry

The key cannot be opened, the value cannot be read, or the replacement cannot be written. The module logs a warning and returns. The caller receives no error value from `run`.

## Maintenance Notes

Changes to this module should preserve the following invariants:

- Keep the migration idempotent.
- Do not modify path content while correcting its type.
- Keep raw registry access so the original value type remains observable.
- Preserve the UTF-16 little-endian representation and terminating null character expected by the registry.
- Retain warning-level failure handling so a registry problem does not become an unhandled client-startup failure.
- Keep the implementation limited to the machine `Path` value unless the migration requirements explicitly expand.

## Source And Artifact Context

The implementation is maintained in the OpenFrame OSS Library and is consumed by the OpenFrame client runtime as part of the `openframe_agent_lib` artifact. The OpenFrame OSS Tenant's ecosystem metadata identifies that dependency at version `v0.0.5`. The authoritative implementation reference is the source link in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/windows_path_migration.rs).
