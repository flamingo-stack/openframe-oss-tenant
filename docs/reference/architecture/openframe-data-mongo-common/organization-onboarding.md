# Organization Onboarding

## Overview

The Organization Onboarding module defines the shared MongoDB document value objects and enumerations used to represent organization contact details and onboarding progress in OpenFrame. It is part of the `openframe-data-mongo-common` artifact supplied by the OpenFrame OSS Library and consumed by the tenant service at version `7.0.11`.

The module has two responsibilities:

- Model organization contact information as embedded documents.
- Provide stable step identifiers for tenant-wide and per-user onboarding flows.

The module does not implement controllers, persistence repositories, workflow orchestration, validation, or user-interface behavior. Those concerns belong to services and repositories that consume these types.

## Module Location and Ownership

The Organization Onboarding module is located under the `openframe-data-mongo-common` library module:

- Package: `com.openframe.data.document.organization`
- Package: `com.openframe.data.document.onboarding`
- Artifact: `com.openframe.oss:openframe-data-mongo-common`
- Library version consumed by this repository: `7.0.11`
- Persistence shape: embedded MongoDB document values for organization data, plus enum values for onboarding progress records

The organization classes are sourced from the OpenFrame OSS Library. See the verified source files for [Address](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/Address.java), [ContactInformation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/ContactInformation.java), and [ContactPerson](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/ContactPerson.java). The onboarding step definitions are available in [TenantOnboardingStep](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/onboarding/TenantOnboardingStep.java) and [UserOnboardingStep](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/onboarding/UserOnboardingStep.java).

## Architectural Role

The module sits at the boundary between domain workflows and persistence models. Organization services can compose `ContactInformation` into a larger organization document, while onboarding services can persist the enum names in tenant- or user-scoped progress records.

```mermaid
flowchart LR
    Workflow["Organization and onboarding workflows"] --> Models["Organization Onboarding models"]
    Models --> Organization["Embedded organization contact data"]
    Models --> TenantProgress["Tenant onboarding progress"]
    Models --> UserProgress["User onboarding progress"]
    Organization --> Mongo["MongoDB documents"]
    TenantProgress --> Mongo
    UserProgress --> Mongo
```

The module is intentionally storage-oriented:

- `Address`, `ContactPerson`, and `ContactInformation` are mutable Lombok data classes with builders and no-argument constructors.
- `TenantOnboardingStep` and `UserOnboardingStep` are closed sets of persisted step identifiers.
- No class in the supplied module owns a database collection or performs database I/O.

## Organization Contact Model

### Address

`Address` represents one postal address. It is documented as an embedded document rather than a separate collection. Its fields are:

| Field | Type | Meaning |
| --- | --- | --- |
| `street1` | `String` | Primary street address line |
| `street2` | `String` | Optional secondary address line |
| `city` | `String` | City or locality |
| `state` | `String` | State, province, or equivalent region |
| `postalCode` | `String` | Postal or ZIP code |
| `country` | `String` | Country |

The class uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. This provides generated accessors, value-style utility methods, a fluent builder, and both no-argument and full-argument construction paths.

### ContactPerson

`ContactPerson` represents an individual associated with an organization. It is also an embedded document. Its fields are:

| Field | Type | Meaning |
| --- | --- | --- |
| `contactName` | `String` | Person's full name |
| `title` | `String` | Job title or organizational position |
| `phone` | `String` | Phone number |
| `email` | `String` | Email address |

The model does not impose formatting or required-field validation. Callers are responsible for applying API, service, or persistence validation appropriate to the workflow.

### ContactInformation

`ContactInformation` groups the organization's contacts and addresses into a single embedded value. It contains:

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `contacts` | `List<ContactPerson>` | Empty `ArrayList` | Contact people associated with the organization |
| `physicalAddress` | `Address` | `null` | Physical location |
| `mailingAddress` | `Address` | `null` | Mailing location |
| `mailingAddressSameAsPhysical` | `Boolean` | `false` | Whether the mailing address is the physical address |

The `contacts` and `mailingAddressSameAsPhysical` defaults are declared with Lombok `@Builder.Default`, so they are retained when instances are created through the builder. The list is mutable, matching the mutable data-class design.

```mermaid
classDiagram
    class ContactInformation {
        List~ContactPerson~ contacts
        Address physicalAddress
        Address mailingAddress
        Boolean mailingAddressSameAsPhysical
    }
    class ContactPerson {
        String contactName
        String title
        String phone
        String email
    }
    class Address {
        String street1
        String street2
        String city
        String state
        String postalCode
        String country
    }
    ContactInformation "1" --> "0..*" ContactPerson : contains
    ContactInformation "1" --> "0..1" Address : physical address
    ContactInformation "1" --> "0..1" Address : mailing address
```

## Onboarding Step Model

### Tenant Onboarding

`TenantOnboardingStep` enumerates the tenant-wide **Initial Setup** flow. The source comment states that one `TenantOnboardingProgress` record per tenant tracks completion. The declared order is:

1. `MSP_SETUP`
2. `CUSTOMERS_SETUP`
3. `DEVICE_MANAGEMENT`
4. `MEET_MINGO`

The enum itself stores no completion state. A tenant progress document or service must associate these identifiers with a tenant and determine whether each step is complete.

### User Onboarding

`UserOnboardingStep` enumerates the per-user **Get Started** flow. The source comment states that one `UserOnboardingProgress` record per `(userId, tenantId)` tracks completion. The declared order is:

1. `MEET_MINGO`
2. `DEVICES`
3. `TICKETS`
4. `SCRIPTING`
5. `MONITORING`
6. `LOGGING`
7. `INCIDENTS`
8. `KNOWLEDGE_MANAGEMENT`

The UI may group these steps for presentation, but the source explicitly states that those groups are not persisted. `MEET_MINGO` is retained for the older `/onboarding` page when the `onboarding-v2` feature flag is disabled.

```mermaid
flowchart TD
    Start["Onboarding progress requested"] --> Scope{"Tenant or user scope?"}
    Scope -->|"Tenant"| Tenant["TenantOnboardingStep"]
    Scope -->|"User and tenant"| User["UserOnboardingStep"]
    Tenant --> TenantRecord["Tenant progress record"]
    User --> UserRecord["User progress record"]
    TenantRecord --> Result["Read or update completed steps"]
    UserRecord --> Result
```

## Data and Workflow Semantics

### Organization Data Flow

A typical organization data flow composes nested values before the owning organization service persists the containing document:

```mermaid
sequenceDiagram
    participant Service as "Organization service"
    participant Model as "ContactInformation model"
    participant Store as "MongoDB organization document"
    Service->>Model: Build contact and address values
    Model-->>Service: Return embedded contact information
    Service->>Store: Persist containing organization document
    Store-->>Service: Return stored organization state
```

The supplied classes do not specify whether an address is copied when `mailingAddressSameAsPhysical` is `true`. Consumers should establish one consistent policy, such as reusing the physical address in application logic or materializing both fields before persistence.

### Onboarding Progress Flow

The enum values provide the vocabulary for progress updates; the owning workflow supplies scope, completion state, and ordering behavior:

```mermaid
sequenceDiagram
    participant Actor as "User or tenant workflow"
    participant Progress as "Progress service"
    participant Store as "MongoDB progress record"

    Actor->>Progress: Request onboarding status
    Progress->>Store: Load scoped progress record
    Store-->>Progress: Return completed step identifiers
    Progress-->>Actor: Return available and completed steps
    Actor->>Progress: Complete one onboarding step
    Progress->>Store: Persist the enum identifier as completed
    Store-->>Progress: Confirm progress update
    Progress-->>Actor: Return updated status
```

## Invariants and Consumer Responsibilities

The model layer is deliberately lightweight. Consumers should preserve the following behavioral expectations:

- Treat organization classes as embedded values, not independent collection roots.
- Preserve the distinction between a missing address and an address whose fields are empty.
- Keep `contacts` non-null when constructing `ContactInformation` through supported builder or default-constructor paths.
- Interpret `mailingAddressSameAsPhysical` consistently with the address fields.
- Associate tenant progress with exactly one tenant.
- Associate user progress with both a user and a tenant; user progress is not globally scoped by user alone.
- Persist enum names in a way that remains compatible with the declared identifiers.
- Avoid using enum ordinal positions as durable identifiers, because inserting or reordering constants would change ordinal values.
- Treat the declared enum order as the canonical workflow order unless a higher-level product requirement explicitly defines another presentation order.
- Keep feature-flag compatibility for `MEET_MINGO` in the user flow because the legacy onboarding page still depends on it when `onboarding-v2` is disabled.

## Error Handling and Validation Boundaries

No validation annotations or exception types are defined in the supplied components. Therefore:

- Email, phone, country, and postal-code formats are not validated by these model classes.
- Required fields are not enforced by constructors or builders.
- Duplicate contact people are not prevented.
- Completion transitions, authorization, idempotency, and concurrency are not handled by the enums.
- Database schema migration and serialization compatibility are responsibilities of the consuming persistence and service layers.

API or service layers should validate input before creating these values and should translate persistence or workflow failures into the appropriate application-level responses.

## Extension Guidance

When extending the module:

1. Add organization fields only when their embedded-document ownership and serialization semantics are clear.
2. Prefer explicit fields over encoding structured data into strings.
3. Add new onboarding enum constants only with a migration and compatibility plan for existing progress records and clients.
4. Do not rename persisted enum constants casually; a rename can make previously stored progress unreadable unless explicit serialization mapping is introduced.
5. Keep workflow behavior outside the model classes so the shared artifact remains reusable by APIs, repositories, tests, and background services.
6. Add validation and normalization at the boundary that accepts external input rather than hiding it in generated Lombok methods.

## Summary

Organization Onboarding is a compact shared model module with broad architectural impact. It standardizes embedded organization contact data through `ContactInformation`, `ContactPerson`, and `Address`, and standardizes progress vocabulary through tenant- and user-scoped onboarding enums. The module supplies the data contract; consuming services remain responsible for persistence, validation, authorization, workflow transitions, and presentation.