# Services Github Download

## Overview

The Services Github Download module is the OpenFrame client’s archive download and extraction service. It retrieves platform-specific agent or tool artifacts over HTTP, applies bounded retry behavior, validates minimum payload sizes, extracts the requested executable, and either returns the bytes or persists the result to an installation path.

The module is implemented by `GithubDownloadService` in the upstream OpenFrame OSS Library source file [github_download_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/github_download_service.rs). This repository runs that library code through its OpenFrame clients.

The service is deliberately platform-aware:

- Windows accepts ZIP archives for single-file extraction.
- Linux and other non-Windows targets accept `tar.gz` and `tgz` archives for single-file extraction.
- macOS additionally supports extracting complete `tar.gz` or DMG contents into a tool directory.
- The service writes executable files through the platform binary-writer abstraction rather than directly managing single-binary installation details.

## Responsibilities

The module coordinates the following responsibilities:

1. Select a `DownloadConfiguration` that matches the current operating system.
2. Download an archive with a time-bounded, exponential-backoff retry policy.
3. Reject responses and extracted binaries that are smaller than the configured minimum binary size.
4. Extract a named executable from a platform-compatible archive.
5. Extract complete macOS archive contents when a folder-based installation is requested.
6. Write a single executable to the caller-provided path or prepare a folder-based installation.
7. Preserve useful operational context through structured informational and warning logs.

It does not define the download configuration model. That model is supplied by the client’s download-configuration model layer and provides the archive URL, archive filename, target filename, operating-system matching, and folder-extraction decision.

## Architecture Overview

`GithubDownloadService` is a small orchestration layer around four categories of collaborators: configuration, HTTP transport, archive readers, and platform installation helpers.

```mermaid
flowchart TD
    Configuration["DownloadConfiguration"] --> Service["GithubDownloadService"]
    HttpClient["reqwest HTTP Client"] --> Service
    DmgExtractor["macOS DMG Extractor"] --> Service
    Service --> Retry["Bounded Download Retry"]
    Retry --> Archive["Downloaded Archive Bytes"]
    Archive --> SingleExtract["Single Binary Extraction"]
    Archive --> FolderExtract["macOS Folder Extraction"]
    SingleExtract --> BinaryWriter["Platform Binary Writer"]
    FolderExtract --> ToolDirectory["Tool Folder"]
    BinaryWriter --> Executable["Default Agent Path"]
```

### Runtime Boundary

The module belongs to the Rust OpenFrame client library consumed by this repository’s client services. Its runtime boundary begins after another client service has assembled a `DownloadConfiguration` and ends when an executable is returned in memory, written to the default agent path, or extracted into a tool folder.

The service does not publish an HTTP endpoint and does not persist download metadata itself. Callers decide where the resulting executable or extracted directory participates in the broader installation and update workflow.

## Core Components

### GithubDownloadService

`GithubDownloadService` owns the HTTP client and the macOS DMG extractor. Its constructor, `new`, receives both dependencies, making network access and DMG handling replaceable at the service boundary.

The service exposes the main operations:

- `find_config_for_current_os` selects the first configuration whose `matches_current_os` predicate succeeds.
- `download_archive` downloads an archive and validates its size.
- `download_and_extract` downloads an archive and returns the requested executable as `Bytes`.
- `download_and_save` chooses between single-binary installation and folder extraction.
- `download_and_extract_all` downloads and expands all archive contents on macOS.
- `extract_archive` dispatches macOS extraction by archive type.

The lower-level `download`, `download_with_retry`, archive-specific extraction functions, and macOS full-archive helper implement the internal stages of those operations.

### Download Configuration

A `DownloadConfiguration` supplies the inputs used by the service:

- `link`: the remote archive URL.
- `file_name`: the archive filename used for format dispatch.
- `target_file_name`: the executable or archive entry to locate.
- `matches_current_os()`: the platform-selection predicate.
- `is_folder_extraction()`: the installation-mode predicate.

Format dispatch is filename-based. The service recognizes `.zip`, `.tar.gz`, `.tgz`, and, for macOS full extraction, `.dmg`.

### HTTP Download Pipeline

The HTTP client issues a GET request, requires a successful response status through `error_for_status`, and reads the response body into `Bytes`. The download is held in memory before extraction.

`download_archive` adds an early size check. This catches empty, truncated, or obviously invalid responses before archive parsing begins. `download_and_extract` repeats the same defensive principle after extraction by validating the resulting executable size.

### Archive Extraction

Single-file extraction searches the archive for the configured target filename:

- ZIP extraction is compiled for Windows and compares archive names case-insensitively using a suffix match.
- `tar.gz` and `tgz` extraction is compiled for non-Windows targets and compares the entry basename case-insensitively.
- macOS tar extraction skips Apple metadata entries whose basename starts with `._`.
- Unsupported combinations return explicit errors rather than attempting a best-effort parser.

For macOS folder extraction, the service processes every tar entry or delegates DMG extraction to the injected `DmgExtractor`. Tar paths are checked by `safe_join` before writing, so absolute paths, parent traversal, and other non-normal path components are rejected.

## Data Flow

The normal single-binary path follows this sequence:

```mermaid
sequenceDiagram
    participant Caller
    participant Service as GithubDownloadService
    participant Config as DownloadConfiguration
    participant HTTP as HTTP Client
    participant Archive as Archive Reader
    participant Writer as Binary Writer

    Caller->>Service: download_and_save(config, folder, default path)
    Service->>Config: is_folder_extraction()
    Config-->>Service: false
    Service->>Service: download_and_extract(config)
    Service->>HTTP: GET config.link
    HTTP-->>Service: archive bytes or error
    Service->>Service: Validate archive size
    Service->>Archive: Extract config.target_file_name
    Archive-->>Service: executable bytes or error
    Service->>Service: Validate executable size
    Service->>Writer: write_executable(bytes, default path)
    Writer-->>Service: installation result
    Service-->>Caller: None or error
```

The folder-based path changes the final stages:

```mermaid
flowchart LR
    Select["Select OS Configuration"] --> Download["Download Archive"]
    Download --> Validate["Validate Archive Size"]
    Validate --> Extract["Extract All Contents"]
    Extract --> Permissions["Set Executable Permissions"]
    Permissions --> Check["Check Expected Executable"]
    Check --> Result["Return Target Filename"]
```

## Download Retry Behavior

`download_with_retry` uses a single overall deadline rather than an unlimited attempt count. Each attempt is wrapped in a timeout bounded by the remaining retry budget.

The retry policy is:

- Retry transport failures and failures without an HTTP status.
- Retry server-side HTTP errors in the 5xx range.
- Retry HTTP 403, 408, and 429 responses.
- Fail immediately for other HTTP statuses.
- Wait using an exponentially growing delay, capped by the configured maximum delay.
- Stop when the retry budget expires or the next delay would pass the deadline.

This behavior prevents a transient GitHub or network failure from immediately aborting installation while ensuring that a permanently invalid response does not consume an unbounded amount of time.

```mermaid
stateDiagram-v2
    [*] --> Attempt
    Attempt --> Success: response and bytes succeed
    Attempt --> InspectError: request fails or times out
    InspectError --> FailFast: non-retryable HTTP status
    InspectError --> Wait: transport, 5xx, 403, 408, or 429
    Wait --> Attempt: budget remains
    Wait --> Exhausted: next delay reaches deadline
    Success --> [*]
    FailFast --> [*]
    Exhausted --> [*]
```

## Platform Behavior

### Windows

Windows uses ZIP archives for single-file extraction. The extractor scans all entries and returns the first entry whose path, compared case-insensitively, ends with the configured target filename. `tar.gz` extraction is explicitly rejected on Windows.

When `download_and_save` handles a non-folder configuration, the extracted bytes are passed to `binary_writer::write_executable`. Folder extraction is not available through the non-macOS full-extraction path.

### Linux and Other Non-Windows Targets

Non-Windows targets use `tar.gz` or `tgz` archives for single-file extraction. The extractor compares the basename of each entry with the target filename and returns the matching bytes. ZIP extraction is explicitly rejected on these platforms.

### macOS

macOS supports the non-Windows single-file tar path and also supports full extraction for folder-based installations. `extract_archive` dispatches as follows:

- `.tar.gz` and `.tgz`: extract all entries into the target directory.
- `.dmg`: delegate to the injected DMG extractor, optionally passing the first component of the target filename as a source path.
- Any other extension: return an unsupported-format error.

The tar full-extraction path creates directories as needed, writes regular entries, attempts to preserve archive permission bits, and rejects an archive that contains no entries.

## Installation Modes

`download_and_save` is the public installation decision point.

### Single Binary Mode

For a configuration where `is_folder_extraction()` is false:

1. Download and validate the archive.
2. Extract the configured executable.
3. Validate the extracted size.
4. Write the executable through `binary_writer::write_executable`.
5. Return `None`, indicating that the caller supplied a single default path rather than a folder-relative executable name.

### Folder Extraction Mode

For a folder-based configuration:

1. Build the expected executable path by joining the tool folder and target filename.
2. Download and extract all archive contents.
3. Apply executable permissions to the expected file.
4. Warn if the expected executable does not exist after extraction.
5. Return the target filename as `Some(String)`.

The method does not silently convert a folder installation into a single-file installation. The selected configuration controls the installation contract.

## Validation and Safety

The module applies several defensive checks:

- Archive responses smaller than `MIN_BINARY_SIZE_BYTES` are rejected.
- Extracted binaries smaller than `MIN_BINARY_SIZE_BYTES` are rejected.
- Unknown archive extensions return errors.
- Platform-incompatible archive formats return errors.
- Missing target entries return errors.
- On macOS full tar extraction, unsafe archive paths are rejected before filesystem writes.
- Empty full-extraction archives return errors.
- The expected folder executable is checked after extraction and produces a warning when absent.

The minimum-size checks are integrity heuristics, not cryptographic authenticity verification. The service relies on the configured URL, the HTTP client, and the surrounding update or installation workflow for any additional source authentication or version policy.

## Error Handling and Observability

The service uses `anyhow::Result` with contextual error messages. Errors identify the failed stage, such as downloading a particular URL, reading an archive entry, extracting a format, creating a destination file, or writing the executable.

Tracing logs provide visibility into:

- Download attempts and successful attempt numbers.
- Retry delays and failure details.
- Downloaded and extracted byte counts.
- Selected archive formats.
- Archive entries inspected and matched.
- macOS extraction destinations and entry counts.
- Missing expected executables after folder extraction.

This makes the service suitable for diagnosing installation failures without exposing a separate diagnostics API.

## Operational Sequence

The complete lifecycle can be summarized as follows:

```mermaid
flowchart TD
    Input["Candidate Download Configurations"] --> Match["find_config_for_current_os"]
    Match --> Mode{{"Folder Extraction?"}}
    Mode -->|"No"| Single["download_and_extract"]
    Single --> ArchiveCheck["Check Archive Size"]
    ArchiveCheck --> Format["Dispatch ZIP or tar.gz"]
    Format --> BinaryCheck["Check Binary Size"]
    BinaryCheck --> Write["Write Executable"]
    Mode -->|"Yes"| Folder["download_and_extract_all"]
    Folder --> FullCheck["Check Archive Size"]
    FullCheck --> MacFormat["Dispatch macOS tar.gz or DMG"]
    MacFormat --> Permissions["Set Executable Permissions"]
    Permissions --> Verify["Verify Expected Path"]
    Write --> Complete["Installation Result"]
    Verify --> Complete
```

## Integration Points

The module’s direct integration points are intentionally narrow:

| Integration point | Role |
| --- | --- |
| `DownloadConfiguration` | Describes the artifact and selects the platform and installation mode. |
| `reqwest::Client` | Performs HTTP GET requests and exposes response status and body bytes. |
| `binary_writer` | Persists a single executable and applies executable permissions. |
| `DmgExtractor` | Extracts macOS DMG contents when folder installation is selected. |
| Retry constants | Define the total retry budget, initial delay, maximum delay, and minimum binary size. |

The service is therefore reusable by client installation and update flows without embedding policy about which tool is being installed. Tool identity, version selection, and destination ownership remain responsibilities of the callers and adjacent client services.

## Limitations and Extension Points

- Downloaded archives and extracted binaries are held in memory, so very large artifacts can increase client memory pressure.
- Format selection depends on the configured filename extension rather than archive content sniffing.
- Single-file extraction returns the first matching entry and does not verify a checksum in this service.
- ZIP extraction is Windows-only, while complete archive extraction is macOS-only in the current implementation.
- The DMG path is available only on macOS and depends on the injected platform extractor.
- The retry policy is fixed by configuration constants and does not expose per-call overrides.

Potential changes should preserve the platform-specific compilation boundaries, the minimum-size checks, and the macOS archive path validation. Any new archive format should define both its supported platforms and its safe extraction behavior before being added to filename dispatch.

## Component Reference

| Component | Purpose |
| --- | --- |
| `GithubDownloadService::new` | Construct the service with HTTP and DMG extraction dependencies. |
| `find_config_for_current_os` | Select a configuration compatible with the current operating system. |
| `download_archive` | Download an archive with retry and validate its size. |
| `download_and_extract` | Download an archive and return one executable’s bytes. |
| `download_and_save` | Choose single-binary or folder-based persistence. |
| `download_and_extract_all` | Download and fully extract a macOS archive. |
| `extract_archive` | Dispatch macOS tar or DMG extraction. |
| `download_with_retry` | Apply deadline-based retry and exponential backoff. |
| `download` | Perform one HTTP request and read response bytes. |
| `extract_from_zip` | Extract one executable from a Windows ZIP archive. |
| `extract_from_tar_gz` | Extract one executable from a non-Windows tar archive. |
| `extract_all_from_tar_gz` | Extract all macOS tar entries safely into a directory. |
