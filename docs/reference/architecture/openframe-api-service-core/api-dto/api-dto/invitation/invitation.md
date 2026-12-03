# Invitation

The Invitation sub-module defines `UpdateInvitationStatusRequest`, a mutable DTO with one `InvitationStatus status` field.

## Behavior

The field is annotated with Jakarta Validation `@NotNull`, so a missing status fails structural validation. Lombok `@Data` supplies accessors and value methods. The class does not define valid enum values, transition rules, routes, persistence, or a response model.

```mermaid
flowchart LR
    Client["API Client"] --> Request["Update Invitation Status Request"]
    Request --> Validation["Jakarta Validation"]
    Validation --> Processor["Invitation Processing"]
```

`InvitationStatus` was referenced but not included in the supplied core components; its values and transition policy must be documented with its verified implementation.

## Source File

[UpdateInvitationStatusRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/invitation/UpdateInvitationStatusRequest.java)
