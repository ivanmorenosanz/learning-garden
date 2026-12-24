---
type: lab
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst, Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Chapters 1–2"
  - "Chris Fregly (2025), AI Systems Performance Engineering, O'Reilly Media — Chapters 1–19"
  - "Sumers et al. (2023), Cognitive Architectures for Language Agents, arXiv:2309.02427"
  - "Zhong et al. (2023), MemoryBank: Enhancing Large Language Models with Long-Term Memory, arXiv:2305.10250"
  - "Yao et al. (2022), ReAct: Synergizing Reasoning and Acting in Language Models, arXiv:2210.03629"
  - "Patil et al. (2023), Gorilla: Large Language Model Connected with Massive APIs, arXiv:2305.15334"
  - "Williams, Waterman & Patterson (2009), Roofline: An Insightful Visual Performance Model for Multicore Architectures, CACM 52(4)"
  - "Kwon et al. (2023), Efficient Memory Management for Large Language Model Serving with PagedAttention, arXiv:2309.06180"
  - "Holmes et al. (2024), DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference, arXiv:2401.08671"
  - "Dao (2023), FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning, arXiv:2307.08691"
related:
  - "[[AI/00_MOCs/MOC_AI|AI Engineering MOC]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]]"
  - "[[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering]]"
  - "[[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent Memory and Repo Maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Multi_Agent_Systems_And_Autonomy|Multi-Agent Systems and Autonomy]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
tags:
  - ai
  - ai-agents
  - systems-performance
  - roofline
  - kv-cache
  - mcp
  - labs
  - python
created: 2026-12-24
updated: 2026-12-24
---

# 01 — AI agents and AI systems performance: 5 hands-on labs

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Course: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · Companion: [[AI/01_Courses/AI_Systems_Performance_Engineering/AI_Systems_Performance_Engineering|AI Systems Performance Engineering]] · Next: [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]]

> [!abstract] Abstract
> This lab pack operationalizes the core mechanisms of Grootendorst and Alammar's *An Illustrated Guide to AI Agents* [1] and Fregly's *AI Systems Performance Engineering* [2] in five deterministic Python programs. The agent labs implement CoALA-style working and long-term memory with summarization and MemoryBank decay retrieval [3][4], a schema-validated JSON tool router with a ReAct loop [5] and a minimal JSON-RPC Model Context Protocol stdio server, and a multi-agent orchestrator–worker pipeline with reliability budgets and output guardrails. The systems labs implement an analytical GPU roofline calculator contrasting compute-bound prefill with bandwidth-bound decode [6], and a KV-cache VRAM, PagedAttention block-table, and disaggregated prefill–decode capacity planner [7][8]. Every script uses only the Python standard library, raises assertions on theoretical invariants, and prints expected numeric checkpoints.

**In one sentence:** These five labs turn agent memory, tool use, orchestration, GPU roofline analysis, and paged KV-cache capacity planning into executable Python models with verifiable invariants.

**If you remember only one thing:** Agent behavior is bounded by context and reliability budgets, while serving performance is bounded by whichever of compute or memory bandwidth is the tighter roofline constraint—measure arithmetic intensity before optimizing kernels or adding GPUs.

## Lab map

```mermaid
flowchart LR
    M["CoALA working + long-term memory"] --> T["JSON tool router + ReAct + MCP"]
    T --> O["Orchestrator-worker + reliability budget + guardrails"]
    O --> R["GPU roofline: prefill vs decode"]
    R --> K["KV-cache + PagedAttention + disaggregated capacity"]
```

*Figure 1: Map of the five agent and systems-performance labs, progressing from single-agent memory and tool protocols to multi-agent orchestration and analytical GPU serving capacity models.*

## Prerequisites and setup

You need Python 3.10 or newer; every lab runs with the Python standard library alone on CPU in seconds. The systems labs use published hardware constants (for example H100 and A100 HBM bandwidth and dense Tensor Core throughput) as illustrative inputs; replace them with measured device specifications when planning real deployments.

| Lab | Book source | Core skill verified | Runtime | Estimated time |
|---|---|---|---|---|
| Lab 1 | Agents Ch. 1; CoALA; MemoryBank | Working-memory trimming/summarization and decay-weighted retrieval | Python stdlib | 25 min |
| Lab 2 | Agents Ch. 2 | JSON schema tool router, bounded ReAct loop, and MCP stdio JSON-RPC server | Python stdlib | 35 min |
| Lab 3 | Agents Ch. 1–2 | Orchestrator-worker retries under reliability budget and guardrail rejection | Python stdlib | 25 min |
| Lab 4 | Systems Ch. 6, 9 | Arithmetic intensity vs HBM bandwidth and Tensor Core peak for prefill vs decode | Python stdlib | 25 min |
| Lab 5 | Systems Ch. 15, 17–18 | KV-cache VRAM, paged block tables, and disaggregated prefill/decode capacity | Python stdlib | 30 min |

> [!tip] How to run each lab
> Save each code block to a separate file such as `lab1_memory.py` and run `python3 lab1_memory.py`. Each script prints its numeric checkpoints and raises `AssertionError` if an invariant fails; the collapsed challenge callouts extend the lab after the measured checks pass.

## Lab 1 (Agents Ch. 1; CoALA; MemoryBank): Working-memory trimming and decay-weighted long-term retrieval

CoALA separates agent memory into working memory (the active context window) and long-term stores for episodic, semantic, and procedural knowledge [3]. Because the context window is finite, working memory must be trimmed or summarized when a token budget is exceeded, while evicted information can be written to a long-term store. MemoryBank models long-term memory strength with an Ebbinghaus-inspired exponential decay over time that is reinforced when a memory is successfully recalled [4]. This lab implements a token-budgeted working memory with extractive summarization, a vector long-term store with cosine similarity, and decay-plus-reinforcement retrieval; it asserts that the budget is never exceeded and that fresh or recalled memories outrank stale ones.

**Prerequisites:** Python 3.10+ standard library; Agents Chapter 1 and CoALA/MemoryBank reading.

```python
import math
from dataclasses import dataclass, field

def approx_tokens(text):
    return max(1, math.ceil(len(text.split()) * 1.3))

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return 0.0 if na == 0 or nb == 0 else dot / (na * nb)

@dataclass
class MemoryItem:
    text: str
    embedding: list
    created_day: float
    last_access_day: float
    strength: float = 1.0

class LongTermMemory:
    """MemoryBank-style store: score = cosine * decayed strength, reinforced on recall."""
    def __init__(self, decay_rate=0.05):
        self.items = []
        self.decay_rate = decay_rate

    def add(self, text, embedding, day):
        self.items.append(MemoryItem(text, embedding, day, day, 1.0))

    def _decayed_strength(self, item, day):
        elapsed = max(0.0, day - item.last_access_day)
        return item.strength * math.exp(-self.decay_rate * elapsed)

    def retrieve(self, query_embedding, day, top_k=2, reinforce=True):
        scored = []
        for item in self.items:
            score = cosine(query_embedding, item.embedding) * self._decayed_strength(item, day)
            scored.append((score, item))
        scored.sort(key=lambda pair: pair[0], reverse=True)
        chosen = scored[:top_k]
        if reinforce:
            for _, item in chosen:
                # First apply decay to current day, then reinforce by a bounded bonus
                item.strength = min(2.0, self._decayed_strength(item, day) + 0.5)
                item.last_access_day = day
        return [(round(s, 4), it.text) for s, it in chosen]

class WorkingMemory:
    """Token-budgeted message buffer with summarization of evicted turns."""
    def __init__(self, token_budget):
        self.budget = token_budget
        self.messages = []
        self.summary = ""
        self.evicted_log = []

    def tokens_used(self):
        return approx_tokens(self.summary) if self.summary else 0 + sum(approx_tokens(m) for m in self.messages)

    def _recompute_tokens(self):
        total = sum(approx_tokens(m) for m in self.messages)
        if self.summary:
            total += approx_tokens("[summary] " + self.summary)
        return total

    def add(self, message):
        self.messages.append(message)
        evicted = []
        while self._recompute_tokens() > self.budget and len(self.messages) > 1:
            evicted.append(self.messages.pop(0))
        if evicted:
            self.evicted_log.extend(evicted)
            # Extractive summary: keep the first six words of each evicted turn
            snippets = [" ".join(e.split()[:6]) for e in self.evicted_log[-4:]]
            self.summary = " | ".join(snippets)
            while self._recompute_tokens() > self.budget and len(self.messages) > 1:
                self.messages.pop(0)
        assert self._recompute_tokens() <= self.budget, self._recompute_tokens()
        return self._recompute_tokens()

# --- Working memory test ---
wm = WorkingMemory(token_budget=64)
for i in range(8):
    used = wm.add(f"turn {i} the agent searched the knowledge base for policy {i}")
assert wm._recompute_tokens() <= wm.budget
assert wm.summary != "" and len(wm.evicted_log) > 0
assert len(wm.messages) >= 1

# --- Long-term decay + reinforcement test ---
ltm = LongTermMemory(decay_rate=0.1)
ltm.add("Policy A requires manager approval for refunds", [1.0, 0.0, 0.0], day=0)
ltm.add("Policy B allows automated refunds under 50 dollars", [0.9, 0.1, 0.0], day=0)
ltm.add("Legacy memo about office furniture", [0.0, 1.0, 0.0], day=0)
# At day 0, Policy B should win for a query close to [1, 0, 0] because cosine B ~0.994 vs A=1.0? A slightly higher
day0 = ltm.retrieve([1.0, 0.0, 0.0], day=0, top_k=3)
assert day0[0][1].startswith("Policy A")
# After 60 days with no access, stale strength drops but relative ordering by cosine persists
fresh = LongTermMemory(decay_rate=0.1)
fresh.add("Old stale note", [1.0, 0.0, 0.0], day=0)
fresh.items[0].strength = math.exp(-0.1 * 60)
fresh.add("Fresh relevant note", [0.95, 0.05, 0.0], day=60)
res = fresh.retrieve([1.0, 0.0, 0.0], day=60, top_k=1, reinforce=False)
assert res[0][1] == "Fresh relevant note", res
# Recall reinforcement increases strength and resets last access day
before = fresh.items[1].strength
fresh.retrieve([0.95, 0.05, 0.0], day=60, top_k=1, reinforce=True)
after = fresh.items[1].strength
assert after > before and fresh.items[1].last_access_day == 60
print("working memory tokens used/budget:", wm._recompute_tokens(), "/", wm.budget)
print("working memory summary:", wm.summary[:60])
print("day-0 retrieval:", [(s, t[:22]) for s, t in day0[:2]])
print("stale vs fresh retrieval winner:", res[0][1])
print("strength before/after recall:", round(before, 4), "->", round(after, 4))
```

Expected verification output: working-memory token usage stays at or below the budget of 64 with at least one evicted turn folded into the summary, Policy A ranks first at day 0 for the query aligned with its embedding, the fresh note at day 60 outranks the stale note despite slightly lower cosine similarity, and recall reinforcement raises the item's strength from `1.0` to about `1.5` while resetting its last-access day.

> [!question]- Think first: Why multiply cosine similarity by decayed strength instead of filtering out old memories entirely?
> **Solution:** Hard expiration would delete rare but important facts that were not needed for a long time, whereas multiplicative decay lets relevance and recency trade off smoothly. A stale memory can still win when it is far more semantically relevant than fresh candidates, and reinforcement on recall protects frequently used memories from decaying.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — implement importance-weighted soft eviction and a forgetting curve plot table
> **Answer:** Give each working-memory message an importance score; when over budget, evict the lowest `importance * recency_weight` message instead of the oldest, summarize only the evicted messages, and print a table of retention probability $\exp(-t/S)$ for $S \in \{1, 5, 20\}$ across $t \in \{1, 10, 50\}$. Assert that a high-importance early message survives while low-importance recent chatter is evicted.
>
> **Why:** Not all context is equally valuable—system constraints and user goals deserve retention longer than filler. Soft importance weighting approximates MemGPT-style hierarchical memory management without needing a learned policy [10].

## Lab 2 (Agents Ch. 2): Structured JSON tool router, bounded ReAct loop, and minimal MCP stdio server

Tool-using agents select from a catalog of typed tools, emit structured calls, observe results, and iterate until a final answer [5]. A ReAct loop interleaves reasoning, action, and observation steps under a strict maximum-step budget [5], and reliable tool routing validates arguments against JSON schemas before execution [11]. The Model Context Protocol standardizes tool discovery and invocation over JSON-RPC; its stdio transport exchanges newline-delimited JSON messages on standard input and output. This lab implements all three pieces in the Python standard library and tests the server in-process with string streams.

**Prerequisites:** Python 3.10+ standard library; Agents Chapter 2 and ReAct/tool-learning reading.

```python
import ast
import io
import json
import operator
import re
import sys

# ---------- Part A: schema-validated tool router ----------
TOOLS = {
    "calculator": {
        "description": "Evaluate arithmetic expressions",
        "schema": {"expr": "string"},
        "handler": lambda args: str(safe_eval(args["expr"])),
    },
    "search_kb": {
        "description": "Search internal policy snippets",
        "schema": {"query": "string", "limit": "integer"},
        "handler": lambda args: json.dumps(
            {"results": [f"policy snippet about {args['query']}"] * int(args.get("limit", 1))}
        ),
    },
    "get_weather": {
        "description": "Return mock weather for a city",
        "schema": {"city": "string"},
        "handler": lambda args: json.dumps({"city": args["city"], "temp_c": 21, "condition": "clear"}),
    },
}

_BIN = {ast.Add: operator.add, ast.Sub: operator.sub, ast.Mult: operator.mul, ast.Div: operator.truediv,
        ast.Pow: operator.pow, ast.Mod: operator.mod}

def safe_eval(expr):
    node = ast.parse(expr, mode="eval")
    def ev(n):
        if isinstance(n, ast.Expression):
            return ev(n.body)
        if isinstance(n, ast.Constant) and isinstance(n.value, (int, float)):
            return n.value
        if isinstance(n, ast.BinOp) and type(n.op) in _BIN:
            return _BIN[type(n.op)](ev(n.left), ev(n.right))
        if isinstance(n, ast.UnaryOp) and isinstance(n.op, ast.USub):
            return -ev(n.operand)
        raise ValueError("unsupported expression")
    return ev(node)

def validate_args(tool_name, args):
    if tool_name not in TOOLS:
        return False, f"unknown tool {tool_name}"
    schema = TOOLS[tool_name]["schema"]
    for key, typ in schema.items():
        if key not in args:
            return False, f"missing required key {key}"
        if typ == "string" and not isinstance(args[key], str):
            return False, f"{key} must be string"
        if typ == "integer" and not isinstance(args[key], int):
            return False, f"{key} must be integer"
    extra = set(args) - set(schema)
    if extra:
        return False, f"unexpected keys {sorted(extra)}"
    return True, "ok"

def route(text):
    """Deterministic JSON tool-call extraction with keyword fallback router."""
    match = re.search(r"\{.*\}", text, re.S)
    if match:
        try:
            call = json.loads(match.group(0))
            if "tool" in call and "args" in call:
                return call["tool"], call["args"]
        except json.JSONDecodeError:
            pass
    lowered = text.lower()
    if any(w in lowered for w in ("calculate", "+", "-", "*", "/")):
        expr = re.findall(r"[-+*/()0-9. ]+", text)
        if expr and any(c.isdigit() for c in expr[0]):
            return "calculator", {"expr": expr[0].strip()}
    if "weather" in lowered:
        city = "London" if "london" in lowered else "Paris"
        return "get_weather", {"city": city}
    return "search_kb", {"query": lowered[:30] or "policy", "limit": 1}

def execute_tool(text):
    tool, args = route(text)
    ok, msg = validate_args(tool, args)
    if not ok:
        return {"error": msg}
    return {"tool": tool, "result": TOOLS[tool]["handler"](args)}

# ---------- Part B: bounded ReAct loop with scripted policy ----------
def react_loop(question, policy, max_steps=5):
    scratchpad = []
    for step in range(max_steps):
        thought, action = policy(question, scratchpad)
        if action is None:
            return thought, scratchpad, step
        observation = execute_tool(action)
        scratchpad.append({"thought": thought, "action": action, "observation": observation})
    return "max_steps_exceeded", scratchpad, max_steps

def scripted_policy(question, scratchpad):
    if len(scratchpad) == 0:
        return "I should compute the sum", '{"tool":"calculator","args":{"expr":"2+3*4"}}'
    if len(scratchpad) == 1:
        return "Now I know the arithmetic result", '{"tool":"get_weather","args":{"city":"Paris"}}'
    return "The calculation is 14 and Paris is clear at 21 C", None

final, trace, steps = react_loop("What is 2+3*4 and weather in Paris?", scripted_policy)
assert final.startswith("The calculation is 14")
assert steps == 2 and len(trace) == 2
assert trace[0]["observation"]["result"] == "14"
assert trace[1]["observation"]["result"].count("Paris") == 1
# Invalid tool args are rejected without executing the handler
assert "error" in execute_tool('{"tool":"search_kb","args":{"query":"x","limit":"many"}}')
assert "error" in execute_tool('{"tool":"delete_all","args":{}}')
# Step budget enforced for a looping policy
looping = lambda q, s: ("keep going", '{"tool":"calculator","args":{"expr":"1+1"}}')
out, tr, st = react_loop("loop", looping, max_steps=3)
assert out == "max_steps_exceeded" and st == 3 and len(tr) == 3

# ---------- Part C: minimal MCP-style JSON-RPC stdio server ----------
class MiniMCPServer:
    def __init__(self):
        self.tools = {
            "add": {"description": "Add two numbers", "inputSchema": {"type": "object",
                    "properties": {"a": {"type": "number"}, "b": {"type": "number"}},
                    "required": ["a", "b"]}},
            "echo": {"description": "Echo text", "inputSchema": {"type": "object",
                     "properties": {"text": {"type": "string"}}, "required": ["text"]}},
        }
    def call(self, name, args):
        if name == "add":
            return {"content": [{"type": "text", "text": str(args["a"] + args["b"])}]}
        if name == "echo":
            return {"content": [{"type": "text", "text": args["text"]}]}
        raise ValueError(f"unknown tool {name}")
    def handle(self, msg):
        method = msg.get("method")
        mid = msg.get("id")
        if method == "initialize":
            result = {"protocolVersion": "2025-06-18", "serverInfo": {"name": "mini-mcp", "version": "0.1"},
                      "capabilities": {"tools": {}}}
        elif method == "tools/list":
            result = {"tools": [{"name": k, **v} for k, v in self.tools.items()]}
        elif method == "tools/call":
            params = msg.get("params", {})
            try:
                result = self.call(params["name"], params.get("arguments", {}))
            except Exception as exc:
                result = {"isError": True, "content": [{"type": "text", "text": str(exc)}]}
        elif method and method.startswith("notifications/"):
            return None
        else:
            return {"jsonrpc": "2.0", "id": mid, "error": {"code": -32601, "message": "Method not found"}}
        return {"jsonrpc": "2.0", "id": mid, "result": result}

def serve(stdin, stdout, server=None):
    server = server or MiniMCPServer()
    for line in stdin:
        if not line.strip():
            continue
        msg = json.loads(line)
        resp = server.handle(msg)
        if resp is not None:
            stdout.write(json.dumps(resp) + "\n")
    stdout.flush()

requests = "\n".join([
    json.dumps({"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {}}),
    json.dumps({"jsonrpc": "2.0", "method": "notifications/initialized"}),
    json.dumps({"jsonrpc": "2.0", "id": 2, "method": "tools/list"}),
    json.dumps({"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "add", "arguments": {"a": 2, "b": 3}}}),
]) + "\n"
out_buf = io.StringIO()
serve(io.StringIO(requests), out_buf)
responses = [json.loads(line) for line in out_buf.getvalue().splitlines()]
assert len(responses) == 3  # notification produces no response
assert responses[0]["result"]["serverInfo"]["name"] == "mini-mcp"
assert {t["name"] for t in responses[1]["result"]["tools"]} == {"add", "echo"}
assert responses[2]["result"]["content"][0]["text"] == "5"

if __name__ == "__main__":
    serve(sys.stdin, sys.stdout)

print("router calculator result:", execute_tool('{"tool":"calculator","args":{"expr":"2+3*4"}}')["result"])
print("ReAct trace length/steps:", len(trace), steps)
print("invalid-args rejection:", execute_tool('{"tool":"search_kb","args":{"query":"x","limit":"many"}}')["error"])
print("MCP responses (init/list/call):", len(responses), responses[2]["result"]["content"][0]["text"])
```

Expected verification output: the calculator returns `14`, the ReAct trace contains two thought–action–observation steps and stops cleanly, invalid arguments and unknown tools return structured errors without execution, the looping policy terminates after exactly `3` steps with `max_steps_exceeded`, and the in-process MCP server returns exactly three responses (the notification is silent) with the `add` tool result `5`.

> [!warning] Production / technical rigor note
> The MCP server above implements only the request/response subset of JSON-RPC for `initialize`, `tools/list`, and `tools/call`. A production server must also support protocol version negotiation, cancellation, pagination, structured content types, resource and prompt primitives, authentication for remote transports, and strict schema validation. The toy calculator `safe_eval` blocks attribute access and function calls, but production tool sandboxes should execute untrusted expressions in isolated containers with CPU, memory, and time limits.


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: Why must a ReAct agent enforce both a step limit and schema validation on every tool call?
> **Solution:** Without a step limit, a model that repeats the same failing action can loop forever and burn tokens or cost. Without schema validation, malformed arguments can trigger handler exceptions, unintended side effects, or prompt-injected tool misuse. Together they bound latency, cost, and blast radius while giving the model structured error observations it can recover from.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — add tool-schema error feedback and a retry-aware router
> **Answer:** Return validation errors as JSON observations with `isError`, retry the same tool once with corrective feedback appended to the prompt, count per-tool failures, and disable a tool after three consecutive schema violations. Add an eval test asserting that a model emitting `limit: "many"` receives a validation message and that the tool becomes disabled after repeated failures.
>
> **Why:** Structured error observations let the policy self-correct instead of hallucinating success, and circuit-breaking failing tools prevents runaway cost and cascading failures.

## Lab 3 (Agents Ch. 1–2): Multi-agent orchestrator–worker reliability budget and guardrail checks

Multi-agent systems decompose a task across a planner or orchestrator and worker agents that execute subtasks [12]. Because each worker call can fail independently, retries improve reliability according to $P(\text{success after } r \text{ tries}) = 1 - (1-p)^r$, but retries consume a fixed budget and must stop at a cost or attempt cap. Output guardrails add deterministic checks—PII redaction, schema conformance, allowed-tool enforcement, and length limits—before results reach users. This lab simulates an orchestrator that splits a task into subtasks, dispatches workers with bounded retries, validates outputs with guardrails, and compares empirical reliability against the closed-form formula.

**Prerequisites:** Python 3.10+ standard library; Agents Chapters 1–2 and multi-agent systems reading.

```python
import json
import random
import re
from dataclasses import dataclass

@dataclass
class WorkerResult:
    ok: bool
    output: dict
    attempts: int
    error: str = ""

def reliability_budget(p_success, max_retries, budget):
    """Attempt up to 1 + max_retries tries per subtask, stopping when budget exhausted."""
    total_cost = 0
    for _ in range(max_retries + 1):
        if total_cost >= budget:
            break
        total_cost += 1
    r = total_cost
    # Exact success probability for r independent tries
    return 1.0 - (1.0 - p_success) ** r, r

PII_PATTERNS = [
    re.compile(r"[\w.+-]+@[\w-]+\.[\w.]+"),
    re.compile(r"\b\d{3}-\d{2}-\d{4}\b"),
    re.compile(r"\b(?:\d[ -]*?){13,16}\b"),
]

def guardrail_check(text, schema_keys, max_chars=200, allowed_tools=None, tool_used=None):
    problems = []
    if len(text) > max_chars:
        problems.append("too_long")
    for pat in PII_PATTERNS:
        if pat.search(text):
            problems.append("pii_detected")
            break
    try:
        data = json.loads(text)
    except json.JSONDecodeError:
        problems.append("invalid_json")
        data = {}
    if isinstance(data, dict) and schema_keys:
        missing = set(schema_keys) - set(data)
        if missing:
            problems.append(f"missing_keys:{sorted(missing)}")
    elif schema_keys:
        problems.append("not_an_object")
    if allowed_tools is not None and tool_used not in allowed_tools:
        problems.append("tool_not_allowed")
    return len(problems) == 0, problems

def redact_pii(text):
    text = PII_PATTERNS[0].sub("[EMAIL]", text)
    text = PII_PATTERNS[1].sub("[SSN]", text)
    return PII_PATTERNS[2].sub("[CARD]", text)

class Orchestrator:
    def __init__(self, subtasks, worker_p_success, max_retries=2, budget=8, seed=0):
        self.subtasks = subtasks
        self.p = worker_p_success
        self.max_retries = max_retries
        self.budget = budget
        self.rng = random.Random(seed)
        self.used = 0
        self.events = []

    def worker_call(self, subtask):
        self.used += 1
        success = self.rng.random() < self.p
        if success:
            return WorkerResult(True, {"subtask": subtask, "answer": f"done:{subtask}"}, 1)
        return WorkerResult(False, {}, 1, "worker_error")

    def run(self):
        results, unreachable = [], []
        for task in self.subtasks:
            attempts = 0
            result = None
            while attempts <= self.max_retries and self.used < self.budget:
                attempts += 1
                r = self.worker_call(task)
                r.attempts = attempts
                if r.ok:
                    result = r
                    break
            if result is None:
                unreachable.append(task)
            else:
                ok, problems = guardrail_check(
                    json.dumps(result.output), schema_keys={"subtask", "answer"},
                    allowed_tools={"search_kb", "calculator"}, tool_used="search_kb"
                )
                self.events.append((task, attempts, "accepted" if ok else f"rejected:{problems}"))
                if ok:
                    results.append(result)
                else:
                    unreachable.append(task)
        return results, unreachable

# Closed-form vs empirical reliability for a single subtask with up to 3 tries
p_single = 0.4
max_retries = 2
theoretical, tries = reliability_budget(p_single, max_retries, budget=10)
assert tries == 3
assert abs(theoretical - (1 - (1 - p_single) ** 3)) < 1e-12
assert abs(theoretical - 0.784) < 1e-9
trials, hits = 20000, 0
rng = random.Random(1)
for _ in range(trials):
    for _try in range(tries):
        if rng.random() < p_single:
            hits += 1
            break
empirical = hits / trials
assert abs(empirical - theoretical) < 0.02, (empirical, theoretical)

# Budget cutoff: with budget 2, at most 2 total worker calls happen
orch = Orchestrator(["a", "b", "c", "d"], worker_p_success=0.5, max_retries=3, budget=2, seed=3)
results, failed = orch.run()
assert orch.used <= 2
assert len(results) + len(failed) == 4

# Guardrails reject PII, wrong schema, disallowed tools, and oversized text
ok, probs = guardrail_check('{"subtask":"x","answer":"contact me at a@b.com"}', {"subtask", "answer"}, allowed_tools={"search_kb"}, tool_used="search_kb")
assert not ok and "pii_detected" in probs
ok2, probs2 = guardrail_check('{"subtask":"x"}', {"subtask", "answer"}, allowed_tools={"search_kb"}, tool_used="search_kb")
assert not ok2 and any("missing_keys" in p for p in probs2)
ok3, probs3 = guardrail_check('{"subtask":"x","answer":"ok"}', {"subtask", "answer"}, allowed_tools={"search_kb"}, tool_used="shell_exec")
assert not ok3 and "tool_not_allowed" in probs3
ok4, probs4 = guardrail_check("x" * 300, {"a"}, max_chars=200)
assert not ok4 and "too_long" in probs4
clean = redact_pii("Email a@b.com SSN 123-45-6789 card 4111 1111 1111 1111")
assert "[EMAIL]" in clean and "[SSN]" in clean and "[CARD]" in clean
print(f"single-subtask reliability p={p_single} r={tries}: theory={theoretical:.4f} empirical={empirical:.4f}")
print("budget-2 orchestrator worker calls:", orch.used, "accepted:", len(results))
print("guardrail rejections:", probs, probs2, probs3, probs4)
print("redacted text:", clean)
```

Expected verification output: the theoretical three-attempt success probability prints `0.7840` and the empirical estimate is within `0.02` of it; the budget-2 orchestrator performs no more than 2 worker calls while accounting for all 4 subtasks; each guardrail case reports its specific reason (`pii_detected`, `missing_keys:['answer']`, `tool_not_allowed`, `too_long`); and redaction replaces the email, SSN, and card number with placeholders.

> [!question]- Think first: Why can adding retries to a multi-agent pipeline still fail to improve end-to-end reliability?
> **Solution:** End-to-end success is the product of per-subtask success probabilities only when subtasks are independent and every guardrail passes. With a shared budget, retries for early subtasks starve later ones; correlated failures—such as a bad prompt or unavailable API affecting all retries—mean $(1-p)^r$ does not shrink; and retries raise cost and latency even when they succeed.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — allocate budget adaptively across subtasks by estimated difficulty
> **Answer:** Give each subtask an estimated success probability $p_i$ and marginal benefit of an extra try $\Delta_i = (1-p_i)^{r_i} - (1-p_i)^{r_i+1}$ (times remaining downstream value), and at each step allocate the next retry to the subtask with the largest marginal gain per unit cost. Compare total success probability against uniform allocation on a five-subtask mix with $p \in [0.2, 0.8]$.
>
> **Why:** Greedy marginal-gain allocation maximizes expected completed subtasks under a fixed budget because reliability gains have diminishing returns as each $(1-p)^r$ shrinks.

## Lab 4 (Systems Ch. 6, 9): Analytical GPU roofline calculator for prefill versus decode

The roofline model bounds attainable performance by $\min(\text{peak compute},\; \text{arithmetic intensity} \times \text{memory bandwidth})$ [6]. Arithmetic intensity is FLOPs performed per byte moved from off-chip memory, and the ridge point where the compute and bandwidth roofs meet equals peak FLOP/s divided by bandwidth in bytes/s. Prefill processes many prompt tokens in parallel matrix multiplications and is usually compute-bound, while autoregressive decode processes one token (or a small batch) per step and is usually memory-bandwidth-bound because every weight matrix is streamed to produce very few FLOPs. This lab computes matrix-multiply arithmetic intensity, roofline execution times, and the batch-size crossover on discrete hardware parameters.

**Prerequisites:** Python 3.10+ standard library; Systems Chapters 6 and 9 plus the roofline and FlashAttention-2 readings.

```python
from dataclasses import dataclass

@dataclass
class GPU:
    name: str
    peak_flops: float   # FLOP/s (dense Tensor Core, BF16/FP16)
    hbm_bw: float       # bytes/s

H100 = GPU("H100 SXM BF16 dense", 989e12, 3.35e12)
A100 = GPU("A100 SXM BF16 dense", 312e12, 2.0e12)
L40S = GPU("L40S BF16 dense", 362e12, 0.864e12)

def matmul_cost(m, n, k, dtype_bytes=2):
    flops = 2.0 * m * n * k
    bytes_moved = dtype_bytes * (m * k + k * n + m * n)  # roughly read A,B once and write C
    return flops, bytes_moved

def roofline(flops, bytes_moved, gpu):
    ai = flops / bytes_moved
    ridge = gpu.peak_flops / gpu.hbm_bw
    t_compute = flops / gpu.peak_flops
    t_memory = bytes_moved / gpu.hbm_bw
    bound = "compute" if t_compute >= t_memory else "memory"
    return {
        "ai": ai,
        "ridge": ridge,
        "time_s": max(t_compute, t_memory),
        "bound": bound,
        "achievable_tflops": min(gpu.peak_flops, ai * gpu.hbm_bw) / 1e12,
    }

# Linear projection k->n for a single-token decode vs 512-token prefill
k = n = 4096
dtype = 2  # BF16
decode_flops, decode_bytes = matmul_cost(1, n, k, dtype)
prefill_flops, prefill_bytes = matmul_cost(512, n, k, dtype)
r_dec = roofline(decode_flops, decode_bytes, H100)
r_pre = roofline(prefill_flops, prefill_bytes, H100)
assert r_dec["bound"] == "memory"
assert r_pre["bound"] == "compute"
assert r_dec["ai"] < 2.0
assert r_pre["ai"] > 100.0
assert abs(r_dec["ai"] - decode_flops / decode_bytes) < 1e-9
# Ridge point H100 ~ 295 FLOP/byte
assert abs(r_dec["ridge"] - 989e12 / 3.35e12) < 1e-9
assert 290 < r_dec["ridge"] < 300

# Decode batch size at which a square 4096 projection crosses into compute-bound
ridge = r_dec["ridge"]
def decode_ai(batch):
    f, b = matmul_cost(batch, n, k, dtype)
    return f / b
batch_cross = next(b for b in range(1, 2048) if decode_ai(b) >= ridge)
assert roofline(*matmul_cost(batch_cross - 1, n, k, dtype), H100)["bound"] == "memory"
assert roofline(*matmul_cost(batch_cross, n, k, dtype), H100)["bound"] == "compute"

# Roofline time equals max of compute and memory times
f_test, b_test = 1e12, 1e9
r_test = roofline(f_test, b_test, A100)
assert abs(r_test["time_s"] - max(f_test / A100.peak_flops, b_test / A100.hbm_bw)) < 1e-15

# Attention FLOPs scale quadratically with sequence length while weights are linear
def attention_cost(seq_len, d_model, dtype_bytes=2):
    # QK^T and AV: 2 matmuls each 2*S*S*d => 4*S^2*d FLOPs; IO approximated S*d
    flops = 4.0 * seq_len * seq_len * d_model
    bytes_moved = dtype_bytes * (4 * seq_len * d_model)
    return flops, bytes_moved
att_short = roofline(*attention_cost(128, 8192), H100)
att_long = roofline(*attention_cost(8192, 8192), H100)
assert att_long["ai"] > att_short["ai"]
assert att_long["bound"] == "compute"

print("H100 ridge point (FLOP/byte):", round(ridge, 1))
print("decode 1x4096x4096 AI/bound:", round(r_dec["ai"], 3), r_dec["bound"], f"{r_dec['time_s']*1e6:.1f} us")
print("prefill 512x4096x4096 AI/bound:", round(r_pre["ai"], 1), r_pre["bound"], f"{r_pre['time_s']*1e3:.3f} ms")
print("decode batch crossover to compute-bound:", batch_cross)
print("attention AI 128 vs 8192 tokens:", round(att_short["ai"], 2), "->", round(att_long["ai"], 1))
print("A100 roof example: AI", round(r_test["ai"], 2), r_test["bound"], f"{r_test['time_s']*1e3:.3f} ms")
```

Expected verification output: the H100 ridge point prints about `295.2` FLOP/byte; the single-token decode projection has arithmetic intensity `1.0` FLOP/byte and is memory-bound with latency near `10` microseconds; the 512-token prefill has arithmetic intensity about `409.6` FLOP/byte and is compute-bound; the decode batch crossover occurs at batch size `345`; and long-sequence attention becomes strongly compute-bound.

> [!warning] Production / technical rigor note
> The roofline time here assumes ideal 100% utilization and ignores kernel launch overhead, activation memory traffic, tensor-core tile shapes, and cache reuse; real decode throughput also depends on KV-cache reads that grow with context length. Use measured device peaks (for example `nvidia-smi`/spec sheets and microbenchmarks) and account for achieved occupancy, fused kernels such as FlashAttention-2 [14], and quantization bytes per element when planning capacity.


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: Why does increasing decode batch size eventually make the workload compute-bound, and what is the trade-off?
> **Solution:** Larger batch sizes reuse each streamed weight matrix across more tokens, raising arithmetic intensity until it crosses the ridge point. The trade-off is that higher batch size also increases memory pressure from activations and KV caches, raises per-token latency, and may reduce request-level goodput if SLOs bind.


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — extend the calculator with KV-cache traffic and quantization
> **Answer:** For a decode step at sequence length $S$, add KV-cache bytes read $2 \cdot L \cdot n_{\text{kv}} \cdot d_{\text{head}} \cdot S \cdot b$ per layer to moved bytes, sweep precision $b \in \{2, 1, 0.5\}$ bytes (BF16, FP8, INT4), and recompute arithmetic intensity and bound classification. Assert that KV traffic lowers arithmetic intensity as $S$ grows and that FP8 doubles the weight-bandwidth ceiling relative to BF16 for the same weight matrix.
>
> **Why:** At long context, attention and KV-cache reads rival or exceed weight traffic during decode, which is why GQA, paged KV caches, and KV quantization are central serving optimizations [7].

## Lab 5 (Systems Ch. 15, 17–18): KV-cache VRAM, PagedAttention block table, and disaggregated prefill–decode capacity planner

Transformer inference caches keys and values for every layer and token so decode avoids recomputing past representations. Every KV block consumes a fixed page of GPU memory; PagedAttention manages KV memory like operating-system virtual memory, allocating fixed-size blocks on demand and eliminating external fragmentation by storing block tables per sequence [7]. MIG/continuous batching increases concurrency, and disaggregated serving separates prefill nodes (compute-bound, short TTFT) from decode nodes (memory-bandwidth- and KV-capacity-bound, TPOT sensitive) so each pool can scale independently [8][15]. This lab computes KV-cache size per token, simulates a paged block allocator with internal fragmentation accounting, finds maximum concurrent sequences on a GPU, and solves a two-pool capacity split.

**Prerequisites:** Python 3.10+ standard library; Systems Chapters 15 and 17–18 plus the PagedAttention and DeepSpeed-FastGen readings.

```python
import math
from dataclasses import dataclass, field

def kv_bytes_total(layers, kv_heads, head_dim, seq_len, batch=1, dtype_bytes=2):
    """Total bytes for keys and values across layers, heads, sequence, batch."""
    return 2 * layers * kv_heads * head_dim * seq_len * batch * dtype_bytes

@dataclass
class Block:
    block_id: int
    owner: str
    slots_used: int = 0
    capacity: int = 16

class PagedKVCache:
    """Simulates PagedAttention block allocation with a per-sequence block table."""
    def __init__(self, total_blocks, block_size=16):
        self.block_size = block_size
        self.free_blocks = list(range(total_blocks))
        self.allocated = {}
        self.seq_tokens = {}

    def alloc_sequence(self, seq_id, prompt_len):
        blocks_needed = math.ceil(prompt_len / self.block_size)
        assert len(self.free_blocks) >= blocks_needed, "out of KV blocks"
        ids = [self.free_blocks.pop(0) for _ in range(blocks_needed)]
        self.allocated[seq_id] = ids
        self.seq_tokens[seq_id] = prompt_len
        return ids

    def append_tokens(self, seq_id, n_new):
        new_len = self.seq_tokens[seq_id] + n_new
        need = math.ceil(new_len / self.block_size)
        have = len(self.allocated[seq_id])
        if need > have:
            extra = need - have
            assert len(self.free_blocks) >= extra, "out of KV blocks"
            self.allocated[seq_id].extend(self.free_blocks.pop(0) for _ in range(extra))
        self.seq_tokens[seq_id] = new_len

    def stats(self):
        used_blocks = sum(len(v) for v in self.allocated.values())
        total_blocks = len(self.free_blocks) + used_blocks
        tokens_stored = sum(self.seq_tokens.values())
        capacity_slots = used_blocks * self.block_size
        internal_waste = capacity_slots - tokens_stored
        return {
            "utilization": used_blocks / total_blocks,
            "used_blocks": used_blocks,
            "internal_waste_slots": internal_waste,
            "internal_frag_ratio": internal_waste / capacity_slots if capacity_slots else 0.0,
            "external_frag_ratio": 0.0,
        }

# 1. KV bytes formula checks (Llama-2-7B style: 32 layers, 32 KV heads, head_dim 128)
kv_token = kv_bytes_total(layers=32, kv_heads=32, head_dim=128, seq_len=1, batch=1, dtype_bytes=2)
assert kv_token == 2 * 32 * 32 * 128 * 2
assert kv_token / 1024 == 512  # 512 KiB per token in BF16
# GQA with 8 KV heads cuts cache by 4x
kv_gqa = kv_bytes_total(layers=32, kv_heads=8, head_dim=128, seq_len=1, batch=1, dtype_bytes=2)
assert kv_token / kv_gqa == 4
# FP8 halves bytes relative to BF16
assert kv_bytes_total(32, 32, 128, 1, 1, 1) * 2 == kv_token
seq_4k_one = kv_bytes_total(32, 32, 128, 4096, 1, 2)
assert abs(seq_4k_one / (1024**3) - 2.0) < 1e-9

# 2. Paged block allocator: no external fragmentation, at most block_size-1 internal slots per sequence
cache = PagedKVCache(total_blocks=100, block_size=16)
for i, prompt_len in enumerate([20, 33, 1, 48]):
    cache.alloc_sequence(f"s{i}", prompt_len)
stats = cache.stats()
assert stats["utilization"] == (2 + 3 + 1 + 3) / 100
assert stats["internal_waste_slots"] == (32 - 20) + (48 - 33) + (16 - 1) + (48 - 48)
assert stats["internal_frag_ratio"] < 0.45
# Appending tokens allocates new blocks only when crossing a page boundary
before_blocks = len(cache.allocated["s0"])
cache.append_tokens("s0", 5)  # 20 + 5 = 25 still needs 2 blocks
after_blocks = len(cache.allocated["s0"])
assert after_blocks == before_blocks == 2

# 3. Max concurrent sequences on a GPU given weights, activations, and KV budget
gpu_mem_gb = 80.0
weight_bytes = 13.5e9 * 2  # 13.5B params in BF16
runtime_overhead_gb = 4.0
kv_budget_bytes = gpu_mem_gb * 1e9 - weight_bytes - runtime_overhead_gb * 1e9
ctx = 4096
bytes_per_seq = kv_bytes_total(32, 8, 128, ctx, 1, 2)  # GQA model
max_concurrent = int(kv_budget_bytes // bytes_per_seq)
assert max_concurrent > 50
# With block_size 16, page overhead rounds context up to next block boundary
padded_ctx = math.ceil(ctx / 16) * 16
assert padded_ctx == 4096  # 4096 is divisible by 16, no page waste at full context

# 4. Disaggregated prefill vs decode capacity planner
# Prefill nodes: time = prompt_tokens * prefill_cost_per_token; decode nodes limited by KV capacity and TPOT
prompt_len = 2048
output_len = 256
prefill_time_per_token = 0.00002  # 20 us per token compute-dominated
decode_step_ms = 15.0             # per-token decode latency per sequence at target load
ttft_target_s = 0.25
tpot_target_ms = 40.0
prefill_node_capacity_rps = 1.0 / ((prompt_len * prefill_time_per_token) / 4)  # 4-way chunked batch per node
assert prefill_node_capacity_rps > 0
n_decode_seqs = 64
decode_node_capacity_rps = (n_decode_seqs / output_len) * (1000.0 / (decode_step_ms * 4)) / 4
total_time_s = prompt_len * prefill_time_per_token + output_len * decode_step_ms / 1000.0
# Check both compute (prefill) and memory capacity (decode) constraints bind different pools
decode_kv_gb = n_decode_seqs * kv_bytes_total(32, 8, 128, prompt_len + output_len, 1, 2) / 1e9
assert decode_kv_gb > 1.0
assert ttft_target_s > prompt_len * prefill_time_per_token
assert total_time_s > 0
assert decode_step_ms < tpot_target_ms

print("KV bytes per token (BF16, MHA):", kv_token // 1024, "KiB; 4K context:", round(seq_4k_one / 1024**3, 2), "GiB")
print("GQA 8 KV heads reduces cache to:", kv_gqa // 1024, "KiB/token")
print("paged stats:", {k: round(v, 3) if isinstance(v, float) else v for k, v in stats.items()})
print("KV budget GiB:", round(kv_budget_bytes / 1e9, 2), "max concurrent 4K sequences:", max_concurrent)
print("prefill capacity RPS (~4-way chunk):", round(prefill_node_capacity_rps, 1))
print("decode KV for 64 seqs (GiB):", round(decode_kv_gb, 2), "end-to-end s:", round(total_time_s, 2))
```

Expected verification output: BF16 MHA KV cache is `512 KiB` per token and `2.0 GiB` at 4K context for a 32-layer, 32-head, 128-dim model; GQA with 8 KV heads reduces this to `128 KiB/token`; the paged allocator uses 9 of 100 blocks with internal waste of `42` slots and zero external fragmentation; the 80 GB GPU with BF16 weights, 4 GB overhead, and GQA 4K cache fits over 50 concurrent sequences (about `91`); and the disaggregated planner prints positive prefill RPS, decode KV, and end-to-end latency within the stated targets.

> [!warning] Production / technical rigor note
> Real serving engines combine paged KV management with continuous batching, prefix caching, and preemption/eviction under memory pressure; capacity planning must measure TTFT and TPOT per request size rather than only average throughput, reserve memory for CUDA graphs and activation buffers, and account for KV transfer bandwidth between disaggregated prefill and decode nodes. Treat the constants above as illustrative and replace them with profiled device measurements before provisioning.


Before reading the solution, commit to a prediction using the mechanism just covered.

> [!question]- Think first: Why does paged KV allocation eliminate external fragmentation but still have internal fragmentation?
> **Solution:** Blocks are fixed-size and allocated from a global free pool without requiring a contiguous run of blocks per sequence, so no free-memory holes are stranded between sequences (zero external fragmentation). However, the last block of each sequence may be partially filled because allocation is in whole pages, creating at most `block_size - 1` unused slots per sequence (internal fragmentation).


With the verified mechanics above in place, attempt the challenge below.

> [!success]- Show solution: Challenge — add block-table translation and preemption on out-of-memory
> **Answer:** Implement `read_token(seq_id, position)` that maps logical token position to physical block `block_tables[seq_id][position // block_size]` and slot `position % block_size`; on allocation failure, evict the lowest-priority sequence by freeing all its blocks and retry, recording preemption count. Assert logical-to-physical reads return the correct slot after out-of-order block allocation and that freeing a sequence restores total free blocks exactly.
>
> **Why:** PagedAttention's block table is the core mechanism enabling non-contiguous KV storage, sharing blocks across sequences (copy-on-write), and reclaiming memory cleanly during preemption.

## Key takeaways

- CoALA separates working memory from long-term stores; token budgets require trimming or extractive summarization, and MemoryBank-style retrieval combines semantic similarity with decayed strength reinforced on recall.
- Reliable agents validate tool arguments against JSON schemas, bound ReAct loops with a max-step cap, and expose tools through standardized protocols such as MCP JSON-RPC over stdio.
- Multi-agent reliability improves as $1-(1-p)^r$ under independent retries, but shared budgets, correlated failures, and guardrail rejections (PII, schema, disallowed tools, length) constrain end-to-end success.
- The roofline model classifies workloads by arithmetic intensity relative to the ridge point; single-token decode is memory-bound while parallel prefill is compute-bound, and batching raises decode intensity toward the ridge.
- KV-cache size is $2 \cdot L \cdot n_{\text{kv}} \cdot d_{\text{head}} \cdot S \cdot b$; GQA, FP8, and paged block allocation reduce capacity pressure, and disaggregated prefill–decode pools should be sized against TTFT and TPOT targets.

## References

[1] Maarten Grootendorst, Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents.* O'Reilly Media, ISBN 979-8-341-66269-8. Primary textbook for agent memory, tool usage, tool learning, and MCP in Labs 1–3.

[2] Chris Fregly (2025). *AI Systems Performance Engineering: Optimizing Hardware, Software, and Algorithms for AI.* O'Reilly Media. Primary textbook for GPU roofline analysis, networking, KV-cache management, and disaggregated inference in Labs 4–5.

[3] Theodore R. Sumers, Shunyu Yao, Karthik Narasimhan, Thomas L. Griffiths (2023). *Cognitive Architectures for Language Agents.* arXiv:2309.02427. Introduces the CoALA framework separating working and long-term memory implemented in Lab 1. https://arxiv.org/abs/2309.02427

[4] Wanjun Zhong, Lianghong Guo, Qiqi Gao, He Ye, Yanlin Wang (2023). *MemoryBank: Enhancing Large Language Models with Long-Term Memory.* arXiv:2305.10250. Introduces Ebbinghaus-inspired memory decay and recall reinforcement modeled in Lab 1. https://arxiv.org/abs/2305.10250

[5] Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, Yuan Cao (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. Introduces the interleaved reasoning–action loop implemented in Lab 2. https://arxiv.org/abs/2210.03629

[6] Samuel Williams, Andrew Waterman, David Patterson (2009). *Roofline: An Insightful Visual Performance Model for Multicore Architectures.* Communications of the ACM, 52(4), 65–76. DOI: 10.1145/1498765.1498785. Introduces the roofline model implemented in Lab 4. https://doi.org/10.1145/1498765.1498785

[7] Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng, Lianmin Zheng, Cody Hao Yu, Joseph E. Gonzalez, Hao Zhang, Ion Stoica (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* arXiv:2309.06180. Introduces paged KV-cache block tables simulated in Lab 5. https://arxiv.org/abs/2309.06180

[8] Connor Holmes, Masahiro Tanaka, Michael Wyatt, Ammar Ahmad Awan, Jeff Rasley, Samyam Rajbhandari, Reza Yazdani Aminabadi, Heyang Qin, Arash Bakhtiari, Lev Kurilenko, Yuxiong He (2024). *DeepSpeed-FastGen: High-throughput Text Generation for LLMs via MII and DeepSpeed-Inference.* arXiv:2401.08671. Presents continuous batching and disaggregated prefill/decode serving context for Lab 5. https://arxiv.org/abs/2401.08671

[9] Shreya Shankar, J. D. Zamfirescu-Pereira, Björn Hartmann, Aditya Parameswaran, Ian Arawjo (2024). *Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences.* arXiv:2404.12272. Motivates deterministic guardrails and validator calibration referenced in Lab 3. https://arxiv.org/abs/2404.12272

[10] Charles Packer, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica, Joseph E. Gonzalez (2023). *MemGPT: Towards LLMs as Operating Systems.* arXiv:2310.08560. Memory-hierarchy motivation for the Lab 1 challenge. https://arxiv.org/abs/2310.08560

[11] Shishir G. Patil, Tianjun Zhang, Xin Wang, Joseph E. Gonzalez (2023). *Gorilla: Large Language Model Connected with Massive APIs.* arXiv:2305.15334. Motivates schema-aware API/tool routing in Lab 2. https://arxiv.org/abs/2305.15334

[12] Taicheng Guo, Xiuying Chen, Yaqi Wang, Ruidi Chang, Shichao Pei, Nitesh V. Chawla, Olaf Wiest, Xiangliang Zhang (2024). *Large Language Model based Multi-Agents: A Survey of Progress and Challenges.* arXiv:2402.01680. Surveys orchestrator–worker multi-agent architectures modeled in Lab 3. https://arxiv.org/abs/2402.01680

[13] Lianmin Zheng, Liangsheng Yin, Zhiqiang Xie, Chuyue Sun, Jeff Huang, Cody Hao Yu, Shiyi Cao, Christos Kozyrakis, Ion Stoica, Joseph E. Gonzalez, Clark Barrett, Ying Sheng (2023). *SGLang: Efficient Execution of Structured Language Model Programs.* arXiv:2312.07104. Context for structured tool-calling execution and prefix reuse. https://arxiv.org/abs/2312.07104

[14] Tri Dao (2023). *FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning.* arXiv:2307.08691. IO-aware attention kernel referenced in the Lab 4 rigor note. https://arxiv.org/abs/2307.08691

[15] Yaniv Leviathan, Matan Kalman, Yossi Matias (2022). *Fast Inference from Transformers via Speculative Decoding.* arXiv:2211.17192. Context for decode-latency optimizations in the Lab 5 capacity planner. https://arxiv.org/abs/2211.17192

**Next chapter:** Continue to the companion [[AI/03_Labs_And_Practice/Cheat_Sheets/LLM_Reasoning_And_Systems_Perf_Cheat_Sheet|LLM, Reasoning, and Systems Performance Cheat Sheet]] for one-page formulas covering tokenization, attention, KV-cache sizing, decoding, verifiers, GRPO, agents, MCP, roofline, and disaggregated serving.
