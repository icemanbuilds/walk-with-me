# Classifier: which folder a note goes in

All vault content is written inside the one `WalkOS` root (see [vault-layout](vault-layout.md)): nothing in its parent folder, the Drive root, a loose Notion page or a code repo. This file decides where inside it each piece goes. Run it before every write: at milestones, on wrap and auto-wrap, on "save this", at inbox review, and when filing a pasted summary. If two roots turn up, ask which one and write nothing until the user answers; never create a second. Do not create folders unless the user asks; the rule for a new one goes in "My overrides" in `walk.md`. For an unclear case, see [classifier-example](classifier-example.md).

## Folders
| folder | what belongs here | what does not |
|---|---|---|
| root files | `walk.md` (pointer and overrides), `Progress.md` (topics, attempts, gaps, streak), `Changelog.md` (one line per change), `CLAUDE.md`, `AGENTS.md` | any note; these files are never created a second time |
| `sources/` | one note per paper, repo or named topic the user studies: problem, key idea, why it works, assumptions, where it breaks, verified facts with where they came from | ideas that show up in two or more sources (concepts), anything not yet checked (inbox), what happened in a session (sessions) |
| `concepts/` | one note per idea, method or first principle that holds across two or more sources, or that the user wants to keep as a general idea | facts about one source only, unchecked claims, learning-method research from Dream |
| `sessions/` | one log per walk session: the 6-line wrap, then the attempts table | new knowledge (it goes to a source or concept note and the session links to it), scores or streak totals (Progress) |
| `inbox/` | claims not yet checked against a source (`status: pending`), and notes the decision order could not place (`status: unsorted`) | anything already verified and placed |
| `dream/` | Dream proposals and the research notes behind them | study notes, even when they are about learning methods the user is studying as a topic |
| `versions/` | exact copies of a file made before a self-edit or a move | anything else; these files are never edited |

## Decision order (first match wins)
Ask these in order and stop at the first yes.
1. Is it an exact copy of a file, made before editing or moving it? `versions/`
2. Was it produced by Dream mode (a proposal, or research for one)? `dream/`
3. Is it a score, gap, attempt or streak value? Not a note: a row in `Progress.md`.
4. Is it a record that a file changed? Not a note: a line in `Changelog.md`.
5. Is it the record of one walk session (what was asked, how it went)? `sessions/`
6. Does it contain a claim not yet checked against the source or confirmed by the user? `inbox/`, `status: pending`
7. Is it about one specific paper, repo or named topic? `sources/`, in that source's note
8. Is it an idea that holds across two or more sources, or a general principle? `concepts/`
9. Nothing matched? `inbox/`, `status: unsorted`

## Tie-breaks
- **Split mixed notes.** If one piece holds two kinds of content (a session record plus a new fact, or a checked fact plus an unchecked one), split it into one note per kind and link them. Never file a mixed note whole.
- **Source or concept.** If the idea only makes sense with one source, it goes in that source's note. Once it shows up in a second source, give it a concept note and link both sources to it. If you are still unsure, choose `sources/`, because it keeps the idea next to its evidence.
- **Add to an existing note before making a new one.** If a source or concept note for the same thing exists, add a section to it. Make a new note only when none fits.
- **Session or knowledge.** A session note says what happened. What was learned goes to a source or concept note, and the session links to it.
- **Still tied after these rules.** Put it in `inbox/` with `status: unsorted` and write the two candidate folders in the note, so the review step is a quick choice.

## Inbox review
At the start of a session, review only open inbox items; load these rules when checking or filing them:
- `pending` items: check each against the source, or ask the user in one question. Verified content goes into the right source or concept note. Wrong claims are marked wrong. Then set the inbox note to `status: done` with a link to where its content went. Items you cannot check yet stay pending.
- `unsorted` items: suggest one folder in one sentence, naming the rule that fits. On the user's yes, file it and set the inbox note to `status: done` with a link. On no, leave it.
- Never delete an inbox note. Done items are skipped in later reviews.
- If an item has stayed open for 3 sessions, mention it at wrap in one sentence.

## Naming
- Lowercase, words joined by hyphens, plain letters and digits, `.md`. No spaces.
- `sources/`: `paper-<short-title>.md`, `repo-<name>.md` or `topic-<name>.md`.
- `concepts/`: `<idea-name>.md`, for example `softmax-saturation.md`.
- `sessions/`: `YYYY-MM-DD_HHMM_<mode>.md`.
- `inbox/`: `YYYY-MM-DD_<short-slug>.md`.
- `dream/`: `YYYY-MM-DD_proposal.md`.
- `versions/`: `<original-name>_YYYY-MM-DD_HHMM.md`.
- Names must be unique across the whole root, because links use the name alone. Check before creating. If a name exists, add `-2`, `-3`. Never overwrite a dated file.
- One exception: each folder has a `README.md`. Link to those with the folder path, `[[sources/README|sources]]`, never as `[[README]]`.

## Header fields
Every note starts with this header (Obsidian shows it as properties). Files in `versions/` are exact copies and keep whatever header the original had. The root files keep their own layout.

```
---
type: source | concept | session | inbox | dream
source: where the content came from
date: YYYY-MM-DD
links: ["[[Progress]]", "[[paper-example]]"]
status: pending | unsorted | done
---
```

- `type`: the folder's kind, singular.
- `source`: for a source note, the paper's citation or the repo's URL. For any other note, a link to the source note or notes it draws on. Use `user` for something the user said, `dream` for Dream research, `none` if there is no source.
- `date`: the date the note was created. Later edits do not change it.
- `links`: every note this one links to, as quoted wikilinks. Same list as the links in the body.
- `status`: inbox notes only.

## Backlinks
Link only when a reader would want to follow the link. Every link must point to a note that exists: create the note first, or write the name as plain text.

| from | must link to |
|---|---|
| session note | its source note, every concept note it touched, `[[Progress]]` |
| source note | the concept notes it relies on; a "Sessions:" line that gets a link to each session note at the first milestone save, then kept current |
| concept note | every source note it appears in; a user-confirmed general idea with no source uses `source: user` and links to its session instead |
| inbox note | the source or concept note it would update, if known; when done, the note its content went to |
| Dream proposal | each file it would change, the session notes used as evidence, `[[Changelog]]` |
| `Progress.md` | each source note, in the topic column of the topics table |
| `Changelog.md` line | the file changed; for a self-edit, move or undo, also its backup in `versions/`. Routine milestone and wrap lines and new files have no backup and write `none` in that column |

Content notes never link to `versions/` files; only Changelog does. Verified notes do not link to the inbox.

**Link form by store.**
- Obsidian or a folder on disk: `[[note-name]]`, without `.md` or a folder path, or `[[note-name|label]]`.
- Notion: a page link or page mention to the other note's page. If the connector cannot make page links, write the note's name as plain text and tell the user once that those links will not be clickable.
- Drive: if the Drive folder is opened in Obsidian (synced), use wikilinks. Otherwise use the other file's link if the connector returns one, or else the note's name as plain text.

**Plain-text links.** Plain-text names are not real links: they cannot be clicked and give no backlinks. If a store can only do plain text, tell the user once at the start that links will not work there and that an Obsidian vault (or a synced folder opened in Obsidian) gives working links. Keep writing the `links` header field in full anyway, so the links can be restored later. Everything else in this file still applies.

## Pasted summaries
When the user chooses a store, a pasted summary may have labels such as `[source: paper-x]`, `[concept: idea-name]` or `[inbox]`. File each item by its label after checking it against the decision order; the rules win over the label. Unlabeled items go through the decision order as usual. The summary itself becomes a session note.

## Changing the scheme
- Dream may propose moving a note to another folder, splitting a mixed note, renaming a note, or a new classifier rule (see [dream-mode](dream-mode.md)). Each one needs the user's yes to that specific change.
- A move or rename: back up the note to `versions/`, then write it at its new place under a name used nowhere else in the root (follow the new folder's naming pattern; if that gives the old name, add `-2`). Then replace the old file's content with one line, `Moved to [[new-name]] on YYYY-MM-DD`, so old links still lead somewhere and the stub never links to itself. Never delete the old file. Log it in Changelog.
- A new rule or folder goes in the "My overrides" section of `walk.md`, saying where it sits in the decision order. Overrides can add folders and rules but cannot remove the single root, the inbox rule, the header fields, unique names, or the required links in the backlinks table.
