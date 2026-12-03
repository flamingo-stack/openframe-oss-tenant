# Organization

The Organization sub-module defines the typed organization sorting vocabulary used by the Organizations GraphQL query.

## Component

`OrganizationSortField` is an enum with one value: `LAST_ACTIVITY`. It constrains clients to a known sortable field instead of accepting arbitrary database field names. It does not define sort direction, pagination, filtering, authorization, query execution, or persistence.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Field["OrganizationSortField"]
    Field --> Query["Organization Query"]
    Query --> Data["Organization Data Access"]
```

Adding a value changes the public API vocabulary and requires corresponding resolver, query, compatibility, and client-contract updates.

## Source File

[OrganizationSortField.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/organization/OrganizationSortField.java)
