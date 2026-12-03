# Ui Login Flow

The Ui Login Flow module provides the reusable Playwright workflow used by OpenFrame UI tests to authenticate a browser session. It coordinates the authentication entry page, login form, OpenFrame SSO provider, and dashboard readiness check, then returns a navigation object for subsequent UI actions.

The module is implemented by `UILoginFlow` in the `openframe-test-service-core` library. The library is consumed by this repository's `openframe-test` service.

Source: [UILoginFlow.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/pages/flow/UILoginFlow.java)

## Purpose and Scope

Ui Login Flow standardizes the complete login sequence so individual tests do not need to manage page objects or synchronization themselves. Its responsibilities are:

- Accept a Playwright `Page` created by the test harness.
- Navigate to the authentication entry page.
- Select the login route and wait for the email form.
- Submit the user's email and wait for the OpenFrame SSO option.
- Complete the provider-specific login using the same email and password.
- Wait until the dashboard is actually rendered.
- Return a `NavigationSidebar` connected to the authenticated browser page.

The module is an orchestration layer. It does not define authentication selectors, persist credentials, implement the identity provider, or expose application business APIs. Those concerns belong to the page objects and authentication service behind the pages.

## Position in the Test System

Ui Login Flow belongs to the `openframe-test-service-core` test-support library. It is used at the boundary between browser setup and authenticated feature tests.

```mermaid
flowchart LR
    TestCase["UI Test Case"] --> LoginFlow["Ui Login Flow"]
    LoginFlow --> AuthEntry["Auth Entry Page"]
    LoginFlow --> AuthMethod["Auth Method Page"]
    LoginFlow --> SsoPage["OpenFrame SSO Login"]
    LoginFlow --> Dashboard["Dashboard Page"]
    LoginFlow --> Sidebar["Navigation Sidebar"]
    AuthEntry --> Frontend["OpenFrame Frontend"]
    AuthMethod --> Frontend
    SsoPage --> Authorization["OpenFrame Authorization Service"]
    Dashboard --> Frontend
```

The page objects are supplied by the upstream `openframe-test-service-core` artifact. The tenant repository assembles and runs the service, while the test library supplies this flow and the related page-object abstractions.

## Core Component

### `UILoginFlow`

`UILoginFlow` stores the Playwright `Page` supplied to its constructor and exposes one public operation:

```java
public NavigationSidebar login(String email, String password)
```

The method returns `NavigationSidebar`, rather than a boolean or a raw page, because successful authentication is immediately followed by navigation-oriented UI tests. Returning the sidebar gives callers a typed entry point into the authenticated application shell.

### Collaborating Page Objects

| Component | Responsibility in the flow |
| --- | --- |
| `AuthEntryPage` | Opens the authentication route, selects the Login tab, and accepts the email address. |
| `AuthMethodPage` | Represents the provider choices shown after the email is accepted. |
| OpenFrame SSO login page | Performs provider-specific credential submission through the page object's `login` operation. |
| `DashboardPage` | Supplies the `isLoaded` readiness predicate used after authentication. |
| `NavigationSidebar` | Represents the authenticated application shell returned to the caller. |

The flow only coordinates these objects. Selector details and page-specific synchronization remain encapsulated in their respective classes.

## Authentication Sequence

The login method uses a fluent chain for the pre-SSO steps:

1. Construct `AuthEntryPage` with the existing Playwright page.
2. Navigate to the authentication entry route.
3. Switch to the Login tab.
4. Submit the email address.
5. Select the OpenFrame SSO provider.
6. Submit the email and password to the SSO page.
7. Wait for the dashboard readiness predicate.
8. Construct and return `NavigationSidebar`.

```mermaid
sequenceDiagram
    participant Test as UI Test
    participant Flow as Ui Login Flow
    participant Auth as Auth Entry Page
    participant Method as Auth Method Page
    participant Sso as OpenFrame SSO
    participant Dash as Dashboard Page
    participant Nav as Navigation Sidebar

    Test->>Flow: login(email, password)
    Flow->>Auth: construct with Page
    Flow->>Auth: navigate()
    Auth-->>Flow: authentication entry page
    Flow->>Auth: switchToLogin()
    Auth-->>Flow: email login form ready
    Flow->>Auth: submitEmail(email)
    Auth-->>Flow: provider picker ready
    Flow->>Method: clickSignInWithOpenFrameSso()
    Method-->>Flow: SSO login page
    Flow->>Sso: login(email, password)
    Sso-->>Flow: dashboard navigation begins
    Flow->>Dash: waitForCondition(isLoaded)
    Dash-->>Flow: URL, sidebar, and active dashboard item ready
    Flow->>Nav: construct with Page
    Nav-->>Test: authenticated navigation sidebar
```

## Synchronization Model

Ui Login Flow deliberately uses two different synchronization mechanisms:

- The page-object methods synchronize transitions that they initiate, such as navigation, tab switching, email-form rendering, and provider selection.
- `UILoginFlow` performs the final application-level wait by polling `DashboardPage.isLoaded`.

The final condition is stronger than checking only the URL. The dashboard page reports loaded only when all of the following are true:

1. The current URL contains `/dashboard`.
2. The main navigation sidebar is visible.
3. The Dashboard navigation item is visible and marked as the current page.

```mermaid
flowchart TD
    Start["Credentials supplied"] --> Entry["Navigate to authentication entry"]
    Entry --> LoginTab["Select Login tab"]
    LoginTab --> Email["Enter and submit email"]
    Email --> Provider["Wait for OpenFrame SSO provider"]
    Provider --> Credentials["Submit credentials to SSO"]
    Credentials --> Poll["Poll Dashboard.isLoaded"]
    Poll --> UrlCheck{"Dashboard URL?"}
    UrlCheck -->|"No"| Poll
    UrlCheck -->|"Yes"| ShellCheck{"Navigation sidebar visible?"}
    ShellCheck -->|"No"| Poll
    ShellCheck -->|"Yes"| ActiveCheck{"Dashboard item active?"}
    ActiveCheck -->|"No"| Poll
    ActiveCheck -->|"Yes"| Ready["Return NavigationSidebar"]
```

This design prevents tests from continuing while routing has changed but the application shell is still hydrating. The readiness predicate also avoids relying on unstable user-badge or viewport-dependent elements.

## API Behavior

### Constructor

```java
public UILoginFlow(Page page)
```

The constructor retains the supplied Playwright `Page`. The flow does not create a browser, context, or page, so lifecycle management remains with the test runner.

### `login`

```java
public NavigationSidebar login(String email, String password)
```

Inputs:

- `email`: The account email used first by the application login form and then by the OpenFrame SSO page.
- `password`: The account password passed to the SSO page object.

Output:

- A `NavigationSidebar` bound to the same Playwright page after the dashboard is ready.

Failure behavior:

- Navigation, selector, provider, or credential failures propagate through the underlying Playwright/page-object operations.
- If the dashboard readiness condition does not become true, Playwright's condition-wait timeout causes the login operation to fail rather than returning a partially authenticated page.

The current implementation does not define a custom retry policy, error translation layer, logout operation, or credential redaction mechanism. Callers and the test runner should therefore handle diagnostics and secret-safe logging appropriately.

## State Transitions

```mermaid
stateDiagram-v2
    [*] --> AuthEntry
    AuthEntry --> LoginForm: navigate and switch to login
    LoginForm --> ProviderPicker: submit email
    ProviderPicker --> SsoAuthentication: choose OpenFrame SSO
    SsoAuthentication --> DashboardLoading: credentials accepted
    DashboardLoading --> AuthenticatedShell: dashboard readiness passes
    AuthenticatedShell --> [*]: return NavigationSidebar
    AuthEntry --> [*]: navigation failure
    LoginForm --> [*]: form or email failure
    ProviderPicker --> [*]: provider unavailable
    SsoAuthentication --> [*]: authentication failure
    DashboardLoading --> [*]: readiness timeout
```

## Dependencies and Boundaries

### Runtime Dependencies

- Microsoft Playwright's `Page` API provides browser navigation, condition polling, and page lifetime management.
- The upstream `openframe-test-service-core` artifact provides `UILoginFlow` and its page-object collaborators.
- The OpenFrame frontend provides the authentication and dashboard routes exercised by the flow.
- The OpenFrame authorization service processes the SSO authentication step exposed through the browser.

The repository graph records `openframe-test-service-core` as an upstream library dependency at version `7.0.11`. The source for this component is maintained in the OpenFrame OSS Library repository.

### Deliberate Boundaries

Ui Login Flow does not:

- Configure browser launch options.
- Create test users or seed organizations.
- Decide which credentials a test should use.
- Directly locate buttons or inputs.
- Call authentication HTTP endpoints.
- Validate feature-specific permissions after login.
- Navigate to a feature page after returning the sidebar.

Keeping these concerns outside the flow makes it reusable across UI tests and limits selector churn to the page-object layer.

## Usage Pattern

A test can use the flow as an authentication fixture and then continue through the returned sidebar:

```java
NavigationSidebar navigation = new UILoginFlow(page)
        .login(testEmail, testPassword);

navigation.goToDevices();
```

The exact test fixture that supplies `page`, `testEmail`, and `testPassword` is owned by the surrounding test framework. Credentials should come from the test environment's secret configuration and should not be hard-coded in test source or emitted in logs.

## Maintenance Guidance

When changing the login flow, preserve the following contracts:

- Keep page-specific selectors in page objects rather than adding selectors to `UILoginFlow`.
- Preserve the order in which the email is accepted before the OpenFrame SSO provider is selected.
- Keep the final dashboard wait tied to an application-ready condition, not only a URL transition.
- Return a navigation abstraction only after the dashboard shell is ready.
- Avoid adding checks for elements that are hidden at the test viewport or that are not stable application contracts.
- Keep email and password values out of diagnostic messages unless the surrounding framework masks them.

Changes to authentication routes, provider labels, dashboard routing, or sidebar accessibility attributes may require coordinated updates in the upstream page objects and frontend. The flow itself should remain a small orchestration layer.

## Observability and Troubleshooting

When a login test fails, inspect the stage at which the flow stopped:

| Stage | Likely area to inspect |
| --- | --- |
| Authentication entry navigation | Base URL, authentication route, frontend availability, or browser context setup |
| Login tab or email form | Authentication page rendering, route transition, or selector contract |
| OpenFrame SSO provider | Email acceptance, provider rendering, or authentication configuration |
| Credential submission | Test account state, identity-provider response, or redirect behavior |
| Dashboard readiness | Dashboard route, frontend hydration, sidebar rendering, or `aria-current` state |
| Returned navigation actions | Authenticated session persistence or application authorization |

The readiness check is intentionally composed of observable browser state. A failure in that check generally means that authentication may have succeeded but the application has not reached the expected authenticated shell, or that one of its UI contracts changed.

## Summary

Ui Login Flow is the canonical browser-login orchestration for OpenFrame UI tests. It composes the authentication entry page, email-based provider selection, OpenFrame SSO login, and dashboard readiness verification into one operation. Its successful result is an authenticated `NavigationSidebar`, allowing feature tests to start from a stable application shell while keeping page selectors and browser lifecycle concerns in their appropriate layers.
