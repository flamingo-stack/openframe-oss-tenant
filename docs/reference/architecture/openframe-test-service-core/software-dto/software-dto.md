# Software Dto

## Purpose

The Software Dto module defines the data-transfer objects used by the OpenFrame test service to represent software inventory, software installed on devices, and software vulnerability relationships. Its five components model connection edges and a compact vulnerability summary rather than implementing business logic.

The classes are supplied by the `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library version 7.0.11. In this repository, that library is used by the `openframe/services/openframe-test` service.

## Scope and Responsibilities

The Software Dto module has four responsibilities:

- Represent a page or connection edge for software records.
- Represent a page or connection edge for software installed on a device.
- Represent a page or connection edge for software vulnerability records.
- Represent the vulnerability roll-up for a software title, including highest severity and CVE count.

All five DTOs use Lombok to provide standard data-object behavior and Jackson to tolerate additional response fields during deserialization.

## Architecture Overview

The module is a passive contract layer. Connection edges wrap a domain node and a cursor, while the summary contains aggregate vulnerability information. The referenced `Software`, `SoftwareOnDevice`, and `SoftwareVulnerability` node types are not among the supplied core components, so this document treats them as external model types referenced by the DTOs.

```mermaid
flowchart TD
    SoftwareConnection["Software Connection"] --> SoftwareEdge["Software Edge"]
    SoftwareEdge --> SoftwareNode["Software Node"]
    SoftwareEdge --> Cursor["Pagination Cursor"]
    SoftwareOnDeviceConnection["Software On Device Connection"] --> SoftwareOnDeviceEdge["Software On Device Edge"]
    SoftwareOnDeviceEdge --> DeviceSoftwareNode["Software On Device Node"]
    SoftwareOnDeviceEdge --> Cursor
    SoftwareVulnerabilityConnection["Software Vulnerability Connection"] --> SoftwareVulnerabilityEdge["Software Vulnerability Edge"]
    SoftwareVulnerabilityEdge --> VulnerabilityNode["Software Vulnerability Node"]
    SoftwareVulnerabilityEdge --> Cursor
    SoftwareTitle["Software Title"] --> VulnerabilitySummary["Software Vulnerability Summary"]
    VulnerabilitySummary --> HighestSeverity["Highest Severity"]
    VulnerabilitySummary --> CveCount["CVE Count"]
```

## Component Catalog

| Component | Role | Data members |
| --- | --- | --- |
| `SoftwareEdge` | One edge of a software connection | `node: Software`, `cursor: String` |
| `SoftwareOnDeviceEdge` | One edge of a software-on-device connection | `node: SoftwareOnDevice`, `cursor: String` |
| `SoftwareVulnerabilityEdge` | One edge of a software-vulnerability connection | `node: SoftwareVulnerability`, `cursor: String` |
| `SoftwareVulnerabilitySummary` | Vulnerability roll-up for a software title | `highestSeverity: String`, `cveCount: Integer` |
| `VulnerabilityEdge` | One edge of a vulnerability connection | `node: Vulnerability`, `cursor: String` |

## Connection Edge Model

The four edge classes follow the same structural pattern:

1. A connection returns an individual edge.
2. The edge stores the domain object in `node`.
3. The edge stores a pagination or traversal token in `cursor`.
4. Jackson ignores response properties that are not represented by the DTO.

This shape is suitable for GraphQL-style connection responses and other cursor-based collection contracts. The DTOs do not validate cursor contents or interpret pagination state.

```mermaid
flowchart LR
    Connection["Connection Response"] --> Edge["Edge DTO"]
    Edge --> Node["Domain Node"]
    Edge --> PageCursor["Cursor String"]
    Edge --> NextConsumer["Test Service Consumer"]
```

### Software Edge

`SoftwareEdge` models one edge of a `SoftwareConnection`. Its `node` property contains a `Software` object, and its `cursor` property contains the associated cursor. The class is mutable and can be constructed either with a no-argument constructor, an all-argument constructor, or Lombok's builder.

Source: [SoftwareEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareEdge.java)

### Software On Device Edge

`SoftwareOnDeviceEdge` models one edge of a `SoftwareOnDeviceConnection`. Its `node` property contains a `SoftwareOnDevice` object. This separates software catalog or title-level records from records describing software in the context of a specific device.

Source: [SoftwareOnDeviceEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareOnDeviceEdge.java)

### Software Vulnerability Edge

`SoftwareVulnerabilityEdge` models one edge of a `SoftwareVulnerabilityConnection`. Its `node` property contains a `SoftwareVulnerability` object, allowing callers to traverse from software-related data to vulnerability details while retaining the connection cursor.

Source: [SoftwareVulnerabilityEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareVulnerabilityEdge.java)

### Vulnerability Edge

`VulnerabilityEdge` models one edge of a `VulnerabilityConnection`. Its `node` property contains a `Vulnerability` object and its `cursor` property contains the edge cursor. This type is distinct from `SoftwareVulnerabilityEdge`: the former represents vulnerability records directly, while the latter represents the software-to-vulnerability relationship described by its connection.

Source: [VulnerabilityEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/VulnerabilityEdge.java)

## Vulnerability Summary Model

`SoftwareVulnerabilitySummary` provides an aggregate view for a software title:

- `highestSeverity` stores the highest CVE severity represented by the title's vulnerabilities.
- `cveCount` stores the number of CVEs associated with the title.

Both values are nullable because the class uses reference types (`String` and `Integer`) and does not declare validation annotations. The class does not calculate severity or count values; it transports values produced elsewhere.

Source: [SoftwareVulnerabilitySummary.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareVulnerabilitySummary.java)

## Serialization and Construction Behavior

Each component is annotated with the following Lombok and Jackson annotations:

- `@Data` generates accessors and common object methods.
- `@Builder` provides builder-style construction.
- `@NoArgsConstructor` supports framework and deserialization construction.
- `@AllArgsConstructor` provides construction with every declared field.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows incoming JSON to contain fields added by the server or omitted from the test DTO.

No component declares custom serializers, deserializers, validation rules, or domain methods. Consequently, field names are the natural JSON property names: `node`, `cursor`, `highestSeverity`, and `cveCount`.

## Data Flow

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Test Service"
    participant Response as "Connection Response"
    participant Dto as "Software Dto"
    participant Test as "Test Assertion"

    Service->>Response: Receive software or vulnerability data
    Response->>Dto: Deserialize edge or summary object
    Dto->>Test: Expose node, cursor, severity, and count
    Test->>Service: Assert contract behavior
```

## Design Considerations

- **Cursor preservation:** Edge DTOs retain the cursor next to each node, so tests can verify both returned records and pagination metadata.
- **Relationship separation:** Software, software-on-device, software-vulnerability, and vulnerability edges use different node types to preserve the API's relationship boundaries.
- **Forward compatibility:** Unknown JSON fields are ignored, reducing coupling between the test DTOs and additive API response changes.
- **No business logic:** These classes should remain transport-focused. Pagination, vulnerability calculation, and domain validation belong to the producing API or higher-level test and service components.
- **Nullable aggregates:** Consumers should handle absent `highestSeverity` or `cveCount` values rather than assuming the summary is complete.

## Dependency and Ownership Context

The DTO source files are owned by OpenFrame OSS Library and are consumed at runtime through the repository's OpenFrame test service. The repository consumes the containing Maven artifact at version 7.0.11. The module itself publishes no independent artifact or endpoint; it is part of the test-service-core library contract.

## Summary

Software Dto is a small, consistent transport layer for software inventory and vulnerability test data. Four edge DTOs model cursor-based relationships, and one summary DTO models vulnerability aggregates for a software title. Lombok supplies construction and data-object behavior, while Jackson annotations provide tolerant deserialization for evolving responses.
