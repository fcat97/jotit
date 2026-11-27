# Using JotIt notes in Obsidian

JotIt writes standard Markdown links (`[Title](topics/page.md)`) so the same
notes work on GitHub and in Obsidian. Obsidian supports these fully,
including backlinks and the graph view, once two settings match.

## 1. Open your knowledge base as a vault

In Obsidian choose **Open folder as vault** and pick the folder from your
`~/.config/jotit/config.yaml` (`knowledge_base:`). You can also open a
project's `docs/notes/` folder as a vault to read project notes.

## 2. Match the link settings

Open **Settings > Files and links** and set:

- **Use [[Wikilinks]]**: off. Links you add by hand then match JotIt's style
  and keep working on GitHub.
- **New link format**: **Relative path to file**. JotIt uses relative paths,
  and this keeps your own links consistent with them.

Existing JotIt links work either way; these settings only affect links you create.

## What you'll see

- **Properties**: each page's frontmatter (`type`, `updated`, `tags`, and on
  decisions `status` and `date`) appears as Properties at the top. Tags are
  searchable and appear in the tag pane.
- **Callouts**: `> [!NOTE]` and `> [!WARNING]` render as coloured boxes.
- **Diagrams**: Mermaid diagrams render natively.
- **Backlinks**: open a topic and the backlinks pane shows every decision and
  page that links to it.
