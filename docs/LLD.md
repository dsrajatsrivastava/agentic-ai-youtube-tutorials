# Low-Level Design

## 1. Repository Structure

Important source directories are `src/api`, `src/agents`, `src/system_prompt`, `src/rag`, `src/llm`, `src/embeddings`, `src/tools`, `src/mcp`, `src/access_control`, `src/guardrails`, `src/cache`, `src/router`, `src/observability`, `src/services`, `src/security`, `frontend`, `tests`, `scripts`, `data/demo`, `config`, `knowledge_base` and `docs`.

## 2. API

`src/api/app.py` initializes `Store`, `CustomerCareAgent`, `ApprovalExecutor`, and `GuardrailsEngine`. It attaches `X-Request-ID`, adds loopback CORS origins and defines login/chat/customer/order/ticket/session/approval/product routes.

`principal()` reads a bearer JWT or a loopback-only offline demo principal. `/api/chat` runs input guardrails, session ownership checks and the agent. It does not expose raw agent chain-of-thought.

## 3. Pydantic Schemas

`src/models.py` defines `ChatRequest`, `ChatResponse`, `TicketCreate`, `ApprovalDecision`, `LoginRequest`, `LoginResponse` and `ErrorResponse`.

`ChatRequest` forbids extra fields and limits message/session/customer lengths. Ticket priority is an enum-like literal.

## 4. LangGraph

`src/agents/langgraph_workflow.py` builds `StateGraph(AgentState)`. Nodes include:

- `receive_query`
- `input_processing`
- `identify_intent`
- `load_context`
- conditional `retrieve_knowledge`
- `execute_tool`
- `request_human_approval`
- `generate_response`
- `output_validation`
- `persist_conversation`

The graph is compiled once per `CustomerCareAgent` instance and uses `MemorySaver`.

## 5. Agent State

`AgentState` in `src/agents/customer_care_agent.py` includes message, IDs, session, intent, sources, tool result, response, approval/ticket IDs, trace, iteration/tool-call counts, principal role and guardrail decisions.

## 6. Prompt

`src/system_prompt/prompt_manager.py` owns system, developer, context, evidence and user role construction. Its prompt version is `northstar-prompt-v2`.

## 7. LLM

`src/llm/providers.py` implements `MockLLMProvider` and `HuggingFaceProvider`. Structured intent parsing uses JSON decoding plus Pydantic validation. Final response generation uses separate role messages.

Hosted chat does not use native provider tool calling. Tool names/arguments from `LLMResponse` are not executed directly.

## 8. RAG

`RagRetriever` discovers Markdown/text/PDF/DOCX, chunks 900 characters with 120 overlap and uses lexical overlap scoring. `SemanticRetriever` uses Sentence Transformers and ChromaDB. Collection metadata includes model, dimension and a cosine configuration, but live weight/index execution is unverified.

## 9. Business Tools

`src/tools/business_tools.py` performs lookup, shipment, product, eligibility and ticket logic. `src/tools/registry.py` registers and validates tool payloads.

The agent invokes registry tools for shipment, refund/return/cancellation eligibility and ticket creation/status. Guardrail tool validation is invoked before execution.

## 10. Access Control

`src/security/auth.py` provides bcrypt and JWT operations.

`src/access_control/principal.py` defines a typed principal helper, but the primary API currently uses decoded claim dictionaries rather than this helper in every route.

## 11. Guardrails

`src/guardrails/detectors.py` implements input PII/secrets/injection/abuse, RAG injection/URL signals, tool authorization and output PII/secrets/citations.

It is deterministic/heuristic rather than a comprehensive ML moderation framework.

## 12. Cache

`src/cache/ttl_cache.py` maintains bounded in-memory entries keyed by tenant, with expiry and hit/miss metrics. Product detail lookup uses the cache. It does not cache approvals or mutable customer state.

## 13. Router

`src/router/router.py` deterministically returns route and confidence for keywords. `CustomerCareAgent.classify_intent()` may use hosted structured intent first and then router/fallback mapping.

## 14. MCP

`src/mcp/server.py` exposes a real local read-only MCP stdio server. `src/mcp/client.py` exposes list/call operations and `tests/test_mcp.py` verifies an SDK round trip.

Normal chat does not call MCP.

## 15. Persistence

`src/services/store.py` creates and reads SQLite tables for customers, products, orders, shipments, payments, tickets, approvals, sessions, users and audit events.

The session table stores JSON messages/context and a customer ID. Unowned session reuse is denied for mismatched ownership.

## 16. Approval

Approval statuses are `pending`, `approved`, `rejected`, `expired`. Execution statuses are `not_started`, `processing`, `succeeded`, `failed`.

The executor is simulated and stores `SIMULATED — NO REAL MONEY MOVED` in execution metadata.

## 17. Observability

`src/observability/__init__.py` configures an in-memory OTel provider and `measured_span()`. `/api/chat` creates `agent.chat`. No external exporter or percentile aggregator is active.
