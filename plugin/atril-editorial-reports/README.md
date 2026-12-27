# Atril Editorial Reports

Turn your own figures into a corporate report that reads like an editorial: cover, executive summary, an index of answers, one question and one conclusion per page, charts that explain themselves, priorities, method and back cover. Landscape A4 (US Letter on request).

This plugin is **instructions only**: Markdown guidance, a CSS and page template written inside Markdown, sample data and preview images. It contains no programs, hooks, or connectors.

*En español:* convierte sus cifras en un informe corporativo editorial. Entregue una tabla y diga para quién es; recibirá el informe, una hoja de revisión y el registro de cada cifra usada.

## Install

In Claude Code:

```
/plugin install atril-editorial-reports --marketplace Riuryk90/atril-editorial-reports
```

In claude.ai or Claude Desktop, add `https://github.com/Riuryk90/atril-editorial-reports` as a plugin marketplace and install it from there.

## How to use

Attach or paste your data and ask in plain language. Three examples:

- *Prepara un benchmark comercial de mi banco frente a sus competidores con estos dos períodos, A4 horizontal, diez páginas de contenido, para la gerencia.*
- *Con esta serie trimestral, muestra la evolución, los cambios inusuales y si hay estacionalidad. Seis páginas.*
- *Turn these two years of financial statements into a board report in English: what changed, why it matters, what to decide.*

You receive `informe.html`, `informe.pdf` when the assistant can render a browser page, `revision.md` (a decision column for a person to fill in) and `cifras.csv` (where every figure comes from).

## What data it sends

The plugin itself sends nothing: it has no code and no network access. Your files are read by the AI assistant you use, under that provider's terms and privacy policy. Share only what you are allowed to share.

## Limits and human review

Figures and wording are produced by a language model. The skill asks it to trace and recheck every number, but **this does not guarantee the report is correct**. A person must review it before it is used. It is not financial, legal, accounting or investment advice, and it does not audit or certify anything. State that AI was used when you share a report.

## Troubleshooting

- **No PDF:** turn on code execution in your assistant, or open `informe.html` in Chrome or Edge and print to PDF (landscape, no margins, background graphics on).
- **A page is cut or has empty space:** ask "revisa la página N: corta el texto o ajusta la composición".
- **The skill does not start:** name it: "usa la skill Atril Editorial Reports".
- **Photos:** attach your own and say you have the right to use them; otherwise pages use abstract drawings.

## Support, privacy and license

Questions and problems: <https://github.com/Riuryk90/atril-editorial-reports/issues>. Privacy: [PRIVACY.md](https://github.com/Riuryk90/atril-editorial-reports/blob/main/PRIVACY.md). MIT license. Created by Wincenth Matthews Muñoz.
