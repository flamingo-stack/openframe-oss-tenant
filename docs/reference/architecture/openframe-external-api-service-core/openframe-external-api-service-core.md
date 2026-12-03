# Openframe External Api Service Core

## Purpose

The Openframe External Api Service Core module implements the REST-facing external API used by API-key clients. It is supplied by the `com.openframe.oss:openframe-external-api-service-core` library at version `7.0.11` and runs in this repository's `openframe-external-api` service.

The module exposes customer, device, ticket, knowledge-base, log, and integrated-tool operations. It keeps the external contract separate from internal domain objects through request and response DTOs, mappers, cursor utilities, and service-layer delegation. The controllers reuse shared OpenFrame domain services, so API-key access follows the same business rules as the dashboard wherever the implementation explicitly delegates to those services.

The application entry point that hosts this module is `openframe.external.ExternalApiApplication` from the `openframe-external-api` application module.

## Architectural Overview

```mermaid
flowchart LR
    Client["API Key Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> ExternalApi["External API Service"]
    ExternalApi --> Security["API Caller Identity"]
    ExternalApi --> Controllers["REST Controllers"]
    Controllers --> Dto["Request and Response DTOs"]
    Controllers --> Domain["Shared OpenFrame Domain Services"]
    Domain --> Data["MongoDB and Shared Data Services"]
    Controllers --> Proxy["Integrated Tool Proxy"]
    Proxy --> Tools["Fleet MDM and Other Tools"]
```

The gateway authenticates the `X-API-Key` request and injects the user and API-key identity headers consumed by this module. The external API controllers then translate HTTP input into shared service inputs, apply external pagination and mapping rules, and return contract-specific responses.

## Runtime Request Flow

```mermaid
sequenceDiagram
    participant Client as "API Key Client"
    participant Gateway as "Gateway"
    participant Api as "External API"
    participant Resolver as "Caller Resolver"
    participant Controller as "Resource Controller"
    participant Service as "Domain Service"

    Client->>Gateway: Request with X-API-Key
    Gateway->>Gateway: Authenticate and apply rate limits
    Gateway->>Api: Forward request and identity headers
    Api->>Resolver: Resolve X-USER-ID and X-API-KEY-ID
    Resolver-->>Controller: ApiCaller
    Controller->>Service: Validate, query, or mutate domain data
    Service-->>Controller: Domain result
    Controller-->>Client: Mapped JSON response
```

## API Contract and Security

### Authentication

OpenAPI documents API-key authentication through the `X-API-Key` header. The configured format is `ak_keyId.sk_secretKey`. The gateway is responsible for authenticating the key and injecting:

- `X-USER-ID`, consumed as the authenticated user identity.
- `X-API-KEY-ID`, consumed as the key identity for logging and audit context.

`ApiCallerArgumentResolver` binds these headers into controller parameters of type `ApiCaller`. `ExternalApiWebConfig` registers the resolver with Spring MVC. Controllers use the resolved caller for observability, while operations that need a full domain principal resolve the caller's user ID through `ApiKeyPrincipalResolver`.

### OpenAPI Documentation

`OpenApiConfig` creates the OpenAPI document titled `OpenFrame External API`, advertises the `/external-api` gateway server, and declares the `ApiKeyAuth` security scheme. The external API group includes `/tools/**`, `/test/**`, and `/api/v1/**`, while excluding actuator and core API paths.

The configuration also adds common responses to every documented operation:

- `400` for invalid parameters, request bodies, or cursors.
- `401` for a missing or invalid API key.
- `429` for rate-limit exhaustion.
- `500` for an internal server error.

The documented default rate limits are 100 requests per minute, 1,000 per hour, and 10,000 per day. Actual limits remain controlled by API-key configuration and the gateway deployment.

### Audit and Error Behavior

Resource controllers use typed not-found and validation exceptions so the service's standard error model can produce `ErrorResponse` payloads. Log reads use `@Audited` annotations for list and detail access, and tool reads record credential-view audit information through `AuditRecorder`.

The public API describes standard HTTP outcomes including `400`, `401`, `403`, `404`, `409`, `429`, `500`, `502`, and `504`. The exact availability of a status depends on the operation and the shared exception handlers.

## Resource Controllers

### Customer Management

`CustomerController` exposes the organization domain under the product-facing name “customer” at `/api/v1/customers`.

Supported operations include:

- Cursor-paginated listing with category, employee-count, contract, status, activity-range, and text-search filters.
- Retrieval by the business customer identifier. The internal database identifier is not exposed as a second identifier.
- Creation and partial update.
- Archive eligibility checks through `/{id}/can-archive`.
- Status changes between active and archived through `/{id}/status`.

The controller delegates querying and commands to `OrganizationQueryService`, `OrganizationCommandService`, and `OrganizationService`, then uses `CustomerMapper` to create the external response. Archiving is rejected when active devices remain associated with the customer.

### Device Management

`DeviceController` exposes `/api/v1/devices` for device inventory and lifecycle operations.

The list endpoint supports filters for:

- Lifecycle status: `PENDING`, `MANAGED`, `PENDING_DELETION`, `DELETED`, and `ARCHIVED`.
- Connectivity: `ONLINE` or `OFFLINE`.
- Client version support through `clientOutdated`.
- Device type, operating system, customer, tag key, tag value, and free-text search.

Results use cursor pagination with a default limit of 20 and a maximum of 100. `includeTags=true` loads device tags in a separate operation. If the tag lookup fails, the controller logs the failure and returns device results without tags rather than failing the entire list request.

Additional operations retrieve a device by machine ID, return counted filter facets, update lifecycle status, and set or clear a nickname. `DeviceService`, `DeviceFilterService`, and `TagService` provide the domain operations; `DeviceMapper` produces the external DTOs.

`DeviceFilterItem` represents a counted filter option, while `TagFilterItem` represents a counted key-value tag option. `DeviceTagResponse` represents a tag assigned to a device, including its key, description, color, values, creation time, and assigning user.

### Ticket Management

`TicketController` exposes `/api/v1/tickets` and delegates to the shared ticket services from `openframe-api-lib`.

The controller supports:

- Cursor-paginated ticket listing with status, customer, assignee, tag, search, and sort filters.
- Filter options, lifecycle statuses, tags, and aggregate statistics.
- Ticket retrieval with tags, notes, attachments, and available transitions.
- Creation and partial updates.
- Lifecycle transitions with an optional reason.
- Assignment and unassignment.
- Device and customer unlinking.
- Tag addition and removal.
- Internal note creation, author-only update, and author-only deletion.

`ApiKeyPrincipalResolver` converts the caller's user identity into an `AuthPrincipal`, which is passed into ticket services and read services. This preserves tenant and authorization behavior shared with the dashboard. When both a device and customer are supplied, the domain service verifies that the device belongs to that customer.

The ticket DTOs model the public contract rather than exposing persistence objects. Important contract types include `TicketsResponse`, `TicketStatusResponse`, `TicketTagResponse`, `TicketOwnerResponse`, `TicketStatisticsResponse`, `TicketNoteResponse`, and `TicketAttachmentResponse`.

### Knowledge Base Management

`KnowledgeBaseController` exposes `/api/v1/knowledge-base` for folders, articles, tags, and attachments.

#### Items and Folders

- `/items` lists folders and articles with cursor pagination, parent filtering, type, article status, tag, and search filters.
- `/items/{id}` returns a complete item, including article content, tags, and attachment metadata.
- `/items/{id}/move` reparents an item while preventing self-descendant folder cycles.
- `/folders` returns the flat folder collection used to build a tree from `parentId`.
- Folder creation, rename, and deletion are supported.
- Deleting a non-empty folder requires a child action: move children to another folder or the root, or archive articles and remove subfolders.

#### Articles and Tags

Articles can be created, partially updated, published, unpublished, archived, and restored. Active listings omit archived articles; archived articles are available through `/articles/archived`. Article creation can assign customer, device, ticket, article, and tag relationships. Tag operations add or remove a tag from an item, and tag listing can be scoped to a folder subtree or archived articles.

#### Attachments

Attachment handling is a two-step signed-URL flow:

1. `POST /articles/{id}/attachments` registers metadata and returns an upload URL.
2. The client uploads file bytes with `PUT` to the returned URL using the declared content type.
3. `GET /attachments/{attachmentId}/download-url` returns a short-lived download URL.
4. `DELETE /attachments/{attachmentId}` removes the metadata and stored file.

`CreateKnowledgeBaseAttachmentRequest` requires a file name and positive file size. `KnowledgeBaseAttachmentUploadResponse`, `KnowledgeBaseAttachmentDownloadResponse`, and `KnowledgeBaseAttachmentResponse` keep upload URLs separate from persistent attachment metadata.

### Log Access

`LogController` exposes `/api/v1/logs` for searchable, filterable audit and tool-event log access.

The list operation supports date ranges, timestamp ranges, tool types, event types, severity, customer, device, search, cursor, and sort direction. `/filters` returns available filter values. `/details` retrieves a specific event using its ingest day, tool type, event type, timestamp, and tool event ID.

List and detail reads are audited with distinct audit actions. `LogService` and `LogDetailsService` perform the queries, while `LogMapper` translates results to `LogsResponse`, `LogFilterResponse`, and `LogDetailsResponse`.

### Integrated Tool Inventory

`ToolController` exposes `/api/v1/tools` and `/api/v1/tools/filters`.

Tool listing can filter by enabled state, type, category, platform category, and search text, and can sort by a selected field. The response includes tool identity, URLs, classification, health and timeout configuration, allowed proxy endpoints, and credential configuration. Credential views are recorded through `AuditRecorder` and `ToolCredentialParts`.

The DTO family includes `ToolResponse`, `ToolUrlResponse`, `ToolCredentialsResponse`, and `ToolApiKeyResponse`. These types describe integration metadata and credentials returned by the underlying tool service; clients should treat credential fields as sensitive.

### Integrated Tool Proxy

`IntegrationController` exposes a method-preserving proxy at `/tools/{toolId}/**`. It accepts GET, HEAD, POST, PUT, PATCH, DELETE, and OPTIONS requests, forwards the path and optional body to `RestProxyService`, and returns the proxied response.

The proxy documents a Fleet MDM integration at paths beginning with `/tools/fleetmdm-server/api/latest/fleet`. Supported Fleet areas include hosts, policies, queries, and labels. The endpoint intentionally limits the exposed Fleet surface and scopes objects to the API-key owner's devices and tenant.

Responses include:

- `403` when the endpoint is not allowed.
- `404` when the tool or requested resource is unavailable to the caller.
- `502` when the integrated tool cannot be reached.
- `504` when the tool does not respond before the timeout.

`FleetProxyGuard` provides the security boundary for Fleet requests. It checks that multi-tenancy protection is enabled, validates the tool identifier, rejects dot segments, embedded separators, and path parameters, and matches the method and path against configured allowed endpoints. It also obtains a non-blank tenant ID before a guarded Fleet request proceeds.

## Configuration Components

### Timestamp Serialization

`ExternalApiJacksonConfig` registers a Jackson serializer for `Instant`. Every timestamp is truncated to milliseconds and rendered as an ISO-8601 UTC string with exactly three fractional digits, such as `2024-01-15T10:00:00.000Z`. This prevents a newly created in-memory value with nanosecond precision from disagreeing with the millisecond precision persisted by MongoDB.

### Tool Proxy HTTP Client

`ToolProxyHttpClientConfig` supplies the pooled Apache HTTP client used for integrated-tool proxying. Its defaults are:

| Setting | Default |
|---|---:|
| Connection timeout | 2 seconds |
| Response timeout | 25 seconds |
| Connection lease timeout | 3 seconds |
| Maximum connections per route | 20 |
| Maximum connections total | 50 |

The static `create` method allows callers or tests to construct a client with alternate connection and response timeouts while retaining the pool limits.

### OpenAPI Server and Grouping

The OpenAPI server is represented as `/external-api`, matching the gateway route. The grouped documentation includes external API and tool proxy paths while excluding internal core APIs and actuator endpoints. This keeps the public contract focused on API-key consumers.

## Pagination, Validation, and Mapping

Most collection endpoints use cursor pagination. Clients should treat cursors as opaque values and send the value returned in `pageInfo.endCursor` as the next request's `cursor`. `ExternalCursors` decodes the external representation and rejects unreadable cursors with `400`; ticket cursors use the stricter ticket-specific decoder.

Request records use Jakarta Bean Validation for required fields, maximum lengths, positive sizes, and bounded page sizes. Controllers convert validated requests into shared command or filter objects. Mappers then convert domain results into external response types, preventing internal persistence identifiers and implementation details from leaking into the public API.

`BaseRestMapper` is the common mapper base type. It currently contains no behavior, but provides a shared extension point for resource-specific REST mappers.

## Dependencies and Ownership

The module is assembled from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-external-api-service-core:7.0.11`. Its controllers depend on shared OpenFrame API services, data documents, audit services, security primitives, and tenant services supplied by the other OpenFrame library artifacts consumed by this repository.

The source implementation for the core configuration and controllers is maintained in the library repository:

- [ExternalApiJacksonConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/ExternalApiJacksonConfig.java)
- [OpenApiConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/OpenApiConfig.java)
- [ToolProxyHttpClientConfig](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/config/ToolProxyHttpClientConfig.java)
- [External API controllers](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/controller)
- [External API DTOs](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-external-api-service-core/src/main/java/com/openframe/external/dto)

## Operational Considerations

- Route external requests through the gateway so API-key authentication, identity-header injection, and rate limiting are consistently applied.
- Keep API keys and tool credentials out of application logs and client-side storage.
- Configure Fleet allowed endpoints deliberately; the guard is intended to deny unapproved methods and paths by default.
- Monitor proxy failures separately from domain-service failures because `502` and `504` indicate downstream tool issues.
- Preserve cursor values exactly between requests and do not construct cursors from internal database identifiers unless the endpoint explicitly documents that behavior.
- Treat the millisecond timestamp format as part of the external contract.

## Component Summary

| Area | Core components | Responsibility |
|---|---|---|
| Web identity | `ApiCallerArgumentResolver`, `ExternalApiWebConfig` | Bind gateway-provided identity headers to controller arguments |
| API documentation | `OpenApiConfig` | Define security, grouping, server metadata, and common responses |
| Serialization | `ExternalApiJacksonConfig` | Normalize `Instant` output to UTC milliseconds |
| Customer API | `CustomerController` | Customer queries and lifecycle changes |
| Device API | `DeviceController`, device filter DTOs | Device inventory, filters, tags, and lifecycle changes |
| Ticket API | `TicketController`, ticket request and response DTOs | Ticket lifecycle, assignment, notes, tags, and statistics |
| Knowledge base API | `KnowledgeBaseController`, knowledge-base DTOs | Folder, article, tag, and attachment workflows |
| Log API | `LogController` | Filtered log queries, details, and access auditing |
| Tool API | `ToolController`, tool DTOs | Integrated-tool inventory and credential metadata |
| Tool proxy | `IntegrationController`, `FleetProxyGuard` | Controlled forwarding to integrated-tool APIs |
| HTTP transport | `ToolProxyHttpClientConfig` | Pooled, timeout-bounded downstream HTTP calls |
| Mapping foundation | `BaseRestMapper` and resource mappers | Translate domain results into stable external contracts |
