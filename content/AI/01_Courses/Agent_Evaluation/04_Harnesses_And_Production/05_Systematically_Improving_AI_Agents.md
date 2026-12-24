---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 12"
  - "Ong et al. (2024) — RouteLLM: Learning to Route LLMs with Preference Data"
  - "Hu et al. (2021) — LoRA: Low-Rank Adaptation of Large Language Models"
  - "Dettmers et al. (2023) — QLoRA: Efficient Finetuning of Quantized LLMs"
  - "Rafailov et al. (2023) — Direct Preference Optimization: Your Language Model is Secretly a Reward Model"
  - "Madaan et al. (2023) — Self-Refine: Iterative Refinement with Self-Feedback"
  - "Wang et al. (2022) — Self-Consistency Improves Chain of Thought Reasoning in Language Models"
  - "Wei et al. (2022) — Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
  - "Lewis et al. (2020) — Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
  - "DeepSeek-AI (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
  - "Anthropic, Building Effective Agents"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Chen et al., FrugalGPT (2023)"
related:
  - "[[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]]"
  - "[[AI/01_Courses/Agent_Evaluation/00_Study_Plan|00 — Study plan]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]"
tags:
  - ai
  - ai-engineering
  - agent-evaluation
  - improvement
  - cost-optimization
  - fine-tuning
created: 2026-12-22
updated: 2026-12-24
---

# 05 — Systematically improving AI agents

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]] · Next: [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents (Stage 6)]]

> [!abstract] Abstract
> Systematic improvement closes the Analyze–Measure–Improve loop by applying the cheapest accuracy intervention that addresses the diagnosed failure, then cutting cost and latency only through changes that pass held-out quality evals [1]. The accuracy ladder proceeds top-down: prompt refinement fixes specification gaps such as the Gulf of Specification; architectural changes address task decomposition, retrieval-augmented context, tool interfaces, self-consistency, and generator-verifier loops [5][7][8]; model-level interventions such as LoRA/QLoRA adapters and preference optimization are reserved for narrow tasks after prompting plateaus [2][3][4]. Once accuracy meets requirements, evals gate cost work including prefix caching, batch APIs, distillation, model cascades, and learned routing such as RouteLLM, which achieved substantial cost reduction while preserving most frontier-model quality [1][6]. This chapter develops the decision matrix, worked economics, and CI gating for every rung.

**In one sentence:** Systematic improvement closes the Analyze–Measure–Improve loop by applying the cheapest accuracy intervention that addresses the diagnosed failure, then cutting cost and latency only through changes that pass held-out quality evals.

**If you remember only one thing:** Work top-down from prompt refinement to architecture changes to model-level interventions, and gate every accuracy or cost change with the same evaluators so quality never silently drops.

> [!info] New to systematically improving agents?
> Imagine tuning a car for a race. First you check whether the driver was given the right route instructions (prompt refinement) — a wrong map makes expensive engine work pointless. Next you improve the car's layout, cooling, and fuel flow (architecture changes). Only when the chassis and route are solid do you consider swapping the engine (model-level changes). Separately, once the car reliably finishes, you look for cheaper fuel and faster pit stops (cost and latency optimization) — but only if the car still finishes at the same position, which is why every change is timed on the same test track.

```mermaid
flowchart TD
    A["Analyze failure or cost driver"] --> R1{"Gulf of Specification?<br/>Prompt unclear about what is wanted"}
    R1 -->|"yes"| P["Rung 1: Prompt refinement<br/>surgical edits, few-shot, structured outputs,<br/>role guidance, prune bloated prompts"]
    R1 -->|"no"| R2{"Architecture or context issue?<br/>retrieval, tools, context volume"}
    R2 -->|"yes"| AR["Rung 2: Change how agent works<br/>decompose, RAG tuning, tool schema,<br/>summarization, self-consistency, verifier"]
    R2 -->|"no"| R3["Rung 3: Model-level change<br/>LoRA/QLoRA, DPO/KTO, prompt optimizers"]
    P --> GATE["Eval gate: golden set + CI regression<br/>+ production monitoring"]
    AR --> GATE
    R3 --> GATE
    GATE -->|"quality holds"| COST["Cost/latency optimization gated by evals:<br/>model sizing, caching, batch, distillation,<br/>cascades, routing"]
    GATE -->|"regression"| A
```

*Figure 1: The top-down accuracy ladder and eval gate. Exhaust cheaper rungs before heavier interventions because each rung raises debugging, maintenance, and data cost.*

## 1. Rung 1 — prompt refinement

Every improvement depends on reliable measurement: evaluators, CI regression gates, production monitoring, and confirmed failure modes tell you whether a change helps or hurts. The accuracy ladder has three rungs ordered by effort; exhaust the cheapest before moving down because heavier interventions are harder to debug, slower to maintain, and need more data [1]. The canonical optimization and fine-tuning mechanics live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]].

Many failures are the **Gulf of Specification**: the prompt does not clearly say what you want [1]. Fix specification errors before building evaluators — skimming your 10 worst traces shows whether the prompt actually said what you wanted; about half of early failures are one-line spec fixes that save weeks of evaluator work. The real estate example: "homes" returned condos and townhomes; add "When the user says 'homes,' default to single-family houses unless they specify otherwise."

Low-effort refinements that belong in this pass [1]:

- **Surgical edits** for one confirmed failure mode, verified on the golden CI set.
- **Curated few-shot examples** targeting failure cases, kept strictly disjoint from CI and eval sets (leakage inflates scores without improving behavior); retrieve examples dynamically if the library is large.
- **Structured outputs** (schemas or constrained decoding) for fixed fields.
- **Role-based guidance** for open-ended tone and reasoning style.
- **Pruning bloated prompts** that contain workarounds newer models handle by default.

Modern caveat: for reasoning models (OpenAI o-series, DeepSeek R1) that generate internal chains of thought, adding "think step by step" can interfere and hurt performance [1][9]; chain-of-thought prompting was developed for non-reasoning models and is not automatically beneficial when reasoning is built in [10]. Tune the **thinking budget** parameter when exposed instead, and verify on the golden set.

**Bad:** copying few-shot examples from the golden evaluation set into the prompt so CI scores jump by 15 points.

**Good:** curate few-shot examples from unrelated failure cases, keep them disjoint from CI and eval sets, and dynamically retrieve similar examples when the library grows [1].

> [!warning] Technical rigor note
> Prompt refinement changes behavior across the whole distribution, not just the one failure mode it targets. A surgical edit that fixes "homes" can introduce regressions on "apartments" or "houses for rent," so run the full golden set and track per-segment failure rates rather than only the targeted case. Also treat "prune legacy workarounds" as a controlled experiment: removing a workaround for a newer model can help or hurt depending on the exact snapshot, so keep the old prompt behind a version hash until the golden set confirms improvement.

Prompt refinement must be verified across the full distribution, especially when the target model reasons internally.

> [!question]- Think first: A reasoning model gets slightly worse after you add "Think step by step" to its system prompt. What is likely happening, and what should you test instead?
> **Solution:** The reasoning model already generates internal chains of thought, and the explicit instruction can interfere with that process and hurt performance. Remove the manual CoT prompt and tune the model's thinking budget parameter when exposed, then verify both variants on the held-out golden set before keeping a change. Prompt advice from non-reasoning models does not always transfer, and only a controlled comparison on the eval set proves the change helps.

## 2. Rung 2 — change how the agent works

When prompt refinement plateaus, change the architecture around the model. This rung usually delivers the highest real-world return because many failures come from task structure, retrieval, tool interfaces, and context volume [1].

- **Task decomposition:** replace one monolithic call with focused steps (extract constraints → query tool → filter/summarize → generate), each independently evaluable.
- **RAG tuning:** rework the query, adjust chunking, tune top-k, add a reranker [5].
- **Tool-schema / ACI fixes:** if the model repeatedly passes "next Saturday" to a `YYYY-MM-DD` parameter, change the description to `date: string in YYYY-MM-DD format (e.g., "2025-03-10")` before concluding the model cannot call tools.
- **Context engineering:** structure the data instead of dumping raw logs. The DoorDash case: a driver-support chatbot hallucinated refund policies whenever raw delivery histories were dumped into the prompt; adding a summarization layer that condensed pickup times, location pings, chat messages, and status changes into structured facts cut hallucinations by **about 90%** across thousands of simulated conversations, and the result held in production with no model change [1].
- **Self-consistency voting:** sample the same prompt several times at temperature > 0 and take the majority for high-stakes judgments [7].
- **Generator-verifier loops:** a second LLM call checks the draft against source data and persona [8]; apply it to the most important outputs because it adds latency and cost. Add cheap synchronous checks and guardrails here too (regex checks, SQL parsing).

*Table 1: Rung 2 architectural interventions and their diagnostic signatures.*

| Intervention | Failure signature that calls for it | Typical fix | Trade-off |
|---|---|---|---|
| Task decomposition | One monolithic call mixes multiple tasks | Split into extract → retrieve → filter → generate | More orchestration, more eval surface |
| RAG tuning | Missing or irrelevant context | Query rewrite, chunking, top-k, reranker [5] | Retrieval pipeline maintenance |
| Tool-schema (ACI) fix | Valid calls with semantically wrong arguments | Clarify parameter names, formats, examples | Requires tool-registry versioning |
| Context engineering | Hallucination grows with input volume | Summarization layer to structured facts | Added latency and a new failure surface |
| Self-consistency voting | High-stakes judgments vary between runs | Sample $m$ times at $T>0$, majority vote [7] | $m\times$ cost and latency |
| Generator-verifier loop | Plausible draft with factual/persona errors | Second model checks draft against sources [8] | Extra call latency and cost |
| Synchronous guardrails | Schema/format violations reach users | Regex, SQL parsing, schema validation | False positives block valid output |

> [!note] Formal definition — Majority voting cost-accuracy trade-off
> For a binary self-consistency vote with $m$ independent samples each correct with probability $p$, the majority-vote accuracy is
>
> $$P_{\text{maj}}(m, p) = \sum_{k=\lceil m/2 \rceil}^{m} \binom{m}{k} p^k (1-p)^{m-k},$$
>
> with expected cost $\mathbb{E}[\text{cost}] = m \cdot c_{\text{sample}}$.
>
> - $m$: number of samples; odd $m$ avoids ties.
> - $p$: single-sample accuracy on the task; independence is approximate because samples come from one model.
> - $\binom{m}{k} p^k (1-p)^{m-k}$: probability exactly $k$ of $m$ samples are correct.
> - The gain from increasing $m$ is nonlinear: with $p \approx 0.5$ voting helps most, while at $p \to 1$ it adds cost for little gain.

Self-consistency costing has a clear trade-off; the next checkpoint asks you to choose among architectural interventions.

> [!question]- Think first: A support chatbot for drivers invents refund policies whenever a delivery history is long, and prompt examples have not fixed it. What medium-effort intervention fits, and how would you prove it worked before production?
> **Solution:** Apply context engineering: add a dedicated delivery-history summarization layer that condenses pickup times, locations, chat messages, and status changes into structured facts before the chatbot sees them. Validate with thousands of simulated conversations in which another LLM plays the driver, measure hallucination rates before and after, and then confirm the fix in production monitoring. The failure came from raw information volume, and reorganizing context is cheaper and faster than fine-tuning or switching models.

## 3. Rung 3 — model-level changes

Move to model-level interventions only after prompting and architecture changes are exhausted. They need more labeled data, more maintenance, and stronger eval discipline [1].

- **LoRA / QLoRA:** continue training on your own input/output examples when hundreds of high-quality labeled examples exist and prompting cannot fix generalization. LoRA updates small low-rank adapters on a **single GPU** (A100/H100) in hours [2]; QLoRA quantizes the base model to **4-bit** during training so a **70B** model fine-tunes on one **48 GB** GPU [3]; **50–200 high-quality examples** often suffice on a narrow task [1].
- **Preference optimization:** **DPO** trains on preferred/rejected pairs [4]; **KTO** on individual desirable/undesirable labels. Use them for style failures (correct but overly verbose), not correctness.
- **Serving economics:** fine-tuned models run on your GPUs with vLLM or TGI, or through providers; verify savings exceed training, serving, and maintenance costs. For hard-to-detect failures, a lightweight asynchronous human review interface on a small sample feeds annotations and reveals evaluator blind spots.
- **Automated prompt optimization:** DSPy, TextGrad, and OPRO search prompt variations against your eval metric; they need a well-defined evaluation function and typically **50+ labeled examples**, and candidates must be scored on a **held-out golden set** and kept under CI regression tests.

*Table 2: Model-level techniques, fitting conditions, and cautions.*

| Technique | What it changes | Best fit | Data need | Key caution |
|---|---|---|---|---|
| LoRA | Adds low-rank adapters to frozen weights | Narrow task plateau after prompting [2] | 50–200 high-quality examples | Single-GPU feasible; still needs eval gate |
| QLoRA | 4-bit quantized base plus adapters | Large model (70B) on one 48 GB GPU [3] | 50–200 high-quality examples | Quantization may alter behavior; verify on golden set |
| DPO | Optimizes on preferred/rejected pairs | Style (correct but verbose) [4] | Preference pairs | Not a fix for factual correctness |
| KTO | Optimizes on binary desirable/undesirable labels | Style when pairs are hard to form | Single-label examples | Still needs held-out evaluation |
| Prompt optimizers | Search prompt variations | Well-defined metric available | 50+ labeled examples | Must score on held-out set under CI |
| Distillation | Small student trained on teacher outputs | Repeatable narrow task | Teacher-generated labels | Student cannot exceed teacher; inherits hallucinations and weaker rare-input calibration |

> [!warning] Technical rigor note
> Fine-tuning on **your own evaluation gating set** creates leakage: scores rise on the examples the adapter memorized while behavior on new inputs does not improve. Keep training data strictly disjoint from the CI golden set and hold out a fresh slice for final verification. Also remember the **student ceiling** with distillation — a distilled model cannot exceed its teacher's accuracy and inherits its teacher's failure modes — and quantify tail-risk on rare inputs before swapping a frontier model for a cheaper smaller model [1].

Data leakage and student ceilings are the two main traps when moving from prompting to parameter-efficient fine-tuning.

> [!question]- Think first: Your prompt has plateaued on a narrow classification-and-extraction task, and you have 120 curated examples. A teammate wants to fine-tune the 70B model but only has a single 48 GB GPU. What do you recommend, and what must you verify before shipping?
> **Solution:** Use QLoRA, which quantizes the base model to 4-bit during training so a 70B model can fine-tune on one 48 GB GPU; 50–200 high-quality examples are often sufficient for a narrow task. Keep the training examples disjoint from the golden CI set, verify the adapter on held-out examples and CI regression tests, and confirm serving and maintenance economics beat prompting before replacing the baseline.
>
> **Why:** QLoRA was designed for exactly this memory constraint, while leakage and weak gating are the main ways a fine-tune looks better than it is.

## 4. Cost and latency optimization gated by evals

Once accuracy meets requirements, find the biggest cost drivers and verify quality holds [1].

- **Match model size to step complexity:** small models for sentiment, structured field extraction, and basic intent recognition; large models for complex reasoning and high-stakes accuracy.
- **Cut tokens and use prefix caching:** put static instructions and tool definitions **before** dynamic user data. Anthropic prompt caching charges cache hits at **10% of base input token price** and can cut long-prompt TTFT by **up to 85%**; caching requires an **exact** prefix match, so a variable-length username placed before instructions destroys hits [1]. Also trim context, request compact formats, and summarize long documents once upstream.
- **Batch APIs and distillation:** the OpenAI Batch API processes requests within 24 hours at **half the price** of synchronous calls, suitable for offline jobs [1]. Distillation trains a small student on teacher-generated labels; the student cannot exceed the teacher, inherits hallucinations, and has weaker calibration on rare or distribution-shifted inputs — evaluate its error profile (see also [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]).
- **Model cascades (FrugalGPT):** send each request to a cheap proxy first and escalate to an expensive oracle only when confidence is below a threshold calibrated offline on a held-out set (sort by proxy confidence, find the last position where agreement with the oracle meets target, e.g. 95%). Confidence may come from logprobs for classification or structured verbalized confidence (noisy, especially on RLHF-tuned models). If confidence does not separate correct from incorrect, calibration returns **no threshold** and the safe default escalates everything — no savings but nothing broken. Escalated queries pass through both models, so accept the latency trade-off only when roughly **70–80%** of queries finish at the proxy [1].
- **Model routing with RouteLLM:** a classifier picks the model up front, avoiding the cascade latency penalty but giving no second chance on misroutes; RouteLLM achieved **85% cost reduction on MT-Bench while maintaining 95% of GPT-4 quality** [1][6], but any routing policy needs your own quality evals and post-launch monitoring.

```mermaid
flowchart LR
    REQ["User request"] --> PREF["Structure prompt:<br/>static instructions + tools first, dynamic data last"]
    PREF --> ROUTE{"Cost strategy"}
    ROUTE -->|"offline job"| BATCH["Batch API at 50% price"]
    ROUTE -->|"online, cascade"| PROXY["Cheap proxy model"]
    PROXY -->|"confidence >= threshold (~70-80% of traffic)"| ANS1["Return proxy answer"]
    PROXY -->|"low confidence"| ORACLE["Escalate to expensive oracle<br/>(both models see query)"]
    ROUTE -->|"online, router"| ROUTER["RouteLLM-style classifier<br/>picks model up front"]
    ROUTER --> ANS2["Return chosen model answer<br/>no second chance on misroute"]
    BATCH --> GATE["Gate every strategy with golden set<br/>+ cost-per-resolved-task Pareto"]
    ANS1 --> GATE
    ORACLE --> GATE
    ANS2 --> GATE
```

*Figure 2: Cost and latency levers gated by quality evals. Prefix caching, batching, cascades, and routing each trade determinism or latency differently, so every strategy must pass the same held-out quality gate.*

*Table 3: Cost and latency levers and their operating conditions.*

| Lever | Mechanism | Reported benefit | Key condition / risk |
|---|---|---|---|
| Prompt prefix caching | Reuse KV cache for exact prefix | Cache hits at 10% input price; up to 85% lower TTFT | Exact prefix match; static content must come first |
| Batch APIs | Asynchronous bulk processing | 50% price within 24 h | Offline jobs only |
| Distillation | Small student on teacher labels | Lower serving cost | Cannot exceed teacher; inherits hallucinations |
| Model cascade | Cheap proxy, escalate on low confidence | Large savings if 70–80% finish at proxy | Latency penalty; `None` threshold routes all to oracle |
| Model routing (RouteLLM) | Up-front classifier selects model | 85% MT-Bench cost cut at 95% GPT-4 quality [6] | No second chance on misroute; needs own evals |

> [!question]- Think first: Your proxy scores every trace at 0.9 confidence, yet its answers only match the oracle slightly more often than chance. What happens when you calibrate the cascade threshold, and what should you fix before expecting savings?
> **Solution:** The confidence score does not separate correct from incorrect, so the offline sweep cannot find a threshold meeting the target agreement rate and the safe default routes every request to the oracle. There is no savings but also no broken behavior. Fix the proxy's calibration or choose a different proxy so that confidence correlates with oracle agreement, and measure that correlation on held-out examples before deploying the cascade. Threshold tuning cannot manufacture information that confidence scores do not contain, and the safe fallback protects quality.

## 5. Worked scenario: choosing the next intervention and cascade economics

A delivery-support agent hallucinates refund policies on long histories. Tracing shows the failure comes from raw context volume, not model capability. The selection matrix points to context engineering (medium effort), validated on thousands of simulated driver conversations before production. Separately, a team wants to cut judge spend from USD 200/day (10,000 traces at USD 0.02). A USD 0.002 proxy handles 75% of queries; escalated queries also pass through the proxy, so cost per trace is USD 0.002 + 0.25 × USD 0.02 = USD 0.007 → **USD 70/day**, a **65% saving** while holding the 95% agreement target. Compare this with routing (no second chance on misroutes) and always gate both with your golden set and cost-per-resolved-task Pareto analysis [1][6].

```python
def cascade_cost_per_trace(c_proxy: float, c_oracle: float,
                           proxy_rate: float) -> float:
    """Cost per request when escalated queries pass through BOTH models."""
    return c_proxy + (1.0 - proxy_rate) * c_oracle

def routing_cost_per_trace(c_cheap: float, c_expensive: float,
                           cheap_rate: float) -> float:
    """Cost per request when a router picks exactly one model up front."""
    return cheap_rate * c_cheap + (1.0 - cheap_rate) * c_expensive

daily_baseline = 10_000 * 0.02          # $200/day
cascade = 10_000 * cascade_cost_per_trace(0.002, 0.02, 0.75)  # $70/day
saving = 1 - cascade / daily_baseline    # 0.65 = 65%
print(f"baseline=${daily_baseline:.0f}/day, cascade=${cascade:.0f}/day, "
      f"saving={saving:.0%}")             # saving=65%
```

*Table 4: Worked cascade cost comparison.*

| Quantity | Formula / value | Result |
|---|---|---|
| Baseline daily spend | 10,000 traces × \$0.02 | \$200/day |
| Proxy share finished | 75% | 7,500 traces |
| Escalated share | 25% | 2,500 traces |
| Cost per trace (cascade) | \$0.002 + 0.25 × \$0.02 | \$0.007 |
| Cascade daily spend | 10,000 × \$0.007 | \$70/day |
| Saving | \$1 − \$70/\$200 | 65% |
| Latency condition | Roughly 70–80% finish at proxy | Acceptable trade-off |

## Key takeaways

- Work the accuracy ladder top-down: prompt refinement, then how the agent works, then model-level interventions; every step requires measurement and an eval gate.
- Fix the Gulf of Specification before building evaluators; about half of early failures disappear with a clarifying prompt line, and few-shot examples must stay disjoint from CI and eval sets.
- Do not force manual step-by-step CoT prompts on reasoning models; remove the instruction, tune the thinking budget when available, and verify on the golden set. Prune legacy prompt workarounds as models improve.
- Medium-effort architectural changes usually deliver the highest real-world return: task decomposition, RAG chunking and reranking, tool-description fixes, context summarization (DoorDash cut hallucinations ~90%), self-consistency voting, and generator-verifier loops.
- High-effort model changes fit narrow tasks after prompting plateaus: LoRA on one GPU, QLoRA 70B on one 48 GB GPU with 50–200 curated examples, DPO and KTO for style failures, and DSPy/TextGrad/OPRO with held-out gating.
- Cost and latency work is gated by evals: match model size to step complexity, cut tokens, put static prompts and tools before dynamic data for KV-cache hits at 10% input price and up to 85% lower TTFT, and use Batch APIs for 50% savings on offline jobs.
- Distillation inherits teacher hallucinations and has weaker calibration on rare inputs; evaluate the student's error profile, and prefer cascades for lower volume.
- Model cascades use a calibrated confidence threshold to send easy queries to a cheap proxy and escalate to an oracle; calibrate offline against oracle agreement, accept 70–80% proxy handling for latency, and let the safe default escalate everything when confidence is uninformative.
- Routing with RouteLLM picks the model up front and achieved 85% cost reduction while keeping 95% of GPT-4 quality; it still needs your own eval gate and monitoring.
- Every accuracy or cost change can introduce new failure modes, so keep analyzing, measuring, and improving.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/01_Courses/Agent_Evaluation/00_Study_Plan|the study plan]].

### Question 1

Your agent fails on obscure user queries, and you are about to build a large evaluator suite around them. Before writing evaluators, what should you check, and why can a one-line prompt edit save weeks of work?

> [!success]- Show solution
> **Answer:** Skim your 10 worst traces and ask whether the prompt actually specifies what you want, checking for a Gulf of Specification such as an undefined term like "homes" that the model reasonably guessed wrong. In the authors' experience about half of early failures are specification errors that vanish with a clarifying one-line prompt edit. Fix specification errors before building evaluators because measuring generalization on an undefined task is pointless.
>
> **Why:** Evaluators measure whether the agent meets a specification; if the specification is missing or ambiguous, evaluator work targets the wrong problem.

### Question 2

You add three few-shot examples to a prompt and CI scores jump by 15 points, but production quality does not change. What probably happened, and what prompt-refinement cautions apply to modern reasoning models?

> [!success]- Show solution
> **Answer:** The few-shot examples were copied from or overlapped with CI and eval cases, which is data leakage and inflates scores without improving generalization. Curate examples from unrelated failure cases and keep them strictly disjoint from CI and evaluation sets; dynamically retrieve similar examples if you have a large library. For reasoning models, do not add "think step by step" because they already generate internal chains of thought and the instruction can interfere with them; remove it and adjust the thinking budget parameter when available, verifying on the golden set.
>
> **Why:** Leaked examples measure memorization, and prompt techniques designed for non-reasoning models can hurt models whose reasoning is built in.

### Question 3

A delivery support agent hallucinates refund policies when delivery histories are long, and prompt examples have not helped. Describe the architectural change you try, its measured impact, and why it sits at the medium-effort rung.

> [!success]- Show solution
> **Answer:** Add context engineering in the form of a dedicated summarization layer that condenses pickup times, location pings, chat messages, and status changes into clean structured facts before the chatbot reads them. The DoorDash case cut hallucinations by about 90% across thousands of simulated conversations in which another LLM played the driver, and the improvement held in production without a model change or retraining. It is medium effort because it changes how the agent works and how accessible information is organized, not which model is used or how its weights are trained.
>
> **Why:** Raw context volume can confuse a model more than missing capability, so organizing context is cheaper and faster than fine-tuning.

### Question 4

When is parameter-efficient fine-tuning justified, and how would you choose between LoRA, QLoRA, and DPO for a task whose outputs are correct but too verbose?

> [!success]- Show solution
> **Answer:** Fine-tuning is justified when a narrow, well-defined task still misses accuracy targets after prompting and architectural fixes, and you have roughly 50–200 high-quality labeled examples. LoRA updates low-rank adapters on a single GPU; QLoRA quantizes the base model to 4-bit so a 70B model can fine-tune on one 48 GB GPU. For correct but overly verbose outputs, the problem is style rather than correctness, so use preference optimization such as DPO with preferred and rejected pairs, or KTO with desirable and undesirable labels, and verify serving and maintenance economics.
>
> **Why:** LoRA and QLoRA address narrow capability gaps cheaply, while preference tuning targets style and quality preferences that prompting alone does not fix.

### Question 5

Your prompt template puts the variable-length user query before a long static system prompt and tool list, and cache hit rate is zero. Explain the mechanism, the fix, and two other ways to cut cost or latency without changing model quality.

> [!success]- Show solution
> **Answer:** Transformer inference caches key and value states for an exact token prefix; when the variable user query comes first, every request has a different prefix and recomputes the whole prompt. Move static system instructions and tool definitions first and dynamic user data last, keeping whitespace and phrasing consistent; Anthropic cache hits cost 10% of base input price and can reduce TTFT by up to 85%. Other options include trimming tokens, putting a cheaper summarization step before multiple calls on a long document, requesting compact formats such as YAML, and using Batch APIs at half cost for asynchronous offline jobs.
>
> **Why:** KV-cache reuse depends on exact prefix matching, and token reduction plus batching lower spend without touching output quality.

### Question 6

You want a cheap proxy model to gate an expensive oracle in a cascade. How do you choose the confidence threshold, what does a `None` threshold mean, and when is the latency trade-off acceptable?

> [!success]- Show solution
> **Answer:** Run proxy and oracle on a held-out set, mark agreement, sort examples by proxy confidence descending, and set the threshold to the confidence at the last position where agreement among the top examples meets the target rate, such as 95%. If no position meets the target, the threshold is `None`, meaning confidence does not separate correct from incorrect and the safe default is to route everything to the oracle with no savings and no broken behavior. Escalated queries pass through both models, so the latency trade-off is acceptable when roughly 70–80% of queries finish at the proxy and average latency still drops.
>
> **Why:** Offline calibration grounds a noisy confidence signal and protects quality when calibration fails.

### Question 7

Compare model cascading with model routing, and explain why RouteLLM's reported result still needs an eval gate in your own application.

> [!success]- Show solution
> **Answer:** A cascade tries the cheap proxy first and escalates to the oracle only when confidence is below the calibrated threshold; routing uses a classifier up front to choose the model directly, avoiding the cascade latency penalty but giving no second chance when a query is misrouted. RouteLLM, trained on Chatbot Arena preferences, achieved 85% cost reduction on MT-Bench while retaining 95% of GPT-4 quality, but that result is on a benchmark and a domain-specific router or traffic distribution can misroute common queries. Gate any routing policy with your own golden set, cost-per-resolved-task comparison, and production monitoring.
>
> **Why:** Reported benchmark savings do not prove quality preservation on your tasks, and misrouting has no fallback safety net.

### Question 8

A team trains a small student model by distillation and replaces a frontier model without changing the eval suite. What failure modes can hide behind the cost saving, and what eval checks must you add before the swap?

> [!success]- Show solution
> **Answer:** Distillation cannot exceed the teacher's quality and inherits teacher hallucinations; the student can also have weaker calibration and degraded accuracy on rare or distribution-shifted inputs that the current golden set under-samples. Before swapping, evaluate the student on the held-out golden set, add tail-slice checks for rare inputs, compare error profiles and calibration, and run shadow or canary production monitoring. Only ship if quality and tail-risk thresholds hold.
>
> **Why:** Aggregate golden-set scores can look unchanged while rare failures increase; the student ceiling and inherited error patterns make tail validation essential.

## References

[1] Shreya Shankar, Hamel Husain (2026). *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. Chapter 12 — accuracy ladder, Gulf of Specification, reasoning-model caveats, context engineering, LoRA/QLoRA, DPO/KTO, prompt optimization, caching, batching, distillation, cascades, and routing.

[2] Edward J. Hu, Yelong Shen, Phillip Wallis et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models.* arXiv:2106.09685. https://arxiv.org/abs/2106.09685 — freezes pretrained weights and injects trainable low-rank decomposition matrices for efficient adaptation.

[3] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman et al. (2023). *QLoRA: Efficient Finetuning of Quantized LLMs.* arXiv:2305.14314. https://arxiv.org/abs/2305.14314 — 4-bit quantization enabling 70B model fine-tuning on a single 48 GB GPU.

[4] Rafael Rafailov, Archit Sharma, Eric Mitchell et al. (2023). *Direct Preference Optimization: Your Language Model is Secretly a Reward Model.* arXiv:2305.18290. https://arxiv.org/abs/2305.18290 — trains directly on preferred/rejected pairs without a separate reward model.

[5] Patrick Lewis, Ethan Perez, Aleksandra Piktus et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* arXiv:2005.11401. https://arxiv.org/abs/2005.11401 — retrieval-augmented generation with a parametric generator and non-parametric memory.

[6] Isaac Ong, Amjad Almahairi, Vincent Wu et al. (2024). *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — learned model routing from preference data achieving large cost reductions while retaining strong quality.

[7] Xuezhi Wang, Jason Wei, Dale Schuurmans et al. (2022). *Self-Consistency Improves Chain of Thought Reasoning in Language Models.* arXiv:2203.11171. https://arxiv.org/abs/2203.11171 — majority voting over sampled reasoning paths.

[8] Aman Madaan, Niket Tandon, Prakhar Gupta et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. https://arxiv.org/abs/2303.17651 — iterative generation followed by self-critique and refinement, related to generator-verifier loops.

[9] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — reasoning model with internal chain of thought, motivating thinking-budget rather than manual CoT prompts.

[10] Jason Wei, Xuezhi Wang, Dale Schuurmans et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* arXiv:2201.11903. https://arxiv.org/abs/2201.11903 — establishes prompt-based chain-of-thought for non-reasoning models.

**Next chapter:** [[AI/01_Courses/Illustrated_Guide_To_AI_Agents/Illustrated_Guide_To_AI_Agents|An Illustrated Guide to AI Agents (Stage 6)]]