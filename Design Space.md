# Design Space

This is the MOC for the information retrieval design space. It mirrors the presentation structure and links to focused topic notes.

The design space is grounded in an epistemic framework: all retrieval is structured loss, operating across a stack from raw system reality through data capture, information structuring, purpose-relative projection, and knowledge construction. See [[10_Design_Space/00 Epistemic Foundations]] for the full treatment.

- Presentation: [[00_Presentation_Flow/Presentation Flow]]

## Overview

```mermaid
graph LR
  A[Design Space] --> B[Data Landscape]
  B --> B1[Unstructured]
  B --> B2[Semi-structured]
  B --> B3[Structured]
  A --> C[Query Landscape]
  C --> C1[Fact]
  C --> C2[Procedural]
  C --> C3[Analytical]
  C --> C4[Contextual]
  A --> D[Representation]
  D --> D1[Sparse]
  D --> D2[Dense]
  D --> D3[Hybrid]
  D --> D4[Graph]
  D --> D5[Summarized]
  A --> E[Retrieval]
  E --> E1[Lexical]
  E --> E2[Semantic]
  E --> E3[Hybrid]
  E --> E4[Generative]
  A --> F[Reranking & Generation]
  F --> F1[Cross-encoders]
  F --> F2[LLM rerankers]
  F --> F3[RAG]
  F --> F4[GenIR]
  A --> G[Metadata & Summarization]
  G --> G1[Tags]
  G --> G2[Semantic chunking]
  G --> G3[Summaries]
  G --> G4[Multi-view]
  A --> H[Context Optimization]
  A --> I[Dynamic Retrieval Loop]
  A --> J[Post-retrieval Processing]
  J --> J1[Dedup]
  J --> J2[Clustering]
  J --> J3[Context assembly]
  A --> K[Systems & Evaluation]
  K --> K1[Vector DBs]
  K --> K2[Benchmarks & Metrics]
```

## Sections

- [[10_Design_Space/00 Epistemic Foundations]]
- [[10_Design_Space/01 Introduction]]
- [[10_Design_Space/02 Attention & Context]]
- [[10_Design_Space/03 Central Design Question]]
- [[10_Design_Space/04 Retrieval as Decision]]
- [[10_Design_Space/05 Data vs Query Landscape]]
- [[10_Design_Space/06 Data Landscape]]
- [[10_Design_Space/07 Query Landscape]]
- [[10_Design_Space/08 Data Representation]]
- [[10_Design_Space/09 Retrieval Techniques]]
- [[10_Design_Space/10 Reranking]]
- [[10_Design_Space/11 Generation (RAG, GenIR)]]
- [[10_Design_Space/12 Metadata & Summarization]]
- [[10_Design_Space/13 Chunking Strategies]]
- [[10_Design_Space/14 Context Optimization]]
- [[10_Design_Space/15 Dynamic Retrieval Loop]]
- [[10_Design_Space/16 Post-retrieval Processing]]
- [[10_Design_Space/17 Systems & Evaluation]]
- [[10_Design_Space/18 Implications for Automation]]
- [[10_Design_Space/19 Design Principles]]
- [[10_Design_Space/20 Conclusion]]

## References

- [[90_References/IR References]]

