# Changelog

All notable changes to JotIt are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## Unreleased

## 0.1.1 - 2026-11-27

### Fixed

- Installed copies could not always read their own reference files, which
  live outside the project. `SKILL.md` now carries a compact copy of the
  essential rules, explains how to allow reading the full rules, and
  `docs/install-claude.md` documents the one-line permission.
- First run no longer creates `.jotit.yaml` unless you want a non-default
  notes folder, and builds the starter files from the templates.
- Reversing a decision now also marks it superseded in the README and adds
  a changelog entry once the change is built.
- The glossary rule now matches the examples, template comments are always
  removed, and History and Recent decisions line formats are specified.
- Project notes are suggested only when the subject is about the current
  repository, not merely because a repository is open.

## 0.1.0 - 2026-11-27

### Added

- `take-note` skill: writes human-readable, cross-linked notes to project
  notes (`docs/notes/`) or a personal knowledge base, always after a preview.
- Note format: answer-first topic pages, never-rewritten decision records,
  glossary, index and per-version changelog, rendering the same on GitHub
  and in Obsidian.
- Packaging for Claude Code (plugin and marketplace), Codex (skill folder)
  and Gemini CLI (extension manifest).
- Example project notes and example knowledge base.

### Tested

- Claude Code 2.1.332: all 8 release-checklist scenarios pass.
- Codex CLI 0.172.0: scenarios S1 and S3 to S8 pass (S2 covered by S1's
  path containing a space).
- Gemini CLI: not tested (not available; Gemini CLI has been replaced by
  Antigravity CLI).
