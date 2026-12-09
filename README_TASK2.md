
python scripts/ingest.py --reset
python eval/run_ablation.py       # 4 configs x 10 questions -> docs/ablation_results.md
pytest -q                         # + test_rrf.py, test_config.py, test_retriever.py
```
Config switches (`config.yaml` -> `retrieval:`): `use_vector`, `use_bm25`, `use_reranker`, `use_query_rewrite` (bonus), `top_k`, `candidate_k` (50), `rrf_k`, weights.
Per call: `Retriever.retrieve(q, use_bm25=False, top_k=3)`. Env override: `EKA_RETRIEVAL__USE_BM25=false`.
Default chosen: **hybrid + reranker** (see ablation table in `docs/ablation_results.md`).
Backends auto-detect `sentence-transformers` (embeddings + cross-encoder); otherwise offline fallbacks are used and reported in the table header.
