# Knowledge — Index

The rules do not live here. Each project keeps the rules it uses in its own `10 Knowledge/`, so a project
folder can be shared on its own. A rule that two projects use exists as two identical copies.

This note is the registry: one row per rule, the projects that hold a copy. It is how you find a rule to
copy into a new project, and every copy to change when a rule changes. Use the [[capture-rule]] skill to
add or change one.

**Copies stay identical.** A rule is written in general form; what is true in one project goes in that
project's `10 Knowledge/(C) <Project> — Knowledge Used.md`, never in the rule. Find copies that have drifted
apart (Git Bash, from the vault root; no output means none):

```bash
find "01 Projects" "99 Archive" -path "*/10 Knowledge/*" -name "*.md" ! -name "*Knowledge Used.md" -exec md5sum {} +   | awk '{h=$1; $1=""; f=$0; sub(/.*\//,"",f); if (f in s && s[f]!=h) print "differs: " f; s[f]=h}'
```

A shared project (see [[share-project]]) is edited by other people too: run the drift check after pulling it.

0 rules.

| Rule | Topic | Copies in |
|---|---|---|
