# Technique Catalog

Full descriptions of every RAG technique referenced from [SKILL.md](../SKILL.md). Open this file when the user's problem points to a specific technique.

---

## Foundational

### Simple RAG

The baseline. Use when starting from zero.

**Pipeline:**
1. Load documents (PDF, text, HTML, CSV, etc.).
2. Split into chunks (start with ~500-1000 characters, ~100 char overlap).
3. Embed chunks.
4. Store in a vector database.
5. At query time: embed the query, retrieve top-k similar chunks, pass to the LLM with a prompt.

**Key implementation notes:**
- Use LangChain's `RecursiveCharacterTextSplitter` or LlamaIndex's `SentenceSplitter`.
- **Always attach metadata** (source file, page, section, char offsets) and a stable `chunk_id` — these become your citation IDs later. Skip this and you re-index from scratch when the user asks "where did this come from?"
- Start with top-k=5 and adjust based on answer quality.
- **CSV / tabular data:** convert rows (or row groups) to text representations before embedding — same pipeline otherwise.
- **Validation layer (a.k.a. "Reliable RAG"):** before generation, score each retrieved chunk for relevance with a small LLM call and drop the low-scorers (use the [Relevance grading prompt](prompts.md#4-relevance-grading)). Cheap, and substantially reduces hallucination.

For a copy-pasteable end-to-end implementation, see [reference_implementation.md](reference_implementation.md).

### Chunk Size Optimization

One of the most impactful hyperparameters. Too small = lost context; too large = diluted relevance.

- Test 256 / 512 / 1024 / 2048 characters on representative queries.
- Measure retrieval precision and answer quality at each size.
- Respect the embedding model's token limit (typically 512 or 8192 tokens).
- 10-20% overlap between chunks prevents sentence cuts.

### Proposition Chunking

Instead of splitting by character count, decompose documents into atomic factual propositions.

1. Split into rough chunks.
2. Use the [Proposition extraction prompt](prompts.md#3-proposition-extraction) to break each chunk into self-contained statements.
3. Embed and index the propositions.

**Use when:** documents are dense factual material (research papers, reports, legal text) and queries target specific facts.

---

## Query Enhancement

Use when retrieval is poor despite good source data.

### Query Rewriting

Reformulate the user's query before retrieval — fix spelling, expand abbreviations, make implicit context explicit. See the [Query rewriting prompt](prompts.md#1-query-rewriting).

### Step-back Prompting

Generate a broader version of the query, retrieve high-level context, then answer the specific question with that context in mind.

### Sub-query Decomposition

Break a complex query into simpler sub-queries, retrieve for each, synthesize.

**Example:** "Compare US and EU AI regulation" →
1. "US AI regulation"
2. "EU AI regulation"

### HyPE (Hypothetical Prompt Embedding)

At indexing time, generate hypothetical questions each chunk could answer; embed and store the questions alongside the chunk. At query time, you match query-to-question rather than query-to-document — this closes the semantic gap between how users ask and how documents are written.

**Why over query-time hypothetical generation (HyDE):** HyDE asks the LLM to generate a hypothetical *answer* at query time and embeds that. Same goal, but pays an LLM call per query instead of amortizing the cost at index time. Use HyDE only when you can't re-index. See the [HyDE prompt](prompts.md#2-hyde-document-generation).

(HyPE subsumes the older "Document Augmentation via Question Generation" pattern — same mechanism.)

---

## Context Enrichment

Use when retrieved chunks are relevant but generation suffers from missing context.

### Contextual Chunk Headers

Prepend document-level and section-level context before embedding.

**Example:** Embed `"Document: Annual Report 2024 | Section: Financial Performance | The growth rate was 15% in Q3"` instead of the raw fragment.

### Hierarchical Chunking (Parent / Child)

Distinct from [Hierarchical Indices](#hierarchical-indices) — that one is two-tier *retrieval*; this one is two-tier *chunking*, also called "small-to-big" or "parent document retrieval".

- Index small, precise chunks (a sentence or 128-token window) for matching.
- Each small chunk carries a pointer to its larger parent chunk (paragraph or section).
- At retrieval: match on the small chunks, but return the parent chunks to the LLM.

**Two big wins:**
1. **Context refining** — search precision (small chunks) is decoupled from generation context (parent chunks). You don't have to choose between them.
2. **Citation** — small-chunk IDs give precise spans to cite, while the model still sees enough surrounding text to answer well.

LangChain ships this as `ParentDocumentRetriever`. Pairs naturally with [citation.md](citation.md): cite the small chunk for precision, show the parent in the UI for readable context.

### Neighbor Expansion

Post-retrieval, return adjacent chunks alongside each match so the LLM sees what came before/after the matched span.

- **Symmetric:** retrieve a chunk → also include N chunks before and after.
- **Adaptive (Relevant Segment Extraction):** examine adjacent chunks and dynamically grow segments where neighbors are also relevant.

(Merges the original "Context Window Enhancement" and "Relevant Segment Extraction" — same idea, different sophistication.)

### Semantic Chunking

Split based on semantic boundaries, not character counts.

- Compute sentence-level embeddings.
- Find breakpoints where cosine similarity between consecutive sentences drops below a threshold.

### Contextual Compression

After retrieval, use an LLM to compress/summarize each retrieved chunk down to the parts relevant to the query. Reduces noise in the context window.

---

## Advanced Retrieval

### Fusion Retrieval (Hybrid Search)

Combine keyword search (BM25/TF-IDF) with vector search via Reciprocal Rank Fusion (RRF) or weighted scoring.

**When to use:** Almost always beneficial. Keyword search catches exact terms semantic search misses (acronyms, IDs, code snippets); semantic search catches paraphrase.

```python
keyword_results = bm25_search(query, top_k=20)
vector_results = vector_search(embed(query), top_k=20)
fused = reciprocal_rank_fusion(keyword_results, vector_results)
return fused[:top_k]
```

**Ensemble retrieval** generalizes this: combine N embedding models or retrieval algorithms with the same fusion mechanism. Useful when no single embedder dominates your corpus.

### Reranking

After initial retrieval, apply a more expensive but more accurate scoring model:

- **Cross-encoders** (e.g. `cross-encoder/ms-marco-MiniLM-L-6-v2`, `BAAI/bge-reranker-large`) — re-score query+doc pairs jointly.
- **LLM-based scoring** — ask an LLM to rate relevance.
- **Metadata-enhanced** — factor recency, source authority.

**Reranking is one of the highest-impact additions you can make.** Initial retrieval is a rough filter; reranking is the precision pass.

### Multi-faceted Filtering

- **Metadata filters** — date range, source, author, category.
- **Similarity threshold** — drop results below a minimum score.
- **Diversity (MMR)** — remove near-duplicates.
- **Content filters** — require specific keywords / entities.

### Hierarchical Indices

Two-tier *retrieval* (vs. hierarchical *chunking* above):

1. First-level index: document summaries.
2. Second-level index: detailed chunks.
3. Query hits summaries to find relevant documents, then retrieves chunks from those documents.

### Dartboard Retrieval

Optimizes for both relevance and diversity in a single scoring function. Effective when your corpus is dense (many similar chunks).

### Multi-modal RAG

For images, tables, charts:

- **Captioning approach** — convert non-text to text descriptions, embed alongside text.
- **Vision approach (e.g., ColPali)** — convert all content to images, retrieve and generate with a vision-language model.

---

## Iterative & Adaptive

### Retrieval with Feedback Loops

Collect user feedback on answer quality. Use it to fine-tune embeddings, adjust top-k / thresholds, or re-weight ranking signals.

### Adaptive Retrieval

Classify the incoming query (factual / analytical / comparative / creative) and apply a category-specific retrieval strategy.

---

## Advanced Architectures

### Graph RAG

Combine vector retrieval with knowledge-graph traversal:

1. Extract entities and relationships from documents as triples.
2. Store triples in a graph DB (or a secondary vector collection).
3. At query time, retrieve relevant chunks AND relevant relationships; rerank by relevance and pull passages connected to top relationships.

**Microsoft GraphRAG variant:** also build a hierarchical *community* structure from the graph and generate bottom-up community summaries — community summaries answer high-level queries; detailed chunks answer specific ones.

### RAPTOR (Recursive Abstractive Processing for Tree-Organized Retrieval)

Build a tree of summaries:

1. Cluster similar chunks.
2. Summarize each cluster.
3. Recursively cluster and summarize the summaries.
4. At query time, retrieve from any tree level — match query granularity to summary level.

### Self-RAG

A reflective control loop. At each step the system decides:

1. Should I retrieve, or answer from parametric knowledge?
2. Are the retrieved documents relevant?
3. Is my response supported by them?
4. Is the response useful?

Failures at step 2 or 3 trigger another retrieval round (this absorbs the older "Iterative Retrieval" pattern — same idea, formalized).

### Corrective RAG (CRAG)

Self-RAG plus a fallback:

1. Retrieve and score relevance.
2. **High** → use retrieved docs.
3. **Low** → fall back to web search.
4. **Ambiguous** → combine.
5. Refine retrieved knowledge before generation.

### Agentic RAG

An autonomous agent with planning, tool use (multiple retrievers, web search, code execution), self-reflection, and memory. Use when the question is genuinely multi-step and the steps aren't known in advance.
