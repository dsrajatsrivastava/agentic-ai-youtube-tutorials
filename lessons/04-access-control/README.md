# Layer 4 - Access Control

## A. Introduction

Access control verifies identity and determines whether the caller may perform an operation. It must be enforced by FastAPI and service boundaries, not hidden Streamlit buttons.

## B. Enterprise Architecture Perspective

Enterprise implementations use an identity provider, signed tokens, RBAC/ABAC, tenant isolation, session ownership and audit trails. Least privilege applies to customer and support operations.

## C. Actual Repository Implementation

- `src/security/auth.py`: bcrypt password verification and JWT encode/decode.
- `src/api/app.py::principal()`: bearer/loopback demo principal.
- `src/api/app.py`: customer ownership checks and support/admin approval role checks.
- `src/access_control/principal.py`: typed principal helper; not the main source of every API authorization decision.
- `src/services/store.py`: session/customer ownership checks.

The seeded local roles are customer, support_agent and administrator. Offline loopback bypass is explicitly isolated.

## D. Code-Level Understanding

Customer routes compare `actor.customer_id` to the requested customer. Order/ticket routes compare customer ownership against stored records. Approval decision routes require support_agent/administrator.

JWT creation includes `sub`, `role`, `iat`, `exp` and `customer_id`. Bearer tokens are required outside the explicit offline loopback demo bypass.

## E. Basic vs Enterprise

**Starter Pack:** local seeded users, JWT and ownership checks.

**Enterprise:** external identity provider, MFA, organization claims, key rotation, central policies and immutable audit.

## F. Practical Demonstration

Login as `customer1001`, `customer1002`, `support`, or `admin` using `demo-password` only in the local demo.

Attempt customer CUST-1001 to read CUST-1002 data. The API should return 403.

## G. Failure and Troubleshooting

Missing bearer token returns 401. Invalid/expired JWT returns 401. Customer ID mismatch returns 403. Support role is required for approval decisions.

## H. Interview Preparation

- Authentication vs authorization.
- Why JWT customer claim matters.
- How IDOR occurs.
- Why frontend hiding is insufficient.
- How session ownership is bound.

## I. YouTube Teaching Instructions

Open `src/security/auth.py`, `src/api/app.py`, `frontend/app.py`. Demonstrate login, customer denial and support approval.

## J. PPT Preparation

Slides: identity, roles, principal, JWT, ownership, IDOR, demo bypass, approval authorization and enterprise identity-provider extension.
