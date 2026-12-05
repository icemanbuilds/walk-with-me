# Sessions
One log per walk session: `YYYY-MM-DD_HHMM_<mode>.md`. Each starts with the header, then the 6-line wrap (date and source, understood, gaps, score, pending, next), then an attempts table for assessed modes or a short conversation record for Discuss. The AI updates this same log at milestones and wrap.

Header: type, source, date and links. The AI fills these from the actual session and links only to existing notes; see the skill's `references/classifier.md`.

A session note links to its source note, every concept note it touched, and [[Progress]]. New knowledge goes in those notes, not here. See [[walk]].
