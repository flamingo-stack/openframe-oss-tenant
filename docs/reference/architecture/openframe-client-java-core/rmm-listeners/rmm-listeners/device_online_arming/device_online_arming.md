# Device Online Arming

The Device Online Arming sub-module handles `DeviceCameOnlineEvent` and creates a one-time `DeviceFirstOnlineDispatch` marker for matching active `DEVICE_ONLINE` schedules.

## Processing

1. Ignore events without a machine, tenant ID, or machine ID.
2. Load active `DEVICE_ONLINE` schedules for the machine's tenant.
3. Evaluate each schedule with `ScheduleDeviceTargetResolver`.
4. Check `DeviceOnlineDispatchRepository` for the tenant, machine, and schedule combination.
5. Save a `NEW` marker with `firstSeenAt=Instant.now()` when absent.

A `DuplicateKeyException` is treated as an expected concurrent-arm race and does not fail event processing.

```mermaid
flowchart LR
    Event["Device came online"] --> Validate["Validate identity"]
    Validate --> Schedules["Find active online schedules"]
    Schedules --> Match["Match device criteria"]
    Match --> Existing["Check dispatch marker"]
    Existing -->|"Absent"| Save["Save NEW marker"]
    Existing -->|"Present"| Skip["Leave existing marker unchanged"]
```

## Boundary

This listener only arms durable work. It does not execute scripts or transition the marker beyond `NEW`; downstream RMM scheduling workflows own those actions.

## Source

Implementation: [DeviceOnlineCriteriaArmingListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/listener/rmm/DeviceOnlineCriteriaArmingListener.java).
