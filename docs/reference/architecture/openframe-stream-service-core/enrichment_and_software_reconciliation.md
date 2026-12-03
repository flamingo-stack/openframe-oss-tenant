# Enrichment And Software Reconciliation

The Enrichment And Software Reconciliation module provides the stream-processing support used to add tenant, organization, machine, execution, and software context to events consumed by the OpenFrame stream service. It combines two enrichment strategies with Fleet software lookup and machine-membership safeguards:

- **Pre-enriched event handling** preserves identity fields already stamped by an upstream producer.
- **Native RMM event enrichment** resolves machine and execution metadata for script and command results.
- **Fleet software reconciliation support** maps Fleet hosts to OpenFrame machines, retrieves a host's software titles, and excludes hosts that are not valid active machines.

The implementation is supplied by the `com.openframe.oss:openframe-stream-service-core` library and runs in this repository's OpenFrame stream service. The library dependency is pinned to version `7.0.11` in the tenant repository's dependency graph.

## Module Scope

This module contains five core components from the OpenFrame OSS Library:

| Component | Responsibility |
| --- | --- |
| `PreEnrichedDataEnrichmentService` | Copies organization and user identity from an event and resolves its tenant identifier. |
| `RmmEnrichmentService` | Enriches native RMM execution-result events with machine, organization, execution, script-origin, tenant, and test-run routing data. |
| `FleetHostResolver` | Resolves a Fleet host identifier to the most recent connected OpenFrame machine connection. |
| `FleetHostSoftwareCache` | Retrieves and temporarily caches paginated Fleet host software titles. |
| `MachineFleetMembership` | Confirms that a resolved OpenFrame machine is active and not wiped before software data is accepted. |

The first two components implement the `DataEnrichmentService<DeserializedDebeziumMessage>` contract. The remaining components support Fleet software event handling, particularly the software CDC path enabled by `openframe.fleet.software-cdc.enabled`.

## Architectural Position

The stream service receives deserialized Debezium messages from event handlers and destinations. Before an event is projected or delivered, enrichment supplies context that may not be present in the source record. Software events require an additional reconciliation step because Fleet identifies a host differently from OpenFrame's machine model.

```mermaid
flowchart LR
    Source["Debezium Or External Event"] --> Deserialize["Event Deserializers"]
    Deserialize --> Classify["Event Classification"]
    Classify --> PreEnriched["Pre-Enriched Data Enrichment"]
    Classify --> Rmm["Native RMM Enrichment"]
    Classify --> Software["Fleet Software Reconciliation"]
    PreEnriched --> Stream["Stream Handlers And Destinations"]
    Rmm --> Stream
    Software --> Stream
    Stream --> Storage["Activity Or Software Projections"]
```

The module is not a standalone API. Its inputs are stream messages and repository or SDK lookups; its outputs are enriched message context, routing exclusions, or reconciled software records for downstream stream handlers.

## Component Relationships

```mermaid
flowchart TD
    Message["Deserialized Debezium Message"] --> Pre["PreEnrichedDataEnrichmentService"]
    Message --> RmmService["RmmEnrichmentService"]
    Message --> FleetEvent["Fleet Software Event"]
    RmmService --> MachineCache["MachineIdCacheService"]
    RmmService --> ExecutionRepo["Script And Command Repositories"]
    RmmService --> ScriptRepo["ScriptRepository"]
    RmmService --> TenantResolver["ClusterTenantIdResolver Or TenantIdProvider"]
    FleetEvent --> HostResolver["FleetHostResolver"]
    HostResolver --> ToolConnections["ToolConnectionRepository"]
    HostResolver --> Membership["MachineFleetMembership"]
    Membership --> Machines["MachineRepository"]
    FleetEvent --> SoftwareCache["FleetHostSoftwareCache"]
    SoftwareCache --> IntegratedTools["IntegratedToolRepository"]
    SoftwareCache --> FleetClient["FleetMdmClient"]
```

## Pre-Enriched Event Handling

`PreEnrichedDataEnrichmentService` is intended for events whose producer already knows the organization and user context. This includes organization-scoped audit events, such as Microsoft 365 directory audit events, that do not have an OpenFrame agent or machine to resolve.

The service behaves as follows:

1. It creates an empty `IntegratedToolEnrichedData` result.
2. It returns that empty result immediately for a null message.
3. It copies `organizationId`, `organizationName`, and `userId` from the message.
4. It uses the message's tenant identifier when it is nonblank.
5. Otherwise, it obtains the tenant identifier from `TenantIdProvider`.
6. It writes the resolved tenant identifier back to both the enriched result and the message.
7. It reports the enrichment type `PRE_ENRICHED`.

```mermaid
flowchart TD
    Start["Receive Deserialized Message"] --> NullCheck{{"Message Is Null?"}}
    NullCheck -->|"Yes"| Empty["Return Empty Enriched Data"]
    NullCheck -->|"No"| Copy["Copy Organization And User Fields"]
    Copy --> TenantCheck{{"Message Tenant Is Nonblank?"}}
    TenantCheck -->|"Yes"| UseMessage["Use Message Tenant"]
    TenantCheck -->|"No"| Provider["Read TenantIdProvider"]
    UseMessage --> Stamp["Stamp Result And Message"]
    Provider --> Stamp
    Stamp --> Type["Return PRE_ENRICHED"]
```

This path deliberately does not perform agent, machine, or tool-connection lookup. The event's producer is the source of truth for the identity fields.

## Native RMM Event Enrichment

`RmmEnrichmentService` handles native OpenFrame RMM execution-result events. The implementation currently documents script execution events and is prepared for command execution events. Native RMM events carry the OpenFrame machine identifier directly in `agentId`, so they do not use the external-tool indirection from a Fleet or MeshCentral tool identifier to an OpenFrame machine.

### Machine And Organization Resolution

The service reads `agentId` as the machine identifier and queries `MachineIdCacheService`. When a cached machine is found, it adds:

- Machine identifier
- Hostname
- Machine nickname
- Organization identifier
- Organization name, when the organization cache entry exists

An unknown machine is nonfatal. The service logs a warning and continues with the remaining enrichment steps.

### Execution And Script-Origin Resolution

The event payload's `after` object supplies the following fields when present:

| Field | Use |
| --- | --- |
| `tenantId` | Selects the tenant scope for repository queries. |
| `executionId` | Finds the related script or command execution. |
| `scriptId` | Finds the script that produced the result. |

When a matching `ScriptExecution` exists, the service sets the initiating user and execution source. A missing execution source is represented as `MANUAL`. If the event does not contain `scriptId`, the service falls back to the script identifier on the `ScriptExecution` record. The associated script's creation source is then added to the enriched result, defaulting to `MANUAL` when the script has no explicit creation source.

Execution-origin lookup is isolated in a guarded block. Repository failures are logged as warnings and do not prevent machine or tenant enrichment from completing.

### Test-Run Destination Filtering

Test executions are hidden from the Loki event log and Kafka Pinot destinations. The service first checks a matching script execution. If none exists, it checks the command execution repository. When either record identifies a test run, the message receives the excluded destination set:

- `LOKI_EVENT_LOG`
- `KAFKA_PINOT`

This affects routing rather than the enriched identity data. Normal destinations remain available to the rest of the stream pipeline.

### Tenant Resolution

Tenant resolution has two deployment modes:

- When `ClusterTenantIdResolver` is unavailable, the service uses `TenantIdProvider`.
- When it is available, the service resolves the message tenant through the cluster resolver.

The resolved tenant is placed in the enriched result and written back to the message. This keeps downstream processing aligned with the tenant selected for the current deployment context.

```mermaid
flowchart TD
    RmmStart["Receive Native RMM Message"] --> MachineId["Read agentId"]
    MachineId --> MachineLookup["Look Up Machine Cache"]
    MachineLookup --> MachineFound{{"Machine Found?"}}
    MachineFound -->|"Yes"| MachineFields["Add Machine And Organization Fields"]
    MachineFound -->|"No"| MachineWarning["Log Unknown Machine And Continue"]
    MachineFields --> Execution["Read Execution Fields From after"]
    MachineWarning --> Execution
    Execution --> ExecutionLookup["Resolve Script Or Command Execution"]
    ExecutionLookup --> Origin["Add User And Execution Source"]
    Origin --> TestRun["Check Test-Run Status"]
    TestRun --> Filter{{"Test Run?"}}
    Filter -->|"Yes"| Exclude["Exclude Loki And Pinot Destinations"]
    Filter -->|"No"| Script["Resolve Script Creation Source"]
    Exclude --> Script
    Script --> Tenant["Resolve And Stamp Tenant"]
    Tenant --> Complete["Return RMM_RESULTS Enrichment"]
```

## Fleet Host Resolution

`FleetHostResolver` bridges Fleet host identifiers and OpenFrame machine identifiers. A Fleet software event supplies a Fleet host identifier, while OpenFrame stores the relationship in a `ToolConnection` whose tool type is `FLEET_MDM`.

Resolution searches for the most recently connected matching tool connection using `agentToolId`, then returns a `FleetHostRef` containing:

- `tenantId`
- `machineId`

Connections without either identifier are rejected. A null or blank Fleet host identifier produces no result.

The resolver exposes two cached operations:

- `isResolvable` returns a boolean and does not cache misses, allowing a host that connects shortly afterward to become resolvable.
- `resolve` returns the reference or throws an `IllegalStateException` when the host is not connected to a machine.

Both caches are keyed by the Fleet host identifier. The most recently connected connection is selected when multiple connections exist.

## Fleet Software Retrieval And Caching

`FleetHostSoftwareCache` retrieves software titles from Fleet MDM and prevents repeated API calls while multiple CDC rows refer to the same source change. Its cache key contains the tenant, Fleet host identifier, and source commit:

```text
tenantId:hostId:commit
```

The commit is part of the key because one Fleet commit can produce multiple `host_software` rows, each of which may arrive as a separate event.

The retrieval process is:

1. Resolve the Fleet server integration for the tenant using the `FLEET_SERVER_ID` integrated-tool key.
2. Build a `FleetMdmClient` with the tenant's API token.
3. Resolve the tenant-specific Fleet base URL when a `FleetBaseUrlResolver` is available.
4. Fall back to the configured `fleet.mdm.base-url` when no tenant-specific URL is available.
5. Request host software in pages of 100 titles.
6. Continue while the Fleet response indicates that another page exists.
7. Cache the complete title list for two minutes.

If the Fleet integration is not configured for the tenant, the service raises an `IllegalStateException` rather than silently returning incomplete data.

```mermaid
sequenceDiagram
    participant Event as Fleet Software Event
    participant Cache as Fleet Host Software Cache
    participant Tools as Integrated Tool Repository
    participant Fleet as Fleet MDM API
    Event->>Cache: Request tenant, host, and commit
    Cache->>Cache: Check two-minute commit-aware cache
    Cache->>Tools: Find Fleet server integration
    Tools-->>Cache: API token and tool configuration
    Cache->>Fleet: Request page of up to 100 titles
    Fleet-->>Cache: Titles and pagination metadata
    Cache->>Fleet: Request next page when available
    Fleet-->>Cache: Remaining titles
    Cache-->>Event: Return complete title list
```

## Machine Fleet Membership

`MachineFleetMembership` protects the software CDC path from associating Fleet software with an invalid OpenFrame machine. It is created only when `openframe.fleet.software-cdc.enabled` is `true`.

For a resolved `FleetHostRef`, the component:

1. Looks up the machine by tenant and machine identifier.
2. Treats a machine as counted when its status is not in `DeviceStatus.FROZEN`.
3. Checks whether the same machine is marked with `DeviceWipeState.WIPED`.
4. Returns true only when the machine exists, is not frozen, and is not wiped.

Membership decisions are cached for one minute, with a maximum of 100,000 entries. The wipe check is performed after the cached active-status lookup, so a wiped machine is rejected even when the cached membership status is still positive.

```mermaid
flowchart TD
    MembershipStart["Resolved FleetHostRef"] --> MembershipCache["Read One-Minute Membership Cache"]
    MembershipCache --> MachineLookup["Find Machine By Tenant And Machine ID"]
    MachineLookup --> Status{{"Machine Exists And Is Not Frozen?"}}
    Status -->|"No"| Reject["Reject Software Association"]
    Status -->|"Yes"| WipeLookup["Check WIPED State"]
    WipeLookup --> Wiped{{"Machine Is Wiped?"}}
    Wiped -->|"Yes"| Reject
    Wiped -->|"No"| Accept["Accept Fleet Membership"]
```

## End-To-End Software Reconciliation Flow

The complete software flow combines host resolution, membership validation, and software retrieval. The source event is not accepted merely because Fleet can identify a host; the host must also map to an active, non-wiped OpenFrame machine.

```mermaid
flowchart LR
    Cdc["Fleet Host Software CDC Event"] --> Resolve["Resolve Fleet Host Connection"]
    Resolve --> Connected{{"Connected OpenFrame Machine?"}}
    Connected -->|"No"| Defer["Do Not Reconcile Yet"]
    Connected -->|"Yes"| Active["Check Machine Fleet Membership"]
    Active --> Valid{{"Active And Not Wiped?"}}
    Valid -->|"No"| Ignore["Reject Stale Or Invalid Host"]
    Valid -->|"Yes"| Load["Load Cached Fleet Software Titles"]
    Load --> Reconcile["Reconcile With Stream Event"]
    Reconcile --> Publish["Send To Software Handler Or Destination"]
```

## Data And Failure Semantics

| Situation | Behavior |
| --- | --- |
| Enrichment receives a null message | Returns an empty enriched-data object. |
| Pre-enriched message has no tenant identifier | Uses `TenantIdProvider` and updates the message. |
| Native RMM machine is unknown | Logs a warning and continues without machine fields. |
| RMM execution or script lookup fails | Logs a warning and continues with fields already resolved. |
| RMM event is identified as a test run | Adds Loki and Pinot to the message's excluded destinations. |
| Fleet host identifier is blank | Host resolution returns empty. |
| Fleet host has no complete tenant and machine mapping | Host resolution rejects the connection. |
| Fleet host is not connected to an OpenFrame machine | Boolean resolution returns false; strict resolution throws. |
| Fleet integration is missing | Software retrieval throws an `IllegalStateException`. |
| Fleet API returns no response | Retrieval stops and returns titles collected so far. |
| Fleet machine is frozen or wiped | Software association is rejected. |

The design favors partial enrichment for stream continuity, while configuration and identity failures in the Fleet retrieval path remain explicit so that missing integration cannot be mistaken for an empty software inventory.

## Configuration And Operational Considerations

- Enable software CDC reconciliation with `openframe.fleet.software-cdc.enabled=true`.
- Provide `fleet.mdm.base-url` as the static fallback Fleet endpoint.
- Configure a tenant's Fleet integration under the `FLEET_SERVER_ID` integrated-tool key.
- Prefer a tenant-aware `FleetBaseUrlResolver` when tenants use different Fleet endpoints.
- Monitor warnings for unknown machines, missing tenant-specific Fleet URLs, and execution-origin lookup failures.
- Account for the two-minute software cache and one-minute membership cache when investigating delayed corrections.
- Treat a cache miss for an unconnected Fleet host as recoverable; `FleetHostResolver` intentionally does not cache negative resolvability results.

## Source References

The components are implemented in the OpenFrame OSS Library. The following source files are the verified implementation references:

- [`PreEnrichedDataEnrichmentService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/PreEnrichedDataEnrichmentService.java)
- [`RmmEnrichmentService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/rmm/RmmEnrichmentService.java)
- [`FleetHostResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/FleetHostResolver.java)
- [`FleetHostSoftwareCache`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/FleetHostSoftwareCache.java)
- [`MachineFleetMembership`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/handler/software/MachineFleetMembership.java)

## Summary

Enrichment And Software Reconciliation provides the identity and inventory context that stream events need before downstream handling. Pre-enriched events retain producer-supplied context, native RMM events resolve OpenFrame machine and execution metadata, and Fleet software events are reconciled only after host-to-machine resolution and machine validity checks. Short-lived caches reduce repeated repository and Fleet API work while preserving recovery when connections or machine state change.
