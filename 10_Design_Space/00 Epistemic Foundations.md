# Epistemic Foundations

Before any retrieval technique can be chosen — before chunking strategies, embedding models, or reranking pipelines — a more fundamental question must be answered: **what does it mean to represent a system, and what is necessarily lost in the process?**

This note establishes the epistemic framework that underpins the entire design space. It draws on work in [The Epistemic Architecture of Models and Tools](https://notebooklm.google.com/notebook/759ffe49-62bc-41bb-a278-24dd2c540c5b).

---

## The Epistemic Stack

Every act of retrieval — a human scanning a document, a search engine ranking results, an LLM assembling context — passes through the same layered pipeline:

```
SYSTEM (high-dimensional reality)
    │
    │  Ontological Cut
    │
    ▼
DATA (knower-independent capture)
    │
    │  Structuring
    │
    ▼
INFORMATION (structured, queryable state)
    │
    │  Projection
    │
    ▼
VIEW (purpose-relative output)
    │
    │  Interpretation
    │
    ▼
KNOWLEDGE (knower-internal understanding)
```

Each layer builds on the previous one. Each transition involves governed loss — an intentional reduction of dimensionality that increases fitness for a specific purpose.

> Representation structures the system. Projection restricts access. Knowledge emerges in interpretation.

---

## Layer Definitions

**System.** The raw, high-dimensional process being modeled. Reality is dense, continuous, and does not come pre-labeled. It contains more information than any agent can attend to.

**Data.** The first act of capture — recording observations according to a schema. Data is *knower-independent*: it exists regardless of who will use it. But capture is never innocent. Your ontology (what kinds of things exist, what properties they have, how they relate) precedes and shapes your data. The schema you choose is already a commitment about what matters.

**Information.** Structured data organized into a queryable state space — the *base representation* or *intermediate representation (IR)*. This is not a summary; it is a constrained subspace of the system, holding entities, relations, and constraints. The base representation faces pressure from two directions: it must be rich enough to support multiple views, but it cannot capture everything, because a model that captures everything is just a useless copy of reality.

**View.** A purpose-relative projection of the base representation. Views are not simplifications in a pejorative sense — they are *semantic commitments*. A view for a domain expert shows structural invariants. A view for a business stakeholder shows outcomes and sensitivities. Each view answers a different question about the same underlying reality. What a view deliberately hides is as important as what it shows.

**Knowledge.** What emerges when a specific knower interprets a specific view. Knowledge is *knower-internal* — the system itself does not hold knowledge; it holds information from which knowledge can be constructed. Different knowers, interpreting the same view, may construct different knowledge.

---

## Loss Boundaries and Tradeoffs

At every transition in the stack, something is deliberately discarded. These losses are not bugs — they are the mechanism by which raw reality becomes actionable understanding.

| Transition | Loss Type | What Is Governed |
|---|---|---|
| System → Data | **Ontological cut** | What entities, relations, and properties to capture. Everything outside the schema is invisible to downstream processing. |
| Data → Information | **Structuring loss** | How to index, chunk, and represent captured data. Choices here determine what can be queried and how. |
| Information → View | **Relevance filter** | Which subset of the base representation to surface for a given purpose. A view optimized for one consumer will actively mislead another. |
| View → Knowledge | **Action constraint** | The interpretation narrows understanding to what is actionable. This is where reasoning meets decision-making. |

> Every layer increases actionability by reducing dimensionality. The art is in the principled lossyness.

### The Compounding Effect

Loss compounds across layers. A fact excluded at the ontological cut can never be surfaced by even the best retrieval system. A poorly chunked document cannot be rescued by a sophisticated reranker. A view that hides a critical dimension cannot produce knowledge that depends on it.

This is why retrieval system design must reason *backwards* from the knowledge needs of the consumer to the ontological commitments at the point of capture.

---

## The Null Tool Argument

A common concern with structured retrieval systems is that they impose bias — that the tool's ontology constrains thinking. The null tool argument addresses this directly:

**The absence of a tool is itself a tool.** When you decline a structured representation, you do not eliminate representation. You simply make it:

- **Implicit** rather than explicit
- **Private** rather than shared
- **Unexamined** rather than auditable

```
Structured Tool              Null Tool
─────────────────            ─────────────────
Explicit ontology            Implicit ontology
Shared state space           Private state space
Defined projections          Unexamined projections
Auditable loss               Invisible loss
```

From systems theory: every controller has a model, even if informal, inaccurate, or unconscious. Acting without a model is still acting with a model — it is just undocumented.

The design principle that emerges:

> **Prefer explicit bias over implicit bias. Governance beats the illusion of neutrality.**

A well-designed retrieval system does not eliminate bias. It makes bias inspectable so it can be governed.

---

## Four Personas, Four Projections

In complex systems, different roles need radically different views of the same underlying reality. Collapsing these roles — forcing one consumer to use another's projection — produces brittle tools and shallow understanding.

| Persona | Projection | Primary Concern |
|---|---|---|
| **Domain Expert** | Structural view | Invariants, laws, theoretical soundness |
| **Protocol Designer** | Compositional view | Grammar, type systems, operational coherence |
| **Modeler** | Behavioral view | Specific system dynamics, expressiveness |
| **Stakeholder** | Strategic view | Outcomes, sensitivities, decisions |

No persona owns the system. Each persona owns a *projection operator*. The base representation must support all of them without being prematurely optimized for any single one.

**Failure mode:** When the modeler must fight compiler internals, when the stakeholder must read Pydantic schemas, when the domain expert must design dashboard UI — the tool has collapsed layers that should be kept separate.

**Design implication for IR:** Retrieval systems must support multiple query types and view constructions from the same underlying index. This is why the [[07 Query Landscape|query landscape]] (fact, procedural, analytical, contextual) and the concept of [[12 Metadata & Summarization|multi-view storage]] are not optional refinements but architectural necessities.

---

## Connection to the IR Design Space

The epistemic stack maps directly onto the retrieval pipeline explored in this design space:

| Epistemic Layer | IR Pipeline Stage | Key Design Space Notes |
|---|---|---|
| System → Data | Data landscape, ontology design | [[06 Data Landscape]] |
| Data → Information | Representation, chunking, metadata | [[08 Data Representation]], [[13 Chunking Strategies]], [[12 Metadata & Summarization]] |
| Information → View | Retrieval, reranking, context optimization | [[09 Retrieval Techniques]], [[10 Reranking]], [[14 Context Optimization]] |
| View → Knowledge | Generation, RAG, interpretation | [[11 Generation (RAG, GenIR)]], [[16 Post-retrieval Processing]] |
| Feedback loop | Dynamic retrieval, ontology refinement | [[15 Dynamic Retrieval Loop]], [[19 Design Principles]] |

The epistemic framing adds a crucial insight to the operational design space: **retrieval failures are often ontological failures**. A system that cannot surface the right information may not have a ranking problem — it may have a representation problem, or a capture problem, or a projection problem. Diagnosing where in the epistemic stack the failure originates is the first step to fixing it.

---

## Key Takeaways

1. **All modeling is structured loss.** The question is never whether to lose information, but whether the loss is principled.
2. **Representation precedes retrieval.** You cannot retrieve what you did not represent. Ontology design is retrieval design.
3. **Views are commitments, not summaries.** Different consumers need different projections, and no single view is "correct."
4. **The null tool is still a tool.** Declining to formalize retrieval makes bias untraceable, not absent.
5. **Loss compounds across layers.** Errors at the ontological cut propagate through every downstream stage.
6. **Design backwards from knowledge needs.** Start from what the consumer needs to know, and trace back through the stack to determine what must be captured, structured, surfaced, and assembled.

See also: [[01 Introduction]], [[02 Attention & Context]], [[03 Central Design Question]], [[05 Data vs Query Landscape]]
