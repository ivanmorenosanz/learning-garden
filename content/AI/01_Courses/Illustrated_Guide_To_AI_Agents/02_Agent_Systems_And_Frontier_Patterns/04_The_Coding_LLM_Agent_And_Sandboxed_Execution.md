---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Maarten Grootendorst & Jay Alammar (2025/2026 Early Release), An Illustrated Guide to AI Agents, O'Reilly Media, ISBN 979-8-341-66269-8 — Book blueprint Chapter 11 (The Coding LLM Agent)"
  - "Carlos E. Jimenez, John Yang, Alexander Wettig, et al. (2023) — SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
  - "Chunqiu Steven Xia, Yinlin Deng, Soren Dunn, et al. (2024) — Agentless: Demystifying LLM-based Software Engineering Agents"
  - "Xingyao Wang, Yangyi Chen, Lifan Yuan, et al. (2024) — Executable Code Actions Elicit Better LLM Agents"
  - "Fengji Zhang, Linquan Wu, Huiyu Bai, et al. (2024) — HumanEval-V: Benchmarking High-Level Visual Reasoning with Complex Diagrams in Coding Tasks"
  - "Shunyu Yao, Jeffrey Zhao, Dian Yu, et al. (2022) — ReAct: Synergizing Reasoning and Acting in Language Models"
  - "Noah Shinn, Federico Cassano, Edward Berman, et al. (2023) — Reflexion: Language Agents with Verbal Reinforcement Learning"
  - "Aman Madaan, Niket Tandon, Prakhar Gupta, et al. (2023) — Self-Refine: Iterative Refinement with Self-Feedback"
related:
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents — course index]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00 — Study plan]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/03_Multimodal_Understanding_And_Generation_Agents|05 — Multimodal understanding and generation agents]]"
  - "[[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/05_Training_Finetuning_Agents_And_Small_Language_Models|07 — Training, fine-tuning agents, and small language models]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|Agent memory and repo maps]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|Code mode and sandboxes]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agentic_SDLC_And_Verification|Agentic SDLC and verification]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]]"
tags:
  - ai
  - agents
  - coding-agents
  - swe-bench
  - codeact
  - agentless
  - ast
  - repo-map
  - sandboxing
  - verification
  - illustrated-guide-to-ai-agents
created: 2026-12-24
updated: 2026-12-24
---

# 06 — The coding LLM agent and sandboxed execution

> Up: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents]] · Theme: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|02 — Agent Systems and Frontier Patterns]] · Prev: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/03_Multimodal_Understanding_And_Generation_Agents|05 — Multimodal understanding and generation agents]] · Next: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/05_Training_Finetuning_Agents_And_Small_Language_Models|07 — Training, fine-tuning agents, and small language models]]

> [!abstract] Abstract
> Book blueprint Chapter 11 applies the agent loop to software engineering, where success is defined by executable verification rather than fluent prose [1]. The central challenges are repository-scale context and safe execution: an AST-based symbol map and call graph compress a large codebase into a searchable index, a model localizes files and symbols, and it emits either a patch or an executable program action [1][4]. SWE-bench grounds evaluation in real GitHub issues by applying a candidate patch and requiring hidden fail-to-pass tests to pass while pass-to-pass regression tests keep passing [2]. Agentless demonstrates that a fixed three-stage localize–repair–validate pipeline can be competitive with and cheaper than open-ended autonomous agents on these benchmarks [3], while CodeAct shows that executable Python actions express multi-step repository operations more compactly than JSON tool calls [4]. Because model-generated code is untrusted, every edit and command must run inside a container or microVM with resource limits, read-only or ephemeral filesystems, restricted network egress, immutable tests, and diff-level policy gates.

**In one sentence:** A coding LLM agent is a localize–repair–validate control loop whose reliability comes from repository maps, executable test feedback, and an isolated sandbox that treats model output as untrusted code.

**If you remember only one thing:** The verification harness is the product: the model proposes diffs or executable actions, but only the sandbox and the immutable test suite decide whether a patch is accepted.

> [!info] New to coding agents?
> Think of a coding agent as a mechanic who cannot touch the car directly. First the mechanic reads the workshop manual's index—a map of every part and which part calls which—to find the broken component. Then the mechanic writes a repair instruction, which a robot applies in a sealed test bay where the engine is started and diagnostic tests run. If a test fails, the mechanic gets only the error trace and tries again. The mechanic never gets to rewrite the diagnostic tests, and the bay is bolted shut so a bad repair cannot escape into the real workshop.

```mermaid
flowchart TB
    ISSUE["Issue description + repo snapshot"] --> MAP["AST symbol map + call graph + search index"]
    MAP --> LOC["Stage 1: localize files, classes, functions, failing test"]
    LOC --> REP["Stage 2: generate candidate patch or executable action"]
    REP --> SANDBOX["Sandbox: container or microVM, read-only base, resource limits"]
    SANDBOX --> STATIC["Parse / lint / type checks"]
    STATIC --> TESTS["Apply patch; run reproduction, fail-to-pass, pass-to-pass tests"]
    TESTS -->|"failure trace"| REP
    TESTS -->|"pass"| POLICY{"Policy gate: test immutability, diff scope, secrets, human review"}
    POLICY -->|"approve"| ACCEPT["Accepted commit / PR"]
    POLICY -->|"reject"| REP
```

*Figure 1: The coding-agent localize–repair–validate loop inside a sandboxed verification harness. Repository indexing supplies context, the model proposes patches or executable code actions, and the sandbox runs immutable tests and policy checks before any patch is accepted [1][2][3][4].*

## 1. Repository-scale context: AST symbol maps and call graphs

A real repository exceeds any context window: hundreds of files, long modules, configuration, tests, and vendored dependencies. Dumping raw text wastes tokens and buries the relevant function, so coding agents build a structured index before generation. An **abstract syntax tree (AST)** parser extracts modules, classes, functions, methods, imports, signatures, and docstrings; a **call graph** connects callers to callees; a retrieval layer ranks symbols and files against the issue text and stack traces.

### 1.1 Symbol map and context budget

Let a repository contain files $f_1, \dots, f_F$, each yielding symbols $s \in \mathcal{S}(f)$ with signature, line range, and call edges. For an issue query $q$, a localization score ranks each symbol:

$$\text{score}(s \mid q) = \lambda_{\text{lex}}\, \text{BM25}(q, \text{doc}(s)) + \lambda_{\text{graph}}\, \sum_{s' \in \mathcal{N}(s)} w(s, s')\, \text{score}(s' \mid q) + \lambda_{\text{trace}}\, \mathbb{1}\!\left[s \in \text{stack}(q)\right],$$

- $\text{BM25}(q, \text{doc}(s))$: lexical relevance of issue text to the symbol name, signature, and nearby docstring; canonical retrieval mechanics live in [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Hybrid_Retrieval_BM25_RRF_And_Reranking|hybrid retrieval, BM25, RRF, and reranking]].
- $\mathcal{N}(s)$: symbols connected to $s$ in the call or import graph.
- $w(s, s')$: edge weight, often decaying with graph distance.
- $\mathbb{1}[s \in \text{stack}(q)]$: bonus when $s$ appears in a stack trace included in the issue.
- The top-$K$ symbols are expanded to their source line ranges until a token budget is reached; the same budget obeys $\sum_{s \in \text{selected}} \text{tokens}(s) \le C_{\text{context}} - C_{\text{prompt}} - C_{\text{output}}$.

The atomic notes [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Memory_And_Repo_Maps|agent memory and repo maps]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Code_Mode_And_Sandboxes|code mode and sandboxes]] develop repository mapping and execution isolation in depth; here the focus is how the map feeds localization and patch generation.

```python
import ast

def ast_symbol_map(source: str, module_name: str = "module"):
    """Return line-indexed symbols and coarse call edges from Python source."""
    tree = ast.parse(source)
    symbols, calls = [], []

    class Visitor(ast.NodeVisitor):
        def __init__(self):
            self.stack = []
        def visit_FunctionDef(self, node):
            qual = ".".join(self.stack + [node.name])
            symbols.append({
                "qualname": qual, "kind": "function",
                "lineno": node.lineno, "end_lineno": node.end_lineno,
                "args": [a.arg for a in node.args.args],
            })
            self.stack.append(node.name)
            for child in ast.walk(node):
                if isinstance(child, ast.Call):
                    fn = child.func
                    name = fn.id if isinstance(fn, ast.Name) else (
                        fn.attr if isinstance(fn, ast.Attribute) else None)
                    if name:
                        calls.append((qual, name, child.lineno))
            self.stack.pop()
        visit_AsyncFunctionDef = visit_FunctionDef
        def visit_ClassDef(self, node):
            symbols.append({"qualname": node.name, "kind": "class",
                            "lineno": node.lineno, "end_lineno": node.end_lineno})
            self.stack.append(node.name)
            self.generic_visit(node)
            self.stack.pop()

    Visitor().visit(tree)
    return {"module": module_name, "symbols": symbols, "calls": calls}

src = '''
def normalise(text):
    return " ".join(text.strip().lower().split())

def clean_rows(rows):
    out = []
    for row in rows:
        out.append(normalise(row))
    return out
'''
print(ast_symbol_map(src, "text_utils"))
# symbols include normalise (L2-3) and clean_rows (L5-9); calls include ('clean_rows','normalise',8)
```

*Table 1: Repository-context mechanisms and their cost/failure trade-offs [1][2].*

| Mechanism | What it gives the model | Token cost | Failure mode | Mitigation |
|---|---|---|---|---|
| Raw file dump | Full source text | Very high | Context overflow; lost-in-the-middle | Slice by symbol range only |
| AST symbol map | Exact signatures and line ranges | Low | Misses dynamic dispatch and generated code | Combine with runtime traces |
| Call graph expansion | Callers and callees around a target | Medium | Expands deeply into unrelated code | Hop limit and decay weight |
| Lexical/semantic retrieval | Ranked candidate files/symbols | Medium | Misses renamed or non-obvious code | Hybrid search plus stack traces |
| Execution trace / failing test | Ground-truth failure location | Low | Visible test may not match hidden tests | Repro + held-out tests |

> [!question]- Think first: An issue reports a bug in `parse_invoice`, which calls `normalise_amount`, which calls `strip_currency`. A raw dump of the whole 40-file package is 95,000 tokens, while the context window is 32,768. What should the localization stage include, and why is including the entire call chain of 20 hops a bad idea?
> **Solution:** Parse the repository with an AST, score symbols against the issue text and stack trace, and include the failing function `parse_invoice`, its direct helper `normalise_amount`, and only as many callee/caller hops as fit the token budget (for example two hops), along with relevant test files and reproduction steps. Expanding 20 hops pulls in most of the package, wastes context, and buries the edited lines under low-relevance code; instead cap graph expansion with a depth/distance decay and include signatures rather than full bodies for distant symbols.

## 2. CodeAct: executable Python action loops

Traditional tool-using agents emit one JSON tool call per turn; **CodeAct** instead lets the model write executable Python code that composes tool calls, loops, variables, and control flow in a single action, with a Python interpreter returning observations [4]. This is a closer match to repository work, where an operation such as "find all callers of this function, rewrite each call site, and run the tests" is natural as a short program rather than a dozen fragile JSON messages.

### 2.1 Action semantics and loop

A CodeAct agent maintains a state $s_t$ consisting of the task, prior code blocks, and execution observations. At each step the model samples a code action $a_t \sim \pi_\theta(\cdot \mid s_t)$, the runtime executes $a_t$, and the environment returns an observation $o_t = \text{Exec}(a_t)$; the next state is $s_{t+1} = \text{append}(s_t, a_t, o_t)$. Execution succeeds when the accumulated program satisfies the task verifier $V$ after at most $T_{\max}$ steps:

$$\text{success}(a_{1:T}) = \mathbb{1}\!\left[V\!\left(\text{Exec}\!\left(a_{1:T}\right)\right) = \text{pass} \;\wedge\; \forall t \le T,\; \text{policy}(a_t) = \text{allow}\right].$$

- $a_t$: executable Python program emitted at step $t$; it may call wrapped tools with validated inputs.
- $\text{Exec}(a_t)$: isolated interpreter result, including stdout, stderr, and exit status.
- $V(\cdot)$: hidden tests or state checks; $T_{\max}$: hard step and wall-clock cap.
- $\text{policy}(a_t)$: static and runtime command guardrail decision before or during execution [4].
- CodeAct reports stronger performance than fixed JSON or text actions on interactive code tasks because a single action can loop, hold intermediate values, and use standard libraries [4].

```mermaid
flowchart LR
    STATE["State s_t: task + prior code + observations"] --> MODEL["LLM samples code action a_t"]
    MODEL --> GUARD{"Static policy: AST import/call allowlist, no test edits"}
    GUARD -->|"blocked"| OBS["Observation: policy violation + hint"]
    GUARD -->|"allowed"| RUN["Sandboxed Python runtime Exec(a_t)"]
    RUN --> OBS
    OBS --> STATE
    RUN -->|"if task verifier passes"| DONE["Return result + patch + logs"]
    OBS -->|"step or time cap reached"| FAIL["Stop and escalate with partial trace"]
```

*Figure 2: The CodeAct executable action loop. The model writes a Python program instead of a single JSON tool call; a guardrail checks it statically, a sandbox executes it, and stdout, stderr, and exit status become the next observation [4].*

*Table 2: JSON tool calls versus CodeAct executable actions for coding agents [4][6].*

| Aspect | One-shot JSON tool call | Executable Python action |
|---|---|---|
| Composition | One tool per turn | Loops, variables, multiple tool calls per program |
| Expressiveness | Fine for narrow APIs | Natural for file traversal, refactors, batch checks |
| Context efficiency | Many turns and repeated observations | Fewer turns; state held in code variables |
| Risk surface | Argument injection into one tool | Arbitrary code execution if unsandboxed |
| Required control | Schema validation and timeouts | AST/import guardrails, container isolation, resource limits, audit log |
| Best for | Simple retrieval or CRUD tools | Repository search, batch transforms, test-driven loops |

**Bad:** let the model execute arbitrary shell commands directly on the host, with write access to the repository, network access, and the same user that owns CI secrets, then trust it to "only run tests."

**Good:** treat every code action as untrusted: parse it, reject forbidden imports or calls, execute it in a fresh container or microVM with a read-only base image, an ephemeral workspace, CPU/memory/time limits, no outbound network by default, tests mounted read-only, and all commands logged with their outputs [4].

> [!question]- Think first: A CodeAct agent writes a single 40-line Python program that walks `src/`, regex-replaces a deprecated import, and runs `pytest`. Why might this be both more capable and more dangerous than five sequential JSON `edit_file` calls, and what guardrails must exist before execution?
> **Solution:** Capability: one program can inspect results, branch on matches, and process many files without round-tripping each step through the model, saving tokens and avoiding fragile per-call reasoning. Danger: a single bug can mass-edit the repository, delete files, loop forever, or exfiltrate data if network access exists, and a regex may silently corrupt unrelated files. Guardrails: dry-run mode that returns the diff before applying, AST-level checks for forbidden imports/calls (`os.system` allowlist, no `subprocess` to host, no network libraries), container filesystem isolation with only the workspace writable, time/memory/process caps, read-only protected tests, and a diff review gate before commit.

## 3. Agentless versus autonomous SWE agents

**Agentless** asks whether open-ended autonomy is necessary for repository-level bug fixing [3]. It uses a fixed, interpretable three-stage pipeline: (1) hierarchical fault localization that narrows from repository to files, then classes and functions, using an LLM to rank; (2) patch generation repaired over one or a few samples, often with regression-aware filtering; and (3) validation by generating reproduction tests, applying the candidate patch, and keeping it only if the tests flip from failing to passing without breaking existing tests [3]. On SWE-bench-style tasks, this simple pipeline achieves competitive resolve rates at a fraction of the token cost and complexity of many autonomous agents [3].

The workflow-versus-agent decision follows a concrete rule: when the task decomposes cleanly into stable stages with strong intermediate verification, a deterministic workflow is easier to debug, cheaper, and less prone to error compounding; use an open-ended loop only when the path cannot be decomposed in advance, such as unfamiliar build systems or exploratory debugging [3].

### 3.1 Three-stage pipeline formalization

Let localization return a ranked candidate set $L = \{(f_1, r_1), \dots, (f_k, r_k)\}$ of file–region pairs, let $G$ generate candidate patches $p^{(1)}, \dots, p^{(m)}$ conditioned on the issue and localized context, and let validation apply each patch in an isolated checkout and evaluate fail-to-pass $F2P$ and pass-to-pass $P2P$ sets:

$$\hat{p} = \arg\max_{p \in \{p^{(1)},\dots,p^{(m)}\}} \left[\mathbb{1}\!\left(F2P(p) = \text{all pass}\right) \cdot \mathbb{1}\!\left(P2P(p) = \text{all pass}\right)\right],$$

- $(f_j, r_j)$: candidate file and line region from hierarchical localization.
- $m$: number of candidate patches sampled; reranking may prioritize minimal, regression-safe diffs.
- $F2P(p), P2P(p)$: failing-before/passing-after tests and existing regression tests after applying $p$ [2].
- If no candidate passes, the pipeline reports failure rather than looping indefinitely, or escalates to an interactive agent with human review.

*Table 3: Agentless workflow versus autonomous coding agent [2][3][4].*

| Dimension | Agentless localize–repair–validate [3] | Autonomous coding agent [2][4] |
|---|---|---|
| Control flow | Fixed three-stage pipeline | Model decides next action each turn |
| Localization | Hierarchical LLM ranking over repo structure | Agent searches with tools or code actions |
| Patch generation | Bounded candidate samples | Iterative edits with test feedback |
| Validation | Repro test creation plus patch filtering | Test runs inside agent loop |
| Cost and debuggability | Lower cost, traceable stage by stage | Higher variance; harder to attribute failures |
| When it wins | Well-scoped bug fixes with hidden tests | Open-ended tasks needing exploration or multiple tools |

## 4. SWE-bench Verified fail-to-pass grading

**SWE-bench** collects real GitHub issues from Python repositories and evaluates a candidate patch by applying it to the repository at the base commit and running the project's tests [2]. Each task has hidden **fail-to-pass (F2P)** tests that fail on the base commit and must pass after the patch, and **pass-to-pass (P2P)** tests that already pass and must not regress [2]. SWE-bench Verified is a human-validated subset of tasks curated to reduce ambiguous or underspecified issues, making it the standard reporting split for coding agents [2].

### 4.1 Resolution rate and reliability metrics

The resolution rate over $N$ tasks is

$$\text{Resolved} = \frac{1}{N}\sum_{i=1}^{N}\mathbb{1}\!\left[\text{patch}_i \text{ passes all } F2P_i \text{ and all } P2P_i\right],$$

- $N$: number of tasks in the evaluation split.
- $F2P_i$: hidden tests that fail before the gold patch and pass after a correct fix.
- $P2P_i$: existing tests that must remain green after applying the candidate patch.
- A patch counts as resolved only if both sets pass in the same clean checkout; tests written by the agent cannot substitute for hidden tests.
- Report pass@$k$ for capability with $k$ independent attempts and pass^$k$ for reliability across repeated attempts; see [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass^k and evaluation statistics]].

Self-feedback methods such as **Reflexion** and **Self-Refine** can improve candidate quality by turning failure traces into natural-language critique or revision steps [7][8], and **ReAct** interleaves reasoning with tool actions [6]. In coding, executable test feedback is stronger than model self-critique because it is grounded in the real environment, but combining the two—critique the diff, then run tests—remains useful and cheap [7][8].

### 4.2 Sandboxed verifier with AST and resource guards

A robust verifier must protect the test oracle from the candidate patch. The harness runs the candidate in an isolated directory, executes tests in a subprocess with a timeout and memory limit, checks that protected test files and CI configuration were not modified, and parses the candidate with `ast` to reject forbidden imports or calls before execution.

```python
import ast
import os
import subprocess
import sys
import tempfile

FORBIDDEN_CALLS = {"eval", "exec", "compile", "__import__", "open"}
FORBIDDEN_MODULES = {"socket", "subprocess", "ctypes", "multiprocessing"}

def static_policy_check(candidate_code: str) -> list[str]:
    """Reject dangerous calls/imports in a candidate Python patch before running it."""
    violations = []
    try:
        tree = ast.parse(candidate_code)
    except SyntaxError as exc:
        return [f"syntax_error: {exc}"]
    for node in ast.walk(tree):
        if isinstance(node, ast.Call):
            name = node.func.id if isinstance(node.func, ast.Name) else (
                node.func.attr if isinstance(node.func, ast.Attribute) else None)
            if name in FORBIDDEN_CALLS:
                violations.append(f"forbidden_call:{name}:L{node.lineno}")
        if isinstance(node, (ast.Import, ast.ImportFrom)):
            mods = [a.name for a in node.names] if isinstance(node, ast.Import) else [node.module or ""]
            for mod in mods:
                root = mod.split(".")[0]
                if root in FORBIDDEN_MODULES:
                    violations.append(f"forbidden_import:{mod}:L{node.lineno}")
    return violations

def sandboxed_verifier(candidate_code: str, test_code: str,
                       protected_test: str, timeout: float = 5.0):
    """Apply candidate in a temp sandbox, keep tests immutable, run tests, grade F2P/P2P."""
    violations = static_policy_check(candidate_code)
    if violations:
        return {"resolved": False, "stage": "policy", "violations": violations}
    with tempfile.TemporaryDirectory() as workdir:
        with open(os.path.join(workdir, "solution.py"), "w", encoding="utf-8") as fh:
            fh.write(candidate_code)
        test_path = os.path.join(workdir, "test_solution.py")
        with open(test_path, "w", encoding="utf-8") as fh:
            fh.write(test_code)
        os.chmod(test_path, 0o444)  # tests are immutable inside the attempt directory
        if test_code != protected_test:
            return {"resolved": False, "stage": "oracle_tamper"}
        try:
            proc = subprocess.run(
                [sys.executable, "test_solution.py"],
                cwd=workdir, capture_output=True, text=True, timeout=timeout,
                env={"PATH": os.environ.get("PATH", ""), "PYTHONDONTWRITEBYTECODE": "1"},
            )
        except subprocess.TimeoutExpired:
            return {"resolved": False, "stage": "timeout"}
        return {
            "resolved": proc.returncode == 0,
            "stage": "tests",
            "output": (proc.stdout + proc.stderr)[-800:],
        }

protected_test = (
    "from solution import normalise\n"
    "assert normalise('  Hello   World ') == 'hello world'\n"
    "assert normalise('ABC') == 'abc'\n"
    "print('F2P+P2P passed')\n"
)
bad_patch = "import socket\ndef normalise(s):\n    return s.strip()\n"
good_patch = "def normalise(s):\n    return ' '.join(s.strip().lower().split())\n"
print(sandboxed_verifier(bad_patch, protected_test, protected_test))
# {'resolved': False, 'stage': 'policy', 'violations': ['forbidden_import:socket:L1']}
print(sandboxed_verifier(good_patch, protected_test, protected_test))
# {'resolved': True, 'stage': 'tests', 'output': 'F2P+P2P passed\n'}
```

> [!question]- Think first: A candidate patch passes all 12 fail-to-pass tests but also edits `test_solution.py` to remove two regression assertions. The agent reports "all tests pass." How should the harness score this task, and what check would have stopped it earlier?
> **Solution:** Score it as unresolved. The patch modified the oracle, so the passing test run is invalid; the harness must restore or refuse test-file modifications, run hidden tests from outside the agent's writable workspace, and re-run the clean regression suite. A pre-apply diff policy check that forbids changes to test paths, CI config, and test fixtures—plus mounting protected tests read-only—would have stopped the attempt before execution [2][3].

## 5. Container and microVM sandboxing, command guardrails, and policy gates

Running model-generated code requires defense in depth: static policy checks are necessary but insufficient because Python is dynamic and parsers can be bypassed by aliasing, dynamic imports, or library features. The execution sandbox supplies the hard boundary, while the diff policy gate decides whether a verified patch is safe to merge.

### 5.1 Isolation layers and blast-radius control

A sandboxed coding environment should assume the model may be wrong, adversarial (prompt-injected through repository files or issue text), or simply unlucky. Each attempt gets a fresh, disposable checkout, never the developer's working tree. The container or microVM enforces filesystem, network, process, and resource boundaries; the harness keeps secrets and protected tests outside the writable volume.

*Table 4: Defense-in-depth layers for sandboxed coding agents [2][3][4].*

| Layer | Mechanism | Threat blocked | Residual risk |
|---|---|---|---|
| Static guardrail | AST import/call allowlist, diff scope check | Obvious dangerous calls, test-file edits | Obfuscated dynamic execution |
| Process isolation | Container or microVM per attempt | Host file damage, cross-task leakage | Kernel or runtime escape if misconfigured |
| Filesystem policy | Read-only base, ephemeral workspace, protected test mount | Persistence, oracle tampering, secret reads | Workspace path traversal if mounts too broad |
| Network policy | Egress disabled or allowlisted proxy | Data exfiltration, remote payloads | Dependency downloads may need controlled proxy |
| Resource limits | CPU, memory, PID, wall-clock, output caps | Fork bombs, infinite loops, disk fill | Legitimate heavy tests time out; tune per repo |
| Diff and merge gate | Test immutability, secret scan, scope, human review | Weakened tests, leaked keys, out-of-scope changes | Reviewer fatigue; automate with hard blocks |

**Bad:** mount the host home directory and Docker socket into the agent container, run as root with unrestricted outbound network, and merge any patch whose visible tests pass.

**Good:** launch a fresh non-root container or microVM per task with a read-only base image, a copy of the repository at the base commit, no host mounts except the ephemeral workspace, network disabled by default, explicit CPU/memory/time caps, protected tests mounted read-only from the harness, and a merge gate that blocks test edits, secret-like strings, and unexplained lockfile or CI changes [2][3][4].

> [!warning] Production / technical rigor note
> Benchmarks such as SWE-bench evaluate patches against hidden tests in a controlled harness, which removes much of the operational risk of real repositories: no concurrent commits, no production credentials, no network dependencies, and no human maintainers. A production coding agent must add branch protection, rate limits, audit logs of every command and diff, dependency-supply-chain controls, and human approval for security-sensitive areas. Agentless-style pipelines and CodeAct programs also differ in failure shape: fixed pipelines fail predictably at localization or patch filtering, while long executable loops can partially modify many files before failing, so always checkpoint or discard the sandbox after every attempt [3][4].

## Key takeaways

- Repository-scale coding requires an AST symbol map, call graph, and hybrid retrieval with an explicit token budget; raw file dumps waste context and bury the relevant symbol [1][2].
- CodeAct treats executable Python programs as actions, enabling loops and composed tool calls in one turn, but requires strict static guardrails and sandboxed execution because model code is untrusted [4].
- Agentless shows that a fixed localize–repair–validate pipeline can be competitive, cheaper, and more debuggable than open-ended autonomous agents on repository bug fixing [3].
- SWE-bench measures executable issue resolution using hidden fail-to-pass and pass-to-pass tests in a clean checkout; editing tests or modifying the oracle invalidates a passing run [2].
- Sandboxing is defense in depth: static AST policy checks, isolated containers or microVMs, read-only protected tests, resource limits, restricted network, and a diff review gate [2][3][4].
- Self-critique methods such as Reflexion and Self-Refine can supplement test feedback, but executable environment feedback remains the primary oracle for coding agents [6][7][8].
- Production coding agents need fresh disposable checkouts, full command and diff audit logs, secret isolation, and human approval for security-sensitive changes [2][4].

## Chapter exam

Pass bar: answer every question below from first principles; this exam aligns with the Day 8 solo pass standard in [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/00_Study_Plan|00_Study_Plan]].

### Question 1

A repository has 1,200 Python files. Describe how you would build a context bundle for an issue report that includes a stack trace pointing at `billing/invoice.py:92`. What data structures do you build, in what order do you rank candidates, and how do you enforce a 24,000-token context budget?

> [!success]- Show solution
> **Answer:** Parse every file with `ast` to create a symbol map (module, class, function, signature, line ranges, imports) and a call graph of caller–callee edges; index symbol names and docstrings with BM25 and optionally embeddings. Rank symbols by combining lexical relevance to the issue text, a strong bonus for symbols in the stack trace, and neighbor scores from the call graph with distance decay. Select the file containing `invoice.py:92` and its immediate callers/callees first, expand to top-$K$ ranked files, and truncate by symbol ranges until the token budget (24,000 minus prompt/output reserve) is reached; include the failing test and reproduction steps.
>
> **Why:** Structured localization gives the model exact line ranges and dependencies instead of raw repository noise, while a hard token budget prevents context overflow and lost-in-the-middle degradation [1][2].

### Question 2

Explain how a CodeAct agent differs from a JSON tool-calling agent. Give one concrete SWE task where executable Python actions save turns, and name three safety controls required before the runtime executes its code.

> [!success]- Show solution
> **Answer:** A JSON tool-calling agent emits one structured tool invocation per turn and receives one observation; a CodeAct agent writes an executable Python program that can call multiple wrapped tools, loop over files, store variables, and branch on results within a single action [4]. Example: "find every call site of `legacy_parse`, rewrite the arguments, and run the affected tests" becomes one short program instead of dozens of JSON edit and test calls. Safety controls: static AST analysis rejecting forbidden imports/calls and test edits; execution inside a fresh container or microVM with read-only base, ephemeral workspace, CPU/memory/time limits, and no default network; command/diff audit logging plus human review or policy gate before merge.
>
> **Why:** Executable actions increase expressiveness and context efficiency but expand the attack surface from argument injection to arbitrary code execution, so isolation and policy checks are mandatory [4].

### Question 3

Compare the Agentless pipeline with an autonomous coding agent on cost, debuggability, and task coverage. For a 500-task benchmark, system A resolves 180 tasks at 30,000 tokens per task; system B resolves 190 tasks at 120,000 tokens per task. Compute resolve rates and total tokens, and state a decision rule.

> [!success]- Show solution
> **Answer:** System A resolves $180/500 = 36\%$ using $500 \times 30{,}000 = 15{,}000{,}000$ tokens. System B resolves $190/500 = 38\%$ using $500 \times 120{,}000 = 60{,}000{,}000$ tokens. B gains 2 percentage points (10 tasks) for 4× the tokens ($45{,}000{,}000$ extra). Agentless-style fixed pipelines are cheaper, stage-by-stage debuggable, and strong on well-scoped fixes, while autonomous agents help on open-ended exploration [3]. Decision rule: adopt the cheaper pipeline unless the marginal resolve gain is worth the token and operational cost on the deployment distribution, and route hard or exploratory tasks to the agent rather than paying agent cost on every task.
>
> **Why:** Agentless decomposes bug fixing into stable localize–repair–validate stages with strong intermediate verification, so its cost and failure attribution are predictable; autonomous agents trade higher cost for flexibility [2][3].

### Question 4

A SWE-bench task has 5 fail-to-pass tests and 40 pass-to-pass tests. Candidate X passes all 5 F2P tests but fails 2 P2P tests. Candidate Y passes 4 F2P tests and all 40 P2P tests. Is either patch resolved? What if Candidate X had also edited two P2P test files to skip the failing assertions?

> [!success]- Show solution
> **Answer:** Neither patch is resolved. X fails two regression tests, so $P2P$ is not all passing; Y fails one required fail-to-pass test, so $F2P$ is not all passing. If X edited the test files to skip assertions, the run is invalid and X remains unresolved because the harness must supply immutable hidden tests from outside the agent's writable workspace and reject test modifications [2].
>
> **Why:** Resolution requires passing every hidden fail-to-pass test and every pass-to-pass test in a clean checkout; weakening the oracle cannot count as fixing the issue [2].

### Question 5

Write a Python function that parses candidate code with `ast` and flags forbidden calls (`eval`, `exec`, `compile`, `__import__`, `open`) and forbidden imports (`socket`, `subprocess`, `ctypes`). Why is static analysis alone insufficient, and what runtime control complements it?

> [!success]- Show solution
> **Answer:** Use `ast.parse(candidate_code)` and walk the tree; for every `ast.Call` check the function `id` or `attr` against the forbidden-call set with line numbers, and for every `ast.Import`/`ast.ImportFrom` check the root module against the forbidden-module set, also returning syntax errors from `ast.parse`. It is insufficient because Python can invoke functionality dynamically through `getattr`, aliasing, C extensions, or library gadgets, and safe-looking code can still loop forever or consume memory. Complement with a container or microVM sandbox: non-root user, read-only base filesystem, ephemeral workspace, CPU/memory/PID/wall-clock limits, network egress disabled, protected tests read-only, and audit logging.
>
> **Why:** Static checks raise the bar and give fast feedback but cannot characterize all dynamic behavior; the sandbox bounds the blast radius when the parser is bypassed [4].

### Question 6

Your coding agent repeatedly fails a task by rewriting the same function differently on each attempt and never running the failing test. Which benchmark-style workflow change would you apply, and what two metrics would you track to prove it improved reliability?

> [!success]- Show solution
> **Answer:** Move to a localize–repair–validate workflow: localize candidates, generate a bounded set of patches, and require the harness to apply each in a sandbox and run the reproduction/fail-to-pass and pass-to-pass tests, returning concise failure output as the next observation (or filtering out failing candidates as Agentless does) [3][2]. Track resolve rate (pass@1 on hidden tests) and pass^k reliability across repeated attempts, plus cost per resolved task and regression rate; optionally add Reflexion-style critique from the test trace, but do not rely on self-feedback without executing tests [7][8].
>
> **Why:** Without environment feedback the model is guessing text edits; executable verification turns the loop into a measurable search over candidate patches, and pass^k exposes flaky reliability that average resolve rate hides [2][3].

### Question 7

Design a production sandbox and merge gate for an autonomous coding agent operating on a company repository. List the isolation boundaries, the checks before and after patch application, and the controls against prompt injection hidden inside repository files or issue text.

> [!success]- Show solution
> **Answer:** Isolation: fresh non-root container or microVM per attempt; read-only base image; clone or copy repository at base commit into ephemeral workspace; no host home or Docker socket mounts; network egress disabled or restricted to an allowlisted package proxy; CPU, memory, PID, disk, and wall-clock limits; protected tests and CI configuration mounted read-only from the harness. Before patch application: static AST check, diff-scope policy, secret scan, and rejection of test/CI modifications. After application: run reproduction, fail-to-pass, and pass-to-pass tests, lint/type checks, and dependency checks in the sandbox. Prompt-injection defenses: treat repository text, comments, issues, and tool outputs as untrusted data; never let them override system policy; enforce least-privilege tools; log every command and diff; require human approval for security-sensitive paths, dependency changes, or large diffs [2][3][4].
>
> **Why:** The model reads attacker-influenced repository and issue text while holding code-execution authority, so both data-flow trust boundaries and execution isolation must be enforced by the harness rather than trusted to the model [4].

## References

[1] Maarten Grootendorst and Jay Alammar (2025/2026 Early Release). *An Illustrated Guide to AI Agents: Visual Intuition for Reasoning, Multimodal, and Diffusion LLMs.* O'Reilly Media. ISBN 979-8-341-66269-8. Book blueprint Chapter 11 (The Coding LLM Agent); marked unavailable in the Early Release, so this chapter is a research-backed companion blueprint.

[2] Carlos E. Jimenez, John Yang, Alexander Wettig, et al. (2023). *SWE-bench: Can Language Models Resolve Real-World GitHub Issues?* arXiv:2310.06770. https://arxiv.org/abs/2310.06770 — execution-based benchmark of real repository issues with fail-to-pass and pass-to-pass tests.

[3] Chunqiu Steven Xia, Yinlin Deng, Soren Dunn, et al. (2024). *Agentless: Demystifying LLM-based Software Engineering Agents.* arXiv:2407.01489. https://arxiv.org/abs/2407.01489 — fixed localize–repair–validate software engineering pipeline compared with autonomous agents.

[4] Xingyao Wang, Yangyi Chen, Lifan Yuan, et al. (2024). *Executable Code Actions Elicit Better LLM Agents.* arXiv:2402.01030. https://arxiv.org/abs/2402.01030 — introduces CodeAct executable Python actions and compares them with JSON and text tool actions.

[5] Fengji Zhang, Linquan Wu, Huiyu Bai, et al. (2024). *HumanEval-V: Benchmarking High-Level Visual Reasoning with Complex Diagrams in Coding Tasks.* arXiv:2410.12381. https://arxiv.org/abs/2410.12381 — coding benchmark requiring visual reasoning over complex diagrams.

[6] Shunyu Yao, Jeffrey Zhao, Dian Yu, et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models.* arXiv:2210.03629. https://arxiv.org/abs/2210.03629 — interleaves reasoning traces with tool actions and observations.

[7] Noah Shinn, Federico Cassano, Edward Berman, et al. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* arXiv:2303.11366. https://arxiv.org/abs/2303.11366 — verbal self-reflection from environment feedback to improve subsequent attempts.

[8] Aman Madaan, Niket Tandon, Prakhar Gupta, et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. https://arxiv.org/abs/2303.17651 — iterative self-feedback and revision without additional training.

**Next chapter:** [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/02_Agent_Systems_And_Frontier_Patterns/05_Training_Finetuning_Agents_And_Small_Language_Models|07 — Training, fine-tuning agents, and small language models]].
