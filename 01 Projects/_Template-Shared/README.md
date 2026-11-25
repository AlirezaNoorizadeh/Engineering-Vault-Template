# {{NAME}} Vault

The team's documentation for {{NAME}}: decisions, findings, engineering rules, and each person's state and
build log. The code lives in its own repository, not here. Start with `CLAUDE.md`.

## Setup, once per machine

1. **Clone** it where you keep notes. If that place is inside another git repository (your own vault),
   add this folder to that repository's `.gitignore`, so the notes are not tracked twice.
   ```
   git clone {{REMOTE}} {{NAME}}
   ```
2. **Say who you are.** Copy `CLAUDE.local.example.md` to `CLAUDE.local.md` and fill it in: your name, where
   your code clones are, your parent vault if you have one. It is not committed.
3. **Turn on the guard:** `git config core.hooksPath .githooks`. It refuses a commit that changes another
   person's folder under `00 Team/`.
4. **Make your folder:** `00 Team/<YourName>/STATE.md`, with the same name as the `Owner:` line.

## Every session

- Start: `git pull --rebase`.
- Write your state and build logs only in `00 Team/<YourName>/`. Shared knowledge (rules, ADRs, findings,
  checklists) is edited by anyone, in place.
- End: commit only your own changes, `git pull --rebase`, `git push`.

The full rules, including what to do when you did part of someone else's task, are in `CLAUDE.md` →
«Shared Vault — Who Writes Where».
