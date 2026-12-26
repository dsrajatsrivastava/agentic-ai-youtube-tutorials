# Interview Question Bank

## System Prompt

**Q:** What is a system prompt?

**A:** Stable model instructions. It does not authorize actions; backend code and access control do.

**Q:** How is prompt versioning handled?

**A:** `CURRENT_PROMPT.version` is added to the trace. It is `northstar-prompt-v2`.

## RAG

**Q:** What is lexical RAG?

**A:** It uses token overlap instead of embeddings. The project implements 900-character chunks with 120-character overlap.

**Q:** What is semantic RAG?

**A:** Embeddings plus vector search. The project includes Sentence Transformers/Chroma code but live weight execution is unverified.

## Tools and MCP

**Q:** Is model native tool calling implemented?

**A:** No. The Hugging Face provider generates structured intent/text, while Python routing dispatches registered tools.

**Q:** How does MCP work here?

**A:** It is a separate local stdio read-only demonstration with real SDK client/server round-trip tests.

## Access Control

**Q:** How are customer sessions isolated?

**A:** Customer IDs are stored in sessions and checked against bearer claims and customer resource ownership.

**Q:** Why are frontend controls insufficient?

**A:** They can be bypassed; FastAPI enforces roles and ownership.

## Guardrails

**Q:** What is a guardrail?

**A:** A pre/post control that may allow, redact or block input/output/tool actions.

**Q:** What is the limitation?

**A:** Implemented detectors are regex/heuristic and do not guarantee complete moderation or hallucination prevention.

## Cache

**Q:** Why tenant-qualify cache keys?

**A:** It prevents customer information from crossing identity boundaries.

**Q:** What is cached?

**A:** Public product detail results, not approvals or transactions.

## Router

**Q:** What routes exist?

**A:** Knowledge, order, refund, cancellation, complaint, return, escalation and unknown.

**Q:** Does route selection authorize a tool?

**A:** No. Tool guardrails and registry validate role/ownership separately.

## Observability

**Q:** What is implemented?

**A:** Request IDs and an in-process OTel `agent.chat` span with latency and correlation ID.

**Q:** Is this production monitoring?

**A:** No. External exporter, percentiles and alerting are not configured.
