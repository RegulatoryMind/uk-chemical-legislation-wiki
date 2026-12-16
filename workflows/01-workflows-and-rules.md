---
title: UK Chemical Legislation Wiki - workflows and rules
version: 1.1
last_updated: 2026-12-16
---

# UK Chemical Legislation Wiki – Workflows and Rules

> The operating guide for building and maintaining this wiki with an AI assistant. Give this file (or [AGENTS.md](../AGENTS.md), its short version) to your assistant before any change. It works with any assistant that can read and write files (Claude Code, GitHub Copilot, Cursor, Codex …). It mirrors the rules of the EU and US Chemical Legislation Wikis, adapted to UK law (GB / NI / England and Wales territory, retained EU law, provisions instead of PDF pages). The maintainer's versioned master copy of these rules is kept outside the repository; keep the two consistent.

**Roles** – **Maintainer**: the human expert who chooses sources, asks questions and takes decisions. **Assistant**: the AI that writes and maintains the wiki pages.

## 1. Purpose
A compounding knowledge base on **UK chemical legislation** for chemical formulators, suppliers and regulatory experts. Two layers:
- **Core horizontal legislation** – laws that apply to chemicals whatever the sector: UK REACH (retained Regulation (EC) No 1907/2006) with the EU-exit SI 2019/758, the 2021 amendment SI and the REACH Enforcement Regulations 2008; GB CLP (retained Regulation (EC) No 1272/2008) and the chemicals EU-exit SI 2019/720; the GB BPR; the General Product Safety Regulations 2005; worker protection (HSWA 1974, MHSWR 1999, COSHH, lead, asbestos, DSEAR); major accidents (COMAH) and carriage of dangerous goods (CDG 2009); POPs, PIC, mercury, F-gas and ODS; security controls (Poisons Act 1972, Misuse of Drugs Act 1971, Criminal Justice (International Co-operation) Act 1990, Explosives Act 1875 and Explosives Regulations 2014, Chemical Weapons Act 1996); waste (EPA 1990, Hazardous Waste Regulations 2005, Waste Regulations 2011, Environment Act 2021); environmental permitting, water and environmental damage (EPR 2016, PPC Act 1999, Environmental Damage Regulations 2015, Water Industry Act 1991, Water Resources Act 1991, Water Supply (Water Quality) Regulations 2016).
- **Industry (sector) legislation** – 15 industries whose sector laws build on, replace, exclude or tighten the core laws.

The legal texts contain **no ecolabel legislation**, so there is no voluntary layer (the EU Ecolabel is covered in the EU Chemical Legislation Wiki; UK pages mention it only as a plain-text pointer).

**Territory matters:** most retained EU regulations now apply in **Great Britain (GB)**, while **Northern Ireland (NI)** often follows current EU law; several SIs apply to England, or England and Wales, only. Every page states the territory the texts give.

Built from official UK texts (legislation.gov.uk revised texts, converted from HTML/XML to Markdown), using Andrej Karpathy's **[LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)**. **Research aid, not legal advice.** Confirm critical points on legislation.gov.uk.

## 2. Repository layout
| What | Location |
|---|---|
| Legal texts in Markdown (immutable) | `legal-texts/core-horizontal/` and `legal-texts/industries/` |
| Wiki pages (assistant-owned) | `wiki/` |
| Short schema for AI assistants | `AGENTS.md` (+ `CLAUDE.md` pointer) |
| Workflows, writer brief, prompts | `workflows/` |
| Tools | `tools/check_wiki.py` |
| Working files of parallel ingests | `contrib/` (brief, page registry, contribution files; not published) |
| Original HTML/XML downloads | outside the repository (the Markdown files keep the source URL) |
| HTML edition | published at [legislationwiki.com/uk](https://legislationwiki.com/uk/chemicals/); not part of the repository |

The repository root is an Obsidian vault.

## 3. The three layers
1. **`legal-texts/`** – immutable. Never edit, rename, move or delete a text (except to fix a conversion error, which is logged). New texts are added as new files named `<short title> (raw text).md`.
2. **`wiki/`** – written by the assistant; the maintainer reads, asks and decides.
3. **`AGENTS.md` + `workflows/`** – schema and rules; every structural decision is recorded here.

## 4. Wiki structure
```
wiki/
├── index.md · overview.md (synthesis, GB/NI/EU, combined timeline, known gaps) · log.md (append-only) · open-questions.md (numbered, grouped by area)
├── sources/
│   ├── Chemical core horizontal law/   one "<short title> - summary.md" per legal text
│   └── Chemical industries law/
├── legislation/
│   ├── Core horizontal/                one page per core act
│   └── Industries/                     one page per sector act (incl. the retained Detergents Regulation and the
│                                       plant protection acts, whose texts sit in the core folder)
├── concepts/           cross-cutting topics + "Acronyms and glossary"
├── entities/           authorities, regulators, conventions
└── analyses/
    ├── Core horizontal legislation/    flat, in this order:
    │     start here · overview of decision-making bodies and timeline · how the core laws fit together ·
    │     deadlines and action checklist · UK and EU divergence - Great Britain, Northern Ireland and the EU ·
    │     topic analyses A–Z (environmental permitting/water/damage; GB BPR; GB CLP; major accidents and transport;
    │     security controls; trade and environmental controls; UK REACH; waste; worker protection)
    └── Industries/                     Industries - start here · alignment matrix with core horizontal legislation
        └── <Industry>/                 three pages per industry
```
**Industries (15):** Detergents and cleaning products · Cosmetics and personal care · Food contact materials · Packaging · Food chain hygiene and residues · Drinking water and water treatment · Agrochemicals and fertilisers · Paints, coatings and solvents · Electrical and electronic equipment and batteries · Automotive · Construction products · Medical devices · Medicinal products · Toys · Textiles. (No pulp, paper and board: there is no UK text for it yet.)

**Each industry folder has three pages:**
1. **`<Industry> - start here`** – industry in one paragraph (GB/NI scope); **Major requirements at a glance** (Requirement | Legal basis | Who must comply | When | Core law it relies on; 8–15 rows); reading order; question-to-page table; detailed pages; bodies; EU and ecolabel link (plain text).
2. **`<Industry> - alignment with core horizontal legislation`** – **Alignment map** (Core law | Relationship | How the sector law uses or interprets it | Sector-law provision | Practical consequence); **Interpretation insights**; **EU relationship and ecolabels** (EU counterpart acts and whether GB mirrors or diverges; NI position where stated); gaps and frictions; what to check when a core law changes.
3. **`<Industry> - deadlines and action checklist`** – timeline (Date | What happens | Legal basis | Source) and a `- [ ]` checklist grouped *Now / Next 12 months / Later*.

**Relationship codes:** Builds on · Lex specialis · Excluded from core law · Stricter than core law · Parallel · Trigger.

**Adding a new industry:** a new folder with the three pages, a row in *Industries - start here* and in the alignment matrix. **Adding a major core law:** a legislation page and, if it is a new topic, a topic analysis in the core group; keep its industry table in line with the industry alignment pages and add it to *UK and EU divergence*.

## 5. Page rules
- **File names:** plain titles; source summaries are exactly `<short title> - summary.md` (keep truncated names as they are); "/" in legal numbers becomes "-"; never `\ / : * ? " < > | [ ] # ^`.
- **Links:** Obsidian wikilinks `[[Page Name]]` / `[[Page Name|text]]` only; no folder prefixes, no `.md`, no Markdown links between wiki pages. Source summaries link their legal text as `[[<short title> (raw text)|<short title>]]`. Inside table rows escape the alias pipe: `[[Page\|text]]`. EU and US wiki pages are mentioned as plain text only.
- **Frontmatter** on every page:
```
---
type: source | legislation | concept | entity | analysis | hub
title:
status: in force | amended | partly in force | revoked | repealed | prospective | guidance | n/a
jurisdiction: UK | GB | England and Wales | England | ...
reference: (e.g. S.I. 2019/758; Regulation (EC) No 1907/2006 as retained in GB)
effective_date:
last_verified: YYYY-MM-DD
sources: [[source page]], ...
tags: [core-horizontal | industry, <industry tag>, <topic tags>, <territory tags>]
---
```
- **Legislation pages:** group note `> **Group:** Core horizontal legislation | Industry: <industry>. **New to this area?** Start at [[...]]. Acronyms: [[Acronyms and glossary]]`; sections: in one paragraph; scope, territorial extent and exclusions; key obligations (table with provision and date); definitions; dates and deadlines; amendments and what supersedes what (incl. EU-exit amendments and revocations); how it links to core horizontal legislation (sector acts) or how sector laws build on it (core acts); EU counterpart and divergence; relevance for formulators and suppliers; related acts.
- **Analysis pages:** directly under the H1 a **Key takeaways** blockquote: one italic "What this page is for" line, then 3–5 bold-labelled bullets (Status · Impact on products, labels or dossiers · Deadlines · Link to core law · Open risk). Grounded in the page, no citations inside the box; refresh it whenever the page changes.
- **Citations:** every factual claim: `(Source: [[<short title> - summary]], reg. 7(1))`, `Art. 5(2)`, `s. 34`, `Sch. 2 para. 4`; add the amending SI where relevant. Source summaries cite the legal text the same way. Claims about EU law cite the EU wiki in plain text: `(EU wiki: <page name>)`.
- **Accuracy:** exact provisions, values and dates; **never rely on the assistant's memory**. Uncertain, inferred or calculated points go to `open-questions.md` or are marked "(interpretation)". Record whether a text is a revised text (and up to when) or an "as made" text, and whether provisions are prospective, revoked or repealed.
- **Contradictions:** flag, never silently overwrite; mark old claims "superseded by … (date)".
- **One page per topic;** for overlaps add `> **Main page for this topic:** [[...]]`.
- **Keep the navigation pages current on every ingest** (start pages, decision-making overview, UK and EU divergence page, alignment matrix, deadline checklists, timelines incl. the combined timeline in `overview.md`).
- **Language:** English; keep the original legal titles and reference numbers. **Privacy:** no personal data, no internal company information, no feedback or contact boxes.
- **Renaming breaks wikilinks:** change `title` and H1 instead, unless all links are rewritten in the same pass.

## 6. Adding legal texts
1. Download the revised text from legislation.gov.uk (the `/data.htm` or `/data.xml` version of the whole Act or SI).
2. Convert HTML/XML to Markdown keeping headings, F-notes (textual amendments), extent markers (E+W+S, N.I. …) and tables. Put `# <title>`, `**Source URL:**` and `**Source title:**` at the top.
3. Name the file `<short title> (raw text).md` and save it in `legal-texts/core-horizontal/` or `legal-texts/industries/`; add it to `legal-texts/README.md`.
4. Spot-check headings, provision numbers, a few tables and the end of the file. For large texts make a clean reading copy with the hyperlinks stripped for the writers (not published).

## 7. Ingest workflow
*Trigger: the maintainer adds texts and says "Ingest".*
1. **Find new texts:** a text is new when `wiki/sources/<folder>/` has no `<short title> - summary.md` (`python tools/check_wiki.py` lists them). A newer revised version of an existing text replaces it only after the maintainer confirms; log it.
2. **Check each text:** which act it really contains (file names can promise more, be misnamed or be revoked stubs), revised or "as made", territorial extent markers, prospective provisions, garbled tables or images, duplicates. Record findings in the summary and `open-questions.md`.
3. **Read the hubs** (`index`, `overview`, `open-questions`).
4. **Write source summaries** (identity; structure; key content; UK-specific changes such as EU-exit amendments; key dates; relevance; links core ↔ industry; transcription notes; related pages).
5. **Create or update knowledge pages**; add each new act to its group and each sector act to its industry's three pages, the alignment matrix and the divergence page.
6. **Update the hubs:** `index.md`, `overview.md` (synthesis + combined timeline), `log.md` (`## [YYYY-MM-DD] ingest | <title>`), `open-questions.md` (new numbered items), *Acronyms and glossary*.
7. **Keep changes focused** (about 25 existing pages at most per ingest).
8. **Lint:** `python tools/check_wiki.py` – 0 broken links, 0 duplicates, frontmatter complete, Key takeaways on every analysis page, no orphans.
9. **Update the rules** (this file, `AGENTS.md` if structure changed, the maintainer's versioned master copy) and **report**: texts ingested, pages created/updated, new open questions, check results.

## 8. Large ingests with parallel AI agents
For more than ~15 new texts (the first build of this wiki used 14 parallel content writers and 3 integration writers):
1. Write a **page registry** (`contrib/REGISTRY.md`: every page and the writer that owns it).
2. Give every writer the same **[writer brief](02-writer-brief-template.md)**. Each writes only its own pages plus `contrib/<ID>.md` (index lines, acronyms, open questions, timeline events, overview paragraph, core alignment notes, EU divergence notes, notes for the integrator).
3. **Cross-link pass:** apply the notes for other writers.
4. **Integration pass:** navigation pages (core start, decision-making bodies, how the core laws fit together, deadlines, UK and EU divergence; Industries start; alignment matrix), then merge the contribution files into the hubs (index, open questions, glossary, combined timeline).
5. `python tools/check_wiki.py`; fix everything it reports.

## 9. Query workflow
Read `index.md`, then the relevant pages; open the legal text for detail. Answer with citations (page + provision) and say whether the rule applies in GB, NI, England or Wales. Mention the EU Chemical Legislation Wiki when the EU position matters. Offer to save valuable answers as an analysis (index, log, Key takeaways, rules version).

## 10. Lint workflow
On request (e.g. monthly or after an ingest): contradictions; stale or superseded claims (revised texts that have moved on, revoked SIs); compliance dates now passed; orphan pages; missing pages for mentioned concepts; missing cross-references; instruments listed as "not in the legal texts" that could be added (see the overview's known gaps). Fix, log, run `python tools/check_wiki.py`, raise the version.

## 11. Versioning and the log
- `wiki/log.md` is append-only: `## [YYYY-MM-DD] <ingest | lint | analysis | structure> | <title>`, with texts, pages created/updated and decisions.
- After every change, raise the version of the rules: minor (1.0 → 1.1) for content and rule changes, major (1.x → 2.0) for a structural change; update `version`/`last_updated` and the change history.
- With Git, commit after every ingest (`ingest: <what>`).

## 12. Relationship with the EU and US wikis
The [EU Chemical Legislation Wiki](https://github.com/RegulatoryMind/eu-chemical-legislation-wiki) and the [US Chemical Legislation Wiki](https://github.com/RegulatoryMind/us-chemical-legislation-wiki) are separate repositories with the same structure. The UK wiki compares with the EU wiki in plain text (`EU wiki: <page>`) and never copies its pages. The EU Ecolabel section has no UK counterpart.

## 13. Current status (ver.1.1)
- **Legal texts:** 67 (41 core horizontal, 26 industries), legislation.gov.uk revised texts.
- **Wiki pages:** 269 – 67 source summaries, 67 legislation pages, 55 concepts (incl. *Acronyms and glossary* with 280 acronyms), 15 entities, 61 analyses (14 core, 2 cross-industry, 45 industry pages for 15 industries), 4 hubs (combined timeline of 400 events; 270 open questions).
- **Known caveats** (details in `open-questions.md`): some texts are older snapshots or "as made" versions; some files are misnamed or partial (e.g. a revoked packaging-waste stub, the England-only Environmental Damage Regulations); several instruments the texts rely on are not included (e.g. GB F-gas and ODS regulations, the GB mandatory classification list, the GB plastics Union list, the Construction Products Regulation, food hygiene and MRL regulations, packaging EPR 2024); some tables are images or garbled.

## 14. Change history
| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-15 | First version, modelled on the EU rules and adapted to UK law. 67 legal texts; first build by 14 parallel content writers and 3 integration writers: 269 pages, 270 open questions, 280 acronyms, 400 timeline events. |
| 1.1 | 2026-12-16 | Public GitHub edition: legal texts moved to `legal-texts/` as `<short title> (raw text).md`, local cross-reference links in the texts reduced to plain text, source summaries relink their text, "Key takeaways" box title; README, AGENTS.md, licence, writer brief, prompt library and `tools/check_wiki.py` added. |
