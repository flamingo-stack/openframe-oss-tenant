# Github Download Service

The Github Download Service is the archive acquisition and extraction boundary used by the OpenFrame client. It downloads tool-agent artifacts from configured URLs, retries transient failures, selects the configuration for the current operating system, extracts the expected executable, validates the result, and either returns it in memory or persists it through the platform binary-writer layer.

The implementation is supplied by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs as part of this repository's OpenFrame client. The pinned Cargo dependency is `openframe_agent_lib` version `v0.0.5`. The source file is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/github_download_service.rs).

## Responsibilities

The Github Download Service has five primary responsibilities:

1. **Configuration selection** — choose the first `DownloadConfiguration` that matches the current operating system.
2. **Reliable retrieval** — issue an HTTP GET and retry network failures, server errors, rate limiting, timeouts, and selected client errors within a bounded retry budget.
3. **Archive interpretation** — extract a named executable from ZIP or tar-gzip archives, with platform-specific format support.
4. **Artifact validation** — reject downloaded archives and extracted binaries smaller than the configured minimum binary size.
5. **Installation handoff** — write a single executable to a destination path or extract a complete folder and apply executable permissions.

It does not decide which tool should be installed, persist installation metadata, or manage the lifecycle of the downloaded process. Those decisions belong to the surrounding client services.

## Position in the Client

The service is a low-level dependency of client installation and update flows. A caller supplies a `DownloadConfiguration`, an HTTP client, and a platform DMG extractor. The service owns transport, retry, archive handling, and the final handoff to `binary_writer`.

```mermaid
flowchart LR
    Config["DownloadConfiguration"] --> Select["find_config_for_current_os"]
    Select --> Download["download_archive"]
    Download --> Retry["download_with_retry"]
    Retry --> Http["reqwest Client"]
    Download --> Extract["Archive extraction"]
    Extract --> Validate["Minimum-size validation"]
    Validate --> Save["download_and_save"]
    Save --> Writer["platform binary_writer"]
    Save --> Folder["Tool folder"]
```

The module is part of the Rust client contained in the OpenFrame OSS Library. This repository consumes that library rather than defining a separate tenant-local implementation of the service.

## Architecture

`GithubDownloadService` is a cloneable service object with two collaborators:

- **HTTP client** — a `reqwest::Client` used for GET requests and response-body collection.
- **DMG extractor** — a platform abstraction used only by the macOS all-content extraction path.

Archive parsing is performed in the service with the Rust `zip`, `flate2`, and `tar` libraries, selected through conditional compilation. File persistence and executable permission changes are delegated to the platform binary-writer module.

```mermaid
flowchart TD
    Service["GithubDownloadService"] --> HttpClient["reqwest::Client"]
    Service --> Dmg["Platform DMG extractor"]
    Service --> ConfigModel["DownloadConfiguration"]
    Service --> Zip["ZIP parser on Windows"]
    Service --> Tar["tar.gz parser on non-Windows"]
    Service --> Writer["Platform binary writer"]
    Writer --> Single["Single executable path"]
    Writer --> Folder["Extracted tool folder"]
```

## Construction and State

### `new`

`GithubDownloadService::new` accepts the already configured HTTP client and DMG extractor and stores them in the service. The service does not create network configuration internally, so authentication, proxy behavior, TLS settings, and other HTTP policies must be established by the caller before construction.

The service is otherwise stateless during normal operation. Per-download retry state, including the deadline, delay, and attempt count, is local to `download_with_retry`.

## Configuration Selection

### `find_config_for_current_os`

`find_config_for_current_os` scans a slice of `DownloadConfiguration` values and returns the first configuration for which `matches_current_os()` is true.

The method returns an error when no entry matches. It does not fall back to another operating system, infer an archive format, or modify the supplied configuration. The ordering of the configuration list therefore matters when multiple entries match.

A configuration supplies at least the following values used by this service:

| Field | Use |
| --- | --- |
| `link` | URL passed to the HTTP client. |
| `file_name` | Archive filename used to select the extraction strategy. |
| `target_file_name` | Executable name searched for inside an archive and used as the output filename. |
| `is_folder_extraction()` | Selects complete-folder extraction instead of single-binary extraction. |
| `matches_current_os()` | Determines whether the configuration applies to the running client. |

## Download and Retry Flow

### `download_archive`

`download_archive` performs the public download operation:

1. Logs the configured URL.
2. Calls the bounded retry loop.
3. Adds URL context to a failure.
4. Logs the received byte count.
5. Rejects a response smaller than `MIN_BINARY_SIZE_BYTES`.
6. Returns the response as `bytes::Bytes`.

The size check is intentionally applied before archive parsing. It provides an early rejection for empty, truncated, or clearly invalid responses, but it is not a complete archive or executable validation step.

### `download_with_retry`

The retry loop creates a deadline from `DOWNLOAD_RETRY_BUDGET_SECS`, starts at `DOWNLOAD_RETRY_INITIAL_DELAY_SECS`, and doubles the delay after each retry up to `DOWNLOAD_RETRY_MAX_DELAY_SECS`.

A request is retried when it produces:

- A transport or other error without an HTTP status.
- An HTTP 5xx response.
- HTTP 403 Forbidden.
- HTTP 408 Request Timeout.
- HTTP 429 Too Many Requests.
- A timeout before the retry deadline.

A response with another HTTP status fails immediately. When the remaining budget cannot accommodate the next delay, the last error is returned with the number of attempts in its context. The timeout for an individual attempt is also bounded by the same overall deadline, preventing a slow request from extending the retry window.

```mermaid
flowchart TD
    Start["Start download"] --> Attempt["Send HTTP GET"]
    Attempt --> Success{{"Request succeeds?"}}
    Success -->|"Yes"| Bytes["Read response bytes"]
    Success -->|"No"| Status{{"Retryable error or status?"}}
    Status -->|"No"| Fail["Return error"]
    Status -->|"Yes"| Budget{{"Budget allows another delay?"}}
    Budget -->|"No"| Fail
    Budget -->|"Yes"| Sleep["Sleep with exponential backoff"]
    Sleep --> Attempt
    Bytes --> Size{{"Large enough?"}}
    Size -->|"No"| Fail
    Size -->|"Yes"| Ready["Archive bytes ready"]
```

### `download`

`download` is the single-attempt transport primitive. It sends a GET request with the stored `reqwest::Client`, converts non-success HTTP statuses into errors with `error_for_status`, reads the response body into `Bytes`, and adds context for request-send or body-read failures.

## Single-Binary Extraction

### `download_and_extract`

`download_and_extract` downloads an archive and returns the selected executable as `Bytes`. It chooses the archive reader from `file_name`:

| Filename suffix | Platform behavior | Extraction behavior |
| --- | --- | --- |
| `.zip` | Windows | Searches archive entries case-insensitively for a name ending in `target_file_name`. |
| `.tar.gz` or `.tgz` | Non-Windows | Searches entries by case-insensitive basename and ignores macOS metadata files whose basename starts with `._`. |
| Any other suffix | All platforms | Returns an unsupported-format error. |

After extraction, the returned executable must be at least `MIN_BINARY_SIZE_BYTES`. The method does not write to disk; callers choose the destination and persistence policy.

### Windows ZIP extraction

The Windows implementation constructs a `ZipArchive`, iterates through entries, and copies the first matching entry into memory. Matching is case-insensitive and uses an `ends_with` comparison, which allows an executable nested below an archive directory to be found.

ZIP extraction is not supported on non-Windows builds through this path. The non-Windows implementation returns an explicit error directing callers toward tar-gzip artifacts.

### Non-Windows tar-gzip extraction

The non-Windows implementation wraps the downloaded bytes in a `GzDecoder`, reads a tar archive, and compares each entry's basename with `target_file_name` without regard to case. It copies the matched entry into memory and reports an error if no matching entry exists.

This path extracts only the requested file. It does not recreate the archive's directory tree or apply archive file permissions because the result is returned as executable bytes for the binary-writer layer.

## Complete-Archive Extraction

### `download_and_extract_all`

`download_and_extract_all` is the folder-installation path. On macOS it downloads the archive and passes it to `extract_archive`. On non-macOS builds it returns an error stating that complete archive extraction is supported only on macOS.

### `extract_archive`

On macOS, `extract_archive` supports:

- `.tar.gz` and `.tgz`, extracted into the target directory by the service's tar extractor.
- `.dmg`, delegated to the injected DMG extractor. The first path component of `target_file_name` is passed as an optional source path to help select the content to extract.

Other formats return an explicit unsupported-format error. Successful extraction is logged with the target directory.

### macOS tar-gzip extraction and path safety

The complete tar-gzip path iterates over every archive entry and recreates directories and files beneath the requested target directory. It copies file contents, attempts to preserve the entry's Unix mode, and rejects an empty archive.

Before joining an archive path to the destination, `safe_join` validates every path component. Only normal components and the current-directory component are accepted. Absolute paths, parent-directory components, and other unsafe components are rejected. This prevents an archive entry from escaping the target directory through path replacement or traversal.

```mermaid
flowchart TD
    Archive["Downloaded archive"] --> Format{{"macOS format?"}}
    Format -->|"tar.gz or tgz"| Entries["Iterate tar entries"]
    Format -->|"dmg"| Extractor["Injected DMG extractor"]
    Format -->|"Other"| Unsupported["Return unsupported-format error"]
    Entries --> Safe{{"Path components safe?"}}
    Safe -->|"No"| Reject["Reject archive"]
    Safe -->|"Yes"| Type{{"Directory entry?"}}
    Type -->|"Yes"| MakeDir["Create directory"]
    Type -->|"No"| Write["Create file and copy bytes"]
    MakeDir --> More{{"More entries?"}}
    Write --> Permissions["Attempt to preserve Unix mode"]
    Permissions --> More
    More -->|"Yes"| Entries
    More -->|"No"| Complete["Extraction complete"]
    Extractor --> Complete
```

## Persistence and Installation Handoff

### `download_and_save`

`download_and_save` chooses between two installation modes:

- **Folder extraction** — builds the expected executable path under `tool_folder_path`, calls `download_and_extract_all`, applies executable permissions through `binary_writer::set_executable_permissions`, warns if the expected executable is absent, and returns `Some(target_file_name)`.
- **Single binary** — calls `download_and_extract`, writes the bytes through `binary_writer::write_executable` at `default_agent_path`, and returns `None`.

The return value distinguishes the modes rather than reporting a second path for the single-binary case. The caller already knows `default_agent_path` for that branch.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Github Download Service
    participant Writer as Binary Writer
    participant Disk
    Caller->>Service: download_and_save(config, folder, default path)
    alt folder extraction
        Service->>Service: download_and_extract_all
        Service->>Writer: set_executable_permissions
        Writer->>Disk: update extracted executable permissions
        Service-->>Caller: Some target filename
    else single binary
        Service->>Service: download_and_extract
        Service->>Writer: write_executable(bytes, default path)
        Writer->>Disk: atomically write executable
        Service-->>Caller: None
    end
```

## Platform Matrix

| Capability | Windows | macOS | Other non-Windows platforms |
| --- | --- | --- | --- |
| Single-file ZIP extraction | Supported | Returns unsupported-format-path error | Returns unsupported-format-path error |
| Single-file tar-gzip extraction | Returns unsupported-format-path error | Supported | Supported |
| Complete tar-gzip extraction | Not available through `download_and_extract_all` | Supported | Not available through `download_and_extract_all` |
| DMG extraction | Not available | Supported through injected DMG extractor | Not available |
| Executable writing | Delegated to platform binary writer | Delegated to platform binary writer | Delegated to platform binary writer |

The archive suffix in each `DownloadConfiguration` must agree with the target platform and the selected operation. A valid URL alone is not sufficient if the archive format is unsupported by the compiled client.

## Error Handling

Errors are returned as `anyhow::Result` values and are enriched with operation-specific context. Important failure cases include:

- No configuration matches the current operating system.
- The HTTP request cannot be sent or its body cannot be read.
- The response has a non-retryable HTTP status.
- The retry budget expires or no further delay fits within the deadline.
- The downloaded archive is smaller than the minimum binary threshold.
- The archive format is not supported by the current operation or platform.
- The archive cannot be parsed.
- The requested executable is absent.
- A macOS archive contains an unsafe path.
- A destination directory or file cannot be created or written.
- The extracted executable is smaller than the minimum binary threshold.

Callers should preserve the returned context when reporting installation failures because it identifies whether the failure occurred during retrieval, parsing, extraction, validation, or persistence.

## Security and Integrity Considerations

The service includes several defensive checks:

- It uses `error_for_status` so error responses are not treated as artifact bytes.
- It applies a bounded retry deadline rather than retrying indefinitely.
- It rejects unexpectedly small downloads and extracted binaries.
- It limits single-file extraction to the configured target name.
- It rejects unsafe paths during macOS complete tar extraction.
- It does not execute downloaded bytes itself; execution is handled by other client components after persistence.

The minimum-size check is a coarse sanity check, not cryptographic verification. The code shown does not verify a checksum, signature, or release provenance. Any stronger authenticity policy must be supplied by the configuration or a higher-level installation workflow.

## Observability

The service emits informational logs for download attempts, successful attempts, byte counts, selected archive formats, matched entries, extracted entries, and completed extraction. Retryable failures are logged as warnings with the attempt number, delay, and error details. A missing expected executable after folder extraction also produces a warning rather than an immediate error from `download_and_save`.

These logs are useful for distinguishing transport problems from archive-layout problems and filesystem failures. The service itself does not expose metrics or publish status messages.

## Operational Guidance

When adding or changing a download configuration:

1. Provide an OS-matching entry and confirm that list ordering is intentional.
2. Use `.zip` for the Windows single-file path and `.tar.gz` or `.tgz` for non-Windows single-file extraction.
3. Use the folder-extraction mode only where the compiled platform supports complete extraction.
4. Ensure `target_file_name` matches the archive entry basename, except that Windows ZIP matching permits a case-insensitive suffix match.
5. Keep the archive layout stable so the expected executable can be located.
6. Treat the retry constants as a single bounded policy: initial delay, maximum delay, and total budget must be tuned together.
7. Preserve the service's path-safety checks when extending complete-archive extraction.

## Public API Summary

| Component | Role |
| --- | --- |
| `GithubDownloadService` | Cloneable service containing HTTP and DMG extraction dependencies. |
| `new` | Constructs the service from an HTTP client and platform DMG extractor. |
| `find_config_for_current_os` | Selects the first OS-compatible download configuration. |
| `download_archive` | Downloads and validates archive size. |
| `download_and_extract` | Downloads one archive and returns the selected executable bytes. |
| `download_and_save` | Installs either a single executable or a complete extracted folder. |
| `download_and_extract_all` | Downloads and extracts all archive contents on macOS. |
| `extract_archive` | Extracts macOS tar-gzip or DMG content into a target directory. |
| `download_archive` | Performs the public archive retrieval operation; its retry helper remains internal. |

## Source and Ownership

The documented implementation is defined in `github_download_service.rs` in the OpenFrame OSS Library. This repository runs the service through its OpenFrame client dependency; changes to the implementation should therefore be reviewed against the upstream library version consumed by the client.

Source: [Github Download Service implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/github_download_service.rs)
