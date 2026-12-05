# Walk with Me

Walk with Me is a skill for learning while you walk. You talk by voice with an AI about a paper, a repo or a topic, and it teaches by asking questions: what is this, why that way, what if we did it another way, then "why?" until you reach a first principle or an honest "I don't know". It scores you out of 10, keeps session logs and a daily streak when it can write files, and has a "dream" mode that suggests changes to your own settings and applies them only after you say yes.

Suggested repo name: `walk-with-me`.

## When it starts

Say "walk with me on" and a topic, for example "walk with me on how TLS works" or "walk with me on the attention paper". The older phrases still work: "start a walk", "walk session", "walk quiz", "walk dream mode". Clear learning intent can prompt an offer. A session starts only when you request one or accept the offer. During a walk, "dream mode" requests a review; outside a walk, use "walk dream" or "walk dream mode".

It does not start on "walk with me" alone, or on "walk me through this code" or "walk with me through this function" when you just want help with the code. If it notices you want to dig deep into a topic, it asks "want to walk through this?" and waits for your answer. Say no and it won't ask again in that conversation.

You can always call it by name: `/walk-with-me` in Claude Code, `$walk-with-me` in Codex.

## Install

Copy the `walk-with-me/` folder into a skills folder. Paths below were checked against each tool's official docs on 2026-12-05; tools change, so check again if something does not load.

- **Claude Code.** Personal (all projects): `~/.claude/skills/walk-with-me/`. Project: `.claude/skills/walk-with-me/`. Docs: https://code.claude.com/docs/en/skills
- **Codex.** Personal: `~/.agents/skills/walk-with-me/`. Project: `.agents/skills/walk-with-me/`. Docs: https://learn.chatgpt.com/docs/build-skills
- **OpenCode.** Personal: `~/.config/opencode/skills/walk-with-me/`. Project: `.opencode/skills/walk-with-me/`. OpenCode also reads `.claude/skills` and `.agents/skills`, personal and project. Docs: https://opencode.ai/docs/skills/
- **claude.ai.** Zip only the `walk-with-me/` folder, so the zip has `walk-with-me/` at its root (for example `zip -r walk-with-me.zip walk-with-me`), then go to Customize > Skills, click "+", choose "Create skill", then "Upload a skill". Code execution must be on in your settings. Docs: https://support.claude.com/en/articles/12512180-use-skills-in-claude. The release archive that also holds this README and LICENSE is not in the upload format.

Installing only makes the skill discoverable: the tool loads its name and description. The full instructions load when your request matches the description or when you call it by name. Claude Code usually picks up new skills in the running session; if not, run `/reload-skills` or restart.

## Set up your vault (optional, for logs and progress)

Copy `walk-with-me/vault-template/` somewhere outside your code repos and name it `WalkOS`. Open it as an Obsidian vault if you like. Start your coding agent in that folder, or give the agent its path. On the first run Progress is empty, so the tutor asks what you want to start with.

**One root folder.** Everything lives in `WalkOS` and nothing is written outside it. In Drive that is one folder; in Notion it is one top-level page with a child page per folder. Inside, there is one folder per kind of note:

- `sources/`: one note per paper, repo or topic you study
- `concepts/`: ideas that show up in two or more sources
- `sessions/`: one log per walk
- `inbox/`: claims nobody has checked yet, and notes the tutor could not place
- `dream/`: Dream proposals
- `versions/`: backups made before self-edits or moves

**How notes get sorted.** Before writing anything, the tutor goes through a fixed list of questions and puts the note in the first folder that fits. If nothing fits, the note goes to `inbox/` and the tutor asks you about it next session. Every note starts with a short header (type, source, date, links) and links to related notes: a session links to the paper or repo it covered, the concepts it touched, and Progress. In Obsidian these are `[[wikilinks]]` and show up as backlinks; in Notion they are page links. The rules are in [classifier](walk-with-me/references/classifier.md), with a [worked example](walk-with-me/references/classifier-example.md).

The tutor reads only what it needs at each step. It opens Progress to pick the next topic, not your whole vault.

The vault's `walk.md` is not a copy of the rules. It points to the installed skill and holds your own overrides. Dream mode may change only that overrides section, the `Progress.md` columns, the `sources/` template, and which folder a note sits in, and only after you say yes to each change. A moved note leaves a "Moved to" line behind, so nothing is deleted.

**Connectors.** Chat apps can reach Drive, Notion and similar stores through connectors, but many connectors are read-only or can only edit files they created, and Notion imports may not keep `[[wikilinks]]`. Use a connector only if yours can create and edit notes inside the WalkOS root. If you are not sure, use the paste-back flow.

## No files? Paste-back flow

Voice and chat apps without file access work too. Paste the standalone tutor prompt from [no-file guide](walk-with-me/references/no-file-mode.md) at the start of a chat or into the app's custom instructions. It works without the skill installed. Say "wrap" at the end and the tutor reads out a 6-line summary (date and source, understood, gaps, score, pending, next question) and says "copy this". Each item ends with a label such as `[source: paper-x]`, `[concept: idea-name]` or `[inbox]`, so you know where it would go, and a later session with file access can file it for you. Keep it in your own notes and paste it back next time. The tutor never claims it saved anything.

## Layout

```
README.md
LICENSE
walk-with-me/
  SKILL.md              principles, when to start, the offer, what to read when
  references/
    session-flow.md     start, modes, scoring, 6-line wrap, saving at wrap, streak
    no-file-mode.md     no-file rules, paste-back flow, standalone tutor prompt
    dream-mode.md       self-improve steps, what Dream may edit, consent
    vault-layout.md     finding or setting up the vault, the one root, stores
    classifier.md       which folder a note goes in, headers, backlinks
    classifier-example.md  6 sample notes sorted step by step
    question-bank.md    questions to use when stuck
  vault-template/       starter WalkOS root folder
    walk.md             pointer to the skill plus your overrides
    CLAUDE.md AGENTS.md one-line pointers to walk.md
    Progress.md         topics, attempts, gaps, streak
    Changelog.md        one line per change
    sources/            one note per paper, repo or topic
    concepts/           ideas across two or more sources
    sessions/           one log per walk
    inbox/              unchecked or unsorted notes
    dream/              Dream proposals
    versions/           backups
```

## License

MIT, see [LICENSE](LICENSE).
