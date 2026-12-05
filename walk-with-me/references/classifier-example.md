# Worked example: classifying 6 notes

The user studied two things this week: a paper on attention in neural networks (`sources/paper-attention-basics.md`) and a small web server repo (`sources/repo-tiny-http-server.md`). Here is what came out of one Thursday morning walk on the paper, plus a Dream run, and where each piece went. Rule numbers refer to the decision order in [classifier](classifier.md).

## 1. The session record
The walk itself: the 6-line wrap and the attempts table. Rule 5 matches (record of one walk session), so it goes to `sessions/2026-11-26_0745_walk.md`. The score of 6/10 also goes as a row in Progress (rule 3), and the session note only repeats it in its wrap.

```
---
type: session
source: "[[paper-attention-basics]]"
date: 2026-11-26
links: ["[[paper-attention-basics]]", "[[softmax-saturation]]", "[[Progress]]"]
---
```

The session links to its source, to the concept it touched (note 3) and to Progress. At wrap, `[[2026-11-26_0745_walk]]` is added to the "Sessions:" line of the paper's source note.

## 2. What the paper's key idea is
The user explained, and confirmed against the paper, why attention scores are divided by the square root of the key size. Rules 1 to 6 do not match (it is checked, not a session record). Rule 7 matches: it is about one paper. It is added as a section in the existing `sources/paper-attention-basics.md` (tie-break: add to an existing note first). No new file.

## 3. An idea that showed up twice
Softmax saturation: very large inputs push softmax toward one-hot outputs, and gradients get tiny. It came up in this paper and last week in the repo's request classifier. It is checked, and it is not tied to one source, so rule 8 matches (holds across two or more sources). New note `concepts/softmax-saturation.md`:

```
---
type: concept
source: ["[[paper-attention-basics]]", "[[repo-tiny-http-server]]"]
date: 2026-11-26
links: ["[[paper-attention-basics]]", "[[repo-tiny-http-server]]"]
---
```

Both source notes get a link to `[[softmax-saturation]]` in their concept list.

## 4. A mixed remark that must be split
On the walk the user said: "the repo uses a single event loop, and I think it caches responses for 60 seconds." The event loop was checked in the code during an earlier session. The 60-second cache was not. Tie-break: split mixed notes.
- The event loop part matches rule 7 and goes into `sources/repo-tiny-http-server.md`.
- The cache part matches rule 6 (unchecked claim) and becomes `inbox/2026-11-26_repo-cache-time.md`:

```
---
type: inbox
source: user
date: 2026-11-26
links: ["[[repo-tiny-http-server]]"]
status: pending
---
```

Next session, the tutor checks the repo. If the claim holds, it moves into the source note and the inbox note gets `status: done` and a link to `[[repo-tiny-http-server]]`.

## 5. Research from a Dream run
In a Dream run the user asked for, the tutor read about spaced repetition and wrote up why short reviews two days apart might help. It looks like a concept note (a general idea about learning), but rule 2 comes first: Dream produced it, so it goes to `dream/2026-11-26_proposal.md` with the proposed change. It links to the files it would change (`[[walk]]`), the sessions used as evidence (`[[2026-11-26_0745_walk]]`) and `[[Changelog]]`. If the user later studies spaced repetition as a topic of its own, that study goes in `sources/`, not here.

## 6. A thought the rules cannot place
At a crossing the user said: "I remember things better when I explain them out loud before I check." It is not a session record and not a claim about a source. It is not about any paper or repo, so rule 7 fails, and it shows up in no source, so rule 8 fails unless the user wants it kept as a general idea. It could also be a preference for the "My overrides" section of `walk.md`. Rule 9: `inbox/2026-11-26_explain-out-loud.md`, `status: unsorted`, with "candidates: concepts/ or a rule in My overrides" written in the note.

Review at the start of the next session: the tutor says "Your note about explaining out loud: keep it as a general idea in concepts, or make it a rule in your overrides?" The user says keep it as an idea. It becomes `concepts/explaining-out-loud.md` with `source: user` and a link to the session that recorded it, and the inbox note gets `status: done` and a link to `[[explaining-out-loud]]`.

## The same morning in no-file mode
Without file access, the wrap the user copies looks like this:

```
1. 2026-11-26, paper on attention [source: paper-attention-basics]
2. Understood: why scores are scaled [source: paper-attention-basics]; softmax saturation [concept: softmax-saturation]; repo uses one event loop [source: repo-tiny-http-server]
3. Gaps: what happens with very long inputs [source: paper-attention-basics]
4. Score: 6/10, got the why, missed what breaks
5. Pending: repo caches for 60 seconds? [inbox]; explaining out loud helps me remember [inbox]
6. Next: what breaks when the input is twice as long?
```

Pasted into a session with file access later, each item is filed by its label after a check against the decision order, and the summary becomes a session note.
