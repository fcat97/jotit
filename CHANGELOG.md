# Changelog

All notable changes to JotIt are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## Unreleased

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
