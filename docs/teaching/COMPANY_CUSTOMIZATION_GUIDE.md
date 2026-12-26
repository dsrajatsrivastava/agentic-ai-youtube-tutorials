# Company Customisation Guide

Replace fictional customer/product/order data under `data/demo/`.

Replace policy documents under `knowledge_base/northstar_commerce/`.

Update `config/demo_company.yaml`; only the actual loaded return-window fallback is currently wired into business logic. Authorization, approval and eligibility boundaries must remain in Python services.

Change Hugging Face model settings in `.env`, but do not commit the token.

Add real MCP tools only after authentication and authorization are designed. Replace synthetic mock executor with an external provider behind an interface.
