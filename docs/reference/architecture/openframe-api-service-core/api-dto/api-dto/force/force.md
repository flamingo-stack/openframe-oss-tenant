# Force

The Force sub-module models targeted update requests and tool-agent update results.

## Components

- `ForceClientUpdateRequest` contains `List<String> machineIds` for client updates.
- `ForceToolUpdateRequest` contains `machineIds` and the target `toolAgentId`.
- `ForceToolAgentUpdateResponse` wraps `List<ForceToolAgentUpdateResponseItem> items`. The item type is referenced but was not supplied as a core component.

```mermaid
flowchart LR
    Caller["API Caller"] --> Request["Force Update Request"]
    Request --> Service["Update Service"]
    Service --> Agent["Client or Tool Agent"]
    Service --> Response["Force Tool Agent Update Response"]
    Response --> Caller
```

These Lombok `@Data` classes contain no validation, authorization, delivery, execution, or persistence behavior. The consuming service must define empty-list handling, identifier validation, partial success, and item-level result semantics.

## Source Files

- [ForceClientUpdateRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceClientUpdateRequest.java)
- [ForceToolUpdateRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/request/ForceToolUpdateRequest.java)
- [ForceToolAgentUpdateResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/force/response/ForceToolAgentUpdateResponse.java)
