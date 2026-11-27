# Install JotIt in Gemini CLI

> [!NOTE]
> Google announced that Gemini CLI was replaced by **Antigravity CLI** on
> 2026-06-18. These steps are for Gemini CLI. JotIt 0.1.0 has not been tested
> in Gemini CLI or Antigravity CLI. If you use Antigravity CLI and it can't
> install this repository as an extension, copy the `skills/take-note` folder
> into its skills directory instead. Reports of what works are welcome as issues.

## Install

```bash
gemini extensions install https://github.com/fcat97/jotit
```

Gemini CLI needs `git` for this. On first use it asks for your consent to
activate the `take-note` skill; approve it.

## First run

Have a conversation, then say **take note**. The first time you choose the
knowledge base, JotIt asks for the folder and offers to create
`~/.config/jotit/config.yaml`.

## Let JotIt reach a knowledge base outside the project

Gemini CLI works inside your current folder by default. To include a
knowledge base elsewhere:

```bash
gemini --include-directories ~/notes
```

Without access, JotIt warns you and gives you the text to save yourself.

## Update

```bash
gemini extensions update jotit
```

## Uninstall

```bash
gemini extensions uninstall jotit
```

Your notes and `~/.config/jotit/config.yaml` are left untouched.
