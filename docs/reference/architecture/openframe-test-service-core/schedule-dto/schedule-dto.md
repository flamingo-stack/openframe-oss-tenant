# Schedule Dto

The Schedule Dto module defines the test-service data-transfer objects used to represent script-scheduling data in OpenFrame integration and feature tests. It is supplied by the OpenFrame OSS Library and consumed by this repository through the `com.openframe.oss:openframe-test-service-core` artifact.

The module contains two Jackson-compatible DTOs:

- `ScheduleDeviceCriteria`, which models device-selection constraints for criteria-based schedules.
- `ScriptScheduleEdge`, which models one cursor-based schedule connection entry and its nested schedule node.

The source files are maintained in the OpenFrame OSS Library:

- [`ScheduleDeviceCriteria.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/schedule/ScheduleDeviceCriteria.java)
- [`ScriptScheduleEdge.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/schedule/ScriptScheduleEdge.java)

## Module Scope

Schedule Dto is a contract layer rather than a scheduling engine. It does not calculate execution times, select devices, call APIs, or persist schedules. Instead, it provides Java objects that can be serialized from API responses and used by test flows that inspect script schedules and their assigned devices.

The module is part of the `openframe-test-service-core` library, which this repository runs through the OpenFrame test service. The DTOs therefore describe test-facing representations of scheduling responses rather than the implementation of scheduling itself.

## Architecture Overview

The two DTOs cover complementary parts of a schedule response:

1. A connection edge identifies one schedule result and its pagination cursor.
2. The nested schedule node can carry criteria describing which devices a criteria-based schedule targets.
3. Jackson maps JSON fields into the DTOs while ignoring fields introduced by compatible API versions.

```mermaid
flowchart LR
    ApiResponse["Schedule API Response"] --> Edge["ScriptScheduleEdge"]
    Edge --> Node["ScriptSchedule node"]
    Node --> Criteria["ScheduleDeviceCriteria"]
    Criteria --> Organizations["organizationIds"]
    Criteria --> Devices["deviceTypes"]
    Criteria --> OperatingSystems["osTypes"]
    Edge --> Cursor["cursor"]
```

## Core Components

### Schedule Device Criteria

`ScheduleDeviceCriteria` stores the persisted “Select Devices by Criteria” rule for a criteria-based schedule. Its three lists are independent whitelists:

| Field | Type | Meaning |
| --- | --- | --- |
| `organizationIds` | `List<String>` | Organizations whose devices may be selected. |
| `deviceTypes` | `List<String>` | Device types permitted by the rule. |
| `osTypes` | `List<String>` | Operating-system types permitted by the rule. |

An empty or `null` list means that dimension imposes no constraint. The source contract specifies that criteria are `null` for specific-device schedules. This distinction lets consumers differentiate “no restriction for this dimension” from a schedule that does not use criteria selection at all.

The class uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`, providing standard accessors, value methods, a builder, and both constructor forms. Jackson’s `@JsonIgnoreProperties(ignoreUnknown = true)` makes deserialization tolerant of response fields that are not represented by this DTO.

### Script Schedule Edge

`ScriptScheduleEdge` represents one item in a cursor-based schedule connection. It contains:

| Field | Type | Meaning |
| --- | --- | --- |
| `node` | `ScriptSchedule` | The schedule payload for the edge. |
| `cursor` | `String` | The pagination cursor associated with the item. |

`ScriptSchedule` is imported from the same schedule-test data model used by the OpenFrame OSS Library. The edge does not interpret the node or cursor; it preserves the connection shape so test clients can inspect schedule records and continue pagination according to the surrounding API contract.

Like `ScheduleDeviceCriteria`, the edge uses Lombok-generated data methods and constructors and ignores unknown JSON properties during deserialization.

## Data Flow

The following flow shows how a schedule result is represented when a test reads a paginated response.

```mermaid
sequenceDiagram
    participant Test as "Schedule Test"
    participant Api as "Schedule API"
    participant Jackson as "Jackson Mapper"
    participant Edge as "ScriptScheduleEdge"
    participant Node as "ScriptSchedule"

    Test->>Api: Request script schedules
    Api-->>Test: Return connection JSON
    Test->>Jackson: Deserialize one edge
    Jackson->>Edge: Populate node and cursor
    Edge->>Node: Expose schedule payload
    Node-->>Test: Read schedule details
    Test->>Node: Inspect criteria when present
    Node-->>Test: Return organization, device, and OS constraints
```

## Serialization and Compatibility

Both DTOs are designed for JSON-bound test data:

- Jackson can instantiate them through the no-argument constructors.
- Lombok-generated setters support field population during deserialization.
- `@JsonIgnoreProperties(ignoreUnknown = true)` prevents unrelated response additions from breaking existing tests.
- Builders and all-argument constructors support programmatic fixture construction.

The DTOs do not define validation annotations. Consumers should apply domain expectations at the test or service layer, such as checking that criteria are absent for specific-device schedules or that a cursor is present when pagination is expected.

## Schedule Selection Semantics

The criteria model supports three independent filtering dimensions. A consumer can treat each non-empty list as a whitelist and combine the active dimensions according to the scheduling API’s selection semantics.

```mermaid
flowchart TD
    Schedule["Schedule node"] --> Type{"Selection mode?"}
    Type -->|"Specific"| Specific["Use explicitly assigned devices"]
    Type -->|"Criteria"| CriteriaMode["Read ScheduleDeviceCriteria"]
    CriteriaMode --> Organization["Apply organizationIds when constrained"]
    Organization --> DeviceType["Apply deviceTypes when constrained"]
    DeviceType --> OsType["Apply osTypes when constrained"]
    OsType --> Result["Evaluate eligible devices"]
    Specific --> Result
```

## Usage in Test Flows

Schedule Dto is most useful in tests that validate script scheduling and device assignment. A typical consumer flow is:

1. Request a page of script schedules.
2. Deserialize each connection item as `ScriptScheduleEdge`.
3. Read the nested `ScriptSchedule` node.
4. Inspect its device-selection mode and, when applicable, its `ScheduleDeviceCriteria`.
5. Use the cursor to request a subsequent page when the surrounding API response indicates more results.

The DTOs intentionally leave request construction, pagination control, schedule mutation, and assertion policy to their callers. This keeps the data model reusable across API tests and UI-oriented test helpers.

## Dependencies and Ownership

| Dependency or concern | Role |
| --- | --- |
| `com.openframe.oss:openframe-test-service-core` | Publishes the DTO classes used by the test service. |
| Jackson annotations | Define tolerant JSON deserialization behavior. |
| Lombok | Generates constructors, accessors, builders, and data methods. |
| `ScriptSchedule` | Supplies the nested schedule payload referenced by `ScriptScheduleEdge`. |
| Schedule API contract | Defines the connection shape, cursor semantics, and criteria meaning consumed by tests. |

The dependency is pinned in this repository through the OpenFrame OSS Library release line recorded for the service. The DTO source itself is external to this repository; changes should be coordinated with the library contract and the tests that consume it.

## Design Considerations

- **Null versus empty criteria:** A `null` criteria object denotes that criteria selection is not applicable, while empty lists inside a criteria object mean that particular dimension is unrestricted.
- **Forward-compatible reads:** Unknown JSON fields are ignored, allowing the test service to read responses containing newer fields.
- **Connection-oriented representation:** The edge separates pagination metadata from the schedule payload, preserving the API’s connection model.
- **No business logic:** Filtering, validation, pagination, and assertions remain outside the DTOs.

## Related Test Coverage

The broader OpenFrame OSS test service contains script and schedule feature tests that exercise schedule creation, schedule retrieval, schedule execution history, and device assignment behavior. Schedule Dto provides the response shapes those tests can deserialize; it does not itself define the test cases.

For implementation details beyond these response models, refer to the schedule and script test-service components in the OpenFrame OSS Library.