# Fleet Dto

## Purpose

The Fleet Dto module defines the Java data-transfer objects used by the OpenFrame test service to represent fleet-related device data. It is part of the `openframe-test-service-core` artifact in the OpenFrame OSS Library and is executed by this repository's `openframe/services/openframe-test` service.

The module contains three Jackson-compatible DTOs:

- `FleetSoftware`, which represents software and its associated vulnerabilities.
- `FleetVulnerability`, which represents a vulnerability associated with software.
- `FleetUser`, which represents a fleet user and its user type.

These classes are transport models rather than domain services. They provide a stable shape for test-service inputs and outputs while allowing the remote payload to contain fields that are not currently modeled.

## Source Location

The implementation is maintained in the OpenFrame OSS Library at `openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/fleet/`:

- [FleetSoftware.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/fleet/FleetSoftware.java)
- [FleetUser.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/fleet/FleetUser.java)
- [FleetVulnerability.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/fleet/FleetVulnerability.java)

## Architecture Overview

Fleet Dto sits at the boundary between fleet-shaped JSON payloads and Java test-service code. Jackson performs deserialization and serialization, while Lombok supplies the ordinary DTO boilerplate such as constructors, accessors, equality, and builders.

```mermaid
flowchart LR
    Payload["Fleet JSON Payload"] --> Jackson["Jackson Mapping"]
    Jackson --> Software["FleetSoftware"]
    Jackson --> User["FleetUser"]
    Software --> Vulnerability["FleetVulnerability"]
    Software --> TestService["OpenFrame Test Service"]
    User --> TestService
    Vulnerability --> TestService
    TestService --> Jackson
```

The module has no persistence, network, scheduling, validation, or business-processing layer of its own. Those responsibilities belong to the surrounding test-service components that consume these models.

## Data Model

### Fleet Software

`FleetSoftware` models a software item and the vulnerabilities reported for it.

| Field | Type | JSON name | Description |
| --- | --- | --- | --- |
| `name` | `String` | `name` | Software name. |
| `vulnerabilities` | `List<FleetVulnerability>` | `vulnerabilities` | Vulnerabilities associated with the software item. |

The vulnerability list is a nested collection, so a serialized `FleetSoftware` value can carry both the software identity and the vulnerability details in one object.

### Fleet Vulnerability

`FleetVulnerability` models the identifying and descriptive metadata for a software vulnerability.

| Field | Type | JSON name | Description |
| --- | --- | --- | --- |
| `cve` | `String` | `cve` | CVE identifier for the vulnerability. |
| `detailsLink` | `String` | `details_link` | Link to additional vulnerability details. |
| `createdAt` | `String` | `created_at` | Creation timestamp as supplied by the payload. |
| `softwareName` | `String` | `softwareName` | Software name associated with the vulnerability. |

The `detailsLink` and `createdAt` fields use `@JsonProperty` because the Java naming convention differs from the snake_case names used by the external payload.

### Fleet User

`FleetUser` models a user associated with fleet data.

| Field | Type | JSON name | Description |
| --- | --- | --- | --- |
| `username` | `String` | `username` | User name or login identifier. |
| `type` | `String` | `type` | Fleet-provided user classification. |

`type` remains a string rather than an enum, allowing the DTO to accept classifications introduced by the upstream fleet payload without requiring a library change.

## Serialization and Construction

All three DTOs use the same compatibility pattern:

- `@Data` generates getters, setters, `toString`, equality, and hash-code methods.
- `@Builder` supports readable programmatic construction in tests and fixtures.
- `@NoArgsConstructor` supports Jackson's default construction path.
- `@AllArgsConstructor` supports direct construction when all fields are available.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows forward-compatible deserialization when the fleet payload includes additional fields.

The resulting lifecycle is:

```mermaid
flowchart TD
    Start["Fleet Payload Arrives"] --> Read["Jackson Reads JSON"]
    Read --> Map["Map Known Fields"]
    Map --> Ignore["Ignore Unknown Fields"]
    Ignore --> Model["Create Fleet Dto Object"]
    Model --> Consume["Test Service Consumes DTO"]
    Consume --> Write["Jackson Serializes When Needed"]
```

Unknown properties are ignored at the DTO boundary. This is useful for integration tests because the tests can focus on fields relevant to the scenario without failing solely because the fleet service adds unrelated response fields.

## Relationships and Data Flow

The primary object relationship is from software to vulnerabilities:

```mermaid
classDiagram
    class FleetSoftware {
        String name
        List~FleetVulnerability~ vulnerabilities
    }
    class FleetVulnerability {
        String cve
        String detailsLink
        String createdAt
        String softwareName
    }
    class FleetUser {
        String username
        String type
    }
    FleetSoftware "1" --> "0..*" FleetVulnerability : contains
```

`FleetUser` is an independent DTO in the same fleet namespace. It can be used alongside software and vulnerability data when a test scenario needs to represent both fleet inventory and fleet-associated users.

## Behavioral Contract

Fleet Dto defines a structural contract rather than an operational API:

1. A payload may provide any subset of the declared fields.
2. Missing values are represented by Java `null` unless surrounding code applies additional handling.
3. Additional JSON properties are ignored during deserialization.
4. Field names are case-sensitive according to Jackson's normal property mapping, with explicit snake_case mappings for `details_link` and `created_at`.
5. Vulnerabilities are represented as a list nested under `FleetSoftware`.
6. No field-level validation or normalization is performed by these classes.

Because timestamps and user types are represented as strings, parsing, validation, and interpretation remain the responsibility of the calling test or service layer.

## Usage Guidance

Use `FleetSoftware` when a scenario needs to assert software inventory together with vulnerability information. Use `FleetVulnerability` for individual vulnerability records, and use `FleetUser` for fleet user records.

When adding a field, preserve the following compatibility practices:

- Match the external JSON spelling explicitly with `@JsonProperty` when it is not standard Java camelCase.
- Keep `@JsonIgnoreProperties(ignoreUnknown = true)` so unrelated upstream additions do not break deserialization.
- Retain both a no-argument constructor and an all-argument construction path.
- Prefer a strongly typed nested collection when the payload has a stable object structure.
- Avoid introducing domain logic into these transport classes.

## Limitations

Fleet Dto intentionally leaves several concerns to its callers:

- It does not validate CVE format or URL format.
- It does not parse `createdAt` into a date-time type.
- It does not constrain the vocabulary of `FleetUser.type`.
- It does not deduplicate vulnerability entries.
- It does not define behavior for absent versus empty vulnerability lists.
- It does not provide service methods for retrieving or updating fleet data.

These limitations keep the DTOs tolerant of changes in the fleet payload and suitable for test fixtures, while allowing higher-level components to apply scenario-specific assertions.

## Summary

Fleet Dto is a compact serialization boundary for fleet-related test data. `FleetSoftware` aggregates software and vulnerability information, `FleetVulnerability` captures vulnerability metadata with explicit external field mappings, and `FleetUser` captures fleet user identity and classification. Lombok provides construction and value-object conveniences, while Jackson annotations provide tolerant and compatible JSON mapping.
