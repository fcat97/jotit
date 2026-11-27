# JotIt — Design

*Date: 2026-11-27 · Status: approved design pending review*

## 1. Intent

During AI-assisted sessions, people and agents make many decisions: why something behaves the way it does, what was rejected, which edge cases matter. Today that knowledge is scattered across each agent's private memory, agent-oriented specs, and chat history. A human who wasn't in the session cannot reconstruct the full picture of a topic, and things get missed.

**JotIt** (`jotit`) is a skill the user installs in Claude Code, Codex CLI, and Gemini CLI. When the user says **"take note"** in any chat session (coding or not), the agent writes a **human-readable, well-explained, cross-linked, versioned note** that someone with no prior knowledge of the topic can fully understand. It will be published as an open-source project, so first-run experience and documentation quality matter as much as the skill itself.

## 2. Goals, non-goals, anti-goals

**Goals**
- One phrase ("take note") works in all three agents; each also has a documented explicit trigger.
- Notes are written for humans: plain language, answer first, terms explained, sources cited.
- Two destinations, chosen by the user each time: **project notes** (in a repo, read on GitHub) and a **personal knowledge base** (a configured folder, read in Obsidian).
- The same folder layout and page shapes in both destinations, so learning one notes folder means you can read any.
- Versioning: a reader can find out what was true for a given product version (project notes) or when something last changed (knowledge base).
- Public-ready: clear README, quickstart per agent, two complete example vaults, license.

**Non-goals (v1)**
- Agents do **not** read notes back before changing code or warn about violations. (User decision: would conflict with spec-driven-development skills such as superpowers.) Notes are for humans.
- No helper scripts, no MCP server, no runtime dependencies (user picked approach A, see §4).
- No sync, no publishing, no git commits/pushes performed by the skill.

**Anti-goals (failure even if it "works")**
- Notes that read like agent specs or chat logs: terse, jargon-heavy, assuming context.
- Recording "we agreed to do X" as "X is how it works".
- Duplicate pages for the same subject (`checkout.md`, `checkout-2.md`, `payments-checkout.md`).
- Writing anything to `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` or any other file agents auto-load.
- Writing files the user didn't see first.

## 3. Constraints

- Must render correctly in **both GitHub and Obsidian** with no plugins.
- Must be installable as: a Claude Code plugin, a Codex skill, a Gemini CLI extension. One provider-neutral `SKILL.md` (Agent Skills format) is the single source of truth; host-specific files are thin wrappers.
- No runtime dependencies; works identically on Linux, macOS, Windows.
- The personal knowledge base may be outside the agent's writable workspace (sandboxing). The skill must handle a blocked write gracefully.

## 4. Approaches considered

| | Approach | Trade-off | Outcome |
|---|---|---|---|
| A | **Instructions only**: `SKILL.md` + templates + examples; the agent does all file work. | Zero install friction, fully transparent; mechanical consistency (index, links) depends on the model. | **Chosen by user** for v1. |
| B | A + one optional dependency-free helper script for index rebuild, link check, slug collisions, version lookup; falls back to A. | Better long-term consistency; more to maintain/test across 3 hosts × 3 OSes. | Deferred. Candidate for v2. |
| C | MCP server exposing note tools. | Strongest guarantees; heavy install, a running process to write Markdown. | Rejected. |

Because approach A relies on the model for mechanics, `SKILL.md` must contain explicit **checklists** for the mechanical steps (index update, link verification, duplicate check), not just prose guidance.

Also considered for structure (user picked the third):
- One living page per feature only. Easy to read, loses the "why" when things change.
- Dated immutable decision records only. Nothing lost, but the current picture is hard to assemble.
- **Both, linked.** Living topic pages explain the current state; decision records hold the rationale.

A design review by Codex (gpt-6.2-sol, high effort) led to these changes, all accepted by the user: answer-first topic pages, a current/agreed/open split, git tags instead of frozen copies, selective decision records, previews that show actual text, minimal frontmatter, worked examples. Its suggestion of random filename suffixes was rejected (see §6.5).

## 5. User experience

### 5.1 Triggers

| Phrase | Captures |
|---|---|
| `take note` | What was just discussed and settled. |
| `take note of <subject>` | Only that subject. |
| `take note of this session` | The whole conversation; may produce several files. If earlier turns are unavailable (context compaction), the preview says what coverage it had. |

Explicit triggers (documented in the quickstart): Claude Code `/jotit:take-note`, Codex `$take-note`, Gemini CLI asks for skill activation consent on first use, then natural language.

### 5.2 Flow

1. **Choose destination.** The agent suggests one:
   - If the session is about a project (it's working inside a repo, or the subject is that project's behaviour), suggest **project notes**.
   - Otherwise suggest the **knowledge base**.
   The user confirms or switches. The choice is remembered for the rest of the session (asked again only if the subject clearly changes).
2. **Look before writing.** Read the destination's `README.md` index and search `topics/` filenames and H1 headings for the subject *and synonyms*. Prefer updating an existing page to creating a new one.
3. **Classify the content.** Each piece goes where it belongs (§6.2): topic page, decision record, glossary, changelog.
4. **Preview.** Show:
   - destination path
   - for each new file: the full text
   - for each updated file: a diff (including the index and glossary updates)
   - warnings: anything that looks sensitive (secrets, personal data, customer names, internal URLs) when the destination is a git repo; claims marked "agreed, not yet confirmed"
   The user can approve, edit, drop files, or cancel.
5. **Write.** Re-read target files immediately before writing; if they changed since the preview, show a fresh preview. After writing, report exactly which files were written. If a write is blocked (e.g. the knowledge base is outside the sandbox), keep the approved text in the reply and tell the user where it should go.
6. **Never** commit, push, or publish.

### 5.2.1 Edge cases *(design calls made after builder review)*

- **Blocked reads.** If reading the config, the KB index, or `topics/` is blocked (sandbox or a declined permission prompt), the agent explains why it needs access and how to grant it (install docs list each host's "allowed directories" setting). If access is still unavailable, it continues **with a visible warning** that the duplicate check was skipped, and treats the write as in §5.2 step 5 (blocked → hand over the approved text).
- **Existing "Agreed, not yet confirmed" items.** When a new note touches a topic, the preview lists that topic's existing agreed items and asks the user whether any are now confirmed, dropped, or still pending. The agent does **not** inspect code on its own to verify them (keeps the "humans only" non-goal intact); it moves items only on the user's answer.
- **Folders and pages the skill didn't create.** The skill never restructures or reformats existing content without being asked. If the notes folder already exists with other content, the agent adds only the missing skeleton files (previewed) and leaves existing files alone, or offers a different folder. Pages a human edited off-template are updated by minimal, previewed diffs that keep their structure.

### 5.3 First run and configuration

- Knowledge-base location is stored in `~/.config/jotit/config.yaml` (Windows: `%APPDATA%\jotit\config.yaml`):
  ```yaml
  knowledge_base: ~/notes
  ```
- If the user picks "knowledge base" and no config exists, the agent asks for the folder, offers to create the config file and the folder skeleton (§6.1), and previews both before writing.
- Project notes default to `docs/notes/` at the repo root. A repo may override with `.jotit.yaml` at its root (`notes_dir: handbook/notes`). If the folder doesn't exist, the agent offers to create the skeleton (with preview).

## 6. Note format (the core of the project)

### 6.1 Folder layout (identical in both destinations)

```
<notes root>/
  README.md        start here: what this collection is + a map of every topic
  topics/          living pages: what is true now (edited over time)
  decisions/       decision records: what was chosen and why (text never rewritten)
  glossary.md      every term, explained once, linked from pages
  CHANGELOG.md     project notes only: what changed per product version
```

### 6.2 What goes where

| Content | Destination |
|---|---|
| How something works / what applies today | `topics/<slug>.md` |
| A choice between options whose *why* will matter later | `decisions/<date>-<slug>.md`, linked from the topic |
| A small fact, correction, or clarification | the topic page only (no decision record) |
| A term a newcomer won't know, used on 2+ pages | `glossary.md` (and explained inline on first use) |
| A behaviour change tied to a product version | topic page "Since vX" marker + `CHANGELOG.md` entry |
| Undecided things | "Open questions" on the topic page |

### 6.3 Topic page

Principles: **answer first**; headings phrased as the questions a reader has; exceptions next to the rule they qualify; every claim traceable.

Recommended order (sections that add nothing are omitted):

```markdown
---
type: topic
updated: 2026-11-27
tags: [billing, payments]
---

# How failed payments are retried

Two to four sentences: what this is, who it affects, the single most
important limit. A reader who stops here should still be right.

## How does it work?
Plain-language explanation. Optional simple Mermaid diagram, always
followed by one sentence stating its takeaway.

## <Question-shaped headings for rules and edge cases>
e.g. "What happens after the third failure?"
> [!WARNING]
> Only for consequences a reader could otherwise miss.
Version-specific rules carry an inline marker: *(since v2.4)*.

## Agreed, not yet confirmed
Directions settled in a session but not yet backed by a source
(shipped code, docs, a test). Each item: what, when agreed, link to session
source or decision.

## Open questions

## Why it is this way
- [Retry at most three times](../decisions/2026-11-27-retry-limit.md) — one line summary

## Where it lives
Project notes only. File paths, each with one sentence on what it controls.

## Sources
Session date, file paths, URLs, issues/PRs. Evidence also appears inline next
to the claim it supports where possible.

## History
- 2026-11-27 — Added retry limit. ([decision](../decisions/2026-11-27-retry-limit.md))
```

**Current behaviour vs agreed:** any claim in the main body must be supported by a source (code, docs, test, authoritative URL) or by the user explicitly stating it as fact. Anything else goes under "Agreed, not yet confirmed". If sources conflict, the page states the conflict instead of picking one.

### 6.4 Decision record

```markdown
---
type: decision
status: accepted        # accepted | superseded
date: 2026-11-27
tags: [billing]
---

# Retry failed payments at most three times

**Status:** Accepted on 2026-11-27.
<!-- If superseded, a single dated line is added here and nothing else changes: -->
<!-- **Superseded** on 2027-02-01 by [Retry up to five times](2027-02-01-retry-limit-five.md). -->

## Context
What problem forced a choice. Written for someone with no background.

## Options considered
### Option 1: …  — pros / cons
### Option 2: …

## Decision
What was chosen.

## Why
The reasoning and the trade-off accepted.

## Consequences
What this makes easier/harder; what to watch for.

## Related
- Topic: [How failed payments are retried](../topics/failed-payment-retries.md)
- Supersedes: … (if any)
```

Immutability rule: after writing, the decision text is never rewritten. Allowed edits: the dated "Superseded by" line, a dated erratum line, and redaction of sensitive material (noted as "redacted on <date>").

### 6.5 Naming

- Topics: stable lowercase kebab-case slug of the subject, e.g. `topics/failed-payment-retries.md`. The H1 may change; the filename doesn't. Add an area prefix only when two subjects genuinely share a name (`billing-limits.md`, `api-limits.md`).
- Decisions: `decisions/YYYY-MM-DD-<slug>.md`. On an exact clash, append `-2`, `-3`. (No random suffix: noise for readers, clashes are rare.)
- Renaming a page: update all inbound links in the collection; in project notes leave a one-line forwarding page if external links are likely.

### 6.6 README.md (the map)

```markdown
# <Project or "My knowledge base"> notes

One paragraph: what this collection covers and how to read it
(topics = current truth, decisions = why, glossary = terms).

## Billing
- [How failed payments are retried](topics/failed-payment-retries.md) — when we retry, how often, and what the customer sees

## Accounts
- …

## Recent decisions
- 2026-11-27 — [Retry failed payments at most three times](decisions/2026-11-27-retry-limit.md)

## Versions        (project notes only)
- Notes as of v2.4 → link to the tagged tree on the repo host
- [Changelog](CHANGELOG.md)
```

Groups are named for reader concerns, not file types. Each one-liner says what question the page answers.

### 6.7 Glossary

Alphabetical `## Term` headings, each with a 1–3 sentence plain definition and links to the topics that use it. Pages link to `glossary.md#term` on first use.

### 6.8 Formatting rules (GitHub + Obsidian compatible)

- Links: standard relative Markdown links with explicit `.md` and descriptive text. No `[[wikilinks]]`. Heading anchors only where tested to work in both (lowercase-kebab of simple headings).
- Frontmatter: minimal: `type`, `updated` (topics) / `date` + `status` (decisions), `tags` as a YAML list. Nothing else; status is also stated in the body.
- Tags: in frontmatter only, no inline `#tag`.
- Diagrams: Mermaid, simple, plus one sentence takeaway.
- Callouts: `> [!NOTE]`, `> [!WARNING]` only (shared syntax).
- Dates: ISO `YYYY-MM-DD`.
- Setup guide tells Obsidian users to turn off "Use [[Wikilinks]]" and set "New link format: Relative path to file".

### 6.9 Writing standard (enforced by `SKILL.md`)

- Written for a smart reader with **zero context**: no "as discussed", no session shorthand, no unexplained acronyms.
- Opening answers the reader's first question.
- Plain language, short paragraphs, concrete examples ("a customer whose card fails on day 1…").
- Each term explained on first use or glossary-linked.
- Every non-obvious claim has a source.
- A self-check before preview: "Could someone who missed this session answer: what applies today, what is the key exception, where would I verify it?"

### 6.10 Versioning

- **Project notes:** git is the version store. The README "Versions" section links to the notes tree at each release tag. Rules that changed carry *(since vX)* markers; `CHANGELOG.md` lists per version what changed, linking to topics and decisions. When the agent knows the current product version (from the user, package manifest, or latest tag), it uses it; otherwise it asks or omits the marker.
  - *Before release (design call):* notes are usually taken before the change ships. New entries go under `## Unreleased` in `CHANGELOG.md` (Keep a Changelog convention) and markers read *(unreleased)*. On a later "take note", if the agent sees a release tag newer than the last versioned CHANGELOG section, it proposes (in the preview) renaming `Unreleased` to that version, updating *(unreleased)* markers, and adding the README "Notes as of vX" line. The user can also ask for this directly ("update notes for v2.5").
  - *Tag links (design call):* if the repo has a GitHub/GitLab remote, the link points at the tag's tree URL; otherwise the README line names the tag in plain text (`git checkout v2.5 -- docs/notes`).
- **Knowledge base:** `updated` date + History section per page. Recovery is the user's backup/git, out of scope.

## 7. Packaging and repository layout

```
jotit/
  README.md                  what it is, a screenshot of a rendered note, install per agent, 60-second quickstart
  LICENSE                    MIT
  CHANGELOG.md
  skills/take-note/
    SKILL.md                 the provider-neutral core (Agent Skills format)
    references/
      writing-standard.md
      note-format.md         §6 in agent-usable form, with checklists
      templates/             topic.md, decision.md, readme.md, glossary.md, changelog.md, config.yaml
  examples/
    project-notes/           a small fictional product; includes one reversed decision
    knowledge-base/          a personal KB; includes a topic with no decision record
  .claude-plugin/plugin.json (+ marketplace.json) → Claude Code plugin
  gemini-extension.json      → Gemini CLI extension (points at skills/)
  docs/
    install-claude.md, install-codex.md, install-gemini.md
    obsidian-setup.md
    format.md                the human-facing spec of the note format
```

Codex installs by copying/symlinking `skills/take-note/` into its skills directory (documented in `install-codex.md`).

Packaging rules:
- `SKILL.md` must not reference files outside its own folder (it must work once installed standalone).
- Each package is tested from a clean install, not from the checkout.
- `SKILL.md` keeps host-specific behaviour out; differences live in install docs.

## 8. Acceptance

- In each of the three agents: "take note" after a short discussion produces a preview, then correct files, in both destinations.
- First run without config sets up the knowledge base correctly.
- A second "take note" on the same subject updates the existing topic instead of creating a new one.
- Reversing a decision produces a new record, a "Superseded by" line on the old one, and an updated topic page.
- Example vault pages render correctly in GitHub and Obsidian (links, callouts, Mermaid, frontmatter).
- Reader test: a person who missed the session reads an example topic and answers the three self-check questions correctly.

*How acceptance is run (design call):* v1 uses a **manual release checklist** (`docs/release-checklist.md`) covering the items above, run once per release against the then-current versions of each agent, recorded in `CHANGELOG.md`. No automated eval suite or CI matrix in v1 (consistent with approach A: no scripts). The reader test is done by the maintainer or a volunteer who did not write the example.

## 9. Name and publishing

- Name: **JotIt** for display, `jotit` in every identifier (plugin, extension, config paths). Skill: `take-note`. Chosen after checking that `remember` (7+ existing agent-memory skills, would clash in Codex/Gemini's un-namespaced skill folders) and `jotdown` (an existing note-taking agent skill for the same three agents) were taken. The only same-name project found is an unrelated desktop app (mkaz/jotit).
- Tagline (proposal): *"JotIt: notes your future teammates can actually understand."*
- Hosting: **`github.com/fcat97/jotit`** (the user's account; repo not yet created). The repo ships its own Claude Code marketplace (`marketplace.json`) so users can add it with one command (`/plugin marketplace add fcat97/jotit`).

## 10. Left to the builder

- Exact wording of `SKILL.md` and its trigger description (must reliably fire on "take note" without firing on unrelated "note that…").
- Content of the example vaults (fictional, no real company).
- Exact manifest fields per host, following each host's current docs.
- Sensitive-content heuristics wording.
