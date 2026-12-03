# Content And Operations

## Overview

The Content And Operations module exposes three focused HTTP capabilities in the OpenFrame API service:

- A liveness-style health endpoint that returns a plain-text `OK` response.
- A Knowledge Base image flow that lets authenticated users obtain a signed upload URL and lets Markdown clients resolve stable image links through short-lived download redirects.
- A release-version endpoint that reports the currently available release metadata when a release record exists.

The controllers are supplied by the `com.openframe.oss:openframe-api-service-core` library at version `7.0.11`. In this repository, that library code is assembled into and run by the `openframe-api` service. The controller implementations are maintained in the [OpenFrame OSS Library source](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller).

## Module Position

Content And Operations is a child of the API controllers area within the OpenFrame API service core. It is a boundary module: the controllers translate HTTP requests into service calls, while storage signing, release lookup, authentication, and persistence remain behind injected services.

```mermaid
flowchart LR
    Client["API Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API"]
    Api --> Controllers["Content And Operations Controllers"]
    Controllers --> ImageService["Knowledge Base Image Service"]
    Controllers --> ReleaseService["Release Version Query Service"]
    Controllers --> Health["Health Response"]
    ImageService --> Storage["Object Storage"]
    ReleaseService --> ReleaseData["Release Version Data"]
```

The gateway routes requests with the `/api/**` path to the OpenFrame API service. The controller mappings shown in this module are application-relative paths; the externally visible path can therefore include the gateway's API prefix.

## Controller Inventory

| Controller | Base Path | Responsibility | Primary Collaborators |
| --- | --- | --- | --- |
| `HealthController` | `/health` | Returns a successful health response and records an informational log entry. | Spring MVC and SLF4J |
| `KnowledgeBaseImageController` | `/knowledge-base/images` | Creates direct-to-storage uploads and redirects stable image URLs to signed download URLs. | `KnowledgeBaseImageService`, `GcsPresignedUrlService`, `AuthPrincipal` |
| `ReleaseVersionController` | `/release-version` | Returns release metadata or `404 Not Found` when no release is available. | `ReleaseVersionQueryService` |

## Health Endpoint

`HealthController` exposes `GET /health`. It logs that the health check was called and returns an HTTP 200 response with the body `OK`.

This endpoint performs no database, object-storage, or downstream service lookup in the provided implementation. It is therefore suitable for a lightweight reachability check, but it should not be interpreted as proof that every dependency is healthy.

### Health Request Flow

```mermaid
sequenceDiagram
    participant Probe as Health Probe
    participant Api as OpenFrame API
    participant Controller as Health Controller
    Probe->>Api: GET /health
    Api->>Controller: Dispatch request
    Controller->>Controller: Log health check
    Controller-->>Api: 200 OK with body OK
    Api-->>Probe: Health response
```

## Knowledge Base Image Operations

`KnowledgeBaseImageController` manages inline images used by Markdown content such as Knowledge Base articles and ticket descriptions. It uses two different URL concepts:

1. A permanent application URL, `/knowledge-base/images/{id}`, which can remain embedded in Markdown.
2. A short-lived signed object-storage URL, generated only when the image is requested or uploaded.

The controller is enabled only when the `storage.s3.disabled` property is `false`. If that condition is not met, Spring does not register this controller through the provided conditional configuration.

### Create An Upload

The `POST /knowledge-base/images` endpoint accepts an authenticated request containing a validated `KnowledgeBaseImageUploadRequest`. The request supplies the file name, content type, and file size. The controller passes the authenticated principal ID and file metadata to `KnowledgeBaseImageService.createUpload`.

A successful response has HTTP status `201 Created` and contains a `KnowledgeBaseImageUploadResponse` with:

- `imageUrl`: the stable application URL for embedding the image.
- `uploadUrl`: a signed URL used by the client to upload the bytes directly to object storage.
- A content-length range header entry obtained from `GcsPresignedUrlService.CONTENT_LENGTH_RANGE_HEADER`.

The controller does not stream the image bytes or proxy the upload. This keeps large file transfer on the storage path and leaves authorization and upload-signature policy in the image service.

### Upload Flow

```mermaid
sequenceDiagram
    participant User as Authenticated Client
    participant Api as OpenFrame API
    participant Controller as Knowledge Base Image Controller
    participant ImageService as Knowledge Base Image Service
    participant Storage as Object Storage
    User->>Api: POST /knowledge-base/images with metadata
    Api->>Controller: Authenticate and validate request
    Controller->>ImageService: Create upload for principal and file metadata
    ImageService-->>Controller: Image identity and signed PUT URL
    Controller-->>User: 201 Created with stable URL and upload URL
    User->>Storage: Upload bytes to signed PUT URL
    Storage-->>User: Upload result
```

### Resolve An Image

The `GET /knowledge-base/images/{id}` endpoint asks `KnowledgeBaseImageService` for a signed download URL. It returns `302 Found` with that URL in the `Location` header rather than returning image bytes itself.

The redirect is privately cacheable for one minute less than the configured download URL expiration, never below zero minutes. This allows repeat renders to reuse a redirect briefly while ensuring the cached redirect expires before its signed destination. The stable application URL remains valid for future renders because a new redirect can be generated.

```mermaid
sequenceDiagram
    participant Renderer as Markdown Renderer
    participant Api as OpenFrame API
    participant Controller as Knowledge Base Image Controller
    participant ImageService as Knowledge Base Image Service
    participant Storage as Object Storage
    Renderer->>Api: GET /knowledge-base/images/{id}
    Api->>Controller: Dispatch image request
    Controller->>ImageService: Generate signed download URL
    ImageService-->>Controller: Short-lived storage URL
    Controller-->>Renderer: 302 Found with Location header
    Renderer->>Storage: Follow signed URL
    Storage-->>Renderer: Image bytes
```

### Image Endpoint Contract

| Operation | Request | Success | Other Behavior |
| --- | --- | --- | --- |
| Create upload | `POST /knowledge-base/images` with validated upload metadata and an authenticated principal | `201 Created` with `KnowledgeBaseImageUploadResponse` | Availability depends on `storage.s3.disabled=false`; validation and authentication failures are handled by the surrounding Spring configuration. |
| Resolve image | `GET /knowledge-base/images/{id}` | `302 Found` with a signed storage URL in `Location` | The redirect carries private cache control based on the signed URL lifetime. |

## Release Version Operations

`ReleaseVersionController` exposes `GET /release-version`. It delegates the lookup to `ReleaseVersionQueryService` and maps the result as follows:

- If a release is present, it returns `200 OK` with a `ReleaseVersionResponse` containing the release ID, version, creation timestamp, and update timestamp.
- If the service returns an empty result, it returns `404 Not Found` with no response body.

The controller does not select a version, apply release policy, or access persistence directly. Those responsibilities belong to `ReleaseVersionQueryService` and its configured data access implementation.

### Release Version Flow

```mermaid
flowchart TD
    Client["Client"] --> Endpoint["GET /release-version"]
    Endpoint --> Controller["Release Version Controller"]
    Controller --> Query["Release Version Query Service"]
    Query --> Decision{{"Release found?"}}
    Decision -->|"Yes"| Response["200 OK with release metadata"]
    Decision -->|"No"| Missing["404 Not Found"]
```

## Cross-Cutting Behavior

### Dependency Injection

Both content-oriented controllers use constructor injection through Lombok's `@RequiredArgsConstructor`. This makes their service dependencies explicit:

- `KnowledgeBaseImageController` requires `KnowledgeBaseImageService`.
- `ReleaseVersionController` requires `ReleaseVersionQueryService`.
- `HealthController` has no application service dependency.

### Authentication

The image-upload operation reads the authenticated `AuthPrincipal` with Spring Security's `@AuthenticationPrincipal` annotation and passes the principal ID to the image service. The provided controller code does not define the complete authorization policy; authentication and authorization behavior are supplied by the surrounding OpenFrame security configuration.

### Validation

The upload request is annotated with `@Valid`, so Bean Validation is applied before the controller invokes the image service. The controller logs the file name, size, and principal ID at debug level when creating an upload. Implementations should treat file metadata and identifiers as untrusted input and rely on the service and storage policy for final validation and authorization.

### Logging

- Health checks are logged at info level.
- Image-upload creation is logged at debug level.
- Release-version requests are logged at info level.

The controllers do not expose signed URLs in log statements in the provided code.

## Data And Trust Boundaries

```mermaid
flowchart LR
    Browser["Browser or API Client"] -->|"HTTP request"| Security["Spring Security"]
    Security -->|"Authenticated request"| Controller["Controller Boundary"]
    Controller -->|"Validated metadata"| DomainService["Application Service"]
    DomainService -->|"Signed operation"| ObjectStorage["Object Storage"]
    DomainService -->|"Query"| DataStore["Configured Release or Image Data Store"]
    ObjectStorage -->|"Image bytes"| Browser
```

The controller boundary is intentionally thin. It handles transport concerns such as routing, status codes, response construction, authentication-principal extraction, and redirect caching. Application services own domain decisions and infrastructure interactions.

## Operational Considerations

- Configure object-storage support before enabling the Knowledge Base image controller. The controller is conditional on `storage.s3.disabled=false`.
- Ensure the storage service's signed URL expiration is long enough for clients to complete downloads and uploads, while remaining short enough to limit exposure.
- Preserve the stable `/knowledge-base/images/{id}` URL in Markdown rather than embedding a signed storage URL. Signed URLs are temporary by design.
- Monitor `/health` as an application reachability signal, not as a complete dependency health check.
- Treat `404 Not Found` from `/release-version` as a valid no-release state according to the provided controller behavior.
- Keep the gateway route and service-relative paths aligned. The tenant delivery configuration routes `/api/**` traffic to `openframe-api`.

## Source References

The controller implementations documented here are in the OpenFrame OSS Library and are consumed by this repository's API service:

- [HealthController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/HealthController.java)
- [KnowledgeBaseImageController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/KnowledgeBaseImageController.java)
- [ReleaseVersionController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/controller/ReleaseVersionController.java)

The repository-level service and delivery context is the [OpenFrame OSS Tenant repository](https://github.com/flamingo-stack/openframe-oss-tenant).
