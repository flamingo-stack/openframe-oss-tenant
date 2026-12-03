# Github Download Service

The **Github Download Service** is the OpenFrame client’s platform-aware archive download and extraction service. It retrieves an agent or tool artifact from a configured URL, applies bounded retry behavior, selects the archive handling strategy for the target operating system, validates the result, and either returns executable bytes or materializes an extracted tool directory.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and is run by this repository’s OpenFrame client. The source of truth for the implementation is [`github_download_service.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/github_download_service.rs).

## Purpose And Scope

Github Download Service centralizes artifact acquisition for client-side installation and update workflows. Its responsibilities are:

- Select a `DownloadConfiguration` matching the current operating system.
- Download an archive through an injected `reqwest::Client`.
- Retry transient download failures within a fixed time budget.
- Reject responses and extracted binaries that are too small to be credible tool artifacts.
- Extract the configured target binary from ZIP or `tar.gz` archives according to platform.
- Extract complete macOS `tar.gz` or DMG contents when a folder installation is required.
- Write a single executable through the platform binary-writer abstraction, or prepare an extracted folder and apply executable permissions.
- Report failures with contextual errors and operational logging.

The service does not decide which release URL to use, persist installation state, or manage the lifecycle of the installed tool. Those concerns belong to the caller and the surrounding OpenFrame client services.

## Architectural Position

Github Download Service sits between client installation or update orchestration and platform-specific artifact handling. The caller supplies a download configuration and destination paths. The service owns transport, archive format selection, extraction, validation, and the final handoff to the binary writer.

```mermaid
flowchart LR
    Caller["Client Installation Or Update Workflow"] --> Service["Github Download Service"]
    Config["Download Configuration"] --> Service
    Service --> Http["Injected HTTP Client"]
    Http --> Archive["Downloaded Archive Bytes"]
    Service --> Extract["Platform Archive Extraction"]
    Extract --> Validate["Size And Target Validation"]
    Validate --> Writer["Platform Binary Writer"]
    Validate --> Folder["Extracted Tool Folder"]
    Service --> Dmg["macOS DMG Extractor"]
```

The service is implemented in the OpenFrame OSS Library and consumed here through the client artifact. The repository’s pinned ecosystem data identifies the library dependency as `openframe_agent_lib` version `v0.0.5`.

## Core Components

### `GithubDownloadService`

`GithubDownloadService` is a cloneable service object containing two injected collaborators:

- A `reqwest::Client` used for HTTP GET requests.
- A platform `DmgExtractor`, used by macOS folder extraction for DMG archives.

Its constructor, `new`, does not perform I/O. It stores these collaborators for later download and extraction operations.

### `find_config_for_current_os`

`find_config_for_current_os` scans a slice of `DownloadConfiguration` values and returns the first configuration whose `matches_current_os` predicate succeeds. If no configuration matches, it returns an error stating that no download configuration exists for the current operating system.

This keeps operating-system selection separate from transport and extraction. The configuration remains the source of the archive URL, archive filename, target filename, and installation mode.

### `download_archive`

`download_archive` downloads the configured link using the retrying transport path and applies a minimum-size check to the returned archive. It adds URL-specific context to failures, logs the byte count, and rejects an archive smaller than `MIN_BINARY_SIZE_BYTES`.

### `download_and_extract`

`download_and_extract` is the single-binary path:

1. Download and validate the archive.
2. Inspect `config.file_name` to select ZIP or `tar.gz` extraction.
3. Locate `config.target_file_name` inside the archive.
4. Read the target into `bytes::Bytes`.
5. Reject an extracted result smaller than `MIN_BINARY_SIZE_BYTES`.
6. Return the validated binary bytes to the caller.

ZIP extraction is compiled for Windows. `tar.gz` extraction is compiled for non-Windows platforms. Unsupported format and platform combinations fail explicitly rather than silently attempting a different extractor.

### `download_and_save`

`download_and_save` is the installation-oriented entry point. It branches on `DownloadConfiguration::is_folder_extraction`:

- **Folder extraction:** downloads all archive contents to `tool_folder_path`, applies executable permissions to the configured target file, and returns the target filename.
- **Single binary:** downloads and extracts only the target binary, writes it to `default_agent_path` through `binary_writer::write_executable`, and returns `None`.

The return value therefore indicates whether the caller should use a file inside an extracted folder. A `Some` value identifies the configured target filename; `None` indicates that the default executable path was written directly.

### `download_and_extract_all`

`download_and_extract_all` supports the macOS folder-installation path. It downloads the archive and delegates extraction to `extract_archive`. On non-macOS platforms, the method returns an explicit error because complete archive extraction is not enabled there.

### `extract_archive`

On macOS, `extract_archive` supports:

- `tar.gz` and `tgz`, using complete tar extraction.
- `dmg`, using the injected `DmgExtractor`.

For DMG extraction, the service derives an optional source path from the first component of `config.target_file_name` and passes it to the DMG extractor. Other formats return an error that identifies the unsupported filename and the expected formats.

### `download_archive` And `extract_archive` Helpers

The private extraction helpers implement format-specific work:

- `extract_from_zip` searches archive entries case-insensitively and matches entries whose names end with the configured target filename.
- `extract_from_tar_gz` searches by case-insensitive basename and excludes AppleDouble metadata entries beginning with `._`.
- `extract_all_from_tar_gz` recreates directories, writes files, and attempts to preserve Unix permission modes on macOS.
- `safe_join` rejects absolute, parent-directory, and other non-normal archive path components before joining them to the target directory.

## Download And Retry Flow

The retry loop is time-bounded rather than attempt-count-bounded. It establishes a deadline using `DOWNLOAD_RETRY_BUDGET_SECS`, starts at `DOWNLOAD_RETRY_INITIAL_DELAY_SECS`, and doubles the delay after each retry up to `DOWNLOAD_RETRY_MAX_DELAY_SECS`.

```mermaid
flowchart TD
    Start["Start Download"] --> Attempt["Send HTTP GET"]
    Attempt --> Success{{"Request Succeeds?"}}
    Success -->|"Yes"| Read["Read Response Bytes"]
    Read --> Return["Return Bytes"]
    Success -->|"No"| Status["Inspect Error And Status"]
    Status --> Retryable{{"No Status, 5xx, 403, 408, Or 429?"}}
    Retryable -->|"No"| Fail["Fail Immediately"]
    Retryable -->|"Yes"| Budget{{"Retry Budget Remains?"}}
    Budget -->|"No"| FailBudget["Fail With Attempt Context"]
    Budget -->|"Yes"| Wait["Sleep With Exponential Backoff"]
    Wait --> Attempt
```

The service retries errors when the response has no status, represents a server error, or has status 403, 408, or 429. Other HTTP statuses fail immediately. A timeout at the deadline is converted into an error that reports the configured retry budget.

## Archive Processing

The single-binary path uses the archive filename as the format discriminator. It does not infer the format from response headers or inspect arbitrary content types.

```mermaid
flowchart TD
    Configured["Download Configuration"] --> Download["Download Archive"]
    Download --> Name{{"Archive Filename"}}
    Name -->|".zip"| Zip["Search ZIP Entries"]
    Name -->|".tar.gz Or .tgz"| Tar["Search Tar Basenames"]
    Name -->|"Other"| Unsupported["Unsupported Format Error"]
    Zip --> Target["Match Target Filename"]
    Tar --> Target
    Target --> Found{{"Target Found?"}}
    Found -->|"No"| Missing["Target Not Found Error"]
    Found -->|"Yes"| Size["Validate Binary Size"]
    Size --> Valid{{"At Least Minimum Size?"}}
    Valid -->|"No"| TooSmall["Reject Artifact"]
    Valid -->|"Yes"| Bytes["Return Binary Bytes"]
```

### Windows ZIP Handling

On Windows, `extract_from_zip` opens the archive with `zip::ZipArchive`, iterates over entries, and compares each entry name case-insensitively against the configured target filename. It reads the matching entry into memory and returns it as `Bytes`.

On non-Windows platforms, ZIP extraction is deliberately unavailable and returns an error that directs the caller toward `tar.gz`.

### Non-Windows Tarball Handling

On non-Windows platforms, `extract_from_tar_gz` wraps the downloaded bytes in a gzip decoder and iterates over tar entries. It compares the entry basename with the configured target filename without regard to case and ignores metadata names beginning with `._`.

The method reads only the matching entry. It does not extract unrelated files for the single-binary path.

### macOS Folder Extraction

The macOS complete-extraction path processes every tar entry. Directory entries are created as needed. File parents are created before writing, and Unix permission bits are applied when available. The operation fails if the archive contains no entries.

Before writing any entry, `safe_join` validates its path components. Absolute paths, parent-directory components, prefixes, and root components are refused. This prevents an archive entry from escaping the requested destination directory through path traversal or absolute-path replacement.

## Installation Paths

```mermaid
sequenceDiagram
    participant Caller as Client Workflow
    participant Service as Github Download Service
    participant HTTP as HTTP Client
    participant Writer as Binary Writer
    participant Folder as Tool Folder

    Caller->>Service: download_and_save(config, paths)
    Service->>Service: Check folder extraction mode
    Service->>HTTP: Download with bounded retry
    HTTP-->>Service: Archive bytes
    alt Single binary
        Service->>Service: Extract configured target
        Service->>Writer: Write executable bytes
        Writer-->>Service: Write result
        Service-->>Caller: None
    else Folder extraction
        Service->>Service: Extract complete archive
        Service->>Folder: Create files and directories
        Service->>Folder: Set target executable permissions
        Service-->>Caller: Target filename
    end
```

### Single-Binary Installation

For a single-binary configuration, `download_and_save` obtains validated bytes from `download_and_extract` and passes them to `binary_writer::write_executable`. The service does not directly manipulate the final executable path beyond supplying it to the writer abstraction.

### Folder Installation

For a folder configuration, the service extracts the complete archive into the supplied tool directory. It then calls `binary_writer::set_executable_permissions` for the configured target path. If the expected executable is not present afterward, it logs a warning but does not convert that condition into a separate validation error at this layer.

## Configuration Contract

The service consumes `DownloadConfiguration`, whose observed responsibilities include:

- `link`: remote archive URL.
- `file_name`: archive filename used for format selection.
- `target_file_name`: target executable or archive path component.
- `matches_current_os()`: operating-system compatibility predicate.
- `is_folder_extraction()`: installation-mode predicate.

The service also relies on update-download constants imported from the client configuration:

- `DOWNLOAD_RETRY_BUDGET_SECS` controls the overall retry deadline.
- `DOWNLOAD_RETRY_INITIAL_DELAY_SECS` controls the first backoff interval.
- `DOWNLOAD_RETRY_MAX_DELAY_SECS` caps exponential backoff.
- `MIN_BINARY_SIZE_BYTES` protects against empty, truncated, or obviously invalid artifacts.

Exact constant values are intentionally not duplicated here because they are defined by the library’s update configuration rather than by Github Download Service itself.

## Error Handling And Observability

Errors use `anyhow::Result` and are enriched at operation boundaries. Typical failure categories include:

- No configuration matches the current operating system.
- HTTP request construction, transport, status, timeout, or response-body failures.
- Retry budget exhaustion.
- Archive format not supported on the current platform.
- Archive cannot be read or contains an invalid entry.
- Configured target file is absent.
- Extracted or downloaded content is smaller than the minimum threshold.
- Destination directory or executable writing fails.
- An archive entry contains an unsafe path.

Structured logging uses `tracing`. Informational messages record attempts, URLs, archive formats, matched entries, byte counts, and extraction destinations. Warnings record retry delays and a missing executable after folder extraction.

## Platform Behavior Matrix

| Operation | Windows | Other Non-macOS Platforms | macOS |
|---|---|---|---|
| Single-binary ZIP extraction | Supported | Explicitly rejected | Explicitly rejected |
| Single-binary `tar.gz` extraction | Explicitly rejected | Supported | Supported |
| Complete archive extraction | Explicitly rejected | Explicitly rejected | Supported for `tar.gz`, `tgz`, and DMG |
| DMG extraction | Not available | Not available | Supported through injected DMG extractor |
| Executable writing | Delegated to platform binary writer | Delegated to platform binary writer | Delegated to platform binary writer |

## Security And Reliability Properties

- **Bounded retries:** A failing download cannot retry indefinitely because all attempts share one deadline.
- **Selective retry policy:** Permanent-looking HTTP statuses are not retried, while transient and rate-limit-related conditions receive backoff.
- **Minimum-size validation:** Both downloaded archives and extracted binaries are checked against the same minimum-size threshold.
- **Target restriction:** Single-binary extraction returns only the configured target entry rather than exposing all archive contents.
- **Path traversal defense:** macOS complete tar extraction validates entry paths before writing them.
- **Platform-specific formats:** Unsupported combinations fail explicitly instead of being treated as valid artifacts.
- **Atomicity delegation:** Final executable placement is delegated to the binary-writer abstraction, keeping replacement mechanics outside this service.

## Operational Sequence

A typical caller interaction follows this sequence:

1. Obtain candidate download configurations from the client’s update or installation workflow.
2. Call `find_config_for_current_os` to select the matching artifact.
3. Call `download_and_save` with the selected configuration and destination paths.
4. Allow the service to download, retry, validate, and extract the artifact.
5. Use the returned optional filename to distinguish folder installations from directly written binaries.
6. Let the surrounding installation or update service register, start, or otherwise manage the resulting tool.

Github Download Service is therefore a focused I/O boundary: it guarantees that the caller receives validated bytes or a populated extraction directory, while lifecycle policy remains outside the module.

## Source And Ownership

- **Implementation module:** `openframe-oss-lib/clients/openframe-client/src/services/github_download_service.rs`
- **Owning artifact:** `openframe_agent_lib`
- **Runtime consumer:** OpenFrame client in this repository
- **Implementation source:** [`Github Download Service source`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/github_download_service.rs)
