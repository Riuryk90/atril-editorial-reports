<p align="center"><img src="docs/brand/banner.svg" alt="Atril Editorial Reports" width="100%"></p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="https://github.com/Riuryk90"><img src="docs/brand/author.svg" alt="Designed and developed by Wincenth Matthews Muñoz" width="480"></a></p>

<p align="center">
<a href="https://riuryk90.github.io/atril-editorial-reports/"><b>Website</b></a> ·
<a href="https://riuryk90.github.io/atril-editorial-reports/wizard/index.html"><b>Prompt Builder</b></a> ·
<a href="docs/GALLERY.md">Gallery</a> ·
<a href="docs/INSTALL.md">Installation</a> ·
<a href="docs/PROMPT-LIBRARY.md">Prompt library</a> ·
<a href="docs/CAPABILITIES.md">Capabilities</a>
</p>

> [!IMPORTANT]
> **Community 1.0.0.** Reports are calculated and written by a language model. The skill asks it to trace and recheck every figure, but **this does not guarantee the report is correct**: review it before use. It is not financial, legal or investment advice, and it does not audit or certify anything.

Atril is an **instructions-only** Agent Skill that turns **your own data** and a plain-language request into an editorial corporate report: landscape A4 (or US Letter) with cover, executive summary, answer index, one question and one conclusion per page, self-explanatory charts, priorities, method and back cover. It installs no programs and connects to no services. Reports are written in your language; the built-in guidance and examples are in Spanish.

## What you get

| File | Purpose |
|---|---|
| `informe.html` | The self-contained report (no external resources) |
| `informe.pdf` | When your assistant can run a browser; otherwise print it from the HTML |
| `revision.md` | Review sheet with a **Decision** column for a person to fill in |
| `cifras.csv` | Where every figure comes from: source or formula |

## What it looks like

<table>
<tr><td width="33%"><img src="docs/gallery/01-portada.png" alt="Cover"></td><td width="33%"><img src="docs/gallery/02-resumen.png" alt="Summary"></td><td width="33%"><img src="docs/gallery/05-cascada.png" alt="Waterfall"></td></tr>
</table>

[See the gallery](docs/GALLERY.md) · [Benchmark (PDF, Claude)](docs/downloads/benchmark.pdf) · [Financial statements (PDF, Codex)](docs/downloads/estados-financieros.pdf) · fictitious data, in Spanish

## Report structure

1. Cover: logo (if you provide one), period and title.
2. Executive summary.
3. Answer index: each question with its short conclusion and page.
4. One question per page: a headline that concludes, evidence (chart or table), reading and implication.
5. Priorities.
6. Method and limits, with the AI-use statement.
7. Back cover.

## Quick install

**Claude (claude.ai or desktop):** turn on code execution; in **Customize > Plugins > Add marketplace** paste `https://github.com/Riuryk90/atril-editorial-reports` and install **Atril Editorial Reports**.

**Claude Code:**

```bash
claude plugin marketplace add Riuryk90/atril-editorial-reports
claude plugin install atril-editorial-reports@riuryk90-atril
```

**Codex / ChatGPT and other options:** see the [installation guide](docs/INSTALL.md).

## Quick start

Attach your data and ask, for example:

```text
Use Atril. From these two periods, prepare a commercial benchmark of my bank against its
competitors for management: A4 landscape, ten content pages, with charts. Write it in English.
```

The [Prompt Builder](https://riuryk90.github.io/atril-editorial-reports/wizard/index.html) assembles a request for you; it runs in your browser and sends nothing.

## What it is for

Competitive benchmarks, period comparisons, financial statements, indicator series, management, operations, sustainability or board reports. It is **not** for writing without data, or for approving, auditing or certifying.

Fictitious sample data lives in [`ejemplos/`](plugin/atril-editorial-reports/skills/atril-editorial-reports/ejemplos).

## Privacy and limits

Your files are processed by the AI assistant you use, under its terms. The skill sends nothing on its own. See [privacy](PRIVACY.md) and [known limitations](docs/LIMITATIONS.md).

## Troubleshooting

| Problem | Fix |
|---|---|
| No PDF | Turn on code execution, or open `informe.html` in Chrome or Edge and print: landscape, no margins, background graphics on |
| A page is cut off or half empty | "Check page N and adjust the text or layout" |
| The skill does not start | Name it: "use the Atril skill" |
| I want photographs | Attach your own, with the right to use them; otherwise pages use abstract compositions |

## Documentation

[Installation](docs/INSTALL.md) · [Capabilities](docs/CAPABILITIES.md) · [Prompts](docs/PROMPT-LIBRARY.md) · [Gallery](docs/GALLERY.md) · [Publishing](docs/PUBLISHING.md) · [Compatibility](docs/COMPATIBILITY.md) · [Limitations](docs/LIMITATIONS.md) · [Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

## License and author

[MIT](LICENSE) © 2026 **Wincenth Matthews Muñoz** ([Riuryk90](https://github.com/Riuryk90)). The license grants no rights over third-party marks or material you add to your reports.
