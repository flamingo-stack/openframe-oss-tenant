# Customer and Device Tests

This sub-module covers customer lifecycle behavior and device projections for External Api Tests.

## Customer Lifecycle

`ExternalCustomersTest` creates a customer with generated data, verifies echoed fields and default status, reads it by ID, finds it through search, updates it, checks that a device-free customer can be archived, archives it, confirms it leaves the active list, restores it, and checks unknown-ID and missing-name errors.

The test compares request and response recursively while excluding server-managed identifiers, timestamps, status fields, and the mailing address when the API derives it from the physical address. Read timestamps are compared at millisecond precision because creation responses can retain nanoseconds while persisted reads use milliseconds.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Updated
    Updated --> Archived
    Archived --> Active
    Active --> [*]
```

Customers are tracked by `ExternalApiBaseTest` and archived after the class. This is the strongest available cleanup because the External API has no customer delete operation.

## Device Coverage

`ExternalDevicesTest` validates list responses, optional tag materialization, filter options, machine-ID reads, unknown-machine errors, and filtering by an advertised status. It compares list and detail projections while allowing live-agent fields such as `lastSeen` and `updatedAt` to advance between calls.

Devices cannot be created by this suite. The nickname case therefore captures the original value, updates the nickname, verifies persistence, and restores the original in a `finally` block. The status mutation case is tagged `destructive` and is not part of the default run; it only uses an already archived device so a live device is not destroyed.

## Tenant Variability

The tests tolerate a tenant with no advertised status, no populated status, or no logs-like data by logging and returning where the contract permits an empty dataset. They still require response structure, non-null identifiers, valid page metadata, and consistent filter values.

## Source

- [ExternalCustomersTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalCustomersTest.java)
- [ExternalDevicesTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalDevicesTest.java)
