---
name: refactor-tests
description: "Write, audit, review, and refactor tests in any language. Gates new tests against junk patterns and test-only seams, audits and removes low-value or duplicate tests with proof, assigns each test to the fastest level that proves its contract, enforces per-type rules and coverage, and checks suite speed."
---

# Refactor tests

Use this skill whenever writing, changing, reviewing, auditing, or refactoring tests. One value bar governs every mode: each test protects observable behavior, a credible regression, or an independent contract at the fastest level that can prove it.

## Test types

Read the reference file for each test type in scope and apply its rules, cases, naming, and budget.

| Test type | File |
| --- | --- |
| Pure functions | `pure-functions.md` |
| Services | `services.md` |
| Database round trips (repository storage) | `round-trips.md` |
| Route handlers | `route-handlers.md` |
| Browser tests (real browser, whole app) | `browser.md` |

UI component tests have no separate file. **Push down**, the **Authoring gate**, and **Speed** apply to them, and tests that stay keep their existing style.

**Never add browser tests to a project that has none.** When a project has no browser test runner or browser test files, add no browser test, runner, or config, and leave `browser.md` unread. Report any case only a browser could prove as untested.

## Authoring gate

Before adding or changing a test, answer four questions. A missing answer means do not add the test yet.

1. What observable behavior, invariant, or independent contract does it protect?
2. What credible regression makes it fail?
3. Why does existing coverage not already catch that failure? Give each contract one primary owner at the strongest boundary. Another layer needs its own distinct risk, such as transport or lifecycle wiring. Prefer extending a table-driven case or shared fixture over writing a near-duplicate test.
4. Does it need a test-only production seam, such as an export, flag, wrapper, or hook that no production caller uses? If yes, test through the real boundary instead.

A bug regression test must fail on the pre-fix code for the intended reason and pass after the fix. Put one regression at the owning boundary instead of replaying the same bug at every layer it crosses.

## Junk patterns

Reject any new test that matches one of these, and target existing matches during an audit, unless the **Retention bar** names the contract it independently guards.

- Assertion-free coverage probes, self-comparisons, identity copiers, or expected values computed by the code under test.
- Copied fixtures, inventories, manifests, export lists, or exact source, import, and string greps.
- Private helper or call-shape tests duplicated at real boundaries, duplicate invocations of the same contract, or component-local replays of shared helpers.
- Tests that exist only to preserve test-only exports, globals, wrappers, or dead production code with no non-test callers.
- Mocks that implement the asserted behavior, one mock standing in for different APIs, fixtures supplying the result or ordering the owner should produce, or persistence checked against a store the path never writes.
- Capability tests that restate declared flags instead of exercising the behavior, negative controls that pass for an unrelated guard, or test names claiming behavior the assertions never verify.

## Retention bar

The retention bar takes precedence over **Push down** and **Speed**. Keep a test when it independently guards a public API, extension interface, protocol, configuration, migration, storage, security, platform, default, exact-byte, cross-language, packaging, release, or architecture contract. Also keep:

- Call ordering when order is observable behavior.
- Regressions with a credible failure mode.
- Source inspection when it is the cheapest independent guard that catches contract drift and survives identifier-only refactors.

Static or slow alone is not a reason to delete a test. Never delete a failing baseline test to get green. When refactoring without changing behavior, report the bug, pin current behavior, and add a skipped failing test named for the bug. When bug fixes are in scope, reproduce the failure at the owner boundary and fix the owner.

## Push down and deduplicate

Keep a test at a slower level only for what only that level proves, or what the **Retention bar** protects. Walk the ladder from fastest to slowest: pure function, service, route handler or UI component, browser. Stop at the first level that proves the claim and record a verdict for each test in scope: *stays* (what only this level proves), *moves* (target level), or *removed* (faster test or junk pattern).

| Level | Stays at this level | Moves down |
| --- | --- | --- |
| Browser | One journey per critical flow, and behavior needing a real browser | Edge cases and logic, to route or component tests |
| Route handler | Each status code once, outside-service wiring, follow-up effects | Additional reasons for the same status |
| Service | Each outcome once, and what lands in fakes | Branching decisions, to pure functions |
| Round trip | Storage behavior, filter edges, and locks | Row mapping in application code, to pure functions |
| UI component | Rendering and interaction | Formatting and state logic, to pure functions |

**Extract pure functions.** Pull out a small pure function when code holds a real decision (a branch, calculation, or parse) and earns a domain name. Keep it reachable through the module's real interface without adding test-only exports or seams.

**Clean up seams on deletion.** When deleting redundant or junk tests, also remove obsolete test-only exports, wrappers, globals, and dead production paths instead of leaving aliases. Optimize for confidence, not deletion count.

**Prove every move or deletion.** Before moving or deleting a test, confirm what failure it detects, whether non-test callers use its seam, and what stronger proof remains. For duplicates or moves:

1. Name the faster or stronger test that covers each assertion, writing it first if missing.
2. Temporarily break that behavior in production code and confirm a remaining test fails for that reason.
3. Revert the break.

If no remaining test fails, the test *stays* until one does.

## Assertions

Write one assertion per checked outcome in the order a reader expects: return value first, then each effect. Compare each value whole, and keep unrelated values out of a shared collection.

Write literal expected values for everything the test knows (messages, built URLs, fixed times). Check values the test cannot know (generated IDs, tokens) by their shape, such as length and character set, rather than a generic type check. On web pages, use the browser runner's auto-retrying assertions (see `browser.md`).

## Workflow

Keep discovery read-only first. Read the full test, production owner, callers, overlapping tests, and relevant history before editing. Never edit source or tests while a test runner is running in the working copy.

Work in this order:

1. **Baseline.** On a quiet machine, run the project's formatter, linter, type checks, and tests using the project's own commands. When refactoring for speed, record baseline suite CPU time, test count, and per-file and per-test timings.
2. **Audit and push down.** Apply the **Junk patterns**, **Retention bar**, and **Push down** verdicts before polishing tests so each test lands at its final level first.
3. **Apply type rules and coverage.** Bring every test in scope up to its test-type file. List every public operation and required case from that file's **Cases** section before editing, and match each case to a named test. Split oversized modules into single-subject files with matching test files when it clarifies ownership, pricing the setup cost first.
4. **Fix speed.** Address any budget overruns under **Speed**.

Execute changes in small **rounds**. After each round, run the project's linter, type checks, and tests; stay green before starting the next round. If a pure-refactor round breaks a test, undo it and take a smaller step. At the end, verify the project's formatter, linter, type checks, and tests pass, including random-order and single-test runs where the runner supports them.

## Speed

A cost belongs at the highest level that can carry it.

| Level | Paid | Budget | What belongs here |
| --- | --- | --- | --- |
| **Run** | Once per test run | Seconds | Compiling the app, migrating once into a snapshot, building fixture templates in global setup |
| **File** | Once per test file | 100 ms (import through file setup) | Importing and starting the app or database from a snapshot |
| **Test** | Every test (including per-test setup) | Per type file; 100 ms max for fresh real state | One call, one round trip, or one request |

When the runner isolates files in separate processes, pass run-level artifacts through files on disk.

**Suite budget.** Full-suite CPU time (`user` + `sys` via the system's time tool on the project's test command) rises by no more than 25% over baseline and stays within CI limits.

**Measuring.** Build one category table per affected module or package, before and after, using durations from the project's test runner or profiler. Assign each file one category (`Services (fakes)` and `Services (real)` separately; mixed files take real; uncategorized files show as unclassified). Repeat any over-budget test or file three times and report the median. Total and time share include file setup; per-test average and over-budget counts use each test's own time plus per-test hooks. Measure browser tests in a separate table (see `browser.md`).

**Fixing.** Price splits before making them (new test count times per-test setup cost) and confirm the root cause before optimizing. Fix in this order:

1. Prepare once per run and copy per test (database snapshots, fixture templates).
2. Replace a real dependency with a fake where the test type allows it.
3. Share read-only real fixtures across a file as a last resort, and note the reduced isolation in the report.

Move first-test warm-up into file setup so tests stay fast in random order. Never weaken assertions, break black-box boundaries, or raise timeouts to hide slowness.

## Report

Include in the final report (and put the category speed table and moved/removed list in a `## Test speed` section on a pull request when speed was measured):

- Tests added, moved, or removed, with the covering test or junk pattern for each.
- Retained contracts or false positives that stayed, and why.
- Production simplifications and deleted test-only seams, reported separately from test changes.
- Speed results when measured: before/after category tables, suite CPU time and test count, slowest tests/files, and anything still over budget with cause and fix.
- Out-of-scope duplicates, untested browser-only cases, and product bugs found.
- Exact formatter, linter, type-check, and test commands run and their results.
