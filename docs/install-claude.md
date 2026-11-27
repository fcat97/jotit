# Install JotIt in Claude Code

## Install

In Claude Code 2.1.275 or later:

```
/plugin install jotit --marketplace fcat97/jotit
```

On older versions, add the marketplace first, then install:

```
/plugin marketplace add fcat97/jotit
/plugin install jotit@jotit
```

Restart Claude Code (or run `/reload-plugins`) so the skill loads.

## First run

Have a conversation, then say **take note**. JotIt asks whether the note
belongs to the current project or your knowledge base. The first time you
choose the knowledge base, it asks for the folder and offers to create
`~/.config/jotit/config.yaml` for you, after showing you a preview.

To call the skill explicitly, use `/jotit:take-note`.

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

```
/plugin update jotit@jotit
```

## Uninstall

```
/plugin uninstall jotit@jotit
```

Your notes and `~/.config/jotit/config.yaml` are left untouched.
