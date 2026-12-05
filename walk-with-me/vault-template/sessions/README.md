# Sessions
One log per walk session: `YYYY-MM-DD_HHMM_<mode>.md`. Each starts with the header, then the 6-line wrap (date and source, understood, gaps, score, pending, next), then an attempts table.

Header:
```
---
type: session
source: "[[paper-example]]"
date: YYYY-MM-DD
links: ["[[paper-example]]", "[[idea-name]]", "[[Progress]]"]
---
```

A session note links to its source note, every concept note it touched, and [[Progress]]. New knowledge goes in those notes, not here. See [[walk]].
