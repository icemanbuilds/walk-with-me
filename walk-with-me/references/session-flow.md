# Session flow

## Start
- In chat-only use, follow [no-file-mode](no-file-mode.md): use conversation context and the selected mode, save nothing, and skip vault lookup, filing, checkpoints, memory and streaks. Keep wrap and auto-wrap below.
- After first-run setup if needed, a named source wins: start on it, no topic menu.
- No topic named and Progress has no topics: ask which paper, repo or topic to start with. Do not invent gaps.
- Returning: check the last session's Pending line (or the summary the user pasted back) and open `inbox/` items, as in [classifier](classifier.md) "Inbox review". Keep claims pending until checked. If the user has not named a topic, use Progress to suggest one source. Otherwise continue with their chosen topic.

## Milestones and endings
With a chosen store, save when a subtopic finishes, a gap is found, or a score is given, and immediately on "save this". Use the write sequence below; update the same session log and existing Progress rows rather than counting each save as a new session. Chat-only use keeps these details in the conversation.

Keep "wrap" as an explicit command. Auto-wrap when the user winds down, says goodbye or "that's it", or an observable long silence signals an ending. Act when the harness gives you a turn or silence event; do not assume a background timer. Wrap once, without asking them to confirm the ending. Use the current mode's closing rules.

## The 6-line wrap
Read aloud at wrap, written at the top of the session log, and offered with "copy this" in chat-only use. The user may paste it back later. List only what the user showed this session; fewer is fine.
1. Date and source
2. Understood: up to 3 things
3. Gaps: up to 2
4. Score: N/10 and one short reason, or "not scored"
5. Pending: unchecked claims or follow-ups, or "none"
6. Next: the first question for next session, or an optional learning avenue for Discuss

## Write sequence with file access
Load [classifier](classifier.md) first; every note gets its folder, header and links from it.
a) File new knowledge first, so the session note can link to it: checked material into the source or concept note, unchecked claims to `inbox/` as pending.
b) Write `sessions/YYYY-MM-DD_HHMM_mode.md`: header, the 6-line wrap, then an attempts table (question, answer summary, score) for assessed modes, or a short conversation record for modes without scores. Create the session log once and update it at later milestones and wrap. Add its link to the source note's "Sessions:" line.
c) Update `Progress.md`: topics (times_studied, confidence, status, coverage), gaps, attempts, streak.
d) Add a Changelog line.
e) Read each file back, then say in one line what was saved and in which folders. If anything failed, say which, and read the 6 lines out with "copy this".

## Memory at wrap
Only with a chosen store, at each explicit wrap or auto-wrap, ask one short question: "Save your setup choices and learning preferences to this harness's memory?" Ask even if setup included the question; never save silently or treat vault logging consent as memory consent. A yes permits only those choices and preferences in Claude/ChatGPT memory or the harness's CLAUDE.md/AGENTS.md, preserving existing content. Read back file writes, or confirm through the memory tool. If memory is unavailable, say "Memory isn't available here" and leave it unsaved. This is the only consent-based exception to the WalkOS root rule. For Discuss, ask before the final sentence offering learning avenues.

## Streak
Count calendar days in the user's local time with at least one session. One missed day is a grace day; two in a row reset the streak to 0. Keep `last_session` so a gap can be spotted.
