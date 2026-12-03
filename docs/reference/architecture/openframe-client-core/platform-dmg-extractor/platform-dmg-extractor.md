# Platform Dmg Extractor

The Platform Dmg Extractor module provides the OpenFrame client with a small, asynchronous service for unpacking macOS Disk Image files. It accepts DMG content in memory, stages it as a uniquely named temporary file, mounts the image read-only with macOS `hdiutil`, copies either the complete mounted volume or a selected path into a target directory, and then attempts to remove the mount and temporary file.

The implementation is part of the `openframe_agent_lib` client library supplied by OpenFrame OSS Library. In this tenant, the client runtime assembles that library at version `0.0.5`. The source implementation is [dmg_extractor.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/dmg_extractor.rs).

## Responsibilities

Platform Dmg Extractor has four focused responsibilities:

- Expose a cloneable `DmgExtractor` value with a `new` constructor and a `Default` implementation.
- Convert in-memory DMG bytes into a temporary image file.
- Use macOS-native commands to mount, copy, and unmount the image.
- Provide an explicit unsupported-platform error when compiled outside macOS.

It does not download DMG content, choose an installation directory, verify a code signature, or interpret application metadata. Those concerns belong to the caller and adjacent client installation or update services.

## Module Position

The module is a platform adapter inside the OpenFrame client. Its platform-specific implementation is selected at compile time with Rust conditional compilation. The macOS branch uses asynchronous filesystem and process APIs from Tokio; the non-macOS branch retains the same public asynchronous method shape but returns an error immediately.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Extractor["Platform Dmg Extractor"]
    Extractor --> Bytes["In-Memory DMG Bytes"]
    Extractor --> Target["Target Directory"]
    Extractor --> MacOS["macOS hdiutil and cp"]
    Extractor --> Result["Result<()>"]
```

## Public API

### `DmgExtractor::new`

`new` constructs a stateless extractor. It does not create a temporary file, mount an image, validate a path, or perform any operating-system checks. Because the type carries no configuration or mutable state, instances can be cloned and reused for separate extraction operations.

### `DmgExtractor::extract_all`

The public asynchronous operation has this logical signature:

```rust
async fn extract_all(
    &self,
    dmg_bytes: Bytes,
    target_dir: &Path,
    source_path: Option<&str>,
) -> anyhow::Result<()>
```

Arguments:

- `dmg_bytes`: the complete DMG payload held in a `bytes::Bytes` value.
- `target_dir`: the directory into which the selected mounted content is copied.
- `source_path`: an optional path relative to the mounted image. When present, only that mounted item is copied. When absent, the mount point itself is used as the copy source.

A successful operation returns `Ok(())` after the copy completes successfully. It does not return the copied path or a list of extracted files.

### `Default`

`DmgExtractor` implements `Default` by delegating to `new`, allowing callers to construct it either explicitly or through standard Rust defaults.

## macOS Extraction Flow

On macOS, `extract_all` follows a deterministic sequence:

1. Log the target directory, optional source path, and byte count.
2. Generate a UUID and derive two paths below the process temporary directory:
   - A DMG file named with the UUID and a `.dmg` suffix.
   - A mount directory named with an `mnt_` prefix and the same UUID.
3. Write the input bytes to the temporary DMG file.
4. Create the mount directory and invoke `hdiutil attach` with `-nobrowse`, `-readonly`, and `-mountpoint`.
5. Resolve the copy source:
   - `mount_point.join(source_path)` when `source_path` is supplied.
   - The mount point itself when it is not supplied.
6. Inspect the source basename and remove an existing destination item with that name. Symlinks are removed with `remove_file`; other existing items are removed recursively with `remove_dir_all`.
7. Invoke `cp -R` to copy the source into `target_dir`.
8. Attempt to detach the mount with `hdiutil detach -quiet`.
9. Attempt to delete the temporary DMG file.
10. Return the copy result, preserving copy failures even when cleanup also reports warnings.

```mermaid
flowchart TD
    Start["Receive DMG Bytes"] --> Stage["Write UUID-Named Temporary DMG"]
    Stage --> Mount["Create Mount Point"]
    Mount --> Attach["hdiutil Attach Read-Only"]
    Attach --> Select["Select Mount or Relative Source"]
    Select --> Replace["Remove Existing Destination Item"]
    Replace --> Copy["cp -R Into Target Directory"]
    Copy --> Detach["hdiutil Detach"]
    Detach --> Remove["Remove Temporary DMG"]
    Remove --> Return["Return Copy Result"]
```

## Command Interaction

The macOS implementation delegates privileged platform behavior to three external commands:

| Command | Invocation role | Important behavior |
| --- | --- | --- |
| `hdiutil attach` | Mounts the staged image | Uses a caller-selected mount point, suppresses browsing, and requests read-only access. |
| `cp -R` | Copies the selected mounted item | Copies recursively from the mounted source into the target directory. |
| `hdiutil detach` | Releases the mounted image | Uses quiet detachment and removes the mount directory after a successful command. |

Commands are started through Tokio's asynchronous process API. Their standard output and standard error are captured. Attach output is logged, while command failures are converted into `anyhow` errors with the exit status and relevant error text.

## Source Selection and Replacement Semantics

When `source_path` is provided, the extractor treats it as a path inside the mounted image and joins it to the generated mount point. The destination name is the selected source's final path component. For example, selecting an application bundle causes the bundle to be copied beneath `target_dir` using the bundle's basename.

When `source_path` is absent, the generated mount point is used as the source. In that case, the destination name is derived from the generated mount directory, so the resulting copy is rooted under a UUID-based mount directory name.

Before copying, the extractor checks for an existing destination item with the selected basename:

- An existing symlink is removed as a file.
- Any other existing item is removed recursively as a directory tree.
- Removal errors are intentionally ignored before the copy is attempted.

The copy itself is recursive and preserves the behavior of the host `cp -R` command. The extractor does not implement its own file-by-file traversal or metadata transformation.

## Error and Cleanup Behavior

The method distinguishes operation errors from cleanup warnings:

- Failure to write the temporary DMG returns an error with the temporary path.
- Failure to create the mount point or execute `hdiutil attach` returns an error and includes command context.
- A non-zero attach status returns an error containing the exit status and standard error.
- A copy failure is wrapped with source and target paths and is returned to the caller.
- A detach failure is logged as a warning and does not replace the copy result.
- Failure to remove the temporary DMG is logged as a warning and does not replace the copy result.
- After a successful copy, the expected copied item is checked and its existence is logged; this check does not change the returned result.

A notable lifecycle detail is that cleanup is performed after the copy stage. If writing the temporary file or mounting fails before the copy result is established, the function returns through the error path before reaching the later best-effort detach and temporary-file removal steps. Callers and operators should therefore treat failed early-stage operations as possible sources of temporary artifacts and inspect the process temporary directory when diagnosing repeated failures.

## Non-macOS Behavior

For every target operating system other than macOS, the same public `extract_all` method returns an error without reading the DMG bytes, creating files, starting a process, or using `source_path`. The error identifies DMG extraction as macOS-only and includes the target directory.

```rust
Err(anyhow!(
    "DMG extraction is only supported on macOS. Target: {}",
    target_dir.display()
))
```

This compile-time split prevents non-macOS builds from depending on macOS-only Tokio imports and command behavior while preserving a consistent API for higher-level client code.

## Observability

The module uses structured tracing at the `info` and `warn` levels. Logged milestones include:

- Input size and requested source.
- Generated temporary and mount paths.
- Successful temporary-file creation.
- Attach command output and status.
- Source selection and destination replacement.
- Copy start and completion.
- Copy errors, detach errors, and temporary-file removal errors.
- Post-copy existence verification.

Temporary paths and command output can contain environment-specific information. Operators should apply the client application's normal log access controls when enabling or collecting these logs.

## Concurrency and Reuse

Each extraction creates a UUID-based temporary file and mount point, so independent extractor instances do not intentionally share those paths. The extractor itself has no internal lock, queue, or cancellation policy. Concurrent calls are therefore governed by the caller, the operating system's mount facilities, available disk space, and the behavior of `hdiutil` and `cp`.

The asynchronous API prevents the Rust task from synchronously blocking while filesystem and process operations are awaited. It does not make the external commands transactional: once mounting or copying starts, cancellation and process termination must be handled by the surrounding service.

## Operational Preconditions

A successful macOS extraction requires all of the following:

- A macOS runtime with `hdiutil` and `cp` available.
- A valid DMG byte sequence accepted by `hdiutil`.
- Permission to create files and directories in the process temporary directory.
- Permission to mount and detach the image.
- A usable `target_dir` with enough free space for the recursive copy.
- A valid `source_path` when selective extraction is requested.

The extractor does not create `target_dir` itself. Directory provisioning and permission management must be completed by the caller before invoking `extract_all`.

## Security Considerations

The image is mounted read-only, which limits modifications to the mounted volume during extraction. The temporary DMG file and mount point are generated with a UUID, reducing accidental collisions between simultaneous operations.

The caller remains responsible for validating `source_path`, controlling the trust boundary of the DMG bytes, and ensuring that the target directory is appropriate. The module delegates recursive copying to a host command and does not perform signature verification, archive-content inspection, or post-copy executable hardening.

## Dependencies and Scope Boundaries

Platform Dmg Extractor directly relies on:

- `anyhow` for contextual error construction and propagation.
- `bytes` for the in-memory DMG payload.
- Tokio filesystem and process APIs on macOS.
- `tracing` for operational logging.
- `uuid` for collision-resistant temporary names.
- macOS `hdiutil` and `cp` at runtime.

The module is intentionally narrower than a complete application installer. A higher-level workflow must supply the bytes, choose the source item, provision the destination, and decide what to do with extraction errors. Platform Dmg Extractor only performs the image staging, mounting, copying, and cleanup sequence described above.

## Source Reference

The authoritative implementation is maintained in OpenFrame OSS Library:

- [Platform Dmg Extractor source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/dmg_extractor.rs)
