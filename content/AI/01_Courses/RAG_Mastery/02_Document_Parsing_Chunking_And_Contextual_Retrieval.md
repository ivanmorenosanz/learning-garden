---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Anthropic (2024) — Contextual Retrieval in AI Systems"
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "Devlin et al. (2018) — BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding"
  - "Peng et al. (2023) — YaRN: Efficient Context Window Extension of Large Language Models"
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
> Retrieval quality is upper-bounded by how raw documents are converted, segmented, and contextualized before indexing [1]. Naive HTML extraction, cross-column PDF parsing, and fixed-window splitting sever headings, warnings, tables, and code from the very context that makes a passage answerable, whereas structure-preserving Markdown conversion and heading-aware chunking retain breadcrumbs and atomic blocks [3]. Isolated chunks still miss document-level scope that authors state once near the top of a page; Anthropic's contextual retrieval prepends a concise document or section summary to every chunk before both dense embedding and BM25 indexing, reducing Top-20 retrieval failure from 5.7% to 2.9% and to 1.9% after reranking [2]. This chapter compares layout-aware parsing pipelines, six chunking strategies, parent-child hierarchical chunking and late chunking, metadata schemas, incremental delete-by-document sync, and contextual enrichment with worked numbers, runnable Python, and production defaults [1][2][3].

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

### 1.1 Layout-aware PDF and table parsing failure modes

PDF is a print-oriented format, not a semantic one: it stores glyphs and drawing operations at page coordinates, with no guaranteed notion of reading order, paragraphs, or table cells. A naive `pdftotext`-style extractor sorts glyphs by vertical then horizontal coordinate, which produces three recurring failures in technical documentation [3]:

1. **Multi-column reading-order interleaving.** Two-column layouts cause the extractor to emit one line from the left column followed by one line from the right column on the same baseline, producing sentences such as *"the controller restarts the standby node; see configuration matrix on page 42"* stitched together from unrelated paragraphs. Layout-aware parsers first segment the page into bounding-box blocks, infer column regions, and order blocks column by column before emitting text.
2. **Table cell fragmentation and header loss.** A merged-cell header, a spanned row, or a wide table causes cell text to be emitted in visual line order rather than row-major order, and continuation pages often drop the repeated header row. Downstream, each cell becomes an orphaned fragment missing its column name and row label. The fix is to detect table regions from ruling lines or whitespace alignment, reconstruct cells by row and column coordinates, and emit a Markdown pipe table with an explicit header row; when a long table spans pages or exceeds the token ceiling, repeat the header row and section breadcrumb on every sub-chunk.
3. **Noise, ligatures, and non-text layers.** Running headers, page numbers, legal footers, hyphenated line breaks, ligature glyphs (`ﬁ`, `ﬂ`), rotated watermarks, and scanned pages with no text layer all corrupt embeddings and BM25 tokens. Strip repeated headers and footers by cross-page frequency, repair hyphenation, normalize Unicode with NFKC, detect empty text layers, and route scanned pages through OCR with layout preservation.

| Failure mode | Observable symptom in retrieved chunks | Mitigation at ingest |
|---|---|---|
| **Two-column interleaving** | Sentences jump between unrelated topics; pronouns point nowhere | Block-level bounding-box segmentation, column detection, reading-order sort |
| **Table cell flattening** | Rows lose column headers; numeric values attach to wrong labels | Table-region detection, cell coordinate reconstruction, Markdown pipe table with header row |
| **Repeated page furniture** | Headers, footers, and page numbers pollute every chunk and distort BM25 lengths | Cross-page frequency stripping, margin-zone filtering |
| **Scanned or vector-only pages** | Empty or garbled chunks that never match queries | Detect empty text layer, OCR with layout model, verbalize diagrams with a vision model |
| **Hyphenation and ligatures** | Error codes and product names split or misencoded | Line-break dehyphenation, Unicode NFKC normalization |
| **Footnote and caption detachment** | Warning text separated from the table it qualifies | Associate captions and callouts to the nearest block before chunking |

*Table 2: Layout-aware parsing failure modes, how they surface after embedding, and the ingest-time mitigation for each. The observable symptoms are the fastest diagnostic signal that parsing, not retrieval, is the root cause [3].*

A quality check on parsing before any embedding call is cheap: sample 20 random chunks and ask whether each reads as grammatical prose with a visible section heading, whether every table row still has a header, and whether any chunk begins or ends mid-sentence. If the sampled chunks fail these checks, fix the parser first; embedding and reranking cannot recover the lost structure.

> [!question]- Think first: A PDF runbook with a two-column layout returns chunks that mix firewall rules with billing contacts, and a table of ports arrives with values but no column names. Which two parsing bugs are present, and what does each require?
> **Solution:** The extractor is reading across columns instead of segmenting blocks first, and it is flattening the table without reconstructing rows and headers. Fix reading order with bounding-box column detection, and rebuild the table as a Markdown pipe table with a repeated header row before chunking.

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

*Table 3: Six chunking strategies compared by mechanism, best-fit content, and main trade-off. Structure-aware parent-child embedding with contextual enrichment is a strong default for technical documentation [2][3].*

Production starting ranges are 400–700 tokens per chunk with a ceiling around 1,000, 10–15% overlap only when splitting long prose, and parent-child sizes of roughly 200–300 tokens for children and 800–1,600 tokens for returned parents. Tables longer than about 800 tokens should be split every 20–30 rows with the section breadcrumb and the Markdown header row repeated on each sub-chunk.

> [!question]- Think first: A team asks for high-precision lookup of short clauses inside long policy documents, but the LLM also needs the full policy section to answer correctly. Which strategy separates matching size from generation size?
> **Solution:** Parent-child (small-to-big) retrieval: embed 200–300 token child chunks for precise matching, store a parent ID per child, and return the 800–1,600 token parent section to the LLM.

### 3.1 Parent-child hierarchical chunking versus late chunking

Both parent-child chunking and late chunking attack the same tension — retrieval wants small, sharp units, while generation needs surrounding context — but they solve it at different stages of the pipeline.

**Parent-child hierarchical chunking** decouples the retrieval unit from the generation unit at indexing time. A document is parsed into a hierarchy of sections (document → chapter → section) and each section is split into small child chunks of 200–300 tokens that are embedded and indexed with a `parent_id` pointing to the larger 800–1,600 token parent section stored in a key-value or document store. At query time the retriever matches children, fetches their distinct parents, deduplicates by `parent_id`, and passes the full parents to the generator. If the top-$k$ children map to $p \le k$ distinct parents of size $P$ tokens, the prompt cost is approximately:

$$N_{\text{prompt}}^{\text{parent-child}} \approx p \cdot P, \qquad p \le k$$

where $k$ is the number of retrieved children, $p$ is the number of distinct parent sections among them, and $P$ is the average parent token length. For $k = 8$, $P = 1{,}200$ tokens, and a worst case of $p = 8$ distinct parents, the prompt receives $9{,}600$ tokens of parent text; if the children cluster into $p = 3$ parents, the prompt receives only $3{,}600$ tokens. Deduplicating by parent ID is therefore essential — without it, overlapping children multiply context cost and repeat the same paragraphs to the model.

**Late chunking** attacks the boundary problem at embedding time. Instead of embedding each chunk in isolation, the entire document is passed through a long-context transformer encoder [4] that produces one contextualized token embedding per input token; the encoder attends across the whole document, so pronouns, abbreviations, and cross-references are already resolved in the token representations. The token embeddings are then mean-pooled over each chunk's token span:

$$\mathbf{e}_j = \frac{1}{|\mathcal{T}_j|} \sum_{t \in \mathcal{T}_j} \mathbf{h}_t$$

where:

- $\mathbf{h}_t \in \mathbb{R}^{D}$ is the contextualized token embedding at position $t$ from the long-context encoder;
- $\mathcal{T}_j$ is the set of token positions belonging to chunk $j$;
- $\mathbf{e}_j$ is the pooled chunk embedding stored in the vector index.

Late chunking requires an embedding model that exposes token-level hidden states and accepts documents much longer than a single chunk; context-extension techniques such as YaRN make longer encoder windows practical [5]. Its compute cost grows super-linearly with document length because self-attention scales with the square of the sequence length, and very long documents must still be segmented into windows. It also produces only dense vectors unless the same spans are separately indexed for BM25.

```mermaid
flowchart TB
    subgraph PC["Parent-child (small-to-big)"]
        P["Parent section<br/>800-1600 tokens<br/>(stored, returned to LLM)"] --> C1["Child 1<br/>200-300 tokens<br/>embedded"]
        P --> C2["Child 2<br/>200-300 tokens<br/>embedded"]
        P --> C3["Child 3<br/>200-300 tokens<br/>embedded"]
        C1 -.->|"parent_id"| P
        C2 -.->|"parent_id"| P
        C3 -.->|"parent_id"| P
    end
    subgraph LC["Late chunking"]
        D["Full document"] --> ENC["Long-context encoder<br/>token-level hidden states"]
        ENC --> T1["Tokens of chunk 1"]
        ENC --> T2["Tokens of chunk 2"]
        T1 --> POOL1["Mean-pool span<br/>→ chunk vector 1"]
        T2 --> POOL2["Mean-pool span<br/>→ chunk vector 2"]
    end
```

*Figure 2: Two ways to give small retrieval units larger context. Parent-child chunking stores a link from each embedded child to a larger parent returned at generation time; late chunking contextualizes every token against the full document before pooling each chunk span into a vector [3][4][5].*

| Property | Parent-child hierarchical chunking | Late chunking |
|---|---|---|
| **What is embedded** | Small child chunks (200–300 tokens) | Mean-pooled token spans from full-document encoding |
| **How context reaches generation** | Fetch and deduplicate larger parent sections (800–1,600 tokens) | Already encoded in each chunk vector; raw chunk text still returned |
| **Pronoun and cross-reference resolution** | Not automatic; relies on contextual metadata header or summary [2] | Native, via full-document self-attention |
| **Extra storage** | Parent store plus child vectors (small) | No extra store; token-level compute at ingest |
| **Ingest compute** | Linear in chunk count; embedding one child at a time | Super-linear in document length for long-context encoder |
| **Lexical BM25 compatibility** | Excellent: children can carry metadata header text | Requires separate span text indexing |
| **Best fit** | Long procedural runbooks, policy sections, mixed dense/BM25 | Dense-heavy corpora with heavy cross-references and short documents |

*Table 4: Parent-child hierarchical chunking versus late chunking across storage, ingest compute, context resolution, and lexical compatibility. They are complementary: a pipeline can late-chunk dense vectors while keeping parent links for generation [2][3][5].*

> [!question]- Think first: A long incident-postmortem corpus has heavy cross-references between sections, and the team already runs a hybrid dense plus BM25 index. Which combination of strategies gives sharp matching, document-aware vectors, and full-section generation context without abandoning lexical search?
> **Solution:** Use late chunking for the dense vectors so each child span is encoded with document context, keep parent section links so the generator receives the full section, and index the span text (with breadcrumb and contextual header) in BM25. The contextual header also recovers explicit entity names for lexical matching.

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

*Figure 3: Contextual retrieval workflow. The full document is cached once at the model prefix, each chunk is sent with it to draft a short contextual summary, and the enriched chunk feeds both the dense and lexical indexes [2].*

Anthropic's published evaluation measured Top-20 retrieval failure rate across domains: 5.7% for raw dense baseline, 3.7% with contextual embeddings, 2.9% with contextual embeddings plus contextual BM25, and 1.9% after adding a reranker [2]. The relative failure reduction is:

$$\text{Reduction}_{\text{rel}} = \frac{F_{\text{baseline}} - F_{\text{method}}}{F_{\text{baseline}}} \times 100\%$$

where $F_{\text{baseline}}$ is the baseline failure rate and $F_{\text{method}}$ is the failure rate after the intervention. For contextual embeddings plus BM25, $(5.7 - 2.9)/5.7 = 49.1\%$; after reranking, $(5.7 - 1.9)/5.7 = 66.7\%$ — the 49% reduction before reranking and 67% with reranking reported by Anthropic. Full details and code live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]].

The enrichment bill is small when the alternate approach is re-embedding or re-indexing failures. For a document of $D$ tokens split into $N$ chunks, where each enrichment call re-sends the cached document prefix, the chunk of length $c$ tokens, and a prompt of $r$ tokens, and emits a summary of $s$ tokens, the one-time ingest cost per document is approximately:

$$C_{\text{enrich}} \approx N \left[ p_{\text{in}}\left(\alpha D + c + r\right) + p_{\text{out}} s \right]$$

where:

- $p_{\text{in}}, p_{\text{out}}$ are per-token input and output prices;
- $\alpha$ is the cached-input fraction for the repeated document prefix;
- $D$ is document length in tokens, $c$ is chunk length, $r$ is instruction/prompt tokens, and $s$ is summary output tokens.

With illustrative values $D = 20{,}000$, $N = 50$, $c = 400$, $r = 200$, $s = 80$, $p_{\text{in}} = \$0.5 / 10^6$, $p_{\text{out}} = \$1.5 / 10^6$, and $\alpha = 0.1$, each call bills $0.1 \times 20{,}000 + 400 + 200 = 2{,}600$ input tokens, so $C_{\text{enrich}} \approx 50 \times (2{,}600 \times \$0.5/10^6 + 80 \times \$1.5/10^6) = 50 \times (\$0.0013 + \$0.00012) \approx \$0.071$ per 20,000-token document — a fraction of a cent per chunk, paid once at ingest [2][3].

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

The following complete script implements a recursive, structure-aware chunker with breadcrumbs, atomic table/code blocks, parent links, deterministic contextual headers, and delete-by-document reindexing. It uses only the standard library and asserts its own correctness:

```python
import hashlib
import re

HEADING = re.compile(r"^(#{1,6})\s+(.*)$")

def to_sections(markdown: str) -> list[dict]:
    """Split Markdown into heading-scoped sections with breadcrumbs, ignoring headings in fences."""
    stack, sections, buf, in_fence = [], [], [], False

    def flush():
        text = "\n".join(buf).strip()
        if text:
            sections.append({"breadcrumb": [t for _, t in stack], "text": text})
        buf.clear()

    for line in markdown.splitlines():
        if line.strip().startswith("```"):
            in_fence = not in_fence
            buf.append(line)
            continue
        m = None if in_fence else HEADING.match(line)
        if m:
            flush()
            level, title = len(m.group(1)), m.group(2).strip()
            while stack and stack[-1][0] >= level:
                stack.pop()
            stack.append((level, title))
        else:
            buf.append(line)
    flush()
    return sections

def atomic_blocks(text: str) -> list[str]:
    """Paragraph blocks, keeping fenced code and pipe tables atomic even when long."""
    blocks, cur, in_fence = [], [], False
    for line in text.splitlines():
        if line.strip().startswith("```"):
            in_fence = not in_fence
            cur.append(line)
        elif in_fence or line.strip().startswith("|"):
            cur.append(line)
        elif not line.strip():
            if cur and not any(l.strip().startswith("|") for l in cur):
                blocks.append("\n".join(cur).strip())
                cur = []
            elif not cur:
                continue
            else:
                cur.append(line)
        else:
            if cur and any(l.strip().startswith("|") for l in cur) and not line.strip().startswith("|"):
                blocks.append("\n".join(cur).strip())
                cur = []
            cur.append(line)
    if cur:
        blocks.append("\n".join(cur).strip())
    return [b for b in blocks if b]

def split_prose(block: str, max_words: int) -> list[str]:
    words = block.split()
    if len(words) <= max_words:
        return [block]
    sentences = re.split(r"(?<=[.!?])\s+", block)
    chunks, cur = [], []
    for sent in sentences:
        if len(((" ".join(cur)) + " " + sent).split()) > max_words and cur:
            chunks.append(" ".join(cur))
            cur = []
        cur.append(sent)
    if cur:
        chunks.append(" ".join(cur))
    return chunks

def chunk_section(section: dict, max_words: int = 40) -> list[str]:
    chunks, cur, cur_words = [], [], 0
    def is_atomic(b: str) -> bool:
        return b.lstrip().startswith("```") or b.lstrip().startswith("|")
    for block in atomic_blocks(section["text"]):
        parts = [block] if is_atomic(block) else split_prose(block, max_words)
        for part in parts:
            w = len(part.split())
            if cur and not is_atomic(part) and cur_words + w > max_words:
                chunks.append("\n\n".join(cur))
                cur, cur_words = [], 0
            if is_atomic(part):
                if cur:
                    chunks.append("\n\n".join(cur))
                    cur, cur_words = [], 0
                chunks.append(part)
            else:
                cur.append(part)
                cur_words += w
    if cur:
        chunks.append("\n\n".join(cur))
    return chunks

def contextual_header(doc_title: str, breadcrumb: list[str], scope: str, updated: str) -> str:
    section = " > ".join(breadcrumb) if breadcrumb else "root"
    summary = (f"Context: excerpt from '{doc_title}', section '{section}', "
               f"scope '{scope}', last updated {updated}.")
    return (f"[Document: {doc_title} | Section: {section} | Scope: {scope} | Updated: {updated}]\n"
            f"{summary}\n")

def build_chunks(doc_id: str, title: str, markdown: str, scope: str, updated: str) -> list[dict]:
    out = []
    for s_idx, sec in enumerate(to_sections(markdown)):
        parent_id = f"{doc_id}#p{s_idx}"
        header = contextual_header(title, sec["breadcrumb"], scope, updated)
        for c_idx, text in enumerate(chunk_section(sec)):
            out.append({
                "chunk_id": f"{parent_id}#c{c_idx}",
                "parent_id": parent_id,
                "text": header + text,
                "content_hash": hashlib.sha256(markdown.encode()).hexdigest()[:16],
            })
    return out

def reindex(store: dict, doc_id: str, chunks: list[dict], content_hash: str) -> None:
    if store.get(("hash", doc_id)) == content_hash:
        return
    for key in [k for k in store if k[0] == "chunk" and k[1] == doc_id]:
        del store[key]                       # delete old tail chunks first
    for chunk in chunks:
        store[("chunk", doc_id, chunk["chunk_id"])] = chunk
    store[("hash", doc_id)] = content_hash

SAMPLE = """# 14 — Release Management
## Image Version Promotion and Cutover

> [!warning] Do not promote during peak traffic hours (07:00–09:30 CET).
> Promoting an image version while autoscaling is active can destabilize the service.

| Step | Action | Target Channel |
|---|---|---|
| 1 | Verify replication state | control-plane-api |
| 2 | Promote image to production | release-controller |
| 3 | Restart test fleet nodes | node-agent |

## Cache Warm-up

Run the cache warm-up command and wait fifteen minutes before switching traffic so the standby node finishes synchronizing the previous layer."""

chunks = build_chunks("runbook-14", "Release Management", SAMPLE, "production", "2026-12-24")
for c in chunks:
    first = c["text"].splitlines()
    print(c["chunk_id"], "| parent:", c["parent_id"], "| header:", first[0][:70])

assert all("[Document: Release Management" in c["text"] for c in chunks)
assert all("14 — Release Management" in c["text"] for c in chunks)
table_chunks = [c for c in chunks if "| Step |" in c["text"]]
assert len(table_chunks) == 1
assert table_chunks[0]["text"].count("|") >= 15          # header + 3 rows intact
assert any("Cache Warm-up" in c["text"] and "production" in c["text"] for c in chunks)

store = {}
reindex(store, "runbook-14", chunks, chunks[0]["content_hash"])
before = len(store)
shorter = build_chunks("runbook-14", "Release Management",
                       SAMPLE.split("## Cache Warm-up")[0], "production", "2026-12-24")
reindex(store, "runbook-14", shorter, shorter[0]["content_hash"])
after_chunks = [k for k in store if k[0] == "chunk"]
print("chunks before:", before - 1, "after shrink:", len(after_chunks))
assert len(after_chunks) == len(shorter)                 # no orphan tail chunks remain
print("OK: structure-aware chunker and reindex assertions passed")
```

The script prints each chunk ID with its parent link and contextual header, confirms the Markdown table stayed intact with its header row and all three rows in one chunk, verifies the breadcrumb names the top-level document, and asserts that reindexing a shortened document leaves no orphan tail chunks. A failing implementation splits the pipe table mid-row, embeds chunks without document or section metadata, or fixes only the embedding text while forgetting the BM25 text.

## Key takeaways

- Convert every source format to clean Markdown preserving headings, breadcrumbs, tables, callouts, and code before chunking; fix layout-aware PDF reading order, table reconstruction, and page furniture first [3].
- Fixed-window splitting breaks runbooks; use Markdown/AST structure-aware chunking, with parent-child (small-to-big) when matching size must differ from generation size.
- Token-window chunk count is $\lceil (L - O)/(C - O) \rceil$; production defaults start at 400–700 tokens per chunk, 10–15% overlap for prose, children 200–300, parents 800–1,600.
- Parent-child retrieves small children and deduplicates larger parents by `parent_id`; late chunking encodes the full document once and mean-pools token spans into chunk vectors [4][5].
- Contextual retrieval prepends a deterministic metadata header plus a 50–100 token LLM summary to both the dense embedding input and the BM25 index text [2].
- Anthropic reported Top-20 failure dropping from 5.7% baseline to 2.9% with contextual embeddings plus contextual BM25, and 1.9% after reranking [2].
- Sync jobs must delete all old chunks by document ID before inserting a shortened document's new chunks to prevent orphan ghost data.

## Chapter exam

Pass bar: score at least 6 of 8 questions correctly with notes and AI closed, then update your tracker in [[AI/01_Courses/RAG_Mastery/00_Study_Plan|00 — RAG Mastery study plan]].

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

### Question 7

A PDF page has two columns, a 12-row table appended below the left column, running headers on every page, and a scanned signature page with no text layer. Describe the parsing sequence and the failure that would occur if the table were split into 400-token character windows without repeating its header.

> [!success]- Show solution
> **Answer:** First strip repeated running headers and footers, detect page blocks and columns, and order blocks column by column; detect the table region and reconstruct row-major Markdown cells with an explicit header row; detect the empty text layer on the signature page and route it through OCR or vision captioning. If the table were split by character windows, the second and later chunks would contain bare values with no column headers or row labels, so queries naming a column would miss those rows and the LLM could misread units or targets.
>
> **Why:** PDFs store glyph coordinates rather than semantic blocks, so reading order and table structure must be reconstructed before chunking; repeating headers and breadcrumbs on every table sub-chunk preserves retrievability [3].

### Question 8

Calculate the one-time contextual enrichment cost for a 30,000-token document split into 60 chunks of 350 tokens each, with instruction prompt 150 tokens, summary output 70 tokens, input price \$0.5 per million, output price \$1.5 per million, cached prefix fraction $\alpha = 0.1$, and $s = 70$ summary tokens.

> [!success]- Show solution
> **Answer:** Each call bills $0.1 \times 30{,}000 + 350 + 150 = 3{,}500$ input tokens and 70 output tokens. Cost per chunk $= 3{,}500 \times \$0.5/10^6 + 70 \times \$1.5/10^6 = \$0.00175 + \$0.000105 = \$0.001855$. Total $= 60 \times \$0.001855 \approx \$0.1113$ for the whole document.
>
> **Why:** The document is sent once per chunk but billed at the cached fraction, so the dominant term is $\alpha D$; even at this scale enrichment costs about 11 cents per 30,000-token document and is paid only at ingest [2].

## References

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — Introduces RAG's parametric generator plus non-parametric dense document index that this chapter's ingestion pipeline feeds.

[2] Anthropic (2024). *Contextual Retrieval in AI Systems.* Anthropic Engineering. https://www.anthropic.com/news/contextual-retrieval — Introduces contextual embeddings and contextual BM25 with prepended chunk context and reports Top-20 retrieval failure-rate reductions alongside reranking.

[3] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Engineering guidance on chunking, content extraction, retrieval pipelines, and metadata needed for reliable RAG.

[4] Jacob Devlin, Ming-Wei Chang, Kenton Lee et al. (2018). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805. https://arxiv.org/abs/1810.04805 — Introduces the bidirectional transformer encoder whose contextual token representations underlie modern embedding models and late chunking.

[5] Bowen Peng, Jeffrey Quesnelle, Honglu Fan et al. (2023). *YaRN: Efficient Context Window Extension of Large Language Models.* arXiv:2309.00071. https://arxiv.org/abs/2309.00071 — Presents rotary-position scaling for extending context windows, relevant to long-context encoders required for late chunking of long documents.

**Next chapter:** [[AI/01_Courses/RAG_Mastery/03_Vector_Embeddings_And_Similarity_Search|03 — Vector embeddings and similarity search]] — map enriched chunks into vector space and learn the similarity math, Matryoshka truncation, and HNSW indexing that power dense retrieval.
