# Layer 3 - Tools + MCP

## A. Introduction

Tools connect an agent to typed application operations. MCP adds protocol discovery and transport. The project distinguishes direct Python tools from MCP protocol tools.

## B. Enterprise Architecture Perspective

Enterprise tool systems need schemas, permissions, side-effect classification, timeouts, idempotency and audit trails. MCP servers require authentication and authorization outside the MCP transport.

## C. Actual Repository Implementation

- `src/tools/business_tools.py`: typed lookup/eligibility/ticket methods.
- `src/tools/registry.py`: registered tool names and Pydantic input validation.
- `src/mcp/server.py`: official MCP server with `get_customer`, `get_order`, `search_products`.
- `src/mcp/client.py`: official MCP client/stdio transport.
- `tests/test_mcp.py`: real stdio list/call round-trip test.

Normal chat routing calls `BusinessTools` through `ToolRegistry`. It does not call `NorthstarMCPClient`.

## D. Code-Level Understanding

`execute_tool()` identifies a tool by intent, invokes tool guardrails and calls the registry handler. `ToolRegistry.execute()` validates Pydantic input and ownership. Refund/cancellation eligibility remains Python business logic.

## E. Basic vs Enterprise

**Starter Pack:** in-process registry plus local read-only MCP demo.

**Enterprise:** central discovery, remote MCP authentication, policy engine, idempotency store and provider/audit telemetry.

## F. Practical Demonstration

Run:

```powershell
python -m pytest tests/test_business_tools.py tests/test_mcp.py -q
```

The MCP test lists tools and calls `get_order` with matching/mismatching customer IDs.

## G. Failure and Troubleshooting

Unknown tool names should fail at registry lookup. Invalid payloads fail Pydantic validation. Ownership mismatch must return rejection before handler execution.

## H. Interview Preparation

- Direct tool call vs MCP.
- Why model output cannot be trusted as authorization.
- What idempotency solves.
- How read/write tools differ.
- How MCP server access is secured.

## I. YouTube Teaching Instructions

Open `src/tools/registry.py`, `src/tools/business_tools.py`, `src/mcp/server.py`, `src/mcp/client.py`. Demonstrate registry execution and MCP round trip separately.

## J. PPT Preparation

Slides: tools, registry, Pydantic validation, authorization, MCP protocol, lifecycle, read/write, enterprise extensions and limitations.
