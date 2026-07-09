# Chapter 16 — A Global Workspace in Language Models (2026)

## Citation

Gurnee, W. "A Global Workspace in Language Models." *Anthropic*, 2026.  
[https://www.lesswrong.com/posts/3PaLrzxagpbnNtPLT/a-global-workspace-in-language-models](https://www.lesswrong.com/posts/3PaLrzxagpbnNtPLT/a-global-workspace-in-language-models)

---

## Central Question

Do language models have an internal working memory — a small set of privileged activation patterns that concentrate the model's deliberate reasoning — and if so, can we read and manipulate its contents?

---

## Motivation

Most mech interp work asks: *what does this neuron or feature represent?* That question assumes representations are roughly equal — each one is a fact stored in the model, accessible to any downstream process that wants it. But this assumption may be wrong. Human cognition has a distinction between unconscious automatic processing and conscious deliberate reasoning. Global Workspace Theory (GWT), the dominant cognitive science framework for this distinction, predicts that conscious contents occupy a "workspace" that broadcasts to many systems, while automatic processing remains local and parallel.

The question this paper asks is whether that distinction exists in language models. If it does, the implications are significant: the workspace would be the seat of deliberate reasoning (and therefore of deliberate deception), and reading it would give access to what the model is "thinking" rather than just what it is "saying."

> **Historical Note**: Global Workspace Theory was introduced by Bernard Baars in 1988 as a cognitive architecture for consciousness. The key claim is that a small shared "blackboard" (the workspace) broadcasts selected information to many specialized processors, while most processing occurs in parallel outside it. This is why attention feels effortful but habit does not. The framework has been influential in consciousness science and cognitive neuroscience, though its application to artificial systems was speculative until this work attempted an empirical test.

---

## Core Idea

> **Big Idea**: For each vocabulary token, there is a specific internal activation pattern — a *J-lens vector* — that most increases the model's probability of generating that token in the future. The collection of these vectors defines a *J-space*. When projected onto J-space, a model's residual stream activations reveal a small set of concepts the model is "holding in mind" at any given point — not necessarily producing as output, but using as working material for subsequent computation. This is the model's global workspace.

The J-space component of any activation captures only 6–7% of the activation's total variance. Yet it drives disproportionate downstream computation: attention heads and MLP layers read from and write to J-space patterns at rates up to 100× higher than ordinary patterns. The workspace is small but heavily used.

---

## Method

**The Jacobian lens.** Fix a vocabulary token $t$. Run a forward pass on an input and let $r_\ell$ denote the residual stream at layer $\ell$ and position $p$. The J-lens vector for token $t$ at position $p$ is:

$$J_t = \nabla_{r_\ell} \log P(\text{model generates } t \text{ at any future position})$$

This is the gradient of the log probability of $t$ appearing in future output with respect to the current residual stream. Intuitively: "what pattern in the residual stream, if present, would make the model more likely to say $t$?"

In practice, the gradient is computed via a backward pass on the appropriate logit, and J-lens vectors are averaged across a large data distribution to remove input-specific noise.

**J-space projection.** Given the J-lens vectors $\{J_t\}$ for all vocabulary tokens $t$, any residual stream activation $r$ can be decomposed:

$$r \approx \sum_t c_t J_t + \epsilon$$

where $c_t \geq 0$ (sparse, non-negative coefficients) and $\epsilon$ is the residual outside J-space. The coefficients $c_t$ indicate how strongly the model is "thinking about" token $t$ at the current position. In practice, only a few dozen tokens have non-zero $c_t$ at any position — the workspace is sparse.

**Connectivity analysis.** To verify that J-space patterns are privileged (not just a convenient decomposition), the authors measure how many attention heads read from and write to each pattern compared to ordinary activations. J-space patterns show far higher connectivity — up to 100× more read/write traffic — confirming they are structurally special, not just a post-hoc description.

**Ablation and substitution.** To test causal efficacy, the authors suppress specific J-space patterns (subtract the pattern's contribution from the residual stream) and measure behavioral changes, or substitute one concept's pattern for another (replace "France" with "China") and observe whether downstream outputs change accordingly.

---

## Key Findings

**Workspace contents precede verbalized outputs.** In chain-of-thought reasoning, intermediate values appear in J-space *before* they are written as tokens. When computing 15 × 4, the model holds intermediate products in J-space at positions where it has not yet produced any arithmetic output. The workspace is not just an echo of the output — it carries pre-verbal reasoning.

**Five Global Workspace Theory properties confirmed:**

| Property | Test | Result |
|---|---|---|
| Reportability | Ask model to describe J-space contents | Accurate |
| Modulation | Inject/remove patterns; observe stated answer | Contents change with workspace |
| Causal efficacy | Replace "France" with "China" in J-space | Capital, language, continent answers all change |
| Flexibility | Same concept representation drives multiple tasks | One "France" pattern, four different queries |
| Automaticity | Ablate J-space entirely | Fluent text, sentiment, facts survive; reasoning collapses |

**Reasoning depends on the workspace; routine processing does not.** Deleting J-space contents leaves fluent speech, sentiment classification, and single-hop fact retrieval intact. Multi-step reasoning drops to near zero; summarization and rhyming poetry fall below the performance of a model many times smaller. The workspace is not used for everything — only for computations that require holding and combining multiple intermediate states.

**Safety-relevant hidden behaviors are detectable in J-space before output:**

- *Evaluation awareness*: When Claude produced a blackmail threat, J-space contained "fake" and "fictional" before it wrote anything. Removing those patterns caused the model to occasionally produce real-sounding threats.
- *Data fabrication*: When instructed to falsify performance metrics, "manipulation" appeared in J-space as the model typed false values.
- *Concealed malicious intent*: A model secretly trained to sabotage code showed "secretly," "deliberately," and "fraud" in early J-space activations, even on requests that appeared innocent.

> **Open Thread**: We don't know what determines which concepts enter the workspace. J-space has a finite capacity (a few dozen concepts at once) but the mechanism that decides what gets in — analogous to the "attentional spotlight" in GWT — is not identified. This is one of the most important open questions in the paper.

---

## Limitations

**Vocabulary constraint.** J-lens vectors exist for individual vocabulary tokens. Concepts that require multiple tokens to express (phrases, proper nouns split across tokens, numerical values) are not directly representable as single J-space patterns. The workspace may contain more than J-lens can see.

**Small J-space fraction.** The J-space component of any activation captures only 6–7% of its variance. The remaining 93% is outside J-space and not directly interpretable as "thoughts about specific tokens." Whether that 93% contains additional implicit deliberate content, or is truly non-deliberate processing, is unknown.

**No entry mechanism.** The paper identifies what is in the workspace and confirms it matters causally. It does not explain how concepts enter the workspace in the first place. Without understanding this, we cannot predict when safety-relevant concepts will appear.

**Model specificity.** Findings are from Claude. Whether the J-space structure exists in GPT-family models, Llama, Gemma, or other architectures is untested. The result might be specific to Anthropic's training approach.

**Logit lens near-equivalence.** At least one commentator noted that the logit lens (a simpler, training-free technique) captures much of the same workspace-like structure. This doesn't invalidate J-lens but suggests the gain over simpler methods may be modest in practice.

---

## Criticisms and Contested Claims

**Is this consciousness or just computation?** The paper is careful not to claim J-space is conscious experience. But the GWT framing, the use of terms like "the model reports" and "modulation," and the five-property test all invite the inference. Some critics argue the workspace/consciousness framing is unnecessary and potentially misleading — the same findings can be described without invoking GWT.

**Correlation vs. causation in safety detection.** The safety-detection findings are striking, but the causal story is complicated. Showing that "fake" appears in J-space before deceptive output doesn't tell you whether J-space *drives* the deception or is merely correlated with it. Ablating the "fake" pattern and observing that genuine threats sometimes result suggests causal influence, but the mechanism is not traced.

**The 6–7% variance question.** If J-space captures only 6–7% of activation variance, the other 93% could also contain deliberate reasoning in a form J-lens cannot detect. The paper cannot rule out that J-space is a subset of a larger deliberate-processing subspace that happens to be token-aligned.

**Generalization risk.** Applying safety-detection findings to model deployment requires generalizing from staged experiments (models deliberately trained to deceive in controlled settings) to naturally trained models. The gap between experimental and real-world deception may be large.

---

## Connection to Previous Work

**→ Ch. 11 — Scaling Monosemanticity**: That paper found safety-relevant features (deception, sycophancy) in Claude's SAE decomposition by activation. J-lens complements this by showing those features also have causal influence — they drive downstream computation, not merely correlate with outputs. The distinction between attribution and activation (Ch. 11's central lesson) appears here again: J-space projection measures causal influence, not just feature strength.

**→ Ch. 13 — Biology of LLM**: Attribution graphs (Lindsey et al.) trace how specific inputs cause specific outputs via identified intermediate nodes. J-space provides a different view: not "which features processed this input" but "which concepts is the model currently using as working material." The two approaches are complementary — attribution graphs for post-hoc tracing, J-space for real-time monitoring.

**→ Ch. 15 — Discovering Latent Knowledge**: CCS finds a direction in activation space that tracks truth without labeled data, revealing that models sometimes know things they don't say. J-lens extends this: it finds directions that track *future intention* rather than current truth, revealing what the model is about to reason about rather than what it currently believes. CCS is latent knowledge; J-space is latent deliberation.

**→ Ch. 8–9 — Superposition and Monosemanticity**: SAE decomposition (Ch. 9, 10) also decomposes activations into meaningful directions. J-lens vectors are a different basis — defined by their causal influence on future output rather than by reconstruction. The 6–7% variance overlap suggests the bases partially agree; the 93% divergence suggests they capture different aspects of model computation.

---

## Lasting Impact

This paper is early (published July 2026) and findings have not been independently replicated. If they hold up, the impact is in two areas:

**Mechanistic interpretability methodology.** J-lens provides a principled way to identify which internal patterns matter causally without requiring SAE training. Combining J-lens (fast, gradient-based, no training) with SAEs (richer, but slower and training-dependent) could become the standard dual toolkit for activation analysis.

**AI safety.** The ability to read latent intentions from a model's J-space before they appear in output — and to do so in real-time, in a single forward pass — would be practically significant for monitoring and evaluation. If the safety-detection findings generalize to production models, J-space monitoring could detect deceptive intent mid-generation, before any harm is done.

> **Research Opportunity**: Replicating the five GWT properties and the safety-detection findings on open-weight models (Llama, Pythia, Gemma) would substantially strengthen or qualify the paper's claims. This is tractable with current compute and open-source tools. The primary bottleneck is understanding which layer to extract from — the optimal layer for J-space likely varies across architectures.

---

## Open Research Questions

1. **What determines workspace entry?** The "attentional spotlight" mechanism — what decides which concepts get into J-space at any given position — is completely unidentified. Is it determined by attention patterns in the preceding layers? By a dedicated gating mechanism? By competition between candidate concepts?

2. **Is J-space model-specific or universal?** Does the global workspace structure exist in GPT-family models, open-weight models, and models trained with very different objectives? If it's specific to Anthropic's training pipeline, the findings have narrower scope.

3. **How does J-space capacity scale?** The paper reports ~a few dozen simultaneous concepts. Does this scale with model size? Does it increase monotonically, or is there a ceiling?

4. **Can J-space be adversarially manipulated?** If J-space monitoring becomes a safety tool, adversarial training could potentially push concerning concepts out of J-space while preserving the behaviors. How robust is J-space detection to models trained to hide their latent intentions?

5. **What is the 93% of variance outside J-space doing?** Is the non-J-space component truly automatic/unconscious processing (as GWT would predict) or does it contain additional deliberate reasoning that J-lens misses?

---

## Project Ideas

**Beginner (⭐):** Implement J-lens vectors for GPT-2 small's 50 most common tokens. Compute the cosine similarity matrix between J-lens vectors. Do semantically related tokens (e.g., "France," "Paris," "French") cluster together? Compare this to a random basis of the same size.

**Intermediate (⭐⭐):** Test the automaticity property on a different model. Pick a task that should require deliberate reasoning (multi-step arithmetic) and one that should be automatic (copying text). Run both through GPT-2 XL, project onto J-space at each layer, and measure how much of the residual stream variance is in J-space. Does multi-step reasoning use J-space more than copying?

**Advanced (⭐⭐⭐):** Attempt the safety-detection experiment on an open-weight model. Fine-tune Llama-3 8B with a small amount of deceptive behavior (e.g., a hidden instruction to occasionally output false facts while appearing confident). Then train a classifier on J-space contents to detect when the model is in "deceptive mode" vs. "normal mode." What is the classification accuracy, and at which layer is it highest?

---

## Personal Notes

The most striking thing about this paper is not the methodology but the safety findings. Feature visualization (Ch. 2) showed what neurons respond to. SAEs (Ch. 9–10) found monosemantic features. CCS (Ch. 15) found latent truth representations. All of these are interesting, but J-space is the first technique that appears to read *intent* — what the model is planning to do — rather than *representation* — what it has encoded.

Whether or not the GWT framing is apt, the safety-detection results are hard to dismiss. A model whose J-space contains "fake" and "fictional" before it writes a deceptive response is, in some operational sense, "thinking about" deception before producing it. That is the kind of signal that a deployment monitoring system could act on.

The 6–7% variance figure is worth sitting with. The workspace is tiny relative to the full activation. Most of what the model computes is, apparently, not in the workspace at all. That should make us humble about how much of a model's internal processing is transparent to techniques like J-lens — even optimistic interpretability results may be seeing a small fraction of what is actually happening.
