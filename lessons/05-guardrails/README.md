# Layer 5 - Guardrails

## A. Introduction

Guardrails inspect input, retrieved documents, tool calls and output. They provide deterministic, heuristic or optional-model controls. They do not guarantee universal safety.

## B. Enterprise Architecture Perspective

Enterprise guardrail stacks use policy versioning, severity/confidence evidence, redaction, decision logs, adversarial testing and monitored false positives/false negatives.

## C. Actual Repository Implementation

- `src/guardrails/models.py`: structured detector/result schemas.
- `src/guardrails/detectors.py`: input, RAG, tool and output detectors.
- `src/guardrails/engine.py`: composes guardrails.
- `src/api/app.py`: executes input guardrails and passes sanitized text to agent.
- `src/agents/customer_care_agent.py`: executes input/output nodes and RAG/tool guardrail logic.

Implemented detectors include PII, secrets, prompt-injection patterns, abuse terms, RAG injection signals, tool authorization and output PII/secrets/citation formatting.

## D. Code-Level Understanding

Input guardrails return `ALLOW`, `ALLOW_WITH_REDACTION`, or `BLOCK`. PII redacted text is passed to the agent. Tool guardrails compare tool names, roles and ownership. Output guardrails inspect PII/secrets/citations.

## E. Basic vs Enterprise

**Starter Pack:** regex/heuristic controls and Pydantic policy structures.

**Enterprise extension:** local semantic classifiers, formal PII/NER, threat/fraud policy, red-team datasets and audit dashboards.

## F. Practical Demonstration

Run:

```powershell
python -m pytest tests/test_guardrails.py tests/test_api.py -q
```

Prompt-injection requests should block. PII text should be redacted before persistence/model context.

## G. Failure and Troubleshooting

False negatives are possible for novel jailbreak language. False positives are possible for ordinary angry language or generic number patterns. Detector evidence should be used for diagnosis, not universal security certification.

## H. Interview Preparation

- Deterministic vs heuristic guardrails.
- PII vs confidential data.
- Citation validation vs groundedness.
- Prompt injection vs jailbreak.
- False-positive vs false-negative trade-offs.

## I. YouTube Teaching Instructions

Open guardrail models/detectors/engine and `/api/chat`. Demonstrate PII and injection. Run tests.

## J. PPT Preparation

Slides: guardrail categories, detector evidence, API/graph placement, redaction, tool authorization, output validation, limitations and enterprise extensions.
