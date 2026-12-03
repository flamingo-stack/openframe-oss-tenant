# Device Dto

The Device Dto module defines the transport models used by OpenFrame test-service flows to represent managed devices, their connection state, installed agents, and filtering metadata. It is part of the `com.openframe.oss:openframe-test-service-core` artifact and is consumed by this repository's `openframe/services/openframe-test` service.

The module is intentionally data-focused. Its classes provide JavaBean properties, JSON deserialization support, builders, and value accessors, while the two enums constrain device and connection classifications.

## Module Source And Ownership

The Device Dto module is implemented in the OpenFrame OSS Library rather than directly in this repository. The pinned upstream artifact is `com.openframe.oss:openframe-test-service-core` version `7.0.11`.

The source files are available in the upstream repository at the following verified locations:

- [ConnectionStatus.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/ConnectionStatus.java)
- [DeviceFilterOption.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceFilterOption.java)
- [DeviceType.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceType.java)
- [DeviceWithConnections.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/DeviceWithConnections.java)
- [InstalledAgent.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/InstalledAgent.java)
- [Tag.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/Tag.java)
- [TagFilterOption.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/device/TagFilterOption.java)

## Architecture Overview

The module separates categorical values from JSON-friendly response models. Device and connection categories are represented by enums, while filter options, tags, installed agents, and connection collections are represented by mutable DTOs.

```mermaid
flowchart LR
    Consumer["OpenFrame Test Service"] --> Models["Device Dto Models"]
    Models --> Categories["Connection Status and Device Type"]
    Models --> Filters["Device and Tag Filter Options"]
    Models --> Inventory["Installed Agent"]
    Models --> Tags["Tag"]
    Models --> Connections["Device With Connections"]
    Connections --> ToolConnection["Tool Connection Type"]
```

`ToolConnection` is referenced by `DeviceWithConnections` but is not one of the core components supplied for this module. Its detailed shape is therefore outside the documented scope of this page.

## Core Components

### Connection Status

`ConnectionStatus` is an enum that communicates the state of a device-side connection:

- `CONNECTED` indicates an active connection.
- `DISCONNECTED` indicates that the connection is not active.
- `ERROR` indicates a connection failure or error state.

Because the values are enum constants, consumers should treat their serialized representation as a contract and avoid assuming that arbitrary strings are accepted.

### Device Type

`DeviceType` classifies the kind of managed endpoint. It supports the following values:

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

The `OTHER` value provides a fallback for devices that do not fit the more specific categories.

### Device Filter Option

`DeviceFilterOption` represents an option shown by a device filter or aggregation control. It contains:

| Property | Type | Purpose |
| --- | --- | --- |
| `value` | `String` | Machine-readable filter value. |
| `label` | `String` | Human-readable display label. |
| `count` | `Integer` | Number of devices represented by the option. |

The class is annotated with Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. It also uses Jackson `@JsonIgnoreProperties(ignoreUnknown = true)`, allowing response payloads to evolve with additional fields without breaking deserialization.

### Tag Filter Option

`TagFilterOption` represents a tag-based filter choice. It contains:

| Property | Type | Purpose |
| --- | --- | --- |
| `key` | `String` | Tag key used for filtering. |
| `value` | `String` | Specific value associated with the key. |
| `count` | `Integer` | Number of matching devices or records. |

Like `DeviceFilterOption`, it is builder-enabled, supports both no-argument and all-argument construction, exposes Lombok-generated accessors, and ignores unknown JSON properties.

### Tag

`Tag` models the API representation of a device tag. A tag is not a flat name; it is a key carrying a list of values, such as a purpose key with one or more values. Its properties are:

| Property | Type | Purpose |
| --- | --- | --- |
| `id` | `String` | Tag identifier. |
| `key` | `String` | Tag namespace or key. |
| `values` | `List<String>` | Values assigned to the key. |
| `description` | `String` | Optional descriptive text. |
| `color` | `String` | Presentation color associated with the tag. |
| `createdAt` | `String` | Tag creation timestamp as supplied by the API. |

`Tag` uses the same Lombok and Jackson annotations as the filter DTOs. The list-valued `values` property is the important modeling distinction: consumers should preserve it as a collection rather than flattening it into a single string.

### Installed Agent

`InstalledAgent` describes an agent installed on a machine. Its properties are:

| Property | Type | Purpose |
| --- | --- | --- |
| `id` | `String` | Installed-agent identifier. |
| `machineId` | `String` | Identifier of the machine hosting the agent. |
| `agentType` | `String` | Agent classification. |
| `version` | `String` | Installed agent version. |
| `createdAt` | `String` | Creation timestamp as supplied by the API. |
| `updatedAt` | `String` | Last update timestamp as supplied by the API. |

The timestamp fields remain strings in this DTO. Date parsing, timezone interpretation, and validation are consequently responsibilities of the consuming service or test fixture rather than this model.

### Device With Connections

`DeviceWithConnections` is a wrapper for connection information associated with a device. It contains one property:

| Property | Type | Purpose |
| --- | --- | --- |
| `toolConnections` | `List<ToolConnection>` | Tool connections associated with the device. |

The wrapper uses the same JSON-tolerant construction pattern as the other object DTOs. It allows the service contract to return connection collections as a named field and leaves the details of each `ToolConnection` to its defining module.

## Data Flow

The DTOs participate in a read-and-assert flow rather than implementing business logic. A test-service operation receives a response, Jackson maps recognized fields into these models, and test or service code inspects the resulting categories and properties.

```mermaid
flowchart TD
    Response["Device API Response"] --> Jackson["Jackson Deserialization"]
    Jackson --> DeviceModel["Device Dto Object"]
    DeviceModel --> Status["Connection Status"]
    DeviceModel --> Type["Device Type"]
    DeviceModel --> Agent["Installed Agent"]
    DeviceModel --> TagData["Tag and Tag Filter Option"]
    DeviceModel --> DeviceFilter["Device Filter Option"]
    DeviceModel --> ToolData["Device With Connections"]
    Status --> Assertions["Service or Test Assertions"]
    Type --> Assertions
    Agent --> Assertions
    TagData --> Assertions
    DeviceFilter --> Assertions
    ToolData --> Assertions
```

## Serialization And Construction Behavior

The object DTOs use the following conventions:

- `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization forward-compatible with fields not yet modeled by the class.
- `@NoArgsConstructor` supports Jackson-style property population.
- `@AllArgsConstructor` supports direct construction when all fields are available.
- `@Builder` supports readable fixture and test-object creation.
- `@Data` supplies getters, setters, equality, hash-code, and string representations through Lombok.

The enums do not define custom serialization methods. Their values therefore represent the complete set of modeled categories for this module.

## Component Relationships

The main relationships are structural rather than inheritance-based:

1. `DeviceFilterOption` and `TagFilterOption` provide count-bearing filter entries.
2. `Tag` provides the richer tag object that can be associated with device data.
3. `InstalledAgent` provides machine-level agent inventory details.
4. `DeviceWithConnections` groups one or more external `ToolConnection` values.
5. `ConnectionStatus` and `DeviceType` provide constrained categorical values used when device data is classified.

```mermaid
flowchart LR
    Device["Device Representation"] --> DeviceTypeNode["Device Type"]
    Device --> ConnectionStatusNode["Connection Status"]
    Device --> AgentNode["Installed Agent"]
    Device --> TagNode["Tag"]
    Device --> DeviceFilterNode["Device Filter Option"]
    Device --> TagFilterNode["Tag Filter Option"]
    Device --> ConnectionsNode["Device With Connections"]
```

## Usage Considerations

- Treat enum values as contract-level identifiers. Adding or changing a value can affect response assertions and client-side mappings.
- Preserve `Tag.values` as a list because a single tag key can carry multiple values.
- Treat nullable `Integer` counts as potentially absent rather than assuming that every filter option has a count.
- Treat timestamp strings as transport values. Parse them only where the consuming operation has an explicit format and timezone contract.
- Do not assume that unknown JSON fields are errors; the object DTOs deliberately ignore them.
- Keep `ToolConnection` handling aligned with its defining model because `DeviceWithConnections` only supplies the collection boundary.

## Summary

The Device Dto module is a compact contract layer for device-oriented test-service data. Its enums standardize device and connection categories, and its Lombok/Jackson DTOs provide tolerant, builder-friendly representations for filters, tags, installed agents, and tool connections. The module does not perform device operations, persistence, or validation; those concerns belong to the services that consume these transport models.
