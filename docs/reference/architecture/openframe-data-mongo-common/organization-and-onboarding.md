# Organization And Onboarding

## Overview

The Organization And Onboarding module defines the shared MongoDB document types and workflow vocabulary used to represent organization contact details and onboarding progress. It is part of the `openframe-data-mongo-common` library supplied by OpenFrame OSS Library and consumed by OpenFrame OSS Tenant at version `7.0.11`.

The module has two responsibilities:

- Model organization contact information as embedded documents rather than standalone collections.
- Provide stable enum values for tenant-wide and per-user onboarding workflows.

The module contains five core components:

| Area | Components | Responsibility |
| --- | --- | --- |
| Organization | `Address`, `ContactInformation`, `ContactPerson` | Represent physical and mailing addresses plus organizational contacts. |
| Onboarding | `TenantOnboardingStep`, `UserOnboardingStep` | Define the ordered vocabulary of tenant and user setup steps. |

## Module Boundaries

This module is a common data-model layer. It does not contain controllers, repositories, workflow orchestration, validation services, or UI code. Its classes are intended to be embedded in larger MongoDB documents or referenced by persistence records in other modules.

The source implementation is maintained in the upstream library:

- [`Address`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/Address.java)
- [`ContactInformation`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/ContactInformation.java)
- [`ContactPerson`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/ContactPerson.java)
- [`TenantOnboardingStep`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/onboarding/TenantOnboardingStep.java)
- [`UserOnboardingStep`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/onboarding/UserOnboardingStep.java)

## Architecture Overview

The module separates descriptive organization data from onboarding state vocabulary. Organization objects can be embedded in an owning document, while onboarding enums provide the allowed step identifiers for progress records managed elsewhere.

```mermaid
flowchart LR
    TenantDocument["Tenant or Organization Document"] --> ContactInformation["Contact Information"]
    ContactInformation --> ContactPerson["Contact Person"]
    ContactInformation --> PhysicalAddress["Physical Address"]
    ContactInformation --> MailingAddress["Mailing Address"]
    TenantProgress["Tenant Onboarding Progress"] --> TenantStep["Tenant Onboarding Step"]
    UserProgress["User Onboarding Progress"] --> UserStep["User Onboarding Step"]
```

## Organization Data Model

### Address

`Address` is a Lombok data class representing one postal address. The class is documented as an embedded document, so it is intended to be stored inside its owning organization or contact document rather than in its own MongoDB collection.

| Field | Type | Meaning |
| --- | --- | --- |
| `street1` | `String` | Primary street address line. |
| `street2` | `String` | Optional secondary street address line. |
| `city` | `String` | City or locality. |
| `state` | `String` | State, province, or equivalent administrative region. |
| `postalCode` | `String` | Postal or ZIP code. |
| `country` | `String` | Country. |

The class provides generated getters, setters, equality, hash-code, and string representation through Lombok `@Data`. Lombok `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor` support builder-based, empty-constructor, and full-constructor creation patterns.

### Contact Person

`ContactPerson` is an embedded representation of an individual associated with an organization. It does not define identity or persistence behavior of its own.

| Field | Type | Meaning |
| --- | --- | --- |
| `contactName` | `String` | Person's full name. |
| `title` | `String` | Job title or position. |
| `phone` | `String` | Phone number. |
| `email` | `String` | Email address. |

Like `Address`, the class uses Lombok-generated data methods, constructors, and a builder.

### Contact Information

`ContactInformation` groups contacts and organizational addresses into one embedded object.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `contacts` | `List<ContactPerson>` | Empty list | Contact people associated with the organization. |
| `physicalAddress` | `Address` | `null` | Physical location of the organization. |
| `mailingAddress` | `Address` | `null` | Mailing location of the organization. |
| `mailingAddressSameAsPhysical` | `Boolean` | `false` | Indicates whether the mailing address matches the physical address. |

The `contacts` list uses `@Builder.Default`, ensuring that builder-created instances start with an empty list when no contacts are supplied. The address-match flag also uses `@Builder.Default`; callers should set it explicitly when the mailing address is intentionally the same as the physical address.

## Onboarding Workflow Vocabulary

The onboarding enums define step identifiers. The comments in the source describe the progress records that use them, but those progress record classes are outside the provided module components.

### Tenant Onboarding Steps

`TenantOnboardingStep` represents the tenant-wide `Initial Setup` flow. The source comments state that one progress record per tenant tracks completion of these steps, in the following order:

1. `MSP_SETUP` — Configure the managed service provider context.
2. `CUSTOMERS_SETUP` — Configure customers.
3. `DEVICE_MANAGEMENT` — Configure device-management capabilities.
4. `MEET_MINGO` — Complete the Mingo introduction step.

```mermaid
flowchart TD
    TenantStart["Tenant Initial Setup"] --> MspSetup["MSP Setup"]
    MspSetup --> CustomersSetup["Customers Setup"]
    CustomersSetup --> DeviceManagement["Device Management"]
    DeviceManagement --> MeetMingo["Meet Mingo"]
    MeetMingo --> TenantComplete["Tenant Setup Complete"]
```

The enum order is significant for consumers that present the initial setup flow sequentially. Persistence and API layers should treat these names as stable serialized values.

### User Onboarding Steps

`UserOnboardingStep` represents the per-user `Get Started` flow. The source comments state that one progress record per `(userId, tenantId)` tracks completion. The enum contains these steps:

1. `MEET_MINGO`
2. `DEVICES`
3. `TICKETS`
4. `SCRIPTING`
5. `MONITORING`
6. `LOGGING`
7. `INCIDENTS`
8. `KNOWLEDGE_MANAGEMENT`

The source notes that the UI may group these steps for presentation, but that grouping is not persisted by this enum. `MEET_MINGO` is retained for the older `/onboarding` page while the `onboarding-v2` feature flag is disabled.

```mermaid
flowchart TD
    UserStart["User Get Started"] --> MeetMingoUser["Meet Mingo"]
    MeetMingoUser --> Devices["Devices"]
    Devices --> Tickets["Tickets"]
    Tickets --> Scripting["Scripting"]
    Scripting --> Monitoring["Monitoring"]
    Monitoring --> Logging["Logging"]
    Logging --> Incidents["Incidents"]
    Incidents --> KnowledgeManagement["Knowledge Management"]
    KnowledgeManagement --> UserComplete["User Setup Complete"]
```

## Data And Progress Flow

Organization contact data and onboarding progress have different lifecycles. Contact information is embedded with its owning organization document. Onboarding progress is tracked by separate tenant- or user-scoped progress records that store the enum values as completed-step identifiers.

```mermaid
sequenceDiagram
    participant Client as Client
    participant Service as Organization or Onboarding Service
    participant Mongo as MongoDB Document Store
    Client->>Service: Submit organization details or onboarding action
    Service->>Service: Build embedded document or select enum step
    Service->>Mongo: Persist owning document or progress record
    Mongo-->>Service: Return stored state
    Service-->>Client: Return organization or onboarding status
```

The provided components do not define the service behavior in this flow. They supply the data structures and step vocabulary that such services can use.

## Serialization And Persistence Considerations

- `Address`, `ContactPerson`, and `ContactInformation` are ordinary Java beans with no explicit MongoDB collection annotations in the provided source.
- The source documentation explicitly identifies the organization classes as embedded documents, not separate collections.
- `ContactInformation.contacts` is initialized to an empty list by default, avoiding a missing-list default when using the builder.
- Address values may be absent because both address fields are nullable by construction. Required-field validation, if any, belongs to a consuming service or API contract.
- The onboarding enums expose uppercase names suitable for enum-based persistence and API mapping. Consumers should avoid changing existing names without a migration strategy for stored progress records and clients.
- `mailingAddressSameAsPhysical` is a nullable `Boolean`, even though builder-created instances default it to `false`. Consumers should account for absent values when reading older or externally created documents.

## Component Relationships

```mermaid
classDiagram
    class ContactInformation {
        +List~ContactPerson~ contacts
        +Address physicalAddress
        +Address mailingAddress
        +Boolean mailingAddressSameAsPhysical
    }
    class ContactPerson {
        +String contactName
        +String title
        +String phone
        +String email
    }
    class Address {
        +String street1
        +String street2
        +String city
        +String state
        +String postalCode
        +String country
    }
    class TenantOnboardingStep {
        <<enumeration>>
        MSP_SETUP
        CUSTOMERS_SETUP
        DEVICE_MANAGEMENT
        MEET_MINGO
    }
    class UserOnboardingStep {
        <<enumeration>>
        MEET_MINGO
        DEVICES
        TICKETS
        SCRIPTING
        MONITORING
        LOGGING
        INCIDENTS
        KNOWLEDGE_MANAGEMENT
    }
    ContactInformation "1" *-- "0..*" ContactPerson
    ContactInformation "1" *-- "0..1" Address : physical
    ContactInformation "1" *-- "0..1" Address : mailing
```

## Operational Guidance

### Creating Organization Contact Information

Use the builder or constructors supplied by Lombok. When creating a new `ContactInformation` instance, populate only the addresses and contacts that are known, and keep the address-match flag consistent with the supplied address values.

```java
ContactInformation contactInformation = ContactInformation.builder()
    .contacts(List.of(ContactPerson.builder()
        .contactName("Example Contact")
        .title("Operations Manager")
        .email("contact@example.com")
        .build()))
    .physicalAddress(Address.builder()
        .street1("100 Main Street")
        .city("Austin")
        .state("TX")
        .postalCode("78701")
        .country("US")
        .build())
    .mailingAddressSameAsPhysical(true)
    .build();
```

The example demonstrates the available construction API; it does not imply that these values are required by the module.

### Recording Onboarding Progress

Consumers should store onboarding completion against the correct scope:

- Tenant flow: tenant-scoped progress using `TenantOnboardingStep`.
- User flow: `(userId, tenantId)`-scoped progress using `UserOnboardingStep`.

A progress service should distinguish the two enums even though both contain `MEET_MINGO`. The shared name represents a step in two different workflows and does not make the progress records interchangeable.

## Testing And Compatibility Notes

When testing integrations with this module, verify the following:

- Contact lists default to an empty collection when constructed through the builder.
- Both physical and mailing addresses can be represented independently.
- The mailing-address flag is preserved during serialization and deserialization.
- Tenant and user onboarding progress use the appropriate enum and scope.
- Existing enum names remain readable from persisted records.
- The user onboarding UI can continue to interpret `MEET_MINGO` when the `onboarding-v2` flag is disabled.

## Summary

Organization And Onboarding is a compact shared-model module with a broad integration surface. Its organization classes provide reusable embedded contact structures, while its enums establish the stable vocabulary for tenant-level and user-level setup progress. The module intentionally leaves validation, persistence repositories, API exposure, and workflow execution to consuming components.
