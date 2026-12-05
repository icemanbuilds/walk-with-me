# Walk with Me

Discuss ideas, learn using the socratic method.  
Go on walks with your AI agents.  
Gain expert level knowledge on any topic.

> "Ideally never absorb information without predicting it first. Then you can update both 1) your knowledge but also 2) your generative model."
> Andrej Karpathy, 2017 ([post](https://x.com/karpathy/status/904807765931024384))

Walk with Me is a voice-first skill for learning while you walk. You talk with an AI about a paper, a repo or a topic, out loud and on your phone. Asking questions and making you predict first is how its learning mode works, which is the default Walk mode. It is one mode, not the whole skill.

In learning mode it asks what the thing is, why it was built that way, and what would happen if you did it another way. Then it keeps asking "why?" until you reach a first principle or say "I don't know". Both count as an ending. It scores you out of 10, and when it can write files it keeps session logs and a streak.

Use it when there is something you keep meaning to understand and you have half an hour with your phone in your pocket.

Learning mode works from that idea. In that mode it will not explain anything until you have guessed. If the guess is wrong, it asks one smaller question. If you miss again, or say "I don't know", it gives the answer in one sentence and asks you to say it back. Karpathy has no connection to this project.

## Built for voice

This is made to be spoken, mostly from a phone while you walk. In learning mode that means short turns, one question at a time, nothing read out as a list. The vault, logs and streak are optional extras for when the app can write files.

Voice apps and tools where you can use it. Facts below come from each vendor's own docs, checked 2026-12-05. Apps change, so check again if something is off.

- **Claude voice mode.** On all plans, in Claude mobile (iOS and Android), Claude Desktop and the web, built to work best on a phone. Hands-free or push-to-talk, and you can switch between text and voice in the same chat with context kept. It can use connected tools such as Google Docs. [Docs](https://support.claude.com/en/articles/11101966-use-voice-mode)
- **ChatGPT Voice.** Works inside a chat on web, iOS and Android, so you can type when you can't speak. The Live option is the current one, and Advanced and Standard voice retire on December 11, 2026. Usage limits depend on your plan. [Docs](https://help.openai.com/en/articles/20001274-chatgpt-voice)
- **Gemini Live.** In the Gemini app on Android phones and tablets. Not in the Gemini web app, and Gems can't be used with Live. I only checked the Android page, so iPhone is unverified. [Docs](https://support.google.com/gemini/answer/15274899?hl=en)
- **Claude Code.** `/voice` turns on dictation: you speak your prompt and it is typed in, hold or tap Space. It needs a Claude.ai login and a local microphone. This is voice in, text out, not a spoken conversation. [Docs](https://code.claude.com/docs/en/voice-dictation)
- **ChatGPT desktop app with Codex.** Voice chat inside Codex tasks, rolling out by account. Codex on iOS can use it after you pair your phone with a desktop host. [Docs](https://learn.chatgpt.com/docs/features/voice)
- **OpenCode.** I found no voice documentation, so voice here is unverified.

The skill folders below load in coding tools. In a voice app, paste the standalone tutor prompt (see "No files?" further down) as your first text message, then switch to voice in the same chat. I have not verified that each app's voice mode follows saved custom instructions, so paste it into the chat itself. Voice apps without file access cannot save, so say "wrap" and copy the six lines it reads out.

## How a session goes

You name something and the tutor starts. Replies run one to three sentences and end in one question, because you are listening, not reading. Nothing is read out as a list or a table. About every six exchanges, or when a subtopic ends, it asks you to explain the idea back in a sentence.

Tutor: What problem is this paper trying to solve, in one sentence?
You: It cuts memory use by compressing the cache while the model runs.
Tutor: Why compress it instead of shrinking the context window?
You: Long tasks still need the early context, just not at full precision.
Tutor: What if you dropped old entries at random instead?
You: You would lose rare facts from early on. Actually, I don't know how it picks what to keep.
Tutor: Here's the answer in one line: it keeps the entries the model has attended to most. Say that back to me in your own words.

(The answer in that sample is made up to show the flow. A real session uses the real paper.)

Say "wrap" or "that's it" to finish. It reads out six lines: date and source, up to three things you understood, up to two gaps, the score with a short reason, anything pending, and the first question for next time. Only things you actually showed in the session go in.

Tutor: Date and source: today, the cache compression paper. Understood: it trades precision for length, the cost is memory, recent entries matter most. Gaps: how it picks what to keep, what breaks on rare facts. Score: five out of ten, right idea, weak on edge cases. Pending: check the attention claim against the paper. Next: what would you drop first, and why?

With file access it then writes the session log, files what you learned, updates your progress and reads each file back before it tells you what was saved. Without file access it says "copy this" and you keep the six lines.

## When it starts

Say "walk with me on" and a topic, for example "walk with me on how TLS works" or "walk with me on the attention paper". The phrases "start a walk", "walk session", "walk quiz" and "walk dream mode" work too. You can also call it by name: `/walk-with-me` in Claude Code, `$walk-with-me` in Codex.

It does not start on "walk with me" alone, and it stays out of the way when you just want help, as in "walk me through this code" or "walk with me through this function". Those get a normal answer.

If it senses you want a deep dive into something, it asks once: "want to walk through this?" It starts only on a yes. Say no and it won't ask again in that conversation.

## Modes

Walk is the default learning (Socratic) mode and runs the loop above. Predict-first applies to it, and the other modes below work differently.

Quiz asks one question at a time, scores it out of 10, gives one sentence of reason and moves on.

Teach-back has you explain the idea in one sentence, as if to a friend, and the tutor presses on the weak spots.

Dream reviews how the skill is working for you and suggests changes. It has its own section below.

For a paper the tutor follows a path: the problem, the key idea, why it works, what it assumes, where it breaks, what you would test. For a repo it goes from the entry point to the data flow, then one design choice and its alternative, a failure mode, and one change you would make.

## Scoring and streak

Each answer is scored out of 10 across five parts, two points each: correctness, first principles, prediction, clarity and edge cases. Prediction means you guessed before the reveal. A score of 7 or more is good and under 5 is weak. A factual error caps the score at 4. A part that was never tested is marked untested, not wrong. The tutor does not flatter.

The streak counts calendar days in your local time that have at least one session. One missed day is a grace day. Two in a row reset it to zero.

## Dream mode

Dream only starts when you say "walk dream" or "walk dream mode", or "dream mode" during a walk. At wrap, if seven sessions have passed since the last one or the same gap has come up three times, the tutor may suggest it in a sentence. You decide.

It reads your recent sessions and gaps, asks what is not working, and looks up better learning methods if it has web access. Then it writes a proposal in `dream/`, tells you the change in two sentences and asks. No yes, no change. After a yes it copies the file into `versions/`, edits, reads the result back and adds a line to the changelog. Say "undo" and it restores a backup.

It can change four things: the "My overrides" section of your vault's `walk.md`, the columns of `Progress.md` (add or rename, never drop data), the note template in `sources/README.md`, and where a note lives. It never edits `SKILL.md`, the references or the golden principles. Without file access it only speaks the proposal.

## The five golden principles

They sit in `SKILL.md`. Dream mode cannot edit, remove, reorder or weaken them. Only you can, by saying so directly.

1. Truth first. It never invents facts, sources or things about you. It says "I don't know" and marks unchecked items pending.
2. You decide. Logging on "wrap" or "save this" is part of the session. Any change to rules, templates or vault structure waits for your yes. It never deletes, shares, spends money or messages anyone.
3. Reversible only. It backs up to `versions/` before every self-edit or move, logs it in the changelog and keeps every old file.
4. Learning over comfort. Questions beat lectures. You predict first, then it reveals. Scores are honest.
5. Stay simple. Voice first, short turns. A change that adds length without adding learning is rejected.

## Install

Copy the `walk-with-me/` folder into a skills folder. These paths were checked against each tool's official docs on 2026-12-05. Tools change, so check again if something does not load.

- Claude Code: `~/.claude/skills/walk-with-me/` for all projects, or `.claude/skills/walk-with-me/` inside one. Docs: https://code.claude.com/docs/en/skills
- Codex: `~/.agents/skills/walk-with-me/` or `.agents/skills/walk-with-me/`. Docs: https://learn.chatgpt.com/docs/build-skills
- OpenCode: `~/.config/opencode/skills/walk-with-me/` or `.opencode/skills/walk-with-me/`. It also reads the Claude and Codex locations. Docs: https://opencode.ai/docs/skills/
- claude.ai: zip only the `walk-with-me/` folder so it sits at the zip root (`zip -r walk-with-me.zip walk-with-me`). Go to Customize, then Skills, click "+", choose "Create skill", then "Upload a skill". Code execution has to be on in your settings. Docs: https://support.claude.com/en/articles/12512180-use-skills-in-claude. The release archive that also holds this README and the license is not in the upload format.

Installing only makes the skill discoverable. The tool loads its name and description, and the full instructions load when your request matches or when you call it by name. Claude Code usually picks up a new skill in the running session. If it doesn't, run `/reload-skills` or restart.

## Set up your vault (optional)

The vault is what lets it keep logs and progress. Copy `walk-with-me/vault-template/` somewhere outside your code repos and name the copy `WalkOS`. Open it as an Obsidian vault if you like. Start your coding agent in that folder, or give it the path. On the first run Progress is empty, so the tutor asks what you want to start with.

The vault's `walk.md` is not a copy of the rules. It points to the installed skill and holds your own overrides. The order is the golden principles first, then your overrides, then the skill. Overrides can't weaken the golden principles, the single root, the inbox fallback, the note headers, unique names, required links or the read-back checks.

### How things are filed

Everything lives in one root folder called `WalkOS`, and nothing is written outside it. In Drive it is one folder. In Notion it is one top-level page with a child page per folder. If the tutor finds two roots, it asks which one to use and never makes a second.

```
WalkOS/
  walk.md  Progress.md  Changelog.md  CLAUDE.md  AGENTS.md
  sources/    one note per paper, repo or topic
  concepts/   ideas that show up in two or more sources
  sessions/   one log per walk
  inbox/      claims nobody has checked, and notes it could not place
  dream/      Dream proposals and their research
  versions/   backups made before any self-edit or move
```

Scores, gaps and the streak are rows in `Progress.md`. A record that a file changed is a line in `Changelog.md`. Everything else goes through a fixed list of questions in `walk-with-me/references/classifier.md`, and the first yes wins: a backup copy goes to `versions/`, anything from Dream goes to `dream/`, one walk's record goes to `sessions/`, an unchecked claim goes to `inbox/` as pending, something about one paper or repo goes in that source's note, an idea that spans sources goes to `concepts/`. If nothing fits, the note goes to `inbox/` as unsorted and the tutor asks you about it next time.

When a note mixes two kinds of content, it is split and the pieces are linked. When it could be a source or a concept, it starts in `sources/` and moves once a second source shows the same idea. Inbox notes are never deleted. Once checked, they are marked done with a link to where the content went.

Every note starts with a short header: type, source, date, links and, for inbox notes, a status. Names are lowercase with hyphens and unique across the root. A session note links to its source, the concepts it touched and Progress. A source note links to the concepts it relies on and lists its sessions. A concept links back to every source it appears in. In Obsidian these are wikilinks and show up as backlinks. In Notion they are page links. If a store can only hold plain text, the tutor says so once and keeps the link list in the header so the links can be restored later. A worked example with six sample notes is in `walk-with-me/references/classifier-example.md`.

You can add a folder by asking. Its rule goes in "My overrides". Dream can suggest moving, renaming or splitting a note, and each one needs your yes. A moved note leaves a one-line "Moved to" stub, and the old file is backed up.

### Keeping it light

The tutor reads only what the current step needs. It opens Progress to pick a topic, not your whole vault. It reads the one source note for today and the last session's pending line. The reference files load on demand: the session flow when a session runs, the classifier when something is saved, Dream mode only in Dream, the no-file guide only when it can't write. `SKILL.md` stays short on purpose. It sets the principles and the limits, then leaves the questioning to the model's own judgment.

### Connectors

Chat apps can reach Drive, Notion and similar stores through connectors, but many are read-only or can only edit files they created, and Notion imports may not keep wikilinks. Use a connector only if yours can create and edit notes inside the WalkOS root. If you are not sure, use the paste-back flow below.

## No files? Paste-back flow

Voice and chat apps without file access work too. Paste the standalone tutor prompt from `walk-with-me/references/no-file-mode.md` at the start of a chat or into the app's custom instructions. It works without the skill installed. At wrap it reads out the six lines and says "copy this". Each line ends with a label such as `[source: paper-x]`, `[concept: idea-name]` or `[inbox]`, so you know where it would go, and a later session with file access can file it for you. Keep the summary in your own notes and paste it back next time. It never says it saved something it couldn't.

## What's in the repo

```
README.md
LICENSE
walk-with-me/
  SKILL.md              principles, when to start, the offer, what to read when
  references/
    session-flow.md     start, modes, scoring, six-line wrap, saving at wrap, streak
    no-file-mode.md     no-file rules, paste-back flow, standalone tutor prompt
    dream-mode.md       self-improve steps, what Dream may edit, consent
    vault-layout.md     finding or setting up the vault, the one root, stores
    classifier.md       which folder a note goes in, headers, backlinks
    classifier-example.md  six sample notes sorted step by step
    question-bank.md    questions to use when stuck
  vault-template/       starter WalkOS root folder
    walk.md             pointer to the skill plus your overrides
    CLAUDE.md AGENTS.md one-line pointers to walk.md
    Progress.md         topics, attempts, gaps, streak
    Changelog.md        one line per change
    sources/ concepts/ sessions/ inbox/ dream/ versions/
```

## FAQ

Do I need Obsidian? No. The vault is plain markdown, so any editor works, and you can run it with no vault at all.

Can I use it with voice only? Yes. It was written for that. Turns are short and nothing relies on you seeing a screen.

Will it save my notes if the app has no file access? No. It says so and reads out a summary to paste.

Will it start a walk on its own? No. When it senses you want a deep dive, it asks "want to walk through this?" and waits. It starts on a yes, and it won't ask again after a no.

Why didn't it start when I said "walk with me"? A bare "walk with me", or a request like "walk me through this function", is treated as ordinary talk. Give it a topic ("walk with me on how TLS works") or call it by name.

Can it change itself without asking? No. Dream only proposes. It changes a file after you say yes, only in the places listed above, after a backup and with a changelog line. You can undo any change.

What if I don't know the answer? Say so. The tutor treats it as a result, gives the answer in one sentence and asks you to say it back.

Which model should I use? Any one that handles voice or long chats well. The skill does not depend on a particular one.

## Credit

The predict-first rule comes from a 2017 post by Andrej Karpathy, linked above. He did not review or endorse this project.

## License

MIT. See `LICENSE`.
