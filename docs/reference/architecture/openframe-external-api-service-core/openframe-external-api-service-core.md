# Openframe External Api Service Core

The Openframe External Api Service Core module is the reusable Spring MVC and domain-integration layer for OpenFrame's authenticated external REST API. It is supplied by the `com.openframe.oss:openframe-external-api-service-core` artifact at version `7.0.11` and runs in this repository's `openframe-external-api` service.

The module exposes customer, device, ticket, knowledge-base, log, tool, and integrated-tool proxy capabilities. It keeps the public REST contract at the boundary while delegating business rules, persistence, audit behavior, and tenant-aware operations to shared OpenFrame services from `openframe-api-lib` and the data modules.

## Module Responsibilities

- Define the external API's Spring MVC controllers and URL space.
- Resolve gateway-injected API-key identity into an `ApiCaller` value.
- Describe the API with grouped OpenAPI metadata and common responses.
- Normalize JSON timestamps to millisecond-precision UTC instants.
- Configure a bounded Apache HttpClient pool for integrated-tool proxy calls.
- Translate public request and domain objects through external DTOs and mappers.
- Enforce Fleet MDM proxy endpoint allow-lists and path safety when multi-tenancy is enabled.
- Preserve shared domain semantics for tickets, knowledge-base items, organizations, devices, logs, and tools.

## Runtime Context

The tenant service starts the module through the `ExternalApiApplication` entry point. The application and module are separate layers: the application supplies the runnable service, while this module supplies the external API configuration and controllers.

The module consumes the OpenFrame OSS Library artifact `com.openframe.oss:openframe-external-api-service-core:7.0.11`. It also participates in the tenant service's shared API, data, security, and core libraries. The external API is normally reached through the gateway at the `/external-api` server path.

```mermaid
flowchart LR
    Client["API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> External["External API Service"]
    External --> Controllers["External API Controllers"]
    Controllers --> Domain["Shared OpenFrame Domain Services"]
    Domain --> Data["MongoDB and Other Data Services"]
    External --> Tool["Integrated Tool Proxy"]
    Tool --> Fleet["Fleet MDM or Other Integrated Tool"]
```

## Request Processing

Every controller method that accepts an `ApiCaller` receives identity from headers injected by the gateway. `ExternalApiWebConfig` registers `ApiCallerArgumentResolver`, which reads `X-User-ID` and `X-API-Key-ID` and creates the caller context. Controllers use that context for logging and pass the user identity to principal-aware services where required.

The module does not treat the caller headers as a replacement for authentication. The gateway and external API security configuration establish the authenticated request; the resolver makes the already-established identity available to controller methods.

```mermaid
sequenceDiagram
    participant Client as "API Client"
    participant Gateway as "Gateway"
    participant MVC as "Spring MVC"
    participant Controller as "External Controller"
    participant Service as "Domain Service"

    Client->>Gateway: Request with X-API-Key
    Gateway->>MVC: Authenticated request with identity headers
    MVC->>MVC: Resolve ApiCaller from X-User-ID and X-API-Key-ID
    MVC->>Controller: Invoke validated controller method
    Controller->>Service: Apply filters, principal, and domain command
    Service-->>Controller: Domain result
    Controller-->>Client: External DTO response
```

## Configuration Components

### External API Jackson Configuration

`ExternalApiJacksonConfig` registers a Jackson serializer for `Instant`. Responses are serialized as ISO-8601 UTC strings truncated to milliseconds and always include three fractional digits, such as `2025-01-01T12:00:00.000Z`. This matches MongoDB's storage precision and prevents a newly written response from exposing nanoseconds that a subsequent read cannot reproduce.

Source: [ExternalApiJacksonConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/ExternalApiJacksonConfig.java)

### OpenAPI Configuration

`OpenApiConfig` publishes the `external-api` OpenAPI group. The group includes `/tools/**`, `/test/**`, and `/api/v1/**`, while excluding actuator and core API paths. The document describes API-key authentication through the `X-API-Key` header, the `/external-api` gateway server path, default rate-limit expectations, standard error statuses, and the device connectivity contract.

A global customizer adds shared `400`, `401`, `429`, and `500` responses to every documented operation. The API metadata currently identifies version `1.3.0`. Device lifecycle status and connectivity are intentionally separate: `PENDING`, `MANAGED`, `PENDING_DELETION`, `DELETED`, and `ARCHIVED` are lifecycle values, while `ONLINE` and `OFFLINE` are connectivity values.

Source: [OpenApiConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/OpenApiConfig.java)

### Tool Proxy HTTP Client

`ToolProxyHttpClientConfig` creates the Apache HttpClient used for outbound integrated-tool requests. Its defaults are:

| Setting | Value |
|---|---:|
| Connect timeout | 2 seconds |
| Response timeout | 25 seconds |
| Connection lease timeout | 3 seconds |
| Maximum connections per route | 20 |
| Maximum total connections | 50 |

The static factory also permits callers to create a client with different connect and response timeouts while preserving the connection-pool limits.

Source: [ToolProxyHttpClientConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/ToolProxyHttpClientConfig.java)

## Public API Areas

### Customers

`CustomerController` maps `/api/v1/customers` to the organization domain while exposing the product term “customer.” It supports:

- Cursor-paginated listing with category, employee-count, contract, status, activity-range, search, and sorting filters.
- Lookup by the public business customer identifier.
- Creation and partial update.
- A preflight check at `/{id}/can-archive`.
- Status changes between `ACTIVE` and `ARCHIVED`.

Archiving is rejected when the customer still has active devices. The controller uses `OrganizationQueryService`, `OrganizationCommandService`, and `OrganizationService`, then maps organization objects into customer responses. Internal database identifiers are not exposed as a second identifier concept.

Source: [CustomerController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/CustomerController.java)

### Devices

`DeviceController` maps `/api/v1/devices`. It provides:

- Cursor-paginated device listing with lifecycle status, connectivity, client-version, device-type, operating-system, customer, tag, and text-search filters.
- Optional tag expansion through `includeTags=true`.
- Device filter facets at `/filters`, including counts.
- Lookup by machine ID.
- Lifecycle updates to `DELETED` or `ARCHIVED`.
- Nickname updates, including clearing a nickname.

When tag loading fails during a list request, the controller logs the failure and returns the device response without tags rather than failing the entire page. `DeviceFilterItem`, `TagFilterItem`, and `DeviceTagResponse` define the filter-count and tag payload shapes.

Source: [DeviceController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/DeviceController.java)

### Tickets

`TicketController` maps `/api/v1/tickets` and delegates to the shared ticket services. It supports:

- Cursor-paginated listing and filter facets for status, customer, assignee, and tag.
- Status and tag catalogs, plus aggregate statistics.
- Ticket lookup, creation, and partial update.
- Lifecycle transitions with a target status and optional reason.
- Assignment and unassignment.
- Device and customer unlinking.
- Tag add/remove operations.
- Internal note creation, author-only update, and author-only deletion.

The controller resolves an `AuthPrincipal` from the API caller before principal-sensitive operations. Shared services retain ticket numbering, lifecycle validation, notifications, ownership checks, and the rule that a linked device must belong to the selected customer. `TicketsResponse`, `TicketStatusResponse`, `TicketFiltersResponse`, `TicketStatisticsResponse`, `TicketNoteResponse`, and related request types form the external contract.

Source: [TicketController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/TicketController.java)

### Knowledge Base

`KnowledgeBaseController` maps `/api/v1/knowledge-base`. It uses shared knowledge-base services so folder validation, article lifecycle, tags, assignments, and archive behavior match the dashboard. It supports:

- Listing root or nested items with type, article-status, tag, search, and cursor filters.
- Reading a folder or article with content, tags, and attachment metadata.
- Moving items while preventing cycles and article-as-parent targets.
- Adding and removing item tags.
- Listing folders and creating, renaming, or deleting folders.
- Moving children or archiving descendants when deleting a non-empty folder.
- Creating, updating, publishing, unpublishing, archiving, and restoring articles.
- Listing active or archived article tags.
- Creating attachment metadata and signed upload URLs.
- Generating signed download URLs and deleting attachments.

Articles are archived rather than hard-deleted. `KnowledgeBaseItemsResponse` carries opaque pagination data and a filtered count. Attachment creation is a two-step flow: register metadata, then PUT bytes to the returned signed URL using the declared content type.

Source: [KnowledgeBaseController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/KnowledgeBaseController.java)

### Logs

`LogController` maps `/api/v1/logs`. It provides filtered and cursor-paginated log listing, filter-option lookup, and detail lookup using the compound ingest-day, tool-type, event-type, timestamp, and tool-event-id coordinates.

The list and detail operations are annotated for audit recording. The list audit entry records the initial unfiltered view conditionally and includes the requested date, timestamp, tool, event, severity, organization, and search criteria. Detail access records the event, organization, and device where available.

Source: [LogController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/LogController.java)

### Integrated Tools

`ToolController` maps `/api/v1/tools`. It lists integrated tools with enabled, type, category, platform-category, text-search, and sorting filters, and exposes filter options. Tool responses can include URLs, credentials, architecture metadata, health and metrics settings, connection timeouts, and allowed proxy endpoints.

Tool views are recorded through `AuditRecorder` using `ToolCredentialParts`, so credential-bearing tool views participate in the platform's audit behavior.

Source: [ToolController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/ToolController.java)

### Integration Proxy

`IntegrationController` maps `/tools/{toolId}/**` and forwards supported HTTP methods to `RestProxyService`. It preserves the proxied response while translating known platform exceptions and converting unexpected runtime failures into an internal error.

The documented Fleet MDM integration supports an allow-listed subset of host, policy, query, and label operations. Fleet resources are scoped to the tenant and API-key owner. Unsupported endpoints return `ENDPOINT_NOT_ALLOWED`; missing tools or inaccessible resources return not-found errors; an unreachable or slow tool produces gateway-style `502` or `504` responses.

`FleetProxyGuard` adds the security boundary for the Fleet path. It rejects dot segments, embedded path separators, and path parameters before matching the configured method and endpoint allow-list. When multi-tenancy is enabled, it also requires a non-blank tenant ID from `TenantIdProvider`.

Sources: [IntegrationController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller/IntegrationController.java) and [FleetProxyGuard.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/service/FleetProxyGuard.java)

## DTO and Mapping Boundary

External request and response types isolate the public contract from internal persistence documents and shared service inputs. Examples include:

- Device filter and tag records with display labels and counts.
- Knowledge-base create, update, move, archive, tag, and attachment contracts.
- Ticket creation, update, transition, assignment, note, status, tag, statistics, and pagination contracts.
- Tool URL, API-key, credential, and integrated-tool response contracts.

`BaseRestMapper` is the common mapper base type. Controller-specific mappers transform shared query results and domain entities into external responses, keeping internal document types out of the REST boundary.

## Pagination, Validation, and Errors

Most collection endpoints use `limit` plus an opaque cursor returned in `pageInfo.endCursor`. Public cursors are decoded by `ExternalCursors`; malformed cursors are rejected as bad requests. Collection limits generally default to `20` and are capped at `100`.

Request records use Jakarta Bean Validation for required values and size constraints. Common OpenAPI responses document:

- `400` for invalid parameters, request bodies, or cursors.
- `401` for missing or invalid API keys.
- `403` for insufficient permissions or disallowed integration endpoints.
- `404` for missing resources.
- `409` for domain conflicts such as invalid lifecycle transitions or unsafe hierarchy changes.
- `429` for rate-limit exhaustion.
- `500` for internal failures.
- `502` and `504` for integrated-tool proxy reachability and timeout failures.

## Data and Dependency Relationships

The module is an upstream library dependency of the tenant's `openframe-external-api` application and relies on the OpenFrame OSS Library's shared API and data artifacts. At deployment time, the service is exposed through the OpenFrame gateway and uses the configured MongoDB, Redis, Kafka, NATS, and other platform services as required by the delegated domain services.

```mermaid
flowchart TD
    Config["External API Configuration"] --> Contract["OpenAPI and JSON Contract"]
    Web["API Caller Web Binding"] --> Controllers["REST Controllers"]
    Controllers --> Mappers["External Mappers and DTOs"]
    Controllers --> SharedApi["openframe-api-lib Services"]
    SharedApi --> Mongo["Mongo Data Services"]
    Controllers --> Proxy["Rest Proxy Service"]
    Proxy --> Guard["Fleet Proxy Guard"]
    Guard --> Fleet["Tenant-Scoped Fleet Endpoints"]
    Config --> Web
    Config --> Proxy
```

## Operational Notes

- Keep external API timestamps at millisecond precision to remain consistent with persisted values.
- Treat cursors as opaque values and reuse the cursor returned by `pageInfo.endCursor`.
- Use device `connectivity` for online and offline filtering; lifecycle `status` is a different dimension.
- Use the public customer identifier and device machine ID rather than internal database identifiers.
- For attachment uploads, use the signed URL and the same content type supplied during registration.
- Do not broaden Fleet proxy paths without updating the endpoint allow-list and reviewing path-segment validation.
- Keep API-key material out of application logs; tool-view auditing is handled by the shared audit components.

## Source and Version Provenance

This documentation describes the module implementation supplied by `com.openframe.oss:openframe-external-api-service-core:7.0.11`. The source links above point to the pinned OpenFrame OSS Library revision used for the supplied component definitions. The tenant repository publishes the runnable `openframe-external-api` service and consumes this library; the module itself is not implemented in the tenant repository.
