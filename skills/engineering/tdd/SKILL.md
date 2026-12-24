---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", wants integration tests, or needs existing behavior pinned down by tests.
---

# Test-Driven Development

TDD is the red → green loop, closed by a refactor once the work is green. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Those sections apply on every cycle: consult them before and during the loop, not after.

When exploring the codebase, resolve `<root>` per the `## Agent skills` block in CLAUDE.md. Read `<root>/GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs (`<root>/adr/`) in the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

**Test only at pre-agreed seams.** Before writing any test, write down the seams under test. You can't test everything, so agreeing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

- **The spec, the ticket or a `mutation-testing` handoff names them**: they are agreed. Take them, and the behaviors to test, without asking again.
- **Nothing names them**: ask the user "What's the public interface, and which seams should we test?" and wait.
- **Nothing names them and you are a subagent**: use the highest existing public interface that reaches the behavior, and name that choice in your report.

When the shape of that interface is itself in question (how deep the module is, where the seam belongs, what the interface should expose), call the Skill tool with "codebase-design" for the vocabulary. It is the shared source of the module, interface, depth, seam, adapter, leverage and locality terms, and it is a reference to consult, not a session to run.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **List the behaviors first.** Use [zombies.md](zombies.md) to find them: zero, one, many, then boundaries and errors. A list of behaviors, not a batch of tests.
- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactor only on green.** Never while a test is red, and never in the same step as new behavior.

## Refactor

Once every behavior of the ticket is green, clean up the code this work added or changed: duplication, shallow modules, logic sitting away from its data, primitives standing in for a domain concept. Run the tests after each step. Problems in code this work didn't touch go in your report, not in the diff.

## Pinning existing behavior

Sometimes the code already implements a behavior and no test pins it, for example when `mutation-testing` hands over a gap. The loop changes:

- Write one test per behavior, at the seam, as usual.
- **Expect green on the first run.** Don't change production code to force a red.
- A test that fails is a real bug or a wrong expectation. Fix the code only if the spec or ticket specifies that behavior. Otherwise skip the test with `- BUG` in its name and a comment giving ROOT CAUSE, CODE LOCATION, PROPOSED FIX, and EXPECTED vs ACTUAL.
- Refactor candidates that come with the handoff go in the Refactor step.
