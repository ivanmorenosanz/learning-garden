---
type: concept
domain: AI
level: intermediate
status: consolidated
sources:
  - "AI Platform Engineering — Identity, Roles, and OAuth for AI Applications"
  - "MCP Specification 2026-07-28 — Authorization (OAuth 2.1, RFC 9728, RFC 8414, CIMD)"
  - "Microsoft Entra ID documentation — OAuth 2.0 authorization code flow and on-behalf-of flow; RFC 7636 PKCE; RFC 8693 Token Exchange"
  - "Chip Huyen, AI Engineering: Building Applications with Foundation Models (O'Reilly Media, 2025)"
  - "OWASP Top 10 for LLM Applications 2025 — LLM06 Excessive Agency"
  - "AI Engineering from Scratch, phases/17-infrastructure-and-production (secrets, audit)"
related:
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]"
  - "[[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/AI_Alignment_Safety_And_Governance|AI Alignment, Safety, and Governance]]"
tags:
  - ai
  - ai-engineering
  - oauth
  - oidc
  - identity
  - rbac
  - abac
  - mcp
created: 2026-12-22
updated: 2026-12-24
---

# Identity, Roles, and OAuth for AI Apps

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#05 — Production infrastructure and governance|Production Infrastructure and Governance]]

> [!abstract] Abstract
> Connecting an AI application to real data and live tools safely requires keeping three identities distinct—the end user, the application or agent workload, and the downstream resource—validating short-lived OAuth tokens strictly, exchanging tokens with audience boundaries instead of passing them through, and enforcing RBAC plus ABAC at every API, retrieval, and tool boundary in code rather than in the system prompt [1][2]. The user authenticates via OpenID Connect Authorization Code flow with **PKCE** (RFC 7636); the chatbot API must verify signature, `iss`, `aud`, `exp`/`nbf`, scopes/roles, tenant, and token type on every request before trusting any claim. Downstream calls use **On-Behalf-Of** or **RFC 8693 token exchange** to mint a token whose audience is the downstream service, while token passthrough is forbidden because it breaks audience binding and turns the recipient into a confused deputy. This note codifies the token flow, JWT validation contract, RBAC/ABAC enforcement layers, remote MCP OAuth 2.1 resource-server pattern, and credential hygiene.

**In one sentence:** Connecting an AI application to real data and live tools safely requires keeping three identities distinct—the end user, the application or agent workload, and the downstream resource—validating short-lived OAuth tokens strictly, exchanging tokens with audience boundaries instead of passing them through, and enforcing RBAC plus ABAC at every API, retrieval, and tool boundary in code rather than in the system prompt.

**If you remember only one thing:** Never read protected data with the application's identity and show it to any user, and never forward (pass through) a user's access token to a downstream service—every retrieval and tool call must carry the human user's authorization context or use an explicitly scoped service identity.

> [!info] New to AI app identity?
> Think of it like a bank visit. The **customer** presents photo ID at the door (the end user's OIDC access token). The **teller** (your application backend) has their own employee badge to open the cash drawer and call headquarters (application/workload identity). When the teller needs the vault opened for *this specific customer*, they cannot just flash their own employee badge and show the customer anything—they get a fresh authorization from the vault that explicitly names that customer and that vault operation (on-behalf-of or token exchange). The **vault** (downstream resource) checks that the authorization is addressed to the vault, not to the front desk.

## 1. Intuition and formal definitions

A company chatbot that can read restricted documents and call live systems needs to answer four questions on every hop: **who is calling**, **what they may ask for**, **what the bot may do on their behalf**, and **how each hop proves it**.

*Table 1: The three identities in an AI application and what each credential is used for.*

| Identity | Represents | Credential | Used for |
| --- | --- | --- | --- |
| **End user** | The employee in a browser or chat client | Short-lived OIDC access token (JWT) from the identity provider | Authorization: which documents, tenants, rows, and tools they may access |
| **Application / agent workload** | Your chatbot backend, orchestrator, or agent runtime | App registration plus client secret/certificate, managed identity, or workload identity federation | Calling the LLM API, vector database, and internal APIs |
| **Downstream resource** | MCP servers, indexers, cron jobs, SQL/BI systems | Managed identity or client-credentials token with least privilege | Reading SQL, calling upstream APIs, indexing |

> [!note] Formal definition — token audience binding and confused deputy
> A bearer token $T$ carries claims $(iss, aud, exp, scp, roles, tid, oid)$. A resource $R$ may accept $T$ only if $\text{aud}(T) = R$ and every validation check passes. **Token passthrough** forwards a token with $\text{aud}(T_1) = R_1$ to a different resource $R_2 \ne R_1$, violating audience binding and turning $R_2$ into a **confused deputy** that executes authority never intended for it.
>
> **Symbol legend:** $T$ = access token; $iss$ = issuer; $aud$ = intended audience (the API the token is for); $exp$ = expiry; $scp$ = OAuth scopes; $roles$ = application roles; $tid$ = tenant ID; $oid$ = user object ID; $R$ = downstream resource.

Audience binding protects the downstream resource only when every hop preserves the end user's identity instead of substituting the application's own.

> [!danger] The number-one identity mistake
> Using the **application's** identity to read data and then showing it to any user collapses per-user permissions into "the bot can see everything." Every retrieval and tool call must carry the **human user's** authorization context (or explicitly public data).

## 2. Deep-dive mechanics

### 2.1 User sign-in: Authorization Code Flow with PKCE

The standard flow for a web or chat app is OIDC on top of OAuth 2.1 with **PKCE** (RFC 7636). The access token issued to the client has an audience (`aud`) equal to **your chatbot API**, not the downstream database.

```mermaid
sequenceDiagram
    participant U as User browser / chat client
    participant APP as Chatbot frontend
    participant IDP as Identity provider (authorization server)
    participant API as Chatbot backend API
    participant SVC as Downstream resource (SQL, MCP, BI)

    U->>APP: Open chatbot
    APP->>IDP: /authorize?response_type=code&client_id=...&code_challenge=...&scope=openid Chat.Access
    IDP->>U: Login + MFA + consent
    IDP-->>APP: authorization_code (front channel)
    APP->>IDP: /token (code + code_verifier)
    IDP-->>APP: access_token (JWT, aud = Chatbot API) + refresh_token
    APP->>API: Authorization: Bearer access_token
    API->>API: Validate signature, iss, aud, exp, scopes and roles
    API->>SVC: Call with user context (OBO or scoped service token)
    SVC-->>API: Only data this user may see
    API-->>APP: Answer + citations
```

*Figure 1: Authorization Code flow with PKCE—the user token is scoped to the chatbot API, and the backend exchanges it for a downstream-scoped token before calling data or tool services.*

Key properties of the flow:

- **PKCE** (`code_challenge` / `code_verifier`) prevents authorization-code interception in public clients such as single-page apps, mobile, and desktop clients.
- **The access token audience is your API**, not the downstream database. Downstream calls use a *different* token obtained through token exchange (see §2.3).
- **Never** put the access token in a URL query string, a prompt, or a log.
- **Bind sessions to the user:** a session ID alone is not authentication; re-validate the token on every request.

### 2.2 Strict JWT validation checklist

A JWT is trustworthy only after **all** checks pass in backend middleware on every request:

*Table 2: JWT validation checks, what to verify, and failure meaning.*

| Check | What to verify | Failure means |
| --- | --- | --- |
| **Signature** | Verify with the identity provider's JWKS keys (`kid` match), cache keys, refresh on rotation | Token forged |
| **Issuer (`iss`)** | Exactly your tenant's issuer | Token from another tenant |
| **Audience (`aud`)** | Your API's application ID URI | Token intended for another API (token reuse) |
| **Lifetime (`exp`, `nbf`)** | Not expired, not before valid; allow small clock skew (≤ 2 minutes) | Replay or clock issue |
| **Scopes (`scp`) / roles (`roles`)** | Required scope or app role is present | Authenticated but not authorized |
| **Tenant / object ID** | Expected tenant (`tid`), known user (`oid`) if allowlisted | Cross-tenant access |
| **Token type** | Access token (`Bearer`), not an ID token | Confusing identity token with access token |

```python
# FastAPI-style dependency (PyJWT + cached JWKS)
import jwt
from fastapi import Depends, HTTPException, Request
from jwt import PyJWKClient

JWKS = PyJWKClient("https://login.microsoftonline.com/<tenant-id>/discovery/v2.0/keys")
ISSUER = "https://login.microsoftonline.com/<tenant-id>/v2.0"
AUDIENCE = "api://chatbot-api"

def current_user(request: Request) -> dict:
    auth = request.headers.get("Authorization", "")
    if not auth.startswith("Bearer "):
        raise HTTPException(401, "missing bearer token")
    token = auth.removeprefix("Bearer ").strip()
    try:
        signing_key = JWKS.get_signing_key_from_jwt(token)
        claims = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256"],
            audience=AUDIENCE,
            issuer=ISSUER,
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

**Group claims overflow:** Entra ID emits group **object IDs** in the `groups` claim, but only up to a limit (around 200). Beyond that, the claim is replaced by a `_claim_names` / `_claim_sources` pointer, and the app must query the directory API or rely on **app roles** instead. Design role checks around app roles or a small set of security groups, not hundreds of groups.

### 2.3 OBO, token exchange, and client credentials

When the chatbot backend must call a downstream API, choose the token pattern by **whose permissions the downstream system enforces**:

*Table 3: Downstream token patterns—flow and when to use.*

| Pattern | Flow | Use when |
| --- | --- | --- |
| **On-Behalf-Of (OBO)** | Backend exchanges the user's access token for a **new token scoped to the downstream API**, preserving user identity | Downstream APIs enforce per-user permissions or row-level security (BI, directory, line-of-business APIs) |
| **Client credentials** | Backend authenticates as itself and receives an app-only token | Shared reference data, background indexing, no user context required |
| **Token exchange (RFC 8693)** | Standardized explicit exchange with `subject_token` and `audience` | Multi-service architectures and non-Microsoft identity providers |
| **Direct passthrough** | Forward the user's token to another service | **Never** — breaks the audience boundary (confused deputy) |

**Decision rule:** if the downstream system has per-user permissions, the token that reaches it must represent the user through OBO or RFC 8693 token exchange. If the downstream serves shared reference data, use a least-privilege service identity with client credentials. **Token passthrough is forbidden** because a token minted for API A (audience A) must not be accepted by API B (audience B): the recipient cannot tell whether the caller was authorized for it, which turns the recipient into a confused deputy and defeats audience isolation. Each hop mints a new token with the correct audience.

> [!question]- Think first: A backend service receives a user's access token (audience = chatbot API) and forwards it unchanged in the `Authorization` header to a downstream MCP server, which accepts any valid signature. Why is this a security failure even though the token is genuinely from the identity provider?
> **Solution:** The token's audience is the chatbot API, not the MCP server. Forwarding it violates audience binding and creates a confused deputy: the MCP server executes using a token that was never intended for it, and if it accepts tokens minted for other services, any such token could be replayed against it. The backend should use OBO or RFC 8693 token exchange to obtain a token with the MCP server as its audience (or its own least-privilege service credential when no user context is needed).
>
> **Why:** Signature validity alone is not authorization; `aud`, `iss`, and scope bind a token to one intended recipient.

### 2.4 RBAC and ABAC: authorization in code, never in the prompt

Authentication answers *who*; authorization answers *what*. Enforce both role-based (RBAC) and attribute-based (ABAC) controls at the boundary where the decision takes effect.

```mermaid
flowchart LR
    U["User token (oid, roles, groups, tenant)"] --> R{"RBAC: which role?"}
    R -->|"Chat.Viewer"| V["Read documents + own-tenant metrics"]
    R -->|"Chat.Analyst"| A["+ run metric queries, export"]
    R -->|"Chat.Admin"| AD["+ manage prompts, view traces, reindex"]
    V & A & AD --> ABAC{"ABAC: which rows/chunks?"}
    ABAC -->|"tenant claim: Tenant-A"| F1["Filter tenant = Tenant-A or ALL"]
    ABAC -->|"tenant claim: Tenant-B"| F2["Filter tenant = Tenant-B or ALL"]
    ABAC -->|"no claim"| F0["Deny / public only"]
```

*Figure 2: Two-stage authorization—RBAC selects permitted operations per role, then ABAC filters rows and chunks by tenant and attribute claims at the data layer.*

*Table 4: Authorization enforcement layers and where each rule is enforced.*

| Enforcement layer | Example rule | Enforced where |
| --- | --- | --- |
| **Role (RBAC)** | `Chat.Viewer` may ask questions; `Chat.Admin` may reindex | API gateway / orchestrator middleware |
| **Scope (OAuth)** | `Chat.Access` for the chat API; `KPI.Read` for the metrics MCP server | Token validation middleware |
| **Attribute (ABAC)** | Tenant `Tenant-A` may see `Tenant-A` and `ALL` rows only | Vector/BM25 pre-filter, SQL `WHERE` / row-level security, MCP server |
| **Tool level** | `list_monthly_summary` allowed; `create_ticket` requires `Chat.Admin` plus confirmation | MCP server tool authorization |
| **Field level** | Mask a sensitive field if the user lacks the corresponding scope | Response post-processing |

**Never enforce authorization in the system prompt.** If the only rule saying "users may see only Tenant-A documents" lives in a prompt, it is a behavioral hint that prompt injection or model mistakes can bypass. Enforce the **same rule in at least two places**: the orchestrator (fast rejection, good user experience) and the data layer (vector filter, SQL row-level security, MCP server). Retrieval must **pre-filter** authorized documents, never post-filter after retrieval has already pulled restricted content into the prompt.

> [!question]- Think first: A team puts "You may only discuss documents from the user's tenant" in the system prompt and checks tenant IDs after the model answers. What two failures remain?
> **Solution:** First, prompt-only authorization can be bypassed by jailbreaks or indirect prompt injection, and the model may still leak restricted context it already saw. Second, post-filtering retrieves restricted content into the prompt before filtering, so the restricted text has already entered the model context (and potentially logs, traces, and caches). Authorization must be enforced by pre-filtering at retrieval and again in the orchestrator/tool layer in code.
>
> **Why:** Prompt instructions are not an enforcement boundary, and post-filtering cannot undo disclosure once restricted data is in context.

### 2.5 OAuth 2.1 for remote MCP servers

Remote MCP servers are OAuth 2.1 **resource servers**. The sequence is detailed in [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/MCP_Protocol_And_OAuth21|MCP Protocol and OAuth 2.1]]; the application-side contract is:

1. An unauthenticated request receives `401 Unauthorized` with `WWW-Authenticate` pointing at **Protected Resource Metadata** (**RFC 9728**, `.well-known/oauth-protected-resource`) listing the authorization server and required scopes.
2. The client fetches **Authorization Server Metadata** (**RFC 8414** or OIDC Discovery), then runs OAuth 2.1 with PKCE (or client credentials for machine workloads) for a token whose **audience is the MCP server**.
3. For client registration, **OAuth Client ID Metadata Documents (CIMD)** are the preferred mechanism in the current specification; Dynamic Client Registration (RFC 7591) is deprecated but retained for backward compatibility. CIMD documents must not contain shared-secret fields, and PKCE is enforced on token exchange.
4. The MCP server validates the token, extracts user identity and tenant/variant claims, and applies row-level filters. It then uses **its own** least-privilege service credential (or OBO) for upstream systems—it never forwards the client's token.

Scope design example:

*Table 5: Example MCP scopes and what the server enforces.*

| Scope | Grants | Server enforces |
| --- | --- | --- |
| `docs.read` | Search indexed documentation | `allowed_groups` pre-filter |
| `metrics.read` | Call read-only metric tools | Tenant filter from tenant claim |
| `tickets.read` | Read ticket issues | Project allowlist |
| `tickets.write` | Create or comment on issues | Human confirmation plus audit log |

> [!warning] Technical rigor note: MCP authorization spec-era update
> The original platform notes cited MCP authorization at the **2025-11-25** specification and did not mention Client ID Metadata Documents. The modern **2026-07-28** stateless baseline moves remote-server authorization to the framework described above: OAuth 2.1 resource-server model, RFC 9728 Protected Resource Metadata, RFC 8414 / OIDC discovery, **CIMD preferred with RFC 7591 DCR deprecated for compatibility**, and PKCE enforced on token exchange. Treat older `initialize`/session-oriented descriptions as legacy when reviewing MCP auth; verify the current specification before implementing. The core application-side security rules—audience binding, no token passthrough, pre-filtered retrieval, least privilege—are stable across editions.

### 2.6 Secrets, sessions, and token hygiene

- **No long-lived secrets in code or images.** Use managed identity or workload identity federation; store remaining credentials in a secrets vault and load them at runtime.
- **Short access tokens** (≤ 1 hour) plus refresh tokens; revoke access on offboarding through the identity provider.
- **Never log tokens**, never include them in prompts, and never send them to an LLM provider.
- **Bind sessions to the user** and re-validate the token on every request.
- **Rotate** client secrets and certificates on a schedule and before expiry; alert at least 30 days ahead.
- **Audit** who used which tool with which arguments—this is the evidence trail for security and compliance reviews.
- **Centralize credentials** in a vault with workload identity/role-based access, rotate keys within 90 days, and scan every commit with secret scanners.

## 3. Cross-domain connections

- **Identity provider mechanics:** app registrations, tenants, tokens, and conditional access are covered in [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/01_Microsoft_Entra_ID|Microsoft Entra ID]], with role assignments and custom roles in [[Microsoft/Azure/AZ-104/02_Identity_And_Governance/02_RBAC|Azure RBAC]].
- **Secretless workload identity:** OIDC federation for workloads without static secrets maps to [[DevOps/GitHub_Actions/02_Azure_OIDC_Workload_Identity_Federation|Azure OIDC Workload Identity Federation]].
- **Directory protocol background:** JWKS, token claims, and directory group lookups connect to [[Microsoft/AD/08_LDAP_Global_Catalog_And_Scheduled_Task_Auth|LDAP Global Catalog and Scheduled Task Auth]].
- **Data-at-rest and network isolation:** tenant isolation, encrypted stores, and egress allowlists align with [[Microsoft/Azure/AZ-104/03_Storage/03_Storage_Security|Storage Security]] and [[Nutanix/AAPM/06_Flow_Network_Security|Flow Network Security]].
- **Audit and monitoring:** token validation failures, role denials, and tool invocations should be logged and alerted alongside [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk Architecture and SPL]] and [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Observability_OTel_And_Continual_Improvement|Observability, OTel, and Continual Improvement]].
- **AI-layer enforcement:** cache-key scope isolation in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]], ACL pre-filtering in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/RAG_Security_And_ACLs|RAG Security and ACLs]], and action/HITL controls in [[AI/02_Atomic_Concepts/05_Production_And_Governance/Guardrails_OWASP_And_HITL|Guardrails, OWASP, and HITL]].

## 4. Common traps and troubleshooting

*Table 6: Identity and OAuth anti-patterns—consequence, diagnostic, and fix.*

| Anti-pattern / symptom | Consequence | Diagnostic signal | Fix |
| --- | --- | --- | --- |
| Using app identity for user-scoped reads | Cross-user data leak | All users see same results; retrieval has no user filter | Carry user authorization context via OBO or pre-filter with user claims |
| Validating only the signature | Expired, wrong-audience, or foreign-tenant tokens accepted | Decode shows wrong `iss`/`aud` or expired `exp` accepted | Verify signature, `iss`, `aud`, `exp`/`nbf`, scopes/roles, tenant |
| Accepting ID tokens as API access tokens | Identity claims confused with API authorization | `id_token` used in `Authorization` header | Require access tokens with correct `aud` and token type |
| Token in URL, prompt, or log | Leak to logs, browser history, or LLM provider | Token string found in trace or URL query | Keep tokens in `Authorization` headers; redact logs; never include in prompts |
| Forwarding the user's token upstream (passthrough) | Confused deputy, audience violation | Same token `aud` reaches downstream service | Use OBO or RFC 8693 exchange; or scoped service identity |
| Relying on the system prompt for authorization | Prompt injection bypasses tenant isolation | Prompt contains ACL rules; code has no pre-filter | Enforce RBAC/ABAC in middleware and data layer; pre-filter retrieval |
| Over-privileged MCP or database credentials | One compromise reads everything | Server connects as admin/read-write when only reads are needed | Least-privilege scoped credentials; separate read/write roles |
| Forgetting group-claim overflow | Missing roles for users in many groups | `groups` replaced by `_claim_names`/`_claim_sources` | Use app roles or a small set of security groups; directory lookup fallback |
| No admin-only role for prompt/reindex management | Everyone becomes admin or nobody can operate | Write operations available to all users or impossible to perform | Define explicit roles for prompt management, traces, and reindexing |
| Long-lived API keys with no rotation or owner | Silent credential sprawl | Keys in config files older than rotation policy | Vault-backed secrets, workload identity, rotation schedule, ownership registry |

**Bad:** shipping a shared service key that can read every tenant's documents and injecting the tenant name from the chat message. **Good:** validating the user's JWT at the API, deriving the tenant from a verified claim, pre-filtering retrieval and SQL row-level security in code, and using OBO or a scoped service token for each downstream call.

## 5. Expert judgment (when to use and when not to)

*Table 7: Identity design decisions—defaults, upgrades, and when to avoid.*

| Decision | Default | Upgrade when | Avoid when |
| --- | --- | --- | --- |
| User sign-in flow | Authorization Code + PKCE (OIDC) | Add MFA/conditional access at the IdP; short-lived access tokens | Implicit flow, or tokens in query strings |
| Downstream token pattern | OBO / RFC 8693 when per-user data is involved; client credentials for shared reference data | Workload identity federation for secretless machine workloads | Token passthrough between services |
| Authorization model | RBAC roles plus ABAC claims enforced at API and data layers | Field-level masking and tool-level roles for sensitive operations | Prompt-only authorization or post-retrieval filtering |
| MCP server auth | OAuth 2.1 resource server with RFC 9728 metadata, RFC 8414 discovery, and CIMD | Gateway-mediated token brokering for many servers | Shared static API keys or admin database credentials |
| Session handling | Per-request JWT validation bound to the user | Server-side session with short-lived tokens and refresh | Trusting a session ID alone as authentication |
| Secret management | Vault/managed identity with rotation and audit | Workload identity federation and automated expiration alerts | Secrets committed to repos or baked into images |

The safest architecture keeps **tokens short-lived, audiences narrow, permissions scoped, and decisions enforced twice** (orchestrator plus data layer). Start with read-only tools and explicit roles; add write tools and delegated exchanges only when the data layer can enforce per-user boundaries and every action is audited.

## Active recall

**Question 1:** A chatbot backend uses its own managed identity to query the document store and returns results to any signed-in user. What is the security flaw, and how should retrieval be authorized?

> [!success]- Show solution
> **Answer:** The application identity collapses all users into one permission set, so any user can receive documents they are not authorized to see. Retrieval should use the authenticated user's verified claims (tenant, groups, roles) to pre-filter documents at the data layer, and downstream calls should use OBO or token exchange when the downstream enforces per-user permissions.
>
> **Why:** Authentication alone proves who asked, not what data they may access; authorization must travel with the request at the data boundary.

**Question 2:** Which JWT checks must pass before trusting an access token, and what does each specific failure indicate?

> [!success]- Show solution
> **Answer:** Signature with cached JWKS (`kid`, refresh on rotation); exact issuer (`iss`); your API audience (`aud`); lifetime (`exp`, `nbf`) with ≤ 2 minutes clock skew; scopes (`scp`) or roles (`roles`); tenant/object ID (`tid`, `oid`); and token type (access token, not ID token). Signature failure means forged; wrong `iss` means foreign tenant; wrong `aud` means token reuse/misissued; expired means replay; missing scope/role means authenticated but not authorized.
>
> **Why:** Each claim enforces a distinct trust property; skipping any one leaves a known bypass such as cross-API token reuse or accepting an identity token as an authorization token.

**Question 3:** Explain why token passthrough is forbidden and when client credentials are the right alternative.

> [!success]- Show solution
> **Answer:** Passthrough forwards a token whose audience is API A to API B, breaking audience binding and creating a confused deputy where the downstream executes with an authorization never intended for it. Use OBO or RFC 8693 token exchange when the downstream must enforce per-user permissions; use a least-privilege **client-credentials** token only for shared reference data, background indexing, or operations with no user context.
>
> **Why:** Tokens are audience-scoped capabilities; each hop should present a token minted for that recipient with only the authority the recipient needs.

**Question 4:** What are RFC 9728 and RFC 8414 used for in remote MCP authorization, and what is CIMD?

> [!success]- Show solution
> **Answer:** RFC 9728 defines Protected Resource Metadata at `.well-known/oauth-protected-resource`, which a `401` response points clients to so they can discover the authorization server and required scopes. RFC 8414 defines Authorization Server Metadata for discovering token/authorization endpoints and capabilities. CIMD is OAuth Client ID Metadata Documents, the preferred client registration mechanism in the current MCP spec; it must not contain shared secrets, and Dynamic Client Registration (RFC 7591) is deprecated but retained for compatibility.
>
> **Why:** Standardized metadata discovery lets clients find the right authorization server and obtain a token with the MCP server as its audience without ad-hoc configuration or secret-bearing registration.

**Question 5:** A user belongs to 350 Entra ID groups and receives a 403 on every request despite having the right membership. What is the likely cause and fix?

> [!success]- Show solution
> **Answer:** Entra ID group-claim **overflow**: beyond ~200 groups, the `groups` claim is replaced by a `_claim_names`/`_claim_sources` pointer, so the app sees no group IDs. Fix by authorizing on **app roles** or a small set of security groups, or query the directory API as a fallback.
>
> **Why:** Token claim size limits silently truncate large group lists; role design must fit inside the token contract rather than assuming every group appears.

## References

[1] Chip Huyen (2025). *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4 — Application architecture, gateway responsibilities, access control, and production security practices for AI applications.

[2] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media — Production system security boundaries, secrets handling, and operational instrumentation for AI infrastructure.

**Standards and specifications referenced in text:** RFC 7636 (PKCE), RFC 9728 (OAuth 2.0 Protected Resource Metadata), RFC 8414 (OAuth 2.0 Authorization Server Metadata), RFC 8693 (OAuth 2.0 Token Exchange), RFC 7591 (Dynamic Client Registration), OpenID Connect Core, Microsoft Entra ID on-behalf-of flow, and the MCP Authorization specification (2026-07-28).
