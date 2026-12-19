# rag-eval-lab

> Question answering over <your corpus>, with an evaluation harness that measures retrieval and answer quality.

**Status:** 🚧 work in progress (see [TASKS.md](TASKS.md))

## What it does
<!-- 2–3 sentences: the corpus, the kind of questions, what makes this more than a demo (the eval). -->

## Architecture
<!-- Diagram: load → chunk → embed → index → retrieve → answer → evaluate -->

## Quickstart
```bash
uv sync
python scripts/download_data.py
make eval CONFIG=configs/baseline.yaml
```

## Results
<!-- Golden set: N questions (M unanswerable). Judge agreement with human grading: X%. -->

| Config | Answer model | Hit rate@5 | MRR | Correctness | Faithfulness | Refusal accuracy | p95 latency | $/question |
|---|---|---|---|---|---|---|---|---|
| baseline | Haiku 5.5 | | | | | | | |
| hybrid | Haiku 5.5 | | | | | | | |
| hybrid + rerank | Haiku 5.5 | | | | | | | |
| hybrid + rerank | Opus 5.5 | | | | | | | |

## Failure analysis
<!-- Three questions it got wrong and why. -->

## Design decisions
<!-- Chunking strategy, embedding model, index, prompt, judge: what you chose and the trade-off. -->

## Next steps
