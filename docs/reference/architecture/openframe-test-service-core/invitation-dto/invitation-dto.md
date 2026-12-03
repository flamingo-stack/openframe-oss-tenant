# Invitation Dto

The Invitation Dto module defines the paginated response model used by OpenFrame integration tests when reading a tenant's invitations. Its single DTO represents one page returned by `GET /invitations`, excluding invitations whose status is `ACCEPTED` or `REVOKED`.

The implementation is supplied by the OpenFrame OSS Library's `openframe-test-service-core` artifact and is consumed by this repository's OpenFrame test service.

## Module Scope

Invitation Dto is a data-contract module rather than a service or persistence component. It provides:

- A typed container for invitation records.
- Pagination metadata for the current result page.
- Jackson-compatible deserialization that tolerates additional response properties.
- Lombok-generated construction, access, comparison, and builder APIs.

The module contains one documented core component:

- `InvitationPageResponse` in the `com.openframe.test.data.dto.invitation` package.

## Architecture Overview

The DTO sits at the boundary between the invitations API response and the test-service code that consumes the response. The invitation records themselves are represented by the `Invitation` type referenced by the `items` list; that type is not defined in the supplied component, so this document describes it only as the record element type exposed by the response.

```mermaid
flowchart LR
    Api["GET /invitations"] --> Response["InvitationPageResponse"]
    Response --> Items["items: List<Invitation>"]
    Response --> Metadata["Pagination metadata"]
    Items --> TestFlow["OpenFrame test-service flow"]
    Metadata --> TestFlow
    Library["OpenFrame OSS Library"] --> Response
    TestService["OpenFrame test service"] --> Response
```

## Component Details

### InvitationPageResponse

`InvitationPageResponse` is a Java response DTO in the `com.openframe.test.data.dto.invitation` package.

| Property | Type | Meaning |
| --- | --- | --- |
| `items` | `List<Invitation>` | Invitation records included in the current page. |
| `page` | `int` | Number identifying the current page. The source declares the value but does not document whether numbering starts at zero or one. |
| `size` | `int` | Requested or effective page size represented by the response. |
| `totalElements` | `long` | Total number of matching invitation records across all pages. |
| `totalPages` | `int` | Total number of pages for the matching result set. |
| `hasNext` | `boolean` | Indicates whether another page is available. |

The class is annotated with `@JsonIgnoreProperties(ignoreUnknown = true)`, allowing the API to add response properties without causing deserialization to fail in this DTO.

## Object Model

The response combines the current page's records with page-level metadata. The DTO does not contain filtering or pagination logic; it carries the result produced by the invitations endpoint.

```mermaid
classDiagram
    class InvitationPageResponse {
        +List~Invitation~ items
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean hasNext
    }

    class Invitation {
        <<element type>>
    }

    InvitationPageResponse "1" o-- "0..*" Invitation : items
```

## Construction And Serialization

Lombok annotations provide the standard DTO mechanics:

- `@Data` generates accessors and common value-object methods such as `toString`, `equals`, and `hashCode`.
- `@Builder` provides a fluent builder for creating response instances in tests.
- `@NoArgsConstructor` provides a no-argument constructor for Jackson and framework use.
- `@AllArgsConstructor` provides a constructor accepting all declared properties.
- `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization forward-compatible with fields not yet modeled by the test service.

The class does not declare custom validation, normalization, filtering, or transformation methods. Its behavior is therefore determined by Jackson property binding and the generated Lombok methods.

## Response Processing Flow

A typical processing path is deserialization of the API payload followed by test assertions or pagination handling. The source component does not define the HTTP client, endpoint implementation, or assertion behavior; those responsibilities remain outside this DTO.

```mermaid
sequenceDiagram
    participant Api as Invitations API
    participant Mapper as Jackson mapper
    participant Dto as InvitationPageResponse
    participant Test as Test service flow

    Api-->>Mapper: JSON page of invitations
    Mapper->>Dto: Bind items and pagination fields
    Note over Mapper,Dto: Unknown JSON properties are ignored
    Dto-->>Test: Typed page response
    Test->>Test: Inspect records and pagination metadata
```

## Pagination Semantics

The response is intended to represent one page of tenant invitations that are neither `ACCEPTED` nor `REVOKED`. The DTO exposes both the records and enough metadata for a caller to determine whether pagination should continue.

```mermaid
flowchart TD
    Start["Receive InvitationPageResponse"] --> Read["Read items and pagination metadata"]
    Read --> More{{"hasNext?"}}
    More -->|"false"| Complete["Finish invitation-page processing"]
    More -->|"true"| Next["Request the next page"]
    Next --> Receive["Receive another page"]
    Receive --> Read
```

The DTO itself does not request the next page. A caller must interpret `hasNext` and use the endpoint's supported pagination parameters. Because the component source does not specify the page-index convention or request parameter names, callers should follow the API client or endpoint contract rather than infer them from this class alone.

## Integration Boundaries

### API Boundary

`InvitationPageResponse` is the response shape for `GET /invitations` as documented by the source comment. It models only the response body and does not define HTTP status handling, authentication, query parameters, or retry behavior.

### JSON Boundary

Jackson can instantiate the class through its no-argument constructor and populate its fields through generated accessors. Additional JSON properties are ignored, which reduces coupling between the API payload and the test DTO.

### Test-Service Boundary

The class belongs to the `openframe-test-service-core` artifact in the OpenFrame OSS Library. In this repository it supports the OpenFrame test service rather than a production persistence model or domain aggregate.

## Dependency And Ownership View

```mermaid
flowchart TD
    Tenant["Tenant invitations API"] --> Contract["InvitationPageResponse contract"]
    Contract --> Library["OpenFrame OSS Library"]
    Library --> Artifact["openframe-test-service-core"]
    Artifact --> Service["OpenFrame test service"]
    Service --> Assertions["Integration-test assertions"]
```

The DTO's source is maintained in the OpenFrame OSS Library. The verified source file is available at [InvitationPageResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/invitation/InvitationPageResponse.java).

## Usage Guidance

When working with `InvitationPageResponse`:

1. Treat `items` as the records for the current page, not necessarily the complete invitation set.
2. Use `totalElements`, `totalPages`, and `hasNext` for pagination-aware assertions.
3. Do not assume the page-index base from the DTO declaration alone.
4. Preserve the distinction between an empty page and an absent response when writing test logic.
5. Permit additional server fields during deserialization, consistent with `@JsonIgnoreProperties(ignoreUnknown = true)`.

## Limitations And Non-Responsibilities

Invitation Dto does not provide:

- Invitation creation, acceptance, revocation, or filtering operations.
- API transport or authentication.
- Persistence or caching.
- Validation of invitation contents.
- A definition of the `Invitation` element type.
- A documented page-index convention.

Those behaviors must be obtained from the endpoint, client, service, or test components that use this response model.

## Source Reference

- [InvitationPageResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/invitation/InvitationPageResponse.java) — OpenFrame OSS Library source for `InvitationPageResponse`.
