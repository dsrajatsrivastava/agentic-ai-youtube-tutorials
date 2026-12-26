# Layer 8 - Observability

## A. Introduction

Observability explains what happened, how long it took and where it failed. The project provides basic local structured logging and OpenTelemetry spans.

## B. Enterprise Architecture Perspective

Enterprise observability needs correlated traces, metrics, error budgets, logs, dashboards, alerts and retention. An isolated span does not prove export or monitoring.

## C. Actual Repository Implementation

`src/observability/__init__.py` configures an OTel `TracerProvider` when SDK packages are available and an in-memory span exporter.

`measured_span("agent.chat", ...)` records correlation ID and latency around the agent call in `/api/chat`.

Request middleware adds `X-Request-ID`. Trace strings are stored in chat response state.

## D. Code-Level Understanding

The API call creates a request ID, the agent call creates a span and both may share correlation context. No user message or secret is explicitly added as a span attribute.

## E. Basic vs Enterprise

**Starter Pack:** request IDs, structured logs, one agent span and in-memory export.

**Enterprise:** node/model/tool/RAG/cache spans, external collector/exporter, metrics, percentiles, dashboards and alerts.

## F. Practical Demonstration

Call `/health` or `/api/chat` and inspect response headers/logs. Run 20–100 chat requests and calculate real latency externally if needed.

## G. Failure and Troubleshooting

Missing SDK packages or exporter configuration means spans may not be visible. OTel availability must not be inferred from a span context alone.

## H. Interview Preparation

- Logs vs traces vs metrics.
- Span vs trace.
- Correlation IDs.
- p50/p95/p99.
- Sensitive-data redaction.

## I. YouTube Teaching Instructions

Open `src/observability/__init__.py` and `/api/chat`. Demonstrate request ID and agent span latency.

## J. PPT Preparation

Slides: telemetry types, correlation, request span, latency, export gap, metrics, privacy and enterprise monitoring.
