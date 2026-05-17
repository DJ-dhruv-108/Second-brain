# Personal LLM Wiki

Welcome to the **Personal LLM Wiki**, an autonomous, compiled knowledge base and second brain system maintained by an LLM Agent. Inspired by the Andrej Karpathy paradigm, this project moves away from traditional, stateless Retrieval-Augmented Generation (RAG) and instead uses an AI agent to compile raw information into a highly structured, persistent, and cross-referenced markdown wiki.

# 🚀 GOAL

I want to build an AI agent that can create game using second brain approach i.e. it can create game by accessing its compiled knowledge base, it can play games and improve its knowledge base, it can resolve its own contradictions and maintain its knowledge base.

## 🎯 The Concept

Unlike traditional RAG systems that rely on semantic search over raw document chunks at runtime, this project implements the **LLM Wiki Pattern**. An autonomous AI agent actively reads raw source documents and synthesizes them into connected knowledge pages. The resulting "compiled" knowledge graph means answers improve over time, contradictions are resolved during ingestion, and the entire system remains easily readable by both humans and machines.

## 🏗️ Architecture

The wiki is organized into a strict directory structure governed by the agent's schema (`CLAUDE.md`):

- **`raw/`**: The ground truth. This directory contains curated, immutable source documents. The agent reads from these but never modifies them.
- **`raw/assets/`**: Images, diagrams, or other binary assets associated with the source documents.
- **`pages/`**: The compiled workspace. These are LLM-generated, synthesized markdown files. They are constantly updated, refined, and cross-referenced by the agent as new knowledge is ingested.
- **`index.md`**: The central catalog. Every page in `pages/` is listed here by category, providing a structured entry point to the knowledge base.
- **`log.md`**: An append-only ledger tracking all ingestion events and changes made by the agent.
- **`CLAUDE.md`**: The constitution and system schema. It dictates the rules, workflows, and principles the LLM agent must follow to maintain the integrity of the wiki.

## 🔄 Agent Workflows

The AI agent managing this repository operates using three primary workflows:

1. **Ingest Workflow**: When a new source is added to `raw/`, the agent reads it, synthesizes the concepts, creates or updates markdown files in `pages/`, adds cross-references, updates the `index.md` catalog, and logs the action in `log.md`.
2. **Query Workflow**: When asked a question, the agent consults the `index.md`, reads the compiled `pages/`, and provides an answer based on the synthesized knowledge. If a new synthesis emerges, it is added back to the wiki.
3. **Lint Workflow**: The agent periodically checks the wiki for contradictions, broken links, stale claims, and orphan pages, ensuring the knowledge base remains healthy and interconnected.

## 🚀 Key Features

- **Compound Knowledge**: The wiki builds upon itself. Answers get better and more nuanced over time as more sources are ingested and synthesized.
- **Autonomous Maintenance**: The agent handles the bookkeeping—updating catalogs, managing logs, and maintaining the link graph.
- **Traceability**: Every synthesized page can be traced back to its raw source, maintaining truth and reliability.
- **Human-Readable**: Because the output is standard markdown, the entire knowledge base can be browsed, read, and understood without the need for an LLM interface.

## 🧠 Current Knowledge Domains

As seen in the current `index.md`, the wiki is currently compiling knowledge on topics such as:
- Agentic AI and Multi-Agent Systems
- Autonomous AI Frameworks (e.g., CrewAI)
- Advanced RAG Architectures and the LLM Wiki Pattern
- Grounded AI Projects (e.g., SIMA)

---
*This repository is maintained by an AI agent following the strict guidelines defined in `CLAUDE.md`.*
