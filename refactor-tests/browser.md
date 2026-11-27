# Browser tests

A **browser test** drives a real browser through the whole app: production build, real config, services, repositories, migrated real database, and external services replaced by **fakes**. Tests of browser-side code with mocked dependencies are unit tests, regardless of filename.

Browser tests are **optional**. Apply this file only to browser tests already in scope. **Never add the first browser test, browser runner, or runner config to a project.** Report browser-only gaps as untested.

## Rules

1. **Whole app, outside world faked.** Build the app once and reuse the build until application code changes; test-only rounds never rebuild. Start the app and external fake servers once per run, shared across workers, pointing app environment URLs at the fakes and reusing a running server locally. Fakes run as separate HTTP servers with real auth and a read endpoint for inspection. Intercept browser network requests only for third-party scripts or APIs the page calls directly. Send nothing to the real outside world.
2. **Black box, as the user sees it.** Locate elements by accessible role, then label, then visible text, narrowed by chaining or filtering rather than CSS classes, XPath, or DOM position. Fall back to a test ID only when an element lacks an accessible name, and report the missing accessible name. Touch the app only via the browser and HTTP routes, never its database or internal modules.
3. **Auto-retrying assertions.** Use the browser runner's auto-retrying assertions and polling assertions instead of one-shot reads, fixed sleeps, or network-idle waits. Use the project's linter to catch unawaited async calls where the language has them.
4. **Journey visible in the test.** Keep every navigation, click, fill, and assertion in user order inside the test. Helpers and page objects only arrange, locate, and act; assertions stay in the test.
5. **Arrange over HTTP.** Drive only the tested flow through the UI. Create starting state through the app's HTTP routes (sharing browser cookies) and fakes. Sign in through the UI in one test only; start all other tests signed in via HTTP or saved session state, with one account per worker when mutating server state.
6. **Isolated data, clean start.** Give every test its own records and a fresh browser context so it runs alone and in any order. Collapse serial multi-test flows into one journey test.
7. **One journey per test.** One flow from start to outcome, with one assertion per visible check along the way.
8. **Clock control.** Control the browser clock only for client-computed display values (countdowns, formatted dates). Move server-clock cases to route tests.
9. **Fix flakes instead of retrying.** Allow retries on CI only, capturing traces on first retry. Diagnose any flaky test (bad wait, shared state, or app race) and report app races as bugs. Do not raise retries or timeouts.

## Cases

Cover each applicable case per critical flow in scope:

- **Happy path to outcome.** What the user sees, what each fake received, and persistence after a page reload.
- **One recoverable failure.** For example, a declined payment followed by a successful retry.
- **Browser-only behavior.** Hydration clicks, third-party redirects and returns, cookies or storage across reload or tabs, keyboard focus, or responsive layout breakpoints.
- **UI sign-in.** Covered once.
- **Accessibility scan.** Where the project already has an accessibility scanner, scan each reached page once settled. Treat violations as bugs under **Workflow**: pin by disabling the failing rule alongside a skipped test with the rule enabled. Note the absence of a scanner in the report.

Push validation messages, status codes, and formatting down to faster tests. Keep existing screenshot assertions or extra browser targets if present, and add neither.

## Running and speed

Run browser tests with retries off, shuffled and repeated, and then single-worker using the runner's own flags.

**Budget: 3 s per test.** File setup has no separate budget because app startup and sign-in setup are amortized per run. Measure browser tests in their own table (`Browser` budget 3000 ms; no budget for setup projects) using one worker and the runner's timing report, plus total CPU time via the system time tool.

Usual causes of slowness: signing in via UI in every test, arranging via UI clicks instead of HTTP, using a dev server that compiles per route, rebuilding on test-only rounds, fixed sleeps or network-idle waits, unfaked third-party requests, and always-on video or traces.

## Naming and shape

Group tests by critical flow, and name each test by actor, action, and outcome (such as `"a customer buys a mug"` or `"a declined card, then a good one"`). Structure each journey as: start where the user enters, perform steps in user order, assert visible outcomes with auto-retrying checks, verify fake requests, and reload when persistence matters.
