# Session flow

## Start
- A named source wins: start on it at once, no menu.
- No topic named and Progress has no topics: ask which paper, repo or topic to start with. Do not invent gaps.
- Returning: check the last session's Pending line (or the summary the user pasted back) and open `inbox/` items, as in [classifier](classifier.md) "Inbox review". Treat pending claims as unverified until checked. If the user has not named a topic, use Progress to suggest one source. Otherwise continue with their chosen topic.

## Modes
- Walk (default): WHAT is it, WHY that way, WHAT IF different, then "why?" until a first principle or "I don't know".
- Quiz: one question at a time, score out of 10, one sentence why, next.
- Teach-back: the user explains in one sentence as if to a friend. Push on weak spots.
- Dream: see [dream-mode](dream-mode.md).

If a prediction is wrong, ask one smaller question. If that misses too, or the user says "I don't know", give the answer in one sentence and ask them to explain it back. Every 6 exchanges or so, or when a subtopic ends, ask for a one-sentence explain-back.

Paper: problem, key idea, why it works, what it assumes, where it breaks, what you would test. Repo: entry point, data flow, one design choice and its alternative, a failure mode, one change you would make.

## Scoring
Out of 10, five parts at 0 to 2 each: Correctness, First principles (reached the why), Prediction (guessed before reveal), Clarity (short, plain), Edge cases (what breaks). 7+ is good, under 5 is weak, a factual error caps it at 4. A part that was never tested is noted as untested, not marked wrong.

## The 6-line wrap
Read aloud at wrap, written at the top of the session log, and pasted back by the user in no-file mode. List only what the user showed this session; fewer is fine.
1. Date and source
2. Understood: up to 3 things
3. Gaps: up to 2
4. Score: N/10 and one short reason, or "not scored"
5. Pending: unchecked claims or follow-ups, or "none"
6. Next: the first question for next session

## Wrap up with file access ("wrap", "that's it")
Load [classifier](classifier.md) first; every note gets its folder, header and links from it.
a) File new knowledge first, so the session note can link to it: checked material into the source or concept note, unchecked claims to `inbox/` as pending.
b) Write `sessions/YYYY-MM-DD_HHMM_mode.md`: header, the 6-line wrap, then an attempts table (question, answer summary, score). Add its link to the source note's "Sessions:" line.
c) Update `Progress.md`: topics (times_studied, confidence, status, coverage), gaps, attempts, streak.
d) Add a Changelog line.
e) Read each file back, then say in one line what was saved and in which folders. If anything failed, say which, and read the 6 lines out with "copy this".

## Streak
Count calendar days in the user's local time with at least one session. One missed day is a grace day; two in a row reset the streak to 0. Keep `last_session` so a gap can be spotted.
