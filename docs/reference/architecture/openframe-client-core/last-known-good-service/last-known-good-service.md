# Last Known Good Service

The Last Known Good Service provides durable rollback protection for the OpenFrame client. It records the version of a client binary that has been accepted as bootable, stores a reserve copy of the currently running executable, writes an atomic boot marker, and manages updater transcripts.

The implementation is provided by the `openframe_agent_lib` artifact in the OpenFrame OSS Library and runs as part of the OpenFrame client. Source: [last_known_good_service.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/last_known_good_service.rs).

## Purpose and Responsibilities

The Last Known Good Service coordinates three forms of local update state:

- **Last-known-good anchor**: JSON containing the accepted client version.
- **Reserve executable**: A copy of the currently running executable, stored beside that executable with the `.lkg` suffix.
- **Boot marker**: A temporary, atomically renamed marker containing the build version that successfully reached the marker-writing stage.

It also creates timestamped updater transcript paths and removes older updater logs according to a caller-provided retention count.

The service does not perform the update itself, decide whether a version is semantically safe, or launch a rollback. Instead, it supplies durable state and paths to the update and recovery flows that use them.

## Architecture Overview

```mermaid
flowchart LR
    DirectoryManager["Directory Manager"] --> LastKnownGoodService["Last Known Good Service"]
    LastKnownGoodService --> Anchor["last_known_good.json"]
    LastKnownGoodService --> Reserve["Running executable.lkg"]
    LastKnownGoodService --> Marker["boot.marker"]
    LastKnownGoodService --> Transcripts["Updater transcripts"]
    LastKnownGoodService --> FsUtilities["Atomic write and JSON quarantine utilities"]
```

### Construction and State

`LastKnownGoodService::new` derives all paths from a `DirectoryManager` and the process executable:

| State | Location or derivation | Role |
| --- | --- | --- |
| Anchor | Secured directory plus `last_known_good.json` | Stores the accepted version as JSON. |
| Boot marker | Secured directory plus `boot.marker` | Records the build version after a successful boot-stage operation. |
| Reserve | Current executable path plus `.lkg` | Stores a recoverable copy of the running binary. |
| Logs | Directory manager's logs directory | Stores updater transcripts. |
| Current executable | Operating system process executable path | Source copied when promoting a version. |

Construction ensures that the secured directory exists before returning the service. It also fails if the current executable path cannot be determined.

## Core Data Model

The persisted anchor is intentionally small:

```rust
#[derive(Debug, Serialize, Deserialize)]
struct LastKnownGood {
    version: String,
}
```

The service itself is cloneable and holds the paths needed for all operations:

```text
anchor_file_path  -> secured directory / last_known_good.json
boot_marker_path  -> secured directory / boot.marker
logs_dir          -> configured logs directory
current_exe       -> executable currently running
reserve_path      -> current executable plus .lkg
```

The anchor and marker are version metadata. The reserve is the binary payload used by a separate recovery or update mechanism.

## Promotion Workflow

`promote(version)` establishes the currently running binary as the last known good version. It performs the operations in this order:

1. Copy the running executable to a temporary reserve path ending in `.lkg.tmp`.
2. Flush the temporary reserve with `sync_all`.
3. Rename the temporary reserve to the final `.lkg` path.
4. Serialize the supplied version to pretty-printed JSON.
5. Atomically write the JSON anchor.
6. Log the accepted version and reserve path.

The temporary copy, flush, and rename sequence prevents a partially written reserve from being mistaken for a valid rollback binary after a crash or power loss. The anchor is written only after the reserve has been installed.

```mermaid
flowchart TD
    Start["Promote version"] --> Copy["Copy running executable to temporary reserve"]
    Copy --> Flush["Flush temporary reserve"]
    Flush --> Install["Rename temporary reserve to .lkg"]
    Install --> Serialize["Serialize accepted version"]
    Serialize --> AnchorWrite["Atomically write anchor JSON"]
    AnchorWrite --> Complete["Promotion complete"]
    Copy --> Failure["Return error"]
    Flush --> Failure
    Install --> Failure
    Serialize --> Failure
    AnchorWrite --> Failure
```

If copying, flushing, renaming, serialization, or writing fails, `promote` returns an error with contextual information. It does not silently claim that the version is good.

## Loading the Anchor

`load()` reads the anchor through `read_json_or_quarantine`. This utility returns a typed JSON-file state, allowing the service to distinguish a missing file from a successfully parsed file while delegating malformed-file quarantine behavior to the shared filesystem layer.

The result is:

- `Some(version)` when the anchor exists and parses successfully.
- `None` when the anchor is missing.
- An error when reading or processing the anchor fails.

A missing anchor is logged at debug level. The method does not create state or infer a version from the running executable.

## Seeding Missing State

`seed_if_missing()` uses the compile-time `OPENFRAME_VERSION` as the running version and reconciles the anchor with the reserve file.

```mermaid
flowchart TD
    Seed["Seed if missing"] --> Load["Load anchor"]
    Load --> HasAnchor{{"Anchor exists?"}}
    HasAnchor -->|"No"| PromoteRunning["Promote running build"]
    HasAnchor -->|"Yes"| HasReserve{{"Reserve exists?"}}
    HasReserve -->|"Yes"| Nothing["Leave state unchanged"]
    HasReserve -->|"No"| SameVersion{{"Running version matches anchor?"}}
    SameVersion -->|"Yes"| Rebuild["Rebuild reserve from running binary"]
    SameVersion -->|"No"| Degraded["Log degraded rollback protection"]
    PromoteRunning --> Done["Complete"]
    Nothing --> Done
    Rebuild --> Done
    Degraded --> Done
```

The cases are:

| Anchor | Reserve | Running version | Behavior |
| --- | --- | --- | --- |
| Missing | Any | Current build | Promote the running binary and create both reserve and anchor. |
| Present | Present | Any | Do nothing because the persisted state is complete. |
| Present | Missing | Matches anchor | Rebuild the reserve from the running binary. |
| Present | Missing | Differs from anchor | Leave the reserve unset and warn that rollback protection is degraded. |

If loading the anchor fails, the method treats it as missing for seeding purposes, logs a warning, and attempts promotion. This makes startup self-healing for unreadable or quarantined anchor state while still surfacing the underlying load problem in logs.

## Boot Marker

`write_boot_marker()` writes `OPENFRAME_VERSION` to a temporary marker path and then renames it to `boot.marker`. The rename makes the visible marker transition atomic from the perspective of readers.

```mermaid
sequenceDiagram
    participant Service as Last Known Good Service
    participant Temp as Temporary marker
    participant Marker as Boot marker
    Service->>Temp: Write build version
    Service->>Marker: Rename temporary marker
    Marker-->>Service: Marker available
```

The method returns an error if either the temporary write or rename fails. The marker path is exposed through `boot_marker_path()` for update or startup coordination code.

A boot marker should be interpreted as a local progress signal, not as a replacement for the last-known-good anchor. The anchor identifies the accepted reserve, while the marker records the version written by the current build at boot-marker time.

## Paths and Accessors

The service exposes two paths without exposing its internal path fields:

- `reserve_path()` returns the final `.lkg` executable path.
- `boot_marker_path()` returns the secured `boot.marker` path.

`new_transcript_path(target_version)` returns a path in the configured logs directory with this naming pattern:

```text
updater-<target-version>-<UTC timestamp>.log
```

The timestamp format is `YYYYMMDDHHMMSS` in UTC. The method only constructs the path; it does not create or open the file.

## Transcript Retention

`prune_transcripts(keep)` scans the configured logs directory and considers only regular directory entries whose names start with `updater-` and end with `.log`.

The service:

1. Reads the logs directory.
2. Collects each matching file's modification time and path.
3. Sorts transcripts newest first.
4. Keeps the newest `keep` entries.
5. Attempts to remove all older entries.

If the directory cannot be read, pruning logs a warning and returns without failing the caller. Individual deletion failures also produce warnings while allowing pruning to continue.

A `keep` value greater than or equal to the number of matching transcripts produces no deletions. The retention policy is based on filesystem modification time, not the timestamp embedded in the filename.

## Failure and Durability Behavior

The service is designed around conservative persistence:

- Reserve data is flushed before its temporary path is renamed into place.
- Anchor JSON is written through the shared atomic-write utility.
- Boot markers are written to a temporary path and then renamed.
- Missing state is recoverable through `seed_if_missing()`.
- A reserve is not rebuilt from a mismatched running version.
- Filesystem failures include path-specific context in returned errors where the operation is expected to fail the caller.
- Best-effort maintenance, such as transcript pruning, logs warnings instead of propagating errors.

These choices separate correctness-critical update state from operational cleanup. Promotion and marker publication fail visibly; transcript retention does not interrupt the client because an old log cannot be removed.

## Integration Boundaries

The Last Known Good Service depends directly on two client subsystems:

- **Directory management**: obtains the secured and logs directories and ensures required directories exist.
- **Filesystem utilities**: provides atomic anchor writes and JSON loading with quarantine handling.

It is intended to be used alongside client update and startup services. Those callers can use the reserve path for recovery, use the anchor version to reason about the accepted binary, write a boot marker after startup progress, and create transcript paths for update diagnostics. The supplied implementation does not define those caller workflows, so their sequencing and rollback policy remain outside this module.

The service is part of the OpenFrame OSS Library's `openframe_agent_lib` artifact, consumed by the OpenFrame OSS Tenant's OpenFrame client at the pinned library release line documented by the repository's dependency metadata.

## Operational Invariants

Maintainers should preserve these invariants when changing the implementation:

1. The final reserve path must never be replaced directly by an incompletely copied executable.
2. The anchor should not be published before the reserve copy is durable and installed.
3. Anchor loading must continue to distinguish missing state from parsed state.
4. A missing reserve must not be rebuilt from a running version that differs from the anchor.
5. Boot-marker publication must remain atomic.
6. Transcript pruning must match only updater transcript files and must retain the newest entries.
7. Path construction must continue to use `DirectoryManager` rather than duplicating platform-specific directory rules.

## Component Reference

| Component | Role |
| --- | --- |
| `LastKnownGoodService` | Owns durable paths and coordinates last-known-good state. |
| `new` | Initializes paths, directories, executable location, and reserve location. |
| `load` | Reads and parses the last-known-good anchor. |
| `promote` | Copies the running binary and publishes its accepted version. |
| `seed_if_missing` | Repairs or initializes missing anchor and reserve state. |
| `reserve_path` | Returns the rollback executable path. |
| `boot_marker_path` | Returns the boot marker path. |
| `write_boot_marker` | Atomically publishes the current build version as a boot marker. |
| `new_transcript_path` | Builds a timestamped updater log path. |
| `prune_transcripts` | Retains the newest configured number of updater logs. |

## Source and Version Context

The implementation documented here comes from the OpenFrame OSS Library source at commit `7a569d782b661df3a80986fb78063b66ec1c244b`. The OpenFrame OSS Tenant consumes the library's client functionality as part of its `openframe-client` service; the service code itself is maintained in the library rather than duplicated in the tenant repository.
