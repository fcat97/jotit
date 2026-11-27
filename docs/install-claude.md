# Install JotIt in Claude Code

## Install

Add the marketplace, then install:

```
/plugin marketplace add fcat97/jotit
/plugin install jotit@jotit
```

On Claude Code 2.1.275 or later you can do it in one step:

```
/plugin install jotit --marketplace fcat97/jotit
```

Restart Claude Code (or run `/reload-plugins`) so the skill loads.

## First run

Have a conversation, then say **take note**. JotIt asks whether the note
belongs to the current project or your knowledge base. The first time you
choose the knowledge base, it asks for the folder and offers to create
`~/.config/jotit/config.yaml` for you, after showing you a preview.

To call the skill explicitly, use `/jotit:take-note`.

## Let JotIt read its own rules (recommended)

Claude Code installs plugins under `~/.claude/plugins/cache/`, outside your
project, so the first time JotIt reads its format rules you may be asked for
permission. To allow it once and for all, add this to `permissions.allow` in
`~/.claude/settings.json`:

```json
{ "permissions": { "allow": ["Read(~/.claude/plugins/cache/jotit/**)"] } }
```

If you skip this, JotIt still works: it falls back to a compact copy of the
rules built into the skill.

## Let JotIt reach a knowledge base outside the project

Claude Code normally works inside the folder you started it in. If your
knowledge base lives elsewhere (for example `~/notes`), give Claude access to
it in one of these ways:

- For one session: start with `claude --add-dir ~/notes`, or run `/add-dir ~/notes` inside a session.
- Permanently: add the folder to `permissions.additionalDirectories` in
  `~/.claude/settings.json`:

  ```json
  { "permissions": { "additionalDirectories": ["~/notes"] } }
  ```

Without access, JotIt still works. It warns you that it couldn't check for
existing pages and gives you the text to save yourself.

## Update

From your shell:

```bash
claude plugin update jotit@jotit
```

Or open `/plugin`, go to the **Installed** tab and choose **Update now**.
To update automatically, turn on auto-update for the `jotit` marketplace in
the **Marketplaces** tab (it is off by default for third-party marketplaces).

## Uninstall

```bash
claude plugin uninstall jotit@jotit
```

Your notes and `~/.config/jotit/config.yaml` are left untouched.
