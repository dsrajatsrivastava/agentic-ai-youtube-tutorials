# Eight-Layer Source Code Mapping

| Layer | Responsibility | Source folders/files | Main symbols | Tests | Runtime status |
|---|---|---|---|---|---|
| 1 System Prompt | Prompt hierarchy/version/context | `src/system_prompt/prompt_manager.py` | `CURRENT_PROMPT`, `build_prompt`, `build_messages` | `test_huggingface_chat_path.py` | ACTIVE |
| 2 RAG | Lexical/semantic evidence | `src/rag/retriever.py`, `src/rag/semantic_retriever.py`, `src/embeddings/providers.py` | `RagRetriever`, `SemanticRetriever`, `SentenceTransformerProvider` | guardrail/agent tests | Lexical active; semantic weight execution unverified |
| 3 Tools + MCP | Typed tool execution and local protocol demo | `src/tools/`, `src/mcp/` | `ToolRegistry`, `BusinessTools`, `MCPServer`, `NorthstarMCPClient` | `test_mcp.py`, `test_business_tools.py` | Tools active; MCP standalone |
| 4 Access Control | Identity, roles, ownership | `src/security/auth.py`, `src/access_control/principal.py`, `src/api/app.py` | `principal`, `create_access_token`, `owns_resource` | API/security tests | ACTIVE for backend routes |
| 5 Guardrails | Input/RAG/tool/output controls | `src/guardrails/` | `GuardrailsEngine`, detector classes | `test_guardrails.py`, `test_api.py` | ACTIVE deterministic/heuristic controls |
| 6 Cache | Tenant-safe product TTL | `src/cache/ttl_cache.py`, `CustomerCareAgent` product branch | `TTLCache` | `test_cache_router.py` | ACTIVE for product detail |
| 7 Router | Intent/destination selection | `src/router/router.py`, `CustomerCareAgent` | `Router`, `RouteDecision`, `identify_intent` | `test_cache_router.py`, agent tests | ACTIVE deterministic routing |
| 8 Observability | Request span/log/latency | `src/observability/__init__.py`, `src/api/app.py` | `measured_span`, `TraceRecorder` | source-level test limited | BASIC ACTIVE |

Observability and security operate across all layers. MCP and semantic RAG are not interchangeable with primary runtime capabilities; they have separate status.
