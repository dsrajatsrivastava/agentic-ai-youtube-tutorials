# YouTube Recording Guide

## Video 1 - System Prompt

Open `src/system_prompt/prompt_manager.py`, `src/llm/providers.py`, `src/agents/customer_care_agent.py`.

Demonstrate the prompt version trace and explain that prompts do not authorize transactions.

## Video 2 - RAG

Open `src/rag/retriever.py` and `src/rag/semantic_retriever.py`.

Demonstrate policy retrieval and identify that semantic weights are optional/unverified.

## Video 3 - Tools and MCP

Open `src/tools/business_tools.py`, `src/tools/registry.py`, `src/mcp/server.py`, `src/mcp/client.py`.

Run `tests/test_business_tools.py` and `tests/test_mcp.py`.

## Video 4 - Access Control

Open `src/security/auth.py`, `src/api/app.py`, `frontend/app.py`.

Demonstrate login, customer ownership and support approval role.

## Video 5 - Guardrails

Open `src/guardrails/detectors.py`, `src/guardrails/engine.py`.

Run `tests/test_guardrails.py` and prompt-injection API test.

## Video 6 - Cache

Open `src/cache/ttl_cache.py`.

Run `tests/test_cache_router.py`.

## Video 7 - Router

Open `src/router/router.py` and `CustomerCareAgent.identify_intent()`.

Demonstrate supported and unknown routes.

## Video 8 - Observability

Open `src/observability/__init__.py` and `/api/chat`.

Demonstrate request ID and `agent.chat` span while clearly stating external export is not configured.
