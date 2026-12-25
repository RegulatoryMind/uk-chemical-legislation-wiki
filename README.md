<div align="center">

# 🧪 UK Chemical Legislation Wiki

**67 UK chemical legal texts in clean Markdown + a 269-page, fully cited wiki that explains how they fit together – in Great Britain, Northern Ireland and against the EU.**

Built for regulatory affairs experts, product stewards, formulators and anyone building **AI tools on UK chemical law**.

[![Live website](https://img.shields.io/badge/🌐_Live_website-legislationwiki.com/uk-0a66c2?style=for-the-badge)](https://legislationwiki.com/uk/chemicals/)

![Legal texts](https://img.shields.io/badge/legal_texts-67-2e7d32)
![Wiki pages](https://img.shields.io/badge/wiki_pages-269-6a1b9a)
![Industries](https://img.shields.io/badge/industries-15-ef6c00)
![Acronyms](https://img.shields.io/badge/acronyms-280-00838f)
![Broken links](https://img.shields.io/badge/broken_links-0-brightgreen)
![Format](https://img.shields.io/badge/format-Markdown_%7C_Obsidian-black)

[**Get the legal texts**](#1-download-the-legal-texts-for-your-ai-project) · [**Use the wiki**](#2-use-the-wiki-and-its-analyses) · [**Build your own**](#3-build-and-grow-your-own-wiki-with-ai) · [**See it live**](https://legislationwiki.com/uk/chemicals/) · [**EU edition**](https://github.com/RegulatoryMind/eu-chemical-legislation-wiki) · [**US edition**](https://github.com/RegulatoryMind/us-chemical-legislation-wiki) · [**China edition**](https://github.com/RegulatoryMind/cn-chemical-legislation-wiki)

</div>

---

## Why this exists

Since EU exit, UK chemical law is a moving patchwork. Retained EU regulations (UK REACH, GB CLP, GB BPR, POPs, PIC, the Detergents, Cosmetics and Food Contact Regulations) now apply in **Great Britain** as amended by UK statutory instruments, while **Northern Ireland** often still follows current EU law. Next to them sit purely British Acts and SIs – HSWA and COSHH, COMAH, the carriage regulations, the Environmental Protection Act, the water and waste laws, poisons, explosives and drug precursor controls – some of which apply to England, or England and Wales, only.

This repository gives you three things, free to reuse:

| | What you get | Who it is for |
|---|---|---|
| 📄 | **[`legal-texts/`](legal-texts/)** – 67 UK legal texts (Acts, statutory instruments and retained EU regulations, legislation.gov.uk revised versions) in Markdown (≈26 MB) | Anyone building RAG, chatbots, agents or search over UK chemical law |
| 🧠 | **[`wiki/`](wiki/index.md)** – 269 interlinked pages: a summary of every text, 67 legislation pages, 55 concepts, 15 authority pages, 61 analyses across 15 industries, every claim cited to article, regulation or section, every rule tagged GB / NI / England / Wales | Regulatory experts who want the analysis, not just the text |
| ⚙️ | **[`workflows/`](workflows/) + [`tools/`](tools/)** – the method used to build and maintain the wiki with an AI assistant, ready to copy | Experts who want to build the same thing for their own sector or country |

🌐 **See it online at [legislationwiki.com/uk](https://legislationwiki.com/uk/chemicals/)** – the same knowledge base published as a searchable website, next to the [EU](https://legislationwiki.com/eu/) and [US](https://legislationwiki.com/us/chemicals/) editions.

🇪🇺🇺🇸🇨🇳 **Sister repositories:** [EU Chemical Legislation Wiki](https://github.com/RegulatoryMind/eu-chemical-legislation-wiki) (101 EU acts), [US Chemical Legislation Wiki](https://github.com/RegulatoryMind/us-chemical-legislation-wiki) (190 US federal texts) and [China Chemical Legislation Wiki](https://github.com/RegulatoryMind/cn-chemical-legislation-wiki) (12 texts, wiki in English and Chinese) – same structure, same method.

---

## What's covered

### Core horizontal legislation (applies to every sector)

UK REACH (retained Regulation (EC) No 1907/2006, EU-exit SI 2019/758, REACH Enforcement Regulations 2008) · GB CLP (retained Regulation (EC) No 1272/2008, SI 2019/720) · GB Biocidal Products Regulation · General Product Safety Regulations 2005 · worker protection (HSWA 1974, MHSWR 1999, COSHH, lead, asbestos, DSEAR) · COMAH and carriage of dangerous goods (CDG 2009) · POPs, PIC, mercury, F-gas and ODS · security controls (Poisons Act 1972, Misuse of Drugs Act 1971, drug precursors, Explosives Act 1875 and Explosives Regulations 2014, Chemical Weapons Act 1996) · waste (Environmental Protection Act 1990, Hazardous Waste Regulations 2005, Waste Regulations 2011, Environment Act 2021) · environmental permitting, water and environmental damage (EPR 2016, Water Industry Act 1991, Water Resources Act 1991, Water Supply (Water Quality) Regulations 2016).

A dedicated page, **[UK and EU divergence – Great Britain, Northern Ireland and the EU](wiki/analyses/Core%20horizontal%20legislation/UK%20and%20EU%20divergence%20-%20Great%20Britain%2C%20Northern%20Ireland%20and%20the%20EU.md)**, shows topic by topic where GB, NI and EU law now differ.

### 15 industries

Each industry has three ready-to-use analysis pages: **start here** (major requirements at a glance), **alignment with core horizontal legislation** (how the sector law builds on, displaces, excludes or tightens UK REACH, GB CLP, GB BPR …, plus its EU relationship) and **deadlines and action checklist**.

| | | |
|---|---|---|
| [Agrochemicals and fertilisers](wiki/analyses/Industries/Agrochemicals%20and%20fertilisers/Agrochemicals%20and%20fertilisers%20-%20start%20here.md) | [Automotive](wiki/analyses/Industries/Automotive/Automotive%20-%20start%20here.md) | [Construction products](wiki/analyses/Industries/Construction%20products/Construction%20products%20-%20start%20here.md) |
| [Cosmetics and personal care](wiki/analyses/Industries/Cosmetics%20and%20personal%20care/Cosmetics%20and%20personal%20care%20-%20start%20here.md) | [Detergents and cleaning products](wiki/analyses/Industries/Detergents%20and%20cleaning%20products/Detergents%20and%20cleaning%20products%20-%20start%20here.md) | [Drinking water and water treatment](wiki/analyses/Industries/Drinking%20water%20and%20water%20treatment/Drinking%20water%20and%20water%20treatment%20-%20start%20here.md) |
| [Electrical and electronic equipment and batteries](wiki/analyses/Industries/Electrical%20and%20electronic%20equipment%20and%20batteries/Electrical%20and%20electronic%20equipment%20and%20batteries%20-%20start%20here.md) | [Food chain hygiene and residues](wiki/analyses/Industries/Food%20chain%20hygiene%20and%20residues/Food%20chain%20hygiene%20and%20residues%20-%20start%20here.md) | [Food contact materials](wiki/analyses/Industries/Food%20contact%20materials/Food%20contact%20materials%20-%20start%20here.md) |
| [Medical devices](wiki/analyses/Industries/Medical%20devices/Medical%20devices%20-%20start%20here.md) | [Medicinal products](wiki/analyses/Industries/Medicinal%20products/Medicinal%20products%20-%20start%20here.md) | [Packaging](wiki/analyses/Industries/Packaging/Packaging%20-%20start%20here.md) |
| [Paints, coatings and solvents](wiki/analyses/Industries/Paints%2C%20coatings%20and%20solvents/Paints%2C%20coatings%20and%20solvents%20-%20start%20here.md) | [Textiles](wiki/analyses/Industries/Textiles/Textiles%20-%20start%20here.md) | [Toys](wiki/analyses/Industries/Toys/Toys%20-%20start%20here.md) |

The full list of the 67 legal texts is in **[legal-texts/README.md](legal-texts/README.md)**.

---

## 1. Download the legal texts for your AI project

The fastest way: **Code → Download ZIP** at the top of this page, then take the `legal-texts/` folder. Or with Git:

```bash
git clone https://github.com/RegulatoryMind/uk-chemical-legislation-wiki.git
```

One Markdown file per act or SI (e.g. `Control of Substances Hazardous to Health Regulations 2002 (COSHH) (raw text).md`), each starting with its legislation.gov.uk source URL. Amendments are kept as F-notes and territorial extent markers (E+W+S, N.I.) follow the headings, so your AI can cite the **provision** and say **where** it applies.

```python
import pathlib, re

for f in pathlib.Path("legal-texts").rglob("*.md"):
    text = f.read_text(encoding="utf-8")
    # split on headings (Parts, regulations, sections, articles) and keep the title as metadata
    for section in re.split(r"\n(?=#+ )", text):
        doc = {"source": f.stem.removesuffix(" (raw text)"), "text": section}
        # -> embed `doc` into your vector store
```

Tip: the wiki's **source summaries** (`wiki/sources/`) make excellent high-level chunks to retrieve first, before the full legal text.

## 2. Use the wiki and its analyses

**Option A – Read on GitHub.** Start at [`wiki/index.md`](wiki/index.md) or one of these:

- 🧭 [Core horizontal legislation – start here](wiki/analyses/Core%20horizontal%20legislation/Core%20horizontal%20legislation%20-%20start%20here.md)
- 🔗 [How the core laws fit together](wiki/analyses/Core%20horizontal%20legislation/Core%20horizontal%20legislation%20-%20how%20the%20core%20laws%20fit%20together.md)
- 🇬🇧 [UK and EU divergence – Great Britain, Northern Ireland and the EU](wiki/analyses/Core%20horizontal%20legislation/UK%20and%20EU%20divergence%20-%20Great%20Britain%2C%20Northern%20Ireland%20and%20the%20EU.md)
- 🏭 [Industries – start here](wiki/analyses/Industries/Industries%20-%20start%20here.md) and the [alignment matrix](wiki/analyses/Industries/Industries%20-%20alignment%20matrix%20with%20core%20horizontal%20legislation.md)
- 📅 [Core deadlines and action checklist](wiki/analyses/Core%20horizontal%20legislation/Core%20horizontal%20legislation%20-%20deadlines%20and%20action%20checklist.md)
- 🧪 [UK REACH quick guide](wiki/analyses/Core%20horizontal%20legislation/UK%20REACH%20-%20registration%2C%20SVHC%2C%20authorisation%20and%20restriction%20quick%20guide.md) · [GB CLP and the GB mandatory classification list](wiki/analyses/Core%20horizontal%20legislation/GB%20CLP%20-%20classification%2C%20labelling%20and%20the%20GB%20mandatory%20classification%20list.md) · [GB BPR – biocidal products](wiki/analyses/Core%20horizontal%20legislation/GB%20BPR%20-%20biocidal%20products%2C%20affected%20industries%20and%20alignment%20with%20other%20laws.md)
- 📖 [Overview](wiki/overview.md) with a combined timeline of 400 dated events
- 🔤 [Acronyms and glossary](wiki/concepts/Acronyms%20and%20glossary.md) (280 acronyms) · ❓ [Open questions](wiki/open-questions.md) (270 known gaps and points to verify)

> GitHub does not turn `[[wikilinks]]` into links. For clickable navigation use Option B or C.

**Option B – Open in Obsidian (recommended).** Install [Obsidian](https://obsidian.md/) (free) → *Open folder as vault* → choose this repository folder. All 269 pages and 67 legal texts are linked, with graph view and backlinks.

**Option C – Browse the website.** The same wiki is online at [legislationwiki.com/uk](https://legislationwiki.com/uk/chemicals/), with search and clickable links.

**Option D – Ask an AI.** Open the folder in Claude Code, GitHub Copilot, Cursor or Codex. The [`AGENTS.md`](AGENTS.md) file tells the assistant how the wiki is organised, so you can simply ask *"What changes for a disinfectant cleaner sold in both GB and Northern Ireland?"* and get an answer with citations. More prompts are in the [prompt library](workflows/03-prompt-library.md).

### What a page looks like

Every analysis page opens with a **Key takeaways** box, then cites every fact:

> **Key takeaways**
> *What this page is for: one table showing, topic by topic, where GB law, NI law and EU law now differ, and what that means for a supplier selling into GB, NI and the EU.*
> - **Status:** GB kept the EU chemical texts as they stood on 31 December 2020 and has since changed them only by UK statutory instruments. The EU has moved on: new CLP hazard classes, the CLP revision, the new Detergents Regulation, PPWR, ESPR, the Batteries, Toy, Construction Products and ELV Regulations, and the F-gas and ODS recasts. GB has made its own changes too: REACH deadlines 2029-2031, GB-only POPs listings, GB mercury and cosmetics Annex entries. The texts show NI following EU law for REACH, PIC, BPR, cosmetics, RoHS, toys, medical devices and some medicines procedures.
> - **Impact on our products, labels or dossiers:** one product sold in GB, NI and the EU increasingly needs two classifications, two labels and two SDS versions, separate GB registrations and GB biocide authorisations, and two restriction screens (GB Annex XVII entries 1-74; EU entries such as 77, 78 and 82). Every GB-to-NI shipment of a PIC chemical is an export.
> - **Link to core law:** divergence starts in the core. A different classification (GB list vs EU Annex VI) or SVHC list changes everything that builds on it: SDS, COMAH or Seveso tier, and the sector CMR bans.
> - **Open risk:** the texts do not say which CLP applies to supply within NI, and they do not show how PPWR, the EU GPSR or the EU Batteries Regulation apply in NI. The retained GB F-gas and ODS texts are not in the raw data, so those gaps cannot be measured.

*(from [UK and EU divergence – Great Britain, Northern Ireland and the EU](wiki/analyses/Core%20horizontal%20legislation/UK%20and%20EU%20divergence%20-%20Great%20Britain%2C%20Northern%20Ireland%20and%20the%20EU.md))*

## 3. Build and grow your own wiki with AI

The wiki follows the **[LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)** described by **Andrej Karpathy**: you collect the raw sources, an AI assistant writes and maintains an interlinked Markdown wiki, and strict rules (citations, open questions, no guessing) keep it honest.

```mermaid
flowchart LR
    A[legislation.gov.uk<br/>revised texts] -->|convert| B[legal-texts/<br/>Markdown]
    B -->|ingest with AI| C[wiki/sources<br/>one summary per text]
    C --> D[wiki/legislation<br/>concepts · entities]
    D --> E[wiki/analyses<br/>core + 15 industries<br/>+ UK/EU divergence]
    E --> F[hubs: index · overview<br/>log · open questions]
```

| File | Use it to |
|---|---|
| [01 – Workflows and rules](workflows/01-workflows-and-rules.md) | The full operating guide: structure, page rules, ingest, parallel writers, query, lint, versioning |
| [02 – Writer brief template](workflows/02-writer-brief-template.md) | Brief for one AI writer, or for several parallel AI agents on a large ingest (the first build used 14 parallel writers) |
| [03 – Prompt library](workflows/03-prompt-library.md) | Copy-paste prompts: ingest new legislation, ask questions, lint, add an industry |
| [AGENTS.md](AGENTS.md) | Short schema that AI coding assistants read automatically |
| [tools/](tools/) | `check_wiki.py` – link and quality checks |

---

## Repository layout

```
uk-chemical-legislation-wiki/
├── legal-texts/                 67 UK legal texts in Markdown
│   ├── core-horizontal/         41 texts
│   └── industries/              26 texts
├── wiki/                        269 wiki pages (Obsidian-compatible)
│   ├── index.md · overview.md · log.md · open-questions.md
│   ├── sources/                 one summary per legal text
│   ├── legislation/             one page per act (core, industries)
│   ├── concepts/  entities/     cross-cutting topics, authorities and bodies
│   └── analyses/                core analyses + UK/EU divergence + 15 industry folders
├── workflows/                   how to build and maintain the wiki with AI
├── tools/                       check_wiki.py
├── AGENTS.md                    instructions for AI assistants
└── .obsidian/                   ready-made Obsidian settings
```

## Quality and limits – please read

- **Research aid, not legal advice.** Texts were converted automatically and the wiki was written with an AI assistant under strict citation rules. Always check the authoritative text on [legislation.gov.uk](https://www.legislation.gov.uk/) before relying on an obligation, limit value or date.
- **Check the territory.** A rule for Great Britain may not apply in Northern Ireland, and some SIs cover England, or England and Wales, only. Every page says what the texts state; where they are silent, the point is listed as an open question.
- **Status date:** December 2026. Some texts are older snapshots or "as made" versions, and some instruments the texts rely on (e.g. the GB F-gas and ODS regulations, the GB mandatory classification list) are not yet included.
- **Known gaps are documented, not hidden:** 270 numbered items in [`wiki/open-questions.md`](wiki/open-questions.md).

## Acknowledgements

- **[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)** by **Andrej Karpathy** – the idea this project is built on: immutable raw sources, an LLM-maintained Markdown wiki, a schema file (`AGENTS.md`), and the ingest / query / lint operations with `index.md` and `log.md`. This repository applies that pattern to UK chemical law and adds legal citations, territorial tagging (GB / NI / England / Wales), a UK–EU divergence analysis, an open-questions register, the industry alignment structure and parallel AI writers.
- **[legislation.gov.uk](https://www.legislation.gov.uk/)** (The National Archives) – the official source of every legal text, reused under the Open Government Licence v3.0.

## Contributing

Corrections and new legislation are welcome. Open an issue or a pull request, and follow the page rules in [workflows/01-workflows-and-rules.md](workflows/01-workflows-and-rules.md). Before submitting, run `python tools/check_wiki.py`.

## License

- **Legal texts** (`legal-texts/`): contain public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Only legislation.gov.uk is authoritative.
- **Wiki and workflows** (`wiki/`, `workflows/`, `AGENTS.md`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) – free to use and adapt with attribution.
- **Tools** (`tools/`): MIT.

See [LICENSE.md](LICENSE.md).

**How to cite:** *UK Chemical Legislation Wiki (2026). Legislation Wiki – [https://legislationwiki.com/uk/](https://legislationwiki.com/uk/chemicals/).*

<div align="center">

⭐ **If this saves you time, please star the repository and share it with your regulatory colleagues.** ⭐

[legislationwiki.com](https://legislationwiki.com/)

</div>
