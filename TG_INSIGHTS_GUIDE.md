# TG Insights — guide to the whole setup

*Generated 2026-11-28 22:27 from `tg-archivist/docs/guide_template.md` plus the live state of the library. Do not edit `TG_INSIGHTS_GUIDE.md` or `guide.html` by hand — edit the template and run `python3 tg-archivist/archivist.py sync`.*

## 1. What this is

TG Insights turns Telegram channel exports — and books or other documents (PDF, EPUB, DOCX, Markdown, text, HTML) — into **knowledge bases** and keeps them in one **library**. Each channel becomes a set of self-sufficient knowledge files (the channel's full insights, with every framework and step-by-step method written out and cited to the original messages). On top of the channels sits one cross-channel index, so a person or an AI agent can take a subject and read what *all* channels say about it.

Library root: the folder holding this guide (all paths below are relative to it).

A book is handled exactly like a channel (section 4L): its text is cut into passages that play the role of posts, so it is browsed, searched, tagged with the same cross-channel concepts and cited just like a channel — with page numbers. Wherever this guide says “channel”, a book works the same way unless a step says otherwise.

Three things you can do with it: **add knowledge** (new channels or books, or newer exports of channels you already have), **ask an agent** that answers from the library, and **study or browse** it yourself or with a learning tool such as NotebookLM.

## 2. The screens

| Screen | What it is for | Open |
|---|---|---|
| **Knowledge Hub** | Front door to all channels: search and browse any subject across every knowledge base | [hub.html](hub.html) |
| **Channel library** (one per channel or book) | Read one source's topics; every citation unfolds the original message (for a book: the passage, with its page and section) | [На балансе с Катей Стрельниковой](sources/tg-channels/na-balanse/library.html) · [deep mind 2.0](sources/tg-channels/deep-mind2.0/library.html) · [Human Gazing Upon Machine](sources/tg-channels/human-machine/library.html) · [Нейропряность](sources/tg-channels/neurospicy/library.html) · [(нейро)разнообразная психология](sources/tg-channels/neurodiv_psy/library.html) · [Читаю мысли](sources/tg-channels/chitayu-mysli/library.html) · [This is too much](sources/tg-channels/this-is-too-much/library.html) · [Аутизм и СДВГ в опыте и книжках](sources/tg-channels/autizm-i-sdvg-v-opyte-i-knizhkah/library.html) · [The Neurodivergent Friendly Workbook of DBT Skills](sources/books/nd-friendly-dbt-workbook/library.html) · [Color Psychology and Color Therapy: A Factual Study of the Influence of Color on Human Life](sources/books/color-psychology-and-color-therapy/library.html) · [Mind/Body Techniques for Asperger's Syndrome](sources/books/mind-body-techniques-for-aspergers/library.html) · [Sex, Sexuality and the Autism Spectrum](sources/books/sex-sexuality-and-the-autism-spectrum/library.html) · [The Asperger Love Guide](sources/books/the-asperger-love-guide/library.html) · [An Exact Mind: An Artist with Asperger Syndrome](sources/books/an-exact-mind/library.html) · [Качество жизни](sources/books/kachestvo-zhizni/library.html) · [The Asperger Couple's Workbook](sources/books/the-asperger-couples-workbook/library.html) · [The Other Half of Asperger Syndrome (Autism Spectrum Disorder)](sources/books/the-other-half-of-asperger-syndrome/library.html) · [PCR Protocol: Plan-Cope-Recover](sources/books/pcr-protocol/library.html) · [Аутичное выгорание: инструменты](sources/books/autistic-burnout-toolkit-ru/library.html) · [Why Self-Control Seems (but May Not Be) Limited](sources/books/why-self-control-seems-limited/library.html) · [Стратегии маскинга (камуфляжа)](sources/books/strategii-maskinga/library.html) |
| **Archivist** | Add a new Telegram export or a book, or append a newer export; watch progress | start it (see 4A), then [http://127.0.0.1:8765](http://127.0.0.1:8765) |
| **This guide** | How everything works | [guide.html](guide.html) · for agents: `TG_INSIGHTS_GUIDE.md` |

Every screen has the same three controls in the top-right corner: **How to use this page** (toggle with instructions for that screen), **＋ Add / append knowledge base** (opens the Archivist) and **?** (this guide). In a published copy of the library — one without the `tg-archivist/` toolkit, such as the GitHub repository — the middle button reads **＋ Request a channel** and opens a short form for suggesting a new channel or other source (the pages tell the two apart by whether `tg-archivist/app/local.js` loads).

## 3. What is where

| Path | Contents | Edit by hand? |
|---|---|---|
| `hub.html`, `KNOWLEDGE_INDEX.md`, `knowledge_index.json`, `index/` | Cross-channel hub and index: areas, per-area topic lists (with *also relevant* topics from other areas), the **concept index** `index/concepts.md` + `index/concepts.json` (each concept → every topic of every channel tagged with it, with channel, area and one-line scope), frameworks A–Z | No — generated |
| `TG_INSIGHTS_GUIDE.md`, `guide.html` | This guide | No — generated from the template |
| `README.md` | Landing page of the public GitHub repository (channels, numbers, how to use, request form) | No — generated by `sync` |
| `.gitignore`, `.git/` | The library folder is the git repository of its public copy; `.gitignore` keeps everything but the synthesized knowledge out (section 4J) | No — written by `archivist.py publish` from `tg-archivist/lib/public.py` |
| `CLAUDE.md` | Standing instructions for any agent working in this folder | Yes |
| `areas.json` | Cross-channel areas (the shared top-level subjects), in display groups (`groups`, and each area's `group`) | Yes (titles, descriptions, groups). Renaming an area: change its `title` here and the same title in every `topics/_taxonomy.json` (`area`, `also_areas`), then `sync`; the `slug`, and so `index/areas/<slug>.md`, stays |
| `concepts.json` | Shared cross-channel concept vocabulary — the source of truth for the concept index: slug, label, definition, English and Russian synonyms, aliases (merged slugs). Grows when a taxonomy or `tag` run defines a new concept; taxonomy and tagging work orders read it | Yes (labels, definitions, synonyms); merge duplicates with `archivist.py concepts merge` |
| `theme_aliases.json` *(optional)* | Maps equivalent theme tags to one (`{"sleep-hygiene": "sleep"}`) | Yes |
| `kb_registry.json` | List of knowledge bases in the library (each folder stored relative to the library root, so the library can be moved) | Via the Archivist |
| `.claude/skills/` | `tg-archivist` (build/append), `tg-kb-navigator` (answer from the library) | Yes |
| `.claude/agents/` | Worker agents the archivist dispatches | Yes |
| `.claude/settings.json` | Session-start hook that refreshes anything stale | Yes |
| `tg-archivist/` | The toolkit: `archivist.py`, `lib/`, `prompts/` (incl. the extraction standard), `app/` (Archivist panel), `docs/` | Yes (it is the code) |
| `Start Archivist.command` | Double-click launcher for the Archivist panel (on a Mac its first start also installs `~/Applications/TG Archivist.app`, which lets the **＋ Add / append** button start the panel; `tg-archivist/app/launcher.py install / status / uninstall`) | — |
| `index/notebooklm/<area>/` | Ready-made NotebookLM sets: every channel's study files on one area, to upload together | No — generated |
| `sources/` | All source material, one folder per **source type**: `sources/tg-channels/` holds the Telegram channels, `sources/books/` the books and other documents | see below |
| `sources/<source type>/<source>/` | One knowledge base per source, e.g. `sources/tg-channels/na-balanse/`, `sources/tg-channels/deep-mind2.0/`. Its raw material is in `raw-exports/`, everything derived from it sits next to that | see below |

Inside a source folder (here a channel folder, `sources/tg-channels/<channel>/`):

| Path | Contents | Source of truth? |
|---|---|---|
| `raw-exports/<export>/` — e.g. `raw-exports/ChatExport_2026-07-16/` (`messages*.html`, `photos/`, `files/` …), one folder per export, the oldest is the original, later ones are appended | The Telegram exports themselves — the canonical place for the raw material is always `sources/<source type>/<source>/raw-exports/<export>/` | Yes — never modified |
| `parsed/messages.jsonl`, `parsed/media_text.jsonl` | Verbatim messages; text transcribed from images and PDFs | Derived by code from the exports |
| `linked/telegraph/<page>/` (`article.md`, `page.json`, `img-NN.*`), `parsed/linked_text.jsonl` | Saved copies of the Telegraph longreads the posts link to: full text, images with their OCR text, the raw page; one row per post and article (4K) | Yes — raw source, never modified once saved; not published |
| `parsed/index.jsonl`, `topics/_taxonomy.json` | Per-post cards; the topic tree — each topic with its scope, posts, and cross-channel tags (`also_areas`, `concepts`) | Written by workers, validated by code |
| `work/tagging/` | `archivist.py tag` work order, input and the tag proposal to review (`tags.proposal.md`) | Working files |
| `work/resources/_resources.json` | How every link and attached file shared in the posts is classified — resource / external link / skip, type, title, note, ★ recommended — written by the `resources` stage from validated work orders | Source of truth (written by code; edit a title, note or class here and `sync` if one is wrong) |
| `work/extract/*.md` | Extracted knowledge, one file per topic part | **Yes — the knowledge itself** |
| `_profile.md` | Channel profile: persona and constraints for agents | Yes |
| `topics/<domain>/<topic>.md` | The knowledge files people and agents read (merged from the parts) | Generated |
| `library.html` (+ `library-messages.js`: the original posts its citations open; left out of published copies), `README.md`, `SUMMARY.md`, `glossary.md`, `people.md`, `resources/` (`resources.md` = usable resources, `links.md` = external links, plus files & media and excluded messages), `notebooklm/`, `agent-kb/`, `99_qa_report.md` | Everything else | Generated |
| `_kb.json`, `_state.json`, `_archivist.log` | Configuration, pipeline state, log | Managed by the Archivist |

A **book folder** (`sources/books/<book>/`) has the same layout, with these differences:

| Path | Contents | Source of truth? |
|---|---|---|
| `raw-exports/<file>/<file name>` — e.g. `raw-exports/the-neurodivergent-friendly-workbook/….pdf` | The book file itself (and, in their own folders, any further documents appended to it) | Yes — never modified |
| `parsed/messages.jsonl` | The book's **passages**: one per PDF page (passage id = PDF page number) or ~450-word chunks of EPUB/DOCX/text, each with its printed page (`loc`, e.g. “p. 37”) and section path | Derived by code |
| `parsed/structure.json`, `00_recon.md` | The table of contents recovered from the file (bookmarks, or the printed contents page), how page numbers were matched, and the running headers/footers removed | Derived by code |
| `parsed/transcript.md` | The cleaned full text, passage by passage | Derived by code |
| `_kb.json` | Also holds `source_kind: book`, author, year and the list of `documents` (file, format, checksum, id block) | Managed by the Archivist |

There is no `linked/` or media transcription for a book: text inside scanned pages is recognised while the file is parsed.

## 4. Step by step

### A. Add a new channel

1. In Telegram Desktop open the channel → ⋮ → **Export chat history** → format **HTML**, include photos and files. You get a folder containing `messages.html`.
2. Leave the export wherever it is (e.g. Downloads) — the path is all the Archivist needs. Building creates the channel's own folder `sources/tg-channels/<slug>/` (the folder name is the slug you choose; `--name` on the command line) and **copies** the export into its `raw-exports/` (`sources/tg-channels/<slug>/raw-exports/ChatExport_2026-07-16/`), so you can delete the download afterwards. An export that already lies inside the library is **moved** there instead. You may also prepare the folder yourself: `sources/tg-channels/my-channel/raw-exports/ChatExport_2026-07-16/` — then give the path of `sources/tg-channels/my-channel/`.
3. Start the Archivist: press **＋ Add / append knowledge base** on any screen — if the panel is not running, the button starts it and opens it (on a Mac; the browser may ask once whether to open *TG Archivist*). The very first time, start it by hand: double-click `Start Archivist.command` in the library root (or run `python3 tg-archivist/app/server.py`); that start installs the small launcher app the button uses. The panel lives at [http://127.0.0.1:8765](http://127.0.0.1:8765).
4. Paste the folder path — the export folder or a channel folder holding export folders — press **Inspect** (it shows the folder the knowledge base will be created in), adjust title and options, press **Build knowledge base**. With several exports, the oldest becomes the original and the others are appended automatically. Parsing, text recognition of image cards and PDFs, and batching run immediately.
5. The reading-and-writing stages need Claude. **With the standalone Claude CLI** (`claude`, installed with Claude Code) **logged in**, they run from the panel: the badge at the top says *Claude CLI logged in*, and a card waiting for Claude has a **Run with Claude** button (builds and appends start it by themselves). If the badge says *installed but not logged in*, press **Log in to Claude CLI** — it opens Terminal with `claude auth login`; sign in in the browser window that opens. (Signing in to the Claude desktop app does not log in the CLI.) **Without the CLI**, the panel shows a one-line command; paste it into Claude Code opened in the library root:

```
/tg-archivist "sources/tg-channels/<slug>"
```

6. When it finishes, the channel appears in the hub, the cross-channel index and the guide automatically.

What the build does, in order: recon → parse → media text → linked longreads (every Telegraph article the posts link to is saved in full — see 4K) → cards (each post classified; announcements, logistics and promotion are excluded) → taxonomy (topics, the cross-channel area of each domain, and for every topic its *also-relevant areas* and *concepts* — see 4H) → extract (full-insight knowledge files, checked mechanically for depth) → retag (each topic's tags and scope re-checked against its extracted knowledge — see 4H) → resources (every link and attached file of the posts classified as resource or external link — see 4I) → profile (channel persona and constraints) → assemble → QA → index.

### B. Append a newer export of a channel you already have

Export the channel again from Telegram (the whole history or only from the last date — both work; overlapping messages are merged by id). Then either:

- **Archivist panel, by path**: paste the new export folder (wherever it is) and press **Inspect**. The panel recognises the channel and offers **Append to “…”**. Press it.
- **Archivist panel, by dropping it into the channel folder**: put the new `ChatExport_…/` folder into the channel's `raw-exports/` folder (`sources/tg-channels/<channel>/raw-exports/ChatExport_2026-11-17/`). The channel's card in the panel then shows **New export folder found** with an **Append** button (pasting the channel folder path and pressing **Inspect** offers the same).
- **Command line**: `python3 tg-archivist/archivist.py append "sources/tg-channels/<channel>" "<new export folder>"` — or, for export folders already inside the channel folder, just `python3 tg-archivist/archivist.py append "sources/tg-channels/<channel>"` — then `/tg-archivist "sources/tg-channels/<channel>"` in Claude Code. `archivist.py status "<channel folder>"` lists the exports; `doctor` flags any export folder that has not been appended.

Only new material is processed: new posts are carded, placed into existing topics (new topics are created only when needed, each tagged with also-relevant areas and concepts; topics that receive new posts may gain concepts), and extracted as an additional *part* of each affected topic; the topic's knowledge file is re-merged (its summary gains the new part's summary; its questions and frameworks lists gain the new ones). Then the retag stage re-checks the tags and scope of every topic that received new posts (4H). If a message that was already extracted has been edited in the newer export, the affected part is re-opened. An export that lives outside the channel folder is copied into its `raw-exports/<export folder name>/`, so you can delete the download afterwards. If you have already placed the export folder in `raw-exports/` (for example `raw-exports/ChatExport_2026-11-17/` next to the original `raw-exports/ChatExport_2026-07-16/`), it is registered in place and not copied; one dropped anywhere else inside the channel folder is moved into `raw-exports/` first. All media links are resolved from the channel folder (`raw-exports/<export>/photos/…`). Newer Telegram exports format long posts as “rich blocks” (headings, paragraphs, embedded photos, slideshows); the parser reads these, keeping paragraph breaks and every attached photo.

### C. Use the library as the knowledge base of a conversational agent

**In Claude Code, opened in the library root** — nothing to install. Ask your question; the skill `tg-kb-navigator` routes through `KNOWLEDGE_INDEX.md`, consults **every** channel that covers the subject, adopts each channel's profile for that channel's material, and answers with per-channel attribution. Useful phrasings: “what do my channels say about …”, “how do I … according to …”, “compare what … and … say about …”, “give me the full method for …”.

**In Claude Code elsewhere** — symlink the skills so they stay current:

```
cd "<library root>"
mkdir -p ~/.claude/skills
ln -s "$PWD/.claude/skills/tg-kb-navigator" ~/.claude/skills/tg-kb-navigator
```

   and give the session access to the library root. A single channel can be installed alone by symlinking its `agent-kb/` folder (instructions in its `agent-kb/README.md`).

**In claude.ai or another assistant** — give it `KNOWLEDGE_INDEX.md`, the `index/` folder and the channels' `topics/` folders (or one channel's zipped `agent-kb/`). Tell it to follow the protocol at the top of `KNOWLEDGE_INDEX.md`.

How an agent is expected to behave (the protocol in `KNOWLEDGE_INDEX.md`): start from the **concept index** `index/concepts.md` — pick the concept(s) matching the question and take every topic listed under them, from every channel and every area → as a safety net, one `find` with the concept's synonyms and the user's own words in Russian and English (`find --concept <slug> "<words>"`), because channels file the same subject under different areas and not every phrasing is tagged → open the area index of the obvious area and of its neighbours (each also lists, under *Also relevant*, topics filed under another area that teach the subject too) → for each relevant channel read its `agent-kb/SKILL.md` and adopt that persona and those constraints → read the matching knowledge files in full → synthesize across channels with attribution and caveats, and **surface the resources**: each topic file ends with *Resources and links*, and the agent gives the user the relevant files, guides, articles, studies, tools and websites (★ recommended first) with their links or file paths, plus products, books and courses labelled as external links; `index/resources.md` lists them all across channels. For lighter processing (an overview, a whole area at once, a tight context budget) agents read the NotebookLM study files instead — listed at the top of each area index and in each channel's routing tables — and return to the topic files when exact provenance or precise quotes matter. To locate material, any agent can run `python3 tg-archivist/archivist.py find "<query>" "<synonym>" "<term in the other language>" …`: it searches all knowledge bases at once, takes several queries in one call and merges the ranking (a topic found by several synonyms rises), matches Russian and English word forms (эмоции ~ эмоциональная, regulate ~ regulation), and shows each hit's area and which queries it matched. `--concept <slug>` adds every synonym of that vocabulary concept as a query and lifts the topics tagged with it; a query that names a concept (e.g. “саморегуляция”) also lifts that concept's topics.

### D. Use it as study material (NotebookLM or any AI tutor)

1. Each channel has a `notebooklm/` folder: one document per domain (long domains are split into parts) with the same full knowledge as the knowledge files, in lighter markup. Its `README.md` lists which file covers what.
2. **NotebookLM button** — on every topic in the hub and in each channel library (in the topic's header), and next to every area heading in the hub. It shows the file that holds this topic and the NotebookLM files of *every* channel on the same area, with links, **Copy folder path** and **Copy all file paths**.
3. For one subject across channels: upload everything in the ready-made folder `index/notebooklm/<area>/` (copies of every channel's files on that area, prefixed with the channel) into one notebook. In NotebookLM: *New notebook → Add source → Upload*; in the macOS file dialog press ⌘⇧G and paste the copied folder path.
4. For a whole channel: upload all files of its `notebooklm/` folder.
5. Ask the tool for an audio overview, a study guide, flashcards or a quiz. Citations look like `[#123]`; look any of them up in the channel library.

### E. Browse a subject yourself, across channels

1. Open [hub.html](hub.html).
2. Type the subject, pick **area** chips, or pick **concepts** — from the **Concept index** in the left bar (type in its search box, English or Russian; click its heading to fold it away), from the *Concepts* row above the results (the concepts with the most topics — its label says “top N of all”, and the *Area* label says how many areas there are), or from the concept tags on any topic card. To narrow by kind of source, use the type tags at the top of the right-hand **Sources** panel (*Telegram channels*, *Books*): only sources of the chosen kinds stay, and only the areas and concepts they cover are listed. To narrow to particular sources, click their **source cards** in the right-hand **Sources** panel (click its heading to fold it away); areas and concepts that none of the selected sources cover are then greyed out. Areas are listed in four group boxes side by side (Body & Health, Mind & Psychology, Life, Work & Change, Science, Technology & Society — set by `groups` and each area's `group` in `areas.json`), each with its total number of topics (filed under it or also relevant to it). The source cards show only the sources that have topics on the selected areas and concepts (and the search), biggest first: by their number of matching topics while something is selected, otherwise by their total number of topics. Kinds, areas, concepts and sources are multi-select: several can be on at once (topics in any of them). For concepts, the **ANY | ALL** switch under the concept search (repeated in the banner above the results) decides whether a topic needs any or all of the selected concepts — e.g. three concepts on ALL plus two areas shows the topics in those two areas tagged with all three; in ALL mode each concept in the index says how many topics carry it together with the ones already selected, and `#concept=a,b&match=all` links to such a view. Click an active one again to switch it off, or use *deselect all* at the end of the row once two or more are on; the **×** next to ANY | ALL deselects every concept. The search box stays pinned to the top of the window while you scroll, with the selected source types, areas and concepts under it (click one to deselect it); changing a selection while scrolled down brings the results back to their start. Topics from all channels appear in the centre grouped by area, each titled first and then labelled with its channel. Each area heading folds its section away (click it again to unfold; *fold areas* does all). A topic card starts compact — title, channel, place and concept tags; click it to see it in full (summary, questions it answers, a *Frameworks (N)* toggle, resources, path of the knowledge file), and click its top again to fold it; *expand cards* / *collapse cards* do all. An area also shows, marked *also relevant*, topics filed under another area that teach the same subject; a concept shows every topic tagged with it, whatever its area, with the concept's definition and synonyms. `hub.html#concept=<slug>` (or `#concept=a,b`) opens concepts directly, and each channel library links its topics' concepts there. The source cards (progress, library, README, NotebookLM pack, agent skill; for a book also **Open the book**) sit in the right-hand panel under *Add / append knowledge base*; clicking a card outside its links switches that source's filter on or off.
3. Click a topic to read it in the channel library; click any `#id` chip there to unfold the original message, and click the same chip again (or the × on the message) to fold it away — the page returns to where you were. **NotebookLM** on a topic or area lists the matching study files from all channels.

### F. Check something against the original

In a channel library, click the citation chip. For text search across originals use the library's search box. Files: `parsed/messages.jsonl` (message text), `parsed/media_text.jsonl` (text from images and PDFs), `linked/telegraph/<page>/article.md` (the saved full text of a linked Telegraph longread; in the library it is shown under its post).

### G. Keep it healthy

- `python3 tg-archivist/archivist.py doctor` — lists anything stale, missing, unfinished, untagged (topics without concepts) or inconsistent (tags not in `concepts.json`, `also_areas` not in `areas.json`), with the command that fixes each.
- `python3 tg-archivist/archivist.py tag "<channel folder>" | --all [--apply]` — propose / apply cross-channel tags for existing topics (see 4H).
- `python3 tg-archivist/archivist.py concepts list` — every concept with its number of topics and channels; `concepts merge FROM INTO [--apply]` folds a duplicate concept into another; `concepts rename FROM TO [--label "…"] [--apply]` renames one (see 4H).
- `python3 tg-archivist/archivist.py linked "<channel folder>" | --all [--refresh]` — saves the Telegraph longreads the posts link to now (normally the `linked` stage does it); `doctor` lists links that could not be fetched yet (see 4K).
- `python3 tg-archivist/archivist.py sync` — regenerates every derived document that is out of date (hub, indexes, guide, libraries, study packs, skill packs, QA reports).
- `python3 tg-archivist/archivist.py list` / `status "sources/tg-channels/<channel>"` — progress.
- **Moved or renamed a folder?** Keep every knowledge base in `sources/<source type>/<source>/` and its exports in `raw-exports/`, then run `python3 tg-archivist/archivist.py relocate --all` (a dry run that shows what will change) and `relocate --all --apply`. It finds each knowledge base by its slug, re-points the registry, the configuration, every stored media path (parsed messages, text from images, the resource classifications) and the work orders, then regenerates the documents. `doctor` reports a knowledge base that needs it, and any export folder lying outside `raw-exports/`. Moving the whole library folder needs nothing: all stored paths are relative.
- Each channel's `99_qa_report.md` shows coverage, depth and any open issue. Depth QA judges the extracted knowledge only: the generated *Resources and links* section of a topic file is not counted, and a `<!-- depth-ok #id: reason -->` exception written anywhere in an extract part is kept in the assembled file and honoured.

### H. Cross-channel tags: also-relevant areas and concepts

Channels file the same subject under different areas — emotional regulation is *Mind & Emotions* in one channel and *Rest & Burnout* or *Meditation* in another. So besides its primary area (from its domain), every topic carries two tags in `topics/_taxonomy.json`:

- **`also_areas`** — up to 3 other areas where the topic is substantially relevant. Each area index lists such topics under **Also relevant — topics filed under another area**, and `KNOWLEDGE_INDEX.md` counts them per area.
- **`concepts`** — 2–6 cross-channel concept slugs from the shared vocabulary `concepts.json` (e.g. `emotional-regulation`, `burnout`, `sleep-hygiene`). Topics of different channels that share a concept can be read together, whatever their areas. A new concept is defined once (label, definition, English and Russian synonyms) and added to `concepts.json`.

**New channels and appends are tagged automatically**: the taxonomy work order fills both tags for every topic (and for every new topic after an append), reusing vocabulary concepts and defining new ones; the checker rejects missing or invalid tags with feedback. The taxonomy stage — and so the channel — is never complete while any topic lacks concepts: the runner issues a tagging work order for the untagged ones instead, and re-opens the stage of an already finished channel that has untagged topics.

**Re-tagging after extraction (automatic).** Tags chosen at the taxonomy stage are judged from short post cards, and a topic's tags do not follow its growth after an append. So once extraction finishes, the **retag** stage gives every topic whose extracted knowledge is new or has gained a part since its tags were last judged to the `tg-taxonomist` agent: it re-checks the tags against the full knowledge (summary, questions answered, frameworks, and the knowledge file itself), adds a concept for every subject the topic substantially teaches (posts usually cover more than one), drops ones it barely touches, revises `also_areas`, and rewrites the topic's scope line when it no longer describes what the topic contains. The result is applied automatically; `<channel>/work/retag/retag-NN.changes.md` lists every topic it changed. After an append only the topics that received new posts are re-checked.

**Tagging existing topics by hand** — `archivist.py tag`:

1. `python3 tg-archivist/archivist.py tag "<channel folder>"` (or `--all` for every channel) — a dry run. It writes a work order in `<channel>/work/tagging/` and prints it; give it to the `tg-taxonomist` agent (`Execute the work order at <prompt_file> exactly. Read it first.`; at most 2 at a time). Concepts proposed by other channels' pending proposals are offered to the worker, so channels converge on one vocabulary; whichever proposal is applied first adds the shared concept to `concepts.json`, and the others then simply reuse it.
2. Run the same command again: it validates the worker's proposal and renders `<channel>/work/tagging/tags.proposal.md` — a table per domain (topic → also-relevant areas → concepts, new concepts marked ★). Review it; edit `tags.proposal.json` if you want changes.
3. `python3 tg-archivist/archivist.py tag "<channel folder>" --apply` — writes only `also_areas` and `concepts` into `topics/_taxonomy.json`, adds new concepts to `concepts.json`, and syncs. Topics, post assignments and extracted knowledge are never touched; applying the same proposal twice changes nothing.

By default only untagged topics are proposed; `--retag` proposes tags for all topics again. `--run` lets a logged-in `claude` CLI do step 1's work order itself. `doctor` lists untagged topics, tags missing from `concepts.json`, invalid `also_areas`, topics still carrying a merged slug and incomplete vocabulary entries, each with the command that fixes it.

**The concept index.** Every `sync` joins `concepts.json` with every channel's tags into `index/concepts.md` (and `index/concepts.json`): an at-a-glance table (concept, channels, number of topics and areas, synonyms), then one section per concept listing every topic of every channel tagged with it — channel, topic, the area it is filed under, file path and one-line scope. `KNOWLEDGE_INDEX.md` links it (§3) and makes it step 1 of the agent protocol; the hub shows it as the *Concept* filter and the **Concept index** panel.

**Merging duplicate concepts.** When two concepts mean the same thing (for example `sleep-deprivation` and `sleep-hygiene`), run `python3 tg-archivist/archivist.py concepts merge sleep-deprivation sleep-hygiene` (several pairs at once are fine). The dry run lists the topics affected; add `--apply` to merge: the target concept gains the other's label and synonyms, the merged slug is kept as an *alias* (so workers and tags that still use it resolve to the target), every channel's taxonomy is re-tagged, and the library is synced. Running it again changes nothing. `concepts rename FROM TO [--label "New label"]` renames a concept the same way (dry run first, then `--apply`; the old slug stays as an alias). To reword a label, definition or synonyms, edit `concepts.json` directly and `sync`.

### I. Resources and links: nothing a post shares is lost

Posts often share something beyond their text: a PDF guide, a study or medical article, the website of a project, a free tool, a podcast — or a book, a product, a paid course, the author's own site. The `resources` stage (after extraction) collects **every link and every attached file** of every topic's posts — including posts excluded from the knowledge as announcements — and classifies each one once:

- **Resource** — usable directly: attached files (PDF guides, checklists, audio), articles and research papers, free guides and templates, free tools and apps, websites of projects and organisations, free videos, talks and podcasts.
- **External link** — products and shop pages (including book stores), courses and programmes (paid or not), services, personal and author websites, profiles and channels.
- **Skip** — only registration/payment/event logistics, cross-references to channel posts and broken links (still listed on the channel's *External links* page under *Skipped links*).

Each item gets a title (the real name of the book, article, project or person), a note (what it is, why the post shares it, the author's verdict) and ★ when the author recommends it. Clear-cut links are classified by code (links to the channel's own posts, social profiles); the rest go to the `tg-resource-curator` agent in work orders of 50 (at most 2 at a time). After an append only links not seen before are sent.

Where they show up: the end of every topic's knowledge file (*Resources and links*), the channel library's **Resources** and **External Links** pages, each topic card in the hub (*Resources & links*), the library-wide list `index/resources.md` (+ `.json`, by area), the area indexes (counts and ★ items per topic), and `find` (titles and notes are searchable). Answering agents are told to give the user the relevant items with their links or file paths. A wrong classification is fixed in `<channel>/work/resources/_resources.json`, then `sync`.

### J. Publish the library to GitHub (the public copy)

The library folder is a git repository whose remote is the public GitHub repository. Only the **synthesized knowledge** is published: the root documents (`hub.html`, `guide.html`, `README.md`, `KNOWLEDGE_INDEX.md`, `TG_INSIGHTS_GUIDE.md`, `areas.json`, `concepts.json`, `knowledge_index.json`, `kb_registry.json`) and `index/`; and per channel `library.html`, `README.md`, `SUMMARY.md`, `glossary.md`, `people.md`, `99_qa_report.md`, `_profile.md`, `topics/`, `notebooklm/`, `agent-kb/`, `resources/`. Never published: the toolkit (`tg-archivist/`, `Start Archivist.command`), `CLAUDE.md`, `.claude/`, raw exports, the saved longreads (`linked/`), the original posts (`library-messages.js`), `parsed/`, `work/` and the state files. Published files contain no machine-specific paths: every path is relative to the library root.

1. `python3 tg-archivist/archivist.py publish` — dry run: refreshes anything stale (`sync`), then lists what would change — judged against the canonical `.gitignore` that `--apply` will write, so a newly excluded folder (e.g. `linked/`) is not reported as a problem (added / modified / deleted), the **problems** that block publishing (a file outside the public set, a machine-specific path, a library that still embeds the original posts, a file over 50 MB, a required file missing) and **warnings** from `doctor` (e.g. a channel still being built — its finished topics are published, the rest show as *not extracted yet*).
2. `python3 tg-archivist/archivist.py publish --apply [-m "message"]` — rewrites `.gitignore` from `tg-archivist/lib/public.py`, (re)installs the git **pre-commit guard**, commits everything in the public set and pushes. A new channel is included automatically (every `sources/<type>/<source>/` folder follows the same rules).
3. If the push is refused with *Invalid username or token*, the stored GitHub token expired: create a fine-grained token (repository access: this repository only; permission *Contents: Read and write*), run `git push` in a terminal in the library folder and paste the token as the password. The commit is kept locally, so nothing is lost.

The pre-commit guard also blocks a plain `git commit` that would include anything outside the public set; `doctor` reports a missing guard, a changed `.gitignore` and any tracked file that should not be public. In the published copy, pages notice that the toolkit is absent: the **＋** button becomes **＋ Request a channel** (a form for suggesting new sources), citations name the original post without showing it, and a book's *Open the book* links become **Request the book / source** (a form for asking for the book or source itself; `SOURCE_REQUEST_URL` in `lib/ui.py`).

### K. Linked longreads: the article is the source, and it is kept

Channels often post a short pointer — "I wrote about this, full text here" — to a Telegraph article (telegra.ph). The article is the knowledge, and a Telegraph page can be deleted at any time. The `linked` stage (right after the media text) therefore saves every Telegraph article a post links to, **in full and permanently**, inside the channel folder:

- `linked/telegraph/<page>/article.md` — the readable full text (headings, lists, quotes), each image in place with the text found in it by OCR, and the article's own links listed at the end; `page.json` — the page as Telegraph delivered it; `img-NN.*` — its images.
- `parsed/linked_text.jsonl` — one row per post and article (title, author, status, text).

A saved page is never fetched again, so the copy survives the original (`linked --refresh` re-fetches pages that still exist and keeps the saved copy of any that has vanished). Articles linked *from inside* a saved article (series parts, follow-ups) are saved too, one level down, but are not attached to the post. Pages that were already gone are recorded as *missing*; pages that could not be reached (network) are retried on the next run and reported by `doctor`.

The saved text is **source for its post**, exactly like the text in an image: it is in every work order under the post as a `[LINKED ARTICLE …]` block, counts toward the post's size and depth checks, its quotes are verified verbatim, it is cited as `[article #id]`, and it is shown under the post in the channel library. When a post gains article text (a new channel, an append, or the first run of this stage on an existing channel), the post is re-judged if it had been excluded as a mere announcement, and every already-extracted topic part that contains it is re-opened so its knowledge file is rewritten to include the article in full; links inside the article go to the `resources` stage. The saved copies are raw source and are never published.

### L. Add a book or other document

A book, a long article, a report, a course handout — any **PDF, EPUB, DOCX, Markdown, plain-text or HTML** file — becomes a knowledge base of its own, side by side with the channels: same hub, same areas and concepts, same agent skill, NotebookLM pack and library page.

1. **Archivist panel**: paste the path of the file (or of a folder holding the files of one book) and press **Inspect**. The panel shows the title, author, year, pages and words it read from the file, and the folder the book will get (`sources/books/<slug>/`). PDF metadata is often incomplete — correct the title and author (the author name is used in citations and in the profile). Press **Build knowledge base**.
   **Command line**: `python3 tg-archivist/archivist.py init "<file or folder>" --title "…" --author "…" [--year 2022] [--name <folder-name>]`, then `/tg-archivist "sources/books/<name>"` in Claude Code.
2. The file is **copied** into `sources/books/<name>/raw-exports/<file>/` (moved, if it already lies inside the library), so the download can be deleted. The same file is never imported twice (it is recognised by its checksum).
3. What the build does, in order:
   - **parse** — the text is read (PDF: the built-in macOS PDF engine, with OCR for pages that have no text layer — and for the whole document when its text layer is broken (letters silently dropped by a bad font encoding, detected by comparing sample pages with OCR); elsewhere the `pypdf` package; EPUB, DOCX, Markdown, text and HTML need nothing) and cut into **passages**: one per PDF page, or ~450-word chunks of flowing text that never cross a chapter heading. Running headers and footers (a copyright line on every page) and printed page numbers are removed; printed page numbers are matched to PDF pages, so citations give the page as printed in the book. The **table of contents** is recovered from the PDF's bookmarks, else from the printed contents page (even when its layout scrambled the order), else from the headings. `00_recon.md` shows what was found.
   - **cards** — each passage is classified; title, copyright, contents, divider and blank pages, indexes and back-cover promotion are excluded.
   - **taxonomy** — topics are built from the passages **with the contents as a guide, not a cage**: a chapter that teaches several things is split, short chapters on one subject are merged, and a topic may gather pages from different chapters (a crisis plan in chapter 1 joins the crisis skills of chapter 3). Every topic gets the same cross-channel areas and concepts as channel topics, so the book appears next to the channels on the same subject.
   - **extract → retag → resources → profile → assemble → QA → index** — as for a channel. Exercises, worksheets and reflection prompts are reproduced in full; the profile describes the book (author, stance, audience, terms of use, caveats).
4. **Citations**: a passage is cited like a message, and the knowledge files add the printed page — `[msg #40, p. 37]` means passage 40 (page 40 of the PDF), printed page 37. Agents cite books as «Title», p. 37. In the book's library every `#40` chip unfolds the passage with its page and section and an **Open page 40 in the book** link; **Open the book** under the title and the *Files & Media* page open the book file from `raw-exports/`. In a published copy (without the file) these read **Request the book / source** and lead to a request form.
5. **More than one file**: a companion workbook, a second volume or an appendix is added to the same book with **Append** (panel) or `archivist.py append "sources/books/<name>" "<file>"` — or drop the file into the book's `raw-exports/` folder and use **Append** on its card. Each document gets its own block of passage ids (the second starts at 1001), so nothing cited before moves.
6. **Changed file**: replacing a book file by a corrected version re-parses it (it is recognised by its checksum) and re-opens every finished topic part whose passages changed.

7. **Many books at once, unattended — the ingest queue**: add each book with `archivist.py init`, then put them in the queue in the order you want them processed: `archivist.py queue add "sources/books/<a>" "sources/books/<b>" …`. `archivist.py queue run` works through the queue **one knowledge base at a time** (each with `archivist.py run --parallel 2`, so it needs the standalone Claude CLI logged in — 4A step 5). When a worker stops on the account's **usage limit** (5-hour or weekly) or an overloaded API, the run stops cleanly with status *limited*, without using up the work order's attempts, and the next run picks up exactly there. A macOS launch agent (`~/Library/LaunchAgents/com.tg-insights.ingest-queue.plist`, calling `tg-archivist/bin/ingest-queue.sh`) runs the queue every hour and at login; only one run at a time (a lock), and the Mac has to be awake. `archivist.py queue status` shows each item (`queued`, `done`, `stuck` with its units); the log is `tg-archivist/logs/queue.log`. A *stuck* book is skipped so the others go on: fix its units as in 4G, then `queue run --retry-stuck`. Stop the schedule with `launchctl bootout gui/$(id -u)/com.tg-insights.ingest-queue`.

Copyright: the book's text stays local — `raw-exports/`, `parsed/` and the passage file of the library (`library-messages.js`) are never published (4J). The knowledge files, with their verbatim quotes, are published like a channel's; leave a book out of a public copy if its licence does not allow that.

## 5. Why nothing goes stale

There is one source of truth per channel (the exports, the extracted parts in `work/extract/`, the taxonomy and the profile). **Everything else is generated** and carries a fingerprint of what it was built from. The generator runs:

- after every Archivist step (`next`, `check`, `run`), so partial progress is visible immediately;
- at the start of every Claude Code session in the library root (hook in `.claude/settings.json`);
- when the Archivist panel starts and while it is open;
- on demand with `archivist.py sync`.

Skills installed by symlink always read the current files. Copies uploaded elsewhere (claude.ai, NotebookLM) are snapshots — re-upload after an update.

## 6. Rules for agents working in this folder

1. **Answering questions**: use the skill `tg-kb-navigator` and follow the protocol in `KNOWLEDGE_INDEX.md` (books are sources like channels; cite them with the printed page). Start from the concept index `index/concepts.md`, then search with the concept's synonyms and several Russian and English terms (`find --concept <slug> …`) and scan neighbouring areas, not only the obvious one. Consult every relevant channel; adopt each channel's `agent-kb/SKILL.md` profile for its material; cite `<channel> · <topic> [msg #id]`.
2. **Adding or updating knowledge** (channels and books): use the skill `tg-archivist`. Never write knowledge files freehand outside a work order; the extraction standard `tg-archivist/prompts/EXTRACTION_STANDARD.md` is binding.
3. **Never edit generated files** (section 3 marks them). Change the source of truth or the generator, then run `sync`.
4. **When you change the structure, a screen, a command, a skill or a user action**, update `tg-archivist/docs/guide_template.md` in the same change and run `sync`. `doctor` warns when the template is older than the code it describes.
5. Fidelity: source only, quotes verbatim, uncertainty marked `(!)`, announcements and logistics excluded.

## 7. Live inventory

### Knowledge bases

| Source | Folder | Messages / passages | Dates / pages | Topics extracted | Knowledge words | Exports / documents | Status |
|---|---|---|---|---|---|---|---|
| [На балансе с Катей Стрельниковой](sources/tg-channels/na-balanse/library.html) | `sources/tg-channels/na-balanse/` | 686 | 2023-12-04 → 2026-11-15 | 42/42 | ~283,692 | 2 | complete |
| [deep mind 2.0](sources/tg-channels/deep-mind2.0/library.html) | `sources/tg-channels/deep-mind2.0/` | 1597 | 2019-11-10 → 2026-11-17 | 52/52 | ~500,998 | 2 | complete |
| [Human Gazing Upon Machine](sources/tg-channels/human-machine/library.html) | `sources/tg-channels/human-machine/` | 560 | 2022-03-21 → 2026-11-12 | 25/25 | ~116,201 | 1 | complete |
| [Нейропряность](sources/tg-channels/neurospicy/library.html) | `sources/tg-channels/neurospicy/` | 731 | 2024-02-10 → 2026-10-04 | 26/26 | ~176,259 | 1 | complete |
| [(нейро)разнообразная психология](sources/tg-channels/neurodiv_psy/library.html) | `sources/tg-channels/neurodiv_psy/` | 326 | 2023-03-15 → 2026-11-07 | 15/15 | ~73,461 | 1 | complete |
| [Читаю мысли](sources/tg-channels/chitayu-mysli/library.html) | `sources/tg-channels/chitayu-mysli/` | 781 | 2023-09-18 → 2026-09-09 | 23/23 | ~70,130 | 1 | complete |
| [This is too much](sources/tg-channels/this-is-too-much/library.html) | `sources/tg-channels/this-is-too-much/` | 239 | 2022-08-12 → 2026-11-19 | 22/22 | ~109,036 | 1 | complete |
| [Аутизм и СДВГ в опыте и книжках](sources/tg-channels/autizm-i-sdvg-v-opyte-i-knizhkah/library.html) | `sources/tg-channels/autizm-i-sdvg-v-opyte-i-knizhkah/` | 262 | 2023-04-01 → 2026-11-20 | 18/18 | ~98,427 | 1 | complete |
| [The Neurodivergent Friendly Workbook of DBT Skills](sources/books/nd-friendly-dbt-workbook/library.html) (book) | `sources/books/nd-friendly-dbt-workbook/` | 81 | 81 pages | 19/19 | ~23,538 | 1 | complete |
| [Color Psychology and Color Therapy: A Factual Study of the Influence of Color on Human Life](sources/books/color-psychology-and-color-therapy/library.html) (book) | `sources/books/color-psychology-and-color-therapy/` | 358 | 358 pages | 24/24 | ~92,069 | 1 | complete |
| [Mind/Body Techniques for Asperger's Syndrome](sources/books/mind-body-techniques-for-aspergers/library.html) (book) | `sources/books/mind-body-techniques-for-aspergers/` | 153 | 153 pages | 17/17 | ~47,157 | 1 | complete |
| [Sex, Sexuality and the Autism Spectrum](sources/books/sex-sexuality-and-the-autism-spectrum/library.html) (book) | `sources/books/sex-sexuality-and-the-autism-spectrum/` | 175 | 175 pages | 20/20 | ~66,242 | 1 | complete |
| [The Asperger Love Guide](sources/books/the-asperger-love-guide/library.html) (book) | `sources/books/the-asperger-love-guide/` | 91 | 91 pages | 12/12 | ~30,967 | 1 | complete |
| [An Exact Mind: An Artist with Asperger Syndrome](sources/books/an-exact-mind/library.html) (book) | `sources/books/an-exact-mind/` | 81 | 81 pages | 9/9 | ~24,429 | 1 | complete |
| [Качество жизни](sources/books/kachestvo-zhizni/library.html) (book) | `sources/books/kachestvo-zhizni/` | 71 | 71 pages | 15/15 | ~20,224 | 1 | complete |
| [The Asperger Couple's Workbook](sources/books/the-asperger-couples-workbook/library.html) (book) | `sources/books/the-asperger-couples-workbook/` | 146 | 146 pages | 16/16 | ~47,647 | 1 | complete |
| [The Other Half of Asperger Syndrome (Autism Spectrum Disorder)](sources/books/the-other-half-of-asperger-syndrome/library.html) (book) | `sources/books/the-other-half-of-asperger-syndrome/` | 95 | 95 pages | 17/17 | ~44,329 | 1 | complete |
| [PCR Protocol: Plan-Cope-Recover](sources/books/pcr-protocol/library.html) (book) | `sources/books/pcr-protocol/` | 4 | 4 pages | 1/1 | ~1,711 | 1 | complete |
| [Аутичное выгорание: инструменты](sources/books/autistic-burnout-toolkit-ru/library.html) (book) | `sources/books/autistic-burnout-toolkit-ru/` | 108 | 108 pages | 18/18 | ~27,967 | 1 | complete |
| [Why Self-Control Seems (but May Not Be) Limited](sources/books/why-self-control-seems-limited/library.html) (book) | `sources/books/why-self-control-seems-limited/` | 7 | 7 pages | 2/2 | ~6,493 | 1 | complete |
| [Стратегии маскинга (камуфляжа)](sources/books/strategii-maskinga/library.html) (book) | `sources/books/strategii-maskinga/` | 6 | 6 pages | 2/2 | ~3,204 | 1 | complete |

### Cross-channel areas

Energy & Resource (6 topics, 1 channel(s)), Rest & Burnout (17 topics, 3 channel(s)), Sleep (4 topics, 3 channel(s)), Nutrition (5 topics, 1 channel(s)), Movement & Body (12 topics, 3 channel(s)), Women's Health (1 topics, 1 channel(s)), Chronic Illness & Disability (6 topics, 2 channel(s)), Wellness, Gadgets, Longevity (13 topics, 3 channel(s)), Mind & Emotions (54 topics, 13 channel(s)), Psychotherapy & Inner Work (14 topics, 6 channel(s)), Psychiatry & Mental Health (17 topics, 3 channel(s)), Neurodiversity (105 topics, 13 channel(s)), Meditation & Contemplation (11 topics, 2 channel(s)), Attention & Digital Wellbeing (3 topics, 1 channel(s)), Balance & Life Philosophy (10 topics, 3 channel(s)), Behaviour Change, Coaching (5 topics, 2 channel(s)), Leadership & Organizations (14 topics, 1 channel(s)), Interviews & Community (3 topics, 1 channel(s)), Neuro- & Cognitive Science (16 topics, 4 channel(s)), Science & Research (14 topics, 2 channel(s)), Technology & AI (2 topics, 1 channel(s)), Society & Politics (10 topics, 2 channel(s)), Relationships & Family (49 topics, 5 channel(s)), Environment & Design (4 topics, 1 channel(s))

### Skills

- `/tg-archivist` — Build or update a knowledge base from a local Telegram HTML export folder — a new channel, or APPEND a newer export to a channel that already has a knowledge base — or from a BOOK or other document (PDF, EPUB, DOCX, Markdown, text
- `/tg-kb-navigator` — Answer from the library of Telegram-channel and book knowledge bases, drawing on EVERY channel and book that covers the subject. Use when the user asks what a channel/author says or teaches, asks a subject question the channels ma

### Worker agents

- `tg-card-mapper` — Produces compact per-post cards (gist, keywords, kind, themes) for a batch of Telegram posts (or of book passages) from a tg-archivist work order. Use for work orders whose agent field is tg-card-mapp
- `tg-insight-extractor` — Writes one full-depth knowledge file for a topic of a Telegram-channel or book knowledge base from a tg-archivist work order. Use for every work order whose agent field is tg-insight-extractor.
- `tg-media-transcriber` — Transcribes text from images and PDFs of a Telegram export verbatim when local OCR is unavailable. Use for work orders whose agent field is tg-media-transcriber.
- `tg-qa-verifier` — Independent fidelity spot-check of a finished Telegram-channel or book knowledge base — samples insights from knowledge files and verifies that the cited messages actually support them. Use after tg-a
- `tg-resource-curator` — Classifies the links and files shared in a Telegram channel's posts from a tg-archivist work order — resource (usable directly — files, articles, studies, free tools, project websites), external link 
- `tg-taxonomist` — Builds or updates the topic tree of a Telegram-channel or book knowledge base from a tg-archivist work order — the bottom-up Domains → Topics taxonomy (with cross-channel areas, also-relevant areas an

### Commands (`python3 tg-archivist/archivist.py …`)

- `archivist.py init` — FOLDER [--title T] [--slug S] [--name N] [--set k=v ...]  new knowledge base in sources/tg-channels/<name>/
- `archivist.py init` — FILE_OR_FOLDER [--title T] [--author A] [--year Y] [--name N] ...  a BOOK or other document
- `archivist.py append KB_DIR [NEW_EXPORT_DIR] [--force]` — (a book: add a further document, e.g. a companion workbook)
- `archivist.py relocate KB_DIR | --all [--apply]` — after a knowledge base or its export folders were moved/renamed:
- `archivist.py next` — KB_DIR [--limit N]   run deterministic stages; print open work orders (JSON)
- `archivist.py check` — KB_DIR [--unit ID] [--final]    validate finished work orders
- `archivist.py status KB_DIR` — stage table
- `archivist.py run` — KB_DIR [--parallel N] unattended loop (needs a logged-in `claude` CLI)
- `archivist.py sync` — [--if-stale] [--quiet] regenerate every derived document that is out of date
- `archivist.py find` — "query" ["synonym" "other language" ...] [--concept SLUG] [--limit N] [--kb SLUG] [--json]
- `archivist.py tag` — KB_DIR | --all [--apply] [--retag] [--run]  cross-channel tags (also_areas + concepts) for
- `archivist.py concepts list | merge FROM INTO [FROM INTO ...] | rename FROM TO [--label L]` — [--apply]  the shared
- `archivist.py queue add KB_DIR ... | run [--parallel N] [--retry-stuck] | status` — a resumable ingest queue: `run`
- `archivist.py doctor` — report anything stale, missing, untagged or inconsistent
- `archivist.py publish [--apply] [-m MSG]` — publish the library to its GitHub repository (the library folder is the
- `archivist.py list` — 

Pipeline stages: recon → parse → media → cards → taxonomy → extract → retag → resources → profile → assemble → qa → index.

## 8. Troubleshooting

- **“＋ Add / append” says it could not start the Archivist** — double-click `Start Archivist.command` once (it installs the launcher the button uses; `python3 tg-archivist/app/launcher.py status` shows whether it is installed and for which library), then press the button again. If the browser asked whether to open *TG Archivist* and you declined, press the button again and allow it.
- **The panel still shows a command to copy although Claude Code is installed** — the panel runs Claude through the standalone `claude` CLI, which has its own sign-in. Press **Log in to Claude CLI** on the panel (or run `claude auth login` in a terminal); the badge turns green and cards get **Run with Claude**.
- **The panel shows “needs Claude”** — paste the shown `/tg-archivist …` command into Claude Code opened in the library root.
- **A stage is stuck** — `archivist.py status "<channel folder>"`, then read the unit's issues in `_state.json`; re-running `/tg-archivist` retries with the checker's feedback.
- **A page looks out of date** — `archivist.py sync`, then reload. `archivist.py doctor` explains what was stale.
- **A channel disappeared from the hub, or its photos and files no longer open, after a folder was moved or renamed** — make sure it sits in `sources/<source type>/<source>/` with its exports in `raw-exports/`, then `archivist.py relocate --all --apply` (see 4G).
- **Text from an image is wrong** — recognition is automatic; image-derived content is cited as `[img #id]` so it can be checked against the picture in the library.
