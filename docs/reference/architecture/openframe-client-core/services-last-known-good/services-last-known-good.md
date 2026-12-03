# Services Last Known Good

## Overview

The Services Last Known Good module provides durable rollback protection for the OpenFrame client. It records the version of the currently running executable after that executable is considered usable, preserves a binary reserve that can be used by update and recovery workflows, writes a boot marker for startup validation, and manages updater transcripts.

The module is implemented by `LastKnownGoodService` in the upstream `openframe_agent_lib` Rust client library. In this repository, that library is consumed by the OpenFrame client runtime. The implementation is available in the [upstream source file](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/last_known_good_service.rs).

The service deliberately separates two pieces of state:

- A JSON anchor identifies the version considered last known good.
- A reserved copy of the running executable provides the corresponding recovery binary.

This separation lets startup repair a missing reserve when it is safe to do so, while avoiding an unsafe claim that an unverified binary is suitable for rollback.

## Role in the Client Runtime

The Services Last Known Good module belongs to the `openframe-client-core` service layer and works alongside the client’s update, installation, directory, and filesystem utility components. Its implementation does not communicate with the server directly. Instead, it supplies local durable state that update and startup orchestration can use when deciding whether to retain, promote, or recover a client binary.

The repository consumes the upstream `openframe_agent_lib` artifact at version `v0.0.5`. The module’s runtime boundary is therefore the client process and its local filesystem, rather than an HTTP, NATS, or database endpoint.

```mermaid
flowchart LR
    ClientRuntime["OpenFrame Client Runtime"] --> LastKnownGood["Services Last Known Good"]
    LastKnownGood --> DirectoryManager["Directory Manager"]
    LastKnownGood --> FileUtilities["Filesystem Utilities"]
    LastKnownGood --> LocalState["Secured State and Logs"]
    UpdateWorkflow["Update and Recovery Workflow"] --> LastKnownGood
    LastKnownGood --> Reserve["Executable Reserve"]
```

## Responsibilities

### Durable Version Anchor

`load` reads `last_known_good.json` from the secured directory and returns the stored version when the file is valid. The file is read through `read_json_or_quarantine`, so malformed JSON is handled by the shared filesystem utility rather than being silently interpreted as valid state.

The anchor has a deliberately small schema:

```json
{
  "version": "client-version"
}
```

The implementation treats a missing anchor as an absent value. If the shared reader reports a malformed or quarantined file, the error is returned by `load`; `seed_if_missing` then logs the problem and treats the anchor as missing for recovery-seeding purposes.

### Executable Reserve

`promote` copies the currently running executable to a sibling reserve path formed by appending `.lkg` to the executable path. The copy is first written to a temporary path with a `.lkg.tmp` extension. The temporary file is flushed with `sync_all`, then renamed into place.

This sequence protects against a power loss leaving a named but incomplete reserve. The reserve is only paired with a new version anchor after the binary copy has completed successfully.

### Boot Marker

`write_boot_marker` writes the compile-time `OPENFRAME_VERSION` value to `boot.marker` in the secured directory. It writes to a temporary marker and then renames it into place, preventing readers from observing a partially written marker.

The boot marker records the version that actually reached the marker-writing stage of startup. It is distinct from the last-known-good anchor: the anchor describes the selected recovery baseline, while the marker describes a boot attempt that progressed far enough to be recorded.

### Updater Transcripts

`new_transcript_path` creates a timestamped path in the client logs directory using the target version and UTC time:

```text
updater-<target-version>-<YYYYMMDDHHMMSS>.log
```

`prune_transcripts` retains the newest requested number of updater logs and removes older files whose names match the updater transcript convention. Files are ordered by filesystem modification time, not by the timestamp embedded in the filename.

## State Layout

`new` derives all paths from a `DirectoryManager` and ensures the secured directory exists before returning the service. It also captures the current executable path and derives the reserve path from it.

| State | Location | Purpose |
| --- | --- | --- |
| Last-known-good anchor | Secured directory, `last_known_good.json` | Stores the promoted version as JSON. |
| Boot marker | Secured directory, `boot.marker` | Records the compiled client version after startup reaches the marker step. |
| Executable reserve | Current executable path with `.lkg` appended | Stores the binary associated with the promoted anchor. |
| Reserve temporary file | Reserve path with `.lkg.tmp` extension | Receives and flushes a new reserve before replacement. |
| Updater transcripts | Client logs directory, `updater-*.log` | Captures update activity for diagnosis and recovery support. |

```mermaid
flowchart TD
    DirectoryManager["Directory Manager"] --> SecuredDirectory["Secured Directory"]
    DirectoryManager --> LogsDirectory["Logs Directory"]
    SecuredDirectory --> Anchor["last_known_good.json"]
    SecuredDirectory --> BootMarker["boot.marker"]
    CurrentExecutable["Current Executable"] --> TemporaryReserve["Executable.lkg.tmp"]
    TemporaryReserve --> Reserve["Executable.lkg"]
    LogsDirectory --> Transcripts["updater-*.log"]
```

## Core API

| Component | Kind | Description |
| --- | --- | --- |
| `LastKnownGoodService` | Struct | Owns derived paths for the anchor, marker, logs, running executable, and reserve. |
| `new` | Constructor | Ensures the secured directory, resolves the running executable, and initializes service paths. |
| `load` | Async method | Reads the anchor and returns an optional version. |
| `promote` | Async method | Copies the running executable into the reserve and atomically writes its version anchor. |
| `seed_if_missing` | Async method | Reconciles the anchor and reserve during startup, seeding only when the state is safe to promote. |
| `reserve_path` | Accessor | Returns the path of the executable reserve. |
| `boot_marker_path` | Accessor | Returns the path of the boot marker. |
| `write_boot_marker` | Async method | Atomically replaces the boot marker with the compiled client version. |
| `new_transcript_path` | Path builder | Creates a timestamped updater transcript path. |
| `prune_transcripts` | Async method | Retains the newest requested number of updater transcripts. |

## Promotion Flow

Promotion establishes a new recovery baseline from the binary that is currently running. The order is important:

1. Copy the running executable to a temporary reserve.
2. Flush the temporary reserve to durable storage.
3. Rename the temporary reserve to the final `.lkg` path.
4. Serialize the promoted version.
5. Atomically replace `last_known_good.json`.
6. Log the promoted version and reserve path.

If copying, flushing, renaming, serialization, or anchor writing fails, the operation returns an error. The service does not report a successful promotion unless both the reserve operation and anchor write complete.

```mermaid
sequenceDiagram
    participant Runtime as Client Runtime
    participant Service as Last Known Good Service
    participant Disk as Local Filesystem
    Runtime->>Service: promote(version)
    Service->>Disk: Copy running executable to temporary reserve
    Service->>Disk: Flush temporary reserve
    Service->>Disk: Rename temporary reserve to executable.lkg
    Service->>Disk: Atomically write last_known_good.json
    Disk-->>Service: Writes completed
    Service-->>Runtime: Promotion successful
```

## Startup Seeding Behavior

`seed_if_missing` uses the compile-time `OPENFRAME_VERSION` as the running version and evaluates the anchor and reserve together. Its decisions are intentionally conservative.

| Anchor | Reserve | Running version | Behavior |
| --- | --- | --- | --- |
| Present | Present | Any | Keep the existing last-known-good state. |
| Present | Missing | Matches anchor | Rebuild the reserve from the running executable by calling `promote`. |
| Present | Missing | Differs from anchor | Leave the reserve unset and warn that rollback protection is degraded. |
| Missing | Any | Any | Seed the anchor and reserve from the running executable by calling `promote`. |
| Load failure | Any | Any | Treat the anchor as missing for seeding, with a warning, then attempt promotion. |

The differing-version case is the key safety guard. A running binary that does not match the stored anchor is not promoted merely because the reserve is missing. A later verified update or recovery path must rebuild the reserve from a version that can be trusted.

```mermaid
flowchart TD
    Start["Startup Seeding"] --> Load["Load Anchor"]
    Load --> Decision{{"Anchor and Reserve State?"}}
    Decision -->|"Anchor and reserve present"| Keep["Keep Existing State"]
    Decision -->|"Anchor present, reserve missing, versions match"| Rebuild["Promote Running Binary"]
    Decision -->|"Anchor present, reserve missing, versions differ"| Degrade["Leave Reserve Unset"]
    Decision -->|"Anchor missing or treated as missing"| Seed["Promote Running Binary"]
    Rebuild --> Done["Seeding Complete"]
    Degrade --> Done
    Seed --> Done
    Keep --> Done
```

## Boot Marker Flow

The boot marker is written independently of promotion. A caller can use it to distinguish a process that merely launched from one that reached the marker step. The implementation writes the compile-time version to a temporary file and renames it into place, so an existing marker is replaced as one filesystem operation.

```mermaid
flowchart LR
    Version["OPENFRAME_VERSION"] --> TempMarker["boot.marker.tmp"]
    TempMarker -->|"Rename"| BootMarker["boot.marker"]
    BootMarker --> StartupState["Startup State"]
```

## Transcript Retention

Updater transcripts are managed as a bounded local diagnostic history:

1. Enumerate the logs directory.
2. Select regular entries whose names begin with `updater-` and end with `.log`.
3. Read modification times for eligible entries.
4. Sort entries newest first.
5. Return without changes when the number of transcripts is at most `keep`.
6. Remove entries after the first `keep` files.

Directory-read, metadata, and deletion failures are logged as warnings rather than propagated by `prune_transcripts`. This makes retention best-effort and prevents cleanup problems from becoming the primary update failure.

A `keep` value of zero means that every matching transcript is eligible for removal. The method does not remove unrelated log files.

## Error Handling And Durability

The module uses `anyhow::Result` and adds operation-specific context to filesystem and serialization failures. Important durability properties include:

- The reserve is flushed before it replaces the previous reserve.
- The anchor is written through the shared atomic-write utility.
- The boot marker uses temporary-file replacement.
- Missing anchors are distinguishable from valid anchors containing a version.
- Corrupt anchor data is surfaced by the JSON reader and quarantining utility.
- Transcript pruning degrades to warnings when logs cannot be inspected or removed.

These guarantees do not make the local filesystem failure-proof. They do ensure that the service avoids knowingly pairing a new anchor with an incomplete reserve and avoids silently accepting corrupt persistent state.

## Integration Considerations

Consumers should create the service with the same `DirectoryManager` used by the client runtime so that secured state, executable paths, and logs follow the platform-specific directory policy. Consumers should also treat `promote` as a lifecycle operation, not as a general-purpose file-copy helper: it changes the rollback baseline and the associated reserve together.

A typical lifecycle is:

1. Construct `LastKnownGoodService` during client initialization.
2. Call `seed_if_missing` while reconciling startup and update state.
3. Use `reserve_path` when a recovery workflow needs the preserved executable.
4. Write the boot marker after the client reaches the appropriate startup milestone.
5. Call `promote` only after the running version has been verified as suitable for rollback.
6. Generate updater transcript paths for update operations and periodically call `prune_transcripts`.

The module does not decide whether a client version is functionally healthy. It records and preserves the version selected by its caller. Verification policy therefore remains with the client update and startup orchestration that invokes this service.

## Testing Surface

The source file includes a Rust test module through `last_known_good_service_tests.rs`. Tests for this service should focus on filesystem state transitions and failure boundaries, including:

- Construction of secured and log paths.
- Loading a missing, valid, and corrupt anchor.
- Promotion ordering and reserve replacement.
- Recovery from a missing reserve when the running version matches the anchor.
- Refusal to seed a reserve when the running version differs from the anchor.
- Atomic boot-marker replacement.
- Transcript naming and retention limits.
- Best-effort behavior when transcript metadata or deletion fails.

## Source And Ownership

The implementation documented here is supplied by the OpenFrame OSS Library and assembled into the client runtime consumed by OpenFrame OSS Tenant. Refer to the [versioned upstream implementation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/last_known_good_service.rs) for the authoritative Rust definitions and inline durability rationale.
