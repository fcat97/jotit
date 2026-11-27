# JotIt note format

This is the rulebook for every file JotIt writes. Follow it exactly. Each
section ends with a checklist to run before showing the preview.

The same format is used in both destinations:

- **Project notes**: inside a repository, usually read on GitHub or GitLab.
- **Knowledge base**: the user's personal folder, usually read in Obsidian.

Everything must render correctly in both GitHub and Obsidian with no plugins.

## Folder layout

```
<notes root>/
  README.md        start here: what this collection is + a map of every topic
  topics/          living pages: what is true now (edited over time)
  decisions/       decision records: what was chosen and why (never rewritten)
  glossary.md      every term, explained once, linked from pages
  CHANGELOG.md     project notes only: what changed per product version
```

Templates for every file are in the `templates/` folder:
[topic](templates/topic.md), [decision](templates/decision.md),
[README](templates/readme.md), [glossary](templates/glossary.md),
[changelog](templates/changelog.md).

**Checklist**
- Use only these folders and files. Create none of them unless needed now, except during first-run setup.
- Knowledge bases have no `CHANGELOG.md`.

## What goes where

| Content | Destination |
|---|---|
| How something works, or what applies today | `topics/<slug>.md` |
| A choice between options whose *why* will matter later | `decisions/<date>-<slug>.md`, linked from the topic |
| A small fact, correction or clarification | the topic page only, with no decision record |
| A term a newcomer won't know | explain inline on first use and add it to `glossary.md` |
| A behaviour change tied to a product version | a version marker on the topic page plus a `CHANGELOG.md` entry |
| Something agreed but not yet backed by a source | the topic's "Agreed, not yet confirmed" section |
| Something still undecided | the topic's "Open questions" section |

**Current, agreed or open?** This is the most important rule. A chat
session can settle a *direction* without anything having shipped. Put a
claim in the main body of a topic (as current truth) only when one of these
supports it:

- a source: code, a test, shipped documentation, an authoritative URL
- the user explicitly stating it as fact

Otherwise it goes under "Agreed, not yet confirmed" (if decided) or "Open
questions" (if not). If sources conflict, write down the conflict and cite
both sides. Do not pick a winner silently.

**Checklist**
- Each piece of content has exactly one home; other pages link to it.
- No decision record for something with no real alternatives.
- Nothing appears as current truth without a source or the user's word.

## Topic pages

Template: [templates/topic.md](templates/topic.md).

- **Answer first.** The H1 is descriptive, often phrased as the reader's
  question. Two to four opening sentences say what this is, who it affects,
  and the single most important limit. A reader who stops there must still
  be right.
- **Question-shaped headings** for rules and edge cases ("What happens after
  the third failure?"), not generic ones ("Rules", "Edge cases").
- **Exceptions sit next to the rule** they qualify.
- Recommended section order: opening, How does it work?, question sections,
  Agreed, not yet confirmed, Open questions, Why it is this way, Where it
  lives (project notes only), Sources, History. Drop any optional section
  that would be empty.
- **Where it lives**: each file path gets one sentence on what it controls.
- **Sources**: put evidence next to the claim it supports where possible;
  list everything in Sources too. Always include the session date.
- **History**: one dated line per meaningful change, newest last.
- **Updating a page**: change only what the new information affects, update
  `updated:` and add a History line. Keep the page's existing structure,
  even if a human wrote it off-template.
- **"Agreed, not yet confirmed" items**: when touching a topic that has
  them, ask the user in the preview whether each is now confirmed, dropped
  or still pending. Move items only on the user's answer. Never inspect
  code on your own to decide.

**Checklist**
- Opening is 2–4 sentences and answers the reader's first question.
- Headings are questions or plain descriptions, never "Misc" or "Notes".
- Every term is explained on first use or linked to the glossary.
- `updated:` is today; History has a line for this change.
- History lines are `YYYY-MM-DD: <change>`, oldest first; Recent decisions lines are `YYYY-MM-DD: [<title>](<path>)`, newest first.

## Decision records

Template: [templates/decision.md](templates/decision.md).

- Sections: Status line, Context, Options considered, Decision, Why,
  Consequences, Related.
- **Write Context for a stranger.** Say what was happening and why a
  choice was needed.
- List the options that were really considered, including the rejected
  ones, with honest pros and cons.
- **Immutability.** Once written, the text is never rewritten. Only three
  edits are allowed, each dated:
  1. One `**Superseded** on <date> by [<new title>](<file>.md).` line under
     the Status line, with `status: superseded` in frontmatter.
  2. An erratum line: `**Erratum** <date>: <correction>.`
  3. Redaction of sensitive material, replaced by `[redacted on <date>]`.
- **Reversing a decision** means writing a new record. Its Related section
  links back with "Supersedes:". Add the Superseded line to the old record,
  then update the topic page (its body, its "Why it is this way" list and
  its History). In the README, mark it *(superseded)* under Recent decisions.
  For project notes, add a CHANGELOG entry once the new behaviour is built.

**Checklist**
- Status line in the body matches `status:` in frontmatter.
- At least two options considered, or the content doesn't need a record.
- Related links to the topic, and the topic links back.

## Naming

- **Topics**: `topics/<slug>.md`, a lowercase kebab-case slug of the
  subject, e.g. `topics/failed-payment-retries.md`. The H1 may change later;
  the filename doesn't. Add an area prefix only when two subjects genuinely
  share a name (`billing-limits.md`, `api-limits.md`).
- **Decisions**: `decisions/YYYY-MM-DD-<slug>.md` using today's date. If that
  exact path exists, append `-2`, then `-3`, and so on. Do not use random
  suffixes.
- **Renaming a page** (rare): update every link to it inside the notes
  folder. In project notes, leave a one-line page at the old path pointing
  to the new one.

**Checklist**
- Slugs are lowercase, ASCII, hyphen-separated, and contain no dates (topics).
- The path does not already exist, or you are deliberately updating it.

## Index (README.md)

Template: [templates/readme.md](templates/readme.md).

- One opening paragraph saying what the collection covers and how to read it.
- Topics grouped under headings named for **reader concerns** ("Billing",
  "Accounts", "Learning Rust"), not file types.
- Each topic is one line: link plus the question the page answers.
- "Recent decisions": newest first, about the ten most recent.
- "Versions" (project notes only): see [Versioning](#versioning).
- The index is also the first place to look for an existing topic before
  creating one.

**Checklist**
- Every file in `topics/` appears in the index exactly once.
- Every new decision appears under Recent decisions.

## Glossary

Template: [templates/glossary.md](templates/glossary.md).

- Alphabetical `## Term` headings. Each has a one-to-three-sentence plain
  definition and a "Used in:" line linking to the topics that use it.
- Pages link to `glossary.md#term` on first use, where `term` is the heading
  in lowercase with spaces replaced by hyphens. Keep glossary headings to
  plain words so anchors work in both GitHub and Obsidian.

**Checklist**
- No term is defined in two places.
- Every glossary link points to a heading that exists.

## Formatting rules

- **Links**: standard relative Markdown links with the `.md` extension and
  descriptive link text: `[How failed payments are retried](../topics/failed-payment-retries.md)`.
  Never use `[[wikilinks]]`; they break on GitHub. Link to headings only for
  simple headings (glossary terms, `#versioning`-style anchors).
- **Frontmatter**, nothing more than:
  - topics: `type: topic`, `updated: YYYY-MM-DD`, `tags: [a, b]`
  - decisions: `type: decision`, `status: accepted | superseded`,
    `date: YYYY-MM-DD`, `tags: [a]`
  GitHub shows frontmatter as a table above the page, so every extra field
  costs the reader something.
- **Tags** go only in frontmatter, lowercase kebab-case. No inline hashtags.
- **Diagrams**: Mermaid only, kept simple. Follow each with one sentence
  stating its takeaway.
- **Callouts**: only `> [!NOTE]` and `> [!WARNING]`. Both GitHub and
  Obsidian render these. Use WARNING only for consequences a reader could
  otherwise miss.
- **Dates**: always `YYYY-MM-DD`.
- No HTML, no emoji headings, no footnotes (inconsistent rendering).
  Remove every template comment (`<!-- … -->`) from the written note.

**Checklist**
- No `[[`, no inline hashtags, no other callout types.
- All relative links resolve to files that exist (or that this change creates).

## Versioning

**Project notes.** Git is the version store; never copy pages into
per-version folders.

- When the user mentions a product version, or one is visible (package
  manifest, latest git tag), use it. Otherwise ask once, or leave the marker
  out.
- *(unreleased)* means **built and confirmed, waiting for the next
  release** (for example merged code, or the user says it is done). In that case:
  - put the topic marker as *(unreleased)*
  - add the CHANGELOG entry under `## Unreleased`
- Items under "Agreed, not yet confirmed" **never get a version marker and
  never go in the CHANGELOG**. They are plans, not changes. When one is
  confirmed (see Topic pages), move it into the body and only then mark it
  and add the CHANGELOG entry.
- Changes that already shipped get *(since vX.Y)* and an entry under that
  version's heading.
- **Release catch-up.** On any later "take note" in that project, check
  whether a release tag exists that is newer than the newest version heading
  in `CHANGELOG.md`. If so, propose these in the preview:
  - renaming `## Unreleased` to `## <tag> - <tag date>` and starting a new empty `## Unreleased`
  - replacing *(unreleased)* markers in topics with *(since <tag>)*. For each
    marked item, ask the user whether it shipped in that tag. Anything
    that didn't ship stays *(unreleased)* and moves to the new `## Unreleased`
  - asking about every "Agreed, not yet confirmed" item on touched topics,
    as for any update
  - adding a "Notes as of <tag>" line to the README's Versions section
  The user can also ask directly ("update the notes for v2.5").
- **Tag links.** If the repository has a GitHub or GitLab remote, link the
  tag's tree: `https://github.com/<owner>/<repo>/tree/<tag>/<notes_dir>`.
  Otherwise write the tag as plain text with the command to view it:
  `git checkout <tag> -- <notes_dir>`.

**Knowledge base.** No product versions. Each topic keeps `updated:` and a
History section. Recovering old versions is the user's own backup or git.

**Checklist**
- Every *(unreleased)* marker has a matching `## Unreleased` changelog entry.
- No version marker or changelog entry for anything under "Agreed, not yet confirmed".
- No version marker was guessed.
