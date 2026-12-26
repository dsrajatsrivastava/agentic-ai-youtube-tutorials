# Layer 7 - Router

## A. Introduction

A router selects an execution route from known intents. Route selection is not authorization.

## B. Enterprise Architecture Perspective

Enterprise routing separates intent, RAG, tool, escalation and provider selection. Ambiguous requests require fallback or clarification.

## C. Actual Repository Implementation

`src/router/router.py` provides keyword-based deterministic routing and confidence.

`CustomerCareAgent.classify_intent()` may use Hugging Face structured intent first, then deterministic router/fallback mapping. `identify_intent()` adds route and prompt-version trace entries.

## D. Code-Level Understanding

The router checks unsupported-domain phrases, refund, cancellation, order, complaint, return, knowledge and escalation patterns. Unknown input returns low-confidence unknown.

## E. Basic vs Enterprise

**Starter Pack:** deterministic regex/keyword route.

**Enterprise:** semantic intent classifier, confidence thresholds, A/B routing, model provider routing and routing metrics.

## F. Practical Demonstration

Use refund, cancellation, order, policy and moon-policy inputs. Run `test_cache_router.py`.

## G. Failure and Troubleshooting

Ambiguous text may map to an unsupported route. Route selection does not grant tool permission; guardrails and registry enforce authorization.

## H. Interview Preparation

- Route vs authorization.
- Rule-based vs model-based routing.
- Confidence and fallback.
- Routing evaluation.
- Model provider routing.

## I. YouTube Teaching Instructions

Open `src/router/router.py` and `CustomerCareAgent.identify_intent()`. Explain that routing and tool permissions are separate.

## J. PPT Preparation

Slides: route purpose, rules, LangGraph, confidence, fallback, authorization separation and enterprise extensions.
