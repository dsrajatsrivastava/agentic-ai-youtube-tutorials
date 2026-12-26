# Documentation Accuracy Report

## Verified Architecture

- FastAPI chat invokes `CustomerCareAgent.run()` and LangGraph is compiled by `build_workflow()`.
- Hosted Hugging Face chat uses `HuggingFaceProvider.generate_structured()` and `generate_messages()`.
- Offline mock mode is deterministic and does not call Hugging Face.
- Lexical RAG is implemented; semantic RAG exists but live weights were not downloaded in verification.
- MCP has a real local SDK stdio round-trip test.
- Tool registry and guardrail execution are active for selected graph tools.
- Cache is active for public product detail lookup.
- Router is active in intent/routing trace.
- Observability creates an in-memory OTel span; no external collector/exporter is configured.

## Corrected Inaccurate Paths

Canonical prompt path: `src/system_prompt/prompt_manager.py`.

Canonical observability path: `src/observability/__init__.py`.

`src/prompts/prompt_manager.py` and `src/observability.py` do not exist.

## Remaining Unverified Claims

- Live Hugging Face provider success.
- Live Sentence Transformer weight download and Chroma retrieval.
- Docker build/Compose startup.
- External OTel collector/export and dashboards.
- Persistent LangGraph SQLite checkpointing.
- Production identity provider and real payment/refund providers.

## Documentation Test Evidence

Baseline verification: 41 tests passed.

The live provider smoke may return 401 until a valid private HF token is configured.
