# Publishing to the directories

[Español](PUBLISHING.es.md) · **English** · [Back to README](../README.md)

These steps are done by **the account owner**: they include accepting legal terms. Publishing costs nothing beyond the plan you already have; if a step asks for payment, stop.

## Anthropic (Claude)

1. Open <https://claude.ai/directory/manage> with a paid plan and GitHub connected.
2. **Submit > Plugin** and fill in:

| Field | Value |
|---|---|
| Plugin name | `atril-editorial-reports` |
| Display name | `Atril Editorial Reports` |
| Repository | `Riuryk90/atril-editorial-reports` |
| Plugin path | `plugin/atril-editorial-reports` |

3. Press **Validate**. If there is a finding, do not submit: copy it and fix it first.
4. Example prompts:

1. Benchmark my bank against its competitors using these two periods, ten pages.
2. From this quarterly series, show the trend, unusual changes and seasonality.
3. Turn these two years of financial statements into a board report.

5. Support: `https://github.com/Riuryk90/atril-editorial-reports/issues`. Privacy: `https://github.com/Riuryk90/atril-editorial-reports/blob/main/PRIVACY.md`.
6. Read the directory terms (indemnity, licence to show name and documentation, removal at any time) before accepting.
7. Disclose the use: it builds reports from data, which may be financial, requires human review and is not advice.

## OpenAI (ChatGPT and Codex)

1. At <https://platform.openai.com/plugins> complete developer **identity verification**.
2. Create a **Skills only** submission and upload [the plugin ZIP](downloads/atril-editorial-reports.zip).
3. Listing: name `Atril Editorial Reports`; short description `Editorial reports from data`; logo `.claude-plugin/icon.png`; the three prompts above (128 characters each at most).
4. Privacy and support links as above.

**Known risk:** OpenAI may reject plugins that add nothing the model does not already do. The case for it: fixed structure, design system, figure register and review sheet. Not guaranteed.

## Not guaranteed

Each directory's reviewers decide. Meanwhile anyone can install the plugin from this repository.
