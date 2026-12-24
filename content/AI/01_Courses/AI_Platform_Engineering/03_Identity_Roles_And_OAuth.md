---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Chip Huyen (2025), AI Engineering: Building Applications with Foundation Models, Ch. 10"
  - "RFC 6749 — The OAuth 2.0 Authorization Framework"
  - "RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients (PKCE)"
  - "RFC 8693 — OAuth 2.0 Token Exchange"
  - "RFC 7519 — JSON Web Token (JWT)"
  - "OWASP Top 10 for LLM Applications (2025) — LLM06 Excessive Agency"
  - "Model Context Protocol — Authorization specification"
  - "Microsoft — OAuth 2.0 authorization code flow and on-behalf-of flow"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering|AI Platform Engineering]]"
  - "[[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00 — Study plan]]"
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
updated: 2026-12-24
---

# 03 — Identity, roles, and OAuth

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Theme: [[AI/01_Courses/AI_Platform_Engineering/AI_Platform_Engineering#Theme 2 — Secure, cheap, and observable operations|Theme 2 — Secure, cheap, and observable operations]] · Prev: [[AI/01_Courses/AI_Platform_Engineering/02_System_Prompt_Architecture|02 — System prompt architecture]] · Next: [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|04 — Caching and routing]]

> [!abstract] Abstract
> Connecting a model application to real data and tools turns authentication and authorization into the primary security boundary, because a single shared application credential silently collapses per-user permissions into a super-user [1]. OAuth 2.0 with Authorization Code and Proof Key for Code Exchange (PKCE) binds a public client's authorization code to a one-time verifier [2][3], and JSON Web Token validation checks signature, issuer, audience, lifetime, scope, tenant, and token type on every request [4]. Delegated downstream calls require either an on-behalf-of exchange that preserves user identity or a least-privilege service identity, while token exchange standardizes cross-domain delegation [5] and the MCP authorization model treats each tool server as an OAuth resource server. This chapter covers the three identities, PKCE flow, JWT validation, delegated-token patterns, RBAC plus ABAC scoping, and token hygiene, grounded in the excessive-agency risk of tool-using applications [6].

**In one sentence:** Identity and OAuth make a chatbot safe to connect to real data by proving who the caller is, what they may ask, what the bot may do on their behalf, and how every hop proves it.

**If you remember only one thing:** Authorization must follow the human user through every retrieval, tool call, and downstream hop — never let one shared application identity read everything on everyone's behalf.

> [!info] New to AI application identity?
> Think of a hotel keycard. Your ID at the front desk proves who you are (authentication), the keycard's chip is programmed with only the rooms you paid for (authorization scope), and the cleaner uses a master card only for cleaning (workload identity). A chatbot that borrows the master card to answer your request is the classic vulnerability: every guest could then open every room.

## 1. Three identities that must not be confused

A company chatbot touches restricted documents and live systems. OAuth and roles turn "the bot can see everything" into "the bot sees and does only what this signed-in user is allowed to see and do." The same pattern appears in enterprise identity platforms, but the AI-specific risk is that model context and tools can silently widen the blast radius.

| Identity | Represents | Credential | Used for |
| --- | --- | --- | --- |
| **Human user** | The employee in a browser or chat client | Short-lived OIDC access token (JWT) from the identity provider | Deciding which documents, rows, tools, and actions are allowed |
| **Application** | Your chatbot backend | App registration plus certificate or secret, or a managed identity | Calling the model API, vector database, and internal APIs |
| **Workload or service** | MCP servers, indexers, scheduled jobs | Managed identity or client-credentials token | Reading upstream systems with least privilege |

*Table 1: The three identities of an AI platform and the credentials each uses.*

The most common mistake is using the application's identity to read data and then showing any result to every user. That collapses per-user permissions into a single super-user. Every retrieval and tool call must carry the human user's authorization context, or operate explicitly on public data.

```mermaid
flowchart TD
    U["Human user: OIDC access token"] --> APP["Chatbot backend: validates user JWT"]
    APP --> RET["Retrieval with user ACL filter"]
    APP --> TOOL["Tool call: OBO or scoped service token"]
    APP --> MODEL["Model API: application identity"]
    RET --> DATA[("Documents filtered to user scope")]
    TOOL --> SVC["Downstream API: enforces per-user or shared policy"]
    MODEL --> APP
```

*Figure 1: Identity separation in an AI platform. User tokens authorize data and actions; the application identity is used only for platform dependencies such as model and vector-store calls [1].*

> [!question]- Think first: A team stores one service-account token in the backend and uses it to query the HR database for every chat user. What is the authorization failure, and what is the minimal fix?
> **Solution:** The service account turns every request into a super-user read, violating per-user least privilege. The minimal fix is to pass the signed-in user's validated token through an on-behalf-of exchange (or row-level security filter keyed to user claims) so the database sees the caller's identity.

## 2. Sign-in with Authorization Code and PKCE

For web, desktop, or chat-integrated apps, the standard flow is OIDC on top of OAuth 2.1 with PKCE [2][3]. PKCE prevents authorization-code interception for public clients: the client generates a random `code_verifier`, sends its SHA-256 hash `code_challenge` in the authorization request, and reveals the verifier only at the token endpoint.

```text
code_verifier  = random 43-128 character URL-safe string
code_challenge = BASE64URL( SHA256( ASCII(code_verifier) ) )
```

Symbol legend: `code_verifier` is the high-entropy secret held by the client for one login transaction, `code_challenge` is the hashed value bound to the authorization code, and `BASE64URL` is unpadded URL-safe base64 encoding per RFC 7636 [3].

The access token audience is your API, not the downstream database; downstream calls use a different token. Never place access tokens in URL query strings, prompts, or logs.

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

*Figure 2: Authorization Code with PKCE for a public chat client, followed by backend token validation and a delegated downstream call [2][3].*

> [!question]- Think first: Why does PKCE protect a browser or desktop chat client that cannot keep a client secret confidential?
> **Solution:** Even if an attacker intercepts the authorization code, they do not have the one-time `code_verifier` whose hash was bound to the request, so the token exchange fails. PKCE replaces a static secret with a per-login proof bound to the exact authorization request.

## 3. Validate the token on every request

A JWT is trustworthy only after all checks pass: signature against the provider's JWKS keys with cached key rotation, exact issuer, your API's audience, lifetime with small clock skew, required scope or app role, expected tenant, and token type [4]. Accepting an ID token as an API access token is a classic error; so is checking only the signature.

| Claim or check | Attack or bug it blocks | Failure mode if skipped |
| --- | --- | --- |
| Signature via JWKS | Forged or tampered token | Impersonation of any user |
| `iss` exact match | Token from another tenant or issuer | Cross-realm trust confusion |
| `aud` equals your API | Reuse of token minted for another service | Confused deputy across APIs |
| `exp` and `nbf` with skew | Expired-token replay | Indefinite access after expiry |
| `scp` / `roles` | Missing capability | Privilege misuse or broken authorization |
| `tid` / tenant claim | Cross-tenant data leak | Confidentiality breach |
| Token type (`typ` / `idtyp`) | ID token replayed as access token | Authentication bypass |
| `jti` / `nonce` where applicable | Replay within lifetime | Duplicate or replayed side effect |

*Table 2: Mandatory JWT validation checks and the concrete failure each one prevents [4].*

The complete validation table and a FastAPI-style dependency live in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Identity_Roles_And_OAuth_For_AI_Apps|Identity, Roles, and OAuth for AI Apps]]. If the identity provider returns group claims in object identifiers, large tenants can overflow the group claim; design role checks around app roles or a small set of security groups instead.

```python
# Pseudocode FastAPI-style dependency skeleton
def require_user(authorization: str = Header(...)) -> User:
    token = parse_bearer(authorization)          # reject missing or query-string tokens
    claims = verify_jwt(token, jwks=cached_jwks,  # signature
                        issuer=EXPECTED_ISS,      # iss
                        audience=API_AUDIENCE,    # aud
                        leeway_seconds=60)        # exp / nbf
    if claims.get("typ") != "access":
        raise HTTPException(401, "not an access token")
    return User(id=claims["sub"], tenant=claims["tid"],
                roles=set(claims.get("roles", [])),
                scopes=set(claims.get("scp", [])))
```

> [!question]- Think first: A valid token signed by the right issuer arrives with the audience of a different internal API. Should the backend accept it?
> **Solution:** No. A valid signature is not enough; the audience check prevents token reuse across APIs. Reject with 401 and log the mismatch.

## 4. Delegated calls: OBO versus service identity

When the backend calls a downstream API on behalf of the user, choose the pattern by whether that system enforces per-user permissions.

| Pattern | Flow | Use when |
| --- | --- | --- |
| **On-behalf-of (OBO)** | Exchange the user's token for a new token scoped to the downstream API, preserving user identity | Downstream APIs enforce per-user permissions such as row-level security |
| **Client credentials** | Backend authenticates as itself and gets an app-only token | Reading public or shared reference data, background indexing, no user context needed |
| **Token exchange (RFC 8693)** | Standardized exchange with subject token and audience | Multi-service architectures and non-Microsoft identity providers |
| **Direct passthrough** | Forward the user's token unchanged | Never — breaks the audience boundary and enables confused-deputy attacks |

*Table 3: Delegated-call patterns and the decision rule that picks between them [5].*

The decision rule is simple: if the downstream system has per-user permissions, the token that reaches it must represent the user. If it is shared reference data, use a least-privilege service identity. RFC 8693 formalizes token exchange with `subject_token` and `audience` parameters, so the same pattern works across identity providers without bespoke minting logic [5].

## 5. RBAC plus ABAC and MCP scopes

Authentication answers who; authorization answers what. Use role-based access control for capabilities and attribute-based access control for data scope. Enforce the same rule in at least two places: the orchestrator for fast rejection and good user experience, and the data layer for vector filters, SQL row-level security, or MCP server checks.

The authorization decision can be written as a conjunction over role, scope, and attributes:

$$\text{allow}(u, a, d) = \big(\text{role}(u) \in R(a)\big) \land \big(\text{attr}(u, d) = \text{true}\big) \land \big(\text{scope}(u) \supseteq s(a)\big)$$

Symbol legend: $u$ is the authenticated user, $a$ is the requested action or tool, $d$ is the target document or row, $R(a)$ is the set of roles allowed to perform $a$, $\text{attr}(u,d)$ is the ABAC predicate such as tenant or project match, and $s(a)$ is the required scope.

MCP servers act as OAuth resource servers. They publish protected resource metadata, receive tokens whose audience is the MCP server, validate them, and filter rows using user claims. They use their own least-privilege credential for upstream calls and never forward the client token. Scope design should stay narrow, for example read-only scopes for KPI or documentation tools and write scopes gated behind human confirmation.

Token hygiene closes the chapter: no long-lived secrets in code or images, short access tokens with refresh and revocation, no tokens in logs or prompts, sessions bound to the authenticated user, scheduled credential rotation, and an audit trail of who ran which tool with which arguments. Excessive agency, ranked LLM06 in the 2025 OWASP LLM Top 10, is controlled by giving every tool the smallest scope that satisfies the task and requiring confirmation for writes [6].

> [!question]- Think first: A template menu has a role for every question, but no role that can reindex or manage prompts. What risk does that create over time?
> **Solution:** Without an explicit administrative role, teams eventually grant admin credentials broadly or share a single service account, collapsing least privilege. Define narrow administrative roles and audit their use.

Protocol details shift across specification revisions, so verify version-specific requirements before implementation.

> [!warning] Technical rigor note
> MCP authorization evolved across specification revisions. The original chapter cited the `2025-11-25` authorization revision; the modern protocol baseline is `2026-07-28` and adds mechanisms such as Client ID Metadata Documents. Before implementing, pin your host and server to a specific specification revision and verify current protected-resource metadata and client registration requirements against the live specification. Microsoft group-claim limits have also changed over time; verify the current claim limit and prefer app roles.

## 6. Practical application

Given a sample JWT payload and a role map, implement a middleware that rejects missing tokens, verifies signature and claims, and returns 403 for a viewer attempting an administrative action.

```python
# Pseudocode outline for the check order.
# 1. Require Authorization: Bearer header.
# 2. Verify signature with cached JWKS, then iss, aud, exp, nbf.
# 3. Extract roles and tenant claims.
# 4. Enforce RBAC capability and ABAC tenant filter before retrieval.
```

A correct result validates every claim, rejects a token with the wrong audience, and produces a clear 401 versus 403 distinction in traces. A failing result accepts a signature-only token, reads tokens from query strings, or relies on the prompt for authorization.

## Key takeaways

- Separate human-user, application, and workload identities; never use a shared app credential to answer per-user queries.
- Use Authorization Code with PKCE for public clients and bind each authorization code to a one-time hashed verifier [2][3].
- Validate JWT signature, issuer, audience, lifetime, role or scope, tenant, and token type on every request [4].
- Choose OBO or RFC 8693 token exchange when downstream systems enforce per-user permissions; use client credentials only for shared data or background work.
- Enforce RBAC for capabilities and ABAC for data scope in both the orchestrator and the data layer.
- MCP servers are OAuth resource servers with narrow scopes, their own upstream credentials, and no client-token passthrough.
- Keep tokens out of prompts, logs, and URLs; use short lifetimes, rotation, revocation, and an action audit trail [6].

## Chapter exam

Pass bar: answer all questions without notes or AI, and score at least 6/8 before continuing to Chapter 04. Practice the drills in [[AI/01_Courses/AI_Platform_Engineering/00_Study_Plan|00_Study_Plan]].

### Question 1
Why is using the application identity for user-scoped reads a severe vulnerability?

> [!success]- Show solution
> **Answer:** It lets every user receive any document the application can read, collapsing per-user permissions into a single identity.
>
> **Why:** Authorization must follow the human user through retrieval and tool calls; shared application tokens erase that boundary.

### Question 2
What checks turn a raw JWT into a trusted identity?

> [!success]- Show solution
> **Answer:** Signature verification with cached JWKS, issuer, audience, expiration and not-before, required role or scope, tenant claim, and token type.
>
> **Why:** Each check blocks a specific failure mode such as forgery, cross-tenant access, expired replay, or confusing an ID token with an access token.

### Question 3
When should a backend use on-behalf-of instead of client credentials?

> [!success]- Show solution
> **Answer:** Use OBO when the downstream system enforces per-user permissions; use client credentials only for shared reference data or background work without user context.
>
> **Why:** OBO preserves the user identity inside a token scoped to the downstream API, preventing both privilege escalation and confused-deputy attacks.

### Question 4
Why must retrieval filters be enforced in the data layer rather than only in the orchestrator?

> [!success]- Show solution
> **Answer:** Defense in depth: a filter in the query guarantees unauthorized chunks never reach the model even if a caller bypasses the orchestrator.
>
> **Why:** If only the prompt or only the orchestrator enforces a rule, a bug or alternate route can expose restricted data.

### Question 5
A public desktop chat client implements Authorization Code flow with a client secret embedded in the binary. Explain why this is weak and how PKCE fixes it.

> [!success]- Show solution
> **Answer:** Any secret shipped in a desktop binary can be extracted, so an intercepted authorization code can be redeemed by an attacker. With PKCE the client sends `code_challenge = BASE64URL(SHA256(code_verifier))` at authorization and reveals `code_verifier` only at token exchange, proving it is the same client instance for that login.
>
> **Why:** PKCE replaces a long-lived shared secret with a per-transaction proof, which is the security model for OAuth public clients in RFC 7636.

### Question 6
An audit finds an MCP server accepts a client token and forwards it unchanged to a downstream HR API whose audience is the HR API. Name two violations and the correct design.

> [!success]- Show solution
> **Answer:** Violations: direct token passthrough breaks the audience boundary, and the MCP server is not using its own scoped credential for upstream calls. Correct design: the MCP server validates a token whose audience is the MCP server, exchanges it via OBO or RFC 8693 for a token audienced to the HR API with user identity preserved (or uses its own least-privilege credential for shared data), and never forwards the client token.
>
> **Why:** Audience restriction prevents confused-deputy reuse, and explicit delegation preserves both user-level authorization and audit traceability.

### Question 7
A viewer-role user calls an admin-only reindex tool with a valid token. What HTTP status should the API return and what should it log?

> [!success]- Show solution
> **Answer:** Return 403 Forbidden (the identity is authenticated, but the role lacks the capability) and log the user subject, tenant, action, requested tool, token `jti`, and timestamp for audit without logging the token itself.
>
> **Why:** 401 signals authentication failure while 403 signals authorization denial; structured audit records make privilege misuse and role gaps visible.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Primary book treatment of AI application architecture, security boundaries, and user-facing feedback loops.

[2] D. Hardt, ed. (2012). *RFC 6749 — The OAuth 2.0 Authorization Framework.* IETF. https://www.rfc-editor.org/rfc/rfc6749 — Defines OAuth roles, authorization code flow, access and refresh tokens.

[3] N. Sakimura, J. Bradley, N. Agarwal (2015). *RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients.* IETF. https://www.rfc-editor.org/rfc/rfc7636 — Defines PKCE code verifier and challenge binding for public clients.

[4] M. Jones, J. Bradley, N. Sakimura (2015). *RFC 7519 — JSON Web Token (JWT).* IETF. https://www.rfc-editor.org/rfc/rfc7519 — Defines JWT claims and validation model used for API access tokens.

[5] A. Campbell, J. Bradley, N. Sakimura (2019). *RFC 8693 — OAuth 2.0 Token Exchange.* IETF. https://www.rfc-editor.org/rfc/rfc8693 — Standardizes token exchange for delegated and cross-service authorization.

[6] OWASP (2025). *OWASP Top 10 for LLM Applications (2025)* — LLM06 Excessive Agency. https://owasp.org/www-project-top-10-for-large-language-model-applications/ — Risk catalogue entry on minimizing tool permissions and requiring confirmation for actions.

**Next chapter:** continue to [[AI/01_Courses/AI_Platform_Engineering/04_Caching_And_Routing|04 — Caching and routing]], where authorization scope becomes a mandatory part of every cache key.
