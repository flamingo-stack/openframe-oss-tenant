# Notification Dto

The Notification Dto module defines the notification edge model used by the OpenFrame test service. It represents one item in a cursor-based notification connection: the `node` contains the notification payload, while `cursor` identifies the item’s position for pagination.

The module contains one documented component, `NotificationEdge`, from the `openframe-test-service-core` artifact in the OpenFrame OSS Library. The referenced `Notification` type is not included in the supplied component set, so this document describes it only as the payload type held by the edge.

## Module Scope

| Item | Details |
| --- | --- |
| Module | Notification Dto |
| Artifact | `com.openframe.oss:openframe-test-service-core` |
| Package | `com.openframe.test.data.dto.notification` |
| Component | `NotificationEdge` |
| Runtime role | Test-service data-transfer model |
| Serialization | Jackson-compatible JSON model |
| Pagination model | Node plus cursor |

## Architecture Overview

Notification Dto is a small boundary model rather than a service or persistence component. A notification query or test flow can produce a connection edge, serialize it as JSON, and pass it to consumers that inspect the notification payload and pagination cursor.

```mermaid
flowchart LR
    Query["Notification Query Or Test Flow"] --> Edge["NotificationEdge"]
    Edge --> Node["Notification Payload"]
    Edge --> Cursor["Pagination Cursor"]
    Edge --> Json["Jackson JSON Serialization"]
    Json --> Consumer["Test-Service Consumer"]
```

The module does not define query execution, storage, transport, or notification business rules. Those responsibilities remain outside this DTO and are represented here only as the surrounding context in which the edge can be used.

## Component Structure

### NotificationEdge

`NotificationEdge` is a mutable Java data-transfer object with two fields:

| Field | Type | Purpose |
| --- | --- | --- |
| `node` | `Notification` | Holds the notification represented by this connection edge. |
| `cursor` | `String` | Holds the opaque position marker used to continue pagination. |

The class is annotated with Lombok and Jackson annotations:

- `@Data` generates accessors and common object methods.
- `@Builder` provides a builder-based construction style.
- `@NoArgsConstructor` provides a no-argument constructor.
- `@AllArgsConstructor` provides a constructor for both fields.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows deserialization to tolerate JSON properties that are not represented by the class.

```java
package com.openframe.test.data.dto.notification;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@JsonIgnoreProperties(ignoreUnknown = true)
public class NotificationEdge {
    private Notification node;
    private String cursor;
}
```

## Data Flow

The edge separates the notification payload from its pagination metadata. This lets a consumer process the current notification while retaining the cursor needed to request the next page.

```mermaid
flowchart TD
    Start["Notification Connection Result"] --> Build["Create NotificationEdge"]
    Build --> AssignNode["Assign Notification To node"]
    Build --> AssignCursor["Assign Position Marker To cursor"]
    AssignNode --> EdgeData["Complete Edge"]
    AssignCursor --> EdgeData
    EdgeData --> Serialize["Serialize Or Consume Edge"]
    Serialize --> Next["Use cursor For Next-Page Request"]
```

The cursor is modeled as a `String` and should therefore be treated as an opaque value. This class does not parse, validate, generate, or advance the cursor.

## Component Interaction

`NotificationEdge` has a deliberately narrow interaction surface. It depends on the `Notification` payload type and on framework-provided serialization and code-generation behavior.

```mermaid
classDiagram
    class NotificationEdge {
        +Notification node
        +String cursor
        +getNode() Notification
        +setNode(Notification) void
        +getCursor() String
        +setCursor(String) void
    }
    class Notification {
        <<payload type>>
    }
    NotificationEdge --> Notification : contains
```

The generated accessor methods shown in the diagram are supplied by Lombok through `@Data`; they are not handwritten in the source file.

## Serialization Behavior

Jackson can serialize the two declared fields as part of the edge representation. During deserialization, unknown JSON properties are ignored because of `@JsonIgnoreProperties(ignoreUnknown = true)`. This makes the DTO tolerant of additional response metadata introduced by an upstream producer.

A representative shape, based only on the declared fields, is:

```json
{
  "node": {},
  "cursor": "opaque-position-token"
}
```

The contents of `node` depend on the separately defined `Notification` type and are intentionally not expanded here.

## Construction And Usage Pattern

The Lombok builder supports explicit construction when both the notification payload and cursor are available.

```java
NotificationEdge edge = NotificationEdge.builder()
    .node(notification)
    .cursor(cursor)
    .build();
```

The generated no-argument and all-argument constructors support framework binding and direct construction respectively. The generated getters and setters support ordinary JavaBean-style access.

## Pagination Process

The module participates in cursor-based pagination as an edge-level contract:

1. A notification-producing operation obtains a notification and its position marker.
2. The operation places them in a `NotificationEdge` instance.
3. A consumer reads `node` to process the current item.
4. The consumer retains `cursor` when another page may be requested.
5. A subsequent operation uses that cursor according to the surrounding notification API’s pagination contract.

```mermaid
stateDiagram-v2
    [*] --> EdgeCreated
    EdgeCreated --> PayloadConsumed
    PayloadConsumed --> CursorRetained
    CursorRetained --> NextPageRequested
    NextPageRequested --> EdgeCreated
    CursorRetained --> [*]
```

`NotificationEdge` itself does not control the transition between pages; it only carries the data required by the surrounding flow.

## Dependency And Ownership Boundaries

The component has three direct boundaries:

- **Payload boundary:** `NotificationEdge` references `Notification`, whose definition was not part of the supplied core components.
- **Serialization boundary:** Jackson interprets the DTO during JSON serialization and deserialization.
- **Code-generation boundary:** Lombok supplies constructors, accessors, builder support, and common methods at compile time.

No repository-local persistence or service dependency is declared in the supplied source. The source file belongs to the OpenFrame OSS Library and is consumed by this repository’s OpenFrame test service.

## Design Considerations

- Keep `cursor` opaque. Pagination encoding and validation belong to the producer or pagination layer.
- Treat `node` as the primary business payload and avoid placing pagination logic in this DTO.
- Preserve unknown-property tolerance when compatibility with evolving response payloads is required.
- If the `Notification` model changes, review serialization compatibility for any tests or clients that consume notification edges.
- Because `@Data` makes the object mutable, callers should avoid sharing an instance across concurrent mutation boundaries without appropriate synchronization or copying.

## Source Reference

The implementation is maintained in the OpenFrame OSS Library:

[NotificationEdge.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/notification/NotificationEdge.java)
