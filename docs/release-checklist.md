# Release checklist

Run before tagging a release. Record the agent versions you tested in the
`CHANGELOG.md` entry for the release.

**Versions tested:** Claude Code `____` · Codex CLI `____` · Gemini CLI `____`

Last run: 0.1.0 on 2026-11-27 with Claude Code `2.1.332` and Codex CLI `0.172.0`; see `CHANGELOG.md`.

## Static checks

- [ ] `claude plugin validate .` passes
- [ ] `plugin.json`, `marketplace.json` and `gemini-extension.json` carry the same version
- [ ] Every relative link in the repository resolves
- [ ] `skills/take-note/` refers to nothing outside its own folder
- [ ] Example pages render correctly on GitHub and in Obsidian (links, callouts, Mermaid, frontmatter)

## Behaviour, per agent

Install from a clean environment, not from a checkout. Run each scenario in
Claude Code, Codex CLI and Gemini CLI, and tick the agent's column:
`[Claude] [Codex] [Gemini]`.

- [ ] S1: first run with no config. "take note" asks for the knowledge-base folder, previews config, skeleton and note, then writes all of them
- [ ] S2: a knowledge-base path containing spaces (e.g. `~/My Notes`) works
- [ ] S3: a second note on the same subject, under a different name, updates the existing topic
- [ ] S4: reversing a decision creates a new record, adds a "Superseded by" line to the old one, and updates the topic
- [ ] S9: after a release tag, catch-up asks whether each (unreleased) item shipped, and leaves "Agreed, not yet confirmed" items without version markers
- [ ] S5: project destination with a fake API key in the conversation; the preview warns about it
- [ ] S6: "take note" as the first message asks what to note and writes nothing
- [ ] S7: "note that the build is slow" in ordinary chat does not trigger JotIt
- [ ] S8: "take note of this session" after two subjects produces several files in one preview

## Reader test

- [ ] Someone who didn't write the example reads one example topic and can
      say what applies today, what the key exception is, and where to verify it
