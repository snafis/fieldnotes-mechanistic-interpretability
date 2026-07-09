# Capstone — Open Investigation

Attempt this after completing at least four labs. The capstone has no fixed code — it's a protocol for running a small mechanistic investigation of your own choosing.

---

## The assignment

Pick a model behavior you're curious about and try to explain it mechanistically. That means: identify *how* the model produces the behavior, not just *that* it does.

**Success criterion:** You can write two paragraphs explaining the mechanism — what circuit or feature is responsible, what evidence supports that claim, and what you'd need to see to be convinced you're wrong.

---

## Protocol

### Step 1 — Choose a behavior (30 min)

A behavior is a specific, reproducible pattern in model outputs. Good choices:

- "GPT-2 always predicts a number after 'The score was'" (numerical prediction)
- "Pythia-70M outputs different completions for 'The President said' vs 'The CEO said'" (entity-sensitive generation)
- "GPT-2 tends to complete 'Despite the fact that X, Y' with Y contradicting X" (logical structure tracking)
- A behavior you've personally noticed and been puzzled by

**Avoid** behaviors that are too vague ("the model is sometimes wrong") or require evaluation at scale ("the model is biased on gender").

Write down your behavior in one sentence, with at least 5 concrete input-output examples.

---

### Step 2 — Form a mechanistic hypothesis (30 min)

Before running any experiments, write down what you think is happening. This keeps you honest — you can't accidentally explain-away a failure if you committed to a prediction first.

Example hypotheses:
- "There is an attention head in layer L that copies the numeric token from the previous sentence"
- "The MLP in layer L stores a lookup table for entity-verb associations"
- "The induction circuit is responsible for the pattern, because the behavior requires attending back to earlier occurrences of the same token"

Your hypothesis should predict the result of at least two experiments.

---

### Step 3 — Run at least 2 independent tests (2–4 hrs)

Each test should be independent: if both tests rely on the same mechanism being active, a single failure mode could break both. Good test pairs:

| Method | What it shows |
|--------|--------------|
| Attention pattern visualization | Which positions the responsible head attends to |
| Activation patching | Whether copying the behavior from one prompt to another requires the hypothesized mechanism |
| Ablation | Whether zeroing out the component degrades the behavior |
| SAE feature inspection | Whether a SAE feature activates specifically on the trigger inputs |
| Logit attribution | Which components contribute positively/negatively to the target output token |

Use TransformerLens for all of these. `model.run_with_hooks` for patching and ablation; `cache['pattern', layer]` for attention; `model.run_with_cache` + linear logit attribution for attribution.

---

### Step 4 — Document failures (always)

For every experiment that didn't match your hypothesis, write down: what you expected, what you got, and what that rules out. Don't discard failures — they are evidence.

---

### Step 5 — Write a 2-paragraph summary

**Paragraph 1:** Describe the behavior and your proposed mechanism. What components are involved, and what is the evidence?

**Paragraph 2:** Describe what you didn't find, what your hypothesis can't explain, and what the next experiment would be if you had more time.

---

## Suggested starting points

If you don't have a behavior in mind, here are three open problems from the handbook's `synthesis/open-problems.md` that are tractable at small scale:

**A — Attention sink anatomy**  
GPT-2 has "attention sinks" — positions that receive high attention from many heads without appearing semantically important. Is the sink a consistent feature? Which heads use it? Does it matter for downstream prediction?

**B — Plural-singular tracking**  
Find an attention head that tracks number agreement (subject-verb). Does it work by attending to the subject directly, or through some intermediate computation?

**C — Context length sensitivity**  
Pick a behavior that changes depending on context length. Is the change due to a specific circuit becoming active/inactive, or a global change in representation quality?

---

## Template notebook

Create your own `.ipynb` in this directory. Start with this structure:

```
# Capstone: [Your Behavior Title]

## Behavior description
## 5 concrete examples
## Hypothesis

## Experiment 1: [Method]
## Result
## Verdict (supports/refutes hypothesis)

## Experiment 2: [Method]
## Result
## Verdict

## Summary paragraph 1 (mechanism)
## Summary paragraph 2 (gaps and next steps)
```
