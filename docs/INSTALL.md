# Installation

[Español](INSTALL.es.md) · **English** · [Back to README](../README.md)

The skill is text files and images: nothing to build and no dependencies. For an automatic PDF your assistant must be able to run code and open a browser; otherwise you get the HTML and print it.

## Claude (claude.ai and desktop)

1. Turn on **Code execution and file creation** in settings.
2. **Customize > Plugins > Add > Add marketplace** and paste `https://github.com/Riuryk90/atril-editorial-reports`.
3. Install **Atril Editorial Reports**.

## Claude Code

```bash
claude plugin marketplace add Riuryk90/atril-editorial-reports
claude plugin install atril-editorial-reports@riuryk90-atril
```

## Codex (OpenAI)

```bash
codex plugin marketplace add Riuryk90/atril-editorial-reports
```

Then open Codex's plugin list and install **Atril Editorial Reports**. Alternative: copy `plugin/atril-editorial-reports/skills/atril-editorial-reports` into your project's `.agents/skills/`.

## Manual copy (any Agent Skills compatible agent)

Download the repository and copy `plugin/atril-editorial-reports/skills/atril-editorial-reports` into your agent's skills folder (Claude Code: `.claude/skills/`).

## ZIP

A ZIP of `plugin/atril-editorial-reports` works for **Upload plugin** (Claude) and for the OpenAI portal.

## Check and uninstall

Ask: "use the Atril skill on its benchmark sample data". To uninstall, remove the plugin from the same screen or delete the copied folder.
