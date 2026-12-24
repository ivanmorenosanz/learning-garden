---
type: concept
domain: AI
level: advanced
status: consolidated
sources:
  - "Shreya Shankar and Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 12"
  - "Chip Huyen, AI Engineering (O'Reilly Media, 2025), Ch. 4"
  - "Chen et al. (2023) — FrugalGPT, arXiv:2305.14078"
  - "Ong et al. (2024) — RouteLLM: Learning to Route LLMs with Preference Data, arXiv:2406.18665"
related:
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Agent_Evaluation_And_Error_Analysis|Agent Evaluation and Error Analysis]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Pass_k_And_Eval_Statistics|Pass@k and Evaluation Statistics]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Finetuning_Datasets_And_GPU_Memory|Fine-Tuning, Datasets, and GPU Memory]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]"
  - "[[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]]"
  - "[[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]]"
tags:
  - ai
  - ai-engineering
  - evaluation
  - optimization
  - cost-optimization
  - fine-tuning
  - routing
created: 2026-12-22
updated: 2026-12-24
---

# Agent Optimization, Cascades, and Routing

> Up: [[AI/00_MOCs/MOC_AI|AI Engineering MOC]] · Group: [[AI/00_MOCs/MOC_AI#04 — Evaluation, observability, and alignment|Evaluation, observability, and alignment]]

> [!abstract] Abstract
> Systematic agent improvement closes the Analyze–Measure–Improve loop by applying the cheapest intervention that addresses the diagnosed failure — prompt refinement first, then architecture and context, then model-level changes — and only then cutting cost and latency behind held-out quality gates [1]. Chen et al.'s proxy-oracle cascade for large language models shows how a calibrated confidence threshold can route most queries to a cheap model while preserving frontier accuracy, and RouteLLM extends the idea to preference-trained up-front routing between strong and weak models [3][4]. This concept walks the accuracy ladder, cost and latency levers, offline cascade threshold calibration with a safe `None` fallback, RouteLLM routing, and the seven-axis build-versus-buy decision that precedes model selection [1][2][3][4].

**In one sentence:** Systematic improvement closes the Analyze–Measure–Improve loop by applying the cheapest accuracy intervention that addresses the diagnosed failure, then cutting cost and latency only through changes that pass held-out quality evals.

**If you remember only one thing:** Work the accuracy ladder top-down — prompt refinement, then architecture and context, then model-level changes — and gate every accuracy or cost change with the same evaluators so quality never silently drops.

> [!info] New to optimization and routing?
> A hospital triage desk sends routine cases to a nurse practitioner and escalates only uncertain cases to a specialist. Cascades and routers are that triage for models: cheap-first with escalation preserves quality at lower average cost, while up-front routing picks the right tier without a retry round-trip.

```mermaid
flowchart TD
    F["Diagnosed failure from traces or CI"] --> Q1{"Prompt ambiguous or underspecified?"}
    Q1 -->|"Yes"| P["Low effort: prompt refinement + curated examples"]
    Q1 -->|"No"| Q2{"Architecture, context, retrieval, or tools fix it?"}
    Q2 -->|"Yes"| M["Medium effort: decomposition, RAG tuning, ACI, summarization, verification"]
    Q2 -->|"No"| H["High effort: LoRA/QLoRA, preference tuning, automated prompt optimization"]
    P --> GATE["Held-out eval gate: accuracy + cost + latency"]
    M --> GATE
    H --> GATE
    GATE -->|"fail"| F
    GATE -->|"pass"| COST["Cost levers: smaller model, prefix cache, batch, cascade, router"]
    COST --> PROD["Monitor quality, latency, and cost in production"]
```
*Figure 1: The top-down accuracy and cost optimization ladder. Accuracy interventions are tried from cheapest to most expensive, and every cost or latency optimization is gated by the same held-out evaluators [1][2].*

## 1. Intuition and mental model

Every improvement depends on reliable measurement. Evaluators, CI regression gates, production monitoring, and confirmed failure modes tell you whether a change helps or hurts; without them, prompt edits and cost cuts are guesses. The lifecycle closes here: read traces and identify failure modes, build evaluators, integrate them into CI, and then make accuracy and cost improvements using that evidence.

Think of tuning a racing bicycle: you tighten the seat and adjust tire pressure before redesigning the frame, and you only swap the engine after lighter adjustments stop helping. Every change is timed on the same track so you know it actually made the bike faster rather than just feeling different.

The accuracy ladder has three rungs ordered by effort and cost. Exhaust the cheapest rung before moving down, because heavier interventions are harder to debug, slower to maintain, and need more data.

1. **Low effort: prompt refinement.** Clarify instructions, close specification gaps, add curated examples, adjust output structure.
2. **Medium effort: change how the agent works.** Decompose tasks, tune retrieval, fix tool interfaces, engineer context, add voting or verification loops. This rung usually delivers the highest real-world return.
3. **High effort: model-level changes.** Parameter-efficient fine-tuning, preference optimization, and automated prompt optimization, each gated by held-out evals.

Model selection sits upstream of all of this: before optimizing prompts or serving cost, pick the hosting mode and candidate models deliberately rather than defaulting to the most expensive API or an early self-hosted cluster.

## 2. Internal mechanics (deep dive)

### Low effort: prompt refinement and the Gulf of Specification

The fastest improvement is usually a clearer prompt. Many failures come from the **Gulf of Specification**: the prompt does not clearly say what you want, so the model makes a reasonable guess that happens to be wrong. These are the cheapest failures to fix because only prompt editing changes, not model generalization.

A real estate example makes it concrete. A user asks for homes near downtown, and the model returns houses, condos, and townhomes while the user wanted only single-family houses. The prompt said to search for listings matching user preferences but never defined "homes." Adding "When the user says 'homes,' default to single-family houses unless they specify otherwise, for example 'condos' or 'townhomes'" fixes an entire class of errors.

Fix specification errors before building evaluators, because measuring generalization on an undefined task is pointless. Skim your **10 worst traces** and ask whether the prompt actually said what you wanted; in the authors' experience, **about half of early failures are specification errors** that vanish with a one-line edit, saving weeks of evaluator development on a non-model limitation.

Prompt refinements that belong in this low-effort pass:

- **Failure-driven surgical edits:** change only the instruction that addresses a confirmed failure mode from error analysis, then verify with the golden CI set.
- **Curated few-shot examples:** add two or three representative input/output pairs that target failure cases, kept **strictly disjoint from CI and evaluation sets**. Reusing CI cases as few-shot examples inflates eval scores without improving behavior on new inputs, which is data leakage. If you maintain a large example library, retrieve the most similar examples dynamically by embedding similarity to avoid prompt bloat.
- **Structured outputs:** use schemas or constrained decoding for fixed fields instead of relying on prose formatting instructions.
- **Role-based guidance:** a persona such as "You are a careful tax advisor" guides tone and reasoning style for open-ended tasks.
- **Pruning bloated prompts:** remove legacy prescriptive workarounds that newer models handle by default. Pruned prompts are cheaper, faster, and sometimes more accurate because the model applies its own judgment.

One modern caveat applies to chain-of-thought prompting. Asking for step-by-step reasoning improves correctness and completeness for logic and multi-step tasks on models without built-in reasoning. However, reasoning models such as OpenAI o-series and DeepSeek R1 generate internal chains of thought; adding "think step by step" can interfere with their own reasoning and hurt performance. For reasoning models, adjust the **thinking budget** parameter when it is exposed instead of forcing manual CoT prompts.

> [!question]- Think first: A reasoning model gets slightly worse after you add "Think step by step" to its system prompt. What is likely happening, and what should you test instead?
> **Solution:** The reasoning model already generates internal chains of thought, and the explicit instruction can interfere with that process and hurt performance. Remove the manual CoT prompt and tune the model's thinking budget parameter when exposed, then verify both variants on the held-out golden set before keeping a change. Prompt advice from non-reasoning models does not always transfer, and only a controlled comparison on the eval set proves the change helps.

### Medium effort: changing how the agent works

When prompt refinement plateaus, change the architecture around the model. In practice this rung delivers the highest real-world return because many failures come from task structure, retrieval quality, tool interfaces, and context volume rather than model capability.

**Task decomposition.** Replace one monolithic LLM call with focused deterministic steps. A research agent might extract user constraints, query a database or search tool, filter or summarize results, and then generate the final answer. Each step becomes easier to evaluate independently, and you can trace an error to bad retrieval or incorrect filtering instead of debugging a single opaque call.

**RAG chunking and retrieval tuning.** In many agents retrieval quality drives performance more than generation quality. Rework the query sent to the retriever, adjust document chunking, tune the number of chunks retrieved, and add a lightweight reranking step before passing results to the LLM. See [[AI/02_Atomic_Concepts/02_LLM_Apps_And_RAG/Chunking_And_Contextual_Retrieval|Chunking and Contextual Retrieval]] for the retrieval-side mechanics.

**Tool-schema and agent-computer interface fixes.** When the model repeatedly calls a tool with the wrong argument format or omits parameters, revisit the tool description before concluding the model cannot call tools. If `check_calendar` expects `YYYY-MM-DD` while the model passes "next Saturday" or "March 10th," change the description from `date: string` to `date: string in YYYY-MM-DD format (e.g., "2025-03-10")`. That one interface fix repairs argument generation for every scheduling query. See [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Agent_Loops_Planning_And_ACI|Agent Loops, Planning, and ACI]] for the wider agent-computer interface design.

**Context engineering.** Organize the information the model sees instead of dumping raw data into the prompt. The DoorDash case study shows the leverage: a customer support chatbot for dashers invented refund policies and misinterpreted order details because every delivery-history event such as pickup time, location pings, chat messages, and status changes was dumped into the prompt and confused the model by volume. Adding a layer that **summarizes relevant delivery history into clean, structured form** before the chatbot cut hallucinations by **about 90%** across thousands of simulated conversations generated by another LLM playing a dasher, and the result held up in production. No model change and no retraining were required, only better organization of accessible data.

**Self-consistency voting.** For reasoning or judgment tasks, run the same prompt several times at temperature above zero and take the majority answer. If intent classification sampled three times yields two "scheduling request" and one "listing question," return "scheduling request." Multiple calls cost more per query, so reserve voting for high-stakes decisions where correctness beats speed.

**Generator-verifier loops.** After the agent drafts an output, a separate LLM call checks whether the email accurately reflects listing data and matches the client persona. Verification catches missed errors at the cost of latency and a second call, so apply it to the most important outputs rather than every request. Cheap synchronous checks and guardrails belong here too, such as regex checks for sensitive patterns or SQL parsing before a database call.

> [!question]- Think first: A support chatbot for drivers invents refund policies whenever a delivery history is long, and prompt examples have not fixed it. What medium-effort intervention fits, and how would you prove it worked before production?
> **Solution:** Apply context engineering: add a dedicated delivery-history summarization layer that condenses pickup times, locations, chat messages, and status changes into structured facts before the chatbot sees them. Validate with thousands of simulated conversations in which another LLM plays the driver, measure hallucination rates before and after, and then confirm the fix in production monitoring. The failure came from raw information volume, and reorganizing context is cheaper and faster than fine-tuning or switching models.

### High effort: model-level changes

Move to model-level interventions only after prompt refinement and architectural changes are exhausted. They need more labeled data, more engineering maintenance, and stronger eval discipline.

**Fine-tuning with LoRA or QLoRA.** Continue training a pretrained model on your own input/output examples when hundreds of high-quality labeled examples exist and prompting alone cannot fix generalization. In practice teams start with parameter-efficient fine-tuning: **LoRA** updates small sets of low-rank adapter matrices instead of all parameters, letting you fine-tune on a **single GPU** such as an A100 or H100 in hours rather than a multi-GPU cluster for days. **QLoRA** quantizes the base model to **4-bit** during training, enabling a **70B** model to fine-tune on a single **48 GB** GPU. Often **50–200 high-quality examples** are enough for meaningful improvement on a narrow task.

**Preference optimization.** Direct preference optimization, **DPO**, trains on pairs of outputs where one is preferred; **KTO** trains on individual outputs labeled desirable or undesirable. Preference tuning fits failures that are about style or quality, such as correct but overly verbose answers, rather than correctness.

**Serving economics and operations.** Fine-tuned models run on your own GPUs with vLLM or TGI, or through inference providers such as Together AI, Fireworks, or Modal. Verify that savings from a smaller fine-tuned model exceed training, serving, and maintenance costs over time. For high-stakes or hard-to-detect failures, a lightweight asynchronous human review interface on a small sample of outputs supplies annotations that feed fine-tuning datasets and reveal issues evaluators miss.

**Automated prompt optimization.** Frameworks such as **DSPy**, **TextGrad**, and **OPRO** search prompt variations using your evaluation metrics as the objective. They can find wordings humans would not try, but they require a well-defined evaluation function and enough labeled examples, typically 50 or more. Always score candidate prompts on a **held-out golden set**, never on the set used to optimize them, and keep the winning prompt under CI regression tests. Wait to reach for these tools until quicker manual prompt and architecture fixes are exhausted, because heavier techniques are harder to debug and maintain.

### Cost and latency optimization gated by evals

Once accuracy meets requirements, find the biggest cost drivers, make targeted changes, and verify with evaluators that quality holds. Cost optimizations can silently degrade accuracy, so every rung on the cost ladder needs the same eval gate as an accuracy change.

#### Match model size to task complexity

Not every step needs the most powerful or expensive model. Map each task to the smallest model that meets its accuracy requirements. Small models handle simple high-volume work such as sentiment classification, field extraction from structured text, and basic intent recognition. The largest models handle advanced reasoning, complex instruction following, and high-stakes accuracy. In the real estate agent, a small model classifies messages as listing questions, scheduling requests, or general inquiries, and only complex comparative questions route to a more capable model.

#### Cut token usage and prefix caching

Fewer tokens mean lower cost. Keep instructions concise, tune how many retrieved documents enter the prompt, instruct conciseness where appropriate, and request compact output formats such as YAML when structure is known. If several LLM calls analyze the same long document, add an upfront step where a cheaper model summarizes it once and downstream calls operate on the shorter summary.

Make prompts **cache-friendly** by putting static content first. Many providers cache intermediate transformer key and value states so repeated requests reusing the exact same token prefix skip recomputing that prefix. Anthropic prompt caching introduced in 2024 made cache hits cost **10% of the base input token price**, a 90% reduction, while cutting latency on long prompts by **up to 85%** (TTFT). Caching requires an **exact** prefix match: one different token, including a whitespace difference, invalidates the cache from that point forward.

Order prompts as static system instructions and tool definitions first, dynamic user data last, and keep formatting and phrasing consistent. If a template inserts a variable-length username before the main instructions, every request computes from scratch. For platform-level caching and routing details, see [[AI/02_Atomic_Concepts/05_Production_And_Governance/Caching_And_Model_Routing|Caching and Model Routing]] and [[AI/02_Atomic_Concepts/03_Prompting_Agents_And_Protocols/Prompt_Caching_And_Context_Engineering|Prompt Caching and Context Engineering]].

#### Batch APIs, distillation, and inference-time efficiency

**Batch APIs.** For non-time-sensitive work, group requests into a single batch call to reduce per-request overhead and unlock provider discounts. The OpenAI Batch API processes requests within a 24-hour window at **half the cost** of synchronous calls. Batch works for offline tasks such as evaluating a day of traces, summarizing a document backlog, or scoring a CI dataset, not for real-time user-facing requests.

**Distillation.** A large, well-performing teacher model generates labeled outputs on unlabeled examples, and a smaller student model is fine-tuned to mimic the teacher at a fraction of inference cost. Distillation makes data generation cheap and scalable, but the student cannot exceed the teacher and inherits the teacher's hallucinations. Students also show **worse calibration on rare or distribution-shifted inputs**. Evaluate the student with the same golden set and online monitoring, compare its error profile to the teacher's, and account for serving infrastructure costs. For lower-volume tasks, a model cascade may be a better fit than hosting a custom student.

**Speculative decoding and serving-level latency.** On the serving side, a small draft model proposes several tokens that a larger target model verifies in one forward pass, cutting time-per-token without changing output distribution when configured with rejection sampling; continuous batching and paged KV memory raise GPU utilization. These are serving-engine levers rather than prompt or architecture levers, and belong with [[AI/02_Atomic_Concepts/05_Production_And_Governance/Inference_Serving_And_Batching|Inference Serving and Batching]]. Remember the economic asymmetry: API pricing scales linearly per token, while self-hosted GPU compute drops sharply in cost-per-token as utilization climbs, because an idle cluster costs almost the same serving 1M tokens/day as 1B tokens/day.

### Model cascades with FrugalGPT

A cascade keeps quality while cutting spend by sending each request to a cheap **proxy** model first and escalating to an expensive **oracle** model only when the proxy is not confident. Suppose a production LLM-as-judge evaluator costs `$0.02` per trace; at 10,000 traces per day that is `$200/day`. Set a target agreement rate between cascade output and oracle output, for example **95% agreement**, and minimize oracle calls while meeting it. The expensive oracle is your best current system and does not need to be perfect.

A cascade needs a binary verdict and a confidence score from the proxy. LLM-as-judge fits naturally because it is already a binary classifier; for open-ended tasks, ask for structured output with both the answer and a verbalized confidence field. Confidence is noisy, so do not take logprobs or verbalized scores at face value. Instead, run proxy and oracle on the same held-out examples and check two things: when the proxy reports high confidence, does its answer match the oracle, and when they match, does the proxy report high confidence? That relationship locates the threshold.

For classification prompts, use **logprobs**: probabilities for true and false at the next step can be exponentiated and normalized, and the higher value is the confidence. For open-ended answers spanning many tokens, the API provides no probability for the whole answer, so use structured verbalized confidence with caution. Base models tend to be better calibrated than instruction-tuned models because RLHF biases models toward expressing confidence when unwarranted.

#### Offline calibration algorithm

Offline calibration finds the threshold `t` on a held-out evaluation set of N examples:

1. Run the proxy on all N examples and record each answer and confidence score.
2. Run the oracle on all N examples and record each answer.
3. Mark whether the proxy answer matches the oracle answer for each example.
4. Sort examples by proxy confidence, highest first.
5. Walk down the sorted list and compute the match rate among examples `1..i` at each position.
6. Set `t` to the confidence score at the last position where match rate is at least the target `r`.

At runtime, send every query to the proxy first; return its answer when confidence is at least `t`, and escalate to the oracle when it is below `t`. If confidence does not separate correct from incorrect, calibration finds no valid threshold and the cascade sends everything to the oracle, which is the **safe default**: no savings, but nothing broken. Cascaded queries pass through both models and are slower than calling the oracle directly, so accept the extra latency only when roughly **70–80%** of queries finish at the proxy and average latency still drops. For more than two cost levels, chain models cheapest first, each with its own calibrated threshold.

#### Worked cost-savings math

Assume the proxy costs `$0.002` per trace, the oracle costs `$0.02`, and the calibrated threshold lets the proxy handle **75%** of traffic while 25% escalates. Every escalated trace pays for *both* the proxy attempt and the oracle call:

```text
Proxy-handled trace:      $0.002
Escalated trace:          $0.002 (proxy) + $0.020 (oracle) = $0.022

Average cost per trace = 0.75 * $0.002 + 0.25 * $0.022
                       = $0.0015 + $0.0055
                       = $0.007 per trace

Oracle-only baseline   = $0.020 per trace
Savings                = ($0.020 - $0.007) / $0.020 = 65%
```

At 10,000 traces per day, spend drops from `$200/day` to `$70/day`. The formula generalizes as `cost = p_proxy * c_proxy + p_escalate * (c_proxy + c_oracle)`, so an escalation rate near zero is what makes the savings dramatic; if the threshold escalates most traffic, the cascade becomes *more* expensive than calling the oracle directly because the proxy cost is pure overhead.

> [!question]- Think first: Your proxy scores every trace at 0.9 confidence, yet its answers only match the oracle slightly more often than chance. What happens when you calibrate the cascade threshold, and what should you fix before expecting savings?
> **Solution:** The confidence score does not separate correct from incorrect, so the offline sweep cannot find a threshold meeting the target agreement rate and the safe default routes every request to the oracle. There is no savings but also no broken behavior. Fix the proxy's calibration or choose a different proxy so that confidence correlates with oracle agreement, and measure that correlation on held-out examples before deploying the cascade. Threshold tuning cannot manufacture information that confidence scores do not contain, and the safe fallback protects quality.

#### Python: offline cascade threshold calibration

The snippet below calibrates a cascade threshold by sweeping proxy confidence against held-out oracle agreement, then reports accepted proxy rate, agreement among accepted cases, and an illustrative cost ratio. It uses only the standard library and runs with `python3`.

```python
from __future__ import annotations

from dataclasses import dataclass
from statistics import mean
from typing import Sequence


@dataclass(frozen=True)
class CalibrationExample:
    example_id: str
    proxy_answer: str
    proxy_confidence: float
    oracle_answer: str


def answers_match(example: CalibrationExample) -> bool:
    return example.proxy_answer.strip().lower() == example.oracle_answer.strip().lower()


def calibrate_cascade_threshold(
    examples: Sequence[CalibrationExample],
    *,
    target_agreement: float = 0.95,
) -> float | None:
    if not 0.0 < target_agreement <= 1.0:
        raise ValueError("target_agreement must be in (0, 1]")
    if not examples:
        raise ValueError("examples must not be empty")

    ordered = sorted(examples, key=lambda e: e.proxy_confidence, reverse=True)
    matches_so_far = 0
    threshold: float | None = None

    for position, example in enumerate(ordered, start=1):
        matches_so_far += int(answers_match(example))
        agreement = matches_so_far / position
        if agreement >= target_agreement:
            threshold = example.proxy_confidence

    return threshold


def evaluate_threshold(
    examples: Sequence[CalibrationExample],
    threshold: float | None,
    *,
    proxy_cost_ratio: float = 0.1,
) -> dict[str, float | int | None]:
    accepted = [
        example
        for example in examples
        if threshold is not None and example.proxy_confidence >= threshold
    ]
    escalated = len(examples) - len(accepted)
    accepted_agreement = (
        mean(answers_match(example) for example in accepted) if accepted else 0.0
    )
    total_cost = (
        len(accepted) * proxy_cost_ratio + escalated * (proxy_cost_ratio + 1.0)
    )
    return {
        "threshold": threshold,
        "accepted_by_proxy": len(accepted),
        "escalated_to_oracle": escalated,
        "accepted_agreement": round(accepted_agreement, 3),
        "normalized_cost": round(total_cost, 2),
        "all_oracle_cost": round(len(examples) * 1.0, 2),
    }


def main() -> None:
    examples = [
        CalibrationExample("e1", "pass", 0.98, "pass"),
        CalibrationExample("e2", "fail", 0.88, "pass"),
        CalibrationExample("e3", "pass", 0.95, "pass"),
        CalibrationExample("e4", "fail", 0.97, "fail"),
        CalibrationExample("e5", "pass", 0.64, "pass"),
        CalibrationExample("e6", "fail", 0.52, "pass"),
        CalibrationExample("e7", "pass", 0.81, "pass"),
        CalibrationExample("e8", "pass", 0.42, "fail"),
    ]

    threshold = calibrate_cascade_threshold(examples, target_agreement=0.95)
    print("calibrated threshold:", threshold)
    print(evaluate_threshold(examples, threshold))


if __name__ == "__main__":
    main()
```

The sweep returns `None` when no position reaches the target agreement rate, which tells your production logic to route everything to the oracle rather than trusting an unvalidated threshold.

### Model routing with RouteLLM

Routing differs from cascading: a **classifier decides up front** which model handles each query, so the cheap model is not tried first. Simple queries go directly to a fast, cheap model, and complex queries go directly to a capable expensive model. Routing avoids the cascade latency penalty, but it needs a reliable classifier, and **misrouted queries get no second chance**. Some teams combine both approaches: a router handles obvious cases and a cascade handles the ambiguous middle.

Off-the-shelf routing is available. **RouteLLM**, an open-source router trained on Chatbot Arena human preference data, achieved **85% cost reduction on MT-Bench while maintaining 95% of GPT-4 quality**. Managed alternatives include Microsoft Foundry Model Router and Martian. Any routing policy must be evaluated against the same quality evals and monitored after launch, because cost savings that degrade accuracy silently are not savings.

A semantic router classifies by intent or complexity from the query text or embedding similarity; a complexity router scores predicted difficulty before generation. Both are classifiers, so their calibration and error cost (a hard query sent to a weak model, or an easy query sent to the expensive model) must be measured on held-out traffic before enabling.

### Model selection and build versus buy (Chip Huyen's seven-axis framework)

Before comparing specific models, narrow the candidate pool by deciding **whether to use a commercial API or self-host an open-weight model** (or use a third-party API hosting an open-weight model).

First, clarify terminology and licensing: most "open-source" models are actually **open-weight** — their weights are downloadable, but their training data is private. Always inspect the license for three questions:

1. Does it allow **commercial use**?
2. Are there **scale or usage caps** (for example, a 700M monthly-active-user threshold in some community licenses)?
3. Does it allow using outputs for **synthetic data or model distillation** (training another model)?

| Axis | Model APIs (proprietary or hosted open) | Self-hosted open-weight models |
|---|---|---|
| **Data privacy** | Data leaves your network; policy changes and accidental leaks are a risk (unless private cloud/VPC deployment) | Data stays inside your infrastructure |
| **Data lineage and IP** | Vendors may offer legal indemnification or certifications, though training data is usually opaque | Limited vendor legal protection; you carry copyright risk unless using fully open-data models |
| **Performance** | Frontier closed models typically lead the bleeding edge | Gap is shrinking, often "good enough," though it lags slightly behind top proprietary models |
| **Functionality** | Out-of-the-box scaling, tool calling, structured outputs, guardrails — but often **no `logprobs`** | Full access to `logprobs`, activations, custom fine-tuning, and quantization — but you build the scaffolding |
| **Cost** | Usage-based API bills; low upfront engineering effort | Fixed GPU plus **engineering and operations cost** to optimize, scale, and maintain SLAs |
| **Control and transparency** | Subject to rate limits, unannounced model updates, over-censoring refusals, and vendor shutdown risk | Freeze exact model versions forever; customize safety filters and avoid vendor lock-in |
| **On-device / edge** | Requires internet connectivity | Can run locally on-device or offline |

*Table 1: Model selection and build versus buy (Chip Huyen's seven-axis framework).*

**Bad:** Self-hosting a 70B model on day one because "API tokens feel expensive," before measuring whether traffic volume even justifies a dedicated GPU cluster and serving engineer.

**Good:** Prototyping fast behind an OpenAI-compatible API abstraction layer to validate product value and collect evaluation data, then re-evaluating self-hosting once volume, privacy mandates, or custom fine-tuning requirements justify the engineering cost.

Model selection starts from **evaluation-driven development**: define criteria before investing in prompts, retrieval, or fine-tuning. Public benchmarks are a coarse filter only. On an earlier six-benchmark leaderboard suite, ARC-C, MMLU, and WinoGrande were strongly correlated (`0.87–0.90` Pearson), effectively triple-counting general reasoning, while TruthfulQA correlated only moderately (`0.46–0.55`). Data contamination (benchmark questions inside training data) and aggregation distortion (averaging easy and hard scores as equal) further limit leaderboard rankings; shortlist 2–4 models with benchmarks, then decide on your own sliced, bootstrapped evaluation pipeline.

```mermaid
flowchart TD
    A["Define App Requirements"] --> B["Filter Hard Constraints (Privacy, Edge, Latency SLA, Budget)"]
    B --> C["Choose Hosting Mode (API vs Hosted Open vs Self-Hosted)"]
    C --> D["Screen via Public Benchmarks (Check Contamination & Correlation)"]
    D --> E["Shortlist 2-4 Candidate Models"]
    E --> F["Run Custom Evaluation Pipeline (Sliced & Bootstrapped)"]
    F --> G["Select Model & Track Regressions"]
```

*Figure 2: The seven-axis build-versus-buy decision flow from hard requirements through hosting mode, public screening, and custom sliced evaluation [2].*

### Top-down improvement strategy selection matrix

Use this matrix after error analysis gives you a confirmed failure mode. Start with the cheapest intervention that matches the symptom and only escalate when the eval gate shows it did not resolve the failure.

| Failure symptom or Gulf | Cheapest intervention first | Required eval gate |
|---|---|---|
| Ambiguous instruction or undefined term | Prompt refinement: define the term, add one targeted rule | Golden CI suite plus check that few-shot examples are disjoint from eval inputs |
| Missing format or wrong output shape | Structured outputs plus concise schema instructions | Deterministic schema validator in CI |
| Multi-step reasoning or workflow errors | Task decomposition into focused steps | Per-step evals plus full-suite CI regression and cost/latency budgets |
| Missing or wrong retrieved information | RAG query, chunking, top-k, and reranking tuning | Retrieval accuracy checks plus end-to-end golden set |
| Repeated tool argument errors | Tool description and argument schema fixes with worked format examples | Tool-call argument validation on golden tool paths |
| Model confused by raw context volume | Context engineering and summarization layers | Simulated conversations or held-out eval before/after comparison |
| Inconsistent answers on high-stakes judgments | Self-consistency voting or generator-verifier loop | Golden set accuracy plus p95 latency and cost ceiling |
| Narrow task stuck below target accuracy | LoRA or QLoRA with 50–200 high-quality examples | Held-out eval plus error-profile comparison against baseline |
| Correct but wrong tone or verbosity across tasks | DPO or KTO after checking fine-tuning economics | Preference eval plus held-out golden set and online monitoring |
| Manual prompt iteration has plateaued | DSPy, TextGrad, or OPRO with 50+ examples and an eval function | Optimize on a development set and accept only on a held-out golden set |
| Cost too high while quality meets the bar | Cache-friendly prefix ordering, token trimming, batching, smaller model per step, then cascades or routing | Quality eval gate plus cost-per-resolved-task and latency Pareto comparison |

*Table 2: Top-down improvement strategy selection matrix.*

The shared rule is that no optimization bypasses measurement. A cheaper model, a pruned prompt, or a routed query is a change like any other: run it through evaluators and CI before trusting it.

### Decision flowchart: accuracy and cost improvement ladder

```mermaid
flowchart TD
    A["Failure observed in traces or CI"] --> B{"Is the prompt ambiguous<br/>or underspecified?"}
    B -->|"Yes: Gulf of Specification"| P["Low effort: prompt refinement<br/>clarify terms · 2–3 curated examples · prune legacy text"]
    B -->|"No"| C{"Can decomposition, retrieval,<br/>tools, or context fix it?"}
    C -->|"Yes"| M["Medium effort: change how the agent works<br/>task decomposition · RAG tuning · ACI fixes · context summarization · voting · verification"]
    C -->|"No"| H{"Narrow task still below target<br/>after prompting and architecture?"}
    H -->|"Yes"| F["High effort: model-level changes<br/>LoRA/QLoRA · DPO/KTO · DSPy/TextGrad/OPRO"]
    H -->|"No"| E["Revisit error analysis and taxonomy<br/>look for a new or per-step failure mode"]
    P --> G["Eval gate: golden CI suite and held-out set<br/>accuracy · cost · latency"]
    M --> G
    F --> G
    G -->|"fail"| A
    G -->|"pass"| D["Deploy with production monitoring"]
    D --> K["Cost and latency optimization<br/>cache-friendly prefixes · batching · smaller models · cascades · routing"]
    K --> Q{"Quality holds on held-out eval<br/>and cost per resolved task improves?"}
    Q -->|"Yes"| L["Ship, monitor, and update baseline"]
    Q -->|"No"| R["Raise cascade threshold, revert route,<br/>or default ambiguous traffic to oracle"]
    R --> G
```

*Figure 3: The decision flowchart for selecting prompt, architecture, or model-level interventions based on the diagnosed failure mode [1].*

Remember that every improvement changes the failure distribution. A prompt fix can introduce a new error class, and routing to a cheaper model can degrade accuracy subtly. Keep the loop running: analyze new behavior, measure impact, and improve again.

> [!warning] Technical rigor note: dated pricing snapshots and cascade accounting
> Three numbers in this note are provider- and time-specific snapshots, not constants: Anthropic prompt-cache hits at **10% of base input price / up to 85% lower TTFT** (2024 pricing), the OpenAI Batch API at **half price within a 24-hour window** (2024), and RouteLLM's **85% cost reduction at 95% of GPT-4 quality on MT-Bench** (a benchmark result on Arena preference data, not a guarantee on your traffic). Re-check current provider pricing, cache minimums, and TTLs before quoting savings, and keep the cache-prefix ordering rule (static first, dynamic last) which is architectural and provider-independent.
>
> Also keep the cascade cost accounting honest: an escalated query pays for **both** the proxy attempt and the oracle call, and the common mistake is to multiply `p_escalate * c_oracle` alone, which understates cost. Use `p_proxy * c_proxy + p_escalate * (c_proxy + c_oracle)` (equivalently `c_proxy + p_escalate * c_oracle` when every query hits the proxy first). At `$0.002` proxy, `$0.02` oracle, and 75% proxy-handled, the average is `$0.007/trace` (65% savings); if proxy confidence is uninformative the `None` threshold sends everything to the oracle at `$0.02`, and if confidence is badly miscalibrated but a threshold is forced anyway, quality silently drops with no eval symptom unless the gate compares against the oracle on held-out data.

## 3. Cross-domain connections

- [[DevOps/Terraform/06_Security_Testing_And_CI_CD/03_Policy_As_Code_Compliance_And_FinOps|Policy as code compliance and FinOps]] — expressing quality gates and cost ceilings as enforceable pipeline policy, with cost-per-resolved-task tracked like any other budget metric.
- [[DevOps/GitHub_Actions/01_Workflows_Runners_And_Reusable_Pipelines|GitHub Actions workflows and reusable pipelines]] — running golden-set eval gates on pull requests and batching offline scoring jobs in scheduled workflows.
- [[Monitoring/Splunk/02_Architecture_Indexing_And_SPL_Essentials|Splunk architecture and SPL essentials]] — aggregating token, cache-hit, latency, and escalation-rate telemetry to confirm that cost savings hold in production rather than only in offline estimates.
- [[Microsoft/Azure/AZ-104/06_Monitoring_And_Recovery/01_Azure_Monitor|Azure Monitor]] — alerting on p95 latency, escalation spikes, or fallback-to-oracle events that signal a cascade or router drifting out of calibration.
- [[Core Knowledge/High Availability/01_HA_Fundamentals|High-availability fundamentals]] — degradation and safe-default patterns: an uncalibrated cascade escalates everything to the oracle just as a fail-safe system degrades to a known-good path.
- [[Networking/HTTP/01_HTTP_Downloads_Ranges_and_Integrity|HTTP downloads, ranges, and integrity]] — the request-level mechanics (headers, streaming, keep-alive) behind batch and inference gateway calls that amortize connection overhead.

## 4. Common traps and troubleshooting

**Bad:** Reaching for fine-tuning when the prompt never defined the task. **Good:** skim the 10 worst traces for Gulf of Specification errors first and fix the one-line prompt definition before building evaluators or training data.

**Bad:** Putting few-shot examples that overlap the CI set into the prompt. **Good:** curate examples from unrelated failures and keep them strictly disjoint from CI and evaluation sets.

**Bad:** Adding "think step by step" to a reasoning model. **Good:** remove the manual CoT instruction and tune the thinking-budget parameter when exposed, verified on the held-out golden set.

**Bad:** Putting the variable-length user query before the static system prompt and tool list. **Good:** static instructions and tool definitions first, dynamic user data last, with consistent whitespace, so KV-cache prefix hits pay 10% of input price and cut TTFT up to 85%.

**Bad:** Setting a cascade threshold without checking confidence reliability. **Good:** sweep held-out proxy-vs-oracle agreement; if no position meets the target, return `None` and send everything to the oracle.

**Bad:** Quoting cascade savings using only `p_escalate * c_oracle`. **Good:** charge every query the proxy cost, and escalated queries the oracle cost on top.

**Bad:** Shipping a RouteLLM-style router or cheaper model because a benchmark says it is cheaper. **Good:** run it through your own golden set, compare cost-per-resolved-task and p95 latency, and monitor misrouting after launch.

**Bad:** Self-hosting a large model on day one because tokens look expensive. **Good:** prototype behind an API abstraction, measure volume, privacy mandates, and fine-tuning needs, then re-evaluate self-hosting against the seven-axis matrix.

| Symptom | Likely cause | Fix |
|---|---|---|
| Few-shot boost in CI, no production gain | Eval leakage in curated examples | Regenerate examples from disjoint inputs; audit prompt against eval set |
| Cache hit rate zero despite repeated prompt | Variable field placed before static prefix | Reorder prompt static-first; check whitespace and template token equality |
| Cascade slower than oracle with no savings | Low proxy confidence or uninformative scores | Recalibrate or replace proxy; keep safe default routing to oracle |
| Distilled student fluent but wrong on rare inputs | Inherited teacher hallucinations, worse OOD calibration | Compare error profiles on golden set; add online monitoring; consider cascade |
| Prompt optimization gain vanishes in production | Candidate prompt tuned on optimization set | Score on held-out golden set; add winner to CI regression suite |
| Router sends easy traffic to expensive model | Classifier calibrated on benchmark not traffic distribution | Re-fit or threshold on domain data; monitor routing mix |
| Self-hosted cost exceeds API bill | Underutilized GPUs plus engineering ops cost | Measure utilization and total cost of ownership; revisit API or smaller model |
| New prompt fix introduces new failure class | Failures are non-stationary after changes | Keep analyzing new traces and update error taxonomy each cycle |

*Table 3: 4. Common traps and troubleshooting.*

## 5. Expert judgment (when to use and when not to)

Start on the lowest rung that plausibly addresses the diagnosed failure. Prompt refinement fits specification ambiguity and format gaps; architecture changes (decomposition, retrieval tuning, tool description fixes, context summarization, voting, verification) usually give the highest real-world return and fit context or interface failures; model-level changes (LoRA/QLoRA, DPO/KTO, DSPy/TextGrad/OPRO) fit narrow tasks still below target after prompting and architecture are exhausted, with 50–200 quality examples and a disciplined held-out eval gate.

For cost, order interventions by risk to quality: prefix caching and token trimming first, then batching for offline jobs, then model-size matching per step, then cascades for uncertain-confidence classification or judges, then routing when a reliable classifier exists and up-front selection avoids cascade latency. Distillation fits high-volume narrow tasks where you will benchmark the student's error profile; for lower volume, cascades are usually cheaper than hosting a student.

For model selection, use the seven-axis framework to filter to a shortlist and a custom sliced evaluation pipeline to decide. Choose a commercial API when time-to-value, frontier performance, and low upfront ops dominate; choose self-hosting when data residency, version pinning, `logprobs`/activation access, or sustained high utilization dominates. Anti-patterns: fine-tuning to fix a prompt bug, routing without a fallback, cascading with an uncalibrated proxy, and deciding from public leaderboards alone.

| Approach | Cost per query | Latency | Quality risk | Best fit |
|---|---|---|---|---|
| Prompt refinement and pruning | Very low | None | Low (verify on CI) | Ambiguity, legacy prompt bloat |
| Context engineering / summarization | Low–medium | Slight | Low | Raw context volume confusion |
| Prefix caching and token trimming | Lower input cost | Lower TTFT | None if prefix exact | Long static prompts on repeated calls |
| Batch API | ~50% off | Up to 24h | None | Offline evals, backlogs |
| Parameter-efficient fine-tuning (LoRA/QLoRA) | GPU training + serving ops | Self-hosted | Medium (OOD calibration) | Narrow task after prompting plateaus |
| Prompt optimization (DSPy/TextGrad/OPRO) | Offline search cost | None | Medium if not held-out gated | Plateaued manual iteration |
| Model cascade (FrugalGPT) | Proxy + escalation share | Penalty when escalating | Low with calibrated threshold and safe default | Judge/classification with confidence |
| Up-front routing (RouteLLM) | Mix of cheap/expensive | Direct per model | Medium (misroute, no second chance) | Clear easy/hard query separation |
| Self-hosted open-weight model | Fixed GPU + ops | Tunable | Depends on ops maturity | Privacy, version control, high utilization |

*Table 4: 5. Expert judgment (when to use and when not to).*

## 6. Sources and evolution

- **Shreya Shankar and Hamel Husain, *Evals for AI Engineers* (O'Reilly, 2026), Ch. 12** — the accuracy ladder, Gulf of Specification and 10-worst-trace diagnosis, prompt-refinement checklist, reasoning-model CoT caveat, medium-effort architectural interventions including the DoorDash ~90% hallucination reduction, LoRA/QLoRA/DPO/KTO economics, DSPy/TextGrad/OPRO with held-out gating, cost ladder (prefix caching at 10% price / 85% TTFT, batch APIs at 50%), distillation caveats, FrugalGPT cascades with offline threshold calibration, confidence reliability, safe `None` default, 70–80% proxy-handled latency rule, RouteLLM 85% cost reduction at 95% GPT-4 quality, the strategy selection matrix, and the full cascade calibration Python module.
- **Chip Huyen, *AI Engineering* (O'Reilly Media, 2025), Chapter 4** — evaluation-driven development, the seven-axis API vs. self-hosting decision matrix (privacy, data lineage/IP, performance, functionality, cost, control, edge), open-weight licensing questions, build-vs-buy bad/good patterns, public benchmark correlation and contamination, and sliced/bootstrapped custom evaluation selection.
- **Anthropic Engineering — Building Effective Agents** and **Anthropic Research — Demystifying evals for AI agents** — workflow decomposition, verifier loops, and the analyze-measure-improve improvement loop with CI regression gates.
- **Chen et al. (2023), FrugalGPT** — cascade architecture with a cheap proxy and confidence-thresholded escalation to an oracle model.
- **Ong et al. (2024), RouteLLM** — preference-trained router separating simple from complex queries up front and the reported MT-Bench cost/quality trade-off.
- **AI Platform Engineering — Caching and Routing, and Inference Serving and Batching** — the platform-level mechanics behind KV prefix caches, speculative decoding, and managed routers.

## Active recall

**Question 1:** Your agent fails on obscure user queries, and you are about to build a large evaluator suite around them. What should you check before writing evaluators, and what modern prompt-refinement caveat applies if the provider's model is a reasoning model?

> [!success]- Show solution
> **Answer:** Skim your 10 worst traces and ask whether the prompt actually specifies what you want, checking for a Gulf of Specification such as an undefined term like "homes" that the model reasonably guessed wrong. About half of early failures are specification errors that vanish with a clarifying one-line prompt edit. For reasoning models, do not add "think step by step" because they already generate internal chains of thought and the instruction can interfere; remove it and adjust the thinking budget parameter when available, verified on the golden set.
>
> **Why:** Evaluators measure whether the agent meets a specification; measuring generalization on an undefined task targets the wrong problem, and prompt techniques designed for non-reasoning models can hurt models whose reasoning is built in.

**Question 2:** A support agent hallucinates refund policies when delivery histories are long, and prompt examples have not helped. Describe the medium-effort change, its measured impact, and why preference optimization is not the first choice.

> [!success]- Show solution
> **Answer:** Add context engineering in the form of a dedicated summarization layer that condenses pickup times, location pings, chat messages, and status changes into clean structured facts before the chatbot reads them. The DoorDash case cut hallucinations by about 90% across thousands of simulated conversations in which another LLM played the driver, and the improvement held in production without a model change or retraining. Preference tuning like DPO addresses style preferences such as verbosity, not a knowledge or context-structure failure, so it does not fit this symptom.
>
> **Why:** Raw context volume can confuse a model more than missing capability, and reorganizing context is cheaper and faster than fine-tuning.

**Question 3:** You want a cheap proxy model to gate an expensive oracle in a cascade. How do you choose the threshold, what does a `None` threshold mean, and what is the average cost per trace if the proxy costs `$0.002`, the oracle `$0.02`, and 75% of queries finish at the proxy?

> [!success]- Show solution
> **Answer:** Run proxy and oracle on a held-out set, mark agreement, sort examples by proxy confidence descending, and set the threshold to the confidence at the last position where agreement among the top examples meets the target rate, such as 95%. If no position meets the target, the threshold is `None`, meaning confidence does not separate correct from incorrect and the safe default routes everything to the oracle with no savings and no broken behavior. Cost per trace is `0.75 * $0.002 + 0.25 * ($0.002 + $0.02) = $0.007`, a 65% saving versus the `$0.02` oracle-only baseline.
>
> **Why:** Offline calibration grounds a noisy confidence signal, the safe default protects quality when calibration fails, and escalated traces pay for both models so the savings depend on a high proxy-handled rate with acceptable average latency (roughly 70–80% proxy-handled).

**Question 4:** Compare model cascading with model routing, and explain the seven-axis build-vs-buy decision that comes before either one.

> [!success]- Show solution
> **Answer:** A cascade tries the cheap proxy first and escalates to the oracle only when confidence is below the calibrated threshold; routing uses a classifier up front to choose the model directly, avoiding the cascade latency penalty but giving no second chance when a query is misrouted. RouteLLM, trained on Chatbot Arena preferences, achieved 85% cost reduction on MT-Bench while retaining 95% of GPT-4 quality, but that is a benchmark result and a domain-specific router can misroute common queries, so gate it with your own golden set and monitoring. Before optimization, choose API vs. hosted open-weight vs. self-hosted across seven axes: data privacy, data lineage and IP, performance, functionality (including `logprobs` and fine-tuning access), cost (usage vs. GPU plus ops), control and transparency (version pinning, rate limits, vendor risk), and on-device/edge deployment; then shortlist with public benchmarks and decide with a custom sliced evaluation pipeline.
>
> **Why:** Reported benchmark savings do not prove quality preservation on your tasks, cascades have a safe confidence fallback while routers do not, and hosting mode constrains every later cost, privacy, and optimization choice.

## References

[1] **Shreya Shankar and Hamel Husain (2026).** *Evals for AI Engineers: Improving Applications with Foundation Models.* O'Reilly Media. ISBN 979-8-341-66072-4. — Accuracy ladder, Gulf of Specification, medium-effort architectural changes, fine-tuning economics, cost levers, FrugalGPT-style cascades with offline threshold calibration, and held-out eval gating.

[2] **Chip Huyen (2025).** *AI Engineering: Building Applications with Foundation Models.* O'Reilly Media. ISBN 978-1-098-16630-4. — Seven-axis API vs self-hosting decision matrix, open-weight licensing, public benchmark correlation and contamination, and sliced custom evaluation.

[3] **Lingjiao Chen, Matei Zaharia, and James Zou (2023).** *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance.* arXiv:2305.14078. https://arxiv.org/abs/2305.14078 — Introduces LLM cascades with a cheap proxy model and confidence-thresholded escalation to stronger models.

[4] **Isaac Ong, Amjad Almahairi, Vincent Wu et al. (2024).** *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665. https://arxiv.org/abs/2406.18665 — Trains a router on preference data to send simple queries to a weaker model and complex queries to a stronger model.
