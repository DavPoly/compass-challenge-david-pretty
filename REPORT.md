# Ask the Archive: report

David Pretty · `compass-challenge-david-pretty` · score on the 20 samples: **45.00 / 45**

## 1. Overview

**Problem.** 3,048 fictional PDFs from Brumeval (≈ 2M tokens, twice the model's
context window), in French and English, with typos, tables and successive
versions. Answers must be short, cite the documents, and say `not_found` or
`conflict` when appropriate, in under 20 min for 60 questions, on CPU.

**Approach: a routing model that directs each question to a deterministic pipeline for its category, hybrid RAG, and validation in Python.**

![Architecture of "Ask the Archive"](public/architecture_diagram.jpg)

**Stack.** Python 3.11, pdfplumber (text and tables), embedded Qdrant
(pre-built, committed index, synced at startup using a size + SHA-1 manifest:
only added or changed PDFs are reindexed), fastembed (BM25 and multilingual
MiniLM in ONNX, without PyTorch), the `openai` SDK, pydantic. No server, no GPU.

**Error handling.** Missing `LLM_*` variable, corpus or file: explicit message
and exit code 1. API: timeouts, 429 and 5xx are retried with backoff (3 attempts,
honoring `Retry-After`). Malformed output: JSON schema, then JSON found in the
text, then a repair request. Budgets of 60 s per question and 17 min in total:
any question that fails gets a `not_found` line, so the file always has one line
per id. Dense model unavailable: fallback to BM25 alone.

**Traceability and observability.**

- *Controlled citations.* A citation is accepted only if the document is among
  the question's RAG search results.
- *Grounded answers.* For each source, the model gives a verbatim quote; Python
  checks that the quote really is in the document. Each value in the answer
  (amount, date, number) must be found in a verified quote or come from a
  calculation done in Python. A mismatch does not block the answer: it lowers
  the confidence level (high, medium, low), which is computed by fixed rules.
- *One trace per question.* A JSON file (`traces/<run>/`) records the router's
  plan, the retrieved documents and their scores, the draft, validation issues,
  rejected citations, the grounding result, the final answer and the duration of
  each step. Progress is also logged to stderr.
- *Readable without opening the JSON.* The free-angle app (section 3) shows these
  steps live and draws a box around each piece of evidence on the PDF page.

## 2. Trade-offs and results

| Decision | Rejected alternatives | Why |
|---|---|---|
| Pre-built index, embedded hybrid Qdrant | Extraction at launch; Qdrant or Elasticsearch server | Extraction takes ≈ 0.17 s/doc (≈ 9 min); only a `pip` install was allowed, so no Docker |
| No chunking: one document = one index entry | Separating tables, and splitting the text by document section | The longest PDF is 644 words, so every document fits whole in the prompt. Splitting would have separated a table from its header (an invoice amount without its client) and filled several top-k slots with the same document. The expected citation is a `doc_id`, so a whole document is the right unit |
| Routing by the same LLM (1 call, structured plan) | Small classification model, either trained or a decision model such as JEV | A classifier would be faster, cheaper and consistent from one call to the next. For lack of time and training data (20 samples), the provided LLM also does the routing; regex rules run before it |
| No question validation step | Input filter (off-topic or meaningless questions) | For simplicity, and because the router already turns any absurd question into `not_found` |
| Deterministic pipelines + a single draft call | ReAct agent with free choice of tools | Predictable time and cost. Aggregation lists every invoice and sums in exact decimals in Python; multi-hop follows shared codes (BRV-, F-, C-), then the draft's `missing` field (≤ 3 drafts) |
| Dense MiniLM, on the first 128 tokens | e5-large (2.2 GB); longer window | MiniLM is the smallest model within 0.02 of the best recall (recall@16: 0.79 → 0.82, +0.07 on paraphrases). Only the start of each document is embedded; the whole document would have been preferable, but indexing and querying on a local CPU exceeded the budget. BM25 covers the full text |
| Top-k 16 after RRF fusion, no reranker | Reranker (jina, bge) on the top 30 candidates | BM25 and dense search each return 50 candidates, fused with RRF; the top 16 documents go into the prompt. With 8, aggregations lost invoices; 16 keeps the prompt short. A reranker would have helped here (paraphrases, French questions on English documents, version order), but it cost 20 to 35 s per question (jina, 11.8 GB of RAM) and 105 to 140 s (bge) on CPU, beyond the 20 min budget |

Timing: 5.2 s per question on average (max 13.8 s, 8 in parallel); 20 s cold
start, including the dense model download.

**Accepted risks.** Only twenty samples: the pipelines may be overfitted. An
aggregation or version question that is misrouted is not recovered. The dense
model is downloaded at launch (BM25 fallback). Local Qdrant storage is tied to the
pinned versions.

## 3. Free angle: "verify in one click"

**Context.** The score on 20 samples measures the system, not each answer. In
real use there is no answer key, so it must be possible to judge an answer on
its own.

**Limits of RAG, and what the app shows for each one.** [Demo video](https://youtu.be/lkWiLNiX0Ww) (in French for now)

| Limit | Consequence | In the app |
|---|---|---|
| A citation is an identifier, not evidence | The reviewer has to reopen the PDF and look for the sentence | The quote is boxed on the image of the PDF page: green if it appears verbatim in the document |
| The model can cite one document and take the value from elsewhere | A plausible, cited answer that is not supported | Each value that was not found is named, for example "$0.53 - not found in the sources" |
| A confidence level given by the model is not reliable | No way to know which answers to review | Confidence is computed by rules, and "Why this confidence?" lists the rules that were triggered |
| Search can miss the right document | A `not_found` does not say whether the document exists | The documents consulted are listed with their scores |
| Conflicting versions and sources | The reviewer sees only one value | Conflicting sources are shown side by side |
| The pipeline is a black box | Impossible to know which step failed | The steps appear live (routing, search, drafting, hop, validation, verification), then stay below the answer with their durations |

*The app's interface is in French for now; the labels quoted above are translated.*
