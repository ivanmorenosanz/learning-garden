---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "Anthropic — Contextual Retrieval in AI Systems"
  - "Microsoft Azure Architecture Center — RAG Chunking and Enrichment Phases"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025), Chapter 6"
  - "AI Engineering from Scratch, Phase 11 — LLM Engineering, Lessons 04, 06, and 07"
related:
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Architecture_And_Lifecycle|RAG Architecture and Lifecycle]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Embeddings_And_Vector_Search|Embeddings and Vector Search]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|Hybrid Retrieval, BM25, RRF, and Reranking]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
tags:
  - ai
  - ai-engineering
  - rag
  - chunking
  - contextual-retrieval
  - parsing
created: 2026-12-22
updated: 2026-12-22
---

# Chunking and Contextual Retrieval

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#02 — LLM applications and RAG|LLM Applications and RAG]]

**In one sentence:** Chunking and contextual retrieval turn raw documents into self-contained, metadata-rich, semantically complete passages that a retriever can match accurately and a generator can cite safely.

**If you remember only one thing:** Retrieval quality is upper-bounded by parsing and chunking — keep headings, tables, callouts, and code blocks intact, index 400–700 token chunks with headers, and prepend a deterministic metadata header plus a 50–100 token contextual summary before both embedding and BM25 indexing.

## 1. Intuition and mental model

A retriever can only return what your ingest pipeline created. If a PDF extractor scrambles a firewall port table, or a naive character splitter separates a warning callout from the metric it warns about, no vector database or frontier model downstream can repair the broken context. This is the **garbage in, garbage out** rule of RAG.

Think of your source documents as a repaired book whose chapters are cut into index cards. Each card must make sense on its own: it should carry the chapter and section breadcrumb, keep tables and procedures whole, and include a short sticky note explaining where the card comes from. A reader who pulls one card from the drawer should be able to answer the question without walking back to the shelf.

Chunking is the art of choosing card size. Too large and one card mixes several topics, diluting the embedding signal; too small and a procedure is severed mid-step, leaving the model with half an answer. Contextual enrichment is the sticky note that restores the document-level context every isolated chunk loses.

## 2. Internal mechanics (deep dive)

### 2.1 Document parsing and normalization to Markdown

Before splitting any document into chunks, convert raw files (HTML wikis, PDFs, `.docx`, `.pptx`, spreadsheets, scripts) into **clean, structure-preserving Markdown**.

**Why Markdown is the ideal intermediate representation:**

1. **Explicit hierarchy:** `#`, `##`, and `###` headings define natural semantic boundaries and give every chunk a deterministic breadcrumb path (`H1 > H2 > H3`).
2. **Table preservation:** Markdown pipe tables keep cells aligned with column headers at minimal token cost.
3. **Code and callout integrity:** fenced code blocks and callout blocks clearly delineate executable syntax and critical caveats.

**Parsing strategy by file type:**

| Source format | What goes wrong with naive extraction | Production parsing method |
|---|---|---|
| **HTML wikis (Confluence, internal wiki, SharePoint)** | Top navbars, sidebar trees, page footers, and CSS classes get indexed into every chunk | Extract only the article body DOM node; convert XHTML macros (info/warning boxes, expand panels, code blocks) into Markdown callouts and fenced code |
| **PDFs (multi-column, tables, scanned)** | Basic text extractors read across two columns horizontally and shatter tables into orphaned lines; scanned pages require OCR milestones that can garble character order | Use layout-detection parsers (Docling, Azure AI Document Intelligence `prebuilt-layout`, Marker) that detect bounding boxes, strip repeating page headers and footers, reconstruct tables in Markdown or HTML, and pair OCR with layout models |
| **Office files (`.docx`, `.pptx`, `.xlsx`)** | Heading levels flattened to plain text; slide notes lost | Convert with MarkItDown or Docling to map Word heading styles to `#..####` and Excel sheets to Markdown tables |
| **Architecture diagrams and screenshots (`.png`, `.jpg`, `.webp`)** | Critical topology (ports, directions, failure domains) is locked inside pixels invisible to text search | **Image verbalization:** during ingestion, pass each diagram plus its surrounding section heading to a vision LLM to generate a dense, structured text description inserted right below the image tag |
| **Source code and scripts (`.ps1`, `.py`, `.sql`)** | Fixed character splitting cuts functions in half | Split along **AST or function boundaries** (for example Tree-sitter or PowerShell `function Verb-Noun` plus `.SYNOPSIS` blocks) |

Measure chunk sizes with the actual model tokenizer (`tiktoken` or the embedding model's tokenizer), never by word or character count, because code, JSON, tables, hex codes, and paths consume far more tokens per character than English prose.

### 2.2 The chunking problem: concrete before and after

Suppose an internal release-management wiki contains this short passage:

```markdown
# 14 — Release Management
## Production Promotion & Cutover
> [!warning] Do not promote during peak traffic hours (07:00–09:30 UTC)
> Promoting a release while login bursts are active can saturate the checkout service.

| Step | Action | Endpoint |
|---|---|---|
| 1 | Verify Replication State | HTTPS /releases/state |
| 2 | Promote Artifact to Production | HTTPS /releases/promote |
| 3 | Reboot Test Fleet Nodes | gRPC 443 |
```

**What naive fixed-size splitting does (broken).** A splitter slicing every 200 characters produces two fragments:

- **Chunk 1:** `# 14 — Release Management ## Production Promotion & Cutover > [!warning] Do not promote during peak traffic hours... | Step | Action | Endpoint | |---|---|---| | 1 | Verify Replication` — cuts mid-table.
- **Chunk 2:** `State | HTTPS /releases/state | | 2 | Promote Artifact to Production | HTTPS /releases/promote | | 3 | Reboot Test Fleet Nodes | gRPC 443 |` — no document title, no section heading, no table column headers, and separated from the warning.

**What structure-aware and enriched chunking does (correct).** A structure-aware splitter keeps the heading breadcrumb, warning callout, and short table together (or repeats the table header if a huge table must be split across chunks). If the passage is split anyway, contextual enrichment still lets the next chunk recover its meaning — every chunk carries its section path and warning context.

### 2.3 Comparing the six chunking strategies

```mermaid
flowchart TB
    subgraph S3["Structure-Aware Header Splitting"]
        H1["# Doc Title > ## Section A<br/>Paragraph + Table (450 tokens)"]
        H2["# Doc Title > ## Section B<br/>Procedure Steps 1–5 (520 tokens)"]
    end

    subgraph S4["Parent-Child (Small-to-Big) Chunking"]
        P["Parent Chunk (Returned to LLM: 1,200 tokens)<br/>Full Section with Prerequisites, Warning & Steps 1–8"]
        C1["Child Vector 1 (250 tokens)<br/>Prerequisites & Warning"] --> P
        C2["Child Vector 2 (250 tokens)<br/>Steps 1–4"] --> P
        C3["Child Vector 3 (250 tokens)<br/>Steps 5–8"] --> P
    end
```

| Strategy | Mechanism | Best for | Trade-offs and limitations |
|---|---|---|---|
| **1. Fixed-size token window** | Slice every $N$ tokens with $M$ overlap | Raw unstructured logs or plain transcripts with zero headings | Destroys tables, code blocks, and section boundaries; never use as the primary splitter on structured documents |
| **2. Recursive character / separator** | Split by priority list `["\n\n", "\n", ". ", " "]` whenever a block exceeds $N$ tokens | General prose articles | Respects paragraphs and sentences but still loses parent `#`/`##` headings unless combined with a header splitter |
| **3. Markdown header / AST structure-aware (recommended baseline)** | Parse the Markdown AST: split at `#`, `##`, `###` first; prepend the full breadcrumb (`H1 > H2 > H3`) to each section; keep tables, callouts, and code blocks atomic; recursively split only sections over 800 tokens | Technical wikis, runbooks, architecture docs, RFCs, and code files split by AST boundaries | Requires clean Markdown conversion in the parsing stage; code needs AST-aware splitters rather than Markdown heading rules alone |
| **4. Semantic chunking** | Embed sentences or small passages, measure adjacent similarity, and place boundaries where topical similarity drops sharply | Long unstructured prose or transcripts with weak or missing heading structure | Extra embedding cost at ingest time; threshold tuning is fragile; can split transitional explanations that matter for retrieval |
| **5. Parent-child (small-to-big / hierarchical)** | Embed small child chunks (200–300 tokens) in the vector index for sharp matching, but store a `parent_id` pointing to the full parent section (800–1,600 tokens); at query time deduplicate matched parents and send the parent to the LLM | Long troubleshooting procedures and runbooks where matching one symptom must return the entire 10-step fix | Requires storing parent sections in a key-value or document store alongside child vectors |
| **6. Late chunking** | Pass the entire document (up to 8K–32K tokens) through a long-context transformer so every token's hidden state attends to the whole document, then mean-pool token representations within each chunk span | Resolving cross-sentence references ("it", "the server") directly inside the vector without extra LLM calls | Requires specialized long-context embedding models that expose token-level pooling (for example `jina-embeddings-v3` or `bge-m3`) |

A complementary **multi-representation** variant sits alongside these six strategies: for each section or complex table, use an LLM at ingest time to generate a clean summary and 3–5 hypothetical user questions that the section answers, then embed the summary and questions while pointing back to the raw section. This helps dense configuration tables, SQL schemas, or code modules whose raw syntax looks nothing like a user's natural-language question, at the cost of extra ingestion LLM calls and more vectors per document.

**Sizing guidelines for technical documentation:**

- **Standard single-stage chunk size:** 400–700 tokens (hard ceiling about 1,000 tokens), with 10–15% overlap (roughly 50–80 tokens) when splitting long prose paragraphs.
- **Parent-child sizing:** 200–300 tokens for indexed child chunks, mapping to 800–1,600 tokens for returned parent sections.
- **Table splitting rule:** if a Markdown table exceeds 800 tokens, chunk it every 20–30 rows and prepend both the section breadcrumb and the Markdown table header row (`| Col1 | Col2 |` plus separator) to every sub-chunk.

> [!warning] Technical rigor note: toy code fixtures versus production defaults
> Code walkthroughs and tutorials use tiny fixtures so examples run quickly. In AI Engineering from Scratch Phase 11, `chunk_text(text, chunk_size=200, overlap=50)`, `chunk_by_sentences(text, max_chunk_tokens=200)`, and `create_parent_child_chunks(text, parent_size=200, child_size=50)` are **toy fixture values for a small demo corpus, not production defaults**. Similarly, Chip Huyen's illustrative "20 characters overlap on a 2,048-character chunk" is a teaching example, not a token-budget recommendation.
>
> Use a single production baseline instead: **400–700 tokens** per chunk with a **1,000-token ceiling** and **10–15% overlap (~50–80 tokens)**; parent-child **200–300 token children to 800–1,600 token parents**. Earlier notes drifted across **300–800** tokens (overview) versus **400–700** (chunking and cheat sheet), and parent sizes across **800–1,800** versus **800–1,600**; treat all ranges as heuristics to calibrate on your corpus, but start from 400–700 and 800–1,600. Smaller chunks fit more diverse topics in the prompt but double index size, embedding cost, and search space, and can lose document-wide context.

The baseline settles chunk sizing, but strategy choice still depends on the document structure and the failure mode you need to prevent.

> [!question]- Think first: Your runbook sections are consistently about 450 tokens. Why would you still choose parent-child chunking instead of simply raising the chunk size to 1,200 tokens?
> **Solution:** Keeping child chunks at 200–300 tokens sharpens vector similarity for focused symptom queries, while returning the 800–1,600 token parent restores the full procedure and warnings. Raising single-stage chunk size to 1,200 dilutes embeddings and mixes multiple topics into one vector, hurting retrieval precision.

### 2.4 Anthropic's Contextual Retrieval deep dive

**The core problem: context loss in isolated chunks.** Even when you split cleanly on headings, individual chunks often omit the overarching entity, environment, or time period because the human author stated it once at the top of the page. Consider a chunk from an internal release runbook:

> "3. Run the post-promotion smoke suite and wait 30 minutes before switching traffic back to the primary cluster."

If a user searches "How long is the verification wait during the checkout service release cutover?", this chunk is the exact answer — yet the words "checkout service", "release cutover", and "smoke suite" context are not all present in the chunk. Neither dense embeddings nor BM25 on raw chunk text will rank it highly.

**The two-part solution: deterministic header plus LLM situational context.**

**Part A — Deterministic metadata header (free, zero LLM tokens).** Always prepend structured document metadata to the chunk text before embedding and BM25 indexing:

```text
[Source: Internal Wiki | Document: Checkout_ReleaseRunbook | Section: Cutover > Step 3 Verification | Scope: checkout-service | Updated: 2026-10-23]
```

**Part B — Contextual Retrieval (Anthropic, September 2024).** Use a fast LLM with prompt caching to read the full document alongside each chunk and generate a 50–100 token situational explanation that gets prepended to the chunk before creating both the vector embedding (**contextual embeddings**) and the BM25 index entry (**contextual BM25**).

```mermaid
flowchart LR
    DOC["Full Document<br/>(Cached in KV Prefix)"] --> LLM["Fast LLM Call<br/>(Prompt-Cached)"]
    CH["Raw Chunk i"] --> LLM
    LLM --> CTX["50-100 Token Context:<br/>'This chunk is from the checkout service<br/>release runbook; it explains the<br/>post-promotion smoke-suite verification<br/>and 30-minute wait before reverting traffic.'"]
    CTX --> ENR["Enriched Chunk =<br/>Metadata Header + Context + Raw Chunk"]
    ENR --> VEC["Contextual Embedding<br/>(Dense Vector)"]
    ENR --> BM25["Contextual BM25<br/>(Lexical Index)"]
```

**Why prompt caching makes contextual retrieval cheap.** Passing a 10,000-token document for each of its 20 chunks would normally cost $20 \times 10{,}000 = 200{,}000$ input tokens. With prompt caching, place `<document>{{WHOLE_DOCUMENT}}</document>` in the cached prefix:

- Chunk 1 pays the cache-write cost for the 10,000-token document once.
- Chunks 2 through 20 hit the roughly 90%-discounted KV cache for the document and pay full price only for the ~500-token chunk plus ~75-token output.
- Total one-time ingestion cost lands at roughly $1.00 per million document tokens.

**Benchmark impact (Anthropic evaluation across multiple domains).** Measuring **Top-20 retrieval failure rate** ($1 - \text{Recall@20}$, lower is better):

| Retrieval pipeline configuration | Top-20 failure rate | Relative failure reduction |
|---|---|---|
| **1. Baseline (raw chunks, dense embeddings only)** | `5.7%` | Baseline |
| **2. Contextual embeddings (dense only)** | `3.7%` | **−35%** fewer missed answers |
| **3. Contextual embeddings + contextual BM25 (hybrid)** | `2.9%` | **−49%** fewer missed answers |
| **4. Contextual embeddings + contextual BM25 + reranker (top-150 to top-20)** | **`1.9%`** | **−67%** fewer missed answers |

> [!question]- Think first: Why does Contextual Retrieval prepend context before indexing rather than simply passing the full document to the generator at answer time?
> **Solution:** The retriever must match the query in the first place; if the chunk lacks the entity or scope words, neither dense similarity nor BM25 will surface it, so the generator never sees the document. Contextual headers fix the retrieval index itself, while keeping the final prompt small and focused.

### 2.5 Standard chunk metadata schema and incremental sync

Every chunk persisted in the search store should separate **indexed text** from **structured filter and citation metadata**:

| Field | Type | Indexed how | Purpose |
|---|---|---|---|
| `chunk_id` | UUID or string | Primary key | Deterministic ID such as `uuid5(DNS, f"{doc_id}#{chunk_index}")` |
| `doc_id` | string (keyword) | Inverted index | Groups all chunks of a file so updates can delete old chunks cleanly |
| `content_hash` | string (keyword) | Exact match | `sha256` of normalized document or chunk to skip unchanged files on re-sync |
| `title` and `section_path` | string | Prepended plus payload | Displayed in clickable UI citations (`[Title > Section](url)`) |
| `source_url` | string | Payload | Deep link back to the wiki, wiki page, or code repository |
| `allowed_groups` | string array (keyword) | **Filterable index** | Mandatory pre-filter for ACL security trimming in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs\|RAG Security and ACLs]] |
| `domain` or `scope` | string array (keyword) | Filterable index | Optional narrowing (for example `["checkout-service", "release-management"]`) |
| `status` | string (`active` or `deprecated`) | Filterable index | Excludes archived or superseded runbooks from retrieval |
| `updated_at` | datetime or int64 | Range or boost index | Enables recency boosting and warns users when a document is old |

**Incremental sync.** Hash each normalized document or chunk and skip unchanged content on re-sync. When a document changes, delete all existing chunks by `doc_id` before inserting the new chunks, and update only the affected embeddings and lexical postings.

> [!warning] Technical rigor note: the orphan-tail chunk bug and header loss on updates
> Suppose `Runbook_A.md` originally had **10 chunks** (`#0`–`#9`). Later, an editor shortens the document to **7 chunks** (`#0`–`#6`). If your sync job simply upserts `#0`–`#6` by ID without deleting old points for `doc_id == "Runbook_A.md"`, chunks `#7`, `#8`, and `#9` from the old version remain in the vector database forever as **ghost data**, and the bot can quote deleted procedures.
>
> **Rule:** on any document modification, always run `DELETE WHERE doc_id = X` (or delete every chunk with `chunk_index >= new_count`) before inserting new chunks. A related failure is **header loss**: a re-split or chunk that drops the document title or section breadcrumb leaves the passage semantically orphaned, which deterministic metadata headers and contextual retrieval summaries rescue.

### 2.6 Production baseline numbers for parsing, chunking, and enrichment

| Stage | Parameter | Recommended baseline | Notes |
|---|---|---|---|
| **Parsing** | Intermediate format | GitHub-Flavored Markdown | Preserve headings, pipe tables, callouts, and fenced code blocks |
| **Chunking** | Target chunk size | 400–700 tokens (ceiling 1,000) | Measure with `tiktoken` or the model tokenizer, never character count |
| **Chunking** | Chunk overlap | 10–15% (~50–80 tokens) | Apply only when a single section exceeds the token ceiling |
| **Enrichment** | Prepended context | Metadata header plus 50–100 token contextual summary | Prepend to both the dense embedding input and the BM25 index text |
| **Tables** | Table split rule | Rows in blocks of 20–30 when over 800 tokens | Repeat breadcrumb and Markdown header row on every sub-chunk |
| **Metadata** | Mandatory fields | `chunk_id`, `doc_id`, `content_hash`, `allowed_groups`, `status`, `updated_at` | Separate indexed text from filterable and citation payload |

> [!question]- Think first: A wiki page keeps returning outdated procedure steps after editors shortened it. Which stage is most likely broken and how would you verify?
> **Solution:** The index sync stage is likely upserting new chunks without deleting old tail chunks for that `doc_id`. Inspect the vector store for chunks whose `chunk_index` exceeds the current chunk count for the document, or whose `content_hash` no longer matches; fix the sync job to delete by `doc_id` before inserting.

## 3. Cross-domain connections

- **Indexing and search architecture:** [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture, Indexing, and SPL Essentials]] illustrates how source data is parsed, indexed, and queried separately from the search front end; its ingest-time normalization parallels parsing and chunking before retrieval.
- **Document storage and versioning:** [[Microsoft/Azure/AZ-104/03_Storage/02_Blob_Storage|Azure Blob Storage]] covers object storage tiers, immutability, and versioning used to keep raw source documents and snapshots for incremental re-indexing.
- **Pipeline automation for sync:** [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions Workflows, Runners, and Reusable Pipelines]] models event-driven jobs and content hashing that map to incremental ingest pipelines triggered on document changes.

## 4. Common traps and troubleshooting

| Symptom | Where it failed | Root cause | Fix |
|---|---|---|---|
| Table answers have scrambled columns or wrong values | Parsing or chunking | PDF parser read across columns, or chunker sliced a table without repeating headers | Parse with layout-aware tools; keep tables atomic or repeat the header row on each sub-chunk |
| Right chunk exists but was not retrieved because it only says "it" or "run the command" | Chunking or enrichment | Context loss in an isolated chunk | Prepend deterministic `[Title \| Section \| Scope]` header plus a contextual retrieval summary before embedding and BM25 |
| Bot retrieves Steps 1–3 of a procedure and omits Steps 4–7 | Chunking | Chunk too small or split mid-procedure | Use structure-aware header splitting or parent-child retrieval returning the full parent |
| Bot quotes an outdated procedure from a deleted or shortened wiki section | Index sync | Old tail chunks left behind after an upsert | Run `DELETE WHERE doc_id = X` before inserting new chunks |
| Diagrams or screenshots are invisible to search | Parsing | Critical topology locked in pixels | Generate structured text descriptions with a vision LLM during ingestion and index them under the section heading |
| Code questions return half a function | Chunking | Fixed character splitter cuts functions in half | Split along AST or function boundaries |
| Duplicate or conflicting answers after repeated syncs | Incremental sync | No `content_hash` or deterministic `chunk_id`, causing duplicate inserts | Hash normalized content, use deterministic `chunk_id`, and make sync idempotent |
| Large table gets split and loses column meaning | Chunking | Header row not repeated | Repeat breadcrumb and Markdown table header on every sub-chunk every 20–30 rows |

**Bad versus good chunk enrichment:**

- **Bad:** Indexing a raw chunk that says "Run the smoke suite and wait 30 minutes." Neither BM25 nor vector search knows which service, runbook, or cutover step it describes.
- **Good:** Prepending the breadcrumb, metadata header, and a 50–100 token situational summary naming the checkout service, the release runbook, the cutover step, and the verification wait before embedding and BM25 indexing.

## 5. Expert judgment (when to use and when not to)

Use **structure-aware header splitting** as the default for technical documentation, runbooks, and Markdown wikis. Choose **parent-child retrieval** when matching a narrow symptom must return a long procedure; choose **late chunking** when cross-sentence references dominate and your embedding model supports long-context token pooling; choose **multi-representation summaries and synthetic questions** for dense tables or schemas whose syntax does not resemble user queries. Avoid fixed-size splitting on structured corpora, and avoid semantic chunking when headings already provide clean boundaries — it adds embedding cost and threshold tuning for little gain.

Always apply **deterministic metadata headers**; they are free. Add **LLM-generated contextual summaries** when queries and chunks use different vocabulary (entity names, environment names, scope) and the corpus justifies the one-time ingestion LLM cost, especially when prompt caching keeps that cost near $1 per million document tokens. Do not rely on ever-larger chunks or bigger context windows to compensate for broken parsing: clean parsing, proper breadcrumbs, and contextual enrichment are far cheaper than parser or prompt engineering workarounds. Re-tune chunk size and overlap on a labeled query set rather than copying tutorial fixture values.

## 6. Sources and evolution

- **Anthropic — Contextual Retrieval in AI Systems (September 2024):** two-part deterministic header plus LLM contextual summary, contextual embeddings and contextual BM25, prompt-caching cost economics, and the published Top-20 failure-rate reduction table (35%, 49%, 67%).
- **Microsoft Azure Architecture Center — RAG Chunking and Enrichment Phases:** Markdown parsing rationale and file-type strategy, six chunking strategy comparison, production sizing guidelines, table splitting rule, metadata schema, and incremental sync.
- **Chip Huyen, *AI Engineering* (O'Reilly, 2025), Chapter 6:** fixed, recursive, and domain-specific chunking overview, overlap intuition, small-chunk cost trade-off, and contextual retrieval as metadata or short LLM summaries.
- **AI Engineering from Scratch, Phase 11 (Lessons 04, 06, 07):** runnable toy fixtures (`chunk_size=200`, `overlap=50`, parent-child 200/50) now explicitly labeled as demonstration values, plus chunking and parent-child retrieval in the canonical pipeline.
- **RAG track notes (chunking, cheat sheet):** before/after chunk example and troubleshooting rows, rewritten here with a generic release-promotion runbook; internal range drift (300–800 vs. 400–700 tokens; 800–1,800 vs. 800–1,600 parent tokens) normalized to a single production baseline with a rigor callout.

## Active recall

**1. Why is parse-to-Markdown the first mandatory stage instead of splitting raw PDF or HTML text directly?**

> [!info]- Solution
> **Answer:** Because Markdown preserves explicit heading hierarchy, table headers and cells, callouts, and fenced code, which give chunkers deterministic boundaries and breadcrumbs.
>
> **Why:** Naive PDF extraction scrambles multi-column text and tables, and raw HTML injects navigation chrome; downstream retrieval and generation cannot repair corrupted chunk context.

**2. Compare parent-child chunking with simply using 1,200-token chunks for troubleshooting runbooks.**

> [!info]- Solution
> **Answer:** Parent-child indexes 200–300 token children for sharp vector matching but returns the 800–1,600 token parent to the generator; 1,200-token single chunks dilute embeddings and mix topics.
>
> **Why:** Small child vectors improve retrieval precision on focused symptoms, while returning the parent restores prerequisites, warnings, and all steps without hurting first-stage matching.

**3. What are the two parts of Anthropic's Contextual Retrieval, and why must the context be added to both the embedding and the BM25 index?**

> [!info]- Solution
> **Answer:** Part A is a deterministic metadata header (source, document, section, scope, updated date); Part B is a 50–100 token LLM-generated situational summary. Both are prepended before creating the contextual embedding and the contextual BM25 entry.
>
> **Why:** Dense retrieval needs semantic context to match paraphrased queries, and BM25 needs exact entity or scope terms to rank the chunk; adding context to only one retriever leaves the other blind to the missing words.

**4. A document shrinks from 10 chunks to 7 and later the bot cites a deleted procedure. What happened and what sync rule prevents it?**

> [!info]- Solution
> **Answer:** The sync job upserted chunks `#0`–`#6` without deleting old chunks `#7`–`#9` for that `doc_id`, leaving orphan-tail ghost data. The rule is to delete all chunks for `doc_id` (or every chunk with `chunk_index >= new_count`) before inserting the new version.
>
> **Why:** Deterministic chunk IDs only overwrite overlapping indices; any tail chunks beyond the new count survive indefinitely unless explicitly removed.
