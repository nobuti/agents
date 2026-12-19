# Models by role

| Role | Who | How |
| --- | --- | --- |
| implement | Sonnet subagent | `Agent` with `model: sonnet` |
| investigate | Sonnet or Explore subagent | `Agent` (`Explore` for read-only search) |
| judge / decide | main model | in conversation |
| review | main model | reads the files itself |

Rules:

1. The implementer gets the plan path (spec/ticket) and the repo conventions (`CLAUDE.md`, `<root>/GLOSSARY.md`), nothing else.
2. The reviewer never trusts the implementer's summary: read the changed files and run the tests.
3. Hand implementation to the Sonnet subagent when the work is a sizeable, well-specified piece (a ticket or a spec). Make a change you could finish in a handful of edits yourself: a subagent's start-up reading costs more than it saves there.
