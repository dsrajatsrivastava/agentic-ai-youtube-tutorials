# YouTube Master Recording Guide

## Video 1 — System Prompt

- Open `src/system_prompt/prompt_manager.py`, `src/agents/customer_care_agent.py`.
- Demonstrate prompt version trace and `/api/chat`.
- Run `tests/test_huggingface_chat_path.py`.

## Video 2 — RAG

- Open `src/rag/retriever.py` and `src/rag/semantic_retriever.py`.
- Explain lexical and semantic paths.
- Demonstrate a policy retrieval and source attribution.

## Video 3 — Tools and MCP

- Open `src/tools/business_tools.py`, `src/tools/registry.py`, `src/mcp/server.py`, `src/mcp/client.py`.
- Run `tests/test_business_tools.py` and `tests/test_mcp.py`.
- Explain that MCP is a separate protocol demonstration.

## Video 4 — Access Control

- Open `src/security/auth.py`, `src/api/app.py`, `frontend/app.py`.
- Demonstrate customer login and support/admin approval access.

## Video 5 — Guardrails

- Open `src/guardrails/detectors.py` and `src/guardrails/engine.py`.
- Run prompt injection, PII, tool ownership and output tests.

## Video 6 — Cache

- Open `src/cache/ttl_cache.py` and the product-cache branch in `customer_care_agent.py`.
- Demonstrate tenant separation, expiry and hit/miss metrics.

## Video 7 — Router

- Open `src/router/router.py` and `identify_intent`.
- Demonstrate refund, order, unknown and ambiguous routing.

## Video 8 — Observability

- Open `src/observability/__init__.py` and `src/api/app.py`.
- Demonstrate request ID and `agent.chat` span/latency.

Use the same terminology: active, standalone, mocked, unverified and conceptual.
