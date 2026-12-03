# Software CDC

Software CDC is the Fleet MDM software-inventory synchronization path used by the OpenFrame stream service. It consumes Debezium change events for Fleet `host_software` rows, resolves the corresponding Fleet host to an OpenFrame machine, retrieves the authoritative host-software projection from Fleet MDM, and reconciles that projection into the tenant's device-software records.

The implementation is supplied by the `com.openframe.oss:openframe-stream-service-core` library at version `7.0.11` and runs in this repository's `openframe-stream` service. The four core components are implemented in the OpenFrame OSS Library:

- [`DeviceSoftwareHandler`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/DeviceSoftwareHandler.java) coordinates event filtering, reconciliation, persistence, and projection invalidation.
- [`FleetHostResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/FleetHostResolver.java) maps a Fleet host identifier to a tenant and machine.
- [`FleetHostSoftwareCache`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/FleetHostSoftwareCache.java) loads and briefly caches the complete Fleet host-software response.
- [`MachineFleetMembership`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/MachineFleetMembership.java) verifies that the resolved machine is an active, non-wiped OpenFrame machine.

## Purpose and Scope

Software Cdc turns row-level Fleet CDC activity into a consistent device-software snapshot rather than applying individual row mutations blindly. A single Fleet software update can produce many `host_software` events, so the handler uses the event's source commit as a reconciliation key and fetches the complete host inventory once for that commit.

The module is responsible for:

- Ignoring malformed, irrelevant, duplicate, and intentionally skipped host events.
- Resolving Fleet hosts through the latest connected Fleet MDM tool connection.
- Confirming tenant and machine ownership before writing inventory data.
- Fetching all pages of software titles from Fleet MDM.
- Mapping Fleet software metadata to `DeviceSoftware` records.
- Updating changed records and deleting stale records.
- Notifying downstream software and vulnerability projections about affected titles and CVEs.

The module is not a general-purpose event broker, Fleet host registration workflow, or package-update executor. Those concerns belong to the surrounding stream, client, and management modules.

## Position in the Runtime

Software Cdc is a child module of the stream-service library and runs as part of the tenant's `openframe-stream` deployment. The surrounding stream infrastructure deserializes Fleet Debezium events and supplies `DeserializedDebeziumMessage` values to message handlers. `DeviceSoftwareHandler` declares the common handler type and the `MONGO_DEVICE_SOFTWARE` destination.

```mermaid
flowchart LR
    FleetDb["Fleet MDM database"] --> Debezium["Debezium change event"]
    Debezium --> Stream["OpenFrame stream service"]
    Stream --> Handler["DeviceSoftwareHandler"]
    Handler --> Resolver["FleetHostResolver"]
    Handler --> FleetCache["FleetHostSoftwareCache"]
    Handler --> Membership["MachineFleetMembership"]
    Handler --> Mongo["Device software repository"]
    Handler --> Projections["Software projection trigger"]
```

The implementation depends on shared OpenFrame data and SDK types, including Fleet host models, tool connections, machine repositories, device-software documents, and projection triggers. Those types are consumed from the OpenFrame OSS Library rather than redefined by this module.

## Component Architecture

```mermaid
flowchart TD
    Event["Deserialized Debezium message"] --> Handler["DeviceSoftwareHandler"]
    Handler --> Filter["Event and cache filters"]
    Filter --> Resolver["FleetHostResolver"]
    Resolver --> ToolRepo["Tool connection repository"]
    Filter --> Membership["MachineFleetMembership"]
    Membership --> MachineRepo["Machine repository"]
    Handler --> SoftwareCache["FleetHostSoftwareCache"]
    SoftwareCache --> ToolConfig["Integrated Fleet tool configuration"]
    SoftwareCache --> FleetApi["Fleet MDM host software API"]
    Handler --> SoftwareRepo["DeviceSoftwareRepository"]
    Handler --> Projection["SoftwareProjectionTrigger"]
```

### Device Software Handler

`DeviceSoftwareHandler` is a Spring component enabled only when `openframe.fleet.software-cdc.enabled` is `true`. It implements `MessageHandler<DeserializedDebeziumMessage, IntegratedToolEnrichedData>` and exposes the following routing metadata:

- Handler type: `EventHandlerType.COMMON_TYPE`.
- Destination: `Destination.MONGO_DEVICE_SOFTWARE`.

The handler reads the `after` image for inserts and updates and the `before` image for deletes. It requires a `host_id`; events without one are ignored. Configured skipped hosts are also ignored.

### Fleet Host Resolver

`FleetHostResolver` converts the numeric Fleet `host_id` into a `FleetHostRef` containing `tenantId` and `machineId`. It queries the most recently connected `FLEET_MDM` tool connection for the Fleet host identifier.

Two Spring caches reduce repeated tool-connection lookups:

- Resolvable-host results are cached by Fleet host ID, but negative results are not cached. This allows a host that connects shortly afterward to become resolvable.
- Resolved host references are cached by Fleet host ID.

A resolution is valid only when both tenant and machine identifiers are present. Otherwise, the event is treated as unresolved.

### Fleet Host Software Cache

`FleetHostSoftwareCache` is the authoritative inventory reader. It creates a tenant-scoped Fleet MDM client using the configured Fleet tool API token and a base URL. The base URL is resolved per tenant when a `FleetBaseUrlResolver` is available; otherwise, the static `fleet.mdm.base-url` value is used.

The cache:

- Uses a page size of 100.
- Follows Fleet pagination until `hasNextResults` is false.
- Caches results for two minutes.
- Includes tenant, host, and source commit in the cache key.

Including the source commit is important because multiple CDC rows may represent one Fleet inventory write. All events for the same host and commit reuse the same complete Fleet response.

### Machine Fleet Membership

`MachineFleetMembership` checks whether the resolved machine should receive Fleet software data. The result is cached for one minute, with a maximum cache capacity of 100,000 entries.

A machine is accepted when:

1. A machine with the tenant and machine identifiers exists.
2. Its status is not one of the frozen statuses.
3. Its wipe state is not `WIPED`.

A host that resolves to a machine outside the active Fleet membership is logged and skipped instead of changing device-software records.

## Event Processing Flow

```mermaid
flowchart TD
    Start["Receive Debezium message"] --> Payload{"Payload present?"}
    Payload -->|"No"| Ignore["Ignore event"]
    Payload -->|"Yes"| Row["Select before for delete, otherwise after"]
    Row --> Host{"host_id present and not skipped?"}
    Host -->|"No"| Ignore
    Host -->|"Yes"| Noise{"Only untracked columns changed?"}
    Noise --> Suppress{"Recently reconciled or unresolved?"}
    Suppress -->|"Yes"| Ignore
    Suppress -->|"No"| Snapshot{"Snapshot event already reconciled?"}
    Noise -->|"No"| Snapshot
    Snapshot -->|"Yes"| Ignore
    Snapshot -->|"No"| Commit{"Source commit already reconciled?"}
    Commit -->|"Yes"| Ignore
    Commit -->|"No"| Resolve{"Fleet host resolvable?"}
    Resolve -->|"No"| Mark["Mark eligible snapshot or noise host unresolved"]
    Resolve -->|"Yes"| Membership{"Machine is active and in Fleet?"}
    Membership -->|"No"| IgnoreMembership["Log and skip"]
    Membership -->|"Yes"| Reconcile["Fetch and reconcile full inventory"]
    Reconcile --> MarkCaches["Record reconciliation cache keys"]
```

### Event Selection and Suppression

The handler applies several layers of suppression:

- A null payload or missing row is ignored.
- Rows without `host_id` are ignored.
- Hosts listed by `openframe.fleet.software-cdc.skipped-hosts` are ignored.
- Updates that change only `last_opened_at` and `updated_at` are considered untracked-only updates.
- Snapshot reads are deduplicated per host for 24 hours.
- Unresolved snapshot or untracked-only hosts are remembered for five minutes.
- Non-snapshot events are deduplicated by `(host_id, commit)` for one hour, with a capacity of 100,000 entries.
- Recently reconciled hosts are suppressed for six hours, with a capacity of 100,000 entries.

The commit is selected from the Debezium source GTID when available, then the source timestamp, then the emitted event timestamp. If no timestamp is available, the handler uses the sentinel commit `0`; snapshot events and sentinel commits do not create commit-deduplication keys.

## Reconciliation Algorithm

Reconciliation is host-wide and authoritative. It does not attempt to mutate only the software title named by the CDC row.

```mermaid
sequenceDiagram
    participant Cdc as Debezium event
    participant H as DeviceSoftwareHandler
    participant R as FleetHostResolver
    participant M as MachineFleetMembership
    participant F as FleetHostSoftwareCache
    participant Api as Fleet MDM API
    participant Repo as Device software repository
    participant P as Projection trigger
    Cdc->>H: Deliver host_software change
    H->>R: Resolve Fleet host ID
    R-->>H: Return tenant and machine
    H->>M: Check active Fleet membership
    M-->>H: Accept or reject machine
    H->>F: Load host software by tenant, host, commit
    F->>Api: Fetch paginated host software
    Api-->>F: Return software titles
    F-->>H: Return complete inventory
    H->>Repo: Read existing machine software
    H->>Repo: Save changed rows and delete stale rows
    H->>P: Invalidate affected titles and CVEs
```

The reconciliation steps are:

1. Resolve the Fleet host and obtain its tenant and machine identifiers.
2. Fetch all Fleet software titles for the host, using the source commit as part of the cache key.
3. Load existing `DeviceSoftware` rows for the tenant and machine.
4. Index existing rows by software title ID.
5. Convert each Fleet title to a reported device-software row.
6. Compare reported content with the existing row. Unchanged rows are left untouched.
7. Preserve the existing document ID for changed rows and update its timestamp.
8. Save changed or new rows in bulk.
9. Delete rows remaining in the existing-row index because they are absent from the current Fleet inventory.
10. Notify the projection trigger of affected software title IDs and CVE identifiers.

This design makes the Fleet response the source of truth: additions and modifications are persisted, while stale software and stale vulnerability references are removed.

## Software Data Mapping

Each Fleet `HostSoftwareTitle` is transformed into a `DeviceSoftware` record associated with the resolved tenant and machine. The mapping includes:

| Fleet information | Device-software result |
| --- | --- |
| Title ID | `softwareTitleId` |
| Display-normalized title | `name` |
| Fleet source | `source` |
| Installed versions | `versions` |
| Upgrade code | `upgradeCode` |
| First non-blank vendor | `vendor` |
| Distinct ARP keys | `arpKeys` |
| Distinct package family names | `packageFamilyNames` |
| Distinct installer types | `installerTypes` |
| Aggregate system-component flag | `systemComponent` |
| First non-blank winget ID | `wingetId` |
| Application bundle identifier | `bundleIdentifier` |
| Application file names derived from paths | `appFileNames` |
| Application path classification | `topLevelApp`, `userApplicationsOnly` |
| Distinct vulnerability identifiers | `vulnerabilities` |
| Reconciliation state | `machineConnected = true` |

Null and empty values are deliberately distinguished in several fields. For example, `systemComponent` remains null when no installed version reports the flag, and application path classification remains unknown when Fleet supplies no application paths.

### Version Handling

Installed versions are deduplicated and null versions are removed. For Homebrew packages and casks, only the newest version is retained because Homebrew may report versions left in the Cellar even though only the newest version is installed. Version comparison uses the shared `SoftwareVersions` comparator.

### Application Path Handling

For application-sourced software, the handler derives additional metadata from installed paths:

- Application file names are extracted from the final path segment ending in `.app`, case-insensitively.
- `topLevelApp` is true when at least one path matches a top-level Applications path.
- `userApplicationsOnly` is true when all top-level application paths are under a user's Applications directory.
- When no paths are reported, these classifications remain unknown rather than being treated as false.

## Persistence and Projection Effects

The handler reads and writes through `DeviceSoftwareRepository`, scoped by tenant and machine. The persistence behavior is intentionally differential:

- Unchanged records are not rewritten.
- Changed records retain their existing document IDs.
- New records are inserted through the same bulk save operation.
- Existing records absent from the Fleet response are deleted by ID.

The handler collects affected title IDs and CVEs from both old and new versions of a record. This ensures projection consumers can recalculate indexes when a vulnerability is removed, not only when one is added. Projection notifications are emitted after the save and delete operations.

## Configuration

The code directly consumes the following configuration values:

| Property | Purpose |
| --- | --- |
| `openframe.fleet.software-cdc.enabled` | Enables `DeviceSoftwareHandler` and `MachineFleetMembership` when set to `true`. |
| `openframe.fleet.software-cdc.skipped-hosts` | Host IDs excluded from software CDC processing. |
| `fleet.mdm.base-url` | Static Fleet MDM base URL fallback when no tenant-specific URL is resolved. |

The Fleet MDM API token is obtained from the tenant's configured integrated Fleet tool, identified by `Fleet server`. The provided implementation does not define a public HTTP route; it calls the Fleet client and internal repositories through service interfaces.

## Caching and Consistency Characteristics

Software Cdc uses caches to absorb duplicate CDC events and avoid repeatedly reading the same authoritative inventory:

| Cache | Key | Retention or capacity | Role |
| --- | --- | --- | --- |
| Resolvable host | Fleet host ID | Spring cache policy | Avoid repeated connection lookups while allowing misses to remain uncached. |
| Host resolution | Fleet host ID | Spring cache policy | Reuse tenant and machine mapping. |
| Host software | Tenant, host ID, commit | 2 minutes | Reuse one complete Fleet inventory across rows from the same commit. |
| Snapshot reconciliation | Host ID | 24 hours | Prevent repeated snapshot-wide reconciliation. |
| Unresolved host | Host ID | 5 minutes | Avoid repeated work while a host connection is not yet available. |
| Reconciled commit | Host ID and commit | 1 hour, maximum 100,000 | Deduplicate non-snapshot events from one source commit. |
| Recently reconciled host | Host ID | 6 hours, maximum 100,000 | Suppress redundant follow-up events. |
| Fleet membership | Tenant and machine reference | 1 minute, maximum 100,000 | Avoid repeated machine status and wipe-state queries. |

These caches are process-local. They improve throughput and duplicate handling but are not a distributed coordination mechanism. A process restart can therefore cause a later event to perform another reconciliation.

## Failure and Edge-Case Behavior

- A null Debezium payload, missing row image, or missing host ID is ignored without persistence.
- An unresolved Fleet host is skipped. Snapshot and untracked-only events are remembered briefly so repeated events do not create a hot loop while the host connects.
- A Fleet host with missing tenant or machine metadata is not resolvable.
- A resolved host belonging to a frozen or wiped machine is skipped.
- Missing Fleet tool configuration causes Fleet client creation to fail, which prevents successful reconciliation for that tenant and should be handled by the surrounding stream-service error policy.
- A null Fleet API response stops pagination and produces the titles accumulated so far.
- A software title without an ID is ignored during mapping because it cannot be matched reliably to a stored title.
- Blank vulnerability identifiers and blank metadata values are excluded.

## Operational Observability

The implementation uses debug and warning logs with the `[software-cdc]` marker. Useful messages include:

- Unresolved Fleet hosts being skipped.
- Hosts whose Fleet machine is outside the active fleet.
- The number of software titles fetched for a host and tenant.
- Fallback from a missing per-tenant Fleet base URL to the static base URL.

When diagnosing missing software inventory, use the host ID, tenant ID, machine ID, source commit, and the `[software-cdc]` log marker together. Check host resolution and machine membership before investigating Mongo persistence or projection refreshes.

## Design Summary

Software Cdc deliberately combines event-driven triggering with snapshot-style reconciliation:

1. Debezium provides low-latency change detection.
2. Fleet MDM provides the complete authoritative host inventory.
3. OpenFrame machine and tool repositories provide tenant and machine context.
4. Mongo device-software records provide the local projection.
5. Projection triggers refresh title- and vulnerability-based views after reconciliation.

This approach tolerates event fan-out, duplicate delivery, stale row events, and partial metadata while keeping the stored software inventory aligned with Fleet's current view of a machine.
