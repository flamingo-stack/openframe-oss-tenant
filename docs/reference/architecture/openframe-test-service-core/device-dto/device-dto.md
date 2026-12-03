# Device Dto

## Purpose

The Device Dto module defines the Java data-transfer objects and enumerations used by the OpenFrame test-service layer to represent device categories, connection state, installed agents, tags, and filter options. The module is supplied by the `com.openframe.oss:openframe-test-service-core` artifact from the OpenFrame OSS Library and is executed by this repository's `openframe/services/openframe-test` service.

The DTOs are deliberately small transport models. They describe the JSON-shaped data consumed by test flows and page objects without embedding persistence, validation, or business-process behavior.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library rather than in this repository. The package is `com.openframe.test.data.dto.device`. The source files are versioned at commit `7a569d782b661df3a80986fb78063b66ec1c244b`.

| Type | Kind | Responsibility |
| --- | --- | --- |
| `ConnectionStatus` | Enum | Describes the connection state of a device or related service. |
| `DeviceType` | Enum | Classifies the kind of device represented by a record. |
| `DeviceFilterOption` | DTO | Carries a selectable device-filter value, label, and result count. |
| `DeviceWithConnections` | DTO | Wraps the tool connections associated with a device. |
| `InstalledAgent` | DTO | Represents an agent installed on a machine. |
| `Tag` | DTO | Represents an API device tag with a key and one or more values. |
| `TagFilterOption` | DTO | Carries a tag key/value filter choice and its result count. |

## Architecture Overview

Device Dto sits at the boundary between OpenFrame test workflows and API responses. Enumerations constrain recurring categorical values, while Lombok-backed DTOs provide mutable Java objects that Jackson can deserialize from responses and that test code can construct with builders.

```mermaid
flowchart LR
    TestService["OpenFrame Test Service"] --> TestFlows["API And UI Test Flows"]
    TestFlows --> DeviceDto["Device Dto"]
    DeviceDto --> Enums["ConnectionStatus And DeviceType"]
    DeviceDto --> Records["Device, Agent, Tag And Filter Records"]
    Records --> Jackson["Jackson JSON Mapping"]
    Records --> ToolConnection["ToolConnection Dependency"]
    Jackson --> Responses["Device API Responses"]
```

The `ToolConnection` type referenced by `DeviceWithConnections` is not part of the supplied Device Dto component set. This document therefore describes the field contract without asserting its implementation details.

## Data Flow

```mermaid
sequenceDiagram
    participant API as "OpenFrame API"
    participant Mapper as "Jackson Mapper"
    participant DTO as "Device Dto"
    participant Test as "Test Flow"

    API-->>Mapper: Device response JSON
    Mapper->>DTO: Instantiate DTO and enum values
    DTO-->>Test: Typed device data
    Test->>DTO: Read fields or build filter criteria
    Test-->>API: Request using selected device or tag values
```

## Enumerations

### Connection Status

`ConnectionStatus` defines three states:

- `CONNECTED`: the represented connection is available.
- `DISCONNECTED`: the represented connection is not currently available.
- `ERROR`: the connection could not be established or is in an error state.

The enum has no custom serialization logic. Its wire representation therefore follows the standard enum-name convention unless configured otherwise by the surrounding Jackson setup.

Source: [ConnectionStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/ConnectionStatus.java)

### Device Type

`DeviceType` classifies managed assets using the following values:

- `DESKTOP`
- `LAPTOP`
- `SERVER`
- `MOBILE_DEVICE`
- `TABLET`
- `NETWORK_DEVICE`
- `IOT_DEVICE`
- `VIRTUAL_MACHINE`
- `CONTAINER_HOST`
- `OTHER`

As with `ConnectionStatus`, the enum contains no custom conversion methods or annotations. Consumers should use the exact names expected by the API contract.

Source: [DeviceType.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceType.java)

## Device And Agent Records

### Device With Connections

`DeviceWithConnections` is a response wrapper containing one property:

| Field | Type | Meaning |
| --- | --- | --- |
| `toolConnections` | `List<ToolConnection>` | Tool connections associated with the device. |

The class uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization tolerant of additional API fields. The class does not enforce a non-null list, uniqueness, or connection-state rules.

Source: [DeviceWithConnections.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceWithConnections.java)

### Installed Agent

`InstalledAgent` represents an agent installed on a machine:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Agent identifier. |
| `machineId` | `String` | Identifier of the machine hosting the agent. |
| `agentType` | `String` | Agent category or implementation name. |
| `version` | `String` | Installed agent version. |
| `createdAt` | `String` | Creation timestamp as received from the API. |
| `updatedAt` | `String` | Last-update timestamp as received from the API. |

Timestamps remain strings at this boundary, so parsing, timezone handling, and format validation belong to the caller or the API contract rather than this DTO.

Source: [InstalledAgent.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/InstalledAgent.java)

## Tags And Filter Options

### Tag

`Tag` models the API representation of a device tag. A tag is not a flat name: `key` identifies the tag dimension and `values` contains one or more values, such as a purpose key paired with an `auto_test` value.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `String` | Tag identifier. |
| `key` | `String` | Tag key or dimension. |
| `values` | `List<String>` | Values assigned to the key. |
| `description` | `String` | Human-readable description. |
| `color` | `String` | Presentation color. |
| `createdAt` | `String` | Creation timestamp from the API. |

The class accepts unknown JSON properties, which allows the API to add response fields without breaking test deserialization.

Source: [Tag.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/Tag.java)

### Device Filter Option

`DeviceFilterOption` represents one device-filter choice:

| Field | Type | Meaning |
| --- | --- | --- |
| `value` | `String` | Machine-readable filter value. |
| `label` | `String` | Human-readable filter label. |
| `count` | `Integer` | Number of matching results. |

`count` is nullable because the class contains no validation or defaulting behavior.

Source: [DeviceFilterOption.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceFilterOption.java)

### Tag Filter Option

`TagFilterOption` represents a selectable tag filter:

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | `String` | Tag dimension to filter. |
| `value` | `String` | Value within that dimension. |
| `count` | `Integer` | Number of matching results. |

Unlike `Tag`, this type is a compact filter projection and does not carry an ID, description, color, or timestamp.

Source: [TagFilterOption.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/TagFilterOption.java)

## Serialization And Construction Conventions

All four record-like classes use the same conventions:

- Lombok `@Data` supplies accessors, mutators, equality, hash-code, and string rendering.
- `@Builder` supports readable fixture construction in tests.
- `@NoArgsConstructor` supports Jackson and reflective construction.
- `@AllArgsConstructor` supports complete programmatic construction.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows forward-compatible response parsing.

The two enums do not use Lombok or Jackson annotations. No DTO defines validation annotations, custom setters, normalization, default values, or domain behavior.

A typical fixture can therefore be assembled with a generated builder:

```java
TagFilterOption option = TagFilterOption.builder()
    .key("purpose")
    .value("auto_test")
    .count(3)
    .build();
```

## Integration Boundaries

Device Dto is a model layer used by the test-service artifact. It is not itself an API controller, repository, message publisher, or persistence model. Its main integration boundaries are:

1. **Jackson response mapping:** API JSON is converted into tolerant DTO instances.
2. **Test fixtures:** builders and all-argument constructors make expected response data easy to express.
3. **Device filtering:** filter options expose the machine-readable values used when selecting devices or tags.
4. **Connection inspection:** `DeviceWithConnections` groups tool-connection data for device-related assertions.
5. **Agent inventory checks:** `InstalledAgent` exposes machine association and version metadata for test verification.

## Compatibility Considerations

- Preserve enum names when changing API fixtures or assertions; renaming an enum constant changes the default wire value.
- Treat nullable strings, lists, and counts as possible inputs because the DTOs do not impose required-field constraints.
- Keep timestamps as strings unless the API contract and all consumers are migrated together.
- Preserve the tag model's key-plus-list-of-values shape. Flattening `Tag.values` into a single name would change the API contract documented by the source class.
- Additive API response fields are safe for these DTOs because unknown JSON properties are ignored on the annotated classes.

## Source Index

All implementation links below point to the OpenFrame OSS Library, which supplies the artifact consumed by this repository:

- [ConnectionStatus](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/ConnectionStatus.java)
- [DeviceFilterOption](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceFilterOption.java)
- [DeviceType](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceType.java)
- [DeviceWithConnections](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceWithConnections.java)
- [InstalledAgent](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/InstalledAgent.java)
- [Tag](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/Tag.java)
- [TagFilterOption](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/TagFilterOption.java)
