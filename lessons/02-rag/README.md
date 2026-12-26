# Layer 2 - RAG

## A. Introduction

RAG adds retrieved source evidence to model context. It reduces unsupported answers but cannot guarantee truth. The project has a lexical demo implementation and an optional local semantic implementation.

## B. Enterprise Architecture Perspective

Enterprise RAG should include document provenance, permissions, versioning, chunk metadata, retrieval ranking and relevance controls. Retrieved text is untrusted and cannot override system instructions or business rules.

## C. Actual Repository Implementation

- `src/rag/retriever.py`: document discovery, extraction, cleaning, 900-character chunks, 120-character overlap, SHA-256 deduplication and lexical retrieval.
- `src/rag/semantic_retriever.py`: Sentence Transformers plus persistent ChromaDB.
- `src/embeddings/providers.py`: demo/real local embedding providers.
- `src/guardrails/detectors.py`: RAG document injection and URL suspicion indicators.

`CustomerCareAgent.retrieve_knowledge()` retrieves evidence for knowledge/support/unknown intents and filters chunks by RAG guardrails.

## D. Code-Level Understanding

Lexical RAG tokenizes query and chunk text and computes a token-overlap score. The threshold is `0.08` and top-k defaults to 4.

Semantic RAG embeds the query and documents and queries Chroma. A live weight/download execution is not verified in the repository.

## E. Basic Implementation vs Enterprise Implementation

**Starter Pack:** lexical retrieval works offline; semantic retrieval can be selected.

**Enterprise extension:** ingestion jobs, permission-aware metadata, vector re-indexing, calibrated thresholds, hybrid retrieval and retrieval evaluation.

**Customisation:** replace knowledge files and configure the embedding model/threshold.

## F. Practical Demonstration

Question:

```text
What is the return policy?
```

Run Python or API chat, then inspect `sources` and the appended source paths.

## G. Failure and Troubleshooting

No chunks may return an escalation response. Extraction may fail for PDF/DOCX. Semantic mode may fail if weights or collection metadata are incompatible.

## H. Interview Preparation

- Difference between retrieval and generation.
- Difference between lexical and semantic search.
- Why RAG needs metadata and provenance.
- Why similarity does not prove truth.
- How document poisoning is mitigated.

## I. YouTube Teaching Instructions

- Open `src/rag/retriever.py` and `src/rag/semantic_retriever.py`.
- Demonstrate lexical policy retrieval.
- Explain that semantic mode is present but weight-execution unverified.

## J. PPT Preparation

Slides: RAG purpose, ingestion, chunking, embeddings, vector store, retrieval, guardrails, source attribution, enterprise extensions and limitations.
