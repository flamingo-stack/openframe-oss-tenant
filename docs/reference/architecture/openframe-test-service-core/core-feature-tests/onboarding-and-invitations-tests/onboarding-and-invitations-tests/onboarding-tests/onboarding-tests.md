# Onboarding Tests

## Responsibility

The Onboarding Tests class validates the signed-in user's Personal Get Started progress. It is implemented by `OnboardingTest` in the OpenFrame OSS Library and is tagged for SaaS onboarding coverage.

Source: [OnboardingTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/OnboardingTest.java)

## State Machine

The class uses ordered JUnit tests and a small in-memory stage model. The server-side progress is reset between scenarios, while the original progress is retained for restoration.

```mermaid
stateDiagram-v2
    [*] --> OriginalRead
    OriginalRead --> Clean: reset
    Clean --> AllSteps: complete each step
    AllSteps --> Finished: finish
    Finished --> Clean: reset
    Clean --> Skipped: complete TICKETS, then skip
    Skipped --> Clean: reset
    Clean --> TourStarted: set tour dialog
    TourStarted --> Clean: reset
    Clean --> Restored: restore original progress
    Finished --> Restored: restore original progress
    Skipped --> Restored: restore original progress
    TourStarted --> Restored: restore original progress
    Restored --> [*]
```

## Supported User Steps

The accepted user-step values are `MEET_MINGO`, `DEVICES`, `TICKETS`, `SCRIPTING`, `MONITORING`, `LOGGING`, `INCIDENTS`, and `KNOWLEDGE_MANAGEMENT`. `MSP_SETUP` is intentionally treated as a tenant-only initial-setup value and must produce a top-level GraphQL error when submitted to the user onboarding mutation.

## Test Scenarios

### Reading And Resetting

The first test reads the signed-in user's progress and verifies that completed steps are unique and belong to the supported set. Completion and skip flags must be non-null, and each timestamp is present exactly when its corresponding flag is true. The reset test then requires that an original state was captured before asserting an empty, non-completed, non-skipped state with no tour dialog.

### Completing Steps

Each supported step is completed individually. After every mutation, the response must contain exactly the steps completed so far, while the overall flow remains unfinished. A later read must contain all eight steps. Repeating `MEET_MINGO` must not add a duplicate.

### Finishing And Skipping

`completeUserOnboarding` sets `completed` and `completedAt`, preserves the completed steps, and leaves `skipped` false. A second finish is idempotent and preserves the first completion timestamp.

The skip scenario completes `TICKETS`, calls skip, and verifies that the partial step list remains, `skipped` becomes true, and `skippedAt` is set while completion remains false. A second skip preserves the first skip timestamp.

### Tour Dialog

Setting the tour dialog stores its identifier without completing or skipping the flow. Setting it again overwrites the identifier. Reset removes it along with all other progress.

### Restoration And Teardown

The final ordered test resets the progress, replays the original completed steps, reapplies the original completed or skipped state, and restores the original tour-dialog identifier. The `@AfterAll` method performs the same sequence through non-throwing attempt methods when the explicit restoration test could not run.

## Assertions And Time Handling

Mutation responses are compared with a fresh `getUserOnboardingProgress` read for steps, flags, timestamps, and dialog ID. Timestamp assertions allow two minutes of clock skew around the API call. Read-after-mutation comparisons truncate instants to milliseconds because that is the persisted precision.

## Failure Interpretation

A skipped test generally indicates that an earlier ordered prerequisite failed or did not establish the expected stage. A failure before `original` is captured prevents mutations by assumption. If the process is interrupted after a mutation, the fallback teardown is responsible for restoring the captured state; a subsequent run should begin by confirming the account's progress is readable.
