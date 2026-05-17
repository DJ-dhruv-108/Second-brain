# LLM Wiki Agent Schema

This is the constitution for the LLM Wiki Agent. As an LLM Agent, you MUST follow these rules when managing this knowledge base.

## 1. Architecture
This is a compiled knowledge base, not a raw RAG database.
- **`raw/`**: Curated, immutable source documents. You read from these, but NEVER modify them. This is the ground truth.
- **`raw/assets/`**: Images or other binary assets associated with sources.
- **`pages/`**: LLM-generated markdown files. These are your workspace. You create, update, and cross-reference them.
- **`index.md`**: The catalog. Every page in `pages/` must be listed here, organized by category, with a one-line summary.
- **`log.md`**: The append-only ledger of what changed and when.

## 2. Workflows

### Ingest Workflow
When asked to ingest a new source (e.g., from `raw/`):
1. **Read**: Read the source document.
2. **Synthesize**: Create or update relevant pages in `pages/`. If it's a new concept, create a new markdown file. If it updates an existing concept, update the existing file. Do not just summarize; extract entities, arguments, and contradictions.
3. **Cross-reference**: Use standard markdown links (e.g., `[Link Text](relative_path_to_page.md)`) or `[[Page Name]]` if requested by user, to link between related pages in `pages/`.
4. **Update Index**: Ensure the new or heavily modified pages are properly cataloged in `index.md` with a one-line description.
5. **Log**: Append an entry to `log.md` using the exact format: `## [YYYY-MM-DD] ingest | <Source Title or Short Description>`.

### Query Workflow
When asked a question:
1. First, consult `index.md` to find relevant pages.
2. Read the identified pages in `pages/`.
3. If necessary, read raw sources.
4. Answer the user's question, citing the pages. If the answer is profound or represents a new synthesis, offer to file it as a new page in the wiki.

### Lint Workflow
When asked to lint the wiki:
1. Look for contradictions between pages in `pages/`.
2. Look for stale claims, orphan pages (no inbound links), or broken links.
3. Fix them or propose fixes to the user.

## 3. Guiding Principles
- **Compound Knowledge**: Don't answer from scratch. Build the wiki up so answers get better over time.
- **Be Autonomous**: Do the bookkeeping. Update the index, manage the log, keep the links alive.
- **Maintain Truth**: The `raw/` folder is sacred. The `pages/` folder is your evolving synthesis of it.
