# Citation

A RAG system that can't tell the user *where* an answer came from is hard to trust and hard to debug. Citation is built in four layers.

## 1. Stable IDs at index time

Every chunk needs:

```python
{
  "chunk_id": "ab12cd34",       # short, unique, stable across re-indexings of unchanged content
  "doc_id": "annual_report_2024",
  "page": 7,
  "section": "Financial Performance",
  "char_start": 1024,
  "char_end": 1840,
}
```

Without this, no later citation strategy works. **This is the single most important "do it on day one" decision** — retrofitting IDs means re-indexing.

## 2. In-prompt citation

Instruct the LLM to attach `[chunk_id]` markers inline (the [reference_implementation.md](reference_implementation.md) already does this):

```
Answer using ONLY the context below. Cite each claim with [chunk_id].
If the context does not contain the answer, say "I don't know."

Context:
{context}

Question: {question}
```

Format the context so each chunk is prefixed with its ID:

```
[ab12cd34] Revenue in Q3 2024 was $10M, up 15% YoY.
[ef56gh78] Operating margin held steady at 22%.
```

## 3. Post-hoc citation linking

When the model doesn't cite (older models, smaller models, free-form responses), map each output sentence back to retrieved chunks via embedding similarity:

```python
def link_citations(answer: str, chunks: list, threshold: float = 0.6):
    sentences = split_into_sentences(answer)
    sent_emb = embeddings.embed_documents(sentences)
    chunk_emb = embeddings.embed_documents([c.page_content for c in chunks])
    citations = []
    for s, se in zip(sentences, sent_emb):
        scores = [cosine(se, ce) for ce in chunk_emb]
        top = max(range(len(scores)), key=scores.__getitem__)
        if scores[top] >= threshold:
            citations.append((s, chunks[top].metadata["chunk_id"]))
    return citations
```

This is roughly what Perplexity-style UIs do.

## 4. Citation verification (faithfulness gate)

Every cited claim should actually be supported by its cited chunk. This is also the OWASP LLM09 (Misinformation) mitigation — see [security.md §3a](security.md#3a-faithfulness-gate-llm09) for the broader output-guardrail flow.

Reuse the [Faithfulness check prompt](prompts.md#5-faithfulness-check):

```python
def verify_citations(answer_claims: list[tuple[str, str]], chunk_lookup: dict):
    failures = []
    for claim, chunk_id in answer_claims:
        chunk = chunk_lookup[chunk_id]
        result = llm_faithfulness_check(claim, chunk.page_content)  # uses prompt #5
        if not result["supported"]:
            failures.append((claim, chunk_id))
    return failures  # empty list = answer passes the gate
```

If `failures` is non-empty, regenerate (or surface to the user as "low confidence").

## Pairs naturally with Hierarchical Chunking

Cite the small chunk for precision (a sentence-level span the user can verify); show the parent chunk in the UI for readable context. This is the gold-standard RAG UX. See [techniques.md — Hierarchical Chunking](techniques.md#hierarchical-chunking-parent--child).
