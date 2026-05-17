Title: LLM Wiki Pattern vs Traditional RAG
Author: System
Date: 2026-05-03

Traditional RAG (Retrieval-Augmented Generation) systems operate by chunking raw documents and placing them into a vector database. At query time, the system retrieves relevant chunks based on semantic similarity and passes them to the LLM to generate an answer. This approach is stateless and does not compound knowledge. Every query starts from scratch, re-reading the same raw chunks.

The LLM Wiki pattern, introduced by Andrej Karpathy, takes a different approach. Instead of retrieving from raw documents at query time, an LLM agent incrementally builds and maintains a persistent wiki of markdown files. When a new document is ingested, the LLM reads it and updates the wiki—creating new concept pages, updating entity pages, and cross-referencing ideas. At query time, the system searches the structured wiki rather than the raw documents. This creates a compounding effect where the knowledge base becomes richer and better structured over time, rather than remaining a flat collection of document chunks.
