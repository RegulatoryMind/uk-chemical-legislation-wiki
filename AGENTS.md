# AGENTS.md – schema of the UK Chemical Legislation Wiki

Instructions for AI assistants working in this repository. The repository follows Andrej Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern: immutable raw sources, an LLM-maintained wiki and this schema file. It is the UK sister of the EU and US Chemical Legislation Wikis and uses the same structure. The full operating guide is [`workflows/01-workflows-and-rules.md`](workflows/01-workflows-and-rules.md); keep this file consistent with it.

## Layers
1. `legal-texts/` – **immutable** Markdown conversions of UK legal texts (legislation.gov.uk revised texts: Acts, statutory instruments and retained EU regulations as they apply in Great Britain), in `core-horizontal/` and `industries/`, named `<short title> (raw text).md`. Never edit, rename, move or delete. They have no PDF pages: cite by article, regulation, section or Schedule paragraph.
2. `wiki/` – assistant-written pages: `index.md`, `overview.md`, `log.md`, `open-questions.md`, `sources/{Chemical core horizontal law, Chemical industries law}/`, `legislation/{Core horizontal, Industries}/`, `concepts/`, `entities/`, `analyses/{Core horizontal legislation (flat), Industries/<Industry>}/`.
3. `tools/` – `check_wiki.py` (quality checks). The HTML edition is published at https://legislationwiki.com/uk/chemicals/.

## Answering questions
- Read `wiki/index.md` first, then the relevant pages; open the legal text for detail.
- **Never answer from memory.** Cite wiki pages and the provision (Art. / reg. / s. / Sch.). Say clearly when the wiki does not cover something.
- **Always state the territory**: Great Britain (GB), Northern Ireland (NI, which often follows current EU law), England, Wales, Scotland – as the texts give it.
- The wiki is a research aid, not legal advice; point to legislation.gov.uk for the authoritative text.

## Conventions when writing
- Plain page titles; source summaries are `<short title> - summary`; "/" in legal numbers becomes "-". Never use `\ / : * ? " < > | [ ] # ^` in names.
- Obsidian wikilinks `[[Page Name]]` only; no folder prefixes. Legal texts are linked as `[[<short title> (raw text)|<short title>]]`. Inside table rows the alias pipe is escaped: `[[Page\|text]]`.
- Frontmatter on every page: type, title, status, jurisdiction (UK / GB / England and Wales / England …), reference, effective_date, last_verified, sources, tags (`core-horizontal` / `industry` + industry, topic and territory tags).
- Every factual claim cites a source page with the provision: `(Source: [[... - summary]], reg. 7(1))`, `Art. 5(2)`, `s. 34`, `Sch. 2 para. 4`. Claims about EU law cite the EU wiki in plain text: `(EU wiki: <page name>)`.
- Analysis pages open with a **Key takeaways** box. Each industry has three pages: start here (major requirements at a glance), alignment with core horizontal legislation (incl. "EU relationship and ecolabels"), deadlines and action checklist.
- Uncertain, inferred or calculated points go to `open-questions.md` or are marked "(interpretation)". Contradictions are flagged, never silently overwritten.
- No personal or confidential data. No feedback or contact boxes.
- After any change: append to `wiki/log.md`, update `wiki/index.md`, run `python tools/check_wiki.py`, and raise the version of the workflows and rules file.

## Workflows
Ingest, query, lint, parallel agents and versioning: [`workflows/01-workflows-and-rules.md`](workflows/01-workflows-and-rules.md). Writer brief: [`workflows/02-writer-brief-template.md`](workflows/02-writer-brief-template.md). Ready-made prompts: [`workflows/03-prompt-library.md`](workflows/03-prompt-library.md).
