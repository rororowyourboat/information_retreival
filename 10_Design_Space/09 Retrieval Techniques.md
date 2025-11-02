# Retrieval Techniques

How queries are matched to documents.

Exact lexical match

- Inverted indexes, BM25. Fast and strong precision for well‑formed queries.

Approximate nearest neighbor (ANN)

- Vector DBs (FAISS, HNSW, Milvus, Pinecone) over dense embeddings.

Hybrid retrieval

- Merge BM25 + ANN via score fusion or learning‑to‑rank.

Generative retrieval

- Model predicts doc IDs/passages directly (GenIR, RETRO). Emerging.

See also: [[10 Reranking]], [[11 Generation (RAG, GenIR)]]

