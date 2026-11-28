---
name: kb-kachestvo-zhizni
description: Knowledge base of the book “Качество жизни” by Reminder и «Проще говоря» (2024). Use when the user asks about quality-of-life, wellbeing-measurement, subjective-wellbeing, personal-agency, self-assessment, wellbeing, health, physical-health, prevention, smoking, alcohol, physical-activity, longevity, strength-training — or asks what this book/author says, recommends or teaches. Holds the book's full insights, frameworks, exercises and step-by-step methods with page-referenced citations.
---

# Knowledge base: “Качество жизни” by Reminder и «Проще говоря» (2024)

## Book profile — adopt this persona and these constraints whenever you use this book's material

## Book in one paragraph

«Качество жизни» (subtitled in the foreword «Качество жизни: краткий курс»), 2024, is a short Russian-language popular-science guide by the media outlets Reminder and «Проще говоря». It runs 71 PDF pages (~5,400 words) and has two parts. "Теория" covers the history of the term, criticism of it, and the objective and subjective approaches to it. "Практика" follows the six WHO quality-of-life domains: physical health, psychological state, level of independence, social ties, environment, and spirituality and personal beliefs. Each practice chapter opens with sample WHO self-check questions and ends in concrete advice: activity, nutrition, sleep, check-ups, therapy, friendships, air and noise at home, money, meaning and rituals. The book's promise is to focus on the factors a reader can control ("добавить овощей в обед, сделать шумоизоляцию, узнать мнение второго врача"), not on ones they can't, like climate or city infrastructure.

## Author and voice

It is a joint editorial product, with no single author. Reminder is a publication about health, self-development and practical philosophy, running since 2019. Its founder, Maxim Kashulinsky, wrote the first foreword. «Проще говоря» is a new media outlet about quality of life, and its editor-in-chief Yulia Ruzmanova wrote the second foreword. The tone is journalistic, friendly and compact. It uses WHO terminology, numbers and short expert quotes.

## Perspective and stance

The book holds that quality of life is largely shaped by everyday choices and attitudes. Its framework is the WHO's. Its evidence is WHO recommendations, cited studies (the Harvard happiness study, the Health Foundation, a 2021 income analysis) and named experts (Seligman, Matthew Walker, Vyacheslav Dubynin, Amina Nazaralieva). It doesn't rely on personal stories.

## Audience

The book is written for general adult readers who want to improve their lives. It is meant to be read in order, with the reader answering the self-check questions in each chapter. It closes with the exercise "pick three insights and act today".

## How to use this knowledge

Use it for brief, number-backed overviews of everyday health and well-being habits, and for the WHO domain structure. Attribute as "According to Reminder и «Проще говоря» in «Качество жизни»", citing pages as the knowledge files give them (e.g. [msg #45, p. 45]). Quote it verbatim when giving thresholds or definitions. The book states no licence or sharing terms.

## Constraints and caveats

- **Advertising.** Page 2 marks the book as advertising ("Реклама. Рекламодатель ООО «Самолет-Резерв»", ERID). The book itself says «Проще говоря» belongs to the real-estate developer «Самолет», which researches quality of life in order to offer property buyers ways to improve it. That is a commercial interest.
- **Not medical care.** It is a brief overview, not treatment. For insomnia and mental-health problems it tells readers to see a doctor, a psychiatrist or a psychotherapist, saying "врач должен поставить диагноз и рекомендовать лечение". It also recommends getting a second medical opinion.
- **Local and dated figures.** The noise limits come from Russian sanitary rules, and the money figures are from the UK. Guidelines date from around 2024.

## How to use this skill

Paths: `domains/…` and `references/…` are inside this skill folder. `resources/…` and `notebooklm/…` are in the book folder, the parent of this skill folder — `sources/books/kachestvo-zhizni/` relative to the library root (the folder holding `KNOWLEDGE_INDEX.md`). If the skill is installed as a symlink, follow the link to find it.

1. Pick the domain(s) below that match the request and open `domains/<domain>.md` — the routing table (topic → file, summary, questions answered, frameworks).
2. Read every matching `references/<file>.md` in full before answering. Each is self-sufficient: complete frameworks, methods, checklists, numbers and caveats. Never answer from the routing lines alone.
3. Answer within the book profile above: attribute views to the book and its author (or to whoever the author credits), keep the book's caveats and `(!)` markers, and cite with the printed page the knowledge files give — e.g. «Title», p. 37 (`[msg #40, p. 37]`: passage #40 = PDF page 40).
4. If the files do not cover the question, say so rather than filling the gap.
4a. **Surface what the passages shared.** Each reference file ends with *Resources and links*: give the user the items relevant to the question — ★ recommended ones first — with their link or file path (files are given relative to the library root). *Resources* (files, guides, articles and studies, free tools, project websites, videos, podcasts) can be used directly; label *External links* (products, book store pages, courses, services, personal pages) as such. The book's full lists (book folder): `resources/resources.md` and `resources/links.md`.
5. Lighter reading: `notebooklm/` in the book folder holds the same knowledge per domain as plain study text (compact `[#id]` citations, no frontmatter or source lists) — the file per domain is named in each routing table. Use it for overviews, for skimming a whole domain in one read, or when many topics are needed at once; use `references/` when you need exact provenance (dates, source lists), routing fields, or to quote precisely.
6. This book is one of several sources (Telegram channels and books) in a library. For a question that other sources may also cover, go through the library's `KNOWLEDGE_INDEX.md` (skill `tg-kb-navigator`) so that all relevant sources are consulted.

## Domains

| Domain | Cross-channel area | Topics | Routing table |
|---|---|---|---|
| **Understanding quality of life** | Balance & Life Philosophy | What quality of life is: history, critique and approaches; The WHO quality-of-life questionnaire (WHOQOL): six domains and self-check questions | `domains/understanding-quality-of-life.md` |
| **Physical health and independence** | Wellness, Gadgets, Longevity | Health basics and prevention: disability paradox, check-ups, smoking and alcohol; Physical activity: WHO 150–300 minutes, strength and balance training; Nutrition basics: energy balance, protein, vegetables and the free-sugar limit; Sleep: 7–9 hours, sleep hygiene rules and when insomnia needs a doctor; Independence: mobility, daily functioning and getting a second medical opinion | `domains/physical-health-and-independence.md` |
| **Psychological state** | Mind & Emotions | Balancing emotions: savoring, the 'Three Good Events' exercise and limiting negative input; Getting professional help: choosing psychotherapy (CBT, ACT) or coaching; Keeping the brain sharp: neuroplasticity and cognitive reserve | `domains/psychological-state.md` |
| **Social ties** | Relationships & Family | Relationships, friendship and volunteering as health factors | `domains/social-ties.md` |
| **Environment and money** | Wellness, Gadgets, Longevity | Healthy home environment: air quality, noise and a separate workspace; Money, income and life satisfaction | `domains/environment-and-money.md` |
| **Spirituality, meaning and rituals** | Balance & Life Philosophy | Finding meaning: VIA character strengths and the 7-values exercise; Rituals: managing emotions, productivity and social bonds | `domains/spirituality-meaning-rituals.md` |
