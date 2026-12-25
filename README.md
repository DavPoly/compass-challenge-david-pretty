# Ask the Archive

Question answering over an archive of 3,048 PDFs in French and English. Every
answer cites its source documents, and the web app highlights the supporting
quote on the PDF page.

**3rd place** in "Ask the Archive", a campus-wide competition (2026). It scores
45.00 / 45 on the competition's 20 sample questions.

**[Watch the 2-minute demo](https://youtu.be/lkWiLNiX0Ww)** (in French for now) ·
**[Read the 2-page report](REPORT.pdf)**

![Architecture overview](public/architecture_diagram.jpg)

## How it works

1. **Route.** Regex rules, then one LLM call, sort each question into a family
   (direct lookup, multi-hop, aggregation, superseded version, and so on).
2. **Retrieve.** Hybrid search combines BM25 and multilingual embeddings in an
   embedded Qdrant index. Aggregation and version questions have their own
   deterministic pipelines.
3. **Draft.** The LLM writes a short answer with a verbatim quote for each source.
4. **Verify.** Python checks that each quote is in its document and that each
   value in the answer is backed by a quote or a calculation. Mismatches lower
   the confidence level.

It runs on CPU, with no database server to set up. The design decisions,
measurements and limitations are in the [report](REPORT.md).

## Before you run it

**The PDFs are not in this repository.** The challenge organizers supplied them,
and `answer.py` stops with an error if `corpus/` contains no PDF. To run the
project, put the challenge PDFs in `corpus/` at the root of the repository.

The interface of the web app is in French for now.

## Installation

Requires Python 3.11 or later.

1. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Linux / macOS
   .venv\Scripts\activate           # Windows (cmd or PowerShell)
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

```bash
export LLM_BASE_URL=...   # any OpenAI-compatible API
export LLM_API_KEY=...
export LLM_MODEL=...
python answer.py questions.jsonl answers.jsonl
```

In Windows PowerShell, use `$env:LLM_BASE_URL = "..."`, and so on.

`answers.jsonl` contains one line per question, for example
`{"id": "s01", "answer": "30", "citations": ["doc_0042"], "status": "answered"}`.
`status` is `answered`, `not_found` or `conflict`.

Good to know:

- **Ready-made index:** the index (embedded Qdrant) is already built and
  committed in `index/`. There is no manual indexing step.
- **New PDFs:** at startup, `corpus/` is compared with the index manifest (size,
  then SHA-1). Only documents that were added, changed or removed are
  reindexed. If the sync fails, the failure is logged and the existing index is
  used.
- **Dense model:** the multilingual embedding model is downloaded on the first
  run and cached in `.cache/models/`. If it cannot be loaded, search falls back
  to BM25 alone.
- **Time budgets:** 60 s per question, a global deadline of 17 min, and 8
  threads. A question that fails, runs over budget or is not processed before
  the deadline gets a `not_found` line, so `answers.jsonl` always has one line
  per id.
- Detailed progress is logged to stderr.

### Interactive mode

The viewer is a local web app. It answers questions typed into its top bar and
lets you check the answers:

```bash
python scripts/serve.py [--run traces/<run>]
```

It needs the same `LLM_BASE_URL`, `LLM_API_KEY` and `LLM_MODEL` variables as
`answer.py`. Then open http://127.0.0.1:8000 (use `--port` to change the port).
The page shows:

- the processing steps live (routing, search, drafting, validation, citation
  checks, page rendering);
- the answer, with its citations highlighted in the source pages;
- the questions you have asked, saved in `traces/live/` and reloaded on restart,
  under "Questions posées" (questions asked).

After each run, `answer.py` writes one trace per question to `traces/<run>/`.
Pass `--run traces/<run>` to add that run to the page and check it: verified and
unverified citations, confidence, and conflicting sources.

The server listens on `127.0.0.1` only, has no authentication, and processes one
question at a time. `answer.py` does not depend on it.

## Error messages

Errors go to stderr. The pipeline's `ERROR` messages are prefixed with the date
and logger name (omitted below). Exit code 0 means the run finished, even if some
answers are `not_found`.

| Situation | Code | Message |
|---|---|---|
| `LLM_BASE_URL`, `LLM_API_KEY` or `LLM_MODEL` missing or empty | 1 | `Error: Missing environment variables: LLM_BASE_URL, LLM_API_KEY, LLM_MODEL. Set them before running (export LLM_BASE_URL=...; export LLM_API_KEY=...; export LLM_MODEL=...).` (only the missing variables are listed) |
| `corpus/` missing or without PDFs | 1 | `No PDF found in corpus directory <repo>/corpus. Run the command from the repo root and put the PDFs in corpus/.` |
| Questions file not found | 1 | `Cannot read questions file <path>: No such file or directory. Pass the path of an existing questions.jsonl.` |
| Wrong number of arguments | 2 | `usage: python answer.py questions.jsonl answers.jsonl` |
| Unreadable index | 1 | `Cannot open the index at <repo>/index: <reason>` |
| Output file not writable | 1 | `I/O error while answering <path>: <reason>` |

`corpus/` is checked before the questions file.

LLM API errors: a temporary error (timeout, 429, 408, 409, 5xx) is retried with
exponential backoff (3 attempts, honoring `Retry-After`). If the API stays
unavailable, or if it rejects the key, model or URL, the question is logged with
a hint (check `LLM_API_KEY`, `LLM_MODEL` or `LLM_BASE_URL`) and gets `not_found`.

## Libraries

Versions are pinned in `requirements.txt`:

- `fastembed==0.9.1`: dense embeddings (multilingual MiniLM, ONNX) and sparse
  BM25 vectors, without PyTorch.
- `onnxruntime==1.32.0`: inference engine for the fastembed models.
- `openai==3.51.0`: client for the OpenAI-compatible API (`LLM_BASE_URL`).
- `pdfplumber==0.11.10`: text and table extraction from the PDFs.
- `pydantic==2.14.3`: schemas and validation of the model's replies.
- `qdrant-client==1.20.0`: hybrid dense + BM25 index, embedded (no server).

## Tests and code quality

```bash
pip install -r requirements-dev.txt
ruff check .
mypy --strict archive scripts answer.py
pytest -q
```
