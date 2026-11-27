# Route handlers

A **route test** is a black-box HTTP test against the real app (framework, config, services, repositories, and migrated real database) with only external services replaced by **fakes** (small in-process HTTP servers). Keep parsing and branching in pure functions (`pure-functions.md`) so route tests cover each outcome once.

## Rules

1. **Whole app, nothing mocked.** Start the app once per file and close it after the file. Point the app's external-service URLs at local HTTP fakes via environment settings. Each fake implements the endpoints and auth the app expects and records received requests in memory.
2. **Black box.** Interact with the app only over HTTP. Never touch the database directly or import internal modules. Verify internal state changes through a follow-up HTTP request (for example, fetching the order shows it as paid, or reusing a consumed token returns 403).
3. **Request visible in the test.** Write the HTTP method, path, headers, and body directly in the test. Keep helpers strictly for arranging fake state or calling setup routes.
4. **Arrange through the front door.** Reach starting states through the app's own routes and through fake data or signed webhooks. For time-dependent routes, control the app's clock without blocking timers, sockets, or the database.
5. **Isolated data.** Give each test its own records and IDs and read back only its own fake entries. For endpoints that list across records, assert that the test's own record is present.
6. **One environment per file.** When testing missing or alternate environment configuration, start the app in a separate test file with that configuration.
7. **One example per test.** Send one primary request under test per test, differing from neighbors in one visible way. Follow-up requests only observe.
8. **Async work after response.** Wait for background effects on a fake using a short-interval polling assertion. To prove background work did nothing, wait for a completion signal or follow-up state first, then assert no fake received a request.

## Cases

Cover every applicable case for each route:

- **Every status code once.** Push multiple reasons for the same status down to pure-function or service tests.
- **Every outcome.** Response status and body, what each external fake received, and what a follow-up request shows, including no-op requests.
- **Downstream failure.** An external fake returning an error (such as 503) and the caller-visible result.
- **Background work.** Both the expected effect and an ignored request sending nothing.
- **Time passing.** One example on each side of an expiry or timeout.
- **Handler configuration.** Every setting the handler itself reads, set and unset.

## Speed

**Budget: 100 ms per test.** Usual causes of slowness: compiling routes on first request (build once per run), fixed sleeps, slow polling intervals, production retry backoffs or password-hashing costs not shortened in test config, unfaked external calls timing out, and long multi-route arrange chains.

## Naming and shape

Group tests by HTTP method and path (such as `"POST /api/orders"`, appending the missing setting when testing alternate config). Start each test name with the status code and a few words on the request, such as `"201: an order with one item"` or `"401: no bearer token"`. Reading only test names should list every status code the route returns. Follow Arrange (start app once per file, seed fakes), Act (one explicit HTTP request), Assert (status, whole response body, fake records, follow-up request).
