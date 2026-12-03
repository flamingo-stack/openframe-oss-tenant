# Software Dto

## Overview

The Software Dto module defines the software-related response objects used by the OpenFrame test service. It models paginated GraphQL-style connections for software inventory and vulnerabilities, together with a compact vulnerability summary for a software title.

The module is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from OpenFrame OSS Library version 7.0.11. The source files are consumed by this repository's `openframe/services/openframe-test` service.

## Responsibilities

The Software Dto module has four related responsibilities:

- Represent a page edge for software records with a software node and pagination cursor.
- Represent a page edge for software installed on a device.
- Represent a page edge for vulnerabilities associated with software.
- Represent vulnerability roll-up information, including the highest severity and CVE count for a software title.

All five DTOs are Jackson-compatible and use Lombok to provide standard data-object behavior, builders, and constructors.

## Architecture Overview

The module is a transport-model layer. It does not contain business logic, persistence, network calls, or validation rules. Connection-edge DTOs wrap domain nodes and cursors, while the summary DTO provides aggregate vulnerability metadata.

```mermaid
flowchart TD
    SoftwareConnection["Software Connection"] --> SoftwareEdge["Software Edge"]
    SoftwareEdge --> SoftwareNode["Software Node"]
    SoftwareEdge --> SoftwareCursor["Pagination Cursor"]
    SoftwareOnDeviceConnection["Software On Device Connection"] --> SoftwareOnDeviceEdge["Software On Device Edge"]
    SoftwareOnDeviceEdge --> SoftwareOnDeviceNode["Software On Device Node"]
    SoftwareOnDeviceEdge --> DeviceCursor["Pagination Cursor"]
    SoftwareVulnerabilityConnection["Software Vulnerability Connection"] --> SoftwareVulnerabilityEdge["Software Vulnerability Edge"]
    SoftwareVulnerabilityEdge --> SoftwareVulnerabilityNode["Software Vulnerability Node"]
    SoftwareVulnerabilityEdge --> VulnerabilityCursor["Pagination Cursor"]
    VulnerabilityConnection["Vulnerability Connection"] --> VulnerabilityEdge["Vulnerability Edge"]
    VulnerabilityEdge --> VulnerabilityNode["Vulnerability Node"]
    VulnerabilityEdge --> RelatedCursor["Pagination Cursor"]
    SoftwareNode --> VulnerabilitySummary["Software Vulnerability Summary"]
    VulnerabilitySummary --> Severity["Highest Severity"]
    VulnerabilitySummary --> CveCount["CVE Count"]
```

## Component Inventory

| Component | Role | Main fields |
| --- | --- | --- |
| `SoftwareEdge` | One page edge in a software connection | `node`, `cursor` |
| `SoftwareOnDeviceEdge` | One page edge in a software-on-device connection | `node`, `cursor` |
| `SoftwareVulnerabilityEdge` | One page edge in a software-vulnerability connection | `node`, `cursor` |
| `SoftwareVulnerabilitySummary` | Vulnerability roll-up for a software title | `highestSeverity`, `cveCount` |
| `VulnerabilityEdge` | One page edge in a vulnerability connection | `node`, `cursor` |

## Connection Edge DTOs

### Software Edge

`SoftwareEdge` represents one item in a `SoftwareConnection`. Its `node` field carries the referenced `Software` object, and its `cursor` field carries the position used for connection pagination.

The class is annotated with Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. `@JsonIgnoreProperties(ignoreUnknown = true)` allows deserialization to tolerate additional response properties.

Source: [SoftwareEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareEdge.java)

### Software On Device Edge

`SoftwareOnDeviceEdge` represents one item in a `SoftwareOnDeviceConnection`. The `node` field identifies the software installation or software record as represented on a device, while `cursor` supports traversal through the connection.

Like the other edge DTOs, it is a mutable Lombok data object with builder and no-argument construction support. Unknown JSON properties are ignored during deserialization.

Source: [SoftwareOnDeviceEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareOnDeviceEdge.java)

### Software Vulnerability Edge

`SoftwareVulnerabilityEdge` represents one item in a `SoftwareVulnerabilityConnection`. Its `node` field contains the associated `SoftwareVulnerability` object, and its `cursor` field identifies the edge position in a paginated result.

The DTO intentionally remains a transport wrapper: it does not calculate severity, resolve CVEs, or apply filtering.

Source: [SoftwareVulnerabilityEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareVulnerabilityEdge.java)

### Vulnerability Edge

`VulnerabilityEdge` represents one item in a `VulnerabilityConnection`. The `node` field contains the referenced `Vulnerability` object, and `cursor` supports pagination through the vulnerability collection.

The class follows the same Jackson and Lombok conventions as the software-specific edge types, keeping connection responses structurally consistent.

Source: [VulnerabilityEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/VulnerabilityEdge.java)

## Vulnerability Summary

### Software Vulnerability Summary

`SoftwareVulnerabilitySummary` provides an aggregate view of vulnerabilities for a software title:

- `highestSeverity` stores the highest CVE severity represented in the roll-up.
- `cveCount` stores the number of CVEs included in the roll-up.

Both fields are nullable reference types in the Java model. Consumers should therefore handle missing summary values when responses are incomplete or when no vulnerability data is available.

The summary is separate from `SoftwareVulnerabilityEdge`: the edge transports individual vulnerability nodes, while the summary transports aggregate information.

Source: [SoftwareVulnerabilitySummary.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/software/SoftwareVulnerabilitySummary.java)

## Data Flow

A typical response flow carries connection edges from the service response into test-service DTOs. The cursor is retained alongside each node so callers can continue pagination, while the summary can be displayed without expanding every vulnerability record.

```mermaid
sequenceDiagram
    participant Service as "OpenFrame Test Service"
    participant Response as "Connection Response"
    participant Edge as "Software DTO Edge"
    participant Consumer as "Test Consumer"

    Service->>Response: Return software or vulnerability connection
    Response->>Edge: Deserialize node and cursor
    Edge->>Consumer: Expose typed edge
    Consumer->>Consumer: Read node data and pagination cursor
    Service->>Consumer: Provide vulnerability summary when requested
```

## Serialization and Construction Conventions

Each component uses the following conventions:

- Jackson deserialization ignores unknown JSON properties through `@JsonIgnoreProperties(ignoreUnknown = true)`.
- Lombok `@Data` supplies getters, setters, equality, hash-code, and string representation methods.
- Lombok `@Builder` supports explicit construction in tests and fixtures.
- Lombok `@NoArgsConstructor` supports framework and Jackson construction.
- Lombok `@AllArgsConstructor` supports complete object construction.

These conventions make the DTOs suitable for both response deserialization and test setup without introducing domain behavior into the transport layer.

## Module Boundaries

The provided components reference the `Software`, `SoftwareOnDevice`, `SoftwareVulnerability`, and `Vulnerability` node types, but those node classes are not part of the supplied Software Dto component set. This module documents how those nodes are wrapped in connection edges and how vulnerability aggregates are represented; it does not define the node schemas themselves.

The module also does not define connection containers, page information objects, query implementations, or service-level filtering. Those responsibilities belong to the surrounding test-service and API contracts.

## Usage Considerations

When consuming these DTOs:

1. Treat `cursor` as an opaque pagination value rather than parsing or modifying it.
2. Check whether `node` is present before reading node-specific fields.
3. Treat `highestSeverity` as a service-provided severity label, not as a value to compare without an agreed severity ordering.
4. Treat `cveCount` as an aggregate count associated with the summary, not necessarily the size of a currently loaded edge page.
5. Preserve unknown response fields during forward-compatible deserialization by retaining the existing Jackson configuration.

## Dependency and Ownership

The source implementation belongs to the OpenFrame OSS Library repository and is pinned by this repository at version 7.0.11. This repository uses the artifact through the OpenFrame test service rather than defining a local duplicate of these DTOs.

For the repository's broader service and deployment relationships, refer to the surrounding module documentation and the OpenFrame OSS Library source linked above.
