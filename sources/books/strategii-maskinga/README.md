# Стратегии маскинга (камуфляжа) — Knowledge Base

A full-insight knowledge base built from the book “Стратегии маскинга (камуфляжа)” by Neuro Spicy RU (2025) by the tg-archivist toolkit. Every knowledge file contains the complete, self-sufficient set of insights for its topic (frameworks, step-by-step methods, exercises and lists reproduced in full), cited to source passages with their page. Topics are discovered from the text (the book's contents is a guide), so a topic may gather pages from several chapters. Nothing is invented; uncertainty is marked **(!)**.

## About the book

## Book in one paragraph

«Стратегии маскинга (камуфляжа)» (Neuro Spicy RU, 2025) is a short self-assessment workbook in Russian: 6 PDF pages, about 1,000 words. Its running header is «Исследование камуфлирования [+ Другие нейрокомплексные социальные различия]» ("Exploring camouflaging [+ other neurocomplex social differences]"). Part A is a tick-box checklist of camouflaging strategies "common among autistic people", sorted into compensation, masking and assimilation. A five-question reflection follows it, asking where one trait came from, how it helped, what it cost and when it was not needed. Part B is a checklist of 30 common neurodivergent social differences, followed by a four-question exercise on coping and self-talk. It has no theory chapters or treatment plan.

## Author and voice

Every page carries the note «Перевод: Нейропряность», so this is a translation published by Neuro Spicy RU (Нейропряность). The original author is not named. The references credit Part A to M. A. Neff, "What is Autistic Masking? Insights of a Neurodivergent Clinician" (neurodivergentinsights.com). Part B draws on Kooij & Francken's DIVA (2007) and Monteiro & Stegall's MIGDAS-2 (2018). The voice is plain and second-person, written as instructions and questions («Поставьте ✔…», «Доверьтесь своим ощущениям»). It uses terms such as камуфлирование, маскинг, аллистичный, нейротипичные нормы and нейрокомплексные личности.

## Perspective and stance

The book is neurodiversity-affirming. Traits are framed as "possible social deviation from neurotypical norms", not as deficits. Masking is treated as something that helped in the past and also had a personal cost. The final question asks how to make one's inner dialogue more respectful of one's own way of thinking while still respecting other people's. Its evidence comes from a clinician's blog and two diagnostic interview tools. It has no case stories or research data.

## Audience

The book addresses autistic people and also other "neurocomplex" people (ADHD, gifted and others), including readers who do not identify as autistic. Readers fill it in order: tick items, then answer the exercises.

## How to use this knowledge

It is useful for listing concrete signs of masking, compensation and assimilation, for listing neurodivergent social differences, and for reflective self-inquiry questions. Attribute as "According to Neuro Spicy RU in «Стратегии маскинга (камуфляжа)»" and add the page references given in the knowledge files. Where relevant, mention that it is a translation built on Neff, DIVA and MIGDAS-2. Quote checklist items verbatim when wording matters. The book states no licence or sharing terms.

## Constraints and caveats

The book is a reflection tool, not a diagnostic instrument, although parts of it come from diagnostic interviews. Ticked items should not be presented as evidence of autism or ADHD. It does not say whether it replaces professional assessment or therapy, and it gives no safety guidance. It contains no scoring, norms or validation data. No commercial offers appear.

## At a glance

- **Book:** “Стратегии маскинга (камуфляжа)” by Neuro Spicy RU (2025)
- **Source:** `raw-exports/strategii-maskinga/Стратегии маскинга.pdf` (pdf, 6 pages) — kept locally, never published
- **Passages:** 6 (6 with text; ~1,015 words) — for a PDF one passage = one page, `#id` = PDF page; citations in the knowledge files also give the printed page
- **Topics:** 2 in 1 domains (2 extracted, ~3,204 words of knowledge)
- **Excluded as non-knowledge:** 0 passages ([ledger](resources/excluded-messages.md))
- **Structure:** [book contents and how the text was prepared](00_recon.md)

## How to use

- **Read / study:** open a knowledge file below, or `library.html` (offline, every citation expands to the original passage).
- **NotebookLM / learning tools:** upload files from [`notebooklm/`](notebooklm/README.md) — the same full content, packaged per domain.
- **Agents:** [`agent-kb/`](agent-kb/README.md) is a ready-to-install skill (book profile + domain routing tables + one reference file per topic).
- **Whole library:** this book is one of several sources; the cross-source hub and guide are in the library root (`hub.html`, `KNOWLEDGE_INDEX.md`, `TG_INSIGHTS_GUIDE.md`).
- **Provenance:** `[msg #40, p. 37]` = passage #40 of the book (for a PDF: PDF page 40), printed page 37.

## Topic tree

### Camouflaging and neurodivergent social differences: self-assessment workbook

- [Camouflaging strategies checklist: compensation, masking and assimilation (Part A)](topics/camouflaging-self-assessment/camouflaging-strategies-checklist.md) — The workbook's Part A self-assessment checklist sorts camouflaging signs into three groups: compensation (8 signs), masking (7 signs) and assimilation (8 signs), each with an "Other" line. It is followed by a five-question reflection exercise on where one chosen trait came from, how it helped, what it cost and when it was not needed. *Frameworks:* Part A camouflaging checklist (compensation / masking / assimilation strategies); Part A reflection exercise (five questions on one camouflaging trait).
- [Neurodivergent social differences checklist and respectful self-talk (Part B)](topics/camouflaging-self-assessment/neurodivergent-social-differences-checklist.md) — The full Part B checklist of common neurodivergent social differences (30 tick-box traits plus an "Other" line) used to spot where one's social style departs from neurotypical norms, and the four-question exercise that follows it, which looks at how you cope with one key difference outwardly and inwardly and asks how to make your self-talk more respectful of your own way of thinking. *Frameworks:* Part B checklist of common neurodivergent social traits/differences; Part B exercise (four reflection questions on coping and self-talk).

## How this was built

1. **Parsing is mechanical** — the document's text layer (or local OCR for scanned pages) is cut into passages (`parsed/messages.jsonl`, full text in `parsed/transcript.md`); running headers/footers and page numbers are removed and the table of contents is recovered ([recon](00_recon.md)).
2. **The book's structure is a guide, not a cage** — topics are discovered from per-passage cards with the contents as a hint; every knowledge passage is assigned to ≥1 topic.
4. **Knowledge files follow the Insight Extraction Standard** (full knowledge, not pointers) and pass mechanical depth QA: coverage, density vs source, complete enumerations, no pointer phrases, valid citations, verbatim quotes.
5. **Derived artifacts are mechanical** — `library.html`, `notebooklm/`, `agent-kb/`, glossary, people and resources are generated from the knowledge files.

See [99_qa_report.md](99_qa_report.md).
