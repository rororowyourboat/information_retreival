# Data Representation

How text/documents are encoded.

Lexical (sparse)

- Classic keyword vectors: TF‑IDF, BM25. Each token is a dimension; very interpretable.

Dense embeddings

- Neural vector spaces: DPR, sentence‑BERT, CLIP/OpenAI embeddings. Capture semantics beyond word overlap.

Late interaction / expansion

- SPLADE (sparse learned expansions), ColBERT (token‑level late interaction). Between sparse and dense: interpretable yet semantically richer.

Hybrid representations

- Combine sparse and dense (e.g., BM25 + DPR, SPLADE + ColBERT) for robustness.

See also: [[06 Data Landscape]], [[09 Retrieval Techniques]]

