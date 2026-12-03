# Openframe External Api Service Core

## Overview

The Openframe External Api Service Core module is the reusable Spring MVC and domain-integration layer for the OpenFrame External API. It is supplied by the `com.openframe.oss:openframe-external-api-service-core` library at version `7.0.11` and runs in this repository's `openframe/services/openframe-external-api` service through `ExternalApiApplication`.

The module exposes authenticated REST resources for customers, devices, tickets, knowledge-base content, logs, integrated tools, and tool-specific proxy requests. It deliberately delegates business rules to shared OpenFrame services rather than implementing a second domain model. This keeps behavior consistent with the dashboard and centralizes persistence, tenant isolation, lifecycle validation, audit recording, and response mapping.

## Responsibilities

The module is responsible for:

- Defining the external REST resource surface under `/api/v1` and `/tools`.
- Translating external request DTOs into shared `openframe-api-lib` commands, filters, pagination criteria, and sort inputs.
- Translating shared domain results into stable external response DTOs.
- Binding gateway-provided caller identity to controller method parameters.
- Publishing OpenAPI metadata, API-key security requirements, common responses, and the `/external-api` server prefix.
- Normalizing serialized `Instant` values to millisecond precision in UTC.
- Restricting integrated-tool proxy traffic, including Fleet MDM endpoint and path validation.
- Applying shared audit behavior to sensitive log and tool reads.

## Runtime Context

The tenant service assembles this module with shared libraries and infrastructure. The external API service consumes MongoDB-backed domain services, Redis and other platform configuration through the tenant deployment, while the gateway routes `/api-docs/**` to this service and exposes the public API under the `/external-api` server path.

```mermaid
flowchart LR
    Client["API Client"] --> Gateway["Openframe Gateway"]
    Gateway --> ExternalApi["External API Service"]
    ExternalApi --> Auth["Gateway Identity Headers"]
    ExternalApi --> Controllers["REST Controllers"]
    Controllers --> Domain["Shared OpenFrame Domain Services"]
    Domain --> Mongo["MongoDB Domain Data"]
    Controllers --> Proxy["Integrated Tool Proxy"]
    Proxy --> Tools["Fleet MDM and Other Tools"]
    ExternalApi --> Docs["OpenAPI and Swagger Metadata"]
```

The service is delivered as the `ghcr.io/flamingo-stack/openframe-oss-tenant/openframe-external-api` container by the tenant release workflow. The module itself is library code from [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), not a duplicate implementation in the tenant repository.

## Request Processing Model

Each controller receives an `ApiCaller` argument. `ExternalApiWebConfig` registers `ApiCallerArgumentResolver`, which reads the gateway-injected `X-User-Id` and `X-Api-Key-Id` headers. The controllers use these values for logging and, where required, resolve the user to an `AuthPrincipal` before invoking tenant-aware services.

```mermaid
sequenceDiagram
    participant Client as "API Client"
    participant Gateway as "Openframe Gateway"
    participant API as "External API"
    participant Resolver as "Caller Resolver"
    participant Service as "Shared Domain Service"
    participant Store as "Domain Store"

    Client->>Gateway: Request with X-API-Key
    Gateway->>Gateway: Authenticate API key and apply limits
    Gateway->>API: Forward request with identity headers
    API->>Resolver: Resolve ApiCaller
    Resolver-->>API: User ID and API key ID
    API->>Service: Validate, filter, and execute operation
    Service->>Store: Read or write tenant-scoped data
    Store-->>Service: Domain result
    Service-->>API: Domain result
    API-->>Client: External response
```

The gateway remains the source of API-key authentication and rate limiting. The external service documents the contract and consumes the resulting identity; it does not expose an alternate API-key verification flow in the shown core components.

## Configuration Components

### ExternalApiJacksonConfig

`ExternalApiJacksonConfig` registers a Jackson module that serializes every `Instant` as an ISO-8601 UTC string truncated to milliseconds, always including three fractional digits. For example, a whole-second timestamp is represented as `...05.000Z`. This prevents response differences between freshly created in-memory entities, which may contain nanoseconds, and MongoDB values stored at millisecond precision.

Source: [ExternalApiJacksonConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/ExternalApiJacksonConfig.java)

### OpenApiConfig

`OpenApiConfig` describes the public contract as **OpenFrame External API**, version `1.3.0`, and declares API-key authentication through the `X-API-Key` header. It documents the default rate limits of 100 requests per minute, 1,000 per hour, and 10,000 per day, along with the standard success and error status codes.

The configuration:

- Sets the server URL to `/external-api`, representing the Kubernetes gateway route.
- Defines the `external-api` grouped specification for `/tools/**`, `/test/**`, and `/api/v1/**`.
- Excludes `/actuator/**` and `/api/core/**` from that group.
- Adds common `400`, `401`, `429`, and `500` responses to every grouped operation.
- Records the device API contract change in version `1.3.0`: lifecycle status and connectivity are separate concepts, so online and offline filtering belongs in `connectivity` rather than `statuses`.

Source: [OpenApiConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/OpenApiConfig.java)

### ToolProxyHttpClientConfig

`ToolProxyHttpClientConfig` creates the pooled Apache HTTP client used by tool proxy operations. Its defaults are:

| Setting | Default |
| --- | ---: |
| Connection timeout | 2 seconds |
| Response timeout | 25 seconds |
| Connection lease timeout | 3 seconds |
| Maximum connections per route | 20 |
| Maximum total connections | 50 |

The public `create` factory also allows tests or specialized callers to construct a client with different connection and response timeouts.

Source: [ToolProxyHttpClientConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/ToolProxyHttpClientConfig.java)

## API Resources

### Customer Management

`CustomerController` exposes `/api/v1/customers`. In the external contract, a customer is the product-facing representation of an organization and the exposed identifier is the business organization identifier, not the internal database identifier.

Supported operations include:

- `GET /api/v1/customers` for cursor-paginated listing.
- `GET /api/v1/customers/{id}` for one customer.
- `POST /api/v1/customers` to create a customer.
- `PUT /api/v1/customers/{id}` for partial updates.
- `GET /api/v1/customers/{id}/can-archive` to test whether all associated devices are archived or deleted.
- `PATCH /api/v1/customers/{id}/status` to activate or archive a customer.

Listing supports category, employee range, active-contract state, customer status, activity date range, text search, limit, cursor, and controlled sorting by name, creation time, or update time. Archiving an organization with active devices is rejected by the shared organization command service.

Source: [CustomerController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/CustomerController.java)

### Device Management

`DeviceController` exposes `/api/v1/devices` and delegates to shared device and tag services.

Supported operations include:

- `GET /api/v1/devices` for cursor-paginated devices.
- `GET /api/v1/devices/{machineId}` for a device and its tags.
- `GET /api/v1/devices/filters` for available filter facets and counts.
- `PATCH /api/v1/devices/{machineId}` to set `DELETED` or `ARCHIVED` status.
- `PATCH /api/v1/devices/{machineId}/nickname` to set or clear a nickname.

Filters cover lifecycle statuses, telemetry connectivity, outdated client state, device type, operating system, customer, tag keys, tag values, and free-text search. `includeTags=true` enriches list results with `DeviceTagResponse` values. If tag enrichment fails, the controller logs the failure and returns the device response without tags rather than failing the complete device list.

Lifecycle status values are `PENDING`, `MANAGED`, `PENDING_DELETION`, `DELETED`, and `ARCHIVED`. `ONLINE` and `OFFLINE` are connectivity values and must be supplied through `connectivity`.

Source: [DeviceController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/DeviceController.java)

The device filter DTOs represent facet values and counts:

- `DeviceFilterItem` contains a value, display label, and matching-device count.
- `TagFilterItem` contains a tag key, tag value, and matching-device count.
- `DeviceTagResponse` contains the tag definition, assigned values, creation timestamp, and assigning user.

Sources: [DeviceFilterItem.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/dto/device/DeviceFilterItem.java), [TagFilterItem.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/dto/device/TagFilterItem.java), and [DeviceTagResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/dto/device/DeviceTagResponse.java)

### Ticket Management

`TicketController` exposes `/api/v1/tickets` and uses shared ticket services for numbering, lifecycle transitions, notifications, filters, tags, notes, statistics, and tenant-aware reads.

Supported operations include:

- List tickets with status, customer, assignee, tag, search, cursor, and sort filters.
- Read ticket filter options, lifecycle statuses, tags, and statistics.
- Read, create, and partially update tickets.
- Transition a ticket to an allowed status.
- Assign or unassign a ticket.
- Link or unlink devices and customers.
- Add, update, and delete internal notes.
- Add or remove ticket tags.

Creating or updating a ticket validates referenced customers, devices, assignees, statuses, and tags. If both a device and customer are supplied, the shared service verifies that the device belongs to that customer. Status changes are separate from ordinary updates and must use `POST /api/v1/tickets/{id}/transition`. Note edits and deletion are restricted to the note author.

Response DTOs cover ticket pages, statuses, tags, owners, notes, attachments, filter options, and aggregate statistics. Statistics include total tickets, counts per status, average resolution time, and average rating.

Source: [TicketController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/TicketController.java)

### Knowledge Base

`KnowledgeBaseController` exposes `/api/v1/knowledge-base`. It runs the shared knowledge-base domain services on behalf of the API-key owner, preserving dashboard behavior for folder validation, article lifecycle, assignments, tags, and attachments.

The resource surface is organized as follows:

| Area | Operations |
| --- | --- |
| Items | List items, read one item, move an item, add or remove a tag |
| Folders | List folders, create, rename, and delete with `MOVE` or `ARCHIVE` child handling |
| Articles | List archived articles, create, update, publish, unpublish, archive, and unarchive |
| Tags | List active or archived tags, optionally scoped to a folder subtree |
| Attachments | Register an upload, get a signed download URL, and delete an attachment |

Item listing is cursor-paginated, returns folders before articles, and omits article content until an individual item is read. Archived articles are excluded from normal item listing and are exposed through `/articles/archived`. Folders are hard-deleted, while articles use `ARCHIVED` as a terminal state. Moving a folder into itself or a descendant is rejected.

Attachment creation registers metadata and returns a short-lived signed upload URL. The client must upload bytes to that URL using the declared content type. Download also returns a short-lived signed URL. Request DTOs validate names, content sizes, file sizes, tag assignment limits, and article assignment lists.

Source: [KnowledgeBaseController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/KnowledgeBaseController.java)

### Logs and Audit

`LogController` exposes `/api/v1/logs` for filtered, cursor-paginated log access. Filters include calendar date range, timestamp range, tool types, event types, severities, customer IDs, device ID, and text search. `GET /api/v1/logs/filters` returns available filter values, and `GET /api/v1/logs/details` retrieves a specific event using its ingest day, tool type, event type, timestamp, and tool event ID.

The list and detail operations use `@Audited` metadata. Initial list reads and detail reads record distinct audit actions, with customer and device context attached when available. Missing details produce a not-found response rather than an empty success response.

Source: [LogController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/LogController.java)

### Integrated Tools

`ToolController` exposes `/api/v1/tools` and returns configured integrated tools with optional enabled, type, name/description search, category, platform category, and sort filters. `GET /api/v1/tools/filters` provides filter choices.

Tool responses can include URLs, credentials, enabled state, architecture layer metadata, health-check settings, timeouts, metrics paths, and the list of endpoints permitted through the integration proxy. Tool reads are recorded through `AuditRecorder` using `ToolCredentialParts`, which ensures credential-related views are auditable.

Source: [ToolController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/ToolController.java)

### Integration Proxy

`IntegrationController` exposes a controlled pass-through under `/tools/{toolId}/**` for GET, HEAD, POST, PUT, PATCH, DELETE, and OPTIONS requests. It forwards the request path, method, and optional body to `RestProxyService` and maps failures to stable external errors:

- `403` when the endpoint is not allowed for the selected tool.
- `404` when the tool or requested tenant-scoped resource is unavailable.
- `502` when the tool cannot be reached.
- `504` when the tool does not respond before the configured timeout.

The documented Fleet MDM integration supports a restricted subset of hosts, policies, queries, and labels endpoints. Fleet results are scoped to the API-key owner's devices and objects. Live query execution is accepted, but its results cannot be read through this API.

Source: [IntegrationController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/IntegrationController.java)

## Fleet Proxy Security

`FleetProxyGuard` protects the Fleet tool path when multi-tenancy is enabled. It performs four checks:

1. It recognizes the Fleet tool identifier before applying Fleet-specific rules.
2. It rejects paths containing dot segments, embedded separators, or path parameters, preventing traversal and ambiguous path interpretation.
3. It matches the HTTP method and normalized tool path against configured allowed endpoints.
4. It requires a non-blank tenant ID from `TenantIdProvider` before a guarded Fleet request proceeds.

Disallowed methods and paths raise `ENDPOINT_NOT_ALLOWED`. A missing tenant context is treated as an internal configuration error. This guard complements the integration controller and prevents a generic proxy from becoming an unrestricted Fleet API tunnel.

Source: [FleetProxyGuard.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/service/FleetProxyGuard.java)

## Data and Contract Conventions

### Cursor Pagination

Collection endpoints use opaque, base64-encoded cursors supplied through `cursor` and returned through `pageInfo.endCursor`. Most list endpoints accept a default limit of 20 and a maximum of 100. Ticket cursors are ticket IDs internally, but clients should treat returned cursors as opaque contract values. Invalid cursors are rejected with `400`.

### Validation and Errors

Request records use Jakarta Bean Validation for required values, maximum lengths, positive file sizes, and bounded list sizes. Controllers and shared services provide resource-specific `404`, conflict, and authorization errors. OpenAPI adds common `400`, `401`, `429`, and `500` responses to the grouped specification.

### Identity and Tenant Scope

The external API receives caller identity from the gateway and resolves it through `ApiCaller`. Ticket and knowledge-base operations additionally resolve an `AuthPrincipal` to invoke shared owner-aware services. Tool proxy requests use the tenant provider to enforce tenant scope for Fleet resources. Internal IDs are not casually exposed where the external contract has a business identifier, as shown by customer IDs and device machine IDs.

### Mapping Boundary

`BaseRestMapper` is the common superclass for external REST mappers. Controllers construct shared filter and command objects, call domain services, and map results into external DTOs. This boundary isolates API naming and compatibility decisions from the internal domain documents and service APIs.

Source: [BaseRestMapper.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/mapper/BaseRestMapper.java)

## Dependencies and Integration Points

The module depends on these logical layers supplied by the OpenFrame OSS Library:

- `openframe-api-lib` for organization, device, ticket, knowledge-base, log, tool, filtering, and command services.
- `openframe-core` for shared errors, HTTP header constants, validation, and utility behavior.
- `openframe-data-mongo-common` and Mongo repositories for domain documents and persistence services.
- `openframe-security-core` and `openframe-security-oauth` for shared authentication and principal abstractions.
- Tenant gateway configuration for API-key authentication, rate limiting, routing, and identity headers.
- Integrated tool clients and the pooled HTTP client for `/tools` proxy operations.

At runtime, the principal flow is:

```mermaid
flowchart TD
    Request["External Request"] --> GatewayAuth["Gateway API-Key Authentication"]
    GatewayAuth --> Identity["X-User-Id and X-Api-Key-Id"]
    Identity --> Resolver["ApiCallerArgumentResolver"]
    Resolver --> Controller["Resource Controller"]
    Controller --> Filter["External Filter or Command Mapping"]
    Filter --> Shared["openframe-api-lib Services"]
    Shared --> Tenant["Tenant-Aware Data Services"]
    Tenant --> Response["Mapped External DTO"]
```

## Operational Considerations

- Keep gateway and external-service route configuration aligned with the `/external-api` OpenAPI server URL.
- Treat `X-User-Id` and `X-Api-Key-Id` as gateway-derived identity headers and do not accept caller-controlled substitutes from an untrusted network path.
- Preserve millisecond timestamp serialization when changing API DTOs or Jackson configuration; clients may compare timestamps across write and read responses.
- Use the documented filter enums and business identifiers. In particular, use device `connectivity` for online and offline state and use `statuses` only for lifecycle state.
- Avoid bypassing shared domain services from new controllers. They enforce tenant ownership, cross-resource consistency, lifecycle rules, notifications, and audit behavior.
- Keep Fleet proxy allowlists narrow and review endpoint changes together with tenant isolation behavior.
- Remember that proxy response behavior is time-bounded by the pooled HTTP client and can surface as `502` or `504` to API consumers.

## Web Boundary Components

`ExternalApiWebConfig` installs `ApiCallerArgumentResolver` into Spring MVC. The resolver supports parameters of type `ApiCaller` and constructs the value from `X-User-Id` and `X-Api-Key-Id`. It does not perform authentication itself; that responsibility remains with the gateway and the service security configuration.

Sources: [ExternalApiWebConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/web/ExternalApiWebConfig.java) and [ApiCallerArgumentResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/web/ApiCallerArgumentResolver.java)

## DTO Catalog

The external DTOs form the compatibility boundary between HTTP payloads and shared domain objects.

- **Device DTOs:** `DeviceFilterItem`, `TagFilterItem`, and `DeviceTagResponse` represent filter facets, counts, and assigned tag metadata.
- **Knowledge-base request DTOs:** `CreateArticleRequest`, `CreateFolderRequest`, `CreateKnowledgeBaseAttachmentRequest`, `MoveKnowledgeBaseItemRequest`, `RenameFolderRequest`, `UnarchiveArticleRequest`, and `UpdateArticleRequest` validate mutations and attachment declarations.
- **Knowledge-base response DTOs:** `KnowledgeBaseItemsResponse`, `KnowledgeBaseTagResponse`, `KnowledgeBaseAttachmentResponse`, `KnowledgeBaseAttachmentUploadResponse`, and `KnowledgeBaseAttachmentDownloadResponse` represent item pages, tags, stored metadata, and signed transfer URLs.
- **Ticket request DTOs:** `CreateTicketRequest`, `UpdateTicketRequest`, `TransitionTicketRequest`, `AssignTicketRequest`, and `TicketNoteRequest` describe ticket mutations, transitions, assignments, and internal notes.
- **Ticket response DTOs:** `TicketsResponse`, `TicketFiltersResponse`, `TicketFilterOptionResponse`, `TicketStatusResponse`, `TicketTagResponse`, `TicketNoteResponse`, `TicketOwnerResponse`, `TicketStatisticsResponse`, and `TicketAttachmentResponse` represent ticket data and supporting views.
- **Tool DTOs:** `ToolResponse`, `ToolUrlResponse`, `ToolCredentialsResponse`, and `ToolApiKeyResponse` expose configured integration metadata and credential shape to the authorized caller.

The DTOs use records for compact immutable request and option values, and Lombok-backed mutable response classes where nested response assembly and mapper construction require it. Validation annotations are part of the HTTP contract and should be preserved when extending fields.

## Source and Version Reference

The documented implementation comes from `com.openframe.oss:openframe-external-api-service-core:7.0.11`, with source files linked to the OpenFrame OSS Library commit used by the provided component snapshot. The tenant service consumes this artifact and publishes the external API container as part of the Openframe OSS Tenant delivery chain.
