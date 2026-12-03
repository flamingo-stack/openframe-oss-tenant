# Software Action History

## Scope

The `SoftwareActionHistoryTest` class reads the newest completed WINGET installation and validates action history connections, device executions, and facets.

## Assertions

- Finished installs can be filtered by status, action, engine, and package search.
- Results are newest first and expose correct page metadata.
- An action can be read by ID and matches its listed representation.
- Device executions expose machine ID, hostname, customer, status, timestamps, and exit code.
- Execution filters support status and customer, while searches support hostname and machine ID.
- Status, action, and engine facet counts reconcile with the filtered list.
- Empty searches produce empty rows and facets, and unknown IDs return null or no executions.

The suite is tagged `saas`, `needs-device`, `post-mingo`, and `software-actions`, and normally runs after the bundle installation flow.

## Implementation

The implementation is maintained in [SoftwareActionHistoryTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/SoftwareActionHistoryTest.java).
