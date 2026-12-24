# Playbook: feature

**Use when:** an idea to build, from sharpening to ship.

1. `/grill-with-docs`: sharpen the idea and cut its scope; glossary and ADRs land in `<root>`.
2. Question needs a runnable answer? `/handoff` → `/prototype` → `/handoff` back. Otherwise skip (state why).
3. `/to-spec`: spec at `<root>/<feature>/spec.md` or on the tracker.
4. `/to-tickets`: tracer-bullet tickets with blocking edges.
5. Build: `/implement` per ticket (clear context between), or `/implement-spec` for the whole spec. Both drive `/tdd`, `/test-gates` (`ticket` on each ticket, `spec` once at the end) and `/code-review`. Implement via a Sonnet subagent ([models.md](../models.md)).
6. `/retro`.

Keep steps 1-4 in one context window (see [FLOWS.md](../FLOWS.md)).

**Success evidence:** spec and ticket paths or URLs; full test run output (green); `/test-gates` survivors and bugs, each with its reason or ticket; `/code-review` findings, each fixed or dismissed with a reason; diff read by the main model.
