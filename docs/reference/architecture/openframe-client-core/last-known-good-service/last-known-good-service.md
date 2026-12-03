# Last Known Good Service

The Last Known Good Service preserves a verified OpenFrame client binary so the updater can recover from an unsuccessful update. It maintains a version anchor, a filesystem reserve copy of the currently running executable, an atomic boot marker, and bounded updater transcripts.

The service is implemented by the `openframe_agent_lib` artifact from OpenFrame OSS Library and runs as part of the OpenFrame client. In this repository, the artifact is consumed at version `v0.0.5` through the Cargo dependency graph.

Implementation source: [last_known_good_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/last_known_good_service.rs).

## Purpose and Responsibilities

The Last Known Good Service provides five closely related responsibilities:

1. **Reserve a verified executable** by copying the currently running binary to a sibling `.lkg` path.
2. **Persist the verified version** in `last_known_good.json`.
3. **Rebuild missing state conservatively** through `seed_if_missing`.
4. **Record a successful boot** in `boot.marker`.
5. **Create and prune updater transcripts** in the client logs directory.

The service does not decide whether an update is safe, perform the executable swap, or interpret updater output. Instead, it supplies durable state and paths for the update and recovery workflows.

## Architecture Overview

The service is constructed around a `DirectoryManager`. The directory manager supplies the secured directory and logs directory, while the service derives the executable and reserve paths from the process environment.

```mermaid
flowchart LR
    DirectoryManager["Directory Manager"] --> LastKnownGoodService["Last Known Good Service"]
    LastKnownGoodService --> Anchor["last_known_good.json"]
    LastKnownGoodService --> Reserve["Running executable.lkg"]
    LastKnownGoodService --> Marker["boot.marker"]
    LastKnownGoodService --> Transcripts["Updater transcripts"]
    LastKnownGoodService --> Running["Current executable"]
```

### Runtime Inputs and Outputs

| Item | Role | Access pattern |
| --- | --- | --- |
| `DirectoryManager` | Supplies secured and log directories and ensures they exist | Constructor input |
| Current executable | Source for the reserve copy | Resolved with `std::env::current_exe()` |
| `last_known_good.json` | Stores the promoted version | Read through quarantine-aware JSON loading and written atomically |
| `.lkg` reserve | Recovery copy of the promoted executable | Created through temporary copy, flush, and rename |
| `boot.marker` | Records the binary version that completed boot | Written through temporary file and rename |
| `updater-<version>-<timestamp>.log` | Captures an updater attempt | Created by path generation and managed by pruning |

## State and File Layout

The constructor derives the following paths:

- `secured_dir/last_known_good.json` — JSON object containing a single `version` field.
- `secured_dir/boot.marker` — text marker containing the compile-time `OPENFRAME_VERSION`.
- `<current executable>.lkg` — reserve copy used as the last-known-good executable.
- `logs_dir/updater-<target version>-<UTC timestamp>.log` — updater transcript path.

The exact filesystem locations are delegated to `DirectoryManager`; this service only appends the service-specific names.

```mermaid
flowchart TD
    Secured["Secured directory"] --> Anchor["last_known_good.json"]
    Secured --> Boot["boot.marker"]
    Executable["Current executable"] --> Reserve["Executable with .lkg suffix"]
    Logs["Logs directory"] --> Transcript["updater-version-timestamp.log"]
```

The persisted anchor has the following logical shape:

```json
{
  "version": "1.2.3"
}
```

The anchor and reserve are intentionally separate. The JSON file identifies the version believed to be recoverable, while the `.lkg` file contains the corresponding executable bytes. `promote` updates both as one logical promotion operation, although each filesystem operation has its own error boundary.

## Lifecycle

### Construction

`new` performs the following initialization steps:

1. Derives the anchor and boot-marker paths from the secured directory.
2. Captures the logs directory.
3. Ensures the required secured directory exists.
4. Resolves the current executable path.
5. Derives the reserve path by appending `.lkg` to the executable path.
6. Returns a service containing these paths.

Construction fails if directory preparation or executable-path discovery fails.

### Loading the Anchor

`load` reads `last_known_good.json` with `read_json_or_quarantine`. A missing file is not treated as an error and returns `None`. If the JSON is malformed, the filesystem helper can quarantine the corrupt file, and the resulting error is returned to the caller.

This behavior separates normal first-run initialization from damaged persisted state:

```mermaid
flowchart TD
    Load["Load anchor"] --> Read["Read JSON or quarantine"]
    Read --> Missing{{"File missing?"}}
    Missing -->|"Yes"| Empty["Return no version"]
    Missing -->|"No"| Parsed{{"JSON parsed?"}}
    Parsed -->|"Yes"| Version["Return stored version"]
    Parsed -->|"No"| Error["Return read or quarantine error"]
```

### Promotion

`promote(version)` establishes the current running binary as the recovery candidate:

1. Copy the running executable to a temporary reserve path.
2. Flush the temporary reserve to disk with `sync_all`.
3. Rename the temporary file to the final `.lkg` path.
4. Serialize the target version as pretty JSON.
5. Atomically write the JSON anchor.
6. Log the promoted version and reserve path.

The temporary-copy and flush sequence protects against a power loss that could otherwise leave a renamed but incomplete reserve. The atomic JSON write prevents readers from observing a partially written anchor.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as Last Known Good Service
    participant Disk
    Caller->>Service: promote(version)
    Service->>Disk: Copy executable to temporary reserve
    Service->>Disk: Flush temporary reserve
    Service->>Disk: Rename temporary reserve to .lkg
    Service->>Disk: Atomically write version anchor
    Disk-->>Service: Success or error
    Service-->>Caller: Result
```

If copying, flushing, renaming, serialization, or anchor writing fails, `promote` returns an error. The service does not silently claim a promotion succeeded.

### Seeding Missing State

`seed_if_missing` uses the compile-time `OPENFRAME_VERSION` as the running version and evaluates the anchor and reserve together.

| Anchor | Reserve | Running version | Action |
| --- | --- | --- | --- |
| Missing | Any | Any | Promote the running binary and version |
| Present | Present | Any | Keep existing last-known-good state |
| Present | Missing | Same as anchor | Rebuild the reserve from the running binary |
| Present | Missing | Different from anchor | Leave reserve unset and wait for a verified update to rebuild it |

If loading the anchor fails, the service logs a warning and treats the anchor as missing for seeding purposes. This allows initialization to proceed while ensuring a new anchor and reserve are created from the running binary.

The mismatched-version case is deliberately conservative. The service does not overwrite a missing reserve with a binary whose version differs from the persisted anchor, because that would weaken rollback guarantees.

```mermaid
flowchart TD
    Seed["Seed if missing"] --> Load["Load anchor"]
    Load --> AnchorState{{"Anchor available?"}}
    AnchorState -->|"No"| PromoteRunning["Promote running binary"]
    AnchorState -->|"Yes"| ReserveState{{"Reserve exists?"}}
    ReserveState -->|"Yes"| Keep["Keep existing state"]
    ReserveState -->|"No"| VersionState{{"Running version matches anchor?"}}
    VersionState -->|"Yes"| Rebuild["Rebuild reserve by promotion"]
    VersionState -->|"No"| Degrade["Leave reserve unset"]
```

### Boot Marker

`write_boot_marker` writes the compile-time `OPENFRAME_VERSION` to a temporary marker and renames it into place. The temporary file prevents readers from observing a partially written marker. The marker is separate from the last-known-good anchor: it records the version that booted, whereas the anchor identifies the version currently reserved for recovery.

### Transcript Management

`new_transcript_path(target_version)` creates a path in the logs directory using the target version and the current UTC timestamp:

```text
updater-<target-version>-<YYYYMMDDHHMMSS>.log
```

`prune_transcripts(keep)` scans only files whose names start with `updater-` and end with `.log`. It reads modification times, sorts transcripts newest first, and removes every transcript after the requested retention count. The method is best effort: inability to read the directory or remove an individual file is logged as a warning rather than returned as a service error.

## Update and Recovery Flow

The service participates in an update lifecycle driven by other client services. The flow below describes the responsibilities visible from this module without assigning update-swap behavior to the service itself.

```mermaid
flowchart TD
    Start["Client starts"] --> Construct["Construct service"]
    Construct --> Seed["Seed missing state"]
    Seed --> Running["Run current binary"]
    Running --> Boot["Write boot marker"]
    Boot --> Update["Update workflow selects candidate"]
    Update --> Promote["Promote verified running binary"]
    Promote --> Anchor["Persist anchor and reserve"]
    Update --> Failure["Update or boot failure"]
    Failure --> Recovery["Recovery workflow can use reserve path"]
```

A promotion is therefore a trust boundary: the caller should invoke it only after the running binary has been verified as the desired last-known-good version. The service itself records the supplied version and the bytes of the currently running executable; it does not independently validate that the string matches the executable.

## Component Reference

### `LastKnownGoodService`

The primary service object. It owns the derived paths and exposes asynchronous operations for reading, promotion, seeding, and marker writing, plus synchronous helpers for path access and transcript naming.

### `new`

Builds the service from a `DirectoryManager`, ensures the secured directory exists, resolves the current executable, and derives the reserve path.

### `load`

Loads the optional persisted version. Missing state returns `None`; valid state returns the stored version; read or quarantine failures return an error.

### `promote`

Copies the current executable into the reserve, flushes and installs that reserve, then atomically persists the supplied version anchor.

### `seed_if_missing`

Initializes or repairs missing last-known-good state using `OPENFRAME_VERSION`, while refusing to overwrite a missing reserve when the running version disagrees with the existing anchor.

### `reserve_path` and `boot_marker_path`

Expose the derived filesystem paths for update and startup workflows without duplicating path construction logic.

### `write_boot_marker`

Atomically replaces the boot marker with the compile-time client version.

### `new_transcript_path`

Returns a timestamped updater transcript path for a target version.

### `prune_transcripts`

Performs best-effort retention cleanup for updater transcript files, keeping the newest requested number.

## Error Handling and Durability

The implementation uses several complementary safeguards:

- **Contextual errors:** filesystem and serialization failures are wrapped with operation-specific context.
- **Quarantine-aware reads:** malformed JSON is handled through the shared JSON utility rather than being treated as a valid anchor.
- **Atomic anchor writes:** the version file is replaced atomically.
- **Temporary reserve plus flush:** executable bytes are copied, flushed, and then renamed into place.
- **Temporary boot marker plus rename:** marker replacement avoids partial content.
- **Conservative seeding:** a version mismatch does not silently create a potentially incorrect reserve.
- **Best-effort transcript cleanup:** operational logging is not blocked by retention failures.

There is no transaction spanning the reserve installation and anchor write. If the reserve is installed but the anchor write fails, a later startup can inspect the resulting files and the caller receives the original error. This makes caller-side error handling and subsequent seeding important parts of the overall update design.

## Operational Considerations

- The secured directory must be writable by the client process during construction and promotion.
- The running executable must be readable, and the executable directory must permit creation and rename of the `.lkg` and temporary reserve files.
- The logs directory must be readable for pruning and writable by the caller that creates transcript files.
- Version values should be supplied consistently with the binary being promoted because the service does not compare the supplied string with embedded executable metadata.
- A missing reserve with a different running version is an intentional degraded state, not an automatic repair condition.
- Transcript retention is count-based and uses filesystem modification time, not the timestamp embedded in the filename.

## Testing Scope

The source file declares a companion test module at `last_known_good_service_tests.rs`. The listed implementation surface implies that tests should cover path derivation, missing and valid anchors, promotion ordering, reserve reconstruction, version mismatch protection, atomic boot-marker replacement, transcript naming, and transcript pruning. The available component listing does not include the companion test implementations, so this document does not claim specific test cases or fixtures.

## Dependency Boundary

The Last Known Good Service depends directly on these local client-library abstractions:

- `DirectoryManager` for secured and log directories.
- `atomic_write` for durable anchor replacement.
- `read_json_or_quarantine` and `JsonFile` for tolerant persisted-state loading.

It uses standard filesystem operations for copying, flushing, renaming, listing, metadata inspection, and removal. It also uses `chrono` for UTC transcript timestamps, `serde` and `serde_json` for the anchor representation, `anyhow` for contextual errors, and `tracing` for diagnostics.

The implementation is supplied by OpenFrame OSS Library rather than defined in this repository. The consumed library artifact is `openframe_agent_lib`, pinned by the repository ecosystem metadata to version `v0.0.5`.
