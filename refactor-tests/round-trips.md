# Database round trips

A **round trip** checks that a repository stores and retrieves data faithfully: write an item through the repository, read it back through the same repository, and compare the whole result against what was written.

## Rules

1. **Short.** Build the item, write it, read it back, and compare the whole value in two to four visible lines.
2. **Plain repository.** Test storage, not business behavior. Move filtering, state transitions, and branching to services tested with fakes, and extract application-side row mapping into pure functions tested under `pure-functions.md`. Keep database-language filter logic covered by its edges in round trips, and report logic that belongs in a service.
   **Locking exception.** A repository may read, update, and write under a storage lock inside a transaction because the lock is a storage guarantee. Extract any non-trivial decision made under the lock into a pure function with unit tests, and give each lock guarantee its own round-trip test (such as `"a change sees what is stored"` and `"two concurrent claims create one order"`).
3. **Whole value.** Compare the entire item read back against the item written.
4. **One example per test.** Differ each test from its neighbors in one visible way, such as nullable fields all empty versus all filled, empty versus populated structured fields, or values at a type edge.
5. **Isolated data.** Give every test unique keys and lookup values (IDs, emails, or dedicated query ranges) so tests pass alone and in any order on a shared database.
6. **Run against the fake too.** When a repository has an in-memory fake for service tests (`services.md`), run the exact same round-trip cases against both implementations. If the fake fails a case, fix the fake; never skip the case.

## Cases

Cover every applicable case for each repository operation:

- **Every stored shape.** Nullable fields all filled and all empty, empty and full structured fields (such as JSON), and every enum value read by a query or lock.
- **Every lookup key.** Reading back by each key the repository indexes or queries.
- **Missing item.** Unknown key returning absent, null, or an empty collection.
- **Query filter edges.** Just inside, exactly on, and just outside each bound, plus one item per rejected condition.
- **Lock guarantees.** Change sees stored state, change persists, no-op change writes nothing, and two concurrent updates serialize cleanly.

## Speed

**Budget: 50 ms per test.** Run migrations once per test run into a reusable database snapshot and start each test file from that snapshot. Usual causes of slowness: per-file or per-test migrations, redundant writes, and sleeps in lock tests (coordinate concurrent updates with a barrier, lock, or signal instead).

## Naming and shape

Group tests by repository, with a nested group per entity or round trip (such as `"order round trip"`). Name each test after the item shape in a few words, such as `"a new order"` or `"an order with every optional field empty"`. Reading only the test names should show what shapes and guarantees are covered.
