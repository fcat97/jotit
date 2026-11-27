# Install JotIt in Codex CLI

Codex loads skills from `~/.agents/skills/`. JotIt's skill is the
`skills/take-note` folder of this repository.

## Install

macOS and Linux:

```bash
git clone https://github.com/fcat97/jotit.git ~/.local/share/jotit
mkdir -p ~/.agents/skills
ln -s ~/.local/share/jotit/skills/take-note ~/.agents/skills/take-note
```

Windows (PowerShell):

```powershell
git clone https://github.com/fcat97/jotit.git "$env:LOCALAPPDATA\jotit"
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.agents\skills\take-note" -Target "$env:LOCALAPPDATA\jotit\skills\take-note"
```

Start a new Codex session so the skill is picked up. `/skills` should list `take-note`.

## First run

Have a conversation, then say **take note**. To call the skill explicitly,
type `$take-note`. The first time you choose the knowledge base, JotIt asks
for the folder and offers to create `~/.config/jotit/config.yaml`.

## Let JotIt reach a knowledge base outside the project

Codex's sandbox normally allows writing only inside the current workspace.
To let JotIt write to a knowledge base elsewhere, start Codex with the folder
added:

```bash
codex --add-dir ~/notes
```

Reading the config file may also prompt for approval; approve it once.
Without access, JotIt warns you and gives you the text to save yourself.

## Update

```bash
git -C ~/.local/share/jotit pull
```

## Uninstall

```bash
rm ~/.agents/skills/take-note
rm -rf ~/.local/share/jotit
```

Your notes and `~/.config/jotit/config.yaml` are left untouched.
