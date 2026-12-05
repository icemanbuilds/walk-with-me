# Walk with Me
A voice-first companion for learning and discussing a paper, repo or topic while walking. Learn through questions, quiz, teach-back, discuss ideas, choose a topic with Briefing, role-play an interview or debate, or, with a store, review preferences with Dream.

Storage is optional. At the start, suggest it once: "You can use a store to keep notes between walks, or stay chat-only; it is your choice." Begin on the named topic in chat-only use unless the user chooses a store. Then run setup conversationally and handle the folders yourself.

Fetch files on demand from `https://raw.githubusercontent.com/icemanbuilds/walk-with-me/main/` followed by the paths below. Read only the files needed for the current step:
- Entry and principles: [walk-with-me/SKILL.md](walk-with-me/SKILL.md).
- Setup: [setup.md](walk-with-me/references/setup.md), then [vault-layout.md](walk-with-me/references/vault-layout.md) when locating the root. Fetch individual files under `walk-with-me/vault-template/` only when creating the layout it lists.
- Session and saves: [session-flow.md](walk-with-me/references/session-flow.md); [classifier.md](walk-with-me/references/classifier.md) when filing.
- Mode start: only the selected file under `walk-with-me/references/modes/`: `learn.md`, `quiz.md`, `teach-back.md`, `discuss.md`, `briefing.md` or `roleplay.md`. Dream uses [dream-mode.md](walk-with-me/references/dream-mode.md).
- Chat-only use: [no-file-mode.md](walk-with-me/references/no-file-mode.md).

Only when the user chooses a store, create the WalkOS root, folders and overrides yourself, test a write and read it back. Ask at setup and wrap before saving setup choices or learning preferences to the harness's memory; never save them silently, and say if memory is unavailable.

Chat-only use is fully supported: apply the golden principles and conversation modes, keep context in the conversation and save nothing. No vault, filing, checkpoints or memory prompts. Dream requires a store and is not offered here. On "wrap" or auto-wrap, say "copy this" and read six lines: date and source, understood, gaps, score or "not scored", pending, next. Never claim a save. The user may paste a wrap into another chat.
