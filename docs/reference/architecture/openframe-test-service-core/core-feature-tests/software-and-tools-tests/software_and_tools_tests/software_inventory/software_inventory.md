# Software Inventory

## Scope

The `SoftwareInventoryTest` class validates fleet-wide and device-scoped software and vulnerability projections supplied through Fleet MDM.

## Fleet Coverage

The tests verify software titles, source and severity facets, pagination, searching, supported sorting, minimum-severity filtering, detail reads, per-device versions, and CVE relationships. They also verify that list and detail projections differ as intended: list vulnerability rows omit detail-only fields, while a CVE detail resolves affected software and devices.

## Device Coverage

For `vm115982`, the tests validate installed software, per-device versions, device CVEs, affected software, severity facets, sorting, searching, and consistency between vulnerable titles and reported CVEs. Unknown machine IDs must return `NOT_FOUND` for all four device-scoped reads.

The suite uses assumptions when no suitable device or vulnerable title exists, because these cases depend on external Fleet MDM state.

## Implementation

The implementation is maintained in [SoftwareInventoryTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/SoftwareInventoryTest.java).
