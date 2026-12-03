# Stale Device Cleanup Tests

## Purpose

The Stale Device Cleanup Tests class removes ambiguity created when repeated pipeline runs enroll the same physical machine. Each run can leave an earlier device row with the same hostname. The test retires only those earlier rows that are not online.

Source: [StaleDeviceCleanupTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/StaleDeviceCleanupTest.java)

## Algorithm

```mermaid
flowchart TD
    Config["Read configured target hostname"] --> HasName{{"Hostname configured?"}}
    HasName -->|"No"| Skip["Skip test"]
    HasName -->|"Yes"| Find["List devices and match hostname"]
    Find --> Select["Select non-online rows"]
    Select --> Retire["Transition each row to DELETED"]
    Retire --> Verify["Reload matching rows"]
    Verify --> Live{{"All remaining rows online?"}}
    Live -->|"Yes"| Pass["Pass"]
    Live -->|"No"| Fail["Fail"]
```

The test obtains the hostname from `MachineConfig`, lists devices using the normal listed-status filter, and compares hostnames case-insensitively. It calls `DeviceApi.deleteDevice` for every matching row whose status is not `ONLINE`, then asserts that every remaining matching row is online.

## Safety Model

This is a narrow status transition, not a hard delete. The implementation intentionally avoids touching:

- Devices with another hostname.
- Any `ONLINE` device, including a possible second live machine that needs human review.
- Devices outside the list returned by the normal device filter.

The rationale is operational as well as data-related: removing a document without a tombstone can leave secondary filter data inconsistent, whereas transitioning the row to `DELETED` preserves the lifecycle state.

## Runtime Conditions

The test is tagged `oss` and `stale-devices`. It skips when no target hostname is configured. It logs the number of matching rows and each retired machine identifier, status, and last-seen value to make cleanup decisions observable in pipeline output.

