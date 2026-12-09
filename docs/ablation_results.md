# Retrieval ablation (10 questions)

embedder: `st:sentence-transformers/all-MiniLM-L6-v2`, reranker: `cross-encoder:cross-encoder/ms-marco-MiniLM-L-6-v2`, chunks: 414

| Configuration | Hit@5 | Hit@1 | MRR | Latency (ms/query) |
|---|---|---|---|---|
| 1. Vector only | 100% (10/10) | 90% | 0.93 | 12.1 |
| 2. Hybrid (vector+BM25 RRF) | 90% (9/10) | 40% | 0.57 | 12.9 |
| 3. Vector + reranker | 100% (10/10) | 100% | 1.00 | 712.6 |
| 4. Hybrid + reranker | 100% (10/10) | 100% | 1.00 | 740.2 |
| 5. (bonus) Hybrid + reranker + query rewrite | 100% (10/10) | 100% | 1.00 | 720.2 |
