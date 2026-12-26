# Project Master Explanation

## Chapter 1 — What Is Being Built

The project is an educational Northstar Commerce customer-support agent. It demonstrates that reliable AI support needs more than an LLM: it needs access control, RAG, business tools, guardrails, routing, memory, approval, caching and observability.

Synthetic customers, orders and products are authoritative demo records. The Hugging Face provider can generate text only for hosted mode. Mock provider responses are clearly deterministic demonstrations.

## Chapter 2 — Architecture

FastAPI receives HTTP requests and authenticates principals. It evaluates input guardrails and invokes a LangGraph graph.

LangGraph loads session context, identifies intent, retrieves knowledge, executes registered tools and routes sensitive operations to approval. It persists conversation state and runs output validation.

SQLite stores synthetic domain data and sessions. Chroma is an optional semantic vector store. MCP is a separate stdio protocol demonstration.

## Chapter 3 — End-to-End Runtime

For `Where is order ORD-1001?`, the API validates the bearer principal and chat payload. Input guardrails evaluate PII/injection/abuse. The graph loads the customer/session context and routes order lookup. `ToolRegistry` validates `track_shipment`, `BusinessTools` verifies ownership and SQLite returns the shipment. The response is output-validated and persisted.

For `I want a refund for ORD-1002`, the graph executes refund eligibility. It creates a pending approval when eligible. No mock refund/cancellation provider result exists before human approval.

## Chapter 4 — Guardrails

Input guardrails detect PII, credential patterns, prompt injection and narrow abuse patterns. RAG guardrails detect malicious instructions/URLs. Tool guardrails compare tool names, role and ownership. Output guardrails inspect PII, secrets and citation formatting.

These are deterministic/heuristic controls, not universal safety guarantees.

## Chapter 5 — Prompt Engineering

`src/system_prompt/prompt_manager.py` owns prompt version `northstar-prompt-v2`. It constructs separate system/developer/user/context/evidence messages. Hosted intent and response calls use the provider abstraction.

Prompts do not authorize actions or determine refund eligibility.

## Chapter 6 — RAG

Demo RAG uses lexical overlap. Semantic RAG uses Sentence Transformers and ChromaDB. Live semantic model execution is not verified. RAG chunks carry source and category metadata.

## Chapter 7 — LangGraph

LangGraph nodes include receive, input, intent, context, retrieval, tool, approval, response, output validation and persistence. The graph checkpointer is in-memory.

## Chapter 8 — Tools

The registry is the runtime tool boundary. Tools validate Pydantic payloads and apply service logic. The model does not directly execute arbitrary code or SQL.

## Chapter 9 — Observability

The API adds request IDs and an `agent.chat` span. OTel SDK/provider setup is local and in-process. No external exporter or percentile monitor is configured.

## Chapter 10 — Evaluation

The 41-test suite covers agent flow, API, tools, guardrails, cache/router, provider mocks, MCP, security and dataset integrity. Live Hugging Face and Docker remain blocked in the verification environment.

## Chapter 11 — Security and Privacy

JWT/bcrypt and customer ownership are implemented. PII text is redacted before the agent path. The demo bypass is loopback-only. Production identity, secret vaulting, TLS and RBAC administration remain required.

## Chapter 12 — Testing and Production Readiness

Unit and integration tests run offline. Live provider, Docker and semantic weight tests are separate. The project is educational, not production-certified.

## Chapter 13 — Synthetic vs Replaceable

Synthetic: customers, products, orders, payments, policies and names.

Reusable: FastAPI, LangGraph, tool registry, guardrails, local RAG, cache and observability patterns.

Replace: real identity provider, commerce/payments provider, distributed database/checkpointer, external trace collector and production policy tuning.
