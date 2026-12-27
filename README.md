# ♞ Checkmate: an Arabic RAG academic advisor for Birzeit University

Students ask about university rules and study plans in Arabic, formal or Palestinian dialect. Checkmate answers **only from official Birzeit documents**, cites the document, section and page, and **refuses** when the documents don't cover the question.

Built for the **IEEE RAG Hackathon** (Bethlehem University, 7 November 2026) by **Team Checkmate**: Aboud Fialah, Fadi Bassous and Adnan Odeh. The build session lasted 4.5 hours, starting from a base template prepared the night before.

**Python 3.12 · OpenAI API · NumPy · BM25 · PyMuPDF · Tesseract OCR · Streamlit · SQLite**

## What it does

- **Cited answers in Arabic**, streamed, with numbered citations that link to the source text and page.
- **Dialect and follow-up questions**, rewritten into a clear formal-Arabic query before searching.
- **Two-layer refusal**: a similarity threshold stops off-topic questions before the LLM is called, and a prompt rule catches on-topic questions the documents don't answer.
- **Course tracker**: students tick the courses they passed and see what is left and what they can register for next (Computer Engineering 2026 plan).
- **Admin and analytics pages**: manage documents, rebuild the index, and see refusal rate, latency and unanswered questions.

## How it works

```mermaid
flowchart LR
    subgraph Indexing
        D[PDF, DOCX, MD, TXT] --> L[Load and clean Arabic text<br/>OCR for scanned pages]
        L --> S[Split by section or article]
        S --> E[Embed]
        E --> I[(Search index)]
    end
    subgraph Answering
        Q[Question] --> R[Rewrite to formal Arabic]
        R --> H[Vector search + BM25<br/>merged with RRF]
        I --> H
        H --> G{Similar enough?}
        G -- No --> X[Refuse]
        G -- Yes --> A[Answer from sources<br/>with citations]
    end
```

The index covers **42 documents** (36 regulations, the 625-page undergraduate guide, 4 engineering study plans and a scanned ministry decision), split into **1,763 sections**.

The hardest part was the data. The regulation PDFs store Arabic words reversed, so page numbers are recovered by aligning clean text with the PDF. Course codes are looked up directly in the study plan, because embeddings handle codes like `ENCS3350` poorly.

## Results

Measured on 16 questions written before tuning, including dialect, multi-turn, conflicting-version and out-of-scope questions:

| Setup | Hit@4 | Refusal accuracy | Correct | Faithful | Avg. time |
|---|---|---|---|---|---|
| First run | 0.77 | 0.88 | 0.77 | 0.85 | 3.4 s |
| **Final system** | **0.92** | **1.00** | **1.00** | **1.00** | 3.0 s |
| Final, without BM25 | 0.92 | 1.00 | 1.00 | 1.00 | 2.9 s |
| Final, without query rewriting | 0.92 | 0.94 | 0.92 | 0.85 | 1.5 s |

This is a small test set, and it was also used to find and fix problems, so treat the final scores as a check on these cases and not as expected accuracy on new questions. "Correct" and "Faithful" are graded by an LLM, using the same model that writes the answers. The failure analysis is in [`template/README.md`](template/README.md#evaluation).

## Run it

You need Python 3.12, [uv](https://docs.astral.sh/uv/), an OpenAI API key, and Tesseract with Arabic for the scanned document (`brew install tesseract tesseract-lang` on macOS).

```bash
git clone https://github.com/iAboud98/Checkmate-RAG-Hackathon.git
cd Checkmate-RAG-Hackathon/template
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt
cp .env.example .env
```

In `.env`, set `OPENAI_API_KEY`. For a quick local look, also set `AUTH_ENABLED=false`; to use logins, see [the setup guide](template/README.md#install-and-run).

Build the index (about 5 minutes, embedding cost well under $1), then start the app:

```bash
.venv/bin/python -m src.ingest.build_index
.venv/bin/streamlit run app/Home.py
```

To run the evaluation, which also calls the OpenAI API:

```bash
.venv/bin/python eval/run_eval.py
```

## Repository

| Path | Contents |
|---|---|
| [`template/`](template/) | **The final application**: ingestion, retrieval, generation, app and evaluation |
| [`demo/`](demo/) | A smaller practice RAG system about a fictional university, written for learning |
| [`docs/`](docs/) | Business plan, lessons learned, hackathon guide and an early code walkthrough |
| [`deck/`](deck/) | Pitch deck |

Good places to start in the code: [`answer.py`](template/src/generation/answer.py) (the pipeline), [`hybrid.py`](template/src/retrieval/hybrid.py) (search) and [`sections.py`](template/src/ingest/sections.py) (chunking).

## Limitations

- A hackathon prototype, not an official Birzeit University service. The registrar and academic advisors have the final word.
- Older versions of a regulation can crowd the newest one out of the search results. Removing duplicates by version is the next step.
- The course tracker covers Computer Engineering only, and 5 of its 50 courses are flagged for a manual prerequisite check.
- Login has no rate limiting, so it isn't ready for public deployment.

## Credits and AI disclosure

- **AI use:** the team used Claude Code as a coding assistant throughout, including for the base template, the data import, the interface and the evaluation set. The full log is in [`template/AI_USAGE.md`](template/AI_USAGE.md).
- **Documents:** Birzeit University regulations, undergraduate guide and study plans, provided by the hackathon organizers. They belong to their owners.
- **Libraries and other credits:** listed in [`template/README.md`](template/README.md#ai-disclosure-and-attribution).
