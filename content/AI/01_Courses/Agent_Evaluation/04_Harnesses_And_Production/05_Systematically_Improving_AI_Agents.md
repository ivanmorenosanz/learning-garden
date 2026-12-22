---
type: course
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 12"
  - "Anthropic, Building Effective Agents"
  - "Anthropic, Demystifying Evals for AI Agents"
  - "Chen et al., FrugalGPT (2023)"
  - "Ong et al., RouteLLM (2024)"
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
updated: 2026-12-22
---

# 5. Systematically improving AI agents

> Up: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation|Agent Evaluation]] · Theme: [[AI/01_Courses/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/01_Courses/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]] · Next: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|01 — Hands-on agent eval labs]]

**In one sentence:** Systematic improvement closes the Analyze–Measure–Improve loop by applying the cheapest accuracy intervention that addresses the diagnosed failure, then cutting cost and latency only through changes that pass held-out quality evals.

**If you remember only one thing:** Work top-down from prompt refinement to architecture changes to model-level interventions, and gate every accuracy or cost change with the same evaluators so quality never silently drops.

## Objective

By the end of this chapter you will be able to:

- Climb the accuracy ladder top-down: prompt refinement → architecture → model-level changes.
- Recognize when reasoning models should not get manual chain-of-thought prompts.
- Apply context engineering, LoRA/QLoRA, DPO/KTO, and prompt optimization with eval gates.
- Optimize cost and latency with caching, batching, distillation, cascades, and routing without losing quality.

## Guided walkthrough

Every improvement depends on reliable measurement: evaluators, CI regression gates, production monitoring, and confirmed failure modes tell you whether a change helps or hurts. The accuracy ladder has three rungs ordered by effort; exhaust the cheapest before moving down because heavier interventions are harder to debug, slower to maintain, and need more data. The canonical optimization and fine-tuning mechanics live in [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]] and [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]].

### Rung 1 — prompt refinement

Many failures are the **Gulf of Specification**: the prompt does not clearly say what you want. Fix specification errors before building evaluators — skimming your 10 worst traces shows whether the prompt actually said what you wanted; about half of early failures are one-line spec fixes that save weeks of evaluator work. The real estate example: "homes" returned condos and townhomes; add "When the user says 'homes,' default to single-family houses unless they specify otherwise."

Low-effort refinements that belong in this pass:

- **Surgical edits** for one confirmed failure mode, verified on the golden CI set.
- **Curated few-shot examples** targeting failure cases, kept strictly disjoint from CI and eval sets (leakage inflates scores without improving behavior); retrieve examples dynamically if the library is large.
- **Structured outputs** (schemas or constrained decoding) for fixed fields.
- **Role-based guidance** for open-ended tone and reasoning style.
- **Pruning bloated prompts** that contain workarounds newer models handle by default.

Modern caveat: for reasoning models (OpenAI o-series, DeepSeek R1) that generate internal chains of thought, adding "think step by step" can interfere and hurt performance; tune the **thinking budget** parameter when exposed instead, and verify on the golden set.

> [!question]- Think first: A reasoning model gets slightly worse after you add "Think step by step" to its system prompt. What is likely happening, and what should you test instead?
> **Solution:** The reasoning model already generates internal chains of thought, and the explicit instruction can interfere with that process and hurt performance. Remove the manual CoT prompt and tune the model's thinking budget parameter when exposed, then verify both variants on the held-out golden set before keeping a change. Prompt advice from non-reasoning models does not always transfer, and only a controlled comparison on the eval set proves the change helps.

### Rung 2 — change how the agent works

When prompt refinement plateaus, change the architecture around the model. This rung usually delivers the highest real-world return because many failures come from task structure, retrieval, tool interfaces, and context volume.

- **Task decomposition:** replace one monolithic call with focused steps (extract constraints → query tool → filter/summarize → generate), each independently evaluable.
- **RAG tuning:** rework the query, adjust chunking, tune top-k, add a reranker.
- **Tool-schema / ACI fixes:** if the model repeatedly passes "next Saturday" to a `YYYY-MM-DD` parameter, change the description to `date: string in YYYY-MM-DD format (e.g., "2025-03-10")` before concluding the model cannot call tools.
- **Context engineering:** structure the data instead of dumping raw logs. The DoorDash case: a driver-support chatbot hallucinated refund policies whenever raw delivery histories were dumped into the prompt; adding a summarization layer that condensed pickup times, location pings, chat messages, and status changes into structured facts cut hallucinations by **about 90%** across thousands of simulated conversations, and the result held in production with no model change.
- **Self-consistency voting:** sample the same prompt several times at temperature > 0 and take the majority for high-stakes judgments.
- **Generator-verifier loops:** a second LLM call checks the draft against source data and persona; apply it to the most important outputs because it adds latency and cost. Add cheap synchronous checks and guardrails here too (regex checks, SQL parsing).

> [!question]- Think first: A support chatbot for drivers invents refund policies whenever a delivery history is long, and prompt examples have not fixed it. What medium-effort intervention fits, and how would you prove it worked before production?
> **Solution:** Apply context engineering: add a dedicated delivery-history summarization layer that condenses pickup times, locations, chat messages, and status changes into structured facts before the chatbot sees them. Validate with thousands of simulated conversations in which another LLM plays the driver, measure hallucination rates before and after, and then confirm the fix in production monitoring. The failure came from raw information volume, and reorganizing context is cheaper and faster than fine-tuning or switching models.

### Rung 3 — model-level changes

Move to model-level interventions only after prompting and architecture changes are exhausted. They need more labeled data, more maintenance, and stronger eval discipline.

- **LoRA / QLoRA:** continue training on your own input/output examples when hundreds of high-quality labeled examples exist and prompting cannot fix generalization. LoRA updates small low-rank adapters on a **single GPU** (A100/H100) in hours; QLoRA quantizes the base model to **4-bit** during training so a **70B** model fine-tunes on one **48 GB** GPU; **50–200 high-quality examples** often suffice on a narrow task.
- **Preference optimization:** **DPO** trains on preferred/rejected pairs; **KTO** on individual desirable/undesirable labels. Use them for style failures (correct but overly verbose), not correctness.
- **Serving economics:** fine-tuned models run on your GPUs with vLLM or TGI, or through providers; verify savings exceed training, serving, and maintenance costs. For hard-to-detect failures, a lightweight asynchronous human review interface on a small sample feeds annotations and reveals evaluator blind spots.
- **Automated prompt optimization:** DSPy, TextGrad, and OPRO search prompt variations against your eval metric; they need a well-defined evaluation function and typically **50+ labeled examples**, and candidates must be scored on a **held-out golden set** and kept under CI regression tests.

### Cost and latency optimization gated by evals

Once accuracy meets requirements, find the biggest cost drivers and verify quality holds:

- **Match model size to step complexity:** small models for sentiment, structured field extraction, and basic intent recognition; large models for complex reasoning and high-stakes accuracy.
- **Cut tokens and use prefix caching:** put static instructions and tool definitions **before** dynamic user data. Anthropic prompt caching charges cache hits at **10% of base input token price** and can cut long-prompt TTFT by **up to 85%**; caching requires an **exact** prefix match, so a variable-length username placed before instructions destroys hits. Also trim context, request compact formats, and summarize long documents once upstream.
- **Batch APIs and distillation:** the OpenAI Batch API processes requests within 24 hours at **half the price** of synchronous calls, suitable for offline jobs. Distillation trains a small student on teacher-generated labels; the student cannot exceed the teacher, inherits hallucinations, and has weaker calibration on rare or distribution-shifted inputs — evaluate its error profile (see also [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]).
- **Model cascades (FrugalGPT):** send each request to a cheap proxy first and escalate to an expensive oracle only when confidence is below a threshold calibrated offline on a held-out set (sort by proxy confidence, find the last position where agreement with the oracle meets target, e.g. 95%). Confidence may come from logprobs for classification or structured verbalized confidence (noisy, especially on RLHF-tuned models). If confidence does not separate correct from incorrect, calibration returns **no threshold** and the safe default escalates everything — no savings but nothing broken. Escalated queries pass through both models, so accept the latency trade-off only when roughly **70–80%** of queries finish at the proxy.
- **Model routing with RouteLLM:** a classifier picks the model up front, avoiding the cascade latency penalty but giving no second chance on misroutes; RouteLLM achieved **85% cost reduction on MT-Bench while maintaining 95% of GPT-4 quality**, but any routing policy needs your own quality evals and post-launch monitoring.

> [!question]- Think first: Your proxy scores every trace at 0.9 confidence, yet its answers only match the oracle slightly more often than chance. What happens when you calibrate the cascade threshold, and what should you fix before expecting savings?
> **Solution:** The confidence score does not separate correct from incorrect, so the offline sweep cannot find a threshold meeting the target agreement rate and the safe default routes every request to the oracle. There is no savings but also no broken behavior. Fix the proxy's calibration or choose a different proxy so that confidence correlates with oracle agreement, and measure that correlation on held-out examples before deploying the cascade. Threshold tuning cannot manufacture information that confidence scores do not contain, and the safe fallback protects quality.

## Worked scenario: choosing the next intervention

A delivery-support agent hallucinates refund policies on long histories. Tracing shows the failure comes from raw context volume, not model capability. The selection matrix points to context engineering (medium effort), validated on thousands of simulated driver conversations before production. Separately, a team wants to cut judge spend from $200/day (10,000 traces at $0.02). A $0.002 proxy handles 75% of queries; escalated queries also pass through the proxy, so cost per trace is $0.002 + 0.25 × $0.02 = $0.007 → **$70/day**, a **65% saving** while holding the 95% agreement target. Compare this with routing (no second chance on misroutes) and always gate both with your golden set and cost-per-resolved-task Pareto analysis.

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

### 1. Your agent fails on obscure user queries, and you are about to build a large evaluator suite around them. Before writing evaluators, what should you check, and why can a one-line prompt edit save weeks of work?

> [!success]- Show solution
> **Answer:** Skim your 10 worst traces and ask whether the prompt actually specifies what you want, checking for a Gulf of Specification such as an undefined term like "homes" that the model reasonably guessed wrong. In the authors' experience about half of early failures are specification errors that vanish with a clarifying one-line prompt edit. Fix specification errors before building evaluators because measuring generalization on an undefined task is pointless.
> **Why:** Evaluators measure whether the agent meets a specification; if the specification is missing or ambiguous, evaluator work targets the wrong problem.

### 2. You add three few-shot examples to a prompt and CI scores jump by 15 points, but production quality does not change. What probably happened, and what prompt-refinement cautions apply to modern reasoning models?

> [!success]- Show solution
> **Answer:** The few-shot examples were copied from or overlapped with CI and eval cases, which is data leakage and inflates scores without improving generalization. Curate examples from unrelated failure cases and keep them strictly disjoint from CI and evaluation sets; dynamically retrieve similar examples if you have a large library. For reasoning models, do not add "think step by step" because they already generate internal chains of thought and the instruction can interfere with them; remove it and adjust the thinking budget parameter when available, verifying on the golden set.
> **Why:** Leaked examples measure memorization, and prompt techniques designed for non-reasoning models can hurt models whose reasoning is built in.

### 3. A delivery support agent hallucinates refund policies when delivery histories are long, and prompt examples have not helped. Describe the architectural change you try, its measured impact, and why it sits at the medium-effort rung.

> [!success]- Show solution
> **Answer:** Add context engineering in the form of a dedicated summarization layer that condenses pickup times, location pings, chat messages, and status changes into clean structured facts before the chatbot reads them. The DoorDash case cut hallucinations by about 90% across thousands of simulated conversations in which another LLM played the driver, and the improvement held in production without a model change or retraining. It is medium effort because it changes how the agent works and how accessible information is organized, not which model is used or how its weights are trained.
> **Why:** Raw context volume can confuse a model more than missing capability, so organizing context is cheaper and faster than fine-tuning.

### 4. When is parameter-efficient fine-tuning justified, and how would you choose between LoRA, QLoRA, and DPO for a task whose outputs are correct but too verbose?

> [!success]- Show solution
> **Answer:** Fine-tuning is justified when a narrow, well-defined task still misses accuracy targets after prompting and architectural fixes, and you have roughly 50–200 high-quality labeled examples. LoRA updates low-rank adapters on a single GPU; QLoRA quantizes the base model to 4-bit so a 70B model can fine-tune on one 48 GB GPU. For correct but overly verbose outputs, the problem is style rather than correctness, so use preference optimization such as DPO with preferred and rejected pairs, or KTO with desirable and undesirable labels, and verify serving and maintenance economics.
> **Why:** LoRA and QLoRA address narrow capability gaps cheaply, while preference tuning targets style and quality preferences that prompting alone does not fix.

### 5. Your prompt template puts the variable-length user query before a long static system prompt and tool list, and cache hit rate is zero. Explain the mechanism, the fix, and two other ways to cut cost or latency without changing model quality.

> [!success]- Show solution
> **Answer:** Transformer inference caches key and value states for an exact token prefix; when the variable user query comes first, every request has a different prefix and recomputes the whole prompt. Move static system instructions and tool definitions first and dynamic user data last, keeping whitespace and phrasing consistent; Anthropic cache hits cost 10% of base input price and can reduce TTFT by up to 85%. Other options include trimming tokens, putting a cheaper summarization step before multiple calls on a long document, requesting compact formats such as YAML, and using Batch APIs at half cost for asynchronous offline jobs.
> **Why:** KV-cache reuse depends on exact prefix matching, and token reduction plus batching lower spend without touching output quality.

### 6. You want a cheap proxy model to gate an expensive oracle in a cascade. How do you choose the confidence threshold, what does a `None` threshold mean, and when is the latency trade-off acceptable?

> [!success]- Show solution
> **Answer:** Run proxy and oracle on a held-out set, mark agreement, sort examples by proxy confidence descending, and set the threshold to the confidence at the last position where agreement among the top examples meets the target rate, such as 95%. If no position meets the target, the threshold is `None`, meaning confidence does not separate correct from incorrect and the safe default is to route everything to the oracle with no savings and no broken behavior. Escalated queries pass through both models, so the latency trade-off is acceptable when roughly 70–80% of queries finish at the proxy and average latency still drops.
> **Why:** Offline calibration grounds a noisy confidence signal and protects quality when calibration fails.

### 7. Compare model cascading with model routing, and explain why RouteLLM's reported result still needs an eval gate in your own application.

> [!success]- Show solution
> **Answer:** A cascade tries the cheap proxy first and escalates to the oracle only when confidence is below the calibrated threshold; routing uses a classifier up front to choose the model directly, avoiding the cascade latency penalty but giving no second chance when a query is misrouted. RouteLLM, trained on Chatbot Arena preferences, achieved 85% cost reduction on MT-Bench while retaining 95% of GPT-4 quality, but that result is on a benchmark and a domain-specific router or traffic distribution can misroute common queries. Gate any routing policy with your own golden set, cost-per-resolved-task comparison, and production monitoring.
> **Why:** Reported benchmark savings do not prove quality preservation on your tasks, and misrouting has no fallback safety net.

## Further investigation

- Canonical cascades, routing, and cost optimization: [[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Optimization_Cascades_And_Routing|Agent Optimization, Cascades, and Routing]]
- Canonical LoRA/QLoRA, DPO/KTO, and GPU memory math: [[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Finetuning, Datasets, and GPU Memory]]
- Next step: [[AI/03_Labs_And_Practice/Agent_Evaluation/01_Agent_Eval_7_Labs|01 — Hands-on agent eval labs]]
- Review the course: [[AI/03_Labs_And_Practice/Cheat_Sheets/Agent_Evaluation_Cheat_Sheet|Agent Evaluation Cheat Sheet]] · [[AI/03_Labs_And_Practice/Practice_Exams/Agent_Evaluation_Exam_35Q|Agent Evaluation Exam (35Q)]]
