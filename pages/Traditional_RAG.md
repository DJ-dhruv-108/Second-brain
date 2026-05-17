# Traditional RAG

**Source:** `raw/first_concept.md`
**Tags:** #Architecture, #Retrieval

**Traditional Retrieval-Augmented Generation (RAG)** is an architecture where an LLM is provided context at query time by retrieving semantically similar chunks from a database of raw documents.

## Characteristics
- **Stateless:** It does not maintain an evolving understanding of the documents.
- **Query-time Compilation:** The LLM must synthesize an answer from raw chunks for every single query, essentially starting from scratch.
- **No Knowledge Compounding:** It lacks an intermediate layer (like the [[LLM Wiki Pattern]]) where facts, concepts, and relationships are explicitly maintained and updated.
