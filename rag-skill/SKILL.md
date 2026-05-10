---
name: rag-techniques
description: Use this skill whenever the user wants to build, improve, debug, or learn about Retrieval-Augmented Generation (RAG) systems. Triggers include any mention of 'RAG', 'retrieval augmented generation', 'vector search', 'document retrieval', 'semantic search', 'chunking strategy', 'embedding', 'reranking', 'knowledge base Q&A', 'document Q&A', or requests to build a system that answers questions from a corpus of documents. Also trigger when users ask about improving retrieval quality, reducing hallucinations via grounding, choosing chunk sizes, query expansion, hybrid search, graph RAG, or evaluating RAG pipelines. If the user mentions LangChain or LlamaIndex in the context of retrieval or document-grounded generation, use this skill. Do NOT use for general LLM prompting, fine-tuning, or tasks unrelated to retrieval-augmented workflows.
---

# RAG Techniques

Router for building and improving Retrieval-Augmented Generation systems. This file is the navigation layer — full technique descriptions, code, prompts, and matrices live in [references/](references/) and load only when the user's problem points to them.

## How to use this skill

1. **Identify where the user is** — starting from scratch, optimizing a working pipeline, or debugging a specific failure?
2. **Match the problem** to a row in the [category table](#technique-categories-at-a-glance) or a branch in the [Decision Guide](#decision-guide).
3. **Open the linked reference file** for depth (technique details, code, prompts).
4. **For debugging**, jump straight to the [Diagnostic Flow](#diagnostic-flow).
5. **Always evaluate** before claiming the pipeline works — see [references/evaluation.md](references/evaluation.md).

---

## Technique Categories at a Glance

| Category | When to recommend | Where to read |
|---|---|---|
| Foundational | New to RAG or building from scratch | [techniques.md#foundational](references/techniques.md#foundational) + [reference_implementation.md](references/reference_implementation.md) |
| Query Enhancement | Retrieval returns irrelevant results despite good data | [techniques.md#query-enhancement](references/techniques.md#query-enhancement) + [prompts.md](references/prompts.md) |
| Context Enrichment | Retrieved chunks lack surrounding context or coherence | [techniques.md#context-enrichment](references/techniques.md#context-enrichment) |
| Advanced Retrieval | Need higher precision/recall or multi-modal support | [techniques.md#advanced-retrieval](references/techniques.md#advanced-retrieval) |
| Iterative & Adaptive | Answers are partially correct but need refinement | [techniques.md#iterative--adaptive](references/techniques.md#iterative--adaptive) |
| Advanced Architecture | Complex multi-hop reasoning or large-scale knowledge | [techniques.md#advanced-architectures](references/techniques.md#advanced-architectures) |
| Citation & Grounding | Answers must cite verifiable sources | [citation.md](references/citation.md) |
| Evaluation | Measure and compare pipeline quality | [evaluation.md](references/evaluation.md) |
| Selection (model / DB) | Picking embeddings or vector DB | [selection.md](references/selection.md) |
| Production | Caching, latency, cost, prompt injection | [production.md](references/production.md) |
| Security & Guardrails | Block prompt injection / PII leak / hallucination (OWASP LLM Top 10) | [security.md](references/security.md) |

---

## Decision Guide

When a user describes their problem, route them like this:

1. **"I'm starting from scratch"** → [reference_implementation.md](references/reference_implementation.md) → optimize chunk size ([techniques.md#chunk-size-optimization](references/techniques.md#chunk-size-optimization)) → add fusion retrieval ([techniques.md#fusion-retrieval-hybrid-search](references/techniques.md#fusion-retrieval-hybrid-search)).
2. **"My retrieval returns irrelevant results"** → query rewriting + HyPE ([techniques.md#query-enhancement](references/techniques.md#query-enhancement)) → add reranking ([techniques.md#reranking](references/techniques.md#reranking)) → fusion retrieval.
3. **"The answers are missing context"** → Hierarchical Chunking or Neighbor Expansion ([techniques.md#context-enrichment](references/techniques.md#context-enrichment)) → contextual chunk headers → semantic chunking.
4. **"I need answers with verifiable sources"** → [citation.md](references/citation.md) (stable IDs day one → in-prompt citation → verification), pair with Hierarchical Chunking ([techniques.md#hierarchical-chunking-parent--child](references/techniques.md#hierarchical-chunking-parent--child)).
5. **"Complex multi-hop questions"** → Graph RAG / RAPTOR / Self-RAG / CRAG / Agentic RAG, all in [techniques.md#advanced-architectures](references/techniques.md#advanced-architectures).
6. **"I have images / tables"** → Multi-modal RAG ([techniques.md#multi-modal-rag](references/techniques.md#multi-modal-rag)).
7. **"How do I know if my RAG works?"** → [evaluation.md](references/evaluation.md) — build a 10-item golden set, score Faithfulness + ContextualRelevancy + AnswerRelevancy.
8. **"I want maximum retrieval quality"** → HyPE at index time + Fusion + Reranking + Contextual Compression (all in [techniques.md](references/techniques.md)).
9. **"Which embedding / vector DB should I use?"** → [selection.md](references/selection.md).
10. **"I'm about to ship this"** → [production.md](references/production.md) — caching, incremental indexing, latency, cost, prompt injection.
11. **"I need to make this safe / OWASP-compliant"** → [security.md](references/security.md) — input guardrails (jailbreak, policy, PII) + output guardrails (faithfulness, leak scan, output handling) mapped to the OWASP LLM Top 10. Pair with [citation.md](references/citation.md) for the faithfulness gate and [production.md](references/production.md) for ops concerns.

---

## Common Pitfalls

- **Chunks too large** — dilutes relevance scores. Start small (~500 chars) and grow.
- **No overlap** — sentences cut mid-thought. Use 10-20% overlap.
- **No stable chunk IDs at index time** — citation becomes a re-indexing project.
- **Ignoring metadata** — always attach source, page, section, offsets.
- **No reranking** — initial retrieval is a rough filter; reranking is the precision pass.
- **Stuffing too many chunks into context** — 3-5 highly relevant chunks beat 20 marginally relevant ones.
- **Not evaluating** — measure faithfulness and relevancy. "Looks right" isn't a metric.
- **Treating retrieved text as trusted** — see [production.md](references/production.md) #5.
- **No input/output guardrails** — RAG without input sanitization and output validation is exposed across most of the OWASP LLM Top 10. See [security.md](references/security.md).

---

## Diagnostic Flow

Retrieval / answer quality is bad. Check in this order:

1. **Inspect the actual retrieved chunks before blaming the model.** Print top-5 with scores. If garbage is being retrieved, generation can't fix it.
2. **Chunk size** — try 256 / 512 / 1024 on a representative query. Big swings here are common.
3. **Embedding-corpus mismatch** — using a general-English embedder on heavily domain-specific text (legal, biomed, code)? Switch to a domain model or fine-tune. See [selection.md](references/selection.md).
4. **Query-document phrasing gap** — users ask casually; documents are formal. Add HyPE at index time, or query rewriting / HyDE at query time. See [techniques.md#query-enhancement](references/techniques.md#query-enhancement).
5. **top-k** — too low (good chunks not retrieved) or too high (relevant chunks drowned by noise). Sweep 3 / 5 / 10 / 20.
6. **No reranker** — add a cross-encoder reranker. Often the highest-leverage single addition. See [techniques.md#reranking](references/techniques.md#reranking).
7. **Metadata filters** — accidentally excluding good results? Log how many chunks each filter removes.
8. **Generation, not retrieval** — if `ContextualRelevancy` is high but `Faithfulness` is low, the problem is in the prompt or the model, not retrieval. See [evaluation.md](references/evaluation.md).

---

## References

Loaded on demand when the user's problem requires depth:

- [references/techniques.md](references/techniques.md) — full technique catalog (Foundational → Query Enhancement → Context Enrichment → Advanced Retrieval → Iterative & Adaptive → Advanced Architectures).
- [references/reference_implementation.md](references/reference_implementation.md) — copy-pasteable Simple RAG with stable chunk IDs and inline citation.
- [references/selection.md](references/selection.md) — embedding model + vector DB selection matrices.
- [references/prompts.md](references/prompts.md) — five reusable prompt templates (query rewrite, HyDE, proposition extraction, relevance grading, faithfulness check).
- [references/citation.md](references/citation.md) — citation in four layers (stable IDs → in-prompt → post-hoc linking → verification).
- [references/evaluation.md](references/evaluation.md) — DeepEval golden-set workflow + score interpretation.
- [references/production.md](references/production.md) — embedding cache, incremental indexing, latency budget, cost, prompt injection.
- [references/security.md](references/security.md) — security guardrails mapped to the OWASP Top 10 for LLM Applications: input sanitization (injection, policy, PII) + output validation (faithfulness, leak scan, output handling) + index-layer hardening.
