<!-- The new-project skill adds rows here. -->

# Projects

| Project | What | Stack | Code | Vault | Vault kind | Track |
|---|---|---|---|---|---|---|

**Vault kind:** *Full* means the documentation lives in `01 Projects/<Name>/`, and the code repository has a
pointer `CLAUDE.md` that sends a session there. *Pointer only* means the documentation lives in the code
repository, and `01 Projects/<Name>/CLAUDE.md` sends a session there. *Own repo* is a full vault that is
also its own git repository, so it can be shared with a team: the vault's `.gitignore` excludes the folder,
and its history lives in that repository. Each person keeps their state and build log in `00 Team/<Name>/`,
and the machine-specific facts in an uncommitted `CLAUDE.local.md` — see [[share-project]].

Moving a project folder means updating its pointer too.
