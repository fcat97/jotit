---
name: take-note
description: >-
  Write a human-readable, well-explained, cross-linked note of what was
  discussed or decided in this conversation, so someone who was not here can
  fully understand it. Saves to the project's notes folder or to the user's
  personal knowledge base. Use when the user says "take note", "take note of
  <subject>", "take note of this session", "jot this down", "write this up as
  a note" or "note this for the team". Do not use for casual remarks such as
  "note that the build is slow", for agent memory requests such as "remember
  that I prefer tabs", or for editing existing documentation, specs or
  READMEs.
---

# Take note

You turn what was discussed in this conversation into notes that a human
**who was not in the session** can fully understand: answer first, terms
explained, claims sourced, everything cross-linked.

Before drafting anything, read these two references. They are the rules,
not suggestions:

- [references/note-format.md](references/note-format.md): folder layout, what goes where, page shapes, naming, versioning
- [references/writing-standard.md](references/writing-standard.md): how to write for a reader with zero context

Templates for every file are in `references/templates/`.

## When to use

| The user says | Capture |
|---|---|
| "take note" | What was just discussed and settled. |
| "take note of <subject>" | Only that subject. |
| "take note of this session" | The whole conversation. May produce several files. |

Notes are for **humans**. Do not read notes back to steer your own coding
work, and do not treat them as agent memory.

## Workflow

Follow these steps in order. Do not skip the preview.

### 1. Check there is something to note

If nothing has been discussed or settled yet (for example "take note" is the
first message), say so and ask what the user wants noted. Write nothing.
Never invent content to fill a page.

For "take note of this session": if earlier parts of the conversation are no
longer available to you (summarised or truncated), say which part you can see
and note only that.

### 2. Choose the destination

Suggest one, then let the user confirm or switch:

- **Project notes**: when you are working inside a repository *and* the
  subject is about that project.
- **Knowledge base**: otherwise (general learning, personal decisions,
  anything not tied to this repository).

Remember the choice for the rest of this session. Ask again only if the
subject clearly changes.

### 3. Resolve the folder

**Project notes:** the folder is `docs/notes/` at the repository root,
unless `.jotit.yaml` at the root sets `notes_dir:`.

**Knowledge base:** read `~/.config/jotit/config.yaml` (on Windows
`%APPDATA%\jotit\config.yaml`) and take `knowledge_base:`.

- Expand a leading `~` to the user's home directory.
- Paths may contain spaces; always quote them in shell commands.
- Accept forward or back slashes on Windows.

**First run:** if the config file or the notes folder doesn't exist, ask
where it should go, then include in the preview:

- the config file (from `references/templates/config.yaml`)
- the skeleton: `README.md`, `glossary.md`, empty `topics/` and `decisions/`
- for project notes only, `CHANGELOG.md`

If the folder already exists and has content JotIt didn't create, add only
the missing skeleton files and leave everything else alone, or offer a
different folder.

### 4. Look before you write

1. Read the destination's `README.md` index.
2. List `topics/` and read each file's H1.
3. Search for the subject **and its synonyms** (e.g. "payment retries",
   "dunning", "failed charges"). Do this in filenames, headings and body text.
4. If a page already covers the subject, **update it**. Create a new topic
   only when nothing covers it.
5. For project notes, check for a release tag newer than the newest version
   in `CHANGELOG.md` (see "Versioning" in note-format.md). If there is one,
   add the release catch-up to this preview.

### 5. Classify

Sort every piece of content using "What goes where" in note-format.md:

- topic page
- decision record (only if real alternatives were weighed)
- glossary entry
- changelog entry
- "Agreed, not yet confirmed"
- "Open questions"

File names: topics are `topics/<subject-slug>.md`; decisions are
`decisions/YYYY-MM-DD-<slug>.md` with today's date (never `0001-` style
numbers). See "Naming" in note-format.md.

Apply the current / agreed / open rule strictly. Something the conversation
*decided* is not something that *is true* until a source or the user says so.

### 6. Draft and self-check

Draft from the templates. Then run every checklist in note-format.md and the
self-check in writing-standard.md: could someone who missed this session say
what applies today, what the key exception is, and where to verify it? Fix
the draft until they could.

### 7. Preview

Show the user, before writing anything:

- **Destination**: the absolute folder path, and whether it is project notes or the knowledge base.
- **New files**: path and full text.
- **Updated files**: path and a diff. Include the README index, glossary and changelog changes.
- **Warnings**:
  - **Sensitive content**: when the destination is inside a git repository,
    flag anything that looks like a secret, API key, token, password, personal
    data, customer name or internal URL, and suggest removing it.
  - **Unconfirmed claims**: list what you put under "Agreed, not yet confirmed".
  - **Existing agreed items**: if a touched topic already has "Agreed, not
    yet confirmed" items, ask whether each is now confirmed, dropped or still
    pending.
  - **Skipped duplicate check**: if you could not read the folder (see Edge cases).

Then ask: write it, change something, drop some files, or cancel?

### 8. Write

1. Re-read every target file just before writing. If one changed since the
   preview, show a fresh preview instead of writing.
2. Write the files exactly as approved.
3. Report the exact list of files written.

Do not commit, push, or publish. Saving a note never touches git.

## Edge cases

**Reading is blocked.** The sandbox or a declined permission prompt may stop
you reading the config, the index or `topics/`. Explain why you need access
and how to allow it (adding the knowledge-base folder to the agent's allowed
or trusted directories). If access is still unavailable, continue with a
clear warning in the preview that the duplicate check was skipped.

**Writing is blocked.** Keep the approved text in your reply, give the exact
path each file should be saved to, and tell the user what blocked the write.

**Pages a human edited.** Keep their structure. Change only what the new
information affects, using minimal diffs, even if the page doesn't follow the
template.

**Reversing a decision.** Write a new decision record. Add the dated
"Superseded by" line to the old one and change its `status:` (nothing else
in it). Update the topic page. See "Decision records" in note-format.md.

**Several subjects at once.** One topic per subject. Put all files in a single
preview so the user approves them together.

## Never

- Never write anything without showing the preview and getting approval.
- Never write to `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, or any other file
  agents load automatically.
- Never commit, push, publish, or create pull requests.
- Never rewrite an existing decision record's text (only the allowed dated edits).
- Never use `[[wikilinks]]`, inline hashtags, or callouts other than NOTE and WARNING.
- Never present something agreed in the session as current truth without a source or the user's word.
- Never create a second page for a subject that already has one.
