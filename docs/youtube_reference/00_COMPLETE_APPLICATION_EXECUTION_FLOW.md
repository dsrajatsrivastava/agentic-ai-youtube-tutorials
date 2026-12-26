# Complete Application Execution Flow

## API Entry

`frontend/app.py` sends JSON to `POST /api/chat`. `src/api/app.py::chat()` is the HTTP entry point. It verifies the FastAPI principal and customer ownership, evaluates input guardrails, and invokes `CustomerCareAgent.run()`.

## Normal Question

The request enters the LangGraph graph. `input_processing` applies PII, injection and rate guards. `identify_intent` uses Hugging Face structured classification when configured or deterministic routing in mock mode. `load_context` retrieves session state from SQLite.

For a normal knowledge request, `retrieve_knowledge` loads RAG evidence. `execute_tool` may call a registered tool. `generate_response` creates a provider-aware response or deterministic fallback. `output_validation` applies output guardrails. `persist_conversation` stores the latest conversation state.

## RAG Question

Lexical mode uses `RagRetriever.retrieve()`. Semantic mode uses `SentenceTransformerProvider` and `SemanticRetriever`. Retrieved chunks pass through RAG document guardrails. Source paths are attached to the response.

## Order Lookup

The tool registry executes `track_shipment` when routed to an order query. `BusinessTools.lookup_order()` verifies the order/customer pair. `Store.get_shipment()` returns the synthetic shipment record.

## Refund

`check_refund_eligibility` verifies customer ownership, order payment status, delivered status and return window. It never executes money movement. If eligible, `request_human_approval` creates a pending approval.

## Cancellation

`check_cancellation_eligibility` verifies customer ownership and `cancellation_eligible` plus `processing` status. A pending cancellation approval is created; no cancellation occurs before a support/admin decision.

## Prompt Injection

Input guardrails detect known instruction override patterns. A BLOCK response is returned before the model or tool is called.

## PII

Input guardrails compute redacted text and the API passes the redacted text to the agent. The original PII should not be sent to the model or stored when redaction is applicable.

## Unauthorized Access

Customer principals must match `customer_id` for customer, order, ticket and session operations. Support/admin roles have wider support capabilities.

## Cache Hit

Public product details can be read from `TTLCache` by tenant and product ID. Customer-specific or mutation results are not cached.

## Cache Miss

On a miss, `BusinessTools.get_product_details()` reads SQLite, then writes the result to the TTL cache.

## Tool Error

Tool errors set a structured tool result/error state. The graph continues to response/error handling rather than retrying unlimited times.

## Model Timeout

Hugging Face provider calls use timeout/retry settings. A provider exception is converted to a clear customer-facing fallback response and trace entry.

## Output Validation Failure

Output guardrails can redact PII or block secret/fabricated-citation results. The response is replaced with a safe fallback or redacted text.
