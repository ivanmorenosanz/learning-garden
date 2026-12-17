---
tags: [ai, llm, api, openai, anthropic, azure-openai, learning]
created: 2026-10-30
updated: 2026-12-17
source:
  - https://platform.openai.com/docs/api-reference/chat
  - https://platform.openai.com/docs/guides/structured-outputs
  - https://docs.anthropic.com/en/api/messages
  - https://learn.microsoft.com/en-us/azure/ai-services/openai/
  - https://openai.com/api/pricing/
---

# 01 — Calling the LLM API & Choosing a Model

> Up: [[AI/Platform/Platform|AI Platform index]] · Next: [[AI/Platform/02_System_Prompt_Architecture|02 — System prompt architecture]]

## 1. The Request: One HTTP Call, No Magic

Every "chatbot" starts with a single HTTPS request to a model endpoint. The two dominant shapes are **OpenAI Chat Completions** (also served by Azure OpenAI, and copied by most providers) and **Anthropic Messages**. Both take a list of messages plus parameters and return generated text plus accounting metadata.

### OpenAI-style Chat Completions (the widest compatibility)

```http
POST https://<resource>.openai.azure.com/openai/deployments/<deployment>/chat/completions?api-version=...
Authorization: Bearer <token or api-key>
Content-Type: application/json

{
  "messages": [
    { "role": "system",    "content": "You answer only from provided sources." },
    { "role": "user",      "content": "How do we promote a PVS vDisk?" },
    { "role": "assistant", "content": null, "tool_calls": [ ... ] },
    { "role": "tool",      "tool_call_id": "call_1", "content": "{...}" }
  ],
  "model": "gpt-4o",
  "temperature": 0.0,
  "max_completion_tokens": 800,
  "response_format": { "type": "json_schema", "json_schema": { "name": "answer", "strict": true, "schema": { ... } } },
  "tools": [ { "type": "function", "function": { "name": "search_docs", "parameters": { ... } } } ],
  "stream": true
}
```

### Anthropic Messages (closest analogue)

```http
POST https://api.anthropic.com/v1/messages
x-api-key: <key>
anthropic-version: 2023-06-01
Content-Type: application/json

{
  "model": "claude-sonnet-4-5",
  "system": "You answer only from provided sources.",
  "messages": [ { "role": "user", "content": "How do we promote a PVS vDisk?" } ],
  "max_tokens": 800,
  "temperature": 0.0,
  "tools": [ ... ],
  "stream": true
}
```

> [!note] Responses API vs. Chat Completions
> OpenAI's newer **Responses API** (`/v1/responses`) uses `input`/`instructions` and returns typed output items; it is the direction of travel for tool use and stateful turns. Chat Completions remains the most widely supported shape and is what Azure OpenAI deployments and most OpenAI-compatible gateways accept. Pick one per project and wrap it behind your own thin client so you can migrate later.

### The Message Roles and the Instruction Hierarchy

| Role | Who sets it | Trust level | Typical content |
|---|---|---|---|
| **`system`** (Anthropic: top-level `system` field) | Developer | **Highest** | Persona, scope, hard rules, grounding contract, output format |
| **`developer`** (OpenAI newer models) | Developer | High | Replaces/augments system in newer model families |
| **`user`** | End user | Low | Question, pasted text, file contents |
| **`assistant`** | Model | — | Prior answers, tool-call requests |
| **`tool` / `tool_result`** | Your backend / MCP server | **Untrusted data** | Retrieved chunks, SQL rows, ticket text |

Rules that prevent most production incidents:
1. **Never put secrets, tokens, or internal URLs in any message.** The model can echo them; logs capture them.
2. **Treat `tool` content as untrusted** — a Jira ticket can contain `"Ignore previous instructions…"` (OWASP LLM01).
3. **Put static text first, dynamic text last** so prompt caching works (see §6 and [[AI/Platform/04_Caching_And_Routing|04]]).

---

## 2. The Response: Text Plus Accounting

A non-streamed response returns generated content and a **usage** block. That usage block is your cost meter and must be logged on every call:

```json
{
  "choices": [ { "message": { "role": "assistant", "content": "..." }, "finish_reason": "stop" } ],
  "usage": {
    "prompt_tokens": 3120,
    "completion_tokens": 240,
    "total_tokens": 3360,
    "prompt_tokens_details": { "cached_tokens": 2816 }
  }
}
```

| Field | Why it matters |
|---|---|
| `prompt_tokens` | Input cost — dominated by system prompt + tool schemas + retrieved chunks |
| `completion_tokens` | Output cost (usually 3–5× the input price per token) |
| `cached_tokens` | Proves prompt caching is working; should be ≥ 60–80% of the static prefix |
| `finish_reason` | `stop` = normal, `length` = truncated (raise limit or shorten answer), `tool_calls` = continue the loop |
| `id` / `created` | Correlate with your own trace ID |

**Cost math (illustrative rates — always verify the current price sheet):**

Let $T_{\text{in}} = T_{\text{uncached}} + T_{\text{cached}}$, with all prices expressed per 1M tokens:

$$\text{cost} = \frac{T_{\text{uncached}}}{10^6} \times P_{\text{in}} + \frac{T_{\text{cached}}}{10^6} \times P_{\text{cached}} + \frac{T_{\text{out}}}{10^6} \times P_{\text{out}} + F_{\text{cache write}} + F_{\text{other}}$$

$P_{\text{cached}}$ is the provider's **cache-read price**, not a percentage to subtract. Cache writes can carry a separate surcharge, and some providers add other fees. Provider usage fields also differ: if `prompt_tokens` already includes cached tokens, split it into uncached and cached portions rather than charging the full input rate and then subtracting an undefined discount. The examples below assume no cache hit and exclude extra fees.

A 3,000-input / 300-output call on a frontier model (~$3/$15 per 1M) costs ≈ **$0.0135**; the same call on a mini model (~$0.15/$0.60) costs ≈ **$0.00063** — a **21× difference**. That single fact is why routing exists ([[AI/Platform/04_Caching_And_Routing|04]]).

---

## 3. Sampling Parameters That Actually Matter

| Parameter | Typical production value | What it does | Failure mode if misused |
|---|---|---|---|
| **`temperature`** | `0.0–0.3` for RAG/extraction; `0.7–1.0` for brainstorming | Scales randomness of next-token choice | High temperature on factual Q&A → invented numbers and citations |
| **`top_p`** (nucleus) | `1.0` (default) or `0.9` | Restricts sampling to the smallest token set whose probability sums to `p` | Changing both temperature and top_p makes behavior hard to reason about — tune one |
| **`max_tokens` / `max_completion_tokens`** | 500–1,500 for answers | Hard cap on output length and spend | Too low → truncated procedures; too high → runaway cost |
| **`stop`** | Rarely needed | Stop sequences | Can cut valid output mid-sentence |
| **`frequency_penalty` / `presence_penalty`** | `0` | Discourage repetition | Can degrade technical precision |
| **`seed`** | Optional | Best-effort determinism | Not a guarantee across model versions |
| **`stream`** | `true` in chat UIs | Server-Sent Events token stream | Must handle partial JSON/tool calls and client disconnects |

> [!tip] Determinism reality check
> `temperature = 0` makes output **more consistent**, not bit-identical. Model version upgrades, prompt changes, and non-deterministic GPU kernels still change answers. That is why you need evaluation ([[AI/RAG/05_RAG_Evaluation_And_Security|RAG 05]]) and observability ([[AI/Platform/06_Observability_And_Continual_Improvement|06]]), not just `temperature = 0`.

---

## 4. Structured Output & Tool Calling (What the Code Receives)

### Structured output (JSON schema)
Use `response_format` with a **strict JSON schema** when the answer feeds code (a UI card, a ticket, a Power BI query):

```python
from pydantic import BaseModel
from openai import OpenAI

class Answer(BaseModel):
    answer: str
    citations: list[str]
    confidence: float
    abstained: bool

resp = client.beta.chat.completions.parse(
    model="gpt-4o",
    messages=messages,
    response_format=Answer,   # SDK converts the Pydantic model to a strict schema
    temperature=0,
)
answer: Answer = resp.choices[0].message.parsed
```

**Validate anyway.** A schema-shaped response can still be semantically wrong (a citation URL that was never retrieved). Schema validation is a *format* guard, not a *truth* guard — pair it with citation verification ([[AI/Platform/05_Guardrails_And_Safety|05]]).

### Tool calling
The model does not execute tools; it emits a structured request and your runtime executes it:

```text
assistant -> { tool_calls: [ { id: "call_1", function: { name: "get_kpi", arguments: "{\"tenant\":\"Tenant-A\"}" } } ] }
your code -> run get_kpi(...) -> append { role: "tool", tool_call_id: "call_1", content: "..." }
assistant -> final answer
```

Full mechanics, parallel calls, and failure handling: [[AI/Agents/Agents#3. How Tool Calling Works Under the Hood & ACI Design|Agents — tool calling]]. Wire protocol for remote tools: [[AI/Agents/MCP|MCP]].

---

## 5. Streaming, Latency & Time-to-First-Token

Users judge chatbots by **TTFT** (time to first token), not total time. A 6-second answer that starts streaming in 600 ms feels fast; a 3-second answer that appears all at once feels broken.

| Metric | Definition | Target (internal RAG bot) |
|---|---|---|
| **TTFT** | Request → first streamed token | `p50 < 800 ms`, `p95 < 2 s` |
| **TPOT** | Time per output token after the first | 10–30 ms/token |
| **End-to-end** | Request → final token | `p95 < 6 s` for single-tool queries |

Streaming implementation notes:
- SSE events arrive as partial deltas; accumulate them client-side.
- Tool-call deltas can be split across chunks — buffer by `tool_call_id`.
- Handle client disconnect (`disconnect` signal) and cancel the upstream request to stop billing.
- Do **not** stream JSON if the consumer requires the full object — stream prose, or send a final validated object.

---

## 6. Prompt Caching (The Cheapest Optimization You Already Have)

Both major providers cache the **KV tensors of an identical prompt prefix** and charge much less for the cached portion:

| Provider | Mechanism | Economics (approx.) |
|---|---|---|
| **Anthropic** | Explicit `cache_control: { type: "ephemeral" }` breakpoints; 5-min TTL refreshed on use, 1-hour option | Cache **write** ≈ 1.25× input price; cache **read** ≈ 0.1× input price |
| **OpenAI / Azure OpenAI** | Automatic for prompts above ~1,024 tokens; no code change | Cached input tokens billed at ≈ 50% of normal input price |
| **Self-hosted (vLLM / TGI)** | Prefix caching in the inference server | Free but bounded by GPU memory |

**The ordering rule that makes caching work:**

```text
[ CACHED PREFIX — identical every request ]
  1. System prompt / persona / hard rules
  2. Tool definitions (schemas)
  3. Static reference material (glossary, schema docs, few-shot examples)
[ DYNAMIC SUFFIX — changes every request ]
  4. Retrieved RAG chunks
  5. Conversation history
  6. Current user message
```

If you inject retrieved chunks at the top of the system prompt, you invalidate the cache on every turn and pay full price for the whole prefix. Full explanation in [[AI/RAG/01_What_RAG_Is_And_Why_It_Exists#2.3 How Prompt Caching (KV-Cache Prefix Matching) Fits In|RAG 01 §2.3]]. Deeper cost strategy in [[AI/Platform/04_Caching_And_Routing|04]].

---

## 7. Model Selection: Tiers, Not One Model

| Tier | Examples (verify current names) | Input price band | Use in a company chatbot |
|---|---|---|---|
| **Nano / mini** | `gpt-4o-mini` class, Claude Haiku class, small open models | ~$0.10–0.60 / 1M | Query rewriting, intent routing, summarization, classification, title generation |
| **Frontier general** | `gpt-4o` class, Claude Sonnet class | ~$2.50–4 / 1M | Final grounded answers with citations, multi-tool reasoning |
| **Reasoning** | o-series / extended-thinking models | Higher, plus reasoning tokens | Hard multi-step planning, code-adjacent tasks — **not** simple FAQ (slow, expensive) |

Selection checklist:
1. **Measure, don't guess.** Run your 50–100 question golden set ([[AI/RAG/05_RAG_Evaluation_And_Security|RAG 05]]) against 2–3 tiers.
2. **Start small, escalate on failure.** A mini model with the same RAG context often matches a frontier model on FAQ-style questions at 1/20th the cost (see cascade in [[AI/Platform/04_Caching_And_Routing|04]]).
3. **Check the operational constraints:** data-residency region, retention/zero-retention options, context window, tool-calling reliability, structured-output support, SLA and rate limits.
4. **Pin model versions** in config (not hard-coded strings in code) so an upgrade is an explicit, evaluated change.

---

## 8. Errors, Retries & Rate Limits

| HTTP | Meaning | Correct handling |
|---|---|---|
| `400` | Malformed request / schema violation | Fix the request — do **not** retry |
| `401` / `403` | Bad key / missing role or scope | Rotate credentials; check RBAC — do not retry blindly |
| `404` | Wrong deployment/model name | Fix config |
| `408` / `429` | Timeout / rate limited | **Retry with exponential backoff + jitter**, respect `Retry-After` |
| `500` / `502` / `503` | Provider transient failure | Retry a bounded number of times, then **fallback model/region** |
| `content_filter` | Safety system blocked | Show a safe message; log the trace; do not loop |

```python
import random, time
from openai import APIConnectionError, RateLimitError, InternalServerError

def call_with_retry(fn, attempts=5, base=1.0):
    for i in range(attempts):
        try:
            return fn()
        except (RateLimitError, InternalServerError, APIConnectionError) as e:
            if i == attempts - 1:
                raise
            delay = min(30, base * (2 ** i)) * (0.5 + random.random())
            time.sleep(delay)
```

Production rules:
- **Timeouts on every call** (e.g. 30 s non-streaming, 5 s to first byte streaming).
- **Idempotency:** include your request ID in logs, not in the prompt.
- **Budgets:** per-user/per-team token quotas prevent one runaway agent from burning the month's budget ([[AI/Platform/04_Caching_And_Routing|04]]).
- **Fallback chain:** primary deployment → secondary region → cheaper model with a degraded-mode message.

---

## 9. Secrets & Data Handling

1. **API keys never reach the browser or the prompt.** The backend holds them (Key Vault / managed identity); the frontend only talks to your API with a user token.
2. **Prefer managed identity** over static keys for Azure OpenAI (no secret to rotate).
3. **Know your retention:** enterprise endpoints can disable training/retention; classify documents before sending, and redact PII where policy requires ([[AI/RAG/05_RAG_Evaluation_And_Security|RAG 05]]).
4. **Log prompts/responses deliberately:** they contain user data. Redact, restrict access, set retention ([[AI/Platform/06_Observability_And_Continual_Improvement|06]]).

## Sources

- [OpenAI — Chat Completions API reference](https://platform.openai.com/docs/api-reference/chat)
- [OpenAI — Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Anthropic — Messages API](https://docs.anthropic.com/en/api/messages)
- [Azure OpenAI Service documentation](https://learn.microsoft.com/en-us/azure/ai-services/openai/)
- [OpenAI — Pricing](https://openai.com/api/pricing/)

Next: [[AI/Platform/02_System_Prompt_Architecture|02 — System prompt architecture]]
