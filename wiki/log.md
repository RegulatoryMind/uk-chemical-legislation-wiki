---
type: hub
title: log
status: n/a
jurisdiction: UK
reference: n/a
effective_date: n/a
last_verified: 2026-12-15
sources: [[index]]
tags: [hub, log]
---

# log

> Append-only chronological log of ingests, lints, saved analyses and structural changes. Newest entries at the bottom. Operating guide: `workflows/01-workflows-and-rules.md` (see [[overview]]).

## [2026-12-15] build | UK Chemical Legislations Wiki created (rules ver.1.0)
- Built with the EU Chemical Legislation Wiki workflow, adapted to UK law.
- Raw data: 67 Markdown UK legal texts (legislation.gov.uk revised texts, converted from HTML/XML) saved as immutable files (41 core horizontal, 26 industries).
- Writers: 14 parallel content writers (A1 UK REACH; A2 GB CLP; B1 GB BPR and GPSR; B2 worker protection, COMAH, CDG; B3 POPs, PIC, mercury, F-gas, ODS; B4 security controls; B5 waste and Environment Act; B6 permitting, water and drinking water; C detergents and cosmetics; D1 food contact and packaging; D2 food hygiene, contaminants, plant protection, fertilisers; E1 VOC paints, EEE, batteries, ELV, ecodesign; E2 construction, toys, textiles; E3 medical devices and medicines) and 3 integration writers (S1 core navigation and UK-EU divergence; S2 industries start page and alignment matrix; S3 decision-making bodies, timeline and core deadlines).
- Structure: Core horizontal legislation (start here, decision-making bodies and timeline, how the core laws fit together, deadlines and action checklist, UK and EU divergence, 9 topic analyses) and 15 industry folders with three pages each; no ecolabel section (no UK ecolabel text in the raw data; no pulp, paper and board or mobile air-conditioning text).
- 37 legislation pages share their name with their raw file: source summaries link the raw text as "<name> (raw text)".
- Hubs generated from the contribution files: index, open-questions, Acronyms and glossary, overview with the combined timeline.
- HTML edition built (now published at https://legislationwiki.com/uk/chemicals/).

## [2026-12-16] structure | Public GitHub edition
- Legal texts moved from `raw data/<folder>/X [EN].md` to `legal-texts/core-horizontal/` and `legal-texts/industries/` as `X (raw text).md` (Obsidian cannot link file names containing square brackets); the cross-reference links inside the texts that pointed to local HTML copies were reduced to plain text, the source URLs on legislation.gov.uk are kept.
- Source summaries now link their legal text by its new name "<name> (raw text)", shown as the plain name; no other change to the wiki content apart from the box title "Key takeaways".
- Repository files added: README.md, AGENTS.md, LICENSE.md, workflows/ (rules, writer brief, prompt library), tools/check_wiki.py.
