---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Anthropic (2024) — Contextual Retrieval in AI Systems"
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Chip Huyen (2025) — AI Engineering: Building Applications with Foundation Models"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]]"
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
updated: 2026-12-24
---

# 02 — Document parsing, chunking, and contextual retrieval

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/RAG_Mastery/RAG#Theme 1 — Foundations and retrieval pipeline|Theme 1 — Foundations and retrieval pipeline]] · Prev: [[AI/01_Courses/RAG_Mastery/01_What_RAG_Is_And_Why_It_Exists|01 — What RAG is and why it exists]] · Next: [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings and similarity search]]

> [!abstract] Abstract
> Retrieval quality is upper-bounded by how raw documents are converted, segmented, and contextualized before indexing [1]. Naive HTML extraction, cross-column PDF parsing, and fixed-window splitting sever headings, warnings, tables, and code from the very context that makes a passage answerable, whereas structure-preserving Markdown conversion and heading-aware chunking retain breadcrumbs and atomic blocks. Isolated chunks still miss document-level scope that authors state once near the top of a page; Anthropic's contextual retrieval prepends a concise document or section summary to every chunk before both dense embedding and BM25 indexing, reducing Top-20 retrieval failure from 5.7% to 2.9% and to 1.9% after reranking [2]. This chapter compares parsing pipelines, six chunking strategies, metadata schemas, incremental delete-by-document sync, and contextual enrichment with worked numbers and production defaults [1][3].

**In one sentence:** Retrieval quality is upper-bounded by parsing and chunking, so clean Markdown, structure-aware splitting, and prepended context determine whether the right evidence ever reaches the model.

**If you remember only one thing:** Never embed an isolated fragment that lacks its document title, section breadcrumb, and situation — prepend structured metadata plus a short LLM-generated context before indexing both dense and lexical representations.

> [!info] New to chunking and contextual retrieval?
> Imagine handing someone a single sentence torn out of a manual: "Wait 15 minutes before switching traffic." Fifteen minutes after what? In which environment? If you also hand them a sticky note saying "From the production release rollback runbook, section Cache Warm-up," the sentence suddenly makes sense. Chunking decides where to tear the pages; contextual retrieval writes that sticky note for every torn piece.

```mermaid
flowchart LR
    RAW["Raw sources<br/>HTML · PDF · Office · Code · Diagrams"] --> PARSE["Layout and structure parser"]
    PARSE --> MD["Clean Markdown<br/>headings · tables · callouts · code"]
    MD --> CHUNK["Structure-aware chunking<br/>breadcrumb + parent links"]
    CHUNK --> ENR["Contextual enrichment<br/>metadata header + 50-100 token summary"]
    ENR --> VEC["Dense embedding index"]
    ENR --> LEX["BM25 lexical index"]
    VEC --> STORE[("Search store + ACL payload")]
    LEX --> STORE
```

*Figure 1: The ingestion and enrichment pipeline. Raw documents become structure-preserving Markdown, then breadcrumbed chunks enriched with metadata and an LLM-generated situational summary before dual dense and lexical indexing [2][3].*

## 1. Normalize to clean, structure-preserving Markdown

Markdown is the useful intermediate representation because headings define semantic boundaries and breadcrumb paths, pipe tables preserve column alignment at low token cost, and fenced code blocks and callout syntax protect executable steps and caveats.

| Source format | What naive extraction breaks | Production approach |
|---|---|---|
| **HTML wikis** | Navigation, sidebars, footers, and CSS pollute every chunk | Extract the article body only; convert info and warning boxes into Markdown callouts |
| **PDFs with columns or tables** | Text extractors read across columns and shatter tables | Use layout-aware parsers that detect blocks, strip page headers, and rebuild Markdown tables |
| **Office files** | Heading levels flatten and slide notes disappear | Convert with tools that map heading styles to Markdown headers and sheets to tables |
| **Diagrams and screenshots** | Topology and labels are locked in pixels | Run a vision model at ingest to verbalize the diagram below its image tag |
| **Source code and scripts** | Fixed windows cut functions in half | Split on abstract syntax tree or function boundaries |

*Table 1: Parsing failure modes by source format and the structure-preserving fix for each. Markdown serves as the normalized representation that chunkers and indexers consume [3].*

Garbage in, garbage out. If a PDF extractor scrambles a table or a naive splitter separates a warning callout from the step it warns about, no vector database or frontier model can repair the broken context downstream.

## 2. Why naive splitting breaks a runbook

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

For token-window splitting with chunk size $C$, overlap $O$, stride $S = C - O$, and document length $L$ tokens, the number of chunks is:

$$N_{\text{chunks}} = \left\lceil \frac{L - O}{C - O} \right\rceil$$

where:

- $N_{\text{chunks}}$ is the number of windows needed to cover the document;
- $L$ is the document token length;
- $C$ is the chunk size in tokens;
- $O$ is the overlap in tokens ($0 \le O < C$);
- $S = C - O$ is the step between consecutive window starts.

For $L = 2{,}400$, $C = 600$, and $O = 90$, the stride is $S = 510$ and $N_{\text{chunks}} = \lceil (2{,}400 - 90) / 510 \rceil = \lceil 4.53 \rceil = 5$ chunks.

> [!question]- Think first: A 2,400-token troubleshooting procedure uses fixed 600-token windows with 90-token overlap. How many chunks are produced, and why might the last chunk be a poor retrieval unit?
> **Solution:** Five chunks with stride 510; the last window covers only the residual tail and may begin mid-step or miss its section heading, so the splitter should snap boundaries to headings and keep tables or callouts atomic.

## 3. Six chunking strategies

| Strategy | Mechanism | Best for | Main trade-off |
|---|---|---|---|
| **Fixed-size token window** | Slice every N tokens with overlap | Unstructured logs or transcripts | Destroys tables, code, and section boundaries |
| **Recursive character splitting** | Split on paragraphs, lines, sentences, then spaces | General prose | Loses parent headings unless combined with a header splitter |
| **Markdown header / AST structure-aware** | Split on heading hierarchy, prepend breadcrumb, keep tables and code atomic | Technical wikis, runbooks, RFCs | Requires clean Markdown from parsing |
| **Parent-child (small-to-big)** | Embed small child chunks, return full parent section | Long troubleshooting procedures | Needs a parent store alongside child vectors |
| **Multi-representation** | Generate summaries and hypothetical questions pointing to the raw section | Dense configuration tables and code | Extra ingest model calls and more vectors |
| **Late chunking** | Run the whole document through a long-context embedding model, then pool per chunk span | Pronouns and cross-references that need document context | Requires models with token-level pooling |

*Table 2: Six chunking strategies compared by mechanism, best-fit content, and main trade-off. Structure-aware parent-child embedding with contextual enrichment is a strong default for technical documentation [2][3].*

Production starting ranges are 400–700 tokens per chunk with a ceiling around 1,000, 10–15% overlap only when splitting long prose, and parent-child sizes of roughly 200–300 tokens for children and 800–1,600 tokens for returned parents. Tables longer than about 800 tokens should be split every 20–30 rows with the section breadcrumb and the Markdown header row repeated on each sub-chunk.

> [!question]- Think first: A team asks for high-precision lookup of short clauses inside long policy documents, but the LLM also needs the full policy section to answer correctly. Which strategy separates matching size from generation size?
> **Solution:** Parent-child (small-to-big) retrieval: embed 200–300 token child chunks for precise matching, store a parent ID per child, and return the 800–1,600 token parent section to the LLM.

## 4. Contextual retrieval adds the missing situation

Even clean chunks lose context that the author stated once at the top of the page. A chunk saying *"Run the cache warm-up step and wait 15 minutes before switching traffic"* does not contain the release name or environment. Dense embeddings and BM25 on raw chunk text will both rank it weakly.

The two-part fix is a deterministic metadata header plus an LLM-generated situational summary. Prepend structured metadata for source, document, section, scope, and update date, then use a fast model with prompt caching to read the full document alongside each chunk and generate a 50–100 token summary that is prepended before both dense embedding and BM25 indexing [2]. The cached-prefix mechanics that make this enrichment economical are covered in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

```mermaid
flowchart LR
    DOC["Full document<br/>(cached in KV prefix)"] --> LLM["Fast LLM call<br/>(prompt-cached)"]
    CH["Raw chunk i"] --> LLM
    LLM --> CTX["50-100 token context<br/>naming document, section, scope"]
    CTX --> ENR["Enriched chunk =<br/>metadata header + context + raw chunk"]
    ENR --> VEC["Contextual embedding"]
    ENR --> BM25["Contextual BM25"]
```

*Figure 2: Contextual retrieval workflow. The full document is cached once at the model prefix, each chunk is sent with it to draft a short contextual summary, and the enriched chunk feeds both the dense and lexical indexes [2].*

Anthropic's published evaluation measured Top-20 retrieval failure rate across domains: 5.7% for raw dense baseline, 3.7% with contextual embeddings, 2.9% with contextual embeddings plus contextual BM25, and 1.9% after adding a reranker [2]. The relative failure reduction is:

$$\text{Reduction}_{\text{rel}} = \frac{F_{\text{baseline}} - F_{\text{method}}}{F_{\text{baseline}}} \times 100\%$$

where $F_{\text{baseline}}$ is the baseline failure rate and $F_{\text{method}}$ is the failure rate after the intervention. For contextual embeddings plus BM25, $(5.7 - 2.9)/5.7 = 49.1\%$; after reranking, $(5.7 - 1.9)/5.7 = 66.7\%$ — the 49% reduction before reranking and 67% with reranking reported by Anthropic. Full details and code live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]].

> [!question]- Think first: A chunk lacks the word "production" but sits inside a production release runbook. Which enrichment step fixes retrieval for the query "production release rollback wait time"?
> **Solution:** The contextual summary plus metadata header names the document, section, and environment, so both the dense embedding and the BM25 index contain the missing terms. Remember to apply the enriched text to both indexes, not only the embedding.

## 5. Metadata schema and the orphan tail problem

Every persisted chunk should separate indexed text from filterable citation metadata: stable chunk ID, document ID, content hash for change detection, title and section path, source URL, allowed groups for ACL filtering, optional domain and scope, active or deprecated status, and update timestamp.

When a document changes, always delete old chunks for that document ID before inserting the new set. If a 10-chunk document shrinks to 7 chunks and the sync job only upserts the first seven IDs, chunks 8 through 10 remain in the index forever as ghost data.

> [!question]- Think first: A shortened runbook still returns an old procedure after reindexing. What likely happened in the sync job?
> **Solution:** It upserted the new chunk IDs without deleting the old tail chunks for that document ID. The fix is delete-by-doc-ID before insert, plus a content-hash check to skip unchanged documents.

## 6. Production implementation sketch

```python
# Runnable-style outline of structure-aware chunking with delete-by-doc_id sync:
import hashlib

def doc_hash(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()[:16]

def split_by_heading(markdown: str) -> list[str]:
    chunks, buf = [], []
    for line in markdown.splitlines():
        if line.startswith("#") and buf:
            chunks.append("\n".join(buf).strip())
            buf = [line]
        else:
            buf.append(line)
    if buf:
        chunks.append("\n".join(buf).strip())
    return [c for c in chunks if c]

def metadata_header(title: str, section: str, scope: str, updated: str) -> str:
    return f"[Source: wiki | Document: {title} | Section: {section} | Scope: {scope} | Updated: {updated}]\n"

def reindex_document(store, doc_id: str, markdown: str, title: str, scope: str, updated: str):
    h = doc_hash(markdown)
    if store.get_hash(doc_id) == h:
        return
    store.delete_chunks_by_doc_id(doc_id)        # delete old tail chunks first
    for i, chunk in enumerate(split_by_heading(markdown)):
        enriched = metadata_header(title, f"chunk-{i}", scope, updated) + chunk
        store.upsert_chunk(doc_id=doc_id, chunk_id=f"{doc_id}#{i}", text=enriched, content_hash=h)
    store.set_hash(doc_id, h)
```

A correct pipeline returns breadcrumbed chunks, answers a query using only a word found in the top-level title, and returns no hits from deleted tail chunks. A failing pipeline returns orphan chunks, splits a table across chunks without headers, or counts size by characters instead of tokens. Practice defaults and sync checks are mirrored in the [[AI/03_Labs_And_Practice/Cheat_Sheets/RAG_Cheat_Sheet|RAG Cheat Sheet]], and ingestion integrity checks connect to [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|HTTP Downloads, Ranges, and Integrity]] and document storage patterns in [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage|Blob Storage]].

## Key takeaways

- Convert every source format to clean Markdown preserving headings, breadcrumbs, tables, callouts, and code before chunking.
- Fixed-window splitting breaks runbooks; use Markdown/AST structure-aware chunking, with parent-child (small-to-big) when matching size must differ from generation size.
- Token-window chunk count is $\lceil (L - O)/(C - O) \rceil$; production defaults start at 400–700 tokens per chunk, 10–15% overlap for prose, children 200–300, parents 800–1,600.
- Contextual retrieval prepends a deterministic metadata header plus a 50–100 token LLM summary to both the dense embedding input and the BM25 index text [2].
- Anthropic reported Top-20 failure dropping from 5.7% baseline to 2.9% with contextual embeddings plus contextual BM25, and 1.9% after reranking [2].
- Sync jobs must delete all old chunks by document ID before inserting a shortened document's new chunks to prevent orphan ghost data.

## Chapter exam

Pass bar: score at least 5 of 6 questions correctly with notes and AI closed, then update your tracker in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

### Question 1

Why is a Markdown header splitter preferred over fixed token windows for runbooks?

> [!success]- Show solution
> **Answer:** It keeps semantic boundaries, breadcrumbs, tables, callouts, and code blocks intact, so each chunk remains self-contained and readable.
>
> **Why:** Fixed windows cut through structure and lose the title or warning a step depends on.

### Question 2

What does contextual retrieval prepend, and to which indexes?

> [!success]- Show solution
> **Answer:** A deterministic metadata header plus a 50–100 token LLM-generated situational summary, applied to both the dense embedding input and the BM25 index text.
>
> **Why:** Isolated chunks lack the entity and scope stated earlier in the document; adding context recovers lexical and semantic matches.

### Question 3

How do parent-child chunks differ from standard structure-aware chunks?

> [!success]- Show solution
> **Answer:** Small child chunks (roughly 200–300 tokens) are embedded for precise matching, while a parent ID points to the larger section (roughly 800–1,600 tokens) returned to the LLM.
>
> **Why:** It separates the matching granularity from the generation granularity, preserving full procedures without sacrificing search precision.

### Question 4

Why must document updates delete old chunks by document ID?

> [!success]- Show solution
> **Answer:** Because upserting a smaller set of chunk IDs leaves old tail chunks in the index as stale ghost data.
>
> **Why:** Retrieval can still surface the removed version, contradicting current documentation; delete-by-doc-ID before insert eliminates orphan chunks.

### Question 5

A document has $L = 3{,}000$ tokens. You split it with chunk size $C = 600$ and overlap $O = 120$. Compute the stride and the number of chunks using $N = \lceil (L - O)/(C - O) \rceil$.

> [!success]- Show solution
> **Answer:** Stride $S = 600 - 120 = 480$; $N = \lceil (3{,}000 - 120)/480 \rceil = \lceil 6.0 \rceil = 6$ chunks.
>
> **Why:** Each new window advances by the stride, and the first window already covers $C$ tokens, so the numerator subtracts one overlap before dividing by the stride.

### Question 6

Anthropic's evaluation reports Top-20 failure rates of 5.7% (raw dense baseline) and 2.9% (contextual embeddings + contextual BM25). Compute the relative failure reduction and explain why the remaining 2.9% is not zero.

> [!success]- Show solution
> **Answer:** $(5.7 - 2.9)/5.7 \times 100\% = 49.1\%$. The remaining failure comes from chunks that still cannot be retrieved or ranked into the top 20, which is why adding a cross-encoder reranker lowered failure further to 1.9%.
>
> **Why:** Contextual retrieval fixes missing situation and vocabulary in each chunk's representation; it does not guarantee that a stronger relevance model is unnecessary or that every query matches the intended passage.

## References

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Introduces RAG's parametric generator plus non-parametric dense document index that this chapter's ingestion pipeline feeds.

[2] Anthropic (2024). *Contextual Retrieval in AI Systems.* Anthropic Engineering. https://www.anthropic.com/news/contextual-retrieval — Introduces contextual embeddings and contextual BM25 with prepended chunk context and reports Top-20 retrieval failure-rate reductions alongside reranking.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Engineering guidance on chunking, content extraction, retrieval pipelines, and metadata needed for reliable RAG.

**Next chapter:** [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings and similarity search]] — map enriched chunks into vector space and learn the similarity math, Matryoshka truncation, and HNSW indexing that power dense retrieval.
