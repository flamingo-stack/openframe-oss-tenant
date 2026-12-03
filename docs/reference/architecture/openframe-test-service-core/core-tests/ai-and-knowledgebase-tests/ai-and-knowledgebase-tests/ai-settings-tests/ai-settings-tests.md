# Ai Settings Tests

## Responsibility

The Ai Settings Tests suite validates the AI configuration contract exposed to tenant administrators and organizations. It covers tenant assistant defaults, organization-specific inheritance, client presentation settings, guardrail policies, model discovery, provider connection testing, and a guarded save path.

Source: [AiSettingsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/AiSettingsTest.java).

## APIs and Models

The suite calls `AiSettingsApi` for assistant configurations, client views, organization overrides, guardrails, supported models, and AI provider configuration. `OrganizationApi` creates and archives the throwaway organization. DTOs represent persisted and synthetic defaults, mutation payloads, user errors, quick actions, guardrail rules, and supported models.

## Ordered Scenario

```mermaid
flowchart TD
    Read["Read tenant assistant configs"] --> EchoAdmin["Write admin config unchanged"]
    EchoAdmin --> EchoClient["Write client config unchanged"]
    EchoClient --> View["Override and reset client view"]
    View --> InheritAi["Read organization AI inheritance"]
    InheritAi --> OverrideAi["Override and reset organization AI config"]
    OverrideAi --> Guardrails["Customize and reset guardrails"]
    Guardrails --> Provider["Read and test AI provider configuration"]
    Provider --> Save["Conditionally save configuration"]
```

## Tenant Assistant Configuration

The first cases read separate administrator and client assistant configurations. Each must have an assistant type, a supported provider, and a nonblank model. Optional answer styles are restricted to `SHORT`, `STANDARD`, `DETAILED`, or `CUSTOM`. A synthetic configuration is allowed when its identifier and creation timestamp are absent.

The suite writes each configuration back using an echo input and verifies that the mutation response and subsequent read preserve the provider, model, answer style, prompt, quick-action content, default-list flag, and quick-action identifiers. This checks persistence without intentionally changing tenant behavior.

## Client View Overrides

A throwaway organization is created before organization-level scenarios. The suite verifies that a new organization has no client-view override, creates one with an assistant name, dark theme, and accent color, then reads it back. A partial update changes only the theme and confirms that the assistant name survives.

Reset behavior is also tested. Resetting removes the organization override and exposes the tenant default when returned. Repeating the reset must be harmless and must not produce user errors.

## Organization AI Configuration

The organization initially inherits the tenant client assistant configuration. The suite checks that provider, model, answer style, prompt, and quick actions are inherited and that no override timestamp exists.

It then validates two mutation paths:

- An unsupported model is rejected with a user error containing `not supported`, and no override is stored.
- A supported model is used to create an organization override with a prompt, alternate answer style, and a generated quick action.

A partial prompt update must preserve all other override fields, including the server-generated quick-action identifier. Resetting only quick actions returns the quick-action list to tenant defaults while preserving the remaining organization override. A full reset restores inheritance and removes the override timestamp. Repeating the reset is idempotent.

## Guardrails

A new organization inherits tenant guardrails. The suite verifies that inherited guardrails are inactive at the organization level, have no source template or overrides, and contain rules with natural keys and valid approval levels: `ALLOW`, `ASK_USER`, `ASK_TECHNICIAN`, or `DENY`.

Customization first checks that an unknown template identifier is rejected without persistence. It then selects an available template, materializes its rules, and verifies the source template and active state. One rule is overridden by natural key and its approval level is changed while every other rule remains unchanged. Resetting guardrails restores tenant inheritance and the original rule levels.

## Provider Configuration

The suite reads the active provider configuration and supported model catalog. It verifies that the active provider is one of `ANTHROPIC`, `OPENAI`, or `GOOGLE_GEMINI`, that the active model is listed, and that the API-key presence flag is exposed without revealing a secret.

A fake API key is submitted to the connection-test operation. The expected result is a failed connection with a `Connection failed` message, the tested provider and model echoed, and no model response. A request without a model must return status `400`. The test confirms that connection testing does not persist or alter the stored configuration.

The final save test is guarded by `PipelineContext.hasRegisteredTenant()`. It also assumes that no stored tenant key needs to be round-tripped. When eligible, it saves the provider and model without a user key and verifies that the resulting configuration is active and remains selected after rereading.

## Cleanup and Failure Containment

The suite tracks the created organization and intermediate state in static fields because later ordered tests depend on it. Assumption helpers skip dependent cases when setup did not complete. The `@AfterAll` cleanup resets the client view, organization AI configuration, and guardrails using raw operations, then archives the organization.
