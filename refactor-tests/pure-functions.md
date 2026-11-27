# Pure functions

A **pure function** computes its output solely from its inputs, with no I/O, clock access, randomness, or shared mutable state.

## Rules

1. **Pure first.** Keep domain logic and helpers for services, repositories, route handlers, and UI in pure functions. Keep I/O and framework layers thin: gather inputs, call the pure function, act on its output. Pass time, randomness, and IDs as arguments.
2. **Input, call, output.** Build literal inputs, call the function once, and compare the whole output against a literal expected value. Never compute the expected value using the code under test.
3. **One example per test.** Each test differs from its neighbors in one visible way, and that difference is what the test checks.
4. **Test directly.** Test each non-trivial pure function in its own module's test file rather than only through a caller. Skip trivial one-line getters, renames, or pass-throughs.

## Cases

Cover every applicable case for each non-trivial pure function:

- **Every branch.** One example per path through the function.
- **Every boundary edge.** Just inside, exactly on, and just outside each bound.
- **Empty and full input.** Empty strings, collections, or records, and an input with every optional field set.
- **Type edges.** Zero, negative numbers, maximum allowed lengths, and non-ASCII text.

## Speed

**Budget: 5 ms per test.** A pure function waits on nothing, so anything over budget has hidden I/O or oversized inputs.

## Naming and shape

Group tests by function, with a nested group per function in multi-function modules. Name each test after its example input in a few words, such as `"a plain title"` or `"a title ending in punctuation"`. Structure the suite as a concise table or sequence of literal input-to-output examples.
