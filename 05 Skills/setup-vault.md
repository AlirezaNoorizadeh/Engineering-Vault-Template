# Skill: Setup Vault

First-time setup. Turn this raw template into one developer's vault by interviewing them, filling every
placeholder, and creating their Knowledge topics.

## When to Use

- The user just copied the template and asks to set it up.
- `Person.md` still contains `{{` placeholders.

If `Person.md` has no placeholders, the vault is already set up. Say so, and ask before changing anything.

## Rules for This Skill

- **Don't fabricate.** A thin answer makes a thin section. Never pad with assumptions.
- **Use their words,** not a polished version.
- **One question at a time,** using AskUserQuestion when there are clear choices. Skip what is already known.
- **"Not sure yet" is an answer.** Write `_Not decided yet._`, and move on.

## Before Asking Anything

Find the vault's absolute path, and read the current date. You will need the path when creating projects, and
it is read from the disk each time rather than stored.

## Interview

### 1. The Vault

- **Name:** `{{VAULT_NAME}}`. Suggest the folder's name.
- **Conversation language:** `{{CONVERSATION_LANGUAGE}}`. Offer "whichever I use" as a choice.

### 2. The Developer

- **Core stack:** `{{CORE_STACK}}`. What do they work in every day?
- **Expanding into:** `{{EXPANDING_INTO}}`.
- **Ops:** `{{OPS}}`. Servers, containers, CI, or none.
- **How they work:** `{{HOW_I_WORK}}`. Full-time or part-time, own products or client work, what they care about.

### 3. Failure Modes

`{{FAILURE_MODES}}`. Offer these as a multi-select, and let them add their own:

- **Project-hopping** — switching to another project when a higher one is blocked or boring.
- **Perfectionism** — polishing what does not move the current milestone.
- **Over-researching** — gathering more information instead of deciding.
- **Doing everything myself** — rebuilding what a library, a plugin or a person could give me today.

Write each chosen one as a bullet, with its bold name and one line. If they choose none, write
`_None chosen. Claude flags nothing by name._`

### 4. How Claude Should Talk

- **Style:** `{{COMMUNICATION_STYLE}}`. Offer these, and write the chosen sentence into the rule:
  - **Be blunt and direct.** Point out flaws clearly; disagree when warranted; challenge my assumptions.
  - **Be honest and supportive.** Flag real issues clearly, and explain them with care.
  - **Match my energy.** Be direct when it counts.
- **Anything else Claude should always or never do:** `{{EXTRA_RULES}}`. Each answer becomes one bullet in the same
  format as the other rules. If there is nothing, delete the placeholder line.
- Show the remaining rules in `CLAUDE.md`, including **No commit without my review**, and ask if any should change.

### 5. Knowledge Topics

From their stack, propose a short list of topic folders, such as `CSharp & .NET` or `React`, and let them edit it.
Never use `#` in a topic name, because it breaks wiki-links. Do not start one with `.`, because many tools hide it.

For each topic create `02 Knowledge/<Topic>/(C) <Topic> — Index.md`:

```markdown
# <Topic> — Index

**Scope:** <one line>

_No rules yet._
```

and add a row to `02 Knowledge/(C) Knowledge — Index.md`:

```markdown
| [[(C) <Topic> — Index\|<Topic>]] | 0 |
```

Do not write any rules now. They come from real work.

### 6. Current Work

`{{PRIORITIES}}`. Ask what they are working on, in priority order, and write a numbered list. The first item is
the current focus. If there is nothing yet, write `_Nothing yet._`

For each project they want to set up now, run [[new-project]]. Offer this; do not push. One real project is enough to start.

### 7. Git

Ask whether to put the vault under git. If yes, run `git init` and show the status. Recommend a private remote,
because the vault describes their work, and only create one if they ask.

Do not commit until they have reviewed the result and approved.

## Finish

1. Show `Person.md`, the changed parts of `CLAUDE.md`, and `00 Now/Priorities.md`. Change what they flag.
2. Replace the top of `README.md`, down to the end of **Set It Up**, with the vault's name and one line about it.
3. In `CLAUDE.md`, delete the `Not set up yet?` note.
4. Check that nothing is left:

   ```bash
   grep -l "{{" CLAUDE.md Person.md "00 Now"/*.md
   ```

   This must print nothing. `01 Projects/_Template/` keeps its placeholders on purpose, as does this skill.
5. Tell them how to use it from here: `new-project` to start a project, the end-of-session list to grow the vault,
   and `STATE.md` to continue later. Keep this skill: it does nothing on a vault that is already set up.
