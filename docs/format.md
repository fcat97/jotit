# The JotIt note format

This guide explains how JotIt notes are organised, for the people who read
them. The agent follows a stricter version of the same rules, in
[skills/take-note/references/note-format.md](../skills/take-note/references/note-format.md).
Two complete examples show everything below in practice:
[project notes](../examples/project-notes/README.md) and a
[personal knowledge base](../examples/knowledge-base/README.md).

## The folder

```
notes/
  README.md      start here: a map of every topic
  topics/        how things work today
  decisions/     what was chosen and why
  glossary.md    every term, explained once
  CHANGELOG.md   project notes only: what changed in each version
```

Start at `README.md`. Topics are grouped by what a reader cares about, and
each line says what question the page answers.

## Topics: how things work today

A topic page is a living page, updated whenever something changes. It is
built to be read top-down by someone new:

1. **The opening** (2–4 sentences) answers the main question, including the
   most important limit. If you only read this, you're still right.
2. **"How does it work?"** explains it in plain language, sometimes with a diagram.
3. **Question-shaped sections** cover rules and edge cases, e.g. "What
   happens when two people edit at once?"
4. **Agreed, not yet confirmed**: decided in a session but not yet built or
   verified. *Don't treat these as current behaviour.*
5. **Open questions**: still undecided.
6. **Why it is this way**: links to the decisions behind the page.
7. **Where it lives** (project notes): the files involved, each with a sentence on what it controls.
8. **Sources** and **History**.

See [How shared lists stay in sync](../examples/project-notes/topics/shared-lists.md).

## Decisions: what was chosen and why

A decision record captures one choice: the situation that forced it, the
options weighed, what was chosen, why, and the consequences. Records are
**never rewritten**. When a decision is reversed, a new record replaces it,
and the old one gets a single "Superseded by" line, so you can always see the
original reasoning.

See a reversed decision,
[Sync shared lists when the app opens](../examples/project-notes/decisions/2026-03-02-sync-on-open.md),
and the one that replaced it,
[Sync shared lists in real time](../examples/project-notes/decisions/2026-06-15-real-time-sync.md).

Not everything gets a decision record. Small facts go straight onto the
topic page; see the
[OAuth refresh tokens](../examples/knowledge-base/topics/oauth-refresh-tokens.md) example.

## Versions

For project notes, git is the history. Each release tag holds the notes as
they were at that release, and the notes README links to each one. Inside a
page:

- *(since v1.1)* marks a rule that started in that version.
- *(unreleased)* marks a change that is built but not yet in a release.
  Plans that are only agreed stay under "Agreed, not yet confirmed", with
  no version marker and no changelog entry.

`CHANGELOG.md` lists what changed in each version and links to the pages that
explain it. Knowledge-base pages have no versions, just an `updated` date and
a History section.

## Conventions

- Links are ordinary relative Markdown links, so they work on GitHub and in
  Obsidian. See [Obsidian setup](obsidian-setup.md).
- Page metadata (frontmatter) is kept minimal: type, dates, tags, and status
  for decisions.
- Highlighted boxes are only NOTE (worth knowing) and WARNING (a consequence
  you could otherwise miss).
- Dates are always written `YYYY-MM-DD`.
