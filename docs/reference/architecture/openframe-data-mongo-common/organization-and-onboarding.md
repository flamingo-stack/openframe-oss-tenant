# Organization And Onboarding

The Organization And Onboarding module defines the embedded organization contact model and the onboarding-step vocabularies used by OpenFrame. It is supplied by the `com.openframe.oss:openframe-data-mongo-common` library and consumed by the tenant service at runtime. The module contains five Java value types:

- `Address` — reusable physical or mailing address data.
- `ContactPerson` — an individual contact associated with an organization.
- `ContactInformation` — the organization-level container for contacts and addresses.
- `TenantOnboardingStep` — the tenant-wide initial setup workflow.
- `UserOnboardingStep` — the per-user getting-started workflow.

The organization types are embedded documents rather than independent MongoDB collections. The onboarding types are enums that provide stable values for progress records managed by other parts of the platform.

## Module Context

OpenFrame OSS Tenant consumes the OpenFrame OSS Library artifacts at version `7.0.11`. The classes documented here are in the library's `openframe-data-mongo-common` artifact, so this module supplies shared domain shapes instead of application services, controllers, or persistence repositories.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] -->|"consumes 7.0.11"| Library["OpenFrame OSS Library"]
    Library -->|"provides"| Common["openframe-data-mongo-common"]
    Common -->|"defines"| Org["Organization Documents"]
    Common -->|"defines"| Onboarding["Onboarding Enums"]
    Org -->|"embedded in"| Organization["Organization Aggregate"]
    Onboarding -->|"tracked by"| Progress["Progress Records"]
```

The diagram describes the architectural boundary visible from the supplied components. The organization aggregate and progress-record implementations are outside this module's provided component set; therefore, this document does not assign persistence behavior to a specific repository or service.

## Architecture Overview

The module has two cohesive areas:

1. **Organization data** — a nested object graph for addresses and contact people.
2. **Onboarding vocabulary** — ordered enum constants for tenant-wide and user-specific workflows.

```mermaid
flowchart TD
    Module["Organization And Onboarding"] --> OrganizationData["Organization Data"]
    Module --> OnboardingData["Onboarding Vocabulary"]
    OrganizationData --> ContactInfo["ContactInformation"]
    ContactInfo --> Contacts["List of ContactPerson"]
    ContactInfo --> Physical["Physical Address"]
    ContactInfo --> Mailing["Mailing Address"]
    Physical --> Address["Address"]
    Mailing --> Address
    OnboardingData --> TenantSteps["TenantOnboardingStep"]
    OnboardingData --> UserSteps["UserOnboardingStep"]
```

All five types use simple domain representations. There are no network calls, validation services, lifecycle hooks, or database queries in the supplied code.

## Organization Data Model

### Address

`Address` represents postal information:

| Field | Type | Meaning |
| --- | --- | --- |
| `street1` | `String` | Primary street-address line. |
| `street2` | `String` | Optional secondary address line. |
| `city` | `String` | City. |
| `state` | `String` | State or province. |
| `postalCode` | `String` | Postal or ZIP code. |
| `country` | `String` | Country. |

The class is annotated with Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. Those annotations provide the ordinary data-object operations and construction styles expected by serialization and persistence code.

Source: [Address.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/Address.java)

### ContactPerson

`ContactPerson` captures one named organizational contact:

| Field | Type | Meaning |
| --- | --- | --- |
| `contactName` | `String` | Full name. |
| `title` | `String` | Job title or position. |
| `phone` | `String` | Phone number. |
| `email` | `String` | Email address. |

It is an embedded document and does not define an independent collection. The class uses the same Lombok data and construction annotations as `Address`.

Source: [ContactPerson.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/ContactPerson.java)

### ContactInformation

`ContactInformation` is the organization-level container. It combines contact people with two address roles:

| Field | Type | Default or behavior |
| --- | --- | --- |
| `contacts` | `List<ContactPerson>` | Initialized to an empty list through Lombok `@Builder.Default`. |
| `physicalAddress` | `Address` | Physical location. |
| `mailingAddress` | `Address` | Mailing destination. |
| `mailingAddressSameAsPhysical` | `Boolean` | Defaults to `false` through Lombok `@Builder.Default`. |

The `mailingAddressSameAsPhysical` flag expresses an address relationship without requiring the mailing address object to be duplicated in application logic. The supplied class does not itself copy, synchronize, or validate the two addresses; those decisions belong to the service or persistence layer that uses it.

Source: [ContactInformation.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/ContactInformation.java)

### Organization Object Graph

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
    ContactInformation "1" *-- "0..*" ContactPerson : contains
    ContactInformation "1" *-- "0..1" Address : physical address
    ContactInformation "1" *-- "0..1" Address : mailing address
```

The composition relationships reflect the source comments: these are embedded document types. The `0..1` notation describes nullable object references in the Java model, not a database constraint or validation guarantee.

## Onboarding Workflows

### Tenant Onboarding

`TenantOnboardingStep` enumerates the tenant-wide **Initial Setup** flow in its intended order:

1. `MSP_SETUP`
2. `CUSTOMERS_SETUP`
3. `DEVICE_MANAGEMENT`
4. `MEET_MINGO`

The source documentation states that one `TenantOnboardingProgress` record per tenant tracks completion. That progress record is referenced by the enum's documentation but is not one of the supplied components.

Source: [TenantOnboardingStep.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/onboarding/TenantOnboardingStep.java)

### User Onboarding

`UserOnboardingStep` enumerates the per-user **Get Started** flow:

1. `MEET_MINGO`
2. `DEVICES`
3. `TICKETS`
4. `SCRIPTING`
5. `MONITORING`
6. `LOGGING`
7. `INCIDENTS`
8. `KNOWLEDGE_MANAGEMENT`

The source documentation states that one `UserOnboardingProgress` record per `(userId, tenantId)` tracks completion. The enum also retains `MEET_MINGO` for the older `/onboarding` page when the `onboarding-v2` feature flag is disabled. The UI may group these steps differently, but the grouping is explicitly presentational and is not persisted by this enum.

Source: [UserOnboardingStep.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/onboarding/UserOnboardingStep.java)

### Workflow Comparison

| Dimension | Tenant Onboarding | User Onboarding |
| --- | --- | --- |
| Enum | `TenantOnboardingStep` | `UserOnboardingStep` |
| Scope | Whole tenant | Individual user within a tenant |
| Progress key described by source | Tenant identity | `(userId, tenantId)` |
| Number of steps | 4 | 8 |
| Primary purpose | Initial tenant setup | Personal getting-started experience |
| Compatibility note | Order mirrors the initial setup design | Retains `MEET_MINGO` for the legacy onboarding page |

```mermaid
flowchart LR
    TenantStart["Tenant Initial Setup"] --> Msp["MSP_SETUP"]
    Msp --> Customers["CUSTOMERS_SETUP"]
    Customers --> Devices["DEVICE_MANAGEMENT"]
    Devices --> TenantMingo["MEET_MINGO"]

    UserStart["User Get Started"] --> UserMingo["MEET_MINGO"]
    UserMingo --> UserDevices["DEVICES"]
    UserDevices --> Tickets["TICKETS"]
    Tickets --> Scripting["SCRIPTING"]
    Scripting --> Monitoring["MONITORING"]
    Monitoring --> Logging["LOGGING"]
    Logging --> Incidents["INCIDENTS"]
    Incidents --> Knowledge["KNOWLEDGE_MANAGEMENT"]
```

The arrows show declaration order and documented workflow order. The enums do not implement transitions, completion checks, retries, or authorization.

## Runtime Data And Control Flow

The following flow separates organization-data handling from onboarding-progress handling. It shows the responsibilities implied by the model classes without inventing endpoints or persistence APIs.

```mermaid
sequenceDiagram
    participant Consumer as Application Service
    participant Model as Organization And Onboarding
    participant Store as Persistence Layer
    Consumer->>Model: Construct or deserialize domain value
    Model-->>Consumer: Address, contact, or step value
    Consumer->>Store: Persist aggregate or progress record
    Store-->>Consumer: Return stored state
    Consumer->>Model: Read enum value for workflow decision
    Model-->>Consumer: Tenant or user onboarding step
```

### Organization Data Lifecycle

1. An application service creates or deserializes `ContactInformation`.
2. The object contains zero or more `ContactPerson` values and up to two `Address` values.
3. The application interprets `mailingAddressSameAsPhysical` when presenting or updating contact data.
4. A persistence component stores the containing aggregate, with these types represented as embedded data.
5. A later read reconstructs the same nested object graph.

### Onboarding Progress Lifecycle

1. A tenant or user onboarding service selects the relevant enum type.
2. The service records the selected enum value in its progress representation.
3. The service determines completion or presentation behavior using the enum value and its own progress rules.
4. The next step is selected according to the workflow order documented by the enum.
5. Feature-flag-aware presentation can retain or hide legacy `MEET_MINGO` behavior without changing the enum definition.

## Serialization And Construction Characteristics

The organization classes expose both no-argument and all-argument construction through Lombok annotations and support builders. This makes them suitable for common Java serialization and MongoDB mapping paths, while still allowing explicit construction in application code.

The supplied code does not declare:

- Field-level validation annotations.
- Custom serializers or deserializers.
- MongoDB collection annotations.
- Database indexes.
- Domain methods for address copying or normalization.
- Transition methods for onboarding steps.

Consequently, required-field rules, email and phone validation, country or postal-code normalization, and progress persistence semantics must be documented and enforced by the consuming layers rather than inferred from this module.

## Dependency And Integration Boundaries

The module depends on standard Java types such as `String`, `List`, and `ArrayList`, plus Lombok annotations for the organization data classes. Its principal platform dependency is the OpenFrame OSS Library's `openframe-data-mongo-common` artifact.

The module is designed to integrate with, but does not implement:

- Organization aggregates that embed `ContactInformation`.
- Tenant progress records associated with `TenantOnboardingStep`.
- User progress records associated with `UserOnboardingStep`.
- Repository adapters that persist the embedded documents or progress records.
- API DTOs, controllers, and user-interface flows.

This boundary keeps the module reusable across API, management, and persistence services. Consumers should treat enum names as persisted or externally observable values and should add compatibility handling before renaming an enum constant.

## Operational Considerations

### Data Integrity

Because the model contains nullable object references and does not perform validation, consuming services should decide whether an organization requires a physical address, a mailing address, at least one contact, or specific contact fields. The boolean address flag should be interpreted consistently when the mailing address is absent or differs from the physical address.

### Enum Compatibility

Enum constants can appear in stored progress records, API payloads, logs, and UI state. Adding a new step is generally safer than renaming or removing an existing one. Any change to declaration order should be reviewed because the source comments define that order as the intended workflow order.

### Versioning

The tenant repository consumes the library dependency at version `7.0.11` according to the repository ecosystem metadata. The source links above identify the exact library revision from which the supplied component definitions were documented.

## Summary

Organization And Onboarding is a shared domain-model module with two responsibilities:

- It models organization contact information as an embedded graph of `ContactInformation`, `ContactPerson`, and `Address`.
- It defines tenant-scoped and user-scoped onboarding step vocabularies through `TenantOnboardingStep` and `UserOnboardingStep`.

It intentionally contains no application orchestration. Services and repositories elsewhere in the platform own validation, persistence, progress tracking, authorization, and presentation while using these types as their common data contract.
