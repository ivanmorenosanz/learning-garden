---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Microsoft — OAuth 2.0 authorization code flow (PKCE)"
  - "Microsoft — OAuth 2.0 on-behalf-of flow"
  - "RFC 7636 — PKCE"
  - "RFC 8693 — OAuth 2.0 Token Exchange"
  - "Model Context Protocol — Authorization specification"
  - "OWASP Top 10 for LLM Applications — LLM06:2025 Excessive Agency"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, Roles, and OAuth for AI Apps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
tags:
  - ai
  - ai-engineering
  - course
  - oauth
  - oidc
  - rbac
  - identity
created: 2026-12-22
updated: 2026-12-22
---

# 03 — Identity, Roles, and OAuth

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture|02 — System prompt architecture]] · Next: [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|04 — Caching and routing]]

**In one sentence:** Identity and OAuth make a chatbot safe to connect to real data by proving who the caller is, what they may ask, what the bot may do on their behalf, and how every hop proves it.

## Chapter objective

By the end of this chapter you will be able to:

- Separate the human user, application, and workload identities and explain why the application identity must never substitute for the user's permissions.
- Implement and explain Authorization Code with PKCE for browser or desktop clients.
- Validate a JWT in the backend on every request by checking signature, issuer, audience, lifetime, scopes, tenant, and token type.
- Choose between on-behalf-of token exchange, client credentials, and token exchange standards, and reject token passthrough.
- Design an RBAC plus ABAC model and scope MCP server tokens with least privilege.

## Prerequisites

- Completed [[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture|Chapter 02 — System prompt architecture]].
- Read [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, Roles, and OAuth for AI Apps]] for the complete validation table, code sample, and claims-overflow warning.
- Read [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]] for remote server resource metadata and the confused-deputy defense.
- Basic familiarity with JWT, OAuth 2.0, and role-based access control.

## Guided walkthrough

A company chatbot touches restricted documents and live systems. OAuth and roles turn "the bot can see everything" into "the bot sees and does only what this signed-in user is allowed to see and do." The same pattern appears in enterprise identity platforms, but the AI-specific risk is that model context and tools can silently widen the blast radius.

### Key idea 1 — Three identities that must not be confused

| Identity | Represents | Credential | Used for |
|---|---|---|---|
| **Human user** | The employee in a browser or chat client | Short-lived OIDC access token (JWT) from the identity provider | Deciding which documents, rows, tools, and actions are allowed |
| **Application** | Your chatbot backend | App registration plus certificate or secret, or a managed identity | Calling the model API, vector database, and internal APIs |
| **Workload or service** | MCP servers, indexers, scheduled jobs | Managed identity or client-credentials token | Reading upstream systems with least privilege |

The most common mistake is using the application's identity to read data and then showing any result to every user. That collapses per-user permissions into a single super-user. Every retrieval and tool call must carry the human user's authorization context, or operate explicitly on public data.

### Key idea 2 — Sign-in with Authorization Code and PKCE

For web, desktop, or chat-integrated apps, the standard flow is OIDC on top of OAuth 2.1 with PKCE. PKCE prevents authorization-code interception for public clients. The access token audience is your API, not the downstream database; downstream calls use a different token. Never place access tokens in URL query strings, prompts, or logs.

```mermaid
sequenceDiagram
    participant U as "User Browser"
    participant APP as "Chatbot Frontend"
    participant IDP as "Identity Provider"
    participant API as "Chatbot Backend API"
    participant SVC as "Downstream Service"

    U->>APP: Open chatbot
    APP->>IDP: /authorize with code_challenge and scopes
    IDP->>U: Login, MFA, consent
    IDP-->>APP: authorization_code
    APP->>IDP: /token with code and code_verifier
    IDP-->>APP: access_token plus refresh_token
    APP->>API: Bearer access_token
    API->>API: Validate signature, iss, aud, exp, roles
    API->>SVC: Call with user context (OBO or scoped service token)
    SVC-->>API: Only data this user may see
    API-->>APP: Answer plus citations
```

### Key idea 3 — Validate the token on every request

A JWT is trustworthy only after all checks pass: signature against the provider's JWKS keys with cached key rotation, exact issuer, your API's audience, lifetime with small clock skew, required scope or app role, expected tenant, and token type. Accepting an ID token as an API access token is a classic error; so is checking only the signature.

The complete validation table and a FastAPI-style dependency live in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, Roles, and OAuth for AI Apps]]. If the identity provider returns group claims in object identifiers, large tenants can overflow the group claim; design role checks around app roles or a small set of security groups instead.

> [!question]- Think first: A valid token signed by the right issuer arrives with the audience of a different internal API. Should the backend accept it?
> No. A valid signature is not enough; the audience check prevents token reuse across APIs. Reject with 401 and log the mismatch.

### Key idea 4 — Delegated calls: OBO versus service identity

When the backend calls a downstream API on behalf of the user, choose the pattern by whether that system enforces per-user permissions.

| Pattern | Flow | Use when |
|---|---|---|
| **On-behalf-of (OBO)** | Exchange the user's token for a new token scoped to the downstream API, preserving user identity | Downstream APIs enforce per-user permissions such as row-level security |
| **Client credentials** | Backend authenticates as itself and gets an app-only token | Reading public or shared reference data, background indexing, no user context needed |
| **Token exchange (RFC 8693)** | Standardized exchange with subject token and audience | Multi-service architectures and non-Microsoft identity providers |
| **Direct passthrough** | Forward the user's token unchanged | Never — breaks the audience boundary and enables confused-deputy attacks |

The decision rule is simple: if the downstream system has per-user permissions, the token that reaches it must represent the user. If it is shared reference data, use a least-privilege service identity.

### Key idea 5 — RBAC plus ABAC and MCP scopes

Authentication answers who; authorization answers what. Use role-based access control for capabilities and attribute-based access control for data scope. Enforce the same rule in at least two places: the orchestrator for fast rejection and good user experience, and the data layer for vector filters, SQL row-level security, or MCP server checks.

MCP servers act as OAuth resource servers. They publish protected resource metadata, receive tokens whose audience is the MCP server, validate them, and filter rows using user claims. They use their own least-privilege credential for upstream calls and never forward the client token. Scope design should stay narrow, for example read-only scopes for KPI or documentation tools and write scopes gated behind human confirmation.

Token hygiene closes the chapter: no long-lived secrets in code or images, short access tokens with refresh and revocation, no tokens in logs or prompts, sessions bound to the authenticated user, scheduled credential rotation, and an audit trail of who ran which tool with which arguments.

> [!question]- Think first: A template menu has a role for every question, but no role that can reindex or manage prompts. What risk does that create over time?
> Without an explicit administrative role, teams eventually grant admin credentials broadly or share a single service account, collapsing least privilege. Define narrow administrative roles and audit their use.

## Practical application

Given a sample JWT payload and a role map, implement a middleware that rejects missing tokens, verifies signature and claims, and returns 403 for a viewer attempting an administrative action.

```python
# Pseudocode outline for the check order.
# 1. Require Authorization: Bearer header.
# 2. Verify signature with cached JWKS, then iss, aud, exp, nbf.
# 3. Extract roles and tenant claims.
# 4. Enforce RBAC capability and ABAC tenant filter before retrieval.
```

A correct result validates every claim, rejects a token with the wrong audience, and produces a clear 401 versus 403 distinction in traces. A failing result accepts a signature-only token, reads tokens from query strings, or relies on the prompt for authorization.

## Active recall

**Question 1:** Why is using the application identity for user-scoped reads a severe vulnerability?

> [!info]- Solution
> **Answer:** It lets every user receive any document the application can read, collapsing per-user permissions into a single identity.
>
> **Why:** Authorization must follow the human user through retrieval and tool calls; shared application tokens erase that boundary.

**Question 2:** What checks turn a raw JWT into a trusted identity?

> [!info]- Solution
> **Answer:** Signature verification with cached JWKS, issuer, audience, expiration and not-before, required role or scope, tenant claim, and token type.
>
> **Why:** Each check blocks a specific failure mode such as forgery, cross-tenant access, expired replay, or confusing an ID token with an access token.

**Question 3:** When should a backend use on-behalf-of instead of client credentials?

> [!info]- Solution
> **Answer:** Use OBO when the downstream system enforces per-user permissions; use client credentials only for shared reference data or background work without user context.
>
> **Why:** OBO preserves the user identity inside a token scoped to the downstream API, preventing both privilege escalation and confused-deputy attacks.

**Question 4:** Why must retrieval filters be enforced in the data layer rather than only in the orchestrator?

> [!info]- Solution
> **Answer:** Defense in depth: a filter in the query guarantees unauthorized chunks never reach the model even if a caller bypasses the orchestrator.
>
> **Why:** If only the prompt or only the orchestrator enforces a rule, a bug or alternate route can expose restricted data.

## Further investigation

- Canonical mechanics: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, Roles, and OAuth for AI Apps]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]].
- Retrieval enforcement: [[AI/01_Courses/RAG_Mastery/05_RAG_Evaluation_And_Security|RAG 05 — Evaluation and security]].
- Cross-domain notes: [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/01_Microsoft_Entra_ID|Microsoft Entra ID]], [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC|RBAC]], and [[DevOps/GitHub_Actions/02_Azure_OIDC_Workload_Identity_Federation|Azure OIDC Workload Identity Federation]].

## Technical rigor note

> [!warning] Technical rigor note
> MCP authorization evolved across specification revisions. The original chapter cited the `2025-11-25` authorization revision; the modern protocol baseline is `2026-07-28` and adds mechanisms such as Client ID Metadata Documents. Before implementing, pin your host and server to a specific specification revision and verify current protected-resource metadata and client registration requirements against the live specification. Microsoft group-claim limits have also changed over time; verify the current claim limit and prefer app roles.
