# Services

A **service test** runs the real service and all in-process collaborators, replacing only dependencies that leave the process (repositories, external vendors, mailers) with **fakes**. Keep branching decisions in pure functions tested under `pure-functions.md` so service tests cover each outcome once.

## Rules

1. **Real inside, fakes at the edge.** Run pure functions and other in-process services for real. Fake only external boundaries. Construct the service in a local test setup helper rather than loading app config or global singletons.
2. **One shared fake per port.** A repository fake implements the repository interface, lives next to it, and stores rows in inspectable in-memory collections. A vendor fake implements the app's own port interface (never a vendor SDK's types), records outbound calls, and returns canned responses. Avoid module mocking and ad-hoc stubs for injected dependencies. Share each fake across every test file that needs it.
3. **Fakes pass round trips.** A repository fake enforces the same guarantees and locking semantics as the real repository and passes the repository's round-trip suite (`round-trips.md`) so it cannot drift. Any guard in a fake without a matching round-trip test needs one.
4. **Assert state, not internal calls.** Compare the return value whole, then compare the state of each changed fake (written rows, queued emails, recorded charges). Check recorded calls only on outbound ports that change external state. Do not assert reads unless the read itself is a requirement (cost or rate limit); if so, count it in the fake and name the reason in the test.
5. **Inject time and IDs.** Pass clock and ID or token generators as dependencies, fix them in the test, and assert exact literal outputs. Avoid global fake timers in service tests. Match by shape only when injection is not possible.
6. **Arrange through public interfaces.** Reach starting states by calling service methods or seeding repository fake collections. Never read or mutate private fields.
7. **Fresh fakes per test.** Build new fakes in every test so tests pass alone and in random order. Share only immutable constants.
8. **One example per test.** One public call under test per test, differing from its neighbors in one visible way.

## Cases

Cover every applicable case for each public operation:

- **Every outcome.** Each return kind and its side effects, including no-op paths (unknown ID, already processed state).
- **Every failing dependency.** Each fake failing or returning an error: what the caller receives, what remained written, and what was logged.
- **Repeats.** Duplicate calls (duplicate webhooks, retries) and a retry after a partial failure.
- **Time passing.** One example on each side of a time boundary via the injected clock; test boundary edges in the pure function that computes them.
- **Configuration.** Every setting the service reads, set and unset.

## Speed

**Budget: 5 ms per test on fakes, 50 ms on a real database or subprocess.** Existing real-dependency service tests are candidates to move onto fakes. Usual causes of slowness: real databases or subprocesses where a fake belongs, real sleeps or timers, and heavy setup helpers.

## Naming and shape

Group tests by service (or module), with a nested group per operation. Name each test after its scenario in a few words, such as `"an order with one item"`, `"an unknown customer"`, or `"payments down"`. Reading only the test names should list every operation and outcome. Follow Arrange (build service and fresh fakes with fixed clock/IDs), Act (one public call), Assert (compare result and changed fake state whole).
