---
name: implement-spec
description: "Implement a whole spec and its tickets on one integration branch, with parallel subagents. Use when the user asks to build an entire spec at once, or another skill reaches that step."
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

Resolve `<root>` per the `## Agent skills` block in CLAUDE.md. Read `## Issue tracker` in `<root>/config.md`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch and note the commit it starts from: the **base ref** for step 7. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use **implementer subagents** to implement each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - calls the Skill tool with `test-gates` for the `ticket` gate, with the integration branch as base ref;
   - commits, merges the integration branch tip into its own branch, and runs the full test suite before reporting done;
   - reports the surviving mutants, the bugs found, and any seam it had to choose itself.

5. Once an **implementer subagent** completes, merge its work to the integration branch yourself. Use a **merger subagent** only when the merge has conflicts that need reading into the code.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, check the integration branch as a whole, against the base ref:
   - call the Skill tool with `test-gates` for the `spec` gate, and commit what it changed;
   - call the Skill tool with `code-review`. Decide every finding: fix it, or dismiss it with a one-line reason. Make the fixes in a single **implementer subagent**, then run the full test suite. One review pass is enough.

8. If a draft PR exists, mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch. Either way, report the surviving mutants, the bugs found, and each review finding with its decision.

9. Clean up all **implementer subagent** worktrees.
