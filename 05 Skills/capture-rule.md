# Skill: Capture Rule

Turn a gotcha, a root cause or a standing instruction found during a session into a rule note that
the next session — in this project or another — will find.

## When to Use

- A bug's root cause was found and it can happen again.
- Something "worked" while being wrong (green build, silent zero, swallowed exception).
- The user gave a standing instruction ("always…", "never…").
- The user approved it from the end-of-session list in the root `CLAUDE.md`.

## Steps

1. **Check it is not already written.** Search `02 Knowledge/` for the same subject. If it exists,
   extend that note instead of creating a second one.
2. **Decide where it belongs.** If it could apply in any other project, it goes to
   `02 Knowledge/<Topic>/(C) <Area> — The <Name> Rule.md`, even though one project found it. Only a
   convention that makes no sense outside this project stays in the project's `05 System/`. If no topic
   fits, propose one rather than filing it under a wrong one.
3. **Use the house format:**

   ```markdown
   # <Area> — The <Name> Rule

   **Written:** YYYY-MM-DD, <what triggered it>
   **Related:** [[<another note in 02 Knowledge>]]

   <The rule in one or two sentences, in bold where it matters.>

   ## Why
   <The mechanism — what actually happens, with the code or query that shows it.>

   ## How to check
   <A command or a search that finds every violation, and today's count.>
   ```

   Write it in general form and in English: no project's names, paths, tickets, counts or people. Use generic
   examples (`Order`, `Thing`). A note in `02 Knowledge/` never links into a project.
4. **Register it.** Add a line to `02 Knowledge/<Topic>/(C) <Topic> — Index.md`, and update that topic's count in `(C) Knowledge — Index.md`.
5. **Link from the project.** Add a row to the project's `05 System/(C) <Project> — Knowledge Used.md`, with only
   what is true here: file paths, the local shape to copy, ticket or checklist ids. Link the rule from the
   session's build-log note.

Measured numbers only: a count in a rule note comes from a command run in this session.
