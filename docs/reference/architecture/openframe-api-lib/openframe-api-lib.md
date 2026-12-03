# Openframe Api Lib

## Overview

Openframe Api Lib is the shared Java API-domain library published by OpenFrame OSS Library as `com.openframe.oss:openframe-api-lib:7.0.11`. It contains reusable API contracts, DTOs, validation policies, read-model queries, and application services used by the tenant services in this repository.

The module is not a deployable service and does not define the tenant runtime entrypoint. Instead, it supplies behavior to API-facing applications, especially the Openframe API service and related RMM and ticket workflows. The tenant repository consumes the library alongside the API service-core artifact and the shared data, security, and core artifacts.

The source for the library components documented here is the pinned OpenFrame OSS Library revision [`7a569d782b661df3a80986fb78063b66ec1c244b`](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b).

## Module Role

Openframe Api Lib sits between transport-facing service-core components and persistence or messaging infrastructure:

- **API contracts** define request DTOs, response-oriented value objects, and status transition structures.
- **Domain services** coordinate repositories and tenant context for tickets, software, vulnerabilities, commands, and logs.
- **Validation components** enforce limits and cross-entity rules before operations reach persistence or delivery systems.
- **Lifecycle components** apply persistence-time semantics, such as first-publication timestamps.
- **Policy and mapping components** convert API input into domain settings, select eligible devices, and normalize read models.

The library depends on types supplied by `openframe-data-*`, `openframe-core`, security modules, and RMM messaging infrastructure. It is used by higher-level service-core modules rather than owning controllers, GraphQL data fetchers, or application startup itself.

## Architecture Overview

```mermaid
flowchart LR
    ApiServiceCore["Openframe API Service Core"] --> ApiLib["Openframe Api Lib"]
    ApiLib --> Contracts["DTOs and Contracts"]
    ApiLib --> Policies["Validation and Policy Services"]
    ApiLib --> Queries["Read Model Queries"]
    ApiLib --> Workflows["Ticket, RMM, and Lifecycle Services"]
    Contracts --> DataModels["OpenFrame Data Models"]
    Policies --> DataModels
    Queries --> Repositories["Mongo and Notification Repositories"]
    Workflows --> Repositories
    Workflows --> Messaging["NATS and Delivery Services"]
    ApiServiceCore --> Security["Authentication and Tenant Context"]
    Security --> Policies
```

## Runtime Data Flow

A typical operation begins in a controller or data fetcher supplied by a service-core module. The caller constructs a library DTO, invokes a validation or application service, and receives either a domain result or an API-specific exception. Tenant-aware services obtain the tenant from `TenantIdProvider` rather than accepting it from an untrusted request field.

```mermaid
sequenceDiagram
    participant Caller as "API Controller or Data Fetcher"
    participant Service as "Openframe Api Lib Service"
    participant Tenant as "Tenant ID Provider"
    participant Store as "Repository or Read Model"
    participant Agent as "NATS Delivery"

    Caller->>Service: Validate and execute request
    Service->>Tenant: Resolve current tenant
    Tenant-->>Service: Tenant identifier
    Service->>Store: Read or persist tenant-scoped data
    Store-->>Service: Domain rows or aggregates
    Service->>Agent: Publish operation when required
    Service-->>Caller: DTO, result, or validation error
```

## API Contracts And DTOs

### Organization And Audit Contracts

- [`OrganizationFilterOption`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/audit/OrganizationFilterOption.java) is a mutable Lombok DTO containing an organization `id` and display `name`. It supports organization selectors used by log filtering.
- [`AddressDto`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/organization/AddressDto.java) is an immutable builder-backed record for street, locality, region, postal code, and country values.
- [`ContactPersonDto`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/organization/ContactPersonDto.java) is an immutable builder-backed record for contact name, title, phone, and email.

### Software Bundle Inputs

[`CreateSoftwareBundleInput`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/rmm/software/CreateSoftwareBundleInput.java) and [`UpdateSoftwareBundleInput`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/rmm/software/UpdateSoftwareBundleInput.java) represent software actions over one or more machines.

- Creation requires an action, bundle mode, and at least one machine identifier.
- Updating additionally requires a nonblank bundle identifier and does not accept an action field.
- Machine identifiers must match `^[A-Za-z0-9_-]+$`, making them safe for subject-based delivery.
- Package selections are recursively validated through `@Valid`.
- `startAt` carries optional scheduling information.

### Ticket Contracts

[`TicketStatusTransitionRule`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/ticket/TicketStatusTransitionRule.java) maps one source status to the list of permitted destination statuses. It is builder-compatible and serializable through Lombok-generated accessors and constructors.

## Device Log Query Contract

[`DeviceLogQueryArguments`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/device/DeviceLogQueryArguments.java) is the immutable input model for device-log filtering. It carries machine IDs, organization IDs, include terms, exclude terms, a time range, and a cursor.

[`DeviceLogArgumentContract`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/device/DeviceLogArgumentContract.java) provides pure validation and preparation logic:

- Accepts at most 50 distinct, nonblank machine or organization IDs.
- Accepts at most five include terms and five exclude terms.
- Limits each search term to 256 UTF-16 code units.
- Defaults `to` to the evaluation time.
- Defaults `from` to one day before `to` for tenant-wide queries and seven days before `to` for named-device queries.
- Rejects reversed ranges and ranges longer than 30 days.
- Converts timestamps to signed-long epoch nanoseconds and uses an inclusive one-nanosecond end boundary.
- Validates cursors as positive signed-long values.
- Can normalize IDs by trimming, removing duplicates, and treating an empty machine-ID list as omitted for query-specific use cases.

`prepare` returns a `PreparedQuery` containing normalized IDs, effective timestamps, nanosecond bounds, and the decoded cursor. Invalid input fails fast with an `IllegalArgumentException` containing the first contract violation.

## Ticket Services

The ticket services provide reusable operations around querying, filtering, numbering, activity, history, resolution attribution, staleness, and statistics.

### Querying And Filtering

[`TicketQueryService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/TicketQueryService.java) delegates ticket lookup and search to `TicketRepository`. Searches use a descending `createdAt` order and a row-ID cursor, allowing a subsequent request to resume after the last returned ticket. The service is read-only transactional and currently exposes a deliberately small cursor API while broader cursor sorting remains a future migration concern.

[`TicketFilterService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketFilterService.java) requires administrator access and loads status, organization, assignee, and tag options concurrently. [`TicketIdsForFilter`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketIdsForFilter.java) resolves tag and unread-message restrictions. It preserves the distinction between no restriction (`null`) and a filter that matches nothing (an empty list), which is important to downstream query composition.

### Ticket Lifecycle And Attribution

- [`SystemTicketFields`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/SystemTicketFields.java) builds a system-created ticket from command-owned values without requiring a caller principal.
- [`TicketNumberService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketNumberService.java) obtains the next per-tenant `ticket_number` sequence value.
- [`TicketActivityService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketActivityService.java) records general activity, outbound messages, and client messages. Repository failures are logged and converted to an empty result so activity stamping does not break the primary workflow.
- [`TicketResolverStamp`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketResolverStamp.java) records end-user resolution for the synthetic `AI_AGENT` principal and technician resolution for other principals. Administrator names prefer the persisted profile name.
- [`TicketStatusHistoryMapper`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketStatusHistoryMapper.java) snapshots status IDs, kinds, names, actor information, and transition reason.
- [`TicketStatusHistoryService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketStatusHistoryService.java) persists transition history but deliberately swallows persistence failures so the status transition remains effective.

### Staleness And Statistics

[`TicketStalenessProperties`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketStalenessProperties.java) exposes the `openframe.tickets.staleness.default-minutes` setting, defaulting to 30 minutes. [`TicketStalenessResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketStalenessResolver.java) builds status-specific and default cutoffs when active or stale filters are requested.

[`TicketStatisticsService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket/TicketStatisticsService.java) requires administrator access, counts tickets by configured status, formats average resolution time as `HH:mm:ss`, and optionally obtains an average rating from a pluggable `TicketRatingProvider`.

## RMM Command And Script Policies

[`CommandExecutionService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/command/CommandExecutionService.java) creates one tenant-scoped `RUNNING` execution row per target machine, sharing an execution ID and timestamp. It also reads back currently known rows for a batch. Test-run state comes from `TestRunPolicy`.

[`ScriptPrivilegeValidator`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/script/ScriptPrivilegeValidator.java) permits `ELEVATED_USER` only when the supported platform list is exactly Windows. [`ScriptTimeoutValidator`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/script/ScriptTimeoutValidator.java) rejects non-positive values and enforces the configured maximum timeout from `ScriptExecutionProperties`.

## Software Operations

The software services form a pipeline from API selection to agent delivery and read-model presentation.

```mermaid
flowchart TD
    Input["Software Bundle Input"] --> Resolve["Resolve Package Selection"]
    Resolve --> Map["Map Action and Update Settings"]
    Map --> Dispatch["Create Execution Rows and Publish NATS Messages"]
    Dispatch --> Agent["Target Machine Agent"]
    Agent --> State["Package Update State"]
    State --> Adoption["Adoption Status"]
    State --> Inventory["Device Software Read Model"]
    Inventory --> Vulnerability["Device Vulnerability Read Model"]
```

- [`SoftwarePackageSelectionResolver`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/SoftwarePackageSelectionResolver.java) accepts either a complete package manager/package name pair or a software ID. For software-only selections it finds the managing package and fills in package metadata.
- [`SoftwareActionKindMapper`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/SoftwareActionKindMapper.java) maps install, update, and adopt actions to their corresponding domain kinds.
- [`PackageUpdateSettingsMapper`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/PackageUpdateSettingsMapper.java) applies update-only rules, defaults wait mode to a seven-day deadline and five-minute countdown, and rejects update settings attached to non-update actions.
- [`SoftwareDispatchService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/SoftwareDispatchService.java) verifies target devices, creates execution records, tokenizes script arguments, and publishes one software message per machine through NATS.
- [`SoftwareAdoptionService`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/SoftwareAdoptionService.java) reports the latest incomplete adoption per machine and incorporates delivery-engine failures. Completed adoptions are omitted.
- [`DeviceSoftwareReadModelQuery`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/DeviceSoftwareReadModelQuery.java) joins connected device-software rows with software titles and shapes them into API responses, including versions, source, package metadata, and vulnerability counts.

## Vulnerability Read Models

[`DeviceVulnerabilityReadModelQuery`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/vulnerability/DeviceVulnerabilityReadModelQuery.java) derives a device's CVE set from its device-software edges, then loads vulnerability aggregates. It supports both vulnerability rows and installation details, including OS-level CVEs that do not map to an installed software title.

[`TenantCveReadModelQuery`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/vulnerability/TenantCveReadModelQuery.java) provides tenant-wide paginated CVE results, CVE lookup, affected-software details, customer counts, and machine IDs. It defaults to 20 results per page and maps supported sort aliases to `cveId`, `devicesCount`, or `discoveredAt`.

## Operating System Update Policies

OS update components are conditional on `openframe.rmm.os-update.enabled=true`. The release parser and metrics component additionally require `openframe.rmm.os-update.os-versions.enabled=true`.

- [`OsUpdatePolicyDeviceChecker`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate/OsUpdatePolicyDeviceChecker.java) centralizes device eligibility: the machine must exist, not be deleted, report Windows, be manageable, and not already belong to another policy.
- [`OsUpdatePolicyValidator`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate/OsUpdatePolicyValidator.java) validates names, restart limits, install windows, release-age bounds, incident settings, nonempty machine lists, conflicts with other policies, and device eligibility. It reports field-level validation errors together.
- [`WindowsReleaseParser`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate/release/WindowsReleaseParser.java) parses the endoflife.date Windows JSON list, normalizes the `10.0.` build prefix, and preserves missing EOL dates when the source provides a boolean instead of a date.
- [`WindowsReleaseMetrics`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate/release/WindowsReleaseMetrics.java) records source failures with a `source=endoflife` tag. Tenant IDs are intentionally not metric tags.

## Knowledge Base And Device Lifecycle

[`KnowledgeBasePublishLifecycleListener`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/knowledgebase/KnowledgeBasePublishLifecycleListener.java) listens before Mongo conversion. When an article first enters the published state, it stamps `publishedAt` once and preserves that original timestamp through later unpublish, republish, archive, and unarchive cycles.

[`DefaultDeviceStatusProcessor`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/processor/DefaultDeviceStatusProcessor.java) is a conditional fallback implementation. It logs device status changes when no application-specific `DeviceStatusProcessor` is available, allowing service-core modules to provide richer post-processing without replacing the library contract.

## Configuration And Conditional Activation

The library itself is assembled by Spring component scanning in consuming services. Several capabilities are activated only when their feature properties are enabled:

| Capability | Activation condition |
|---|---|
| Loki log details | `openframe.tool-events.store=loki` |
| Software adoption and package selection | `openframe.rmm.software.enabled=true` |
| Software dispatch | `spring.cloud.stream.enabled=true` and `openframe.rmm.software.enabled=true` |
| OS update policy validation | `openframe.rmm.os-update.enabled=true` |
| Windows release parsing and metrics | OS update plus `openframe.rmm.os-update.os-versions.enabled=true` |
| Ticket staleness | `openframe.tickets.staleness.default-minutes`, default `30` |

Feature flags prevent optional repositories, messaging publishers, and metrics from being required in services that do not enable the corresponding capability.

## Tenant Isolation And Failure Semantics

Tenant-aware services resolve the current tenant through `TenantIdProvider` and pass it to repositories or delivery readers. This applies to ticket-related data, command execution, software adoption, software inventory, vulnerabilities, and Loki events. Callers should not bypass these services by supplying an arbitrary tenant identifier when a tenant-aware service is available.

Failure handling is intentionally operation-specific:

- Input and policy violations fail fast with validation or bad-request exceptions.
- Ticket activity and status-history persistence failures are logged without aborting the primary ticket operation.
- Loki misses return an empty optional and produce diagnostic logging.
- Release payloads with the wrong top-level shape fail rather than being interpreted as an empty release set.
- Optional integrations use Spring conditional beans or `ObjectProvider`, allowing the core API behavior to run without an optional provider.

## Integration Boundary

Openframe Api Lib is consumed at runtime by the tenant's API-oriented service applications through the pinned Maven dependency. The tenant deployment also connects those services to MongoDB, Redis, Cassandra, Pinot, Kafka, and NATS through repository configuration; the library interacts with those systems indirectly through injected repositories, providers, and publishers.

The library should therefore be changed with attention to both API service-core callers and the shared data-model artifacts it imports. Changes to DTO validation, cursor semantics, tenant scoping, policy eligibility, or delivery messages can affect controllers, GraphQL data fetchers, stream consumers, and agent behavior even when the edited class has no HTTP endpoint of its own.

## Source Component Index

The supplied module tree contains the broader `openframe-api-lib` package, including additional DTOs and services beyond the core components shown in detail here. The principal package groupings are:

- `com.openframe.api.dto`: transport and validation contracts for audit, organization, RMM, tickets, vulnerabilities, and shared pagination.
- `com.openframe.api.service.device`: device-log argument models and query preparation.
- `com.openframe.api.service.knowledgebase`: Mongo lifecycle behavior for publication timestamps.
- `com.openframe.api.service.processor`: extension point defaults for device status processing.
- `com.openframe.api.service.rmm.command`: batch command execution persistence.
- `com.openframe.api.service.rmm.osupdate`: policy eligibility, validation, Windows release parsing, and metrics.
- `com.openframe.api.service.rmm.script`: script privilege and timeout validation.
- `com.openframe.api.service.rmm.software`: package resolution, dispatch, adoption, settings mapping, and software read models.
- `com.openframe.api.service.rmm.vulnerability`: device and tenant CVE read models.
- `com.openframe.api.service.ticket`: ticket querying, filtering, numbering, activity, status history, attribution, staleness, and statistics.

For exact signatures and implementation details, use the linked source files in the pinned OpenFrame OSS Library revision. No additional internal documentation files are linked here because only this module document was generated and no sibling documentation paths were verified.
