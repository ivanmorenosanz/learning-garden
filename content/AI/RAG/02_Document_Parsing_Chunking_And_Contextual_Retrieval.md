---
tags: [ai, rag, chunking, contextual-retrieval, parsing, learning]
created: 2026-10-28
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase
  - https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-enrichment-phase
  - https://www.anthropic.com/research/contextual-retrieval
---

# 02 — Document Parsing, Chunking, and Contextual Retrieval

> Up: [[AI/RAG/RAG|RAG & Embeddings index]] · Previous: [[AI/RAG/01_What_RAG_Is_And_Why_It_Exists|01 — What RAG is]] · Next: [[AI/RAG/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings & similarity search]]

> [!important] Garbage In, Garbage Out
> Retrieval quality is upper-bounded by how cleanly you parse and chunk your documents. If a PDF extractor scrambles a firewall port table, or a naive character splitter separates a `[!warning]` callout from the metric it warns about, no vector database or frontier LLM downstream can fix the broken context.

---

## 1. Document Parsing & Normalization to Markdown

Before splitting any document into chunks, convert raw files (HTML wikis, PDFs, `.docx`, `.pptx`, spreadsheets, scripts) into **clean, structure-preserving Markdown**.

### Why Markdown is the ideal intermediate representation
1. **Explicit hierarchy:** `#`, `##`, `###` headings define natural semantic boundaries and give every chunk a deterministic breadcrumb path (`H1 > H2 > H3`).
2. **Table preservation:** Markdown pipe tables (`| Port | Protocol | Purpose |`) keep cells aligned with column headers at minimal token cost.
3. **Code & callout integrity:** Fenced code blocks (` ```powershell `) and callout blocks (`> [!warning]`) clearly delineate executable syntax and critical caveats.

### Parsing strategy by file type

| Source Format | What Goes Wrong with Naive Extraction | Production Parsing Method |
|---|---|---|
| **HTML Wikis (Confluence / internal wiki / SharePoint)** | Top navbars, sidebar trees, page footers, and CSS classes get indexed into every chunk | Extract only the article body DOM node; convert XHTML macros (info/warning boxes, expand panels, code blocks) into Markdown callouts and fenced code |
| **PDFs (Multi-column, Tables, Scanned)** | Basic text extractors (`pypdf`, `pdfminer`) read across two columns horizontally and shatter tables into orphaned lines | Use layout-detection parsers (**Docling**, **Azure AI Document Intelligence `prebuilt-layout`**, **Marker**) that detect bounding boxes, strip repeating page headers/footers, and reconstruct tables in Markdown/HTML |
| **Office Files (`.docx`, `.pptx`, `.xlsx`)** | Heading levels flattened to plain text; slide notes lost | Convert with **MarkItDown** or **Docling** to map Word `Heading 1..4` styles to `#..####` and Excel sheets to Markdown tables |
| **Architecture Diagrams & Screenshots (`.png`, `.jpg`, `.webp`)** | Critical topology (ports, directions, failure domains) is locked inside pixels invisible to text search | **Image Verbalization:** During ingestion, pass each diagram + its surrounding section heading to a vision LLM (VLM) to generate a dense, structured text description inserted right below the image tag |
| **Source Code & Scripts (`.ps1`, `.py`, `.sql`)** | Fixed character splitting cuts functions in half | Split along **AST / function boundaries** (e.g. Tree-sitter or PowerShell `function Verb-Noun` + `.SYNOPSIS` blocks) |

---

## 2. The Chunking Problem: Concrete Before & After

Suppose your documentation contains this short passage:

```markdown
# 14 — Provisioning Services (PVS)
## vDisk Promotion & Cutover
> [!warning] Do not promote during peak login hours (07:00–09:30 CET)
> Promoting a vDisk version while boot storms are active can saturate the PVS stream service.

| Step | Action | Target Port |
|---|---|---|
| 1 | Verify Replication State | TCP 54321 |
| 2 | Promote vDisk to Production | SOAP 54321 |
| 3 | Reboot Test Collection VDAs | UDP 6910–6930 |
```

### What Naive Fixed-Size Splitting Does (Broken)
A naive splitter slicing every 200 characters produces two broken chunks:
- **Chunk 1:** `# 14 — Provisioning Services (PVS) ## vDisk Promotion & Cutover > [!warning] Do not promote during peak login hours... | Step | Action | Target Port | |---|---|---| | 1 | Verify Replication` *(cuts mid-table!)*
- **Chunk 2:** `State | TCP 54321 | | 2 | Promote vDisk to Production | SOAP 54321 | | 3 | Reboot Test Collection VDAs | UDP 6910–6930 |` *(no document title, no section heading, no table column headers, and separated from the warning!)*

### What Structure-Aware + Enriched Chunking Does (Correct)
A structure-aware splitter keeps the heading breadcrumb, warning callout, and short table together (or repeats the table header if a huge table must be split across multiple chunks).

---

## 3. Comparing the 6 Chunking Strategies

```mermaid
flowchart TB
    subgraph S3["Structure-Aware Header Splitting"]
        H1["# Doc Title > ## Section A<br/>Paragraph + Table (450 tokens)"]
        H2["# Doc Title > ## Section B<br/>Procedure Steps 1–5 (520 tokens)"]
    end

    subgraph S4["Parent-Child (Small-to-Big) Chunking"]
        P["Parent Chunk (Returned to LLM: 1,200 tokens)<br/>Full Section with Prerequisites, Warning & Steps 1–8"]
        C1["Child Vector 1 (250 tok)<br/>Prerequisites & Warning"] --> P
        C2["Child Vector 2 (250 tok)<br/>Steps 1–4"] --> P
        C3["Child Vector 3 (250 tok)<br/>Steps 5–8"] --> P
    end
```

| Strategy | Mechanism | Best For | Tradeoffs / Limitations |
|---|---|---|---|
| **1. Fixed-Size Token Window** | Slice every $N$ tokens (e.g. 512) with $M$ overlap (e.g. 50). | Raw unstructured logs or plain transcripts with zero headings. | Destroys tables, code blocks, and section boundaries. Never use as primary splitter on structured docs. |
| **2. Recursive Character / Separator** | Split by priority list `["\n\n", "\n", ". ", " "]` whenever a block exceeds $N$ tokens. | General prose articles. | Respects paragraphs and sentences, but still loses parent `# / ##` headings unless combined with a header splitter. |
| **3. Markdown Header / AST Structure-Aware (Recommended Baseline)** | Parse the Markdown AST: split at `#`, `##`, `###` first; prepend the full breadcrumb (`H1 > H2 > H3`) to each section; keep tables, callouts, and code blocks atomic; recursively split only sections $> 800$ tokens. | Technical wikis, runbooks, architecture docs, RFCs. | Requires clean Markdown conversion in Stage 1. |
| **4. Parent-Child (Small-to-Big / Hierarchical)** | Embed **small child chunks** (200–300 tokens) in the vector index for sharp, focused similarity matching, but store a `parent_id` pointing to the **full parent section** (800–1,800 tokens). At query time, deduplicate matched parents and send the **parent** to the LLM. | Long troubleshooting procedures and runbooks where matching one symptom needs to return the entire 10-step fix. | Requires storing parent sections in a key-value/document store alongside the child vectors. |
| **5. Multi-Representation (Summary / Hypothetical Questions)** | For each section or complex table, use an LLM at ingest time to generate a **clean summary** and **3–5 hypothetical user questions** that the section answers. Embed the summary and questions, all pointing back to the raw section. | Dense configuration tables, SQL schemas, or complex code modules whose raw syntax looks nothing like a user's natural-language question. | Extra ingestion LLM calls; more vectors per document in the index. |
| **6. Late Chunking** | Pass the entire document (up to 8K–32K tokens) through a long-context transformer first so every token's hidden state attends to the whole document, *then* mean-pool the token representations within each chunk span. | Resolving cross-document pronouns (*"it"*, *"the server"*) directly inside the vector without extra LLM calls. | Requires specialized long-context embedding models that expose token-level pooling (`jina-embeddings-v3`, `bge-m3`). |

### Sizing Guidelines for Technical Documentation
- **Standard single-stage chunk size:** **400–700 tokens** (hard ceiling ~1,000 tokens), with **10–15% overlap** (50–80 tokens) when splitting long prose paragraphs.
- **Parent-Child sizing:** **200–300 tokens** for indexed child chunks → **800–1,600 tokens** for returned parent sections.
- **Table splitting rule:** If a Markdown table exceeds 800 tokens, chunk it every 20–30 rows and **prepend both the section breadcrumb and the Markdown table header row (`| Col1 | Col2 |\n|---|---|`) to every sub-chunk**.

---

## 4. Anthropic's Contextual Retrieval (Deep Dive)

### The Core Problem: Context Loss in Isolated Chunks
Even when you split cleanly on headings, individual chunks often omit the overarching entity, environment, or time period because the human author stated it once at the top of the page.

Consider a chunk from an internal runbook:
> *"3. Run `Optimize-Volume -DriveLetter C -Defrag -Verbose` and wait 30 minutes before shutting down the VM and setting the disk mode back to Standard."*

If a user searches: *"How is disk defragmentation handled during Region-A PVS vDisk patching?"*, this chunk is the exact answer — **yet the words `"Region-A"` and `"PVS"` do not appear anywhere in the chunk!** Neither dense embeddings nor BM25 on the raw chunk text will rank it highly.

### The Two-Part Solution: Deterministic Header + LLM Situational Context

**Part A — Deterministic Metadata Header (Free, 0 LLM tokens):**
Always prepend the structured document metadata to the chunk text before embedding and BM25 indexing:
```text
[Source: Internal Wiki | Document: RegionA_vDiskPatching | Section: Workflow > Step 3 Defrag | Scope: Region-A | Updated: 2026-10-23]
```

**Part B — Contextual Retrieval (Anthropic, Sep 2024):**
Use a fast LLM with **Prompt Caching** to read the full document alongside each chunk and generate a 50–100 token situational explanation that gets prepended to the chunk before creating **both** the vector embedding (**Contextual Embeddings**) and the BM25 index entry (**Contextual BM25**).

```mermaid
flowchart LR
    DOC["Full Document<br/>(Cached in KV Prefix)"] --> LLM["Fast LLM Call<br/>(Prompt-Cached)"]
    CH["Raw Chunk i"] --> LLM
    LLM --> CTX["50–100 Token Context:<br/>'This chunk is from the Region-A PVS vDisk<br/>patching script documentation; it explains<br/>the C: drive defragmentation and 30-min wait<br/>before sealing the master image.'"]
    CTX --> ENR["Enriched Chunk =<br/>Metadata Header + Context + Raw Chunk"]
    ENR --> VEC["Contextual Embedding<br/>(Dense Vector)"]
    ENR --> BM25["Contextual BM25<br/>(Lexical Index)"]
```

### Why Prompt Caching Makes Contextual Retrieval Cheap
Normally, passing a 10,000-token document for each of its 20 chunks would cost $20 \times 10{,}000 = 200{,}000$ input tokens. With **Prompt Caching**, you place `<document>{{WHOLE_DOCUMENT}}</document>` in the cached prefix:
- Chunk 1 pays the cache-write cost for the 10,000-token document once.
- Chunks 2 through 20 hit the **90%-discounted KV cache** for the document and only pay full price for the ~500-token chunk + ~75-token output!
- Total one-time ingestion cost is roughly **~$1.00 per million document tokens**.

### Benchmark Impact (Anthropic Evaluation Across Multiple Domains)
Measuring **Top-20 Retrieval Failure Rate** ($1 - \text{Recall@20}$, lower is better):

| Retrieval Pipeline Configuration | Top-20 Failure Rate | Relative Failure Reduction |
|---|---|---|
| **1. Baseline (Raw Chunks + Dense Embeddings only)** | `5.7%` | Baseline |
| **2. Contextual Embeddings (Dense only)** | `3.7%` | **-35%** fewer missed answers |
| **3. Contextual Embeddings + Contextual BM25 (Hybrid)** | `2.9%` | **-49%** fewer missed answers |
| **4. Contextual Embeddings + Contextual BM25 + Reranker (Top-150 → Top-20)** | **`1.9%`** | **-67%** fewer missed answers |

---

## 5. Standard Chunk Metadata Schema & Incremental Sync

Every chunk persisted in your search store should separate **indexed text** from **structured filter/citation metadata**:

| Field | Type | Indexed How | Purpose |
|---|---|---|---|
| `chunk_id` | `UUID` / `string` | Primary Key | Deterministic ID: `uuid5(DNS, f"{doc_id}#{chunk_index}")` |
| `doc_id` | `string` (keyword) | Inverted Index | Groups all chunks of a file so updates can delete old chunks cleanly |
| `content_hash` | `string` (keyword) | Exact Match | `sha256` of normalized document/chunk to skip unchanged files on re-sync |
| `title` & `section_path` | `string` | Prepended + Payload | Displayed in clickable UI citations (`[Title > Section](url)`) |
| `source_url` | `string` | Payload | Deep link back to Confluence/internal wiki, Git, or SharePoint |
| `allowed_groups` | `string[]` (keyword array) | **Filterable Index** | Mandatory pre-filter for **ACL Security Trimming** ([[AI/RAG/05_RAG_Evaluation_And_Security\|05]]) |
| `domain` / `scope` | `string[]` (keyword array) | Filterable Index | Optional narrowing (e.g. `["Region-A", "citrix-pvs"]`) |
| `status` | `string` (`active` \| `deprecated`) | Filterable Index | Excludes archived/superseded runbooks from retrieval |
| `updated_at` | `datetime` / `int64` | Range / Boost Index | Enables recency boosting and warns users when a doc is old |

> [!warning] The "Orphan Tail Chunk" Bug on Document Updates
> Suppose `Runbook_A.md` originally had **10 chunks** (`#0`..`#9`). Later, an editor shortens the document so it only has **7 chunks** (`#0`..`#6`). If your sync job simply upserts `#0`..`#6` by ID without deleting old points for `doc_id == "Runbook_A.md"`, chunks `#7`, `#8`, and `#9` from the old version remain in the vector database forever as ghost data!
> **Rule:** On any document modification, always run `DELETE WHERE doc_id = X` (or delete any `chunk_index >= new_count`) before inserting the new chunks.

## Sources

- [Anthropic — Contextual Retrieval in AI Systems](https://www.anthropic.com/research/contextual-retrieval)
- [Microsoft Azure Architecture Center — RAG Chunking Phase](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-chunking-phase)
- [Microsoft Azure Architecture Center — RAG Enrichment Phase](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-enrichment-phase)

Next: [[AI/RAG/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings and similarity search]]
