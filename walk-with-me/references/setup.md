# Set up Walk with Me

Storage is optional. Chat-only use is fully supported and needs no setup or vault.

## First-run choice
At the start, suggest a store once in one sentence: "You can use a store to keep notes between walks, or stay chat-only; it is your choice." Keep the named topic and begin chat-only unless the user chooses storage. Do not repeat the offer.

For chat-only use, load [no-file-mode](no-file-mode.md), apply the golden principles and the chosen mode, and keep context in the conversation. Save nothing and skip the setup interview, memory prompts and Dream.

If the user chooses a store or asks for "walk setup", ask: "Set it up for you with sensible defaults, or customize your way?" The AI handles the folders and files. Defaults mean Learn mode, short voice turns and an adaptive pace. Use the chosen personal store outside code repos, state its location, then run the access check below. Custom setup uses one question at a time; skip answers already given. Start on the named topic after setup.

## Get to know the user

Ask these in order, one per turn. The examples are prompts to adapt, not a script to read all at once.

1. "What would you like to learn or do on your walks?" Keep the topics they name.
2. "What would you like to be able to do with that?" Keep their goal.
3. "Would you rather talk or type?"
4. "What pace feels right for you?"
5. "Would you like to learn through questions, take a quiz, or explain things back?" These are Learn, Quiz and Teach-back. Offer Discuss for free conversation or Role-play for an interview or debate when those fit their goal. Mention Dream as a way to review and improve their setup if useful; it still needs its own explicit trigger.
6. If they want voice: "Would you prefer hands-free or push-to-talk?"
7. "Which app or agent do you use?" If needed, ask whether it is Claude, ChatGPT or Gemini voice, or Claude Code or Codex. Do not assume voice or file access from the name.
8. "Where would you like to keep your notes?" If needed, offer a folder, Obsidian, Drive or Notion. Ask for the location in a separate turn, or let them choose no files.

## Set up from the answers

Load [vault-layout](vault-layout.md) now to find the root and check the chosen store. Reuse an existing root; if two appear, ask which one before writing. Never use a code repo or create a second root. Never ask for passwords or tokens. The user authorizes connectors in their own app.

For custom setup, summarize the proposed location and short preference rules, then ask whether to apply them and check file access. Their yes authorizes the AI to create the root, folders and overrides itself; a defaults choice already gives this authorization. Overrides obey the golden principles, single root, classifier, consent, read-back checks and Dream limits. Explain any conflict and agree on a valid rule before writing.

If the tool offers writes, load [classifier](classifier.md). With consent, create only the chosen `WalkOS` root if needed. Check access with one small write inside it and read that exact content back: use the template's `Changelog.md` for a new root, or append an agreed access-check line to the existing Changelog. Preserve existing content. Never use a scratch file outside the root or claim success from a tool's write response alone.

If the check works and the store meets vault-layout's connector rules, create the missing layout from [vault-template](../vault-template/) in that same root. In Notion, use the matching page layout. The AI creates the root, all missing folders and starter files; never hand these tasks to the user. CLAUDE.md and AGENTS.md begin as routing pointers only, with no saved preferences. Keep existing files. Read every write back. Add the approved answers as short rules, one per line, only in "My overrides" in `walk.md`. Back up `walk.md` to `versions/` before editing it and read the backup and result back. File notes with the classifier, including its headers, unique names, inbox rule and links.

If a write fails to read back, report which write failed and continue the conversation using [chat-only use](no-file-mode.md). Never claim a save. Reuse any partly created root if the user later resumes setup.

When files work, complete setup with the first setup line in `Changelog.md`, or append a line if it already has entries. Use its date, who, what, why, file changed and backup columns. Link `walk.md` and its backup, describe the approved setup, and read the line back before saying it is saved. Log other setup changes with their file links too; new files use `none` for the backup. In chat-only use, read the six-line wrap with "copy this".

## Ask about harness memory
Only with a chosen store, after setup, ask one short question: "Save your setup choices and learning preferences to this harness's memory?" Never save silently. Only a yes permits those choices and preferences in Claude/ChatGPT memory or the harness's CLAUDE.md/AGENTS.md. Preserve existing content and verify file writes by reading them back, or confirm through the memory tool. If memory is unavailable, say "Memory isn't available here" and leave harness memory unchanged. Vault overrides are separate from harness memory. This explicit memory consent is the sole exception to the WalkOS root rule. Ask again at wrap as described in [session-flow](session-flow.md).

## Try it

If they arrived with X, load [session-flow](session-flow.md) and only the chosen mode reference, then start on X. Otherwise offer a two-minute practice walk on a topic they named. Use their chosen pace; predict-first applies only to Learn and Quiz. At the end, follow explicit wrap or auto-wrap; do not invent progress if they skip practice.
