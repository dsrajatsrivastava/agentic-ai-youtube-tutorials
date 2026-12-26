# File-by-File Walkthrough

## Project Setup

### `pyproject.toml`

Defines Python 3.12, runtime dependencies and development dependency group. Ruff and pytest configuration are included.

### `requirements.txt`

Lists FastAPI, OpenAI-compatible client, Pydantic settings, ChromaDB, pypdf, LangGraph, Streamlit, MCP, Sentence Transformers, JWT/bcrypt, OTel and test tooling.

### `.env.example`

Contains safe Hugging Face and application placeholders. No real token is stored.

## API

### `src/api/app.py`

Initializes FastAPI, Store, Agent, Executor and guardrails. `principal()` resolves bearer claims or offline loopback demo principal. `chat()` runs guardrails and invokes `CustomerCareAgent.run()`. It also exposes login, customer, order, ticket, session and approval routes.

### `src/models.py`

Defines transport Pydantic models. `ChatRequest` forbids extra fields.

## Agent

### `src/agents/customer_care_agent.py`

Contains `AgentState`, intent classification, context loading, RAG, registry tool execution, approval, response generation, output validation and persistence. `run()` invokes the compiled graph.

### `src/agents/langgraph_workflow.py`

Compiles StateGraph nodes and conditional routing with `MemorySaver`.

## Prompt

### `src/system_prompt/prompt_manager.py`

Contains canonical system/developer prompts, prompt version and role-separated message construction.

## LLM

### `src/llm/providers.py`

Defines mock and Hugging Face providers. Hugging Face uses OpenAI-compatible chat completions and Pydantic JSON parsing. Tool names/arguments are not native-executed by the current graph.

## RAG and Embeddings

### `src/rag/retriever.py`

Lexical demo retrieval.

### `src/rag/semantic_retriever.py`

Sentence Transformer/Chroma semantic retrieval. Live weight execution is unverified.

### `src/embeddings/providers.py`

Demo and Sentence Transformer embedding providers.

## Tools and MCP

### `src/tools/business_tools.py`

Customer/order/product/eligibility/ticket business operations.

### `src/tools/registry.py`

Typed tool catalogue and Pydantic/permission execution boundary.

### `src/mcp/server.py`

Official local MCP stdio server for read-only synthetic tools.

### `src/mcp/client.py`

Official MCP SDK client list/call demonstration.

## Access and Guardrails

### `src/security/auth.py`

bcrypt/JWT helpers.

### `src/access_control/principal.py`

Typed principal helper; API currently mainly uses claim dictionaries.

### `src/guardrails/models.py`

Detector/result Pydantic schemas.

### `src/guardrails/detectors.py`

Input/RAG/tool/output heuristic and deterministic detectors.

### `src/guardrails/engine.py`

Composes guardrail components.

## Cache and Router

### `src/cache/ttl_cache.py`

Tenant-qualified TTL cache used by product lookup.

### `src/router/router.py`

Deterministic route classifier.

## Observability

### `src/observability/__init__.py`

In-memory OTel provider and `measured_span()`.

## Persistence

### `src/services/store.py`

SQLite schema/seed/sessions/approvals/audit.

### `src/services/execution.py`

Simulated approval executor.

## Frontend

### `frontend/app.py`

Login, chat, customer lookup, order lookup and support approval UI. It attaches bearer token headers.

## Tests

- `tests/test_api.py`: health/chat/auth/API validation.
- `tests/test_agent_workflows.py`: order, refund, unknown and isolation.
- `tests/test_business_tools.py`: eligibility and tool logic.
- `tests/test_guardrails.py`: guardrail detectors.
- `tests/test_mcp.py`: direct tool and real stdio round trip.
- `tests/test_huggingface_chat_path.py`: provider call in normal chat path.
- `tests/test_security_approval.py`: concurrency.
- `tests/test_security_remediation.py`: session isolation.
- `tests/test_release_hygiene.py`: Docker/setup safety.
