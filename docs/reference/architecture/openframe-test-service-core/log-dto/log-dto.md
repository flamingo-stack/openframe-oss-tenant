# Log Dto

The Log Dto module defines the test-service data-transfer object used to represent an organization as a log filtering option. It is a small, transport-oriented model in the `openframe-test-service-core` artifact and contains only the identifier and display name needed by consumers that build organization-based log filters.

The implementation is provided by the OpenFrame OSS Library rather than this repository. This documentation describes the library component as it is assembled and used by the OpenFrame test service.

## Module Scope

The Log Dto module contains one Java class:

| Component | Package | Responsibility |
|---|---|---|
| `OrganizationFilterOption` | `com.openframe.test.data.dto.log` | Carries an organization identifier and name for log-filtering data |

The class is part of the `com.openframe.oss:openframe-test-service-core` library. Its source is available in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/log/OrganizationFilterOption.java).

## Architecture Overview

The module sits at the boundary between log-related test flows and the data representation passed between those flows. It does not implement filtering, persistence, logging, or organization lookup. Those responsibilities remain with the surrounding test-service and application layers.

```mermaid
flowchart LR
    TestFlow["Log Test Flow"] --> FilterModel["OrganizationFilterOption"]
    FilterModel --> Serialization["JSON Serialization"]
    Serialization --> LogEndpoint["Log API or Test Boundary"]
    TestService["openframe-test-service-core"] --> FilterModel
```

`OrganizationFilterOption` is the model node in this flow. The class supplies a stable shape for an organization option; the surrounding test flow decides when to create it and where to send or inspect it.

## OrganizationFilterOption

### Purpose

`OrganizationFilterOption` represents one organization that can be selected when filtering logs. It separates the organization’s machine-readable identity from its human-readable name:

- `id` identifies the organization.
- `name` provides the organization label shown or asserted by a consumer.

The class does not enforce formatting, validate either value, or provide behavior beyond data access and object construction.

### Class Definition

The implementation uses Lombok and Jackson annotations:

| Annotation | Effect |
|---|---|
| `@Data` | Generates getters, setters, `equals`, `hashCode`, and `toString` |
| `@Builder` | Provides a fluent builder for constructing instances |
| `@NoArgsConstructor` | Provides a no-argument constructor |
| `@AllArgsConstructor` | Provides a constructor accepting all fields |
| `@JsonIgnoreProperties(ignoreUnknown = true)` | Allows deserialization to ignore JSON properties not represented by this class |

Together, these annotations make the DTO suitable for both programmatic construction and Jackson-based serialization or deserialization.

## Data Model

```mermaid
classDiagram
    class OrganizationFilterOption {
        +String id
        +String name
        +OrganizationFilterOption()
        +OrganizationFilterOption(String id, String name)
    }
```

Both fields are nullable Java `String` properties at the class level. No annotations mark either property as required, and no validation constraints are declared in the provided implementation.

### Field Semantics

| Field | Type | Meaning | Validation in this module |
|---|---|---|---|
| `id` | `String` | Organization identifier used to identify the filter target | None declared |
| `name` | `String` | Organization display name used by clients or test assertions | None declared |

The module therefore preserves values rather than interpreting them. Any requirements for identifier format, non-empty names, tenant ownership, or organization existence must be applied by the caller or by the API layer that supplies the data.

## Construction and Serialization

The DTO supports three common construction paths:

1. A no-argument constructor followed by setters, which is convenient for Jackson and bean-oriented tooling.
2. The generated all-arguments constructor, which creates the object directly from `id` and `name`.
3. The Lombok-generated builder, which makes field assignment explicit at the call site.

A representative serialized shape is:

```json
{
  "id": "organization-id",
  "name": "Example Organization"
}
```

The JSON example describes the property names implied by the Java fields. The provided class does not define custom property names or inclusion rules.

```mermaid
sequenceDiagram
    participant Flow as Log Test Flow
    participant Dto as OrganizationFilterOption
    participant Jackson as Jackson Mapper
    participant Boundary as Log Boundary
    Flow->>Dto: Build organization option
    Flow->>Jackson: Serialize DTO
    Jackson-->>Flow: JSON with id and name
    Flow->>Boundary: Submit or inspect filter data
    Boundary-->>Flow: Log response or test result
```

`@JsonIgnoreProperties(ignoreUnknown = true)` affects deserialization: additional properties can be present in incoming JSON without causing this DTO to fail solely because those properties are not modeled here. It does not add those properties to the object or alter serialization of the declared fields.

## Runtime Responsibilities

The Log Dto module is intentionally passive. Its responsibilities are limited to:

- Representing an organization filter option.
- Providing JavaBean-style access to the identifier and name.
- Supporting builder and constructor-based creation.
- Supporting Jackson-compatible JSON mapping.
- Comparing and logging values through Lombok-generated methods.

The module does not:

- Query organizations.
- Resolve organization names from identifiers.
- Apply log filtering.
- Store data in a database.
- Authenticate requests or enforce tenant boundaries.
- Publish messages or call an endpoint.

This narrow scope keeps the DTO reusable across test flows while leaving business and transport policy to higher-level components.

## Data Flow

```mermaid
flowchart TD
    Input["Organization Filter Input"] --> Build["Construct DTO"]
    Build --> Values["id and name"]
    Values --> Encode["Jackson Encoding"]
    Encode --> Transport["Test or API Boundary"]
    Transport --> Decode["Jackson Decoding"]
    Decode --> Assert["Read Filter Option"]
```

The DTO can appear on either side of a serialization boundary. On the outbound side, its fields become JSON properties. On the inbound side, matching properties populate the fields, while unknown properties are ignored according to the class annotation.

## Integration Boundaries

### Test-Service Boundary

The class belongs to `openframe-test-service-core`, so its primary role is to support automated test data and request models. A test flow can use the DTO to express an organization selection without depending on a larger domain object.

### Log Filtering Boundary

The DTO models the option rather than the complete log query. A caller is responsible for combining the organization option with the remaining log-filter criteria and for sending the resulting request through the applicable client or test page object.

### JSON Boundary

Jackson can map the two declared properties using their Java field or bean names. Extra incoming properties are tolerated, which helps the test model remain compatible with responses that contain additional fields.

## Error Handling and Validation

No error handling is implemented by `OrganizationFilterOption`. In particular:

- Missing `id` or `name` is not rejected by the class itself.
- Empty strings are not rejected.
- Invalid identifier formats are not detected.
- Unknown JSON properties are ignored during deserialization.

Callers should validate values when the surrounding workflow requires a complete or well-formed filter option. If a test needs to verify API validation, it should perform that verification at the API or workflow layer rather than relying on this DTO.

## Maintenance Guidance

When changing this module, preserve the DTO’s compatibility characteristics unless all consumers are updated together:

- Keep the existing JSON property names `id` and `name` stable.
- Treat new fields as additive changes and consider how older payloads deserialize.
- Retain the no-argument constructor if Jackson or bean-based tooling consumes the class.
- Retain unknown-property tolerance unless strict schema enforcement is an intentional requirement.
- Put validation or organization lookup in the appropriate service or test helper, not in this passive data model.

## Source Reference

- [OrganizationFilterOption.java in OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/log/OrganizationFilterOption.java)
