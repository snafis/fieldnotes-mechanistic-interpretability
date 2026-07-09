# Themes: Four Cross-Cutting Ideas in Mechanistic Interpretability

Rather than reading these papers as isolated contributions, it helps to see them through the lens of four themes that cross all of them.

---

## Theme 1: From Visualization to Explanation

**The arc**: Feature visualization (Ch. 2, 3) → Circuits (Ch. 5, 6) → Sparse Autoencoders (Ch. 9, 10) → Attribution Graphs (Ch. 13)

**The question that drives this theme**: Is seeing the same as understanding?

Feature visualization makes neurons visible. You can look at a neuron's preferred input and form an intuition about what it detects. But this is not explanation. You don't know how the neuron computes its response; you don't know what role it plays in the network's computation; you don't know whether your interpretation is correct.

Circuits (Ch. 5) pushed toward explanation: a complete circuit analysis gives you a precise account of the algorithm — not just "this neuron detects curves" but "this neuron fires when its inputs include oriented edge detectors in these positions with these polarities." The explanation is mechanistic: it specifies the computation.

But circuits analysis as practiced in Ch. 5 is hand-crafted, non-scalable, and restricted to small models. SAEs (Ch. 9–11) are the automated version: they don't give you the circuit, but they give you the features — the vocabulary the circuit operates in. Attribution graphs (Ch. 13) then connect the features into a circuit for specific prompts.

**The unresolved tension**: At each step toward explanation, we've gained precision but lost generality. Feature visualization covers all neurons in all models. Circuits cover a handful of neurons, manually analyzed. Attribution graphs cover a specific prompt, for ~25% of cases. The most complete explanation requires the most work and applies to the narrowest slice.

> **The central question for this theme**: Is there a tractable path to general, automated circuit-level explanation of large models? Or do we have to accept that explanation will always be local and expensive?

---

## Theme 2: Polysemanticity — Discovery, Theory, and Response

**The arc**: Observation (Ch. 2, 4) → Theory (Ch. 8) → Response (Ch. 9, 10, 11) → Residual puzzles

**The question that drives this theme**: Why do neurons represent multiple concepts, and can we fix it?

**The observation** (Ch. 2, 4). Feature visualization showed that neurons detect interpretable features. The Microscope showed that most neurons are polysemantic. This was observed in 2017–2021 without explanation.

**The theory** (Ch. 8). Toy Models of Superposition provided the explanation: a network with more features than neurons will encode multiple features per neuron using nearly-orthogonal directions in activation space. Polysemanticity is optimal. It's not a training failure; it's efficient compression.

The theory makes specific predictions:
- More features than neurons → more polysemanticity
- Sparser features → more superposition tolerable
- More important features → allocated dedicated dimensions first

All three are confirmed in toy model experiments.

**The response** (Ch. 9–11). If features are directions in activation space, sparse dictionary learning should recover them. SAEs do recover them — first in a one-layer model (Ch. 9), then at production scale (Ch. 11). 82% of recovered features are monosemantic.

**The residual puzzles**:

1. *Feature splitting*: As you make the SAE bigger, features split into more specific sub-features. There's no natural level of granularity. When does splitting stop?

2. *The 35% gap*: SAEs explain 65% of activation variance. What's in the other 35%? Is it noise, or are there features the SAE can't capture?

3. *Nonlinear features*: The theory and the SAE both assume features are linear (directions in a vector space). What if some features are nonlinear? The method might systematically miss a class of representations.

4. *Cross-layer features*: SAEs are trained on a single layer at a time. But some features might span multiple layers — representations that build gradually rather than being localized at one depth. The current methodology can't capture these.

> **The central question for this theme**: Is the feature picture complete? Are there forms of representation that superposition theory and SAEs systematically miss? Or is the linear feature story correct and the residual puzzles have linear solutions?

---

## Theme 3: Internal Representations — What Models "Know" vs. What They Say

**The arc**: Neural representations (Ch. 2–7) → Latent beliefs (Ch. 15) → Metacognitive gap (Ch. 13)

**The question that drives this theme**: Is there a gap between what a model represents internally and what it outputs?

Feature visualization reveals what models have *learned* — the concepts they've built representations for. But it says nothing about the relationship between internal representation and output. A model that has learned a "lie" feature doesn't thereby lie.

The latent knowledge question (Ch. 15) reframes this: does the model have internal representations of truth that are distinct from what it says? Burns et al. find evidence that it does: contrast-consistent probes recover truth-tracking representations that predict ground-truth answers better than the model's outputs do.

The metacognitive gap (Ch. 13) is an empirical instance of this: the model's stated reason for its computation ("I used carry addition") is wrong. The internal computation (lookup tables) doesn't match the stated computation. The model has access to the output of the computation but not to the algorithm that produced it.

Together, these suggest a general picture:
- Models represent concepts, including concepts about truth, falsehood, and their own reasoning
- The relationship between internal representation and output is mediated by training — models learn to output things that are rewarded, not necessarily things that reflect their internal state
- This gap is exploitable for safety: monitoring the internal state directly (via probes or attribution graphs) might reveal things the model would not say

**Three sub-questions**:

1. *Is the gap consistent?* How often do models "know" things they don't say? How large is the gap under RLHF fine-tuning?

2. *Is the gap manipulable?* Could a model learn to produce misleading activation patterns — to hide its internal state from probes as well as from output monitoring?

3. *Is the gap alignment-relevant?* The deceptive alignment scenario requires a model that has latent goals distinct from its stated goals. Latent knowledge probes are a first step toward detecting this. But latent "knowledge of truth" is different from latent "goal to deceive."

> **The central question for this theme**: How large and consistent is the gap between internal representation and output? And can mechanistic interpretability tools bridge it reliably enough to be useful for alignment?

---

## Theme 4: Scaling — Does Interpretation Scale with the Model?

**The arc**: Vision models (Ch. 2–7) → Small transformers (Ch. 8–9, 14) → GPT-2 (Ch. 6, 12) → Claude 3 (Ch. 11, 13) → Future frontier models

**The question that drives this theme**: Do interpretation methods work on the models that matter?

Every technique in the handbook was developed on small models and then tested on larger ones. The record is mixed:

**What scales**:
- Feature visualization (qualitatively): large models have more interesting, more abstract features than small ones
- SAEs: the method works at production scale (Ch. 11), though with caveats (35% unexplained variance)
- Automated explanation scoring (Ch. 12): applicable to any model with accessible activations
- Latent knowledge probing (Ch. 15): tested across multiple model scales

**What doesn't scale (yet)**:
- Manual circuit analysis (Ch. 5, 6): infeasible for large models
- Full mechanistic explanation: no large model has been completely reverse-engineered
- Attribution graphs (Ch. 13): works for ~25% of prompts in Claude 3.5 Haiku; untested at larger scale

**The fundamental tension**. The methods that scale best are also the least explanatory. SAEs tell you what features exist but not how they compose. Automated explanation scoring tells you whether a description is predictive but not whether it's mechanistically correct. The methods that give you the deepest understanding — manual circuit analysis, attribution graphs — are the least scalable.

**A conjecture about the future**. The field may need to develop a *hierarchy of interpretation* — where the deepest analysis is reserved for specific behaviors of interest (safety-critical behaviors, unexpected capabilities) and shallow-but-scalable analysis is used for broad coverage. This would require:
- Automated tools for identifying which computations are worth analyzing deeply
- Methods for zooming in from feature-level understanding to circuit-level understanding for a targeted slice
- Computational infrastructure for running expensive interpretability analyses at scale

**What history suggests**. Each new method has faced the same scaling challenge and eventually solved it:
- Feature visualization scaled from a single neuron to whole-model atlases
- Circuit analysis is scaling from manual to semi-automated (attribution graphs)
- The SAE program scaled from one-layer toy models to production models in two years

The trajectory suggests that attribution-graph-like methods will eventually scale to full models, but probably not without significant algorithmic advances.

> **The central question for this theme**: At what scale does mechanistic interpretability become practically useful for AI safety decisions? Can any current method provide safety-relevant information about a model with 100B+ parameters, or do we need fundamentally new approaches?
