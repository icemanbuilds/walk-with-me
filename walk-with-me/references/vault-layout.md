# The WalkOS vault

The vault is one root folder named `WalkOS`. Everything the skill writes goes inside it, in the subfolder that [classifier](classifier.md) picks. Nothing is written outside it.

## Finding it
1. A path the user gives.
2. The current folder, only if it is not a code repo and holds both `walk.md` and `Progress.md`.
3. A `WalkOS` folder or page the user points to through a connector.

If none is found, ask once: copy `vault-template/` (from the installed skill) to a place the user picks and name it `WalkOS`, or continue in [no-file mode](no-file-mode.md). A code repo is never the vault, even if it holds those two files. If two `WalkOS` roots turn up, ask which one to use; never make a second one.

## Layout
```
WalkOS/
  walk.md         pointer to this skill, plus the user's overrides
  CLAUDE.md       one-line pointer to walk.md for coding agents
  AGENTS.md       same, for other agents
  Progress.md     topics, attempts, gaps, streak (with last_session)
  Changelog.md    one line per change
  sources/        one note per paper, repo or named topic
  concepts/       ideas that hold across two or more sources
  sessions/       one log per walk session
  inbox/          unchecked claims (pending) and unplaced notes (unsorted)
  dream/          Dream proposals and their research
  versions/       exact copies made before a self-edit or move
```

Folder rules, naming, headers and backlinks are in [classifier](classifier.md). Log walk sessions only, not unrelated chats.

## Saving
- "Save this" is classified and saved at once; everything else at wrap.
- Read every write back. If the read-back fails, treat it as not saved and switch to no-file mode for the rest of the session.

## Stores
The same one-root layout applies everywhere. Link form per store is in [classifier](classifier.md) "Backlinks".
- **Folder on disk** (an Obsidian vault, a synced folder, a coding agent's working folder): works fully, and Obsidian shows backlinks on its own.
- **Drive**: one folder named `WalkOS` with the subfolders above. Nothing goes in the Drive root or other folders.
- **Notion**: one top-level page named `WalkOS`, one child page per folder, each note a child page of its folder page. Notion imports may not keep `[[wikilinks]]`.
- **Connector check.** The skill defines no mapping from these paths to page or file IDs. Use a connector only if it shows the `WalkOS` root with the same names and can create, edit and read back notes in its subfolders. Many connectors are read-only, or can only edit files they created. Anything else, or if unsure: no-file mode and the paste-back flow.
