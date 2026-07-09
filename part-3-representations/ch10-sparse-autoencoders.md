# Chapter 10 — Sparse Autoencoders: Architecture, Evaluation, and Failure Modes

*This chapter synthesizes the SAE literature that emerged between Towards Monosemanticity (2023) and Scaling Monosemanticity (2024). Rather than reviewing a single paper, it consolidates the technical details needed to understand and evaluate the SAE approach.*

---

## Motivation

Ch. 9 introduced sparse autoencoders as a method for recovering monosemantic features from polysemantic models. But a single paper could only answer one question — does the method work at all? — and left many others open: What is the right SAE architecture? How do you choose the sparsity penalty? What evaluation metrics actually measure interpretability? What are the failure modes?

This chapter answers those questions by surveying the SAE literature of 2023–2024 before the production-scale results of Ch. 11.

Key papers synthesized here:
- Cunningham, H., et al. "Sparse Autoencoders Find Highly Interpretable Features in Language Models." *arXiv*, 2023.
- Wright, B. and Sharkey, L. "Addressing Feature Suppression in SAEs." *arXiv*, 2024.
- Conerly, T., et al. "SAE Training and Evaluation." *Anthropic Transformer Circuits Thread*, 2024.
- Gao, L., et al. "Scaling and evaluating sparse autoencoders." *OpenAI*, 2024.

---

## The SAE Architecture

The standard sparse autoencoder (as established in Ch. 9) has three components:

**Encoder**:
$$f(x) = \text{ReLU}(W_{\text{enc}} x + b_{\text{enc}})$$

Maps from the model's activation space ($d_{\text{model}}$ dimensions) to the feature space ($d_{\text{dict}}$ dimensions, where $d_{\text{dict}} \gg d_{\text{model}}$).

**Decoder**:
$$\hat{x} = W_{\text{dec}} f(x) + b_{\text{dec}}$$

Maps back from feature space to activation space. Each column of $W_{\text{dec}}$ is a "feature direction" — the direction in activation space that the feature is encoded in.

**Loss**:
$$\mathcal{L}(x) = \|x - \hat{x}\|_2^2 + \lambda \|f(x)\|_1$$

The first term is reconstruction loss; the second is the sparsity penalty. $\lambda$ trades off reconstruction quality against sparsity.

**Normalization convention**: Decoder columns are normalized to unit norm, so each feature direction is a unit vector. The encoder is not normalized — it can have scale factors that affect the threshold at which the ReLU fires.

---

## Architecture Variants

### Standard SAE (the original)

The architecture above. Primary failure mode: "feature suppression" — when the L1 penalty is high, the model learns to underestimate feature magnitudes to reduce the penalty, even at the cost of reconstruction quality.

### TopK SAE

Instead of an L1 penalty, enforce that exactly $k$ features are active per token. Replace:
$$f(x) = \text{ReLU}(W_{\text{enc}} x + b_{\text{enc}})$$
with:
$$f(x) = \text{TopK}(W_{\text{enc}} x + b_{\text{enc}})$$

where TopK zeros out all but the $k$ largest values. This eliminates the L1 penalty and the sparsity-reconstruction tradeoff — the sparsity is fixed by $k$. Gao et al. (OpenAI) find this consistently outperforms L1 in terms of the interpretability-reconstruction tradeoff.

### Jumprelu SAE

Replaces the continuous ReLU with a "jump" activation: if the pre-activation is below a threshold $\theta$, the feature is exactly zero; if above, it activates normally. This produces *binary* feature activations rather than continuous ones, which can improve interpretability (features are either on or off).

### Gated SAE

Separates the "is this feature active?" decision from the "how active is it?" computation. Two separate linear transformations: one for the gate (binary activation decision) and one for the magnitude. This addresses some failure modes of the standard SAE at the cost of doubled parameters.

---

## What to Place SAEs On

The original paper placed SAEs on MLP activations. The literature has explored placing them on:

- **MLP activations** (post-nonlinearity): what the MLP layer has computed
- **Residual stream**: the cumulative representation at each layer position  
- **Attention output**: what the attention mechanism has computed (the sum of head outputs)
- **Individual attention heads**: what a single head outputs

Each placement answers a different question. Residual stream SAEs give a "global" view of what the model represents at each layer. Attention SAEs reveal what specific computation heads are performing. The Anthropic scaling work (Ch. 11) uses residual stream at the middle layer.

---

## Evaluation Metrics

The core tension: SAEs can be evaluated on reconstruction quality OR on interpretability. These are correlated but not identical, and optimizing one doesn't guarantee the other.

### Reconstruction quality metrics

**L2 loss**: $\|x - \hat{x}\|_2^2$. Measures how well the SAE approximates the original activations. Lower is better.

**Variance explained** (R²): The fraction of variance in the original activations explained by the SAE reconstruction. Scaling Monosemanticity (Ch. 11) reports ≥65% at their chosen sparsity levels.

**Loss recovered**: Train a model, compute its loss with the original activations, then with the SAE reconstruction. The fraction of the original model's loss recovered by the SAE-reconstructed version measures whether the SAE preserves the *computationally relevant* information. This is more sensitive than raw L2 loss.

### Interpretability metrics

**Explanation score** (from Ch. 12's method): For each feature, generate a natural-language description using an LLM, then test whether the description predicts feature activation on held-out examples. Higher scores = more interpretable.

**Human rater agreement**: Show two raters the same feature's activating examples and ask them to describe the feature independently. Measure agreement. High inter-rater agreement = more interpretable.

**Feature auto-interpretability score**: An automated version. Sample random activating examples, ask an LLM to predict whether new examples will activate the feature, measure accuracy. Published as a metric by Cunningham et al. and used in the Anthropic scaling work.

### Dataset-level coverage metrics

**Feature alive count**: How many features have non-negligible activation on at least $k$ tokens in the evaluation dataset? Dead features (never activated) waste capacity.

**Concept coverage**: Is the SAE capable of encoding the concepts you care about? Test by choosing a set of target concepts and asking whether any SAE feature reliably activates on that concept.

---

## Failure Modes

### 1. Feature suppression

The L1 penalty penalizes feature activation. This incentivizes the model to underestimate feature magnitudes — activating the feature at a lower level than would be optimal for reconstruction. The result: features that *should* be active are suppressed, and the model compensates by activating many weak features instead of a few strong ones.

**Fix**: TopK or JumpReLU activations, which don't penalize feature magnitude once a feature is active.

### 2. Feature splitting

As SAE size ($d_{\text{dict}}$) increases, broad features split into multiple more specific features. A "the in math" feature becomes "the in ML", "the in complex analysis", and "the in topology." This is partly good (features become more specific) and partly bad (hard to choose the right SAE size; the feature vocabulary changes with scale).

**Scaling Monosemanticity (Ch. 11) reports this directly**: at 1M features, broad; at 4M, splits; at 34M, highly specific. There's no principled way to choose the "right" level of granularity.

### 3. Feature merging

The opposite problem: two semantically distinct concepts that often co-occur get merged into one feature. A "code and technical content" feature combines programming concepts with unrelated technical text.

### 4. Dead features

Features that were initialized but never learned to activate. Wasted capacity. Common at high sparsity (high $\lambda$) or when $d_{\text{dict}}$ is very large.

**Fix**: Periodic resampling — identify dead features and reinitialize them as small perturbations of the features that are currently underperforming. This is the "ghost gradient" technique used in the Anthropic work.

### 5. Reconstruction-interpretability gap

A feature can have high reconstruction utility (it substantially reduces the L2 loss) without being interpretable (no human can describe what concept it represents). This can happen when the feature captures statistical regularities that don't correspond to human concepts.

---

## What SAEs Are and Aren't

**SAEs are a measurement apparatus**. They reveal the features that are stored in a model's activations, but they don't change the model. The features were always there — the SAE is a lens for seeing them.

**The features are relative to the measurement**. Two SAEs trained on the same model with different $d_{\text{dict}}$ or different $\lambda$ will find different features. There is no "true" set of features independent of the measurement — or if there is, we don't know how to find it.

**SAEs don't explain circuits**. Knowing the features doesn't tell you how they compose. Ch. 11 finds 34M features in Claude 3 Sonnet; it doesn't find the circuits that connect them. That gap is bridged (partially, for specific prompts) only in Ch. 13.

---

## Connection to Previous Work

This chapter bridges Ch. 9 (the proof of concept) and Ch. 11 (the production-scale application). The technical choices made here — SAE architecture, evaluation metrics, hyperparameter selection — determine the quality of the features extracted in Ch. 11.

---

## Lasting Impact

The SAE methodology, as consolidated here, is now the dominant approach in mechanistic interpretability. The choice of architecture (TopK vs L1), the evaluation metrics (explanation score, loss recovered), and the known failure modes (feature suppression, splitting, merging) are standard knowledge in the field.

> **Research Opportunity**: The "right" level of feature granularity — how specific should features be? — is not principled. Features split as SAE size increases, with no clear stopping point. A principled theory of feature granularity — one that makes predictions about when a feature should be one concept vs. two — would substantially improve the interpretability of SAE outputs.

---

## Open Research Questions

1. **Is there a canonical set of features?** If you train ten SAEs on the same model with different seeds, you get ten different sets of features. How similar are they? Is there a stable "core vocabulary" of features that appears reliably?

2. **How do features change across layers?** A word's representation changes as it passes through the layers of a transformer. Do the same features persist across layers, or do they transform? Tracking features across layers is an open technical problem.

3. **Can SAEs be trained more efficiently?** Current SAE training requires substantial compute (comparable to training the original model). Techniques like distillation or initialization from earlier SAEs might reduce this.

4. **Do SAEs capture all computationally relevant information?** Loss recovered is at most ~65–80% in published work. The remaining 20–35% might be noise, might be irrelevant to the model's outputs, or might contain important information that the SAE misses.

> **Open Thread**: SAEs assume features are linear (each feature is a linear direction in activation space). But there's no theoretical reason why all features should be linear. Some computations might require quadratic interactions (e.g., "word A and word B appearing together") that a linear SAE can't represent. If nonlinear features are common, the entire SAE program needs to be substantially revised.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Compare the standard L1 SAE and the TopK SAE on a small model. Train both with the same compute budget on the same activations. Measure: (a) loss recovered, (b) number of dead features, and (c) explanation score on a random sample of 50 features. Which architecture performs better on each metric?  
**Expected time**: 3–5 days  
**Skills**: Python, PyTorch, SAELens

### Intermediate ⭐⭐⭐☆☆
Investigate feature splitting: train SAEs with $d_{\text{dict}}$ = 256, 512, 1024, 2048, 4096 on the same model. For each size, identify the "financial content" feature cluster (tokens related to money, markets, economics). How does the cluster split as size increases? At what granularity does splitting stop being semantically informative?  
**Expected time**: 2–4 weeks  
**Skills**: Python, PyTorch, SAELens, semantic clustering

### Advanced ⭐⭐⭐⭐☆
Implement feature tracking across layers: train SAEs on each layer of a small transformer. For each feature in layer $l$, find the most similar feature in layer $l+1$ (by cosine similarity of decoder directions in the residual stream basis). Build a "feature evolution" graph and identify: (a) features that are stable across layers, (b) features that merge/split at specific layers, (c) features that appear late or die early. Relate the layer of appearance/death to the model's behavior on specific tasks.  
**Expected time**: 6–12 weeks  
**Skills**: Python, TransformerLens, SAELens, graph analysis

---

## Personal Notes

*[Space for your own observations and questions.]*
