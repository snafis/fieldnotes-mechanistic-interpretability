# Chapter 13 — Attribution Graphs: On the Biology of a Large Language Model (2025)

## Citation

Lindsey, J., Gould, J., Batson, J., Templeton, A., Denison, C., Marks, S., Durmus, E., Askell, A., Grosse, R., et al. "On the Biology of a Large Language Model." *Anthropic Transformer Circuits Thread*, 2025.  
[https://transformer-circuits.pub/2025/attribution-graphs/biology.html](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)

*Companion paper*: "Circuit Tracing: Revealing Computational Graphs in Language Models," same authors, 2025.

---

## Central Question

Can we trace the internal computational chain of a large language model — not just what features are active, but *how* those features causally produce the output, step by step?

---

## Motivation

Scaling Monosemanticity (Ch. 11) answered the feature question: yes, SAEs extract interpretable features at production scale. But knowing the features doesn't tell you the algorithm. Finding that a model has features for "Dallas," "Texas," and "Austin" doesn't explain whether the model genuinely reasons Dallas → Texas → Austin, or whether it jumps directly to Austin via a memorized association.

The missing piece is *attribution*: tracing the causal flow from input to output through the intermediate features. This is what circuit analysis (Ch. 5, 6) attempted manually in small models — but those methods don't scale. The paper introduces a new approach: *attribution graphs*, built automatically from a replacement model trained on top of an SAE.

---

## Core Idea

> **Big Idea**: By training a *cross-layer transcoder* (CLT) — a sparse replacement model that substitutes each layer's computation with an interpretable, feature-level computation — you can build a directed graph tracing which features causally influence which other features and ultimately the output. The result is an attribution graph: a picture of the computation, not just the representation.

---

## Method

**Cross-Layer Transcoder (CLT)**. The CLT is a sparse model trained to approximate the computation of each layer. Rather than replacing the full residual stream with an SAE, the CLT replaces each MLP layer with a set of features that:
- Take input from features at *all* previous layers (not just the immediately preceding one)
- Contribute output to the residual stream at the current layer

The CLT has 30 million features distributed across all layers of Claude 3.5 Haiku, trained to minimize the discrepancy between its outputs and the original model's outputs.

**Attribution graph construction**. For a specific prompt:
1. Run the CLT on the prompt, recording which features activate and with what magnitude
2. Compute the *attribution* of each feature to each other feature: how much does feature $A$ activating influence feature $B$ activating, via the CLT's learned weights?
3. Build a directed graph: nodes are features, edges are attributions above a threshold
4. Prune low-attribution nodes and edges
5. Manually group nodes into *supernodes* (clusters of related features) to produce a simplified diagram

**Error nodes**. The CLT is not a perfect replacement for the original model. The difference between the CLT's output and the original model's output is captured by "error nodes" — placeholder nodes that represent the computation the CLT is not capturing. Large error nodes indicate that the attribution graph is incomplete.

**Causal verification**. After building an attribution graph, the paper tests whether the identified circuit is causally real by:
- *Feature clamping*: Artificially setting intermediate features to specific values and measuring the effect on the output
- *Feature ablation*: Zeroing out specific features and measuring the degradation
- *Cross-prompt comparison*: Checking whether the same circuit appears in similar prompts

---

## Key Findings

### Multi-step reasoning is real

**The Dallas → Austin example**. Prompt: *"Fact: the capital of the state containing Dallas is"*

The attribution graph shows:
- Step 1: "Dallas" → "Texas" (a feature for the state containing Dallas activates)
- Step 2: "Texas" + "capital" → "Austin" (the capital-of-Texas feature activates)
- Shortcut pathway: "Dallas" → "Austin" (a direct memorized association, bypassing the intermediate step)

Both pathways coexist. The two-hop pathway is not just a story the model tells — it is causally verified: injecting California features at the "Texas" step changes the output to "Sacramento."

### Models plan ahead for poetry

When completing a rhyming couplet, the attribution graph shows:
- On the newline token (before writing the second line), the model activates *candidate end-of-line words*
- These planned words influence the generation of the entire second line, not just the final token

Injecting planned words causally changes 70% of poem completions accordingly. This is non-trivial: language models are trained to predict one token at a time. The attribution graphs reveal that they do lookahead planning despite token-level training.

### Multilingual circuits share structure

For antonym tasks ("big" → "small") in English, French, and Chinese:
- The circuit for *identifying the operation* (antonym) and *identifying the operand* (big) is largely shared across languages
- Language-specific components appear only at input and output
- English is the privileged internal language: multilingual features have stronger direct connections to English output nodes; non-English outputs are mediated by language-routing features ("say X in French")

### Arithmetic uses parallel lookup tables

For 36 + 59:
- A low-precision pathway produces "sum near 90"
- A high-precision pathway uses lookup table features for "_6+_9" → "sum ends in 5"
- The lookup table features activate in diverse contexts — arithmetic, journal publication years, business tables — wherever "_6 + _9" is relevant

**The metacognitive gap**: When asked "How did you compute 36+59?", the model says it used carry addition. The attribution graph shows it actually used lookup tables. The model cannot accurately introspect on its own computation.

### Medical diagnosis using implicit concepts

A prompt describing preeclampsia symptoms (without naming the condition) causes the model to activate internal features for "preeclampsia" before producing the answer. The model constructs an implicit intermediate concept that never appears in the context or output, and uses it to guide the response.

---

## The Metacognitive Gap

The arithmetic finding is the most consequential for AI safety. When Claude's chain of thought says "I used carry addition," the attribution graph shows it used lookup tables. This is not lying — the model presumably doesn't have access to its own attribution graph. But it means that:

1. **Chain-of-thought is not always a faithful report of internal computation** (→ Ch. 15, Discovering Latent Knowledge)
2. **Models have capabilities they cannot introspect on**: if the model doesn't know it uses lookup tables, it can't report this accurately
3. **CoT monitoring may miss the real computation**: if safety monitoring relies on reading the model's chain of thought, and the chain of thought doesn't reflect the actual computation, monitoring is unreliable

This is one of the most concrete safety-relevant findings in the handbook.

---

## Limitations

**Works for ~25% of prompts**. Attribution graphs succeed for simple, well-structured tasks (two-hop reasoning, poetry, arithmetic). For complex, open-ended generation, the attribution graphs are too noisy or too large to interpret. This is an honest and important limitation.

**Error nodes are uninterpretable**. When the CLT doesn't capture some computation, it assigns it to an error node. A graph with large error nodes is incomplete. Many interesting computations may live entirely in the error nodes.

**Attention layers are inherited**. The CLT replaces MLP computation but uses the original model's attention patterns unchanged. This means the circuits found don't account for the computation performed by attention mechanisms.

**Simplified diagrams lose complexity**. The supernoded diagrams shown in the paper are compressed versions of much larger, messier graphs. The compression is necessary for human interpretation but discards information.

---

## Criticisms

**25% is not 100%**. The method works on a curated set of examples chosen because they work. The other 75% — the cases where the attribution graph is too noisy, too large, or too structurally complex — are exactly the cases you'd want to understand for safety applications.

**Existence proofs are not generalizable**. The paper shows that multi-step reasoning *can* occur. It doesn't show that it *always* occurs for similar prompts, or that the same circuit implements it reliably. Each attribution graph is an analysis of one prompt.

**The replacement model is imperfect**. The CLT is not the original model. Everything the attribution graph shows is mediated by the CLT's approximation. If the approximation is wrong, the graph is wrong.

---

## Connection to Previous Work

This chapter closes the loop opened in Ch. 5 (Zoom In). The circuits program — find algorithms implemented by groups of neurons — is now applied at production scale. The method is entirely different (attribution graphs vs. manual weight analysis), but the goal is the same: understand *how* the model computes, not just *what* it represents.

The paper also directly extends Ch. 11: the features extracted by the SAE in Ch. 11 are the nodes of the attribution graph in this chapter. The two papers together form a program: features first, then circuits.

---

## Lasting Impact

Attribution graphs are the current frontier of mechanistic interpretability. The paper is recent (2025), so its long-term impact is hard to assess. Its early impact has been:

1. **Proof of concept for circuit tracing at scale**: the method works for specific prompts in specific task types
2. **The metacognitive gap**: arguably the most concrete safety-relevant finding in modern mechanistic interpretability
3. **The planning finding**: a non-obvious discovery (token-by-token models plan ahead) that changes how researchers think about what these models are doing

> **Historical Note**: The paper's title — "On the Biology of a Large Language Model" — is a deliberate echo of molecular biology's mission to understand life's mechanisms. The analogy is apt: the field is doing observational biology, cataloging what's there (features) and how it's organized (circuits), before knowing exactly what to do with the knowledge. The paper explicitly positions this as the stage before "germ theory" — we're still mapping what we see, not yet understanding causation well enough to intervene reliably.

---

## Open Research Questions

1. **Can attribution graphs scale to 75% of prompts?** The current method works on structured tasks. What would need to change — better CLT training, different pruning, attention layer treatment — to make it work more generally?

2. **Is the metacognitive gap consistent?** The arithmetic finding shows one case where CoT is unfaithful. Is this common? What fraction of model behaviors involve computations that the model cannot accurately describe?

3. **Can attribution graphs detect deceptive reasoning?** If a model were reasoning deceptively — planning to mislead the user while producing an apparently helpful response — would the attribution graph reveal the deceptive pathway?

4. **Can the method be applied in real time (at inference)?** Building an attribution graph is computationally expensive. Can a cheaper approximation be computed at inference time, enabling real-time monitoring of internal reasoning?

> **Open Thread**: The attribution graph for the arithmetic task shows that the model's explanation of its own computation is wrong. This is a proof of concept for a deeper problem: models may be systematically unable to accurately report on the internal processes that produced their outputs. If this is widespread, it fundamentally limits the usefulness of chain-of-thought as a transparency mechanism — and demands an interpretability-based alternative.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Find the induction head circuit in GPT-2 (from Ch. 6) and manually construct a mini "attribution graph" for a simple in-context learning example. Which attention heads contribute the most? Use TransformerLens's `logit_lens` and `activation_patching` to compute attributions. Draw the circuit as a simple directed graph with labeled nodes.  
**Expected time**: 2–4 days  
**Skills**: Python, TransformerLens

### Intermediate ⭐⭐⭐☆☆
Test the metacognitive gap in a different domain: arithmetic using larger numbers (where lookup tables shouldn't work) vs. smaller numbers (where they might). For each case, ask the model to explain its computation, then use activation patching to identify what's actually happening. Does the faithfulness of the model's self-report vary with task difficulty?  
**Expected time**: 2–4 weeks  
**Skills**: Python, TransformerLens, activation patching

### Advanced ⭐⭐⭐⭐⭐
Implement a simplified version of attribution graph construction for a small transformer (4–6 layers) on a controlled two-hop reasoning task (e.g., celebrity → country of origin → capital city). Train a lightweight replacement model (or use the SAE as a proxy), compute feature-to-feature attributions for each hop, and build the graph. Verify by intervention: clamp the intermediate feature and confirm that the output changes as predicted.  
**Expected time**: 8–16 weeks  
**Skills**: Python, PyTorch, TransformerLens, SAELens, significant research effort

---

## Personal Notes

*[Space for your own observations and questions.]*
