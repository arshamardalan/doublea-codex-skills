---
name: retrieval
description: Design retrieval and RAG by escalating from simple search or database queries to semantic/vector/hybrid retrieval only when needed, with deliberate chunking, metadata, ranking, citations, and evaluation.
---

# Retrieval

Use this skill when AI or application features need external knowledge, document search, semantic retrieval, RAG, vector search, hybrid search, or ranking.

## Principles

- Prove retrieval is needed before adding RAG.
- Start with the simplest reliable retrieval method.
- Use semantic/vector retrieval only when lexical/structured search is insufficient.
- Retrieval quality depends on corpus quality, chunking, metadata, ranking, and evaluation—not vector storage alone.
- Keep evidence traceable to its source where the product requires factual grounding.
- Avoid indexing sensitive data without explicit need and controls.

## Escalation

`Direct lookup → Structured query → Keyword/full-text search → Semantic retrieval → Hybrid/reranked retrieval`

Escalate only when evaluation shows a simpler level is insufficient.

## Workflow

1. Define the knowledge need, corpus, freshness, permissions, and answer/evidence requirements.
2. Establish a simple retrieval baseline.
3. Define chunking and metadata from document structure and query behavior.
4. Add semantic retrieval only if baseline misses meaningfully relevant content.
5. Add hybrid search/reranking only if measured retrieval quality justifies it.
6. Preserve source identity for citations or traceability when relevant.
7. Evaluate retrieval separately from generation.
8. Review privacy, retention, indexing, and deletion implications.

## References

Load `references/retrieval-evaluation.md` for RAG/retrieval systems.

Follow `references/shared/security-baseline.md`, `references/shared/research-policy.md`, `references/shared/completion-policy.md`, and `references/shared/engineering-principles.md`.

## Completion

Complete when retrieval complexity is justified by measured need, source traceability is appropriate, and retrieval quality is evaluated independently of model eloquence.
