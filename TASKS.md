# Task 1: RAG over documents, with evaluation

**Goal:** build a question-answering system over a collection of documents, and prove with numbers how good it is.

```
docs ──load──▶ text + metadata ──chunk──▶ chunks ──embed──▶ vectors ──index──▶ vector index
                                                                                    │
question ──embed──▶ query vector ──────────────────search────────────────▶ top-k hits
                                                                                    │
                                                    hits + question ──▶ LLM ──▶ answer + citations
                                                                                    │
                                              golden Q&A set ──▶ evaluate retrieval and answers
```

The part most people skip: **the evaluation is the project.** A RAG demo takes an afternoon. Knowing whether a change made it better or worse is the senior skill.

## Stack (defaults, swap if you like)

| Step | Default | Alternatives |
|---|---|---|
| Environment | Python 3.11+, `uv` | |
| Load | `pymupdf` for PDF, BeautifulSoup for HTML, plain read for Markdown | `unstructured`, `docling` |
| Embed | `sentence-transformers` with `BAAI/bge-small-en-v1.5` (runs fine on a Mac) | `bge-base`, `e5`, Voyage or other embedding APIs |
| Index | Plain NumPy first, then FAISS or Chroma | pgvector, Qdrant, LanceDB |
| Answer | Claude via the `anthropic` SDK: `claude-haiku-5-5` while developing, `claude-opus-5-5` for the final comparison. Read the model from `ANSWER_MODEL` in `.env` | Your own vLLM endpoint from Task 3 |
| Judge | `claude-haiku-5-5` with `output_config={"effort": "low"}`. Read from `JUDGE_MODEL` | Ragas, for comparison later |

Costs: see "Keeping API costs down" in the roadmap. On Haiku 5.5 a full eval run costs well under a dollar.

## Pick a corpus

20–200 documents where you can judge whether an answer is right. Ideas: the documentation of a tool you use, a set of public annual reports, papers in a field you know. Nothing confidential, since this goes on GitHub. If the files are large or licensed, commit a `scripts/download_data.py` instead of the files.

## Suggested layout

```
rag-eval-lab/
  rag/            ingest.py  chunk.py  embed.py  index.py  retrieve.py  answer.py
  eval/           golden.jsonl  run_eval.py  judge.py
  configs/        baseline.yaml  hybrid.yaml  rerank.yaml ...
  results/        one CSV/JSON per eval run (commit these)
  scripts/        download_data.py
  tests/
```

## Milestones

### M1: Load
- [ ] `ingest.py` reads a folder of PDF, Markdown and HTML files
- [ ] Each document becomes records of `{doc_id, source, page, text}`
- [ ] Clean up: repeated headers/footers, broken hyphenation, extra whitespace

**Done when:** `python -m rag.ingest data/` prints document count, page count and total characters, and you have checked three documents by eye.

### M2: Chunk
- [ ] Fixed-size chunker (for example 500 tokens with 50 overlap)
- [ ] Structure-aware chunker (split on headings and paragraphs first, then by size)
- [ ] Every chunk keeps `chunk_id`, `doc_id`, `page` and its position in the document

**Done when:** you can print any chunk with its source and page, and you know the chunk size distribution (min, median, max).

### M3: Embed
- [ ] Embed all chunks in batches and normalise the vectors
- [ ] Cache embeddings on disk, keyed by model name + chunk text hash, so re-runs cost nothing

**Done when:** re-running ingest with no changes finishes in seconds.

### M4: Index
- [ ] Brute-force cosine similarity with NumPy (understand it before using a library)
- [ ] The same search with FAISS or Chroma
- [ ] Save the index to disk and load it at query time

**Done when:** `python -m rag.search "your question"` returns the same top 5 from both implementations.

### M5: Hits (retrieval)
- [ ] `retrieve(question, k)` returns the top-k hits with scores and metadata
- [ ] A debug print that shows each hit's score, source, page and first lines
- [ ] Keyword search with BM25 (`rank_bm25`), combined with vector search by reciprocal rank fusion (hybrid)
- [ ] A cross-encoder reranker (for example `BAAI/bge-reranker-base`) over the top 20–50 candidates

**Done when:** vector, hybrid and reranked retrieval are switched by config, not by editing code.

### M6: Answer = LLM
- [ ] Prompt with the question and the numbered hits. Instruct the model to answer only from the hits, cite them as `[1]`, `[2]`, and say it doesn't know when the hits don't contain the answer
- [ ] Return `{answer, citations, hits_used, latency_ms, input_tokens, output_tokens}`
- [ ] A CLI, and optionally a minimal web UI (FastAPI or Streamlit)

**Done when:** answers carry citations that point to the right chunk, and an off-topic question gets "I don't know" instead of an invented answer.

### M7: Evaluate the answer
- [ ] **Golden set** in `eval/golden.jsonl`, 40–100 rows: `{question, reference_answer, source_doc, source_page}`. Write about 20 by hand. Generate more by giving an LLM random chunks, then review every generated question. Make about 10% unanswerable from the corpus.
- [ ] **Retrieval metrics** (no LLM needed): hit rate@k (is the source chunk in the top k?) and MRR
- [ ] **Answer metrics** with an LLM judge: correctness against the reference, faithfulness (every claim is supported by the hits), citation accuracy, correct refusal on unanswerable questions
- [ ] **Check the judge:** grade 20 answers yourself, compare with the judge, report the agreement rate
- [ ] Latency (p50, p95) and cost per question, from `response.usage`
- [ ] `make eval CONFIG=configs/baseline.yaml` writes one results file to `results/`, including which answer and judge models were used
- [ ] Do all tuning on Haiku 5.5. Then run your best configuration once more with `ANSWER_MODEL=claude-opus-5-5`: is the quality gain worth roughly 40× the cost?
- [ ] Send full eval runs through the Message Batches API (half price)

**Done when:** you have a table comparing at least four configurations (chunk size, k, embedding model, hybrid on/off, reranker on/off) plus a Haiku vs Opus row, and you can explain why the best one wins.

## Stretch goals

- Query rewriting, multi-query retrieval or HyDE
- Metadata filters (date, document type)
- Incremental updates: add or delete one document without rebuilding the whole index
- Compare your pipeline with Claude's built-in Citations feature (documents passed directly) on the same golden set
- A GitHub Actions job that runs a 10-question smoke eval on every push

## README checklist

- [ ] Architecture diagram
- [ ] Run it in three commands or fewer
- [ ] Results table across configurations
- [ ] Three failure cases with your analysis of why they failed
- [ ] Design decisions and what you would do next

## You should be able to answer afterwards

- Why do small chunks help retrieval but can hurt answer quality?
- When does BM25 beat embeddings, and why does hybrid help?
- How do you know your LLM judge can be trusted?
- What changes at 10 million documents (approximate index choice, sharding, keeping the index fresh)?
