---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Anthropic — Contextual Retrieval in AI Systems"
  - "Microsoft Azure Architecture Center — RAG Chunking Phase"
  - "Microsoft Azure Architecture Center — RAG Enrichment Phase"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
tags:
  - ai
  - ai-engineering
  - course
  - rag
  - chunking
  - contextual-retrieval
  - parsing
created: 2026-12-22
updated: 2026-12-22
---

# 02 — Document Parsing, Chunking, and Contextual Retrieval

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/RAG_Mastery/RAG|RAG Mastery]] · Prev: [[AI/01_Courses/RAG_Mastery/01_What_RAG_Is_And_Why_It_Exists|01 — What RAG is and why it exists]] · Next: [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings and similarity search]]

**In one sentence:** Retrieval quality is upper-bounded by parsing and chunking, so clean Markdown, structure-aware splitting, and prepended context determine whether the right evidence ever reaches the model.

## Chapter objective

By the end of this chapter you will be able to:

- Convert common source formats into structure-preserving Markdown and explain why each parser category exists.
- Compare six chunking strategies and select one for a given document type.
- Apply metadata headers plus Anthropic-style contextual retrieval to both dense and lexical indexes.
- Design a chunk metadata schema and handle document updates without leaving orphan chunks.
- Recognize the production defaults for chunk sizes, overlap, and parent-child retrieval.

## Prerequisites

- Completed [[AI/01_Courses/RAG_Mastery/01_What_RAG_Is_And_Why_It_Exists|Chapter 01 — What RAG is and why it exists]].
- Read [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]] for the complete strategy tables, examples, metadata schema, and incremental sync code.
- Review [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]] for how contextual enrichment uses cached document prefixes.

## Guided walkthrough

Garbage in, garbage out. If a PDF extractor scrambles a table or a naive splitter separates a warning callout from the step it warns about, no vector database or frontier model can repair the broken context downstream.

### Key idea 1 — Normalize to clean, structure-preserving Markdown

Markdown is the useful intermediate representation because headings define semantic boundaries and breadcrumb paths, pipe tables preserve column alignment at low token cost, and fenced code blocks and callout syntax protect executable steps and caveats.

| Source format | What naive extraction breaks | Production approach |
|---|---|---|
| **HTML wikis** | Navigation, sidebars, footers, and CSS pollute every chunk | Extract the article body only; convert info and warning boxes into Markdown callouts |
| **PDFs with columns or tables** | Text extractors read across columns and shatter tables | Use layout-aware parsers that detect blocks, strip page headers, and rebuild Markdown tables |
| **Office files** | Heading levels flatten and slide notes disappear | Convert with tools that map heading styles to Markdown headers and sheets to tables |
| **Diagrams and screenshots** | Topology and labels are locked in pixels | Run a vision model at ingest to verbalize the diagram below its image tag |
| **Source code and scripts** | Fixed windows cut functions in half | Split on abstract syntax tree or function boundaries |

### Key idea 2 — Why naive splitting breaks a runbook

Consider a short runbook section about promoting a container image version:

```markdown
# 14 — Release Management
## Image Version Promotion and Cutover

> [!warning] Do not promote during peak traffic hours (07:00–09:30 CET)
> Promoting an image version while autoscaling is active can destabilize the service.

| Step | Action | Target Channel |
|---|---|---|
| 1 | Verify replication state | control-plane-api |
| 2 | Promote image to production | release-controller |
| 3 | Restart test fleet nodes | node-agent |
```

A fixed character splitter can cut mid-table, leaving the second chunk with no title, no section heading, no column headers, and no warning. A structure-aware splitter keeps the breadcrumb, warning, and table together, or repeats the table header if a table must be split across chunks.

### Key idea 3 — Six chunking strategies

| Strategy | Mechanism | Best for | Main trade-off |
|---|---|---|---|
| **Fixed-size token window** | Slice every N tokens with overlap | Unstructured logs or transcripts | Destroys tables, code, and section boundaries |
| **Recursive character splitting** | Split on paragraphs, lines, sentences, then spaces | General prose | Loses parent headings unless combined with a header splitter |
| **Markdown header / AST structure-aware** | Split on heading hierarchy, prepend breadcrumb, keep tables and code atomic | Technical wikis, runbooks, RFCs | Requires clean Markdown from parsing |
| **Parent-child (small-to-big)** | Embed small child chunks, return full parent section | Long troubleshooting procedures | Needs a parent store alongside child vectors |
| **Multi-representation** | Generate summaries and hypothetical questions pointing to the raw section | Dense configuration tables and code | Extra ingest model calls and more vectors |
| **Late chunking** | Run the whole document through a long-context embedding model, then pool per chunk span | Pronouns and cross-references that need document context | Requires models with token-level pooling |

Production starting ranges are 400–700 tokens per chunk with a ceiling around 1,000, 10–15% overlap only when splitting long prose, and parent-child sizes of roughly 200–300 tokens for children and 800–1,600 tokens for returned parents. Tables longer than about 800 tokens should be split every 20–30 rows with the section breadcrumb and the Markdown header row repeated on each sub-chunk.

### Key idea 4 — Contextual retrieval adds the missing situation

Even clean chunks lose context that the author stated once at the top of the page. A chunk saying *"Run the cache warm-up step and wait 15 minutes before switching traffic"* does not contain the release name or environment. Dense embeddings and BM25 on raw chunk text will both rank it weakly.

The two-part fix is a deterministic metadata header plus an LLM-generated situational summary. Prepend structured metadata for source, document, section, scope, and update date, then use a fast model with prompt caching to read the full document alongside each chunk and generate a 50–100 token summary that is prepended before both dense embedding and BM25 indexing.

```mermaid
flowchart LR
    DOC["Full document<br/>(cached in KV prefix)"] --> LLM["Fast LLM call<br/>(prompt-cached)"]
    CH["Raw chunk i"] --> LLM
    LLM --> CTX["50-100 token context<br/>naming document, section, scope"]
    CTX --> ENR["Enriched chunk =<br/>metadata header + context + raw chunk"]
    ENR --> VEC["Contextual embedding"]
    ENR --> BM25["Contextual BM25"]
```

Anthropic's published evaluation measured Top-20 retrieval failure rate across domains: 5.7% for raw dense baseline, 3.7% with contextual embeddings, 2.9% with contextual embeddings plus contextual BM25, and 1.9% after adding a reranker — a 49% reduction before reranking and 67% with reranking. Full details and code live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]].

> [!question]- Think first: A chunk lacks the word "production" but sits inside a production release runbook. Which enrichment step fixes retrieval for the query "production release rollback wait time"?
> The contextual summary plus metadata header names the document, section, and environment, so both the dense embedding and the BM25 index contain the missing terms.

### Key idea 5 — Metadata schema and the orphan tail problem

Every persisted chunk should separate indexed text from filterable citation metadata: stable chunk ID, document ID, content hash for change detection, title and section path, source URL, allowed groups for ACL filtering, optional domain and scope, active or deprecated status, and update timestamp.

When a document changes, always delete old chunks for that document ID before inserting the new set. If a 10-chunk document shrinks to 7 chunks and the sync job only upserts the first seven IDs, chunks 8 through 10 remain in the index forever as ghost data.

> [!question]- Think first: A shortened runbook still returns an old procedure after reindexing. What likely happened in the sync job?
> It upserted the new chunk IDs without deleting the old tail chunks for that document ID. The fix is delete-by-doc-ID before insert.

## Practical application

Convert one Markdown runbook into structure-aware chunks with breadcrumbs, prepend a metadata header to each chunk, and simulate updating a shortened document.

```text
Steps:
1. Split the runbook on # and ## headings, keeping tables and callouts atomic.
2. Prepend [Source | Document | Section | Scope | Updated] to each chunk.
3. Insert chunks for doc_id="release-rollback".
4. Shorten the document, re-run sync with delete-by-doc_id first.
5. Query for the removed section and confirm zero hits.
```

A correct result returns breadcrumbed chunks, answers a query using only a word found in the top-level title, and returns no hits from deleted tail chunks. A failing result returns orphan chunks, splits a table across chunks without headers, or counts size by characters instead of tokens.

## Active recall

**Question 1:** Why is a Markdown header splitter preferred over fixed token windows for runbooks?

> [!info]- Solution
> **Answer:** It keeps semantic boundaries, breadcrumbs, tables, callouts, and code blocks intact, so each chunk remains self-contained and readable.
>
> **Why:** Fixed windows cut through structure and lose the title or warning a step depends on.

**Question 2:** What does contextual retrieval prepend, and to which indexes?

> [!info]- Solution
> **Answer:** A deterministic metadata header plus a 50–100 token LLM-generated situational summary, applied to both the dense embedding input and the BM25 index text.
>
> **Why:** Isolated chunks lack the entity and scope stated earlier in the document; adding context recovers lexical and semantic matches.

**Question 3:** How do parent-child chunks differ from standard structure-aware chunks?

> [!info]- Solution
> **Answer:** Small child chunks are embedded for precise matching, while a parent ID points to the larger section returned to the LLM.
>
> **Why:** It separates the matching granularity from the generation granularity, preserving full procedures without sacrificing search precision.

**Question 4:** Why must document updates delete old chunks by document ID?

> [!info]- Solution
> **Answer:** Because upserting a smaller set of chunk IDs leaves old tail chunks in the index as stale ghost data.
>
> **Why:** Retrieval can still surface the removed version, contradicting current documentation.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]].
- Pipeline context: [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]].
- Practice defaults: [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]].
- Cross-domain notes: [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage|Blob Storage]] for document storage, and [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|HTTP Downloads, Ranges, and Integrity]] for sync integrity.

## Technical rigor note

> [!warning] Technical rigor note
> Chunk-size guidance drifted across original sources: one summary used 300–800 tokens while the detailed chapters and cheat sheet used 400–700 with a ceiling near 1,000; parent ranges also appeared as 800–1,800 and 800–1,600. Treat 400–700 tokens (children 200–300, parents 800–1,600) as calibrated starting points, not laws. Benchmark numbers from Anthropic are reported for their evaluation setup and should be re-measured on your own corpus.
