# Platform Dmg Extractor

The Platform Dmg Extractor module provides the macOS-specific extraction primitive used by the OpenFrame client for unpacking Apple Disk Image files. It accepts DMG content in memory, mounts that content through the macOS `hdiutil` utility, copies either the complete mounted volume or a selected source path into a target directory, and then cleans up the temporary file and mount point.

The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and runs as part of the OpenFrame client. The source file is [`dmg_extractor.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/dmg_extractor.rs).

## Purpose and Scope

Platform Dmg Extractor isolates DMG handling behind a small, asynchronous Rust API:

- `DmgExtractor::new` constructs a stateless extractor.
- `DmgExtractor::extract_all` extracts DMG bytes into a target directory.
- macOS builds perform the complete mount, copy, unmount, and temporary-file lifecycle.
- Non-macOS builds expose the same asynchronous method but return an explicit unsupported-platform error.

The module does not authenticate downloads, select an asset, install an application, or manage the resulting executable. Those responsibilities belong to the surrounding client download and installation flows. Platform Dmg Extractor only transforms DMG bytes into files on disk.

## Module Location and Ownership

| Item | Value |
| --- | --- |
| Runtime | OpenFrame client |
| Upstream artifact | `openframe_agent_lib` from OpenFrame OSS Library |
| Source module | `openframe-oss-lib.clients.openframe-client.src.platform.dmg_extractor` |
| Main type | `DmgExtractor` |
| Public operations | `new`, `extract_all` |
| Platform implementation | macOS, selected with Rust conditional compilation |
| Copy mechanism | macOS `cp -R` |
| Mount mechanism | macOS `hdiutil attach` and `hdiutil detach` |

## Architecture Overview

Platform Dmg Extractor is a thin adapter between the OpenFrame client and native macOS filesystem utilities. The extractor owns temporary paths and cleanup, while the caller supplies the bytes, destination, and optional path within the mounted image.

```mermaid
flowchart LR
    Client["OpenFrame Client"] --> Extractor["DmgExtractor"]
    Extractor --> Temp["Temporary DMG File"]
    Extractor --> Hdiutil["macOS hdiutil"]
    Hdiutil --> Mount["Read-only Mount Point"]
    Extractor --> Copy["macOS cp -R"]
    Copy --> Target["Target Directory"]
    Extractor --> Cleanup["Unmount and Remove Temporary Files"]
```

The implementation is intentionally stateless. A `DmgExtractor` value contains no configuration or retained mount state; each extraction creates a unique temporary DMG path and mount point using a UUID.

## Public API

### `DmgExtractor::new`

`new` returns an empty `DmgExtractor`. It performs no filesystem or platform checks and does not allocate extraction resources.

The type also implements `Default`, which delegates to `new`. This allows callers to construct the extractor either explicitly or through Rust's default-construction conventions.

### `DmgExtractor::extract_all`

The operation accepts:

| Parameter | Meaning |
| --- | --- |
| `dmg_bytes: Bytes` | Complete DMG content held in memory. |
| `target_dir: &Path` | Directory receiving the copied item or mounted contents. |
| `source_path: Option<&str>` | Optional path relative to the mounted DMG. With no value, the mount point itself is copied. |

The method returns `Result<()>`. A successful result means the copy command completed successfully and the cleanup sequence was attempted. A failure can originate from temporary-file creation, mounting, copying, or another fatal operation in the extraction sequence.

## Extraction Lifecycle

On macOS, `extract_all` follows a deterministic sequence:

1. Log the target, optional source path, and DMG size.
2. Create a UUID-based temporary DMG filename under the operating system temporary directory.
3. Create a UUID-based mount-point directory under the same temporary directory.
4. Write the in-memory bytes to the temporary DMG file.
5. Mount the DMG read-only with `hdiutil attach -nobrowse -readonly -mountpoint`.
6. Resolve the copy source:
   - `mount_point.join(source_path)` when `source_path` is provided.
   - The mount point itself when it is omitted.
7. Remove an existing destination item with the source item's filename. Symlinks are removed as files; other existing items are removed recursively as directories.
8. Copy recursively with `cp -R source target_dir`.
9. Attempt to detach the mount with `hdiutil detach -quiet`.
10. Attempt to remove the temporary DMG file and mount-point directory.
11. Return the copy result, preserving copy failures for the caller.

```mermaid
flowchart TD
    Start["Receive DMG Bytes"] --> Paths["Create UUID Temporary Paths"]
    Paths --> Write["Write Temporary DMG"]
    Write --> Mount["Attach Read-only DMG"]
    Mount --> Source{"Source Path Provided?"}
    Source -->|"Yes"| Selected["Use Path Within Mount"]
    Source -->|"No"| Entire["Use Entire Mount"]
    Selected --> Replace["Remove Existing Destination Item"]
    Entire --> Replace
    Replace --> Copy["Copy Recursively"]
    Copy --> Detach["Detach Mount"]
    Detach --> Remove["Remove Temporary DMG"]
    Remove --> Result["Return Copy Result"]
```

## Source Selection and Destination Replacement

When `source_path` is present, the source is resolved relative to the generated mount point. For example, a source path of `Applications/MyTool.app` identifies an item inside the mounted image; it is not interpreted as an absolute host filesystem path by this module.

When `source_path` is absent, the source is the mount point. The implementation therefore copies the mounted image's contents through the recursive copy command rather than selecting one named child.

Before copying, the implementation derives the source item's filename and checks for a destination item with the same name under `target_dir`:

- Existing symlinks are removed with `remove_file`.
- Other existing items are removed recursively with `remove_dir_all`.
- Removal errors are intentionally ignored at this stage, so the subsequent copy operation remains the authority for whether replacement succeeded.

This replacement behavior is important for update scenarios where an application or directory from an earlier extraction is already present.

## Native macOS Operations

### Mounting

The macOS implementation creates the mount directory and invokes:

```bash
hdiutil attach -nobrowse -readonly -mountpoint <mount-point> <temporary-dmg>
```

The command's exit status, standard output, and standard error are logged. A non-success status becomes an error containing the exit status and standard error. The DMG is mounted read-only, which prevents extraction from modifying the image.

### Copying

The mounted content is copied with:

```bash
cp -R <source> <target-directory>
```

The command is launched asynchronously through Tokio. A non-success status becomes an error containing the exit status and standard error. The implementation delegates recursive copying semantics, including macOS application bundles and filesystem entries, to the native `cp` utility.

### Unmounting

The mount point is detached with:

```bash
hdiutil detach -quiet <mount-point>
```

Unmount failure is logged as a warning rather than replacing the copy result. After a successful detach, the mount-point directory is removed on a best-effort basis.

## Data Flow

The data path has two distinct representations: the DMG is first held in memory, then materialized temporarily so that macOS can mount it. Extracted data is never read back into Rust; the native copy process writes directly to the target directory.

```mermaid
sequenceDiagram
    participant Caller as "Client Caller"
    participant Extractor as "DmgExtractor"
    participant Disk as "Temporary Filesystem"
    participant Tools as "hdiutil and cp"
    participant Target as "Target Directory"
    Caller->>Extractor: extract_all(bytes, target, source)
    Extractor->>Disk: Write UUID.dmg
    Extractor->>Tools: Attach DMG read-only
    Tools-->>Extractor: Mounted path
    Extractor->>Tools: Copy selected source recursively
    Tools->>Target: Write extracted files
    Tools-->>Extractor: Copy status
    Extractor->>Tools: Detach mount
    Extractor->>Disk: Remove temporary DMG and mount directory
    Extractor-->>Caller: Result
```

## Error Handling and Cleanup

The method distinguishes fatal extraction failures from cleanup failures:

- Failure to write the temporary DMG returns an error immediately.
- Failure to create or attach the mount returns an error and prevents copying.
- Failure to copy is retained in the returned `Result`.
- Failure to detach is logged as a warning after the copy attempt.
- Failure to remove the temporary DMG is logged as a warning after the copy attempt.
- The copy result is returned even when cleanup produces warnings.

This policy ensures that a successful copy is not reported as failed solely because a cleanup command failed. It also means operators should inspect the module's warning logs when diagnosing leftover mounts or temporary files.

The implementation logs operation boundaries and command output with the `[DMG]` prefix, including paths, byte counts, command statuses, and copy outcomes. These logs are useful for diagnosing mount failures, invalid images, missing source paths, and destination replacement problems.

## Platform Behavior

Rust conditional compilation provides a portable API without pretending that DMG extraction is portable:

```mermaid
flowchart TD
    Build["Build OpenFrame Client"] --> Platform{"Target macOS?"}
    Platform -->|"Yes"| Mac["Compile hdiutil, cp, and Tokio Filesystem Path"]
    Platform -->|"No"| Other["Compile Unsupported-Platform Path"]
    Mac --> Extract["Perform DMG Extraction"]
    Other --> Error["Return Explicit Platform Error"]
```

On non-macOS targets, `extract_all` does not attempt to parse or extract the bytes. It returns an error stating that DMG extraction is supported only on macOS and includes the target directory in the message. The platform-specific helper methods `mount`, `unmount`, and `copy_recursive` are not compiled for those targets.

## Integration Boundaries

Platform Dmg Extractor expects its caller to provide:

- A complete DMG payload as `bytes::Bytes`.
- A target directory whose parent and permission requirements are managed by the surrounding client flow.
- An optional source path known to exist within the image.
- A macOS runtime with `hdiutil` and `cp` available when running a macOS build.

The module provides:

- Unique temporary paths for concurrent extraction attempts.
- Read-only image mounting.
- Recursive native copying.
- Replacement of an existing same-named destination item.
- Best-effort unmount and temporary-file cleanup.
- Explicit unsupported-platform behavior.

It does not provide archive validation, checksum verification, download retries, installation registration, application launching, or rollback of a partially completed copy.

## Operational Considerations

### Temporary Storage

The complete DMG is written to the operating system temporary directory before mounting. The host therefore needs enough temporary storage for the input image in addition to space required by the mounted image and extracted destination.

### Permissions

Mounting and copying rely on the permissions of the process running the OpenFrame client. The target directory must permit replacement and recursive writes. Permission preparation is outside this module's API.

### Source Paths

A caller selecting a nested source should use a path relative to the mounted image. Because the implementation joins that value to the generated mount point, callers should validate source-path expectations at a higher level and should not treat this function as a general path-sanitization boundary.

### Cleanup Monitoring

Unmount and temporary-file cleanup failures do not necessarily fail the operation. Production diagnostics should therefore monitor `[DMG]` warning messages in addition to the returned result.

## Summary

Platform Dmg Extractor is the OpenFrame client's macOS bridge for turning in-memory DMG content into filesystem content. Its design keeps platform-specific concerns localized: UUID-based temporary resources prevent path collisions, `hdiutil` supplies a read-only mount, `cp -R` performs native recursive copying, and cleanup is attempted regardless of copy success. Other platforms retain the same API shape but receive a clear unsupported-platform error.
