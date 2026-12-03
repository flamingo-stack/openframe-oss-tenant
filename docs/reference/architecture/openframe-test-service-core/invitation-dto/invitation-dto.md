# Invitation Dto

The Invitation Dto module defines the paginated response model used by OpenFrame test-service code when reading tenant invitations. Its single core component, `InvitationPageResponse`, represents one page of invitations that are neither accepted nor revoked.

The implementation is supplied by the OpenFrame OSS Library and consumed by this repository through the `com.openframe.oss:openframe-test-service-core` artifact. The source file is [InvitationPageResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/invitation/InvitationPageResponse.java).

## Module Scope

Invitation Dto is a transport and test-integration model, not an invitation-management service. It does not contain persistence logic, request handling, filtering, authorization, or invitation state transitions. Those responsibilities belong to the API and service layers that produce the response and to the tests or clients that consume it.

The module has one documented core component:

| Component | Responsibility |
| --- | --- |
| `InvitationPageResponse` | Carries a page of invitation records together with pagination metadata. |

The `Invitation` element type is referenced by the response but is not included in the provided component code. Its fields and lifecycle should therefore be treated as an external contract rather than inferred from this module.

## Architectural Position

The response object sits at the boundary between an invitations API and OpenFrame test-service consumers. A producer obtains invitation data, maps it into a page response, serializes it with Jackson, and returns it to a caller. The caller uses `items` for records and the remaining properties to navigate the result set.

```mermaid
flowchart LR
    Api["Invitations API"] --> Mapper["Response Mapping"]
    Mapper --> Response["InvitationPageResponse"]
    Response --> Json["Jackson JSON"]
    Json --> TestClient["OpenFrame Test Consumer"]
    Response -.-> Invitation["Invitation records"]
```

The component is part of the upstream `openframe-test-service-core` library. In this repository, that library is consumed as part of the OpenFrame OSS Library dependency set. The DTO itself does not introduce a database, messaging, or network dependency.

## Component Design

### Invitation Page Response

`InvitationPageResponse` is a mutable Java data class with the following annotations:

- `@Data` generates accessors, mutators, equality, hash-code, and string representation through Lombok.
- `@Builder` provides a builder-based construction style.
- `@NoArgsConstructor` provides a no-argument constructor for serialization and framework integration.
- `@AllArgsConstructor` provides a constructor covering all declared fields.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows deserialization to ignore response properties that are not represented by the current model.

The class contains six fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `items` | `List<Invitation>` | Invitation records included in the current page. The supplied code does not define the `Invitation` type. |
| `page` | `int` | Page identifier returned by the API. Its zero-based or one-based convention is defined by the producing endpoint, not by this DTO. |
| `size` | `int` | Requested or effective page size. |
| `totalElements` | `long` | Total number of matching invitation records across all pages. |
| `totalPages` | `int` | Total number of pages calculated by the producer. |
| `hasNext` | `boolean` | Whether another page is available. |

The class-level comment documents the intended dataset: invitations that are neither `ACCEPTED` nor `REVOKED`. The DTO records that result; it does not enforce the status restriction itself.

## Serialization Contract

Jackson can construct the object through the no-argument constructor and populate its properties through Lombok-generated setters. It can also serialize the object through its generated accessors. Unknown JSON properties are ignored during deserialization, which gives the test client forward compatibility when the service adds fields outside this response model.

A representative JSON shape, based only on the declared fields, is:

```json
{
  "items": [],
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0,
  "hasNext": false
}
```

The contents and schema of each `items` entry are intentionally not specified here because the provided source does not define `Invitation`.

## Data Flow

The normal response flow is a paginated read rather than a command or mutation:

```mermaid
sequenceDiagram
    participant Consumer as Test Consumer
    participant Endpoint as Invitations API
    participant Service as Invitation Service
    participant Mapper as DTO Mapper
    Consumer->>Endpoint: Request a page of invitations
    Endpoint->>Service: Apply invitation visibility and status rules
    Service-->>Endpoint: Matching invitation records
    Endpoint->>Mapper: Build page metadata and items
    Mapper-->>Endpoint: InvitationPageResponse
    Endpoint-->>Consumer: Serialized JSON response
    Consumer->>Consumer: Read items and pagination metadata
```

The source comment identifies the endpoint shape as `GET /invitations`. The provided component does not define query parameters, authentication requirements, HTTP status handling, or the exact page-index convention, so those details must be taken from the endpoint contract rather than from this DTO.

## Pagination Behavior

Consumers should interpret the fields together:

1. Read `items` as the records returned for the current page.
2. Use `page` and `size` to identify the current slice.
3. Use `totalElements` for the overall result count.
4. Use `totalPages` for a calculated page count when the API supplies it.
5. Prefer `hasNext` as the direct continuation indicator when deciding whether to request another page.

The model does not calculate or validate these values. It is possible for malformed or inconsistent values to be deserialized because the class contains no validation annotations or custom consistency checks.

```mermaid
flowchart TD
    Request["Page request"] --> Produce["Invitation query and filtering"]
    Produce --> Build["Build response page"]
    Build --> Items["Populate items"]
    Build --> Metadata["Populate page, size, totals, and hasNext"]
    Items --> Serialize["Serialize response"]
    Metadata --> Serialize
    Serialize --> More{{"hasNext?"}}
    More -->|"Yes"| Request
    More -->|"No"| Complete["End"]
```

## Construction Patterns

The generated constructors and builder support multiple integration styles:

- Framework style: instantiate with the no-argument constructor and populate properties during deserialization.
- Builder style: construct a complete response in a mapper or test fixture.
- Constructor style: provide all six values through the generated all-arguments constructor.
- Accessor style: read or update individual fields through Lombok-generated methods.

The source does not add custom constructors, factory methods, validation, default values, or normalization. In particular, an empty `items` list and a null `items` value are distinct possible states at the Java level; callers should follow the API's established nullability convention.

## Error and Compatibility Considerations

`InvitationPageResponse` is deliberately tolerant of additional JSON properties because of `@JsonIgnoreProperties(ignoreUnknown = true)`. This is useful for tests that run against compatible service versions, but it also means that a renamed or removed declared field may not be detected automatically by deserialization.

No error payload is modeled by this class. HTTP failures, authorization failures, malformed pagination, and service-side invitation errors must be handled by the API client or test framework around the DTO.

## Testing Guidance

Tests using this DTO should verify the response contract rather than behavior that the class cannot provide. Useful checks include:

- Jackson can deserialize a page containing invitation records and pagination metadata.
- Additional response properties do not cause deserialization failure.
- The six declared fields round-trip through serialization and deserialization.
- `hasNext` is honored when iterating through pages.
- Empty result pages preserve the returned pagination metadata.
- The producer excludes invitations with `ACCEPTED` or `REVOKED` status, when testing the endpoint behavior described by the source comment.

The last check belongs to an endpoint or integration test because `InvitationPageResponse` itself does not implement filtering.

## Dependencies and Ownership

| Dependency or concern | Role |
| --- | --- |
| `com.openframe.oss:openframe-test-service-core` | Supplies the DTO implementation used by the tenant test-service runtime. |
| Jackson annotations | Define deserialization tolerance for unknown properties. |
| Lombok | Generates the data-class boilerplate and construction helpers at compile time. |
| Invitations API | Produces the page represented by the DTO. Its implementation is outside the supplied component. |

The source belongs to the separate OpenFrame OSS Library repository. Changes to the DTO contract should therefore be coordinated with the library version consumed by the tenant repository and with any invitation endpoint tests that deserialize this response.

## Maintenance Notes

When extending `InvitationPageResponse`:

- Preserve the pagination semantics of existing fields.
- Keep JSON property names compatible unless the API contract changes deliberately.
- Update serialization and integration tests when adding required response fields.
- Document any change to page indexing, status filtering, or nullability at the endpoint contract level.
- Avoid placing invitation business rules in this DTO; keep those rules in the producing service or API layer.

## Source Reference

- [InvitationPageResponse.java in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/invitation/InvitationPageResponse.java)
