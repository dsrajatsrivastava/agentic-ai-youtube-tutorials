# Source Code Inventory

## Purpose

This inventory distinguishes source code that is active in customer chat, source code that is implemented but not connected to the main runtime, and standalone demonstrations. It is based on the repository at the time of documentation.

## Status Definitions

- **ACTIVE RUNTIME IMPLEMENTATION**: initialized or called by `/api/chat`, startup, or another active application path.
- **IMPLEMENTED BUT NOT CONNECTED**: executable implementation exists but the main request path does not call it.
- **STANDALONE DEMONSTRATION**: runnable separately or tested separately, but not a primary application dependency.
- **MOCK / SIMULATED IMPLEMENTATION**: intentionally replaces an unavailable external operation.
- **DOCUMENTATION OR CONFIGURATION ONLY**: no application execution is assumed.
- **NOT IMPLEMENTED**: absent or unavailable.

## Core Runtime

| File | Layer | Purpose | Main symbols | Inputs | Outputs | Callers | Dependencies | Runtime status | Tests |
|---|---|---|---|---|---|---|---|---|---|
| `src/api/app.py` | API / Access / all eight | FastAPI composition, authentication dependency, routes, chat orchestration entry, guardrail execution | `app`, `principal`, `health`, `login`, `chat`, `get_customer`, `get_order`, `get_ticket`, `create_ticket`, `get_session`, `get_approvals`, `decide_approval` | HTTP headers, Pydantic models | JSON, HTTP status, request ID | Streamlit and external API callers | Store, Agent, Guardrails, OTel span | ACTIVE RUNTIME | `test_api.py`, `test_security_remediation.py` |
| `src/models.py` | API validation | Request/response schemas | `ChatRequest`, `ChatResponse`, `TicketCreate`, `ApprovalDecision`, `LoginRequest`, `LoginResponse` | JSON payloads | Validated objects | FastAPI routes | Pydantic | ACTIVE RUNTIME | `test_api.py` |
| `src/config.py` | Configuration | Environment and data path settings | `Settings`, `settings` | `.env`, environment variables | Typed settings | API, agent, store, retriever | Pydantic Settings | ACTIVE RUNTIME | provider/config tests |
| `src/company_config.py` | Config/Business | Typed fictional company policy loader | `PolicyConfig`, `CompanyConfig`, `load_company_config` | `config/demo_company.yaml` | Typed company configuration | `BusinessTools` | PyYAML, Pydantic | PARTIALLY ACTIVE: loaded; only fallback return window is substantially used | `test_company_config_validator.py` |
| `frontend/app.py` | Presentation | Streamlit customer/support UI and bearer login | module-level page and UI functions | User form/chat input, API responses | HTTP calls and rendered widgets | Learner/browser | `requests`, FastAPI | ACTIVE RUNTIME | No dedicated frontend test suite |

## System Prompt

| File | Purpose | Main symbols | Runtime status | Tests |
|---|---|---|---|---|
| `src/system_prompt/prompt_manager.py` | Canonical system/developer/user prompt construction | `SYSTEM_PROMPT`, `DEVELOPER_PROMPT`, `PromptVersion`, `CURRENT_PROMPT`, `build_prompt`, `build_messages` | ACTIVE RUNTIME | `test_huggingface_chat_path.py` |
| `src/prompts/` | Former duplicate package | None in final repository | NOT IMPLEMENTED/ABSENT | No references should remain |

## RAG

| File | Purpose | Main symbols | Runtime status | Tests |
|---|---|---|---|---|
| `src/rag/retriever.py` | Lexical demo retrieval | `Chunk`, `RagRetriever`, `_extract_text`, `_chunk`, `ingest`, `retrieve` | ACTIVE in demo/lexical mode | RAG guardrail and agent tests |
| `src/rag/semantic_retriever.py` | Sentence Transformer + persistent Chroma semantic retrieval | `SemanticRetriever`, `ingest`, `retrieve` | IMPLEMENTED BUT WEIGHT/CHROMA EXECUTION NOT VERIFIED | No live weight test |
| `src/embeddings/providers.py` | Demo/real embedding providers | `DemoEmbeddingProvider`, `SentenceTransformerProvider` | Demo provider active; Sentence Transformer implementation not weight-verified | `test_providers_security.py` |
| `scripts/ingest_knowledge.py` | One-shot knowledge ingestion report | script entry point | IMPLEMENTED/UTILITY | Manual/extracted validation |

## Tools and MCP

| File | Purpose | Main symbols | Runtime status | Tests |
|---|---|---|---|---|
| `src/tools/business_tools.py` | Typed synthetic business operations | `BusinessTools`, typed Pydantic inputs | ACTIVE through registry | `test_business_tools.py`, `test_agent_workflows.py` |
| `src/tools/registry.py` | Registered tool catalogue and execution boundary | `RegisteredTool`, `ToolRegistry`, `create_tool_registry` | ACTIVE for selected graph tools | `test_providers_security.py`, tool guardrail tests |
| `src/mcp/server.py` | Official MCP stdio server exposing read-only synthetic tools | `MCPServer`, `get_customer`, `get_order`, `search_products` | STANDALONE DEMONSTRATION | `test_mcp.py` |
| `src/mcp/client.py` | Official MCP SDK client | `NorthstarMCPClient`, `list_tools`, `call_tool` | STANDALONE DEMONSTRATION | `test_mcp.py` real round trip |

## Access Control

| File | Purpose | Main symbols | Runtime status | Tests |
|---|---|---|---|---|
| `src/security/auth.py` | Password hashing, JWT creation/decode | `hash_password`, `verify_password`, `create_access_token`, `decode_access_token` | ACTIVE | `test_providers_security.py`, API security tests |
| `src/access_control/principal.py` | Typed principal/ownership helper | `Principal`, `owns_resource` | IMPLEMENTED BUT NOT FULLY CONNECTED; API primarily uses dict claims | No dedicated runtime test |

## Guardrails

| File | Purpose | Runtime status | Tests |
|---|---|---|---|
| `src/guardrails/models.py` | Structured detector/result Pydantic types | ACTIVE | `test_guardrails.py` |
| `src/guardrails/detectors.py` | Input, RAG, tool and output detectors | ACTIVE INPUT/RAG/TOOL/OUTPUT at runtime boundaries | `test_guardrails.py` |
| `src/guardrails/engine.py` | Guardrail composition | ACTIVE | `test_guardrails.py` |

## Cache

| File | Purpose | Runtime status | Tests |
|---|---|---|---|
| `src/cache/ttl_cache.py` | Tenant-qualified in-memory TTL | ACTIVE for public product cache in agent; not used for orders/sessions/approvals | `test_cache_router.py` |

## Router

| File | Purpose | Runtime status | Tests |
|---|---|---|---|
| `src/router/router.py` | Deterministic route classification | ACTIVE through `CustomerCareAgent.classify_intent()` and routing trace | `test_cache_router.py` |

## Observability

| File | Purpose | Runtime status | Tests |
|---|---|---|---|
| `src/observability/__init__.py` | OTel provider, in-memory span exporter and measured-span helper | IMPLEMENTED; API agent span active; no external exporter | measured by source; no dedicated exporter assertion |

## Memory and Persistence

| File | Purpose | Runtime status | Tests |
|---|---|---|---|
| `src/services/store.py` | SQLite schema, seed, user/session/approval/ticket/order data | ACTIVE | workflow/API/security tests |
| `src/services/execution.py` | Simulated approval executor | ACTIVE / MOCKED | approval tests |
| `src/agents/langgraph_workflow.py` | Compiled LangGraph nodes/checkpointer | ACTIVE graph; MemorySaver in-process | workflow/API tests |

## LLM and Agents

| File | Purpose | Runtime status | Tests |
|---|---|---|---|
| `src/llm/providers.py` | Mock and Hugging Face providers | Mock ACTIVE; Hugging Face calls active but live success unverified | provider/chat path tests |
| `src/agents/customer_care_agent.py` | Agent state, LangGraph nodes, tools, response and persistence | ACTIVE | workflow/HF tests |

## Scripts and Configuration

| File | Purpose | Runtime status | Tests |
|---|---|---|---|
| `scripts/generate_demo_data.py` | Deterministic synthetic data generator | Utility | `test_dataset.py` |
| `scripts/validate_demo_data.py` | Referential/integrity validator | Utility | `test_dataset.py` |
| `scripts/reset_demo_data.py` | Explicit demo reset | Utility; requires confirmation | No dedicated test |
| `scripts/build_release.py` | Manifested secret-safe ZIP builder | Active release utility | Release inspection externally |
| `scripts/setup_windows.ps1` | Python environment setup | Utility | `test_release_hygiene.py` source test |
| `scripts/start_hosted_demo.ps1` | Hosted demo process startup | Utility | source hygiene test |
| `scripts/start_offline_demo.ps1` | Offline demo startup | Utility | source hygiene test |
| `scripts/stop_demo.ps1` | Managed PID stop | Utility | source hygiene test |
| `scripts/test_hf_connection.ps1/.py` | Live provider smoke | MANUAL/BLOCKED if token unavailable | provider unit tests |
| `.env.example` | Safe configuration template | Configuration only | secret preflight |
| `config/demo_company.yaml` | Fictional company policy configuration | Loaded by `BusinessTools`, but several fields are informational/not wired | `test_company_config_validator.py` |
