# Platform Dmg Extractor

The Platform Dmg Extractor module provides the macOS-specific extraction path for DMG application assets used by the OpenFrame client. It accepts an in-memory DMG payload, writes it to a temporary file, mounts the image read-only with macOS `hdiutil`, copies either the complete mounted volume or a selected source path into a destination directory, and then removes the temporary resources.

The implementation is supplied by the `openframe_agent_lib` artifact from OpenFrame OSS Library and is run by this repository's OpenFrame client. The source implementation is available in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/dmg_extractor.rs).

## Purpose and Scope

Platform Dmg Extractor isolates DMG handling behind a small, cloneable Rust type:

- `DmgExtractor::new` constructs an extractor without platform-specific state.
- `DmgExtractor::extract_all` performs asynchronous extraction on macOS.
- Non-macOS builds expose the same asynchronous method but return an explicit unsupported-platform error.
- macOS mounting, unmounting, and recursive copying remain private implementation steps.

The module is an installation and asset-preparation utility. It does not download DMG data, select a release, persist installation metadata, or install a macOS application by itself. Those responsibilities belong to the surrounding client services and platform modules.

## Module Position in the Client

Platform Dmg Extractor belongs to the OpenFrame client platform layer. Its direct inputs are a byte payload and filesystem paths; its external operating-system dependencies are macOS `hdiutil` and `cp` commands.

```mermaid
flowchart LR
    Caller["OpenFrame Client Caller"] --> Extractor["DmgExtractor"]
    Extractor --> Temp["Temporary DMG File"]
    Extractor --> Hdiutil["macOS hdiutil"]
    Hdiutil --> Mount["Read-only Mount Point"]
    Extractor --> Cp["macOS cp -R"]
    Cp --> Target["Target Directory"]
    Extractor --> Cleanup["Unmount and Temporary File Cleanup"]
```

The implementation is defined in the upstream `openframe-oss-lib` repository and consumed through the client artifact. The tenant repository supplies the runtime context in which the client is deployed; it does not redefine the extractor's Rust implementation.

## Core Components

### DmgExtractor

`DmgExtractor` is an empty, `Clone`-able service object. It carries no configuration because each extraction receives its input and destination explicitly.

### new

`DmgExtractor::new() -> DmgExtractor` returns a new extractor. The function performs no I/O and does not validate platform capabilities.

The `Default` implementation delegates to `new`, so callers may construct the type either explicitly or through Rust's default-construction conventions.

### extract_all

`DmgExtractor::extract_all` is asynchronous and has the following conceptual contract:

- **Input DMG:** `bytes::Bytes`, held in memory until it is written to a temporary `.dmg` file.
- **Destination:** a `Path` identifying the directory receiving the extracted item.
- **Optional source path:** a path relative to the mounted DMG. When absent, the mounted volume itself is copied.
- **Success:** returns `Ok(())` after the copy operation succeeds. The method also attempts to unmount the image and remove the temporary DMG file.
- **Failure:** returns an `anyhow::Error` for write, mount, copy, or other primary extraction failures. Cleanup failures are logged and do not replace the primary copy result.

## macOS Extraction Flow

On macOS, the method creates a unique temporary DMG path and mount point using a UUID. It then executes the extraction stages in order.

```mermaid
flowchart TD
    Start["Receive DMG Bytes"] --> Paths["Create UUID-based Temporary Paths"]
    Paths --> Write["Write DMG Bytes to Temporary File"]
    Write --> Mount["Create Mount Point"]
    Mount --> Attach["Attach Read-only with hdiutil"]
    Attach --> Select["Select Mounted Source"]
    Select --> Remove["Remove Existing Destination Item"]
    Remove --> Copy["Copy Source with cp -R"]
    Copy --> Detach["Detach Mount with hdiutil"]
    Detach --> Delete["Delete Temporary DMG File"]
    Delete --> Verify["Log Copied Item Verification"]
    Verify --> Finish["Return Copy Result"]
```

### Temporary File and Mount Point Creation

The method uses the process temporary directory as the base location. A UUID produces two independent names:

- `<uuid>.dmg` for the downloaded image bytes.
- `mnt_<uuid>` for the mount point.

This avoids using a predictable fixed filename and allows separate extraction attempts to use distinct paths. The method writes the complete `Bytes` value asynchronously with Tokio filesystem operations.

### Read-only Mounting

The private `mount` method:

1. Creates the mount directory.
2. Runs `hdiutil attach -nobrowse -readonly -mountpoint <mount point> <DMG path>`.
3. Captures standard output and standard error for diagnostic logging.
4. Returns an error containing the command status and error output when `hdiutil` exits unsuccessfully.

The `-readonly` option prevents the extractor from modifying the mounted image. The `-nobrowse` option avoids presenting the mounted volume through normal Finder browsing behavior.

### Source Selection

The optional `source_path` determines the copy source:

- When `source_path` is provided, the method joins it to the mount point and copies that mounted item.
- When it is absent, the method uses the mount point itself and copies the complete mounted volume contents.

The source path is interpreted as a path within the mounted image. The module does not resolve or validate application-bundle semantics; it delegates path behavior to filesystem path joining and the subsequent copy command.

### Destination Replacement

If the selected source has a filename, the method computes a destination item with the same filename under `target_dir`. Before copying:

- An existing destination symlink is removed with `remove_file`.
- An existing destination directory or other existing path is removed with `remove_dir_all`.
- Removal errors are deliberately ignored at this stage, so a later copy failure reports the operational result.

This replacement behavior supports repeated extraction into the same target location and avoids leaving an old symlink or directory in place.

### Recursive Copy

The private `copy_recursive` method runs `cp -R <source> <target_dir>` asynchronously through Tokio's process API. It captures standard error and returns an error when the command exits unsuccessfully. Recursive copying preserves the source tree structure as interpreted by macOS `cp`.

## Cleanup and Error Semantics

Cleanup is attempted after the copy operation, regardless of whether the copy succeeded:

1. `unmount` runs `hdiutil detach -quiet <mount point>`.
2. The mount directory is removed after a successful detach, with the directory-removal result ignored.
3. The temporary DMG file is removed.
4. Cleanup failures are logged as warnings.
5. The original copy result is returned to the caller.

This ordering preserves the primary extraction error. For example, if `cp -R` fails and unmounting also fails, the caller receives the copy error while logs contain the unmount warning.

```mermaid
sequenceDiagram
    participant Caller as Client Caller
    participant Extractor as DmgExtractor
    participant FS as Temporary Filesystem
    participant System as macOS Commands
    Caller->>Extractor: extract_all(bytes, target_dir, source_path)
    Extractor->>FS: Write temporary DMG
    Extractor->>System: hdiutil attach read-only
    System-->>Extractor: Mounted volume
    Extractor->>System: cp -R selected source
    System-->>Extractor: Copy status
    Extractor->>System: hdiutil detach
    System-->>Extractor: Detach status
    Extractor->>FS: Remove temporary DMG
    Extractor-->>Caller: Return copy result
```

## Non-macOS Behavior

For targets other than macOS, conditional compilation excludes the Tokio filesystem and process imports and provides an alternate `extract_all` implementation. That implementation does not attempt to parse, mount, or copy the DMG. It immediately returns an error stating that DMG extraction is supported only on macOS and includes the requested target directory in the message.

This design keeps the public API consistent across supported client targets while making unsupported behavior explicit at runtime. It also prevents accidental attempts to invoke macOS-only commands on Linux or Windows.

```mermaid
flowchart TD
    Request["extract_all Request"] --> Platform{"Target Is macOS?"}
    Platform -->|"Yes"| Mac["Write, Mount, Copy, Cleanup"]
    Platform -->|"No"| Unsupported["Return Unsupported-platform Error"]
```

## Dependencies and Operating-System Boundaries

| Dependency | Role in Platform Dmg Extractor |
| --- | --- |
| `anyhow` | Adds contextual errors for filesystem and process operations. |
| `bytes` | Carries the DMG payload as `Bytes`. |
| `tokio` | Provides asynchronous filesystem and child-process operations on macOS. |
| `tracing` | Records extraction progress, command output, success, and cleanup warnings. |
| `uuid` | Generates unique temporary DMG and mount-point names. |
| `hdiutil` | Attaches and detaches DMG images on macOS. |
| `cp -R` | Recursively copies the selected mounted item into the destination directory. |

The Rust source is part of the upstream OpenFrame OSS Library client artifact, pinned by this repository through the `openframe_agent_lib` dependency. The tenant's deployment configuration determines where the OpenFrame client runs, but the extractor itself only relies on the host operating system during execution.

## Operational Considerations

### Required Host Capabilities

A successful macOS extraction requires:

- A macOS host with `hdiutil` available.
- Permission to create and use a mount point in the process temporary directory.
- Permission to read the DMG and write the target directory.
- Sufficient temporary storage for the DMG payload and mounted-image operations.
- A usable `cp` command supporting recursive copying.

The method does not perform a separate privilege check. Permission failures surface through the contextual errors from the write, attach, copy, or detach stages.

### Logging

Diagnostic messages use the `[DMG]` prefix and include paths, source selection, payload size, command status, and cleanup outcomes. Successful extraction also logs whether the expected copied item exists after cleanup. Logs can therefore distinguish failures in writing, mounting, copying, unmounting, and temporary-file removal.

Because command output is included in informational logs for `hdiutil attach`, deployments should apply their normal log-access and retention controls when processing untrusted or externally supplied DMG files.

### Repeated Extraction

The extractor is designed to replace an existing item with the same source filename in the target directory. It does not provide transactional rollback: if copying fails after the old destination has been removed, the previous item is not restored automatically.

### Resource Cleanup Limitations

Cleanup is best effort. If the process terminates abruptly or the operating system prevents detachment, a mounted volume or temporary file may remain. Operational tooling should monitor temporary storage and mounted volumes when diagnosing interrupted installations.

## Failure Points

| Stage | Typical Failure | Result |
| --- | --- | --- |
| Temporary write | Temporary directory unavailable or disk full | Contextual error is returned. |
| Mount-point creation | Filesystem permission or path error | Contextual error is returned. |
| `hdiutil attach` | Invalid DMG, unsupported image, or insufficient permission | Error includes command status and standard error. |
| Destination replacement | Existing item cannot be removed | The copy is attempted and may fail; removal failure itself is not returned immediately. |
| `cp -R` | Missing source, inaccessible destination, or copy error | Contextual copy error is returned. |
| `hdiutil detach` | Busy mount or detach failure | Warning is logged; the primary copy result is preserved. |
| Temporary-file removal | File remains locked or removal is denied | Warning is logged; the primary copy result is preserved. |

## Relationship to Neighboring Client Responsibilities

Platform Dmg Extractor should be understood as a focused primitive rather than a complete installation workflow:

- Download services provide or obtain the DMG bytes before extraction.
- Directory and permission utilities determine appropriate installation and staging locations.
- Binary-writing and update components handle executable replacement and update lifecycle concerns.
- Tool installation services coordinate asset installation and installed-tool state.
- Configuration and service components provide the client runtime context.

These neighboring responsibilities are represented elsewhere in the OpenFrame client module tree. Platform Dmg Extractor only performs the image-to-filesystem transfer described above.

## Security and Safety Properties

- DMG images are attached read-only.
- Temporary names are UUID-based rather than fixed shared names.
- The source path is joined beneath the generated mount point before copying.
- Existing destination symlinks are explicitly removed before replacement.
- External commands are invoked through structured argument APIs rather than a shell command string.
- Errors from external commands are surfaced with status and diagnostic output.

The module does not verify a cryptographic signature, publisher identity, or content hash. Authenticity and trust decisions must therefore occur before the bytes reach the extractor or in the higher-level download and installation workflow.

## Testing Guidance

Tests for Platform Dmg Extractor should separate platform-independent API behavior from macOS integration behavior:

1. Verify that constructing the extractor performs no filesystem work.
2. Verify that non-macOS builds return the documented unsupported-platform error.
3. On macOS, exercise valid DMG extraction with no source path.
4. On macOS, exercise extraction of a selected path within the mounted image.
5. Verify replacement of an existing directory and an existing symlink.
6. Verify that invalid DMG data produces a mount error.
7. Verify that copy failures still trigger best-effort unmount and temporary-file cleanup.
8. Verify that cleanup failures are logged without replacing the primary extraction result.

Integration tests that invoke `hdiutil` and `cp` should run only on controlled macOS environments with suitable permissions and cleanup safeguards.

## Source Reference

- [Dmg Extractor implementation in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/dmg_extractor.rs)
