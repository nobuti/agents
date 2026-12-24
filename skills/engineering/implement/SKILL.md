---
name: implement
description: "Implement a piece of work based on a spec or set of tickets. Use when the user asks to build a ticket or spec, or another skill reaches its build step."
---

Implement the work described by the user in the spec or tickets.

Note the current `HEAD` before you start: it is the **base ref** for the gates and the review.

1. Build with /tdd where possible, at the seams the spec or ticket names. Run typechecking and single test files regularly.
2. Call the Skill tool with `test-gates`: the `ticket` gate, against the base ref. If this work completes the spec, run the `spec` gate too, against the commit the spec's work started from.
3. Run the full test suite, then commit your work to the current branch.
4. Call the Skill tool with `code-review`, with the base ref as the fixed point.
5. Decide every finding: fix it, or dismiss it with a one-line reason. If anything changed, run the full test suite again and commit. One review pass is enough.

Report the surviving mutants, the bugs found, and each review finding with its decision.
