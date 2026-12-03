# Openframe Api Lib

## Purpose

Openframe Api Lib is the shared Java API-domain library consumed by the OpenFrame API service and related application modules. It is published by OpenFrame OSS Library as `com.openframe.oss:openframe-api-lib` and consumed by this repository at version `7.0.11`.

The module sits between transport-facing components and persistence or messaging infrastructure. It provides reusable request and response models, validation contracts, query services, lifecycle listeners, and RMM and ticket-domain policies. It is not a standalone application: Spring components become active when an importing service supplies the required repositories, domain documents, tenant context, configuration properties, and feature flags.

All source references in this document point to the OpenFrame OSS Library revision used to build the dependency.

## Architectural Role

Openframe Api Lib coordinates four kinds of API behavior:

- **Contracts and DTOs** — typed inputs and outputs for organization, audit, software-management, ticket, and device-log operations.
- **Read and query services** — tenant-aware access to tickets, installed software, vulnerabilities, and log details.
- **RMM policy and dispatch rules** — validation and preparation for commands, scripts, software actions, and Windows OS-update policies.
- **Ticket and persistence policies** — activity stamping, status-history recording, staleness resolution, publication timestamps, and sequential ticket numbering.

The library delegates storage and transport to OpenFrame data repositories and messaging abstractions. It deliberately keeps tenant resolution inside services that access tenant-scoped data, while callers remain responsible for authentication and higher-level authorization where indicated.

```mermaid
flowchart LR
    ApiService["OpenFrame API Service"] --> ApiLib["Openframe Api Lib"]
    ApiLib --> Contracts["DTOs and Validation Contracts"]
    ApiLib --> Queries["Query and Read Models"]
    ApiLib --> Policies["RMM and Ticket Policies"]
    Contracts --> Data["OpenFrame Data Repositories"]
    Queries --> Data
    Policies --> Data
    Policies --> Messaging["NATS and Execution Publishers"]
    ApiLib --> Core["OpenFrame Core Validation and Exceptions"]
```

## Runtime Boundaries

Openframe Api Lib is assembled into services rather than launched directly. The API service supplies Spring Boot configuration, GraphQL or REST adapters, authentication, and repository implementations. The data modules supply MongoDB documents and repositories. Core modules supply validation primitives and common exceptions. When software or OS-update features are disabled, the corresponding beans are excluded through `@ConditionalOnProperty`.

The principal runtime flow is:

```mermaid
sequenceDiagram
    participant Caller as "API Caller"
    participant Adapter as "API Adapter"
    participant Library as "Openframe Api Lib"
    participant Repository as "Tenant-Aware Repository"
    participant Bus as "NATS or Execution Bus"

    Caller->>Adapter: Submit query or operation
    Adapter->>Library: Validate and translate request
    Library->>Repository: Read or persist tenant-scoped state
    Repository-->>Library: Domain documents or results
    Library->>Bus: Publish execution when dispatch is required
    Library-->>Adapter: DTO, page, outcome, or validation error
    Adapter-->>Caller: API response
```

## Public API Areas

### Organization and Audit DTOs

`AddressDto` is an immutable record for street, city, state, postal code, and country fields. `ContactPersonDto` is an immutable record for a named contact, title, phone number, and email. `OrganizationFilterOption` is a mutable Lombok DTO containing an organization `id` and display `name`, suitable for organization selectors in log filters.

Sources: [AddressDto](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/organization/AddressDto.java), [ContactPersonDto](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/organization/ContactPersonDto.java), [OrganizationFilterOption](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/audit/OrganizationFilterOption.java).

### Software Bundle Inputs

`CreateSoftwareBundleInput` describes a new software action. It requires an action, bundle mode, and at least one machine ID. Machine IDs must be subject-safe tokens matching `^[A-Za-z0-9_-]+$`; nested package inputs are validated recursively and an optional `startAt` supports delayed execution.

`UpdateSoftwareBundleInput` has the same machine, package, mode, and scheduling concepts, but also requires a nonblank bundle `id`. Its action is intentionally absent because an update operates on an existing bundle's action.

These DTO constraints form the first validation boundary. Service-level resolvers then complete package selections, apply action-specific settings, and verify that target machines can receive work.

Source: [Software bundle inputs](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/rmm/software).

### Ticket Transition Rules

`TicketStatusTransitionRule` maps one source `TicketStatusDefinition` to the list of permitted destination definitions. It is a simple builder-compatible DTO used to expose or configure transition vocabulary without embedding transition execution logic.

Source: [TicketStatusTransitionRule](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/dto/ticket/TicketStatusTransitionRule.java).

## Device Logs

### Query Arguments

`DeviceLogQueryArguments` is an immutable carrier for machine IDs, organization IDs, include terms, exclude terms, an instant range, and a cursor. It is intentionally separate from transport types so GraphQL, REST, or other callers can share the same pure validation and preparation rules.

### Argument Contract and Query Preparation

`DeviceLogArgumentContract` centralizes the admissibility rules for device-log searches:

- Machine and organization identifiers are deduplicated for prepared queries.
- A request can address at most 50 distinct usable IDs per resource.
- Include and exclude lists allow at most five usable terms, with each term limited to 256 UTF-16 code units.
- A missing `to` defaults to the evaluation time.
- A missing `from` defaults to one day for tenant-wide searches or seven days when named machines are supplied.
- The range must be ordered and no longer than 30 days.
- Epoch nanosecond conversion must fit signed `long` values, including the inclusive end boundary.
- Cursors must decode to a positive signed-long timestamp, or be absent.

`prepare` validates the complete argument set, normalizes usable IDs, resolves effective timestamps, converts the range to nanoseconds, and returns a `PreparedQuery`. Invalid input fails fast with an `IllegalArgumentException` carrying the first constraint message. The alternate contract treats an empty machine-ID list as omitted, which is useful for query adapters that normalize empty collections.

```mermaid
flowchart TD
    Input["Device Log Arguments"] --> Validate["Validate IDs, terms, range, and cursor"]
    Validate -->|"Invalid"| Reject["Reject with constraint message"]
    Validate -->|"Valid"| Defaults["Resolve default from and to"]
    Defaults --> Normalize["Normalize IDs and convert timestamps"]
    Normalize --> Prepared["Prepared Query"]
```

Sources: [DeviceLogQueryArguments](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/device/DeviceLogQueryArguments.java), [DeviceLogArgumentContract](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/device/DeviceLogArgumentContract.java).

### Loki Log Details

`LokiLogDetailsService` is active when `openframe.tool-events.store=loki`. It obtains the current tenant from `TenantIdProvider`, looks up a tool event through `LokiLogEventRepository`, maps the result to `LogDetails`, and returns an `Optional`. A missing event is logged as a warning rather than converted into an exception.

Source: [LokiLogDetailsService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/LokiLogDetailsService.java).

## Ticket Services

### Search and Filtering

`TicketQueryService` provides tenant-context repository access for ticket lookup and search. Search uses a repository-built query and cursor pagination ordered by `createdAt` descending. The `afterTicketId` cursor resumes after the last returned ticket; the repository owns the compound ordering details.

`TicketFilterService` validates administrative access, then builds status, organization, assignee, and tag options concurrently with `CompletableFuture`. `TicketIdsForFilter` resolves the effective ticket ID restriction for tag and unread filters. It preserves an important distinction: `null` means no restriction, while an empty list means the active filter matched nothing. Unread lookup can use an optional `TicketUnreadMessagesProvider`; otherwise it reads notification state using a machine recipient for agents and a user recipient for other principals.

### Ticket Creation and Activity

`TicketNumberService` obtains the next per-tenant number from the `ticket_number` sequence. `SystemTicketFields` creates a ticket from system-command values without requiring a caller principal.

`TicketActivityService` records general activity, outbound-message activity, and client-message activity. Repository failures are logged and swallowed so activity bookkeeping does not break the primary ticket operation. `TicketStalenessProperties` exposes `openframe.tickets.staleness.default-minutes`, defaulting to 30 minutes. `TicketStalenessResolver` turns active or stale filters into status-specific and default cutoff instants.

### Status History and Resolution

`TicketStatusHistoryMapper` snapshots both status IDs, kinds, and names, together with actor and reason. Snapshotting names protects historical records from later vocabulary changes. `TicketStatusHistoryService` writes one history row per transition and deliberately swallows write failures so a successful transition remains successful.

`TicketResolverStamp` records whether the resolver is the synthetic `AI_AGENT` or a technician. For administrators it prefers the user's profile name and falls back to the token display name; for other actors it uses the token display name. `TicketUserNames` provides the shared display-name convention used for denormalized ticket fields.

`TicketStatisticsService` is administrator-only. It counts tickets by status, calculates total count, formats average resolution time as `HH:mm:ss`, and obtains an optional average rating from a pluggable `TicketRatingProvider`.

```mermaid
flowchart LR
    TicketInput["Ticket Operation"] --> Activity["Activity Service"]
    TicketInput --> Status["Status Transition"]
    Status --> Stamp["Resolver Stamp"]
    Status --> History["Status History"]
    TicketInput --> Number["Ticket Number Service"]
    Filter["Ticket Filters"] --> Query["Ticket Query Service"]
    Filter --> Restriction["Ticket IDs for Filter"]
    Query --> Mongo["Ticket Repository"]
    History --> Mongo
    Activity --> Mongo
```

Sources: [Ticket services](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/ticket).

## RMM Command, Script, and Software Operations

### Command Execution

`CommandExecutionService` creates one `RUNNING` execution row per target machine under a shared execution ID. Each row is tenant-scoped, records shell, privilege, timeout, initiator, dispatch time, and test-run state, and is persisted in bulk. `getBatchResults` reads the rows that exist for the requested machines and leaves still-running rows visible while agents have not reported outcomes.

### Script Validation

`ScriptPrivilegeValidator` permits `ELEVATED_USER` only when the supported-platform list is exactly `[WINDOWS]`; other privilege levels pass unchanged. `ScriptTimeoutValidator` accepts an omitted timeout, rejects nonpositive values, and enforces the configured maximum from `ScriptExecutionProperties`.

### Software Dispatch and Selection

`SoftwareActionKindMapper` translates install, update, and adopt actions into their corresponding domain action kinds. `PackageUpdateSettingsMapper` applies update-only settings, supplies defaults of a seven-day deadline and five-minute countdown, removes deadlines for force mode, and rejects settings attached to non-update actions.

`SoftwarePackageSelectionResolver` accepts either a complete package manager plus package name or a software ID alone. In the latter case it asks the software inventory service for the managing package and fills in manager, package name, and Homebrew type. Partial package descriptions are rejected.

`SoftwareDispatchService` verifies dispatchable devices, creates a batch execution record, tokenizes script arguments, and publishes one software message per machine through `SoftwareNatsPublisher`. It returns a generated execution ID when the caller does not supply one.

`SoftwareAdoptionService` finds the latest adoption state per device, filters completed adoptions, and reports adopting or failed outcomes. Delivery-engine failures are considered alongside persisted state failures.

### Software and Vulnerability Read Models

`DeviceSoftwareReadModelQuery` joins connected device-software rows to software-title aggregates. It returns Fleet-shaped software responses, supports name search, reports user-application-only devices, groups non-user-application installations by title, and extracts Homebrew cask tokens.

`DeviceVulnerabilityReadModelQuery` derives a device's CVE set from its device-software edges, loads matching vulnerability aggregates, and maps them to device responses. Installation details distinguish OS-level CVEs from vulnerabilities tied to installed software and include the installed version when available.

`TenantCveReadModelQuery` provides tenant-wide paginated CVE listing, existence and detail lookup, affected-software customer counts, and machine IDs for a CVE. It defaults to 20 rows per page, supports controlled sort-key aliases, and leaves severity and exploited filtering to its caller because the underlying projection does not carry those fields.

```mermaid
flowchart TD
    SoftwareRequest["Software Request"] --> Resolve["Resolve package selection"]
    Resolve --> Validate["Validate action, privilege, timeout, and devices"]
    Validate --> Record["Create execution rows"]
    Record --> Publish["Publish per-machine NATS messages"]
    Publish --> Agent["OpenFrame Agent"]
    Inventory["Software Read Model"] --> SoftwareQuery["Device Software Query"]
    SoftwareQuery --> Vulnerability["Device and Tenant Vulnerability Queries"]
```

Sources: [RMM command and script services](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm), [DeviceSoftwareReadModelQuery](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/software/DeviceSoftwareReadModelQuery.java), [TenantCveReadModelQuery](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/vulnerability/TenantCveReadModelQuery.java).

## Windows OS-Update Policies

The OS-update components are active only when `openframe.rmm.os-update.enabled=true`.

`OsUpdatePolicyDeviceChecker` is the single assignability rule used by both listing and save validation. A device must exist, not be deleted, have Windows as its platform, report manageable state, and not already belong to another policy. Legacy policies with no machine list are treated as naming no machines.

`OsUpdatePolicyValidator` validates policy names, device lists, restart deadlines, restart countdowns, install windows, release-age limits, incident settings, and policy conflicts. Important bounds include a restart deadline from one second through 30 days, a restart countdown from one through 30 minutes, and at most 365 days after release. It reports field-specific validation errors and rejects devices that fail the shared assignability rule.

When both OS-update and OS-version features are enabled, `WindowsReleaseParser` parses the endoflife.date Windows release list. It rejects non-array responses, skips entries without a cycle, strips the `10.0.` prefix from build values, and accepts that end-of-life may be either a date or a boolean. `WindowsReleaseMetrics` increments a source-failure counter for end-of-life data without tagging tenant IDs.

Sources: [OS-update policy components](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate), [Windows release components](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/rmm/osupdate/release).

## Knowledge-Base and Device Lifecycle Hooks

`KnowledgeBasePublishLifecycleListener` listens before Mongo conversion. On the first save of a published knowledge-base item it stamps `publishedAt`; later unpublish, republish, archive, and unarchive operations preserve that original instant.

`DefaultDeviceStatusProcessor` is a fallback component selected only when no other `DeviceStatusProcessor` exists. It logs the machine ID and new status, allowing a service to supply a richer post-processing implementation without replacing library code.

Sources: [KnowledgeBasePublishLifecycleListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/knowledgebase/KnowledgeBasePublishLifecycleListener.java), [DefaultDeviceStatusProcessor](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib/src/main/java/com/openframe/api/service/processor/DefaultDeviceStatusProcessor.java).

## Configuration and Feature Flags

The following properties control the conditional portions documented here:

| Property | Effect |
|---|---|
| `openframe.tool-events.store` | Activates Loki-backed log details when set to `loki`. |
| `openframe.rmm.software.enabled` | Activates software selection and adoption services. |
| `spring.cloud.stream.enabled` | Required with the software feature flag for software dispatch. |
| `openframe.rmm.os-update.enabled` | Activates OS-update policy checking and validation. |
| `openframe.rmm.os-update.os-versions.enabled` | Activates Windows release parsing and metrics together with OS updates. |
| `openframe.tickets.staleness.default-minutes` | Sets the fallback ticket staleness threshold, defaulting to 30 minutes. |

## Error and Consistency Semantics

- Bean validation handles structural DTO constraints before service-level rules run.
- Device-log preparation rejects the first violation and exposes its field-oriented message.
- OS-update validation aggregates field errors before rejecting the policy, then separately checks cross-policy conflicts and device assignability.
- Ticket activity and status-history writes are best-effort and do not fail the primary ticket operation when persistence throws.
- Tenant IDs are resolved through `TenantIdProvider` for tenant-scoped command, log, adoption, and repository operations.
- Read-model services intentionally shape domain projections for API use; they do not own transport pagination or caller-specific filters that are explicitly delegated to adapters.

## Dependency and Delivery Context

Openframe Api Lib is one of the Maven libraries supplied by OpenFrame OSS Library. This repository consumes it at the pinned version `7.0.11` and assembles it into the OpenFrame API application, alongside the API service-core, data, security, and messaging libraries. The library therefore supplies reusable behavior, while the tenant repository supplies application composition, deployment configuration, and runtime infrastructure.

For the source implementation, see the verified [OpenFrame OSS Library Openframe Api Lib directory](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-lib).
