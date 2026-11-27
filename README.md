# JotIt

*Notes your future teammates can actually understand.*

AI coding sessions produce many decisions: why a feature works the way it
does, what was rejected, which edge cases matter. That knowledge ends up
scattered across chat history, agent memory files and specs written for
machines. JotIt fixes that. Say **"take note"** in Claude Code, Codex or
Gemini, and the agent writes a clear, cross-linked, versioned note that
someone who wasn't in the conversation can fully understand.

## What it does

- **Writes for humans.** Every page opens with the answer, explains its terms,
  and cites its sources. No "as discussed above".
- **Keeps the why.** Living *topic* pages say how things work today. Separate
  *decision records* say what was chosen and why, and they're never rewritten,
  so the reasoning survives after the behaviour changes.
- **Is honest about certainty.** What shipped, what was only agreed, and what
  is still open are kept apart.
- **Saves where you choose.** Your project's `docs/notes/` (read on GitHub) or
  your personal knowledge base (read in Obsidian).
- **Shows you first.** Nothing is written until you've seen and approved a preview.

Here's the start of a real example page,
[examples/project-notes/topics/shared-lists.md](examples/project-notes/topics/shared-lists.md):

```markdown
# How shared lists stay in sync

Pantry is a grocery-list app that a household shares. Everyone in the
household can see and edit its lists, and since v1.1 a change on one phone
appears on the others within about two seconds. If two people edit the
*same item's text* at the same moment, only one edit survives, so a careful
wording change can be silently lost. Ticking items off never conflicts.

## How fast do changes appear? *(since v1.1)*
...
```

## Install

**Claude Code:**

```
/plugin marketplace add fcat97/jotit
/plugin install jotit@jotit
```

On Claude Code 2.1.275 or later you can do it in one step:
`/plugin install jotit --marketplace fcat97/jotit`.
Details: [docs/install-claude.md](docs/install-claude.md).

**Codex CLI:** clone this repo and link the skill into `~/.agents/skills/`.
See [docs/install-codex.md](docs/install-codex.md).

**Gemini CLI** (untested in 0.1.0): `gemini extensions install https://github.com/fcat97/jotit`.
See [docs/install-gemini.md](docs/install-gemini.md).

## Use it

Talk as usual, then say one of these:

| Say | JotIt captures |
|---|---|
| `take note` | what was just discussed and settled |
| `take note of the retry decision` | only that subject |
| `take note of this session` | the whole conversation, possibly as several pages |

You can also call it explicitly: `/jotit:take-note` in Claude Code, `$take-note` in Codex.

JotIt then:
1. suggests where to save (project or knowledge base) and lets you choose
2. checks for an existing page on the subject so it updates instead of duplicating
3. shows a preview with the full text of new pages, diffs of changed ones, and warnings about anything that looks sensitive
4. writes only after you approve

## Where notes go

- **Project notes**: `docs/notes/` in the current repository. To use another
  folder, add `.jotit.yaml` at the repo root with `notes_dir: path/to/notes`.
- **Knowledge base**: the folder set in `~/.config/jotit/config.yaml`
  (Windows: `%APPDATA%\jotit\config.yaml`):

  ```yaml
  knowledge_base: ~/notes
  ```

  The first time you pick "knowledge base", JotIt asks for the folder and
  sets this up for you.

Using Obsidian? Two settings make links work perfectly: [docs/obsidian-setup.md](docs/obsidian-setup.md).

## The note format

```
notes/
  README.md      start here: a map of every topic
  topics/        how things work today (updated over time)
  decisions/     what was chosen and why (never rewritten)
  glossary.md    every term, explained once
  CHANGELOG.md   project notes only: what changed in each version
```

Plain Markdown that renders the same on GitHub and in Obsidian, with no
plugins needed. The full guide is in [docs/format.md](docs/format.md). Browse
two complete examples: a [project](examples/project-notes/README.md) with a
decision that was later reversed, and a
[personal knowledge base](examples/knowledge-base/README.md).

## What it won't do

- Write anything without your approval.
- Commit, push or publish. Saving a note never touches git.
- Write to `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` or any other file agents load automatically.
- Steer the agent's coding work. JotIt notes are for people. It doesn't make
  agents read notes before changing code, so it won't conflict with planning
  or spec-driven workflows you already use.

## Contributing

Issues and pull requests are welcome. JotIt is instructions only, with no code: the skill
lives in [skills/take-note/](skills/take-note/SKILL.md). Before a release, run
through [docs/release-checklist.md](docs/release-checklist.md).

## Licence

[MIT](LICENSE) © fcat97
