# Software Bundles

## Scope

The `SoftwareBundleTest` class validates draft bundle management and immediate package execution on the Windows device `vm115982`.

## Lifecycle

1. Create and read an empty `PENDING` draft.
2. Add and remove individual devices.
3. Add and remove all devices matching a filter and search.
4. Delete the draft and verify it is gone.
5. Check rejected submissions and GraphQL error codes.
6. Submit a harmless WINGET package in `NOW` mode.
7. Verify completion metadata and immutable history.
8. Poll the linked action until it finishes.
9. Verify installation over SSH and uninstall the package.

The ordered tests check Relay IDs, idempotent assignment, package validation, execution IDs, and final-state behavior. Cleanup removes failed drafts and attempts to remove the package if necessary.

## Implementation

The implementation is maintained in [SoftwareBundleTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/SoftwareBundleTest.java).
