# Pending Update Reconciliation

The Pending Update Reconciliation module treats each device pending-update report as a complete snapshot.

## Reconciliation Rules

- Missing identifiers are deleted.
- Existing identifiers retain their stored ID and `discoveredAt`.
- New or changed records are saved in bulk.
- The latest `INSTALL` history entry controls `lastInstallFailedAt`.
- `FAILED` and `ABORTED` are failure outcomes; a newer non-failure clears the stored failure.
- A shorter history does not erase a stored failure without a later install result.

The service returns the complete reconciled list and records added, changed, and removed counts through `DeviceOsReportMetrics`. See the full generated detail in [Pending Update Reconciliation](../../pending_update_reconciliation.md).

Implementation: [DeviceOsPendingUpdateService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/service/rmm/osupdate/DeviceOsPendingUpdateService.java).
