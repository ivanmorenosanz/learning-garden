---
tags: [ai, security, oauth, oidc, rbac, identity, mcp, learning]
created: 2026-10-30
updated: 2026-12-17
source:
  - https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow
  - https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow
  - https://datatracker.ietf.org/doc/html/rfc7636
  - https://datatracker.ietf.org/doc/html/rfc8693
  - https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization
  - https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
---

# 03 — Identity, Roles & OAuth for AI Applications

> Up: [[AI/Platform/Platform|AI Platform index]] · Previous: [[AI/Platform/02_System_Prompt_Architecture|02 — System prompt architecture]] · Next: [[AI/Platform/04_Caching_And_Routing|04 — Caching & routing]]

A company chatbot touches restricted documents and live systems. "Roles + OAuth" is the step that makes it **safe to connect to real data**: who the caller is, what they may ask, what the bot may do on their behalf, and how every hop proves it.

---

## 1. The Three Identities (Do Not Confuse Them)

| Identity | Represents | Credential | Used for |
|---|---|---|---|
| **Human user** | The employee in Teams/browser | OIDC access token (short-lived JWT) from Entra ID / IdP | Authorization: which documents, variants, tools, and rows they may access |
| **Application** | Your chatbot backend | App registration + client secret/certificate, or **managed identity** | Calling the LLM API, the vector DB, internal APIs |
| **Workload / service** | MCP servers, indexers, cron jobs | Managed identity or client-credentials token | Reading SQL, calling upstream APIs with least privilege |

> [!danger] The #1 mistake
> Using the **application's** identity to read data and then showing it to any user. That collapses per-user permissions into "the bot can see everything". Every retrieval and tool call must carry the **human user's** authorization context (or be explicitly public data).

---

## 2. User Sign-In: Authorization Code + PKCE

The standard flow for a web/Teams app (OIDC on top of OAuth 2.1, RFC 7636 PKCE):

```mermaid
sequenceDiagram
    participant U as User Browser / Teams
    participant APP as Chatbot Frontend
    participant IDP as Entra ID (Authorization Server)
    participant API as Chatbot Backend API
    participant SVC as Downstream (SQL, MCP, Power BI)

    U->>APP: Open chatbot
    APP->>IDP: /authorize?response_type=code&client_id=...&code_challenge=...&scope=openid Chat.Access
    IDP->>U: Login + MFA + consent
    IDP-->>APP: authorization_code (front channel)
    APP->>IDP: /token (code + code_verifier)
    IDP-->>APP: access_token (JWT, aud=Chatbot API) + refresh_token
    APP->>API: Authorization: Bearer <access_token>
    API->>API: Validate signature, iss, aud, exp, scopes/roles
    API->>SVC: Call with user context (OBO / scoped service token)
    SVC-->>API: Only data this user may see
    API-->>APP: Answer + citations
```

Key properties:
- **PKCE** (`code_challenge`/`code_verifier`) prevents authorization-code interception in public clients (SPA, mobile, desktop).
- **The access token audience (`aud`) is your API**, not the downstream database. Downstream calls use a *different* token (see §4).
- **Never** put the access token in a URL query string, a prompt, or a log.

---

## 3. Validating the Token (Do This in the Backend, Every Request)

A JWT is only trustworthy after **all** of these checks pass:

| Check | What to verify | Failure means |
|---|---|---|
| **Signature** | Verify with the IdP's JWKS keys (`kid` match), cache keys, refresh on rotation | Token forged |
| **Issuer (`iss`)** | Exactly your tenant's issuer | Token from another tenant |
| **Audience (`aud`)** | Your API's application ID URI | Token intended for another API (token reuse) |
| **Lifetime (`exp`, `nbf`)** | Not expired, not before valid; allow small clock skew (≤ 2 min) | Replay / clock issue |
| **Scopes (`scp`) / roles (`roles`)** | Required scope or app role present | Authenticated but not authorized |
| **Tenant / object ID** | Expected tenant (`tid`), known user (`oid`) if allowlisted | Cross-tenant access |
| **Token type** | `Bearer`, not an ID token | Confusing identity token with access token |

```python
# FastAPI-style dependency (PyJWT + cached JWKS)
import jwt
from fastapi import Depends, HTTPException, Request
from jwt import PyJWKClient

JWKS = PyJWKClient("https://login.microsoftonline.com/<tenant>/discovery/v2.0/keys")
ISSUER = "https://login.microsoftonline.com/<tenant>/v2.0"
AUDIENCE = "api://chatbot-api"

def current_user(request: Request) -> dict:
    auth = request.headers.get("Authorization", "")
    if not auth.startswith("Bearer "):
        raise HTTPException(401, "missing bearer token")
    token = auth.removeprefix("Bearer ").strip()
    try:
        signing_key = JWKS.get_signing_key_from_jwt(token)
        claims = jwt.decode(
            token, signing_key.key, algorithms=["RS256"],
            audience=AUDIENCE, issuer=ISSUER,
            options={"require": ["exp", "iat", "aud", "iss"]},
        )
    except jwt.PyJWTError as e:
        raise HTTPException(401, f"invalid token: {e}")
    return claims

def require_role(role: str):
    def dep(claims: dict = Depends(current_user)) -> dict:
        if role not in claims.get("roles", []):
            raise HTTPException(403, "insufficient role")
        return claims
    return dep
```

> [!warning] Group claims overflow
> Entra ID emits group **object IDs** in the `groups` claim, but only up to a limit (~200). Beyond that the claim is replaced by a `_claim_names`/`_claim_sources` pointer and you must query Microsoft Graph (`/me/memberOf`) or use **app roles** instead. Design role checks around app roles or a small set of security groups, not hundreds of groups.

---

## 4. Delegated Calls: On-Behalf-Of (OBO) vs. Service Identity

When the chatbot backend must call a downstream API **as the user**:

| Pattern | Flow | Use when |
|---|---|---|
| **On-Behalf-Of (OBO)** | Backend exchanges the user's access token for a **new token scoped to the downstream API**, preserving the user identity | Power BI / Graph / APIs that enforce per-user permissions (RLS) |
| **Client credentials** | Backend authenticates as itself and gets an app-only token | Reading public/reference data, background indexing, no user context needed |
| **Token exchange (RFC 8693)** | Explicit, standardized exchange with `subject_token`/`audience` | Multi-service architectures, non-Microsoft IdPs |
| **Direct passthrough** | ❌ Forward the user's token to another service | **Never** — breaks the audience boundary (confused deputy, see [[AI/Agents/MCP#6.2 Preventing the "Confused Deputy" Vulnerability (No Token Passthrough)\|MCP security]]) |

**Decision rule:** if the downstream system has per-user permissions, the token that reaches it must represent the user (OBO/exchange). If it is shared reference data, use a least-privilege service identity.

---

## 5. The Role & Permission Model (RBAC + ABAC)

Authentication answers *who*; authorization answers *what*. Use both dimensions:

```mermaid
flowchart LR
    U[User Token<br/>oid · roles · groups · tenant] --> R{RBAC<br/>What role?}
    R -->|Chat.Viewer| V[Read docs + own-tenant KPIs]
    R -->|Chat.Analyst| A[+ run KPI queries, export]
    R -->|Chat.Admin| AD[+ manage prompts, view traces, reindex]
    V & A & AD --> ABAC{ABAC<br/>Which rows/chunks?}
    ABAC -->|tenant claim: Tenant-A| F1[Filter allowed_groups / tenant = Tenant-A]
    ABAC -->|tenant claim: Tenant-B| F2[Filter tenant = Tenant-B]
    ABAC -->|no claim| F0[Deny / public only]
```

| Layer | Example rule | Enforced where |
|---|---|---|
| **Role (RBAC)** | `Chat.Viewer` may ask questions; `Chat.Admin` may reindex | API gateway / orchestrator |
| **Scope (OAuth)** | `Chat.Access` for the chat API; `KPI.Read` for the KPI MCP server | Token validation middleware |
| **Attribute (ABAC)** | Tenant `Tenant-A` may only see `Tenant-A` + `ALL` rows | Vector/BM25 pre-filter, SQL `WHERE`, MCP server |
| **Tool-level** | `get_monthly_kpi_summary` allowed; `create_jira_issue` requires `Chat.Admin` + confirmation | MCP server tool authorization |
| **Field-level** | Mask `MachineCount` if the user lacks `KPI.Capacity` | Response post-processing |

> [!important] Defense in depth
> Enforce the **same rule in at least two places**: the orchestrator (fast rejection, good UX) and the data layer (vector filter / SQL RLS / MCP server). If only the prompt enforces it, it is not enforced.

---

## 6. OAuth for MCP Servers (Remote Tools)

Remote MCP servers are OAuth 2.1 **resource servers**. The sequence (RFC 9728 + RFC 8414) is detailed in [[AI/Agents/MCP#6.1 Remote Server Authorization (OAuth 2.1 + RFC 9728 / RFC 8414)|MCP §6.1]]. For a company chatbot:

1. The MCP server publishes **Protected Resource Metadata** (`.well-known/oauth-protected-resource`) listing its authorization server and required scopes.
2. The host obtains a token whose **audience is the MCP server**, not the upstream SQL/Jira API.
3. The MCP server validates the token, extracts user identity and variant claims, and applies row-level filters.
4. The MCP server uses **its own** least-privilege service credential (or OBO) for the upstream system — it never forwards the client's token.

Scope design example:

| Scope | Grants | Server enforces |
|---|---|---|
| `kpi.read` | Call read-only KPI tools | Variant filter from `variant` claim |
| `docs.read` | Search indexed documentation | `allowed_groups` pre-filter |
| `tickets.read` | Read Jira/ticket issues | Project allowlist |
| `tickets.write` | Create/comment on issues | Human confirmation + audit log |

---

## 7. Secrets, Sessions & Token Hygiene

- **No long-lived secrets in code or images.** Use managed identity (Azure) or workload identity federation; store the rest in Key Vault and load at runtime.
- **Short access tokens** (≤ 1 h) + refresh tokens; revoke on offboarding via the IdP.
- **Never log tokens**, never include them in prompts, never send them to the LLM provider.
- **Bind sessions to the user:** a session ID alone is not authentication; re-validate the token on every request.
- **Rotate** client secrets/certificates on a schedule and before they expire; alert 30 days ahead.
- **Audit** who used which tool with which arguments — this is the evidence trail for security reviews ([[AI/Platform/06_Observability_And_Continual_Improvement|06]]).

---

## 8. Common Mistakes Checklist

- [ ] Using the app identity for user-scoped reads (data leak across users)
- [ ] Validating only the signature, not `iss`/`aud`/`exp`
- [ ] Accepting ID tokens as API access tokens
- [ ] Putting the access token in a URL, prompt, or trace
- [ ] Forwarding the user's token to upstream APIs (passthrough)
- [ ] Relying on the system prompt for authorization
- [ ] Granting the MCP server admin DB credentials instead of read-only scoped access
- [ ] Forgetting group-claim overflow in large tenants
- [ ] No role for "can reindex/manage prompts" (everyone becomes admin)
- [ ] Long-lived API keys with no rotation or owner

## Sources

- [Microsoft — OAuth 2.0 authorization code flow (PKCE)](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)
- [Microsoft — On-behalf-of flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow)
- [RFC 7636 — PKCE](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 8693 — OAuth 2.0 Token Exchange](https://datatracker.ietf.org/doc/html/rfc8693)
- [MCP — Authorization (2025-11-25)](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
- [OWASP — LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)

Next: [[AI/Platform/04_Caching_And_Routing|04 — Caching & routing]]
