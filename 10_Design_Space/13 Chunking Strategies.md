# Chunking Strategies

Preprocessing long documents for chunk-level retrieval.

Naïve chunking

- Fixed-size windows (e.g., 512 tokens). Simple but ignores semantics.

Semantic segmentation

- Split on logical/structural boundaries (headings, paragraphs) to preserve coherence.

Adaptive chunking

- Use embedding drift or topic shifts to decide boundaries.

Summarization & distillation

- Extract salient sentences (extractive) or compress with LLMs (abstractive).
- Store alongside full chunks; index both.

Multi-view representation

- Maintain full-text and summary embeddings; fuse at retrieval.

See also: [[12 Metadata & Summarization]], [[14 Context Optimization]]

