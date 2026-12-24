---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, then records the resulting glossary terms and ADRs in one pass at the end. Use when a design discussion in a repo should leave a glossary and ADRs behind, or when another skill calls for grilling with docs.
---

Call the Skill tool with "grilling" and run the interview to the end. Keep the rounds on decisions; don't stop mid-interview to edit docs.

When the plan is something to build, make the last round a **scope cut**, each question with your recommended answer:

- Are there several stories hiding in this one? "Manage users" is create, edit, delete and list; "and", "or" and "including" usually join two.
- If something had to ship tomorrow, what would it be?
- What is left for later? Name it, so the spec can list it as out of scope.

Once the user confirms you have reached a shared understanding, write the docs in one pass:

1. Resolve `<root>` per the `## Agent skills` block in CLAUDE.md. Read `<root>/GLOSSARY.md` and `<root>/adr/` if they exist.
2. Propose a single list:
   - **Glossary**: terms that were sharpened during the interview or that conflict with the existing glossary. Skip terms the code already names clearly.
   - **ADRs**: decisions that are hard to reverse, surprising without context, and the result of a real trade-off.

   An empty list is a valid outcome: say so and stop.
3. Write what the user approves, using the formats and locations in `~/.claude/skills/domain-modeling/GLOSSARY-FORMAT.md` and `~/.claude/skills/domain-modeling/ADR-FORMAT.md`. Files go in `<root>` only, created when there is something to write.
