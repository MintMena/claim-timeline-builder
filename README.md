# Claims Timeline Builder

**An AI tool that reads every document in an insurance claim and builds one dated timeline of what happened, with a quote from the source for every event.**

Built by a team at the MSU AI Club for an Auto-Owners Insurance client project (Fall 2026).
It uses only made-up (synthetic) claim data and is a proof of concept, not connected to any company system.

![Timeline view: events grouped by date, each tagged by type](docs/images/timeline_picture.png)

---

## The problem

A claim file can hold 10+ documents: police reports, adjuster notes, emails, estimates,
invoices, payment records, spreadsheets and photos. To understand a claim, a reviewer has to read
all of them and piece together the order of events by hand.

## What it does

1. **Upload** a claim's documents (PDF, Word, CSV, text, images, or a `.zip`).
2. **Generate** a timeline. An AI model reads each document and lists the events in it.
3. **Review** the result: every event shows its date, its type (loss, contact, inspection,
   estimate, repair, payment, decision), a confidence score, and the exact quote it came from.
4. **Confirm, edit or reject** events, then export to JSON, CSV, Markdown or a printable page.

![Each event links to the exact quote from its source document](docs/images/timeline_evidence.png)

## How it works

![Pipeline: read files, find events, build the timeline, save, score](docs/claims_pipeline.png)

AI is used for one job only: finding events. Everything that has to be exact is ordinary
Python code that can be tested:

- **Quotes are checked.** If the model's quote isn't really in the document, the event is flagged.
- **Dates are calculated by code, not the AI.** "Two days after the call" is resolved against the
  document's date, so there are no off-by-one guesses.
- **Repeats are merged.** The same inspection told by 3 documents becomes 1 event.
- **Conflicts are flagged, not hidden.** If two documents disagree on a date or amount,
  both values are kept and the event is marked for review.
- **Optional checks:** OCR for images and scans (Azure), and a second check of doubtful events
  against a vector search of the case (Pinecone).

## Results

Scored against Auto-Owners' human-made answer keys:

| Difficulty level | What makes it hard | Claims | Recall | Precision | F1 |
|---|---|---|---|---|---|
| Level 2 | Dates referenced from other events | 30 | 100% | 98% | **99%** |
| Level 4 | Dates spread across documents | 30 | 96% | 86%* | **90%*** |

- \* with the optional second check turned on (79% precision / 86% F1 without it).
- Cost: about **$0.003 per document**. Model answers are cached, so re-running costs nothing.
- **1,400+ automated tests**, run on every push with GitHub Actions.
- Level 3 (relative dates) is left out of the table: the answer key gave every event the same
  date. Against corrected keys it scored 94% F1.

## My role

I was on the **data and validation** side of the team:

- Wrote **hand-made answer keys** for 10 Level 1 claims and built **5 harder test cases**
  (Levels 2–4) to measure accuracy.
- Ran the **Level 1 model comparison** (Claude, GPT, Gemini and others) used to choose the model.
- Wrote the **event-counting rules** in the v4 extraction prompt, which raised Level 1 precision
  from 61% to 66% with no loss in recall.
- Converted Auto-Owners' answer keys to JSON and brought in the **Level 5–6 test data**
  (60 claims with seeded conflicts and gaps).
- Designed an alternative **"paper timeline" UI** (`frontend/designs/paper_timeline.py`).

## Tech stack

| Area | Tools |
|---|---|
| Language | Python 3.12, `uv` |
| AI model | LLM via OpenRouter, JSON output checked with Pydantic |
| Search / RAG | Pinecone vector database, LlamaIndex, OpenAI embeddings |
| OCR | Azure Document Intelligence |
| Backend | FastAPI |
| Frontend | Streamlit |
| Deploy & testing | Docker Compose, GitHub Actions, `unittest` (no paid calls in tests) |

## Run it

Needs [uv](https://docs.astral.sh/uv/) and Docker. Copy `.env.example` to `.env` and add your API keys.

```bash
docker compose up -d --build
```

Open http://127.0.0.1:8502. To see sample cases without any API key, start the app and run
`uv run python frontend/seed_demo.py`.

Run the tests (no API keys needed):

```bash
uv sync
uv run python -m unittest discover tests
```

More detail: [developer guide](docs/DEVELOPMENT.md) · [architecture](docs/ARCHITECTURE.md) ·
[step-by-step running guide](docs/RUNNING.md)

## Project layout

```
timeline_pipeline/   the core pipeline: ingest → extraction → assembly → verification
backend/             FastAPI app and case storage
frontend/            Streamlit reviewer app
eval/                scoring scripts (precision, recall, F1 against answer keys)
prompts/             versioned AI prompts
tests/               1,400+ unit tests
docs/                architecture, diagrams, guides
reference/, data/    synthetic test claims and answer keys
```

## Credits

Team project by Srikar (lead, frontend), Hitesh and Mehrshad (backend), and Mint and Yernar
(data and validation), for the MSU AI Club × Auto-Owners client program.
This repo is my copy of the [original team repo](https://github.com/SrikarC6/claims-timeline-generator);
the team's Azure deploy setup was removed.
