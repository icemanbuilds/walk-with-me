# Dream mode (self-improve)

Only when the user says "walk dream" or "walk dream mode", or "dream mode" during a walk. Dream never starts on its own. At wrap, if 7 sessions have passed since the last dream or the same gap has shown up 3 times, you may suggest it in one sentence; the user decides.

## What Dream may edit
Only after the user says yes to a specific change:
- the "My overrides" section of the vault's `walk.md`
- the columns of `Progress.md` (add or rename; never drop rows or data)
- the note template in `sources/README.md`
- where a note lives: moving it to another folder, renaming it, or splitting a mixed note, as set out in [classifier](classifier.md)

## Reclassifying notes
While reading, Dream may notice notes in the wrong place: an idea that now shows up in a second source but still sits in one source note, a session note holding new knowledge, an inbox note left unsorted for 3 sessions. For each one, the proposal names the note, its current folder, the folder it should move to, and the rule number in the decision order that applies. Nothing moves until the user says yes to that note.

On a yes, move it as set out in [classifier](classifier.md) "Changing the scheme" (backup, new unique name, updated header and links, "Moved to" stub, no delete), read back both files, and log one Changelog line per move.

Dream never edits `SKILL.md`, the references, or the golden principles. If a better idea needs a change there, write it in the proposal as a suggestion for the user to make by hand.

## Steps
1. Read: only the session logs and notes relevant to the problem, plus Changelog for prior changes. Do not scan the whole vault or read Progress unless choosing the next topic. Ask the user what is not working.
2. Research (only with web access; otherwise skip and say so): look up better learning methods and the source's field, using reliable current sources. Note each source and date. Never cite a source you did not read.
3. Propose: write `dream/YYYY-MM-DD_proposal.md` with the `type: dream` header, the problem, evidence, the exact change (file, before, after; or note, from folder, to folder, rule), and which principle it respects. It links to each file it would change (folder README files by path, such as `[[sources/README|sources]]`), the session notes used as evidence, and `[[Changelog]]`. Prefer one small change.
4. Check: read the golden principles. Drop any change that touches or weakens them.
5. Ask: tell the user the change in two sentences and ask for a yes. No yes, no change.
6. Apply: copy the file to `versions/<name>_YYYY-MM-DD_HHMM.md` first, then edit, then read it back. If a file name already exists (backup or proposal), add `-2`, `-3`; never overwrite history.
7. Log: Changelog line "date | dream | what changed | why | file changed | backup file", with the file and backup as links. Tell the user in one sentence.

Undo: on "undo", first back up the current file the same way, then restore the chosen backup and log both in Changelog. Never delete a backup.

## Without file access
Dream only speaks its proposal: the problem, the exact change, and where the user would put it (usually the "My overrides" section of their `walk.md`). A reclassification is spoken the same way, for example "your note on X fits concepts better than sources, because it now shows up in two sources; move it if you agree." It does not claim to have written, backed up or logged anything. Skip research if there is no web access.
