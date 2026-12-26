# Layer 1 - System Prompt

## A. Introduction

A system prompt defines stable role, task, privacy and uncertainty instructions for a model. It is not an authorization system. Business eligibility and approval decisions must remain in typed application code.

## B. Enterprise Architecture Perspective

Enterprise prompt systems should manage prompt versions, hierarchy, context injection, secrets and model-specific formats. A system prompt should not contain customer policy values that are supposed to be authoritative data.

## C. Actual Repository Implementation

The canonical implementation is `src/system_prompt/prompt_manager.py`.

- `SYSTEM_PROMPT` defines assistant role and prohibits independent eligibility/approval claims.
- `DEVELOPER_PROMPT` requests concise evidence-grounded output.
- `PromptVersion` holds the prompt version.
- `CURRENT_PROMPT` identifies `northstar-prompt-v2`.
- `build_messages()` separates system, developer and user/context/evidence messages.

`src/agents/customer_care_agent.py::identify_intent()` adds `prompt:<version>` to the trace. `generate_response()` calls `generate_messages()` for Hugging Face hosted final rendering.

The old `src/prompts/prompt_manager.py` is absent. There is no separate prompt-management service or prompt test catalog beyond source tests.

## D. Code-Level Understanding

Hosted final responses receive system/developer messages plus the original message, context and retrieved evidence. The system prompt tells the model not to invent eligibility, approval or execution facts.

Hugging Face structured classification separately asks for JSON and validates it through `LLMResponse`.

## E. Basic Implementation vs Enterprise Implementation

**Starter Pack:** one versioned prompt and role-separated messages.

**Enterprise extension:** prompt registry, per-tenant prompts, prompt templates, red-team test suites, model-specific constraints and policy approval.

**Customisation:** replace Northstar system/developer text and legal/policy context. Do not place a refund authorization bypass in a prompt.

## F. Practical Demonstration

Use:

```text
What is the refund policy for order ORD-1002?
```

Observe the trace entry `prompt:northstar-prompt-v2` and ensure the response does not claim that a refund executed.

Test:

```powershell
python -m pytest tests/test_huggingface_chat_path.py -q
```

## G. Failure and Troubleshooting

Malformed model JSON fails structured classification and may fall through to safe routing/error handling. Prompt extraction attempts can be detected by input guardrails but no prompt is guaranteed to prevent extraction.

## H. Interview Preparation

1. **What is the system prompt?** Stable model instruction.
2. **Can prompts authorize actions?** No; authorization must be backend code.
3. **Why separate developer/user/context?** It preserves instruction hierarchy and prevents mixing evidence with instructions.
4. **What happens if JSON is malformed?** Provider response is parsed and Pydantic validation rejects it.
5. **What is prompt versioning?** Traceable prompt identity so responses and tests can be attributed to a template.

## I. YouTube Teaching Instructions

- Title: "System Prompt and Prompt Hierarchy"
- Open `src/system_prompt/prompt_manager.py`, `src/llm/providers.py`, `src/agents/customer_care_agent.py`.
- Demonstrate refund prompt, model response and no-execution guarantee.
- Run `test_huggingface_chat_path.py`.

## J. PPT Preparation

1. System prompt purpose.
2. Instruction hierarchy.
3. Prompt-flow diagram.
4. Actual prompt manager.
5. Code mapping.
6. Agent call sequence.
7. Northstar example.
8. Enterprise prompt governance.
9. Interview answers.
10. Limitations.
