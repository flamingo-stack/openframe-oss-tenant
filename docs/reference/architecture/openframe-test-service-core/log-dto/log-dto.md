# Log Dto

The Log Dto module defines the test-service data-transfer object used to represent an organization option when log-related tests construct or exchange filter data. It is intentionally small: the module contains one Java class, `OrganizationFilterOption`, with an identifier and a display name.

The implementation belongs to the OpenFrame OSS Library artifact `com.openframe.oss:openframe-test-service-core`. In this repository, the artifact is consumed by the OpenFrame test service. The source is maintained in the library repository at [OrganizationFilterOption.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/log/OrganizationFilterOption.java).

## Module Scope

The Log Dto module has one core component:

| Component | Responsibility |
| --- | --- |
| `OrganizationFilterOption` | Carries an organization identifier and organization name for log-filter data. |

The module is a contract model rather than a service. It does not perform filtering, persistence, validation, HTTP handling, logging, or organization lookup.

## Architecture Overview

The class sits at the boundary between log-oriented test data and the code that consumes filter options. Test fixtures, request builders, or response assertions can use the DTO without depending on the implementation of an organization repository or log query service.

```mermaid
flowchart LR
    TestFlow["Log Test Flow"] -->|"creates or receives"| FilterDto["OrganizationFilterOption"]
    FilterDto -->|"provides filter values"| LogOperation["Log Operation"]
    FilterDto -->|"serialized by Jackson"| JsonBoundary["JSON Boundary"]
```

### Component Structure

`OrganizationFilterOption` is a Java class in the `com.openframe.test.data.dto.log` package. Its structure is provided by Lombok and Jackson annotations:

- `@Data` generates accessors and value-oriented utility methods such as getters, setters, `equals`, `hashCode`, and `toString`.
- `@Builder` provides a fluent builder for constructing instances in tests and fixtures.
- `@NoArgsConstructor` provides a no-argument constructor.
- `@AllArgsConstructor` provides a constructor accepting both fields.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows Jackson to deserialize input containing fields that are not represented by this DTO.

```mermaid
classDiagram
    class OrganizationFilterOption {
        +String id
        +String name
        +OrganizationFilterOption()
        +OrganizationFilterOption(String id, String name)
        +builder()
        +getId() String
        +setId(String id) void
        +getName() String
        +setName(String name) void
    }
```

## Data Model

The DTO contains two nullable `String` properties. No explicit constraints, default values, normalization, or format checks are declared in the class.

| Property | Type | Meaning | Declared constraint |
| --- | --- | --- | --- |
| `id` | `String` | Organization identifier used by a log filter. | None in this class. |
| `name` | `String` | Human-readable organization name. | None in this class. |

Because the class does not declare validation annotations, callers are responsible for deciding whether either value is required, non-empty, or valid for a particular test scenario.

## Construction And Serialization

The class supports three construction patterns:

1. A no-argument constructor followed by setters, which is useful for bean-oriented deserialization.
2. An all-arguments constructor receiving `id` and `name`.
3. The Lombok-generated builder, which is useful when a test needs to specify fields explicitly.

Jackson can deserialize JSON with known fields into the DTO. Unknown JSON properties are ignored because of `@JsonIgnoreProperties(ignoreUnknown = true)`.

```mermaid
flowchart TD
    Input["Filter JSON or Test Data"] --> Decode["Jackson Deserialization or Builder Construction"]
    Decode --> Model["OrganizationFilterOption"]
    Model --> ReadId["Read id"]
    Model --> ReadName["Read name"]
    ReadId --> Consumer["Log Test Consumer"]
    ReadName --> Consumer
```

A representative JSON shape is:

```json
{
  "id": "organization-id",
  "name": "Example Organization"
}
```

The JSON example describes the declared property shape only. The class itself does not document a particular identifier format or organization naming policy.

## Log Filtering Flow

The DTO does not execute a log query. Instead, it carries the organization selection from the test or API-data boundary to the code that performs the log-related operation.

```mermaid
sequenceDiagram
    participant Test as Log Test
    participant Dto as OrganizationFilterOption
    participant Operation as Log Operation
    Test->>Dto: Build organization filter option
    Test->>Operation: Supply filter option
    Operation->>Dto: Read id and name
    Operation-->>Test: Return or assert log results
```

The exact query mechanism and endpoint are outside this module. This module only defines the transport shape used by the test-service code.

## Dependency Relationships

The Log Dto module has a narrow dependency surface:

- Java provides the class and `String` field types.
- Lombok supplies generated boilerplate for data access, construction, and building.
- Jackson supplies JSON mapping behavior through `@JsonIgnoreProperties`.
- The surrounding OpenFrame test-service code supplies the test flow that gives the DTO meaning.

```mermaid
flowchart TD
    Java["Java Runtime"] --> Dto["OrganizationFilterOption"]
    Lombok["Lombok"] -->|"generates constructors and methods"| Dto
    Jackson["Jackson"] -->|"handles JSON properties"| Dto
    TestService["OpenFrame Test Service"] -->|"uses DTO in log scenarios"| Dto
```

No database, message broker, network client, or application service is referenced directly by the class.

## Compatibility Behavior

The `@JsonIgnoreProperties(ignoreUnknown = true)` annotation is the module's main compatibility feature. It allows producers to add fields without causing this DTO's deserialization to fail, provided the existing `id` and `name` fields remain compatible.

This behavior has two implications:

- Forward-compatible payloads can be accepted when they contain additional properties.
- Additional payload properties are not retained by the DTO and cannot be read after deserialization.

Unknown-property tolerance should not be interpreted as validation. The class can still receive missing, blank, or otherwise unsuitable values because it declares no validation rules.

## Usage Guidance

Use `OrganizationFilterOption` when a log-related test or data contract needs to represent an organization choice with both an identifier and a display name. Keep query behavior, organization lookup, and result assertions in the surrounding test or service components.

When extending the DTO, consider the following:

- Preserve the existing property names if serialized compatibility matters.
- Add explicit validation only when all consumers share the same requirement.
- Add a field-level or class-level serialization test when introducing new JSON behavior.
- Reassess `ignoreUnknown = true` if silently dropping new fields could hide an integration error.
- Keep domain behavior out of the DTO so it remains a stable transport model.

## Testing Considerations

Tests for this module should focus on contract behavior rather than business logic:

1. Verify that the no-argument constructor and setters populate both properties.
2. Verify that the all-arguments constructor assigns values correctly.
3. Verify that the builder creates an equivalent object.
4. Verify JSON deserialization for `id` and `name`.
5. Verify that an additional JSON property is ignored as configured.
6. Verify equality and string representation only to the extent that generated Lombok behavior is relied upon by callers.

The class contains no branching or side effects, so query execution, filtering semantics, and log-result correctness should be tested in the consuming log workflows rather than in the DTO itself.

## Source And Ownership

The implementation is sourced from the OpenFrame OSS Library repository and is part of the `openframe-test-service-core` test-support artifact. This documentation describes the component supplied to the OpenFrame OSS Tenant build; it does not claim additional behavior beyond the provided source.
