# Sequence Diagrams

## Normal Customer Question

```mermaid
sequenceDiagram
    participant C as Customer
    participant UI as Streamlit
    participant API as FastAPI
    participant G as Guardrails
    participant LG as LangGraph
    participant LLM as Provider
    participant DB as SQLite
    C->>UI: Enter question
    UI->>API: POST /api/chat bearer
    API->>G: Evaluate input
    G-->>API: allow/redact/block
    API->>LG: Invoke with thread ID
    LG->>G: input_processing
    LG->>LLM: classify/response when provider configured
    LG->>DB: load/persist session
    LG-->>API: response state
    API-->>UI: ChatResponse
```

## RAG Question

```mermaid
sequenceDiagram
    participant LG as LangGraph
    participant R as Retriever
    participant G as RAG Guardrails
    LG->>R: retrieve
    R-->>LG: source chunks
    LG->>G: evaluate chunk instructions
    G-->>LG: allowed chunks
    LG->>LG: build provider response
```

## Order Lookup

```mermaid
sequenceDiagram
    participant LG as LangGraph
    participant R as Registry
    participant B as BusinessTools
    participant DB as SQLite
    LG->>R: track_shipment
    R->>B: typed OrderLookupInput
    B->>DB: order + shipment lookup
    DB-->>B: synthetic record
    B-->>LG: shipment result
```

## Refund and Approval

```mermaid
sequenceDiagram
    participant C as Customer
    participant LG as LangGraph
    participant DB as SQLite
    participant S as Support Agent
    C->>LG: refund request
    LG->>DB: check order/eligibility
    LG->>DB: create pending approval
    DB-->>C: approval ID
    S->>API: approve/reject
    API->>DB: atomic terminal transition
    API->>Mock: simulated execution
```

## Prompt Injection

```mermaid
sequenceDiagram
    participant C as Customer
    participant API as FastAPI
    participant G as InputGuardrails
    C->>API: injection prompt
    API->>G: evaluate
    G-->>API: BLOCK
    API-->>C: 400 without tool/model execution
```
