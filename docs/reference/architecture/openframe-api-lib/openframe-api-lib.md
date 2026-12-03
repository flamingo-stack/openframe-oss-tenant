# Openframe Api Lib

## Purpose

Openframe Api Lib is the shared Java API-domain library used by OpenFrame services. It defines request and response models, validation contracts, read-model queries, ticket workflows, Remote Monitoring and Management (RMM) orchestration helpers, and persistence lifecycle hooks. The library is published by OpenFrame OSS Library as `com.openframe.oss:openframe-api-lib` version `7.0.11` and is consumed at runtime by the tenant services assembled in this repository.

The library is not a standalone HTTP application. Controllers, GraphQL data fetchers, security configuration, and application bootstrapping are supplied by the API service layer. Openframe Api Lib supplies the reusable application behavior behind those entry points.

Source files referenced in this document come from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib).

## Architectural Role

Openframe Api Lib sits between service entry points and the data, security, messaging, and platform libraries. It translates external API inputs into validated domain operations and shapes stored data into API responses.

```mermaid
flowchart LR
    EntryPoints["API Controllers and Data Fetchers"] --> Contracts["DTOs and Validation Contracts"]
    Contracts --> Services["Ticket, Device, RMM, and Read-Model Services"]
    Services --> Data["Repositories and Tenant Context"]
    Services --> Messaging["NATS and Execution Publishers"]
    Services --> Metrics["Micrometer Metrics"]
    Data --> Documents["Mongo Domain Documents"]
```

The tenant applications use the library together with the pinned OpenFrame OSS Library artifacts. The principal relationships are:

- `openframe-api-service-core` supplies API controllers, data fetchers, configuration, and GraphQL wiring.
- `openframe-data-mongo-common`, `openframe-data-mongo-sync`, and `openframe-data-mongo-reactive` supply documents, repositories, tenant isolation, and persistence infrastructure.
- `openframe-core` supplies common exceptions and argument-validation primitives.
- `openframe-stream-service-core` and NATS data components consume or publish execution and device events.
- `openframe-security-core` and `openframe-security-oauth` supply authenticated principals used by ticket and tenant-aware operations.

## Main Responsibilities

### API Data Contracts

The DTO layer provides stable API-facing representations and validated input objects:

- `OrganizationFilterOption` represents an organization identifier and display name for audit-log filters.
- `AddressDto` captures street, locality, region, postal code, and country values.
- `ContactPersonDto` captures a contact's name, title, phone, and email.
- `CreateSoftwareBundleInput` requires an action, bundle mode, at least one machine identifier, and optionally package selections and a start time.
- `UpdateSoftwareBundleInput` adds a required bundle identifier while retaining mode, machine, package, and scheduling fields.
- `TicketStatusTransitionRule` maps an existing ticket status to the statuses it may transition to.

Software bundle machine identifiers are constrained to subject-safe tokens containing only letters, digits, underscores, and hyphens. Bean Validation annotations perform structural checks before service-level rules run.

### Device Log Query Contract

`DeviceLogQueryArguments` carries machine and organization filters, inclusion and exclusion terms, a time range, and a cursor. `DeviceLogArgumentContract` is the shared pure validation and normalization boundary for device-log queries.

Its contract enforces the following behavior:

- At least one usable machine or organization identifier is required according to the selected contract variant.
- Distinct nonblank identifiers are capped at 50 per resource type.
- Inclusion and exclusion lists contain at most five usable terms, with each term limited to 256 UTF-16 code units.
- An omitted end time defaults to the evaluation time.
- An omitted start time defaults to a seven-day lookback for named devices and a one-day lookback for tenant-wide queries.
- The range must be ordered, must not exceed 30 days, and must fit signed 64-bit epoch nanoseconds.
- A cursor must decode to a positive signed-long timestamp.

`prepare` returns a `PreparedQuery` containing normalized IDs, effective times, nanosecond bounds, and the decoded cursor. Invalid input fails fast with an `IllegalArgumentException` containing the first contract violation.

```mermaid
flowchart TD
    Input["Device Log Arguments"] --> Validate["Validate IDs, Terms, Range, and Cursor"]
    Validate -->|"invalid"| Reject["Reject with Constraint Message"]
    Validate -->|"valid"| Normalize["Normalize Distinct Usable IDs"]
    Normalize --> Defaults["Apply Time Defaults"]
    Defaults --> Prepared["Prepared Query with Nanosecond Bounds"]
```

### Ticket Operations

Ticket services centralize behavior that must remain consistent across API callers:

- `TicketQueryService` finds tickets and performs cursor-based searches ordered by `createdAt` descending, with the ticket identifier providing resume position.
- `TicketActivityService` records general activity and distinguishes outbound messages from client messages through the awaiting-client timestamp.
- `TicketNumberService` allocates per-tenant sequential ticket numbers through the `ticket_number` sequence.
- `SystemTicketFields` builds a ticket from a system command without requiring a caller principal.
- `TicketFilterService` asynchronously loads status, organization, assignee, and tag options after validating administrator access.
- `TicketIdsForFilter` intersects tag and unread-message restrictions. It preserves the distinction between no restriction (`null`) and a filter that matches nothing (an empty list).
- `TicketResolverStamp` records whether the end user, the AI agent, or a technician resolved a ticket, including the appropriate display name.
- `TicketStalenessResolver` converts active or stale filters into status-specific and default time cutoffs. The default is 30 minutes through `TicketStalenessProperties`.
- `TicketStatisticsService` calculates counts by status, average resolution time, and an optional average rating provider.
- `TicketStatusHistoryMapper` snapshots both status names and kinds for durable audit history, while `TicketStatusHistoryService` deliberately swallows history-write failures so a transition is not undone by an audit failure.

Ticket operations use repositories and tenant-aware data services rather than embedding persistence details in controllers.

### RMM Command and Script Validation

`CommandExecutionService` creates one tenant-scoped `RUNNING` execution row per target machine for batch command dispatch and reads back the current rows for a batch. It records execution metadata such as shell, privilege level, timeout, initiator, dispatch time, and test-run state.

`ScriptPrivilegeValidator` permits `ELEVATED_USER` only when the supported platform list is exactly Windows. `ScriptTimeoutValidator` rejects nonpositive timeouts and enforces the configured maximum from `ScriptExecutionProperties`.

These validators protect both direct API requests and higher-level dispatch paths. They are intentionally separate from transport code so the same rules can be reused by GraphQL, REST, and internal service calls.

### Software Operations

The software service family covers inventory reads, package selection, dispatch, adoption, and update configuration:

- `DeviceSoftwareReadModelQuery` joins connected device-software rows with software-title aggregates, maps them to API responses, supports name search, and exposes package-manager-specific machine sets.
- `DeviceVulnerabilityReadModelQuery` derives device vulnerabilities from CVE references attached to device-software rows and can return affected installations, including operating-system-level CVEs.
- `TenantCveReadModelQuery` provides tenant-level CVE paging, sorting, search, affected-software details, customer counts, and machine lookup.
- `SoftwarePackageSelectionResolver` accepts either an explicit package manager and package name or a software identifier. For software-only selections it resolves the managing package from inventory.
- `SoftwareActionKindMapper` maps install, update, and adopt actions to the corresponding domain action kind.
- `PackageUpdateSettingsMapper` applies update-only settings, supplies seven-day and five-minute defaults, removes deadlines for force mode, and rejects update settings attached to non-update actions.
- `SoftwareDispatchService` verifies target devices, persists software execution rows, tokenizes script arguments, and publishes one NATS message per machine.
- `SoftwareAdoptionService` selects the latest adoption state per machine, reports in-progress or failed adoptions, and omits completed adoptions.

Software behavior is conditional on the relevant `openframe.rmm.software.enabled` and stream properties, so deployments can disable optional RMM capabilities without changing the API service assembly.

```mermaid
sequenceDiagram
    participant Caller as "API Caller"
    participant Resolver as "Package Selection Resolver"
    participant Dispatch as "Software Dispatch Service"
    participant Store as "Execution Repository"
    participant Nats as "NATS Publisher"
    participant Agent as "Device Agent"

    Caller->>Resolver: Submit software selection
    Resolver->>Resolver: Resolve explicit package or softwareId
    Caller->>Dispatch: Dispatch to machine IDs
    Dispatch->>Store: Create execution rows
    Dispatch->>Nats: Publish one message per machine
    Nats->>Agent: Deliver software script
    Agent-->>Nats: Return execution result
```

### Operating-System Update Policies

`OsUpdatePolicyDeviceChecker` is the single assignment rule for OS-update policies. A device must exist, must not be deleted, must have OS state, must be Windows, must be manageable, and must not already belong to another policy.

`OsUpdatePolicyValidator` validates policy names, restart deadlines and countdowns, install windows, release age, incident settings, and machine selections. It also rejects overlap with another policy and reports refused devices in field-level validation errors.

The key limits are:

- Named-device policy assignments are capped at 10 in diagnostic descriptions.
- Restart deadlines range from one second to 30 days.
- Restart countdowns range from 60 seconds to 30 minutes.
- Release age ranges from zero to 365 days.
- Install times use `HH:mm` and cannot have identical start and end values.

`WindowsReleaseParser` parses the endoflife.date Windows release list, converts `10.0.` build prefixes to the stored build representation, and preserves missing end-of-life dates. A non-array response is treated as broken input rather than an empty release list. `WindowsReleaseMetrics` increments a tenant-local source-failure counter when the release source fails. These components activate only when OS updates and OS-version support are enabled.

### Knowledge Base and Device Lifecycle Hooks

`KnowledgeBasePublishLifecycleListener` stamps `publishedAt` during Mongo conversion the first time an article is saved in the published state. Once set, the timestamp is preserved across later unpublish, republish, archive, and unarchive operations.

`DefaultDeviceStatusProcessor` is a conditional fallback component. It logs a status change when no application-specific `DeviceStatusProcessor` is registered, allowing service applications to add specialized behavior without replacing the library.

### Log Details Integration

`LokiLogDetailsService` is enabled when `openframe.tool-events.store` is `loki`. It resolves the current tenant, queries the Loki event repository by tool type, timestamp, and event identifier, maps the result to `LogDetails`, and logs a warning when no event is found. This keeps the API contract independent of the selected tool-event storage implementation.

## Request and Persistence Boundaries

The library follows a consistent boundary pattern:

1. Entry points deserialize API inputs into DTOs.
2. Bean Validation handles structural constraints such as required fields and safe identifier formats.
3. Library validators enforce cross-field and domain rules.
4. Services resolve the tenant from `TenantIdProvider` where the operation is tenant-sensitive.
5. Repository or publisher adapters perform persistence and delivery.
6. API response mappers expose stable DTOs rather than persistence documents.

Tenant identifiers are not emitted as metric tags by the Windows release metrics component because each tenant API is a separate scrape target. Ticket and RMM repository operations remain tenant-scoped through repository methods and the tenant provider.

## Configuration and Feature Gates

The most relevant feature properties are:

| Property | Effect |
|---|---|
| `openframe.tool-events.store` | Enables Loki-backed log details when set to `loki`. |
| `openframe.rmm.os-update.enabled` | Enables OS-update policy validation and device assignment. |
| `openframe.rmm.os-update.os-versions.enabled` | Enables Windows release parsing and source metrics together with OS updates. |
| `openframe.rmm.software.enabled` | Enables software selection, adoption, and read-model components. |
| `spring.cloud.stream.enabled` | Required with software enablement for software dispatch. |
| `openframe.tickets.staleness.default-minutes` | Sets the fallback ticket staleness threshold, defaulting to 30 minutes. |
| Script execution maximum timeout | Sets the upper bound enforced by `ScriptTimeoutValidator`. |

Feature conditions are implemented with Spring conditional annotations so optional services do not register incomplete beans.

## Dependency and Delivery Context

This tenant repository pins `com.openframe.oss:openframe-api-lib` to version `7.0.11` from OpenFrame OSS Library. The tenant builds the `openframe-api` service, whose application entry point is supplied by the tenant service assembly and whose API behavior is supplied in part by this library.

At deployment time, the API service is routed by the OpenFrame gateway under the `/api/**` path. The library itself does not define that gateway route; it supplies the API-domain implementation used after routing reaches the API service.

## Extension Points and Maintenance Guidance

- Prefer adding a domain validator or mapper when a rule is shared by multiple entry points.
- Keep tenant resolution in tenant-aware services and repositories; do not accept an arbitrary tenant identifier from an untrusted API caller.
- Add specialized device status processors as application beans rather than modifying the default no-op processor.
- Preserve the distinction between omitted filters and filters that produce no results.
- When changing ticket status behavior, update both the transition logic and the history mapping rules so audit snapshots remain meaningful.
- Keep software and OS-update rules centralized in their existing validators and checkers to avoid inconsistent assignment behavior.
- Treat malformed external release responses as failures, not as valid empty data.

## Source Component Index

The following source files are the primary implementation references for the behavior described above:

- [DeviceLogArgumentContract.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/device/DeviceLogArgumentContract.java)
- [TicketQueryService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/TicketQueryService.java)
- [SoftwareDispatchService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/SoftwareDispatchService.java)
- [OsUpdatePolicyValidator.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate/OsUpdatePolicyValidator.java)
- [WindowsReleaseParser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate/release/WindowsReleaseParser.java)
- [DeviceSoftwareReadModelQuery.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/DeviceSoftwareReadModelQuery.java)
- [TenantCveReadModelQuery.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/vulnerability/TenantCveReadModelQuery.java)
- [KnowledgeBasePublishLifecycleListener.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/knowledgebase/KnowledgeBasePublishLifecycleListener.java)
- [LokiLogDetailsService.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/LokiLogDetailsService.java)
