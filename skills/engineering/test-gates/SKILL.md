---
name: test-gates
description: Quality gates that check whether the tests of a change would catch a bug. Use after TDD, once a change is green and before it is reviewed, or when another skill calls for the test gates.
argument-hint: "[ticket | spec] [base ref]"
---

Green tests prove the code passes them, not that they would notice it breaking. These gates check the second thing.

## Pick the gate

| Gate | When | Runs |
| --- | --- | --- |
| `ticket` (default) | one ticket, bug fix or small change is green | `mutation-testing` |
| `spec` | the last ticket of a spec is in, on the branch that holds them all | `bugmagnet`, then `test-desiderata` |

The **base ref** is the commit or branch the change started from. If none was given, use `HEAD` for uncommitted work and the default branch otherwise, and say which you used.

If the diff changes no production code, there is nothing to gate: say so and stop.

## `ticket`

Call the Skill tool with `mutation-testing` and `--base <base ref>`. It hands the gaps to `tdd` itself.

## `spec`

1. Call the Skill tool with `bugmagnet` on each production file with logic that changed since the base ref.
2. Call the Skill tool with `test-desiderata` on the test files that changed since the base ref, including the ones step 1 added. Apply the improvements that make a test catch more or break less; list the rest in one line each.

`mutation-testing` already ran on each ticket: don't repeat it over the whole spec.

## Bugs the gates find

A bug arrives as a skipped `- BUG` test.

- **The spec or ticket covers that behavior**: call the Skill tool with `tdd` to unskip the test and fix the code, then run the `ticket` gate on the fix.
- **It doesn't**: leave the test skipped and report it as a proposed ticket. Don't widen the change to fix it.

## Done when

- every surviving mutant is killed, or listed with the reason it stays alive;
- every bug found is fixed, or listed as a proposed ticket;
- the full test suite was run after the last change and is green.

Run each gate once. Report the survivors, the bugs and the suite's result.
