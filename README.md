# Engineering Vault Template

A plain-Markdown home for a developer's work: one documentation folder per project, plus the rules, snippets
and lessons shared between them. It works with Claude Code, and opens in any editor.

## Set It Up

1. Copy this folder to where you want your vault, and rename it.
2. Open that folder in Claude Code.
3. Say: **run the setup-vault skill in 05 Skills**

It asks about your stack, how you work and how you want Claude to behave, then fills in the placeholders,
creates your Knowledge topics, and can set up git and your first project. Nothing is committed without your approval.

## How It Grows

- **Start a project:** run the `new-project` skill.
- **Keep a lesson:** at the end of a session Claude proposes what is worth keeping, and applies only what you
  approve. To add one directly, run the `capture-rule` skill.
- **Pick up later, in any tool:** read the project's `STATE.md`.

There is no weekly routine. Fill only what you use; empty folders cost nothing.

## Layout

```
CLAUDE.md       How Claude works here and how the vault is organised
Person.md       Who you are as a developer, and your failure modes
00 Now/         Priorities, this week, open decisions, risks
01 Projects/    Projects.md (the index), one folder per project, _Template/
02 Knowledge/   Rules and lessons by technology; they name no project
03 Snippets/    Reusable code and one-liners
04 Learning/    Courses and books, with takeaways and where you applied them
05 Skills/      setup-vault, new-project, capture-rule
99 Archive/     Stopped projects
```
