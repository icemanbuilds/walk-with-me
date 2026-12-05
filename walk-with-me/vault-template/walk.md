# Walk with Me

This folder is the Walk with Me vault, WalkOS. It is the one root folder: everything the skill writes goes inside it, with a separate consent-only exception for harness memory at setup and wrap. The rules are not in this file: they live in the installed walk-with-me skill (`SKILL.md` and its `references/`). This file only holds your own overrides.

If the walk-with-me skill is not installed in the tool you are using, install it, or paste the standalone tutor prompt from the skill's `references/no-file-mode.md` at the start of the chat.

Precedence: the skill's golden principles, then the overrides below, then the rest of the skill.

Folders (the skill's `references/classifier.md` decides which one each note goes in):
- [[sources/README|sources]]: one note per paper, repo or topic
- [[concepts/README|concepts]]: ideas that hold across two or more sources
- [[sessions/README|sessions]]: one log per walk session
- [[inbox/README|inbox]]: unchecked claims and notes not yet sorted
- [[dream/README|dream]]: Dream proposals
- [[versions/README|versions]]: backups

Root files: [[Progress]], [[Changelog]].

Dream mode may propose changes to the "My overrides" section, or moving a note to another folder, and applies one only after you say yes. It backs up the file to versions first and logs the change in [[Changelog]].

## My overrides
The AI records your approved rules here, one per line. A new folder needs a rule here that says what goes in it and where it sits in the classifier's decision order. Leave empty to use the skill as is.
