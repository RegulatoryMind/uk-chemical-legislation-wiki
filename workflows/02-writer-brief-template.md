# Writer brief template – UK Chemical Legislation Wiki

> Give this brief to every AI writer (one assistant, or several parallel agents on a large ingest – see section 8 of [01-workflows-and-rules.md](01-workflows-and-rules.md)). Replace the `<…>` placeholders. This is the brief used for the first build of this wiki, with local paths made generic.

You are one of several parallel writers building an Obsidian-style Markdown wiki ("LLM Wiki" pattern, Karpathy) on UK chemical legislation for chemical formulators, suppliers and regulatory experts. It is the UK sister of the existing "EU Chemical Legislation Wiki" and follows the same design. Readers: regulatory and product people who need to understand quickly what each UK law requires, where Great Britain (GB) and Northern Ireland (NI) differ, and how industry (sector) laws build on the core horizontal chemical laws (UK REACH, GB CLP, GB BPR, POPs, PIC, worker protection, waste, environment ...). The wiki is a research aid, not legal advice.

Today is <YYYY-MM-DD>. NEVER rely on memory for content: write only what the raw text says, with exact article/regulation/section numbers, values and dates. Anything uncertain, inferred or calculated goes to your contribution file as an open question (and may be stated in a page only when marked "(interpretation)").

## Paths (shared workspace; write files directly; never move or rename files)
- Page registry: `contrib/REGISTRY.md`. Create ONLY the pages assigned to your ID there (plus the source summaries for your legal texts). Link freely to any page name in the registry. Do not create pages owned by others; put points for them in your contribution file.
- Legal texts (read-only, NEVER edit): `legal-texts/core-horizontal/*.md` and `legal-texts/industries/*.md`.
- Clean reading copies (same file names, hyperlinks stripped, much smaller – READ THESE): `contrib/clean/<same folder>/*.md`.
- Write wiki pages to `wiki/<folder>/<Page Name>.md`; your contribution file to `contrib/<YOUR ID>.md`.
- EU wiki reference pages (read-only, for comparison with the EU equivalent): a local copy of the EU Chemical Legislation Wiki (https://github.com/RegulatoryMind/eu-chemical-legislation-wiki). Useful style examples: "Detergents and cleaning products - alignment with core horizontal legislation", "Core horizontal legislation - start here", "REACH - registration, SVHC, authorisation and restriction quick guide".

## About the raw texts (important)
- They are legislation.gov.uk "revised" (consolidated) texts converted from HTML/XML to Markdown. There are NO PDF pages. Each file starts with "Source URL", "Source title" and sometimes "XML modified date". Textual amendments appear as "F1", "F2" ... notes ("Words in reg. 3 substituted (31.12.2020) by S.I. 2019/758, ..."); "Prospective" marks provisions not yet in force; extent markers such as "E+W+S", "E+W+S+N.I.", "E+W", "E" appear after headings: use them to state territorial extent (England / Wales / Scotland / Northern Ireland).
- Retained EU regulations (UK REACH, GB CLP, GB BPR, PIC, POPs, mercury, detergents, cosmetics, FCM, contaminants, PPP) are the EU text as it applies in GB, amended by UK EU-Exit SIs ("Agency" = HSE, "the Secretary of State", "Great Britain", "appropriate authority" ...). Record what the UK amendments changed versus the EU original where the F-notes show it.
- Check and report: which act a file really contains (some names promise more or are misnamed, e.g. "Manufacture and Storage of Explosives Regulations 2014" holds "The Explosives Regulations 2014"; "Producer Responsibility Obligations (Packaging Waste) Regulations 2007" is a revoked stub of a few lines; "Environmental Damage (Prevention and Remediation) Regulations 2015" is the England regulations; long Acts may contain only some Parts), whether the text is revised/consolidated and up to which date, whether provisions are prospective, repealed or revoked, garbled tables.
- Reading large files: do not read multi-MB files end to end. Use Python/grep on the clean copies: list headings ("### ", "## "), find "Article N", regulation/section numbers, "come into force", "revoked", "Prospective", "Great Britain", "Northern Ireland", "Schedule", deadlines ("by [date]", "before"), tables. Read the provisions that matter in full. For huge annexes (CLP Annex VI, cosmetics annexes, contaminants annex) describe the structure, give counts and a few examples, and say the page was summarised from structure.

## Naming and links
- Source summary for legal text "X (raw text).md" is named "X - summary" (drop " (raw text)"; keep everything else exactly, even truncated names such as "... (retained EU R - summary"). Summaries go to `wiki/sources/<raw folder name>/` (the legal-text folder decides, even for sector acts: core-horizontal → "Chemical core horizontal law", industries → "Chemical industries law").
- Source summaries link their legal text as `[[X (raw text)|X]]` (in table rows `[[X (raw text)\|X]]`). NEVER put "[" or "]" inside a wikilink or a file name.
- Other pages: exactly the registry names. Plain titles; replace "/" in legal numbers with "-". Never use \ / : * ? " < > | [ ] # ^ in names.
- Links: plain Obsidian wikilinks `[[Page Name]]` or `[[Page Name|shown text]]`; no folder prefixes, no .md, no Markdown links between wiki pages. External URLs only if they appear in the raw text.
- EU wiki pages are in a different vault: mention them as plain text, e.g. "EU counterpart: Detergents Regulation (EU) 2026/405 (EU Chemical Legislation Wiki page "Detergents Regulation (EU) 2026-405")" - never as [[wikilinks]].

## Citations (every factual claim)
- Knowledge pages: `(Source: [[X - summary]], Art. 5(2))`, `(Source: [[X - summary]], reg. 7(1))`, `(Source: [[X - summary]], s. 34(1))`, `(Source: [[X - summary]], Sch. 2 para. 4)`; add the amending SI if relevant ("as amended by S.I. 2019/758").
- Source summaries cite the legal text the same way: `(Source: [[X (raw text)|X]], reg. 7(1))`.
- Claims about EU law taken from the EU wiki reference pages: `(EU wiki: <page name>)`.

## Frontmatter (every page)
```
---
type: source | legislation | concept | entity | analysis
title: <Page Name>
status: in force | amended | partly in force | revoked | repealed | prospective | guidance | n/a
jurisdiction: UK | GB | England and Wales | England | <as the text says; e.g. "GB (NI: EU law applies)">
reference: <e.g. S.I. 2019/758; or "Regulation (EC) No 1907/2006 as retained in GB">
effective_date: <YYYY-MM-DD or n/a>
last_verified: <YYYY-MM-DD>
sources: [[<summary page>]], [[...]]
tags: [<core-horizontal | industry>, <industry tag>, <topic tags>, <territory tags gb / ni / england / wales / scotland>]
---
```
Industry tags: detergents, cosmetics, food-contact, packaging, food-chain, drinking-water, agrochemicals, paints-coatings, electronics, automotive, construction, medical-devices, medicinal-products, toys, textiles. Topic tags e.g. uk-reach, gb-clp, gb-bpr, worker-protection, waste, environment, security, trade-controls, eu-exit.

## Page templates
### Source summary ("X - summary")
H1 = page name. Then `**Raw file:** [[X (raw text)|X]] · source: legislation.gov.uk revised text · raw folder: <Chemical core horizontal law | Chemical industries law>`. Sections: Identity (type: Act / SI / retained EU regulation; number (c. / S.I.); made / laid / in force dates; what it amends, revokes or implements; revised-text date or latest amendment shown; territorial extent); Structure (Parts, regulations/sections/articles, Schedules/Annexes); Key content (bullets with exact provisions, values, dates, each cited); UK-specific changes (EU-exit amendments: who replaced the Commission/ECHA, GB vs NI scope, new deadlines); Key dates; Relevance for chemical formulators and suppliers; Links to other legislation (core <-> industry); Transcription and content notes (partial/misnamed/revoked files, prospective provisions, garbled tables); Related pages. 60-150 lines; a revoked stub can be short.

### Legislation page
H1 = page name. Directly under the H1: `> **Group:** Core horizontal legislation | Industry: <industry>. **New to this area?** Start at [[<matching start page>]]. Acronyms: [[Acronyms and glossary]]`. Sections: In one paragraph; Scope, territorial extent (GB / NI / E / W / S) and exclusions; Key obligations (table: Obligation | Who | Provision | Date); Key definitions; Dates and deadlines (table); Amendments and what supersedes what (incl. EU-exit amendments, revocations); How it links to core horizontal legislation (sector acts: each core law it references, defers to, excludes or tightens, with provision) OR How sector laws build on it (core acts); EU counterpart and divergence (EU act name as plain text, and what differs, only where the texts show it); Relevance for chemical formulators and suppliers; Related acts. 70-160 lines.

### Concept and entity pages
H1 = page name; group note as above (use "Concept" or "Entity" in place of the group if cross-cutting); what it is; legal basis per act (table with provisions); how it works in practice (cited); GB vs NI vs EU notes; related pages. 40-100 lines.

### Analysis pages
Directly under the H1 a **Key takeaways** blockquote, exactly:
```
> **Key takeaways**
> *What this page is for: <one line>.*
> - **Status:** ...
> - **Impact on products, labels or dossiers:** ...
> - **Deadlines:** ...
> - **Link to core law:** ...
> - **Open risk:** ...
```
(3-5 bullets with bold labels, grounded in the page, no citations inside the box.) Then the body, with citations.

Core topic analysis pages: purpose; the laws covered (table); how it works step by step; obligations by role (manufacturer, importer, downstream user/formulator, distributor) with provisions; dates and deadlines; UK vs EU differences (from the texts and the EU wiki reference pages, marked); how industry laws use it (affected industries table, linking the industry start pages); what to check; related pages.

Industry folders (`analyses/Industries/<Industry>/`) get three pages each:
1. `<Industry> - start here`: The industry in one paragraph (GB/NI scope); **Major requirements at a glance** (table: Requirement | Legal basis (act + provision) | Who must comply | When | Core law it relies on), 8-15 rows; Reading order; Questions and where to find the answer (table Question | Page); Detailed pages (legislation, sources, concepts); Bodies involved; EU and ecolabel link (EU counterpart acts as plain text; "No ecolabel legislation is in the UK raw data").
2. `<Industry> - alignment with core horizontal legislation`: summary; **Alignment map** (table: Core law | Relationship | How the sector law uses or interprets it | Sector-law provision | Practical consequence). Relationship is one of: Builds on / Lex specialis / Excluded from core law / Stricter than core law / Parallel / Trigger. Cover at least UK REACH, GB CLP, GB BPR (where relevant), worker protection, waste/EPR, environmental permitting/water where relevant. Then **Interpretation insights** (5-10 numbered); **## EU relationship and ecolabels** (the EU counterpart acts and whether the GB text still mirrors them or diverges - only as the texts show; the NI position where the texts state it; ecolabels: "No ecolabel scheme is in the UK raw data" plus, if relevant, a plain-text pointer to the EU wiki's "EU Ecolabel - comparison across industries"; mark interpretation); Gaps, overlaps and frictions; What to check when a core law changes. Every row cited.
3. `<Industry> - deadlines and action checklist`: Timeline table (Date | What happens | Legal basis | Source) incl. past milestones (e.g. 2021-01-01 end of the transition period where the texts show it); Action checklist with `- [ ]` items grouped Now / Next 12 months / Later.

## Rules
- English (keep original legal titles and numbers). No personal data, no internal company information.
- Do NOT add any "Spotted something wrong or conflicting?" box, feedback request or contact details to any page.
- Don't create a second page on a topic that already has one in the registry; link to it.
- Every page: frontmatter, H1 = page name, at least 3 wikilinks to registry pages, citations.

## Contribution file (`contrib/<ID>.md`), sections in this order
- `## Index lines`: `- [[Page]] - one-line summary` for every page you created.
- `## Acronyms`: table `| Acronym | Meaning | Main page |`.
- `## Open questions`: numbered list (contradictions, gaps, partial/misnamed/revoked raw files, garbled tables, prospective provisions, dates to verify, EU-vs-UK points not provable from the texts).
- `## Timeline events`: table `| Date (YYYY-MM-DD) | Event | Act | Source page |` (past and future dates).
- `## Overview paragraph`: one paragraph for the wiki overview about your acts.
- `## Core alignment notes`: one line per act: which core laws it references/defers to/excludes/tightens (with provision), for the alignment matrix.
- `## EU divergence notes`: per act: EU counterpart and the main differences in GB (and NI position) shown by the texts.
- `## Notes for the integrator`: points for the core start page, decision-making overview, how-the-core-laws-fit page, core deadlines checklist, Industries start page and alignment matrix; points for other writers.

## Quality bar and final check
Concrete and quick to use: tables of obligations with provisions and dates beat prose. Before finishing, self-check with a script: every `[[link]]` in your pages resolves to a registry page name, one of your pages, or a legal text name ("X (raw text)"); no forbidden characters in file names; frontmatter and H1 present; Key takeaways box on analysis pages. Report in your final message (under 150 words): pages written, open questions, any raw-file traps found.
