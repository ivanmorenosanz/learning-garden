---
type: course
domain: AI
level: intermediate
status: consolidated
sources:
  - "Sebastian Raschka, Build a Reasoning Model (From Scratch) (Manning, 2026), Chapter 5 (pp. 161–203)"
  - "Madaan et al. (2023) — Self-Refine: Iterative Refinement with Self-Feedback"
  - "Lightman et al. (2023) — Let's Verify Step by Step"
  - "Shao et al. (2024) — DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models"
  - "DeepSeek-AI (2025) — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
related:
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|01 — CoT, sampling, and self-consistency]]"
  - "[[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|01 — Training reasoning models with RLVR and GRPO]]"
  - "[[AI/02_Atomic_Concepts/01_Foundations/RL_And_Post_Training|RL and post-training]]"
  - "[[AI/02_Atomic_Concepts/04_Evaluation_And_Alignment/Deterministic_And_Outcome_Graders|Deterministic and outcome graders]]"
tags:
  - ai
  - inference-time-scaling
  - self-refinement
  - log-probabilities
  - reward-models
created: 2026-12-24
updated: 2026-12-24
---

# 02 — Self-refinement and log-probability scoring

> Up: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/Build_Reasoning_Model_From_Scratch|Build a Reasoning Model (From Scratch)]] · Theme: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|02 — Inference-time scaling]] · Prev: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/02_Inference_Time_Scaling/01_CoT_Sampling_And_Self_Consistency|01 — CoT, sampling, and self-consistency]] · Next: [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|01 — Training reasoning models with RLVR and GRPO]]

> [!abstract] Abstract
> Inference-time scaling can improve reasoning accuracy without updating weights, but majority-vote self-consistency requires short comparable answers and cannot express preferences over explanation quality. This chapter implements scoring functions that rank model responses without ground truth: a rule-based heuristic rewarding extractable boxed answers and brevity, and a log-probability scorer that computes the length-normalized log-likelihood of answer tokens under the model [1]. Because raw sequence probabilities underflow, scoring moves to log space where products become sums and the joint log-probability of a sequence equals the sum of its per-token conditional log-probabilities [1]. The scorer then drives an iterative self-refinement loop that drafts an answer, critiques it, revises it, and accepts the revision only when the score does not regress [1][2]. Empirical results on MATH-500 show modest gains for a base model and clearer gains for a reasoning-tuned model, while also exposing a core limitation: model likelihood measures fluency, not truth, so Process Reward Models and Outcome Reward Models remain distinct research choices [1][3][4].

**In one sentence:** Self-refinement scales inference along a sequential critique-and-revise axis, and its acceptance decisions hinge on scorers — heuristic or log-probability based — that rank candidate answers without knowing the ground truth.

**If you remember only one thing:** A log-probability score measures how strongly the model prefers a sequence under its own distribution, not whether the sequence is correct; validate any scorer on a benchmark before trusting it to accept revisions.

> [!info] New to self-refinement?
> Think of a student solving a math problem on scratch paper. Instead of writing five independent answers and taking a vote, the student writes one draft, re-reads it with a red pen asking "where could this be wrong?", writes a short fix plan, and rewrites the answer. A second reviewer reading over the shoulder is not guaranteed to be right either — the student may confidently "fix" a correct answer into a wrong one — so the method needs a scorecard to decide whether to keep the revision or the draft. That scorecard can be a simple rubric (did you box the final answer? is it concise?) or the student's own feeling of familiarity (the model's log-probability).

```mermaid
flowchart TD
    P["Prompt: raw_prompt"] --> D["Draft answer (LLM)"]
    D --> S1["Score draft: heuristic or avg logprob"]
    D --> C["Critique prompt: find errors + fix plan (LLM)"]
    C --> CR["Short critique and bullet fix plan"]
    CR --> R["Refine prompt: question + draft + critique (LLM)"]
    R --> REV["Revised answer"]
    REV --> S2["Score revision"]
    S1 --> ACC{"revised_score >= current_score?"}
    S2 --> ACC
    ACC -->|"yes"| KEEP["Accept revision as current answer"]
    ACC -->|"no"| DROP["Keep previous answer"]
    KEEP --> LOOP{"more iterations?"}
    DROP --> LOOP
    LOOP -->|"yes"| C
    LOOP -->|"no"| OUT["Return final answer + step log"]
```

*Figure 1: The self-refinement loop with optional score-based acceptance. The draft, critique, and refinement calls are ordinary text-generation calls; the scorer gates whether a revision replaces the previous answer.*

## 1. Scoring responses without ground truth

Chapter 3's verifier compares a model's final answer against a reference answer, so it can only be used when a ground truth exists. During inference on a new problem, or inside a self-refinement loop, we need a scorer that ranks answers using only the prompt and the candidate text [1].

The book lists three scorer families: a heuristic rule-based scorer, an LLM-as-a-judge (a separate model prompted to rate answers), and a probability-based scorer that reads the model's own token log-probabilities [1]. The heuristic comes first only because it provides a transparent baseline for the probability scorer that follows.

**Bad:** treating a higher heuristic score as proof that an answer is mathematically correct.

**Good:** using the scorer to rank or break ties among candidates, and validating the ranking against a held-out benchmark such as MATH-500 [1].

## 2. A rule-based heuristic scorer

The heuristic scorer rewards answers whose final value can be cleanly extracted and mildly rewards brevity. Extraction follows a cascade: a `\boxed{...}` value earns the largest bonus, a bare number earns a smaller bonus, and long-form text without a clear candidate earns nothing. The brevity term decays exponentially with character length, $1.5 \exp(-L / 500)$, so short responses gain almost the full 1.5 points while responses longer than about 1,000 characters gain at most 0.2 [1].

```python
import math

def heuristic_score(
    answer,
    prompt=None,
    brevity_bonus=500.0,
    boxed_bonus=2.0,
    extract_bonus=1.0,
    fulltext_bonus=0.0,
):
    score = 0.0
    cand = extract_final_candidate(answer, fallback="none")
    if cand:
        score += boxed_bonus
    else:
        cand = extract_final_candidate(answer, fallback="number_only")
        if cand:
            score += extract_bonus
        else:
            cand = extract_final_candidate(answer, fallback="number_then_full")
            if cand:
                score += fulltext_bonus
    score += 1.5 * math.exp(-len(answer) / brevity_bonus)
    return score
```

On two correct MATH-500 responses of 1,419 and 533 characters, the heuristic assigns 2.088 and 2.517 respectively, preferring the tighter explanation [1]. The `prompt` argument is unused here but keeps the signature compatible with swappable scorer plugins in the refinement loop.

The bonuses encode a relative scale rather than calibrated units: `boxed_bonus=2.0` deliberately outweighs `extract_bonus=1.0`, and the brevity term's maximum of 1.5 acts mainly as a tiebreaker between answers of similar structural quality [1]. Adjust extraction bonuses upward if the scorer favors unparsable answers; increase brevity pressure if it favors rambling; lower it if it prefers truncated, incomplete answers.

## 3. From next-token probabilities to sequence likelihood

At each position an LLM outputs logits over the vocabulary, and a softmax converts them to a probability distribution. Instead of sampling a token, scoring reads off the probability assigned to the token that actually appears in a candidate answer. For a sequence $x_1, \dots, x_T$ under weights $W$, the joint probability factorizes as a product of conditionals [1]:

$$P_W(x_1, \dots, x_T) = \prod_{t=1}^{T} P_W(x_t \mid x_1, \dots, x_{t-1})$$

- $x_t$: the token at position $t$, including prompt and answer tokens.
- $P_W(x_t \mid x_{<t})$: softmax probability of the observed next token given the preceding tokens.
- $W$: the model's weight parameters.
- The product over all positions is the sequence likelihood or joint probability.

With the prompt "The capital of Germany is", the model assigns "Berlin" probability 0.1695 and "Bridge" about $2.98 \times 10^{-7}$. Multiplying five per-token probabilities gives $5.94 \times 10^{-8}$ for the Berlin sentence and $1.05 \times 10^{-13}$ for the Bridge sentence [1]. Both are nearly zero in decimal, and over long reasoning traces they can underflow to exact zero in floating-point arithmetic, erasing all ranking information.

> [!question]- Think first: Why does the joint probability of a 500-token answer underflow long before the model's ranking of that answer becomes ambiguous?
> **Solution:** Every conditional probability is at most 1, and typical per-token probabilities are far below 1 (for example $e^{-4} \approx 0.018$). After 500 tokens the product is roughly $e^{-2000}$, far below the smallest positive normal float even in double precision. The ranking information lives in the exponent, so taking logarithms keeps it representable while turning multiplication into addition.

## 4. Log probabilities and length-normalized scoring

Working in log space fixes underflow. Since $\log(ab) = \log a + \log b$, the sequence log-probability is the sum of per-token log-probabilities, computed directly by `torch.log_softmax` rather than `torch.log(torch.softmax(...))` [1]:

$$\log P_W(x_{1:T}) = \sum_{t=1}^{T} \log P_W(x_t \mid x_{<t})$$

- Left side: joint log-probability of the full sequence, a negative number near 0 for likely sequences.
- Each summand: natural logarithm of the next-token probability; values closer to 0 are better.
- The log transformation is strictly monotonic, so it preserves the ordering of probabilities.

On the Berlin versus Bridge example the joint log-probabilities diverge to $-16.625$ versus $-29.875$, a clean margin instead of two near-zero floats [1]. Note the pairing trap: `torch.softmax` belongs with `torch.prod`, and `torch.log_softmax` belongs with `torch.sum`; mixing them (`softmax` with `sum` or `log_softmax` with `prod`) is mathematically wrong.

For comparing answers of different lengths we further average over answer tokens only, excluding prompt tokens and normalizing by the number of answer tokens. The prompt is context, not something the answer should be credited or penalized for [1].

$$S_{\text{logprob}}(a \mid p) = \frac{1}{T_a} \sum_{t=1}^{T_a} \log P_W(a_t \mid p, a_{<t})$$

- $p$: prompt token sequence; $a$: candidate answer token sequence of length $T_a$.
- The sum starts after the prompt, at the first answer token (which is predicted by the final prompt position).
- Dividing by $T_a$ yields the per-token average log-likelihood, comparable across answer lengths.

```python
import torch

@torch.inference_mode()
def avg_logprob_answer(model, tokenizer, prompt, answer, device="cpu"):
    prompt_ids = tokenizer.encode(prompt)
    answer_ids = tokenizer.encode(answer)
    full_ids = torch.tensor(prompt_ids + answer_ids, device=device)

    logits = model(full_ids.unsqueeze(0)).squeeze(0)
    logprobs = torch.log_softmax(logits, dim=-1)

    start = len(prompt_ids) - 1
    end = full_ids.shape[0] - 1
    t_idx = torch.arange(start, end, device=device)
    next_tokens = full_ids[start + 1 : end + 1]
    next_token_logps = logprobs[t_idx, next_tokens]
    return torch.mean(next_token_logps)
```

The function returns $-0.2041$ for "The capital of Germany is Berlin." and $-3.8906$ for the "Bridge" variant, matching the hand calculation in the book [1].

> [!warning] Production / technical rigor note
> Log-probability scoring is a preference signal, not a correctness signal. In the book's MATH-500 experiments, average log-probability acceptance actually hurt reasoning-model accuracy relative to accepting every revision (48.4% versus 56.6%) because it selected fluent, confident mistakes [1]. Moreover, generation by greedy or temperature/top-p sampling does not maximize sequence probability, so a scored sequence is not necessarily the model's globally most likely answer.

## 5. Best-of-N, tiebreaking, and the reward-model landscape

Once candidate answers can be scored, two inference-time selection policies become available. **Best-of-N** samples $N$ candidates for one prompt and outputs the highest-scoring one; **self-consistency** outputs the most frequent final answer, optionally using the scorer to break ties when multiple answers have equal vote counts [1]. Voting favors common answers; scoring favors individually preferred answers — neither guarantees correctness.

Closed-loop refinement adds a second axis: instead of generating independent samples, the model consumes its own draft and feedback. The Self-Refine paper formalizes this as the same model acting as generator, critic, and reviser, reporting improvements across dialogue, code, and math without extra training or a separate critic [2].

The research literature distinguishes two reward-model targets for reasoning:

*Table 1: Outcome versus Process Reward Models for reasoning supervision.*

| Property | Outcome Reward Model (ORM) | Process Reward Model (PRM) |
|---|---|---|
| Supervision signal | Final-answer correctness only | Per-step correctness labels for intermediate reasoning |
| Annotation cost | Low — one verifiable label per solution | High — human or model step-level labels |
| Credit assignment | Sparse; a wrong final answer penalizes all steps | Dense; localizes the first bad step |
| Overfitting risk | Can reward right answers reached by unsound reasoning | Can overconstrain style and penalize valid alternative paths |
| Evidence | DeepSeek-R1 trains with final-answer rewards and reports PRMs did not help [5] | Lightman et al. show step-level verification enables strong reranking on MATH [3] |
| Use in RLVR | Standard reward in GRPO [4][5] | Tried and largely abandoned for math RL [5] |

Lightman et al. (2023) demonstrate that process supervision — reward models trained to judge each step — substantially improves the ability to select correct solutions from sampled candidate chains compared with outcome-only supervision on the MATH benchmark [3]. DeepSeekMath introduces GRPO for math reasoning and notes the growing importance of verifiable outcome rewards [4]. DeepSeek-R1 later reports that process reward models were unsuccessful in their large-scale RL pipeline and that final-answer verifiable rewards performed better [5]. The contrast is a recurring theme: process supervision is powerful for *reranking*, while outcome supervision has proved simpler and more robust for *RL training*.

> [!question]- Think first: The critic in self-refinement can contain false statements ("the question is incomplete") and still lead the model to the correct final answer. Why is perfect critique accuracy unnecessary, and when does that break?
> **Solution:** The critique acts only as conditioning context for the revise prompt; any signal that steers the rewrite toward the correct equation helps. It breaks when the critique confidently pushes toward an incorrect algebraic step and no independent scorer or verifier detects the regression, which is exactly why score-gated acceptance is imperfect and benchmark validation is required.

## 6. Coding the self-refinement loop

Self-refinement is three text-generation calls per iteration: generate a draft, generate a critique and fix plan under a reviewer prompt, then generate a revision conditioned on the draft and critique [1].

```python
def make_critique_prompt(raw_prompt, draft):
    return (
        "You are a meticulous reviewer. Identify logical errors, missing "
        "steps, or arithmetic mistakes. If the answer seems correct, "
        "say so briefly. Then propose a concise plan to fix issues.\n\n"
        f"Question:\n{raw_prompt}\n\n"
        f"Draft answer:\n{draft}\n\n"
        "Write a short critique and bullet-point fix plan "
        "(under ~120 words).\n"
        "Critique:"
    )

def make_refine_prompt(raw_prompt, draft, critique):
    return (
        "Revise the answer using the critique. Keep it concise and "
        "end with a final boxed result: \\boxed{ANSWER}\n\n"
        f"Question:\n{raw_prompt}\n\n"
        f"Previous answer:\n{draft}\n\n"
        f"Critique:\n{critique}\n\n"
        "Revised answer:"
    )
```

The loop function wraps these prompts, runs $k$ iterations, and compares scores at each iteration. When `score_fn=None`, both scores are 0.0 so `revised_score >= current_score` always holds and the latest revision is always accepted [1].

```python
def self_refinement_loop(
    model, tokenizer, raw_prompt, device,
    iterations=2,
    max_response_tokens=2048,
    max_critique_tokens=256,
    score_fn=None,
    prompt_suffix="",
    temperature=0.7,
    top_p=0.9,
):
    steps = []
    prompt = render_prompt(raw_prompt) + prompt_suffix

    current_full = generate_text(
        model, tokenizer, prompt, device,
        max_new_tokens=max_response_tokens,
        temperature=temperature, top_p=top_p,
    )
    current_extracted = extract_final_candidate(
        current_full, fallback="number_then_full"
    )
    current_score = score_fn(answer=current_full, prompt=prompt) if score_fn else 0.0

    for it in range(iterations):
        draft_full, draft_extracted, score_before = (
            current_full, current_extracted, current_score
        )
        critique = generate_text(
            model, tokenizer, make_critique_prompt(raw_prompt, draft_full), device,
            max_new_tokens=max_critique_tokens,
            temperature=temperature, top_p=top_p,
        )
        revised_full = generate_text(
            model, tokenizer,
            make_refine_prompt(raw_prompt, draft_full, critique), device,
            max_new_tokens=max_response_tokens,
            temperature=temperature, top_p=top_p,
        )
        revised_extracted = extract_final_candidate(
            revised_full, fallback="number_then_full"
        )
        revised_score = (
            score_fn(answer=revised_full, prompt=prompt) if score_fn else 0.0
        )
        steps.append({
            "iteration": it + 1,
            "draft_full": draft_full,
            "draft_extracted": draft_extracted,
            "critique": critique,
            "revised_full": revised_full,
            "revised_extracted": revised_extracted,
            "score_before": score_before,
            "score_after": revised_score,
        })
        if revised_score >= current_score:
            current_full = revised_full
            current_extracted = revised_extracted
            current_score = revised_score

    return {
        "final_full": current_full,
        "final_extracted": current_extracted,
        "steps": steps,
    }

from functools import partial
avg_logprob_score = partial(
    avg_logprob_answer, model=model, tokenizer=tokenizer, device=device
)
```

In the book's worked run, the base model drafts `10`, the critique repairs the equation, the revision reaches `83`, and the log-probability score improves from $-0.855$ to $-0.226$; a second iteration produces a lower score ($-1.320$) and is rejected, preserving the correct answer [1].

## 7. Empirical results and deployment judgment

The book evaluates self-refinement on all 500 MATH-500 samples with a Qwen3 0.6B base model and its reasoning variant, using 2,048 max response tokens [1].

*Table 2: MATH-500 accuracy for self-refinement variants (Raschka 2026, Table 5.1).*

| Model | Method | Scoring | Iterations | Accuracy | Time |
|---|---|---|---|---|---|
| Base | Baseline | — | — | 15.2% | 10.1 min |
| Base | Self-refinement | None | 1 | 25.0% | 84.8 min |
| Base | Self-refinement | None | 2 | 22.0% | 165.4 min |
| Base | Self-refinement | Heuristic | 1 | 21.6% | 84.7 min |
| Base | Self-refinement | Avg. logprob | 1 | 21.4% | 85.3 min |
| Base | Self-refinement | Avg. logprob | 2 | 22.0% | 165.3 min |
| Reasoning | Baseline | — | — | 48.2% | 182.1 min |
| Reasoning | Self-refinement | None | 1 | 56.6% | 498.8 min |
| Reasoning | Self-refinement | Heuristic | 1 | 57.8% | 498.6 min |
| Reasoning | Self-refinement | Avg. logprob | 1 | 48.4% | 499.7 min |

Three conclusions follow from the table [1]. First, self-refinement is roughly an order of magnitude more expensive than a single baseline pass (about 5× the tokens per iteration plus critique overhead) and still underperforms self-consistency on this task. Second, for the base model, score-gated acceptance reduced accuracy relative to blind acceptance, because both scorers sometimes preferred a wrong revision over a correct draft. Third, for the reasoning model, heuristic scoring with one iteration produced the best result (57.8%), while average log-probability scoring erased the refinement gain. The heuristic is less sensitive than log-probability to whether an answer "sounds right" under the model's distribution.

For stronger closed-loop critique, recent work trains a dedicated critique model rather than reusing the solver as its own critic: DeepSeekMath-V2 reportedly combines a trained verifier/critic with self-refinement to reach competition-level math performance [1]. That moves the loop from zero-training inference scaling into trained-reward territory, which is where the next chapter begins.

> [!question]- Think first: You have a strict latency budget of one forward pass and a model with 15% MATH-500 accuracy. Should you choose self-refinement or self-consistency, and why might the answer flip once the model is reasoning-tuned?
> **Solution:** Under a one-pass budget, neither multi-sample method fits; with a small extra budget, self-consistency is generally cheaper per effective sample and avoids the risk of a bad critique rewriting a correct draft. For a reasoning-tuned model with explicit traces, one refinement iteration (especially with heuristic acceptance) can still help, but self-consistency remains the safer default because single-pass reasoning is already strong and critique can degrade it.

## Key takeaways

- Scorers rank answers when no ground truth exists; the book covers heuristic rules, LLM-as-a-judge, and the model's own token probabilities.
- Next-token softmax probabilities multiply into a sequence likelihood, which underflows for long sequences; log-probabilities turn the product into a sum without changing ranking.
- Log-probability scoring excludes prompt tokens and averages over answer tokens so candidates of different lengths are comparable.
- Self-refinement generates a draft, critiques it, revises it, and optionally accepts the revision only when a scorer does not decrease; with `score_fn=None` the latest revision always wins.
- The heuristic scorer rewards extractable `\boxed{}` answers and brevity; its weights are relative priorities, not calibrated probabilities.
- Log-probability scoring favors fluent, expected text and can select confident mistakes; heuristic scoring tracks format and structure.
- Process Reward Models provide dense step-level supervision but are costly and were not successful in DeepSeek-R1's RL pipeline; outcome rewards dominate practical RLVR.
- On the book's MATH-500 run, self-refinement helped the base model most without a scorer, while the reasoning model peaked at 57.8% with one heuristic-gated iteration; it remains slower and less effective than self-consistency.

## Chapter exam

Pass bar: explain each mechanism and run the code drills without notes — see [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/00_Study_Plan|00_Study_Plan]].

### Question 1
A candidate answer has 400 tokens with average log-probability $-0.25$, and another has 800 tokens with average log-probability $-0.30$. Which does the log-probability scorer prefer, and what are their summed log-probabilities?

> [!success]- Show solution
> **Answer:** The scorer prefers the first answer because $-0.25 > -0.30$ on a per-token basis. Summed log-probabilities are $-100$ and $-240$ respectively.
>
> **Why:** The scorer length-normalizes by averaging over answer tokens; summed log-probabilities grow linearly with length and would systematically disfavor longer answers. GRPO later uses the summed form deliberately because it applies one reward per whole sequence [1].

### Question 2
Explain why `torch.log_softmax` is preferred over `torch.log(torch.softmax(logits))`, and identify the two incorrect pairings of probability transform and aggregation.

> [!success]- Show solution
> **Answer:** `log_softmax` computes the log-normalizer with the numerically stable log-sum-exp trick, avoiding underflow of the softmax before taking the log. The incorrect pairings are `softmax` with `sum` (you must sum log-probabilities, not probabilities) and `log_softmax` with `prod` (you are already in log space, so products correspond to exponentiation).
>
> **Why:** Probability is a product of conditionals; log-probability is their sum. Mixing spaces changes the behavior nonlinearly and no longer equals a joint likelihood [1].

### Question 3
You build a heuristic scorer with `boxed_bonus=1.0`, `extract_bonus=1.5`, `brevity_bonus=500`. What ranking pathology should you expect, and how would you fix it?

> [!success]- Show solution
> **Answer:** The scorer will prefer an answer containing a bare number (1.5 + brevity) over a cleanly boxed answer (1.0 + brevity), even when both are short. Fix it by making `boxed_bonus` strictly larger than `extract_bonus` (for example 2.0 versus 1.0), since the bonuses encode relative structural preference.
>
> **Why:** The design intent is that a parseable final answer in the required `\boxed{}` format outranks a free-floating number; the brevity term is bounded at 1.5 and mainly breaks ties among structurally similar answers [1].

### Question 4
Describe the three prompt-engineering stages of one self-refinement iteration and the state each stage consumes.

> [!success]- Show solution
> **Answer:** Stage 1 generates a draft answer from the original rendered prompt. Stage 2 generates a critique and fix plan from a reviewer prompt containing the original question and the draft. Stage 3 generates a revision from a refine prompt containing the question, draft, and critique. The revision is compared to the current answer via `score_fn` before being accepted.
>
> **Why:** Each stage is an independent `generate` call on a different prompt assembly; no weight updates occur, and the only persistent state is the current best answer and its score [1].

### Question 5
A reasoning model gets 48.2% on MATH-500. With one self-refinement iteration and no scorer it reaches 56.6%, but with average log-probability acceptance it reaches only 48.4%. Explain the failure mechanism.

> [!success]- Show solution
> **Answer:** Average log-probability acceptance gives 48.4%, barely above the 48.2% baseline, while blind refinement acceptance reaches 56.6%. The scorer frequently rejects a good revision or accepts a smooth-sounding wrong answer because log-probability measures model familiarity, not correctness.
>
> **Why:** Refinement changes text length and phrasing, and fluent wrong solutions can have higher per-token likelihood than terse correct derivations. On the reasoning model, heuristic format-based acceptance (57.8%) avoided this failure because it ignores the model's own confidence in each token [1].

### Question 6
Compare outcome reward models and process reward models on annotation cost, credit assignment, and suitability for RLVR versus best-of-N reranking.

> [!success]- Show solution
> **Answer:** ORMs need only a final-answer label, give sparse credit to the entire trace, and are the practical choice for RLVR (DeepSeek-R1). PRMs need per-step labels, localize errors, and shine at reranking sampled solutions (Lightman et al.), but are expensive and did not help DeepSeek-R1's RL training.
>
> **Why:** Dense step labels approximate a different objective (step validity) from final correctness; they can overfit the style of labeled solutions and penalize alternative valid derivations, while sparse outcome rewards leave the model free to explore and only require a deterministic verifier [3][4][5].

### Question 7
Modify the self-refinement loop so that a revision is accepted only if it is strictly better (`>`) and was produced in the final iteration; for one iteration only, compare behavior with the default (`>=`). When is the strict version harmful?

> [!success]- Show solution
> **Answer:** Replacing `>=` with `>` means a revision with an equal score is rejected. Without a scorer, all scores are 0.0, so nothing is ever accepted and the function returns the initial draft. With a real scorer, strict comparison discards ties, which is harmful when an early tie hides a later improvement or when many candidates share rounded scores; the book's non-strict comparison exists precisely so zero-scored revisions still flow through.
>
> **Why:** `score_fn=None` sets every score to 0.0, so the default `0.0 >= 0.0` is what makes blind refinement update the current answer; any strict-greater gating in that path silently disables the loop [1].

## References

[1] Sebastian Raschka (2026). *Build a Reasoning Model (From Scratch).* Manning Publications. ISBN 978-1-63343-467-7. — Chapter 5: heuristic scoring, token probability and log-probability scoring, self-refinement loop, and MATH-500 self-refinement results.

[2] Aman Madaan, Niket Tandon, Prakhar Gupta et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* arXiv:2303.17651. https://arxiv.org/abs/2303.17651 — Introduces iterative self-feedback where one LLM drafts, critiques, and revises its own output without additional training.

[3] Hunter Lightman, Vineet Kosaraju, Yura Burda et al. (2023). *Let's Verify Step by Step.* arXiv:2305.20050. https://arxiv.org/abs/2305.20050 — Shows process reward models trained on step-level labels improve solution selection on MATH over outcome-only reward models.

[4] Zhihong Shao, Peiyi Wang, Qihao Zhu et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300. https://arxiv.org/abs/2402.03300 — Introduces GRPO and studies verifiable reward training for mathematical reasoning in open language models.

[5] DeepSeek-AI, Daya Guo, Dejian Yang et al. (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948. https://arxiv.org/abs/2501.12948 — Trains reasoning with final-answer verifiable rewards and reports that process reward models were unsuccessful in their RL pipeline.

**Next chapter:** With inference-time scoring and refinement understood, the next chapter moves from zero-training techniques to weight updates — [[AI/01_Courses/Build_Reasoning_Model_From_Scratch/03_RLVR_GRPO_And_Distillation/01_Training_Reasoning_Models_With_RLVR_And_GRPO|01 — Training reasoning models with RLVR and GRPO]].
