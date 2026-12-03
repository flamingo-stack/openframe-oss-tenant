# Device Os State

The Device Os State module persists the newest `DeviceOsState` per tenant and machine through `DeviceOsStateService`.

## Acceptance Rules

- The first report is saved and initializes `rebootPendingSince` when reboot is pending.
- A report older than the stored `receivedAt` is rejected.
- Equal or newer timestamps replace the stored state.
- Replacement preserves the stored document `id` and optimistic-lock `version`.

## Reboot Continuity

A pending reboot retains its original `rebootPendingSince` while reports continue to say `YES`. A report that clears the reboot requirement removes the timestamp. Repository versioning prevents a concurrent newer report from being overwritten.

## Dependencies

`DeviceOsStateRepository` owns persistence and `DeviceOsReportMetrics` records first-report and interval metrics. The implementation is supplied by [DeviceOsStateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsStateService.java) in `com.openframe.oss:openframe-client-core:7.0.11`.
