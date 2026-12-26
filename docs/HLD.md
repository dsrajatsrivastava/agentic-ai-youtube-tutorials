# High-Level Design

## 4.1 Executive Summary

The project is a runnable Northstar Commerce customer-support reference application. It combines FastAPI, Streamlit, LangGraph, Hugging Face chat, SQLite, local lexical RAG or optional Sentence Transformer/Chroma RAG, typed tools, guardrails, approval and observability.

An ordinary chatbot is insufficient because it may invent order status or eligibility. The agentic workflow routes known intents into deterministic business tools and creates human approvals for sensitive operations.

The eight-layer framework is an educational organisation. It does not claim that every enterprise system must use exactly these eight independent components.

## 4.2 Business Context

Synthetic data represents customers, products, orders, shipments, payments and tickets. Supported scenarios are customer lookup, order lookup, shipment tracking, product lookup/search, returns/refunds/cancellations, complaint ticket creation, policy questions and human approval.

Refund/cancellation execution is simulated. No real transaction provider is present.

## 4.3 Functional Requirements

The customer UI supports login, chat, customer lookup and order lookup. Support roles can view pending approvals and approve/reject them. The API provides chat, customer, order, ticket, session, approval and product endpoints.

## 4.4 Non-Functional Requirements

| Requirement | Actual implementation | Status |
|---|---|---|
| Security | JWT/bcrypt, RBAC, ownership checks, guardrails | Local demonstration |
| Reliability | Graph bounds, provider retries, SQLite and structured errors | Partial |
| Performance | In-memory cache, lexical retrieval | Basic |
| Privacy | PII redaction before agent/persistence, audit and ownership | Limited classifier scope |
| Maintainability | Pydantic models and modular packages | Implemented |
| Scalability | SQLite/local process | Local only |
| Observability | Structured logging and in-memory OTel spans | Basic |
| Testability | 41-test offline suite | Implemented |

## 4.5 Technology Architecture

- **Python 3.12**: application runtime.
- **FastAPI**: API and Pydantic validation.
- **Streamlit**: local frontend.
- **LangGraph**: customer-chat state graph with in-process `MemorySaver`.
- **Hugging Face**: hosted chat provider through an OpenAI-compatible client.
- **SQLite**: synthetic business state and conversation/approval persistence.
- **Sentence Transformers**: optional local embeddings.
- **ChromaDB**: optional persistent semantic vector store.
- **MCP**: separate local stdio read-only demonstration.
- **OpenTelemetry**: in-process tracer and in-memory export.

Live Hugging Face success, Docker, live semantic weights and external observability are not claimed without execution evidence.

## 4.6 System Context

```mermaid
flowchart LR
    Customer --> UI[Streamlit]
    SupportAgent --> UI
    UI -->|JWT bearer HTTP| API[FastAPI]
    API --> Auth[Access Control]
    API --> Guard[Guardrails]
    API --> Agent[LangGraph Agent]
    Agent --> Prompt[System Prompt]
    Agent --> RAG[RAG]
    Agent --> Router[Router]
    Agent --> Tools[Tools/Registry]
    Agent --> Cache[TTL Cache]
    Agent --> LLM[Hugging Face or Mock]
    Tools --> DB[(SQLite)]
    RAG --> KB[Knowledge Files]
    RAG --> Chroma[(ChromaDB)]
    Agent --> OTel[OpenTelemetry]
    MCPClient[MCP Client Demo] --> MCPServer[MCP Server Demo]
    MCPServer --> DB
```

## 4.7 Container/Component Architecture

The primary runtime is Streamlit -> FastAPI -> LangGraph -> guardrails/router/retrieval/tools -> SQLite. The MCP server/client is not called by normal `/api/chat` execution. Product details are cached by tenant key. Approval decisions remain separate from the mock executor.

## 4.8 End-to-End Data Flow

### Normal question

FastAPI validates identity and input, guardrails evaluate and redact, LangGraph loads context, routes intent, optionally executes tools, generates a response and persists state.

### RAG question

The graph retrieves evidence, RAG guardrails evaluate chunk injection indicators and the response includes sources if output validation permits.

### Order lookup

The graph resolves an order ID, registry executes `track_shipment`, and business code verifies customer ownership.

### Refund/cancellation

Python eligibility logic checks the order/customer/status/payment/window. Eligible requests create pending approvals. No real operation executes before approval.

### Blocked request

Input guardrails can return `BLOCK`; the graph records the decision and generates no normal tool execution path.

## 4.9 Architecture Decisions and Trade-offs

- Deterministic routing and eligibility are preferred for authorization and business integrity.
- Hugging Face provides hosted text generation but tool calling is application-mediated.
- SQLite and in-memory checkpointing suit local education, not distributed production.
- Lexical RAG is intentionally offline; semantic RAG requires model weights.
- Mock approval execution is clear simulation, not real money movement.

## 4.10 Known Limitations

- Live Hugging Face success remains credential-dependent.
- Docker is not verified.
- Semantic weight/Chroma execution remains unverified.
- LangGraph checkpoints use `MemorySaver`, not SQLite checkpoint persistence.
- External trace collection/export is not configured.
- The product licence is a draft requiring owner/legal approval.
