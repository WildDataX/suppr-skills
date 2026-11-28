# suppr-skills

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](../License)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-open_standard-6E56CF.svg)](https://agentskills.io)

[简体中文](../README.md) · **English**

[Website](https://suppr.wilddata.cn) · [Pricing](https://suppr.wilddata.cn/pricing/api-credits) · [Developer docs](https://suppr.wilddata.cn/developers) · [API keys](https://suppr.wilddata.cn/api-keys)

> **Keywords:** pubmed search, biomedical literature search, semantic paper search, real citations, pmid, doi, impact factor, document translation, translate pdf keep layout, scanned pdf ocr translation, scientific formula translation, agent skill, claude code skill, codex skill, cursor skill

**Search real PubMed papers in plain language; translate whole documents without breaking the layout.** [Agent Skills](https://agentskills.io) for [Suppr (超能文献)](https://suppr.wilddata.cn): zero runtime dependencies, loaded on demand in Claude Code, Codex, Cursor, Antigravity, CodeBuddy / WorkBuddy, and any client supporting `SKILL.md`. Query PubMed in English or Chinese for verifiable PMIDs, DOIs, abstracts, journals, and impact factors, and translate whole PDFs (including scanned PDFs via automatic OCR), DOCX, PPTX, XLSX, HTML, and TXT up to 300MB with layouts, tables, images, and math formulas preserved in place.

## Try asking

- "Find clinical trials from the last 3 years on GLP-1 receptor agonists in HFpEF, with titles, PMIDs, DOIs, journals, years, and impact factors."
- "Use `deep` search mode to gather the 15 most relevant papers on how metformin modulates *Akkermansia muciniphila* in the gut microbiome."
- "Verify whether every reference in my draft manuscript actually exists on PubMed and fill in missing PMIDs and DOIs."
- "Translate `~/Documents/nejm-paper.pdf` into Simplified Chinese (`zh-cn`) with math formula optimization and full-document terminology consistency enabled."
- "Translate this scanned archival PDF `./archive-1998.pdf` into English."
- "Check the progress of translation task `02a6c6d1-...`, or stop it and refund the reserved credits."

## Features

- **Literature search (`suppr-search-articles`)**
  - **`basic` (default)**: Fast natural-language semantic search + AI relevance filtering (`5 + 0.25 × topk` credits, rounded up; `5` credits flat when `auto_select: false`).
  - **`deep`**: Multi-perspective query decomposition and cross-route reranking (`15 + 0.5 × topk` credits, rounded up; AI filtering always enabled).
  - **Unified `topk` (`1`–`100`, default `20`)**: Candidate recall budget; returns up to `topk` high-relevance papers after AI filtering.
- **Layout-preserving document translation (`suppr-translate`, up to 300MB)**
  - **Original format preserved**: PDF, DOCX, PPTX, XLSX, HTML, and TXT come back in the same format without flooding the conversation context.
  - **Scanned PDFs & empty-file guard**: Scanned PDFs are OCR-translated automatically (`30` credits/page); files without translatable text are rejected before charging (`code: 9331`).
  - **Formulas, terminology & 152 languages**: Optional `optimize_math_formula` (`+10` credits/page on text-layer PDFs) and `keep_entity_consistency`, auto source detection (`from_lang=auto`), 152 languages, and automatic credit refund on failure or `/stop`.

## Get a key

Sign up and create an API key (`sk-...`) at <https://suppr.wilddata.cn/api-keys>.

Save it once in `~/.config/suppr/.env` (shared with [suppr-mcp](https://github.com/WildDataX/suppr-mcp)):

```bash
mkdir -p ~/.config/suppr && (umask 077 && echo 'SUPPR_API_KEY=sk-your_key' > ~/.config/suppr/.env)
```

## Install

Paste this to your agent:

> Install the Suppr skill by following the instructions at https://suppr.wilddata.cn/install/skill-install.md

<details open>
<summary><b>Claude Code</b> (plugin)</summary>

```text
/plugin marketplace add WildDataX/suppr-skills
/plugin install suppr-skills@suppr-skills
```
</details>

<details>
<summary><b>OpenAI Codex / Universal ~/.agents/skills</b></summary>

```bash
git clone https://github.com/WildDataX/suppr-skills.git /tmp/suppr-skills
mkdir -p ~/.agents/skills
cp -R /tmp/suppr-skills/skills/suppr-search-articles /tmp/suppr-skills/skills/suppr-translate ~/.agents/skills/
rm -rf /tmp/suppr-skills
```
</details>

## Skills

| Skill | Command | What it does |
| --- | --- | --- |
| [`suppr-search-articles`](../skills/suppr-search-articles/SKILL.md) | `/suppr-search-articles` | Search PubMed in natural language (`basic` or `deep` mode) and return verifiable PMIDs, DOIs, abstracts, journals, and impact factors. |
| [`suppr-translate`](../skills/suppr-translate/SKILL.md) | `/suppr-translate` | Layout-preserving document translation (PDF with scanned OCR, DOCX, XLSX, PPTX, TXT, HTML) with formula optimization, terminology consistency, polling, and cancellation refund. |

## Links

- [Suppr](https://suppr.wilddata.cn) · [API Pricing](https://suppr.wilddata.cn/pricing/api-credits) · [Developer docs](https://suppr.wilddata.cn/developers)
- Machine-readable docs: [llms.txt](https://suppr.wilddata.cn/llms.txt) · [docs.md](https://suppr.wilddata.cn/developers/docs.md) · [OpenAPI 3.0](https://api.suppr.wilddata.cn/v1/openapi.json)
- [suppr-mcp](https://github.com/WildDataX/suppr-mcp) — the same capabilities as an MCP server

## License

[MIT](../License) © WildData
