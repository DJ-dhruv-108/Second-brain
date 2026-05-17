# LLM Wiki Pattern

**Source:** `raw/first_concept.md`
**Tags:** #Architecture, #KnowledgeManagement

The **LLM Wiki Pattern** is an architectural approach to LLM-driven knowledge management, introduced by Andrej Karpathy.

## Core Concept
Unlike [[Traditional RAG]], which retrieves context directly from raw, immutable document chunks at query time, the LLM Wiki pattern introduces an intermediate layer: a **persistent, compiled wiki**. 

An LLM agent is responsible for incrementally reading new raw sources and explicitly updating markdown wiki pages. This allows the system to:
- Maintain state across sessions.
- Compound knowledge over time.
- Identify and document contradictions.
- Create cross-references and structure that doesn't exist in the raw documents.

At query time, the LLM searches and reads from this structured wiki rather than starting from scratch with raw chunks.
