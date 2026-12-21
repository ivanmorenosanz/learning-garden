---
tags: [ai, agent-evaluation, evals, improvement, cost-optimization, fine-tuning, caching, routing, learning]
created: 2026-12-21
updated: 2026-12-21
source:
  - "Shreya Shankar & Hamel Husain, Evals for AI Engineers (O'Reilly, 2026), Ch. 12"
  - https://www.anthropic.com/engineering/building-effective-agents
  - https://arxiv.org/abs/2305.05176
  - https://arxiv.org/abs/2406.18665
  - https://www.anthropic.com/research/demystifying-evals-for-ai-agents
---

# 5. Systematically improving AI agents

> Up: [[AI/Agent_Evaluation/Agent_Evaluation|Agent Evaluation index]] · Theme: [[AI/Agent_Evaluation/Agent_Evaluation#Theme 4 — Production operations, review, and improvement|Theme 4 — Production operations, review, and improvement]] · Prev: [[AI/Agent_Evaluation/04_Harnesses_And_Production/04_Human_Review_Interfaces_And_Trace_EDA|04 — Human review interfaces and trace EDA]] · Next: [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|01 — Hands-on agent evaluation labs]]

**In one sentence:** Systematic improvement closes the Analyze–Measure–Improve loop by applying the cheapest accuracy intervention that addresses the diagnosed failure, then cutting cost and latency only through changes that pass held-out quality evals.

**If you remember only one thing:** Work top-down from prompt refinement to architecture changes to model-level interventions, and gate every accuracy or cost change with the same evaluators so quality never silently drops.

> [!info] New to improving AI agents systematically?
> Think of tuning a racing bicycle: you tighten the seat and adjust tire pressure before redesigning the frame, and you only swap the engine after lighter adjustments stop helping. Every change is timed on the same track so you know it actually made the bike faster rather than just feeling different.

## Start with measurement and work the accuracy ladder top-down

Every improvement depends on reliable measurement. Evaluators, CI regression gates, production monitoring, and confirmed failure modes tell you whether a change helps or hurts; without them, prompt edits and cost cuts are guesses. The lifecycle from earlier chapters closes here: read traces and identify failure modes, build evaluators, integrate them into CI, and then make accuracy and cost improvements using that evidence.

The accuracy ladder has three rungs ordered by effort and cost. Exhaust the cheapest rung before moving down because heavier interventions are harder to debug, slower to maintain, and need more data.

1. **Low effort: prompt refinement.** Clarify instructions, close specification gaps, add curated examples, adjust output structure.
2. **Medium effort: change how the agent works.** Decompose tasks, tune retrieval, fix tool interfaces, engineer context, add voting or verification loops. This rung usually delivers the highest real-world return.
3. **High effort: model-level changes.** Parameter-efficient fine-tuning, preference optimization, and automated prompt optimization, each gated by held-out evals.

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
> **Solution:** The reasoning model already generates internal chains of thought, and the explicit instruction can interfere with that process and hurt performance. Remove the manual CoT prompt and tune the model's thinking budget parameter when exposed, then verify both variants on the held-out golden set before keeping a change. Why it matters: prompt advice from non-reasoning models does not always transfer, and only a controlled comparison on the eval set proves the change helps.

### Medium effort: changing how the agent works

When prompt refinement plateaus, change the architecture around the model. In practice this rung delivers the highest real-world return because many failures come from task structure, retrieval quality, tool interfaces, and context volume rather than model capability.

**Task decomposition.** Replace one monolithic LLM call with focused deterministic steps. A research agent might extract user constraints, query a database or search tool, filter or summarize results, and then generate the final answer. Each step becomes easier to evaluate independently, and you can trace an error to bad retrieval or incorrect filtering instead of debugging a single opaque call.

**RAG chunking and retrieval tuning.** In many agents retrieval quality drives performance more than generation quality. Rework the query sent to the retriever, adjust document chunking, tune the number of chunks retrieved, and add a lightweight reranking step before passing results to the LLM.

**Tool-schema and agent-computer interface fixes.** When the model repeatedly calls a tool with the wrong argument format or omits parameters, revisit the tool description before concluding the model cannot call tools. If `check_calendar` expects `YYYY-MM-DD` while the model passes "next Saturday" or "March 10th," change the description from `date: string` to `date: string in YYYY-MM-DD format (e.g., "2025-03-10")`. That one interface fix repairs argument generation for every scheduling query.

**Context engineering.** Organize the information the model sees instead of dumping raw data into the prompt. The DoorDash case study shows the leverage: a customer support chatbot for dashers invented refund policies and misinterpreted order details because every delivery-history event such as pickup time, location pings, chat messages, and status changes was dumped into the prompt and confused the model by volume. Adding a layer that **summarizes relevant delivery history into clean, structured form** before the chatbot cut hallucinations by **about 90%** across thousands of simulated conversations generated by another LLM playing a dasher, and the result held up in production. No model change and no retraining were required, only better organization of accessible data.

**Self-consistency voting.** For reasoning or judgment tasks, run the same prompt several times at temperature above zero and take the majority answer. If intent classification sampled three times yields two "scheduling request" and one "listing question," return "scheduling request." Multiple calls cost more per query, so reserve voting for high-stakes decisions where correctness beats speed.

**Generator-verifier loops.** After the agent drafts an output, a separate LLM call checks whether the email accurately reflects listing data and matches the client persona. Verification catches missed errors at the cost of latency and a second call, so apply it to the most important outputs rather than every request. Cheap synchronous checks and guardrails belong here too, such as regex checks for sensitive patterns or SQL parsing before a database call.

> [!question]- Think first: A support chatbot for drivers invents refund policies whenever a delivery history is long, and prompt examples have not fixed it. What medium-effort intervention fits, and how would you prove it worked before production?
> **Solution:** Apply context engineering: add a dedicated delivery-history summarization layer that condenses pickup times, locations, chat messages, and status changes into structured facts before the chatbot sees them. Validate with thousands of simulated conversations in which another LLM plays the driver, measure hallucination rates before and after, and then confirm the fix in production monitoring. Why it matters: the failure came from raw information volume, and reorganizing context is cheaper and faster than fine-tuning or switching models.

### High effort: model-level changes

Move to model-level interventions only after prompt refinement and architectural changes are exhausted. They need more labeled data, more engineering maintenance, and stronger eval discipline.

**Fine-tuning with LoRA or QLoRA.** Continue training a pretrained model on your own input/output examples when hundreds of high-quality labeled examples exist and prompting alone cannot fix generalization. In practice teams start with parameter-efficient fine-tuning: **LoRA** updates small sets of low-rank adapter matrices instead of all parameters, letting you fine-tune on a **single GPU** such as an A100 or H100 in hours rather than a multi-GPU cluster for days. **QLoRA** quantizes the base model to **4-bit** during training, enabling a **70B** model to fine-tune on a single **48 GB** GPU. Often **50–200 high-quality examples** are enough for meaningful improvement on a narrow task.

**Preference optimization.** Direct preference optimization, **DPO**, trains on pairs of outputs where one is preferred; **KTO** trains on individual outputs labeled desirable or undesirable. Preference tuning fits failures that are about style or quality, such as correct but overly verbose answers, rather than correctness.

**Serving economics and operations.** Fine-tuned models run on your own GPUs with vLLM or TGI, or through inference providers such as Together AI, Fireworks, or Modal. Verify that savings from a smaller fine-tuned model exceed training, serving, and maintenance costs over time. For high-stakes or hard-to-detect failures, a lightweight asynchronous human review interface on a small sample of outputs supplies annotations that feed fine-tuning datasets and reveal issues evaluators miss.

**Automated prompt optimization.** Frameworks such as **DSPy**, **TextGrad**, and **OPRO** search prompt variations using your evaluation metrics as the objective. They can find wordings humans would not try, but they require a well-defined evaluation function and enough labeled examples, typically 50 or more. Always score candidate prompts on a **held-out golden set**, never on the set used to optimize them, and keep the winning prompt under CI regression tests. Wait to reach for these tools until quicker manual prompt and architecture fixes are exhausted, because heavier techniques are harder to debug and maintain.

## Cost and latency optimization gated by evals

Once accuracy meets requirements, find the biggest cost drivers, make targeted changes, and verify with evaluators that quality holds. Cost optimizations can silently degrade accuracy, so every rung on the cost ladder needs the same eval gate as an accuracy change.

### Match model size to task complexity

Not every step needs the most powerful or expensive model. Map each task to the smallest model that meets its accuracy requirements. Small models handle simple high-volume work such as sentiment classification, field extraction from structured text, and basic intent recognition. The largest models handle advanced reasoning, complex instruction following, and high-stakes accuracy. In the real estate agent, a small model classifies messages as listing questions, scheduling requests, or general inquiries, and only complex comparative questions route to a more capable model.

### Cut token usage and prefix caching

Fewer tokens mean lower cost. Keep instructions concise, tune how many retrieved documents enter the prompt, instruct conciseness where appropriate, and request compact output formats such as YAML when structure is known. If several LLM calls analyze the same long document, add an upfront step where a cheaper model summarizes it once and downstream calls operate on the shorter summary.

Make prompts **cache-friendly** by putting static content first. Many providers cache intermediate transformer key and value states so repeated requests reusing the exact same token prefix skip recomputing that prefix. Anthropic prompt caching introduced in 2024 made cache hits cost **10% of the base input token price**, a 90% reduction, while cutting latency on long prompts by **up to 85%** (TTFT). Caching requires an **exact** prefix match: one different token, including a whitespace difference, invalidates the cache from that point forward.

Order prompts as static system instructions and tool definitions first, dynamic user data last, and keep formatting and phrasing consistent. If a template inserts a variable-length username before the main instructions, every request computes from scratch. For platform-level caching and routing details, see [[AI/Platform/04_Caching_And_Routing|AI Platform Caching & Routing]].

### Batch APIs and distillation

**Batch APIs.** For non-time-sensitive work, group requests into a single batch call to reduce per-request overhead and unlock provider discounts. The OpenAI Batch API processes requests within a 24-hour window at **half the cost** of synchronous calls. Batch works for offline tasks such as evaluating a day of traces, summarizing a document backlog, or scoring a CI dataset, not for real-time user-facing requests.

**Distillation.** A large, well-performing teacher model generates labeled outputs on unlabeled examples, and a smaller student model is fine-tuned to mimic the teacher at a fraction of inference cost. Distillation makes data generation cheap and scalable, but the student cannot exceed the teacher and inherits the teacher's hallucinations. Students also show **worse calibration on rare or distribution-shifted inputs**. Evaluate the student with the same golden set and online monitoring, compare its error profile to the teacher's, and account for serving infrastructure costs. For lower-volume tasks, a model cascade may be a better fit than hosting a custom student.

### Model cascades with FrugalGPT

A cascade keeps quality while cutting spend by sending each request to a cheap **proxy** model first and escalating to an expensive **oracle** model only when the proxy is not confident. Suppose a production LLM-as-judge evaluator costs `$0.02` per trace; at 10,000 traces per day that is `$200/day`. Set a target agreement rate between cascade output and oracle output, for example **95% agreement**, and minimize oracle calls while meeting it. The expensive oracle is your best current system and does not need to be perfect.

A cascade needs a binary verdict and a confidence score from the proxy. LLM-as-judge fits naturally because it is already a binary classifier; for open-ended tasks, ask for structured output with both the answer and a verbalized confidence field. Confidence is noisy, so do not take logprobs or verbalized scores at face value. Instead, run proxy and oracle on the same held-out examples and check two things: when the proxy reports high confidence, does its answer match the oracle, and when they match, does the proxy report high confidence? That relationship locates the threshold.

For classification prompts, use **logprobs**: probabilities for true and false at the next step can be exponentiated and normalized, and the higher value is the confidence. For open-ended answers spanning many tokens, the API provides no probability for the whole answer, so use structured verbalized confidence with caution. Base models tend to be better calibrated than instruction-tuned models because RLHF biases models toward expressing confidence when unwarranted.

**Offline calibration** finds the threshold `t` on a held-out evaluation set of N examples:

1. Run the proxy on all N examples and record each answer and confidence score.
2. Run the oracle on all N examples and record each answer.
3. Mark whether the proxy answer matches the oracle answer for each example.
4. Sort examples by proxy confidence, highest first.
5. Walk down the sorted list and compute the match rate among examples `1..i` at each position.
6. Set `t` to the confidence score at the last position where match rate is at least the target `r`.

At runtime, send every query to the proxy first; return its answer when confidence is at least `t`, and escalate to the oracle when it is below `t`. If confidence does not separate correct from incorrect, calibration finds no valid threshold and the cascade sends everything to the oracle, which is the safe default: no savings, but nothing broken. Cascaded queries pass through both models and are slower than calling the oracle directly, so accept the extra latency only when roughly **70–80%** of queries finish at the proxy and average latency still drops. For more than two cost levels, chain models cheapest first, each with its own calibrated threshold.

> [!question]- Think first: Your proxy scores every trace at 0.9 confidence, yet its answers only match the oracle slightly more often than chance. What happens when you calibrate the cascade threshold, and what should you fix before expecting savings?
> **Solution:** The confidence score does not separate correct from incorrect, so the offline sweep cannot find a threshold meeting the target agreement rate and the safe default routes every request to the oracle. There is no savings but also no broken behavior. Fix the proxy's calibration or choose a different proxy so that confidence correlates with oracle agreement, and measure that correlation on held-out examples before deploying the cascade. Why it matters: threshold tuning cannot manufacture information that confidence scores do not contain, and the safe fallback protects quality.

### Model routing with RouteLLM

Routing differs from cascading: a **classifier decides up front** which model handles each query, so the cheap model is not tried first. Simple queries go directly to a fast, cheap model, and complex queries go directly to a capable expensive model. Routing avoids the cascade latency penalty, but it needs a reliable classifier, and **misrouted queries get no second chance**. Some teams combine both approaches: a router handles obvious cases and a cascade handles the ambiguous middle.

Off-the-shelf routing is available. **RouteLLM**, an open-source router trained on Chatbot Arena human preference data, achieved **85% cost reduction on MT-Bench while maintaining 95% of GPT-4 quality**. Managed alternatives include Microsoft Foundry Model Router and Martian. Any routing policy must be evaluated against the same quality evals and monitored after launch, because cost savings that degrade accuracy silently are not savings.

### Python: offline cascade threshold calibration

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

## Top-down improvement strategy selection matrix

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

Remember that every improvement changes the failure distribution. A prompt fix can introduce a new error class, and routing to a cheaper model can degrade accuracy subtly. Keep the loop running: analyze new behavior, measure impact, and improve again.

## Key takeaways

- Work the accuracy ladder top-down: prompt refinement, then changes to how the agent works, then model-level interventions; every step requires measurement and an eval gate.
- Fix the Gulf of Specification before building evaluators; about half of early failures disappear with a clarifying prompt line, and curating few-shot examples requires keeping them disjoint from CI and eval sets.
- Do not force manual step-by-step CoT prompts on reasoning models; remove the instruction, tune the thinking budget when available, and verify on the golden set. Prune legacy prompt workarounds when models improve.
- Medium-effort architectural changes usually deliver the highest real-world return: task decomposition, RAG chunking and reranking, tool-description fixes, context summarization such as DoorDash's roughly 90% hallucination reduction, self-consistency voting, and generator-verifier loops.
- High-effort model changes fit narrow tasks after prompting plateaus: LoRA runs on one GPU, QLoRA fine-tunes a 70B model on a single 48 GB GPU with 50–200 curated examples, DPO and KTO address style and preference failures, and DSPy, TextGrad, and OPRO require held-out eval gating.
- Cost and latency work is gated by evals: match model size to step complexity, cut tokens, put static prompts and tools before dynamic data for KV-cache hits at 10% input price and up to 85% lower TTFT, and use Batch APIs for 50% savings on offline jobs.
- Distillation inherits teacher hallucinations and has weaker calibration on rare inputs; evaluate the student's error profile, and prefer cascades for lower volume.
- Model cascades use a calibrated confidence threshold to send easy queries to a cheap proxy and escalate to an oracle; calibrate offline against oracle agreement, accept the 70–80% proxy-handled threshold for latency, and let the safe default escalate everything when confidence is uninformative. Routing with RouteLLM picks the model up front and achieved 85% cost reduction while keeping 95% of GPT-4 quality.
- Every accuracy or cost change can introduce new failure modes, so keep analyzing, measuring, and improving.

## Chapter exam

Pass bar: score at least 6 of 7. Record missed questions and review dates in [[AI/Agent_Evaluation/00_Study_Plan|the study plan]].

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

**Next chapter:** [[AI/Agent_Evaluation/05_Practice_And_Reference/01_Hands_On_Agent_Eval_Labs|01 — Hands-on agent evaluation labs]]
