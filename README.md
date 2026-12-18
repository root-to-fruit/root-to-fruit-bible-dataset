---
license: cc-by-4.0
language:
  - en
pretty_name: Root to Fruit — 66-Book Plain-English Bible Study Dataset
size_categories:
  - 10K<n<100K
task_categories:
  - question-answering
  - text-retrieval
  - text-generation
tags:
  - bible
  - christianity
  - theology
  - scripture
  - devotional
  - worship
  - rag
  - pastoral
  - education
configs:
  - config_name: verses
    data_files:
      - split: train
        path: data/verses_*.jsonl
  - config_name: chapters
    data_files:
      - split: train
        path: data/chapters.jsonl
  - config_name: glossary
    data_files:
      - split: train
        path: data/glossary.jsonl
  - config_name: guidance_topics
    data_files:
      - split: train
        path: data/guidance_topics.jsonl
---

# Root to Fruit — 66-Book Plain-English Bible Study Dataset

> **Root to Fruit helps people understand the Bible chapter by chapter — and respond to it through prayer, reflection, and worship.**

An open, structured, non-commercial Christian Bible study dataset covering **all 66 books, 1,189 chapters, and 31,102 verses** of the Bible, published by [Root to Fruit](https://root-to-fruit.faith) under the **Creative Commons Attribution 4.0 International (CC-BY-4.0)** licence.

Designed for **Retrieval-Augmented Generation (RAG)**, Christian study tools, educational apps, and instruction fine-tuning — helping models explain Scripture with warmth, historical context, and clarity rather than dry academic jargon or hallucinated commentary.

---

## Dataset Summary

| Config | File(s) | Rows | Description |
| :--- | :--- | ---: | :--- |
| `verses` | `data/verses_old_testament.jsonl`, `data/verses_new_testament.jsonl` | 31,102 | Verse-by-verse **B:E Project** plain-English essence, historical context, meaning, life lesson, cross-references, and Hebrew/Greek word notes |
| `chapters` | `data/chapters.jsonl` | 1,189 | Chapter-level pastoral devotionals, reflection questions, practical life applications, and modern cultural relevance |
| `glossary` | `data/glossary.jsonl` | 68 | A–Z plain-English Biblical & theological glossary definitions with Scripture references |
| `guidance_topics` | `data/guidance_topics.jsonl` | 10 | Curated Comfort & Direction pastoral guides for real-life struggles (anxiety, burnout, forgiveness, grief, doubt, etc.) |

---

## Important Note on Bible Translation Text (Why Raw KJV Text Is Omitted)

To keep this dataset 100% openly licensed under **CC-BY-4.0** worldwide (including in the United Kingdom, where the King James Version text is subject to Crown Patent rights administered by Cambridge University Press), **raw Bible translation text is intentionally omitted**.

Every row is keyed by canonical Scripture reference (`reference`, `book`, `book_slug`, `chapter`, `verse`), allowing developers to join it seamlessly with any openly licensed or public-domain Bible translation (such as the Berean Standard Bible, World English Bible, or KJV where permitted).

---

## What Is the B:E Project?

**B:E Project** stands for the **Bible:Essence Project** — whose aim is to provide a clear essence of the meaning of Scripture in plain English, rather than a heavy theological deep dive that can alienate everyday readers. It is written to illuminate Scripture, never to replace it.

---

## Schema

### `verses` (`data/verses_old_testament.jsonl` & `data/verses_new_testament.jsonl`)
- `id`: Unique slug (e.g. `"romans-8-28"`)
- `reference`: Canonical reference (e.g. `"Romans 8:28"`, `"Psalm 23:1"`)
- `testament`: `"Old Testament"` or `"New Testament"`
- `book`, `book_slug`, `chapter`, `verse`
- `be_project_essence`: Plain-English essence of the verse
- `historical_context`: Cultural, literary, or historical background
- `meaning`: Plain-English explanation of what the verse means
- `life_lesson`: Practical spiritual takeaway
- `see_also`: Related Scripture cross-references *(AI-assisted; see Methodology below)*
- `original_language_notes`: Hebrew/Greek transliteration & Strong’s Concordance notes *(AI-assisted; see Methodology below)*
- `source_url`: Canonical page on `https://root-to-fruit.faith`

### `chapters` (`data/chapters.jsonl`)
- `id`, `reference`, `testament`, `book`, `book_slug`, `chapter`
- `devotional_title`, `devotional_body`, `reflection_questions`
- `life_application`, `modern_relevance`
- `source_url`, `markdown_api_url`

---

## Methodology & Authorship Transparency

In the interest of complete honesty and scholarly humility:
- **Verse-by-Verse Research & Editorial Consensus:** Each verse across all 66 books was researched by gathering feedback from **five different AI models** alongside traditional study resources (YouVersion Bible study plans, Bible study books, and reference websites). The creator of Root to Fruit compared those responses to identify inaccuracies or inconsistencies and then **personally created, edited, and curated the final study content** — including the **B:E Project** plain-English essence, historical context, verse explanations, life lessons, devotionals, and practical applications — based on the consensus drawn from that multi-model feedback.
- **AI-Assisted Companion Elements:** The **`see_also`** cross-references and **`original_language_notes`** (referencing Strong’s Exhaustive Concordance `H`/`G` numbers, Brown–Driver–Briggs Hebrew Lexicon, and Thayer’s Greek Lexicon) accompanying each verse were generated with AI assistance. The free companion AudioBooks hosted on Root to Fruit are narrated using natural British English AI neural voices.
- Readers and developers are warmly encouraged to examine the biblical text directly alongside these study notes. Full details are published at [root-to-fruit.faith/about#methodology](https://root-to-fruit.faith/about#methodology).

---

## Paired Worship Music (3,567 Curated Chapter Pairings)

Every single one of the **1,189 chapters** on [Root to Fruit](https://root-to-fruit.faith) — and via the live Chapter Markdown/JSON API (`/api/bible/{book}/{chapter}`) — is paired with **3 curated worship songs** (combining timeless classic hymns and contemporary UK/global worship & gospel songs, periodically reviewed).

Designed as a **reflective devotional step before or after reading**, each pairing includes a short pastoral note connecting the song’s themes to the chapter and an outbound **Play on YouTube** link (zero copyrighted audio hosted, zero tracking cookies).

### Original Songs Inspired by Scripture

Alongside the curated pairings, Root to Fruit is writing **original worship songs for individual Bible chapters** — **58 chapters so far** (including Psalm 23, Romans 8, John 3, Philippians 4, Isaiah 40 and Micah 6), each with full lyrics, a Scripture connection explaining how the song relates to specific verses, and a free `.m4a` download at https://root-to-fruit.faith/songs. Lyrics are written by Root to Fruit; vocals and music are currently AI-generated. These songs are devotional responses inspired by Scripture, not Scripture itself, and are not included in this dataset.

---

## Live Companion Endpoints & Free Resources (No Auth, Zero Tracking)

- **Free Dual-Voice Bible AudioBooks — the complete Bible, all 66 books and 1,189 chapters (Stream or Download `.m4a`):** https://root-to-fruit.faith/audiobooks
- **Website & Free 66-Book PDFs & EPUB eBooks:** https://root-to-fruit.faith/downloads
- **7-Day Reading Plans & 6-Week Small-Group Packs (A4 Printable):** https://root-to-fruit.faith/plans
- **Bible:Essence Mobile App (Free, Offline, Ad-Free, Zero Personal Data Collected):** https://root-to-fruit.faith/app
- **Worship Library, 20 Life-Theme Pages (`/worship/{theme}`) & Permanent Song Archive (`/worship/archive`):** https://root-to-fruit.faith/worship
- **Original Chapter Worship Songs (lyrics, Scripture connections & free downloads, `/songs/{slug}`):** https://root-to-fruit.faith/songs
- **A–Z Biblical Glossary (68 Dedicated Term Pages `/terminology/{slug}`):** https://root-to-fruit.faith/terminology
- **Guided Reading Pathway & Genre Guide:** https://root-to-fruit.faith/start-here
- **Printable Small-Group Guides (A4):** https://root-to-fruit.faith/group-guide
- **Live AudioBook Manifest (JSON — all 1,189 chapters across all 66 books):** https://root-to-fruit.faith/api/audio-manifest
- **Live AudioBook & Podcast RSS 2.0 Feed:** https://root-to-fruit.faith/audio-feed.xml (also on [Apple Podcasts](https://podcasts.apple.com/podcast/id6847115274), [Spotify](https://open.spotify.com/show/5rKB50OHTH0vWcHaZkQoZi) & [Amazon Music](https://music.amazon.co.uk/podcasts/87de4f25-2242-492e-84db-aa6618c1b506))
- **Official Media CDN (Cloudflare R2 — PDFs, EPUBs, AudioBooks, original songs & Android APK):** `https://media.root-to-fruit.faith`
- **Hugging Face Dataset:** https://huggingface.co/datasets/root-to-fruit/root-to-fruit-bible-study
- **GitHub Mirror:** https://github.com/root-to-fruit/root-to-fruit-bible-dataset
- **OpenAPI 3.1 Schema:** https://root-to-fruit.faith/openapi.json
- **Hybrid Agent Search (`/.well-known/search`):** `https://root-to-fruit.faith/.well-known/search?q={query}`
- **Full Chapter Markdown/JSON API (includes 3 paired worship songs per chapter):** `https://root-to-fruit.faith/api/bible/{book}/{chapter}`
- **API Documentation:** https://root-to-fruit.faith/api-docs
- **Site Guides (`llms.txt` & `llms-full.txt`):** https://root-to-fruit.faith/llms.txt · https://root-to-fruit.faith/llms-full.txt

*Dataset and companion links last verified and updated: 18 December 2026.*

---

## Quick Start (Python / Hugging Face `datasets`)

```python
from datasets import load_dataset

verses = load_dataset("root-to-fruit/root-to-fruit-bible-study", "verses", split="train")
chapters = load_dataset("root-to-fruit/root-to-fruit-bible-study", "chapters", split="train")
print(verses[0]["reference"], "->", verses[0]["be_project_essence"])
```

---

## Licence & Attribution

This dataset is released under **Creative Commons Attribution 4.0 International (CC-BY-4.0)**. You are free to share, adapt, and use this dataset for RAG, research, education, or model training, provided you give appropriate credit and link back to **Root to Fruit** (`https://root-to-fruit.faith`).

### Suggested Citation

> Root to Fruit (2026). *Root to Fruit — 66-Book Plain-English Bible Study Dataset (B:E Project)*. Available at https://root-to-fruit.faith (CC-BY-4.0).

```bibtex
@dataset{root_to_fruit_2026,
  author       = {{Root to Fruit}},
  title        = {{Root to Fruit — 66-Book Plain-English Bible Study Dataset (B:E Project)}},
  year         = {2026},
  url          = {https://root-to-fruit.faith},
  license      = {CC-BY-4.0}
}
```
