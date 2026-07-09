# Chapter 11 — Mapping the Mind of a Large Language Model (2024)

## Citation

Templeton, A., Conerly, T., Marcus, J., Lindsey, J., Bricken, T., Chen, B., Pearce, A., Citro, C., Persic, I., McDougall, C., et al. "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet." *Anthropic Transformer Circuits Thread*, 2024.  
[https://transformer-circuits.pub/2024/scaling-monosemanticity/](https://transformer-circuits.pub/2024/scaling-monosemanticity/)

---

## Central Question

Do sparse autoencoders scale to production-size language models? And if so, do the extracted features remain interpretable, and are they causally relevant to the model's behavior?

---

## Motivation

Towards Monosemanticity (Ch. 9) proved the concept: SAEs can extract monosemantic features from a one-layer transformer. But a one-layer model with 512 neurons is trivial compared to Claude 3 Sonnet, which has dozens of layers and billions of parameters. The question of scale was entirely open.

The skeptical position was reasonable: maybe SAEs work because the toy model is so simple that each concept gets a single, identifiable feature direction. In a large model with deeply superposed representations, the structure might be too complex for SAEs to decompose.

This paper answered the scale question.

---

## Core Idea

> **Big Idea**: Sparse autoencoders, when scaled to 1M–34M features and trained on the activations of a production-scale language model (Claude 3 Sonnet), extract features that are: (a) mostly monosemantic (82% have low neuron correlation), (b) semantically rich (the neighborhoods of features in decoder space mirror semantic neighborhoods), and (c) causally relevant (steering a feature produces the predicted behavioral change). The SAE program works at scale.

---

## Method

**Model**. Claude 3 Sonnet — a large production language model with tens of billions of parameters, trained by Anthropic on a diverse web corpus plus RLHF fine-tuning.

**SAE placement**. Trained on the residual stream activations at the *middle layer* of Claude 3 Sonnet. The middle layer was chosen because: (a) it balances concrete and abstract representations, (b) it's computationally tractable, and (c) it's where many interpretable features appear to live.

**SAE sizes**. Three SAEs were trained:
- 1M features (1,048,576 feature directions)
- 4M features
- 34M features (33,554,432 feature directions)

**Scaling law analysis**. Before training, the paper derives scaling laws for SAEs: loss as a function of compute follows a power law, and the optimal number of features scales faster than the optimal number of training steps. This allows principled selection of SAE size given a compute budget.

**Evaluation framework**. Features are evaluated on:
- *Reconstruction quality*: variance explained (≥65% at chosen sparsity)
- *Monosemanticity*: maximum correlation with any individual neuron (82% have max correlation ≤0.3)
- *Interpretability*: automated explanation scoring and human evaluation
- *Causal relevance*: feature steering experiments

---

## Key Findings

### Features are monosemantic at scale

82% of SAE features have maximum correlation ≤0.3 with any individual neuron — they aren't just a relabeling of neurons. They capture concepts that are not localized in any single neuron.

The features are multilingual (a concept feature activates for that concept in any language) and abstract (a "deception" feature activates on deceptive content regardless of domain or style).

### Neighborhood structure mirrors semantic structure

Neighboring features in the decoder space (by cosine similarity) represent neighboring concepts. A feature for "Golden Gate Bridge" has close neighbors: "Alcatraz," "Presidio," "Solano County," "San Francisco Bay Area." Further neighbors are "tourist attractions broadly," then "suspension bridges," then "large infrastructure."

This is the activation atlas observation (Ch. 7) applied at feature level: semantic space has a geography, and SAE features live in it.

### Feature splitting scales predictably

At 1M features: broad concepts (one feature for "the in mathematical writing")  
At 4M features: splitting begins ("the in ML," "the in complex analysis")  
At 34M features: highly specific ("the in transformer papers vs. in group theory papers")

The splitting is continuous — there's no natural granularity at which to stop.

### Feature coverage scales with data frequency

Concepts that appear more frequently in the training data are more reliably extracted. The "threshold frequency" — the training data frequency below which a concept typically does not have its own feature — scales approximately as 1/(number of alive features). This is a quantitative, testable prediction.

### Safety-relevant features are causally active

The paper identifies features for:
- **Unsafe code and backdoors**: activates on buffer overflows, SQL injection, hidden API calls
- **Deception and lying**: activates on statements known to be false, misdirection, concealment
- **Power-seeking and treacherous turns**: activates on plans to accumulate resources or override human decisions
- **Sycophancy**: activates when the model is outputting excessive agreement
- **Dangerous content**: activates on bioweapon references, criminal instructions

*These features are not just detected — they are causally relevant:* Clamping a feature to 10× its natural maximum causes the model to behave as if the feature were strongly active. The unsafe code feature causes buffer overflow generation. The bias feature causes hateful outputs (which the model then self-criticizes).

The causal test is the key advance over previous work — it rules out the possibility that the features are post-hoc labels attached to existing behavior rather than the causes of that behavior.

### Attribution outperforms activation for finding causal features

The "capital of the state containing Dallas" example: the top features by raw activation are common, high-frequency features (article tokens, determiners). The top features by *attribution* (approximate causal effect on the output) are "Kobe Bryant," "LA Lakers," "California" — exactly the intermediate steps in the two-hop reasoning chain (Dallas → Texas → Austin).

This is a crucial result for interpretability methodology: to understand what's happening in a computation, you need attribution, not activation.

---

## Limitations

- **Middle layer only**: Many computations happen in other layers. The features found at layer $k$ may not reflect what the model computed in layers 1 through $k-1$.
- **65% explained variance**: 35% of the activation variance is not reconstructed. Whether this 35% is noise or important information is unknown.
- **Features without circuits**: Finding features doesn't explain how they compose. The model has 34M features at this scale, but no circuit-level explanation of how they connect.
- **Caution on safety features**: The existence of deception or power-seeking features does not mean the model is deceptive or power-seeking. Features encode concepts the model has learned about, not behaviors it plans to execute.

---

## Criticisms

**Circuit completeness**. The paper finds features but not circuits. A feature for "deception" tells you the model has learned a representation of deception; it doesn't tell you whether that representation is used in planning deceptive actions.

**Steering is interventional, not surgical**. Clamping a feature to 10× its natural level is a large perturbation that may produce off-distribution behavior. The model's response to being pushed into an extreme state may not reflect its natural behavior when the feature activates weakly.

**The 35% gap is unexplained**. A SAE that explains 65% of variance is leaving 35% unexplained. If that 35% is noise, the SAE is essentially complete. If it contains important computations, the SAE is missing something critical.

---

## Connection to Previous Work

This chapter is the direct successor to Ch. 9 (Towards Monosemanticity) — it applies the same method at 1000× the scale. It also builds on Ch. 10's technical improvements (TopK activation, loss recovered metric, ghost gradient resampling). The "attribution > activation" finding connects to the circuits program (Ch. 5, 6): attribution is the tool that links features to circuits.

---

## Lasting Impact

Scaling Monosemanticity is the most cited paper in modern mechanistic interpretability. Its impact is threefold:

1. **It proved scale**: SAEs work on production models, not just toy models. This validated the entire SAE program as a realistic path toward understanding large AI systems.

2. **It found safety features**: The discovery that features for deception, power-seeking, and sycophancy exist and are causally active connected mechanistic interpretability to the AI safety agenda in a concrete way.

3. **It set the agenda**: The feature-to-circuit gap (we have features but not circuits) immediately defined the next research target. Ch. 13 (Attribution Graphs) is the direct attempt to close that gap.

> **Historical Note**: The "Golden Gate Claude" experiment — where steering the "Golden Gate Bridge" feature to maximum caused Claude to declare itself the Golden Gate Bridge in every sentence — went viral. It was the first time a mechanistic interpretability finding produced a memorable, publicly shareable demonstration of internal model manipulation. This had outsized impact on public understanding of what interpretability research is doing and why it matters.

---

## Open Research Questions

1. **What fills the 35% variance gap?** Is it noise, or is there a class of features the current SAE architecture cannot capture?

2. **Do safety features predict safety incidents?** The paper shows that deception features exist and are causally relevant. The next question is whether monitoring these features at inference time could provide advance warning of unsafe behavior.

3. **How do safety features relate to RLHF training?** Did the deception feature exist before RLHF (pretraining) or did it emerge from the alignment fine-tuning? This matters for understanding whether safety training creates new features or modulates existing ones.

4. **Can features be used for targeted training interventions?** If you can identify which features drive a behavior you don't want, can you suppress those features specifically during fine-tuning, rather than using broad RLHF signals?

> **Open Thread**: The paper identifies features for power-seeking, deception, and treacherous turns. But the mere existence of these features doesn't tell us whether the model would use them in deployment. A model might have a "deception" feature that represents knowledge about deception (what it is, when it occurs) without ever using that feature to plan deceptive actions. The gap between "having the concept" and "using the concept" is exactly what alignment theory worries about — and interpretability hasn't closed it yet.

---

## Project Ideas

### Beginner ⭐⭐⭐☆☆
Using published SAE weights from the Anthropic or Eleuther releases, find the features that activate most strongly on three safety-relevant categories: (a) manipulation/deception, (b) dangerous code, (c) political persuasion. For each category, identify the top 5 features by activation strength and write a one-sentence description of each. Do the features match the expected concept?  
**Expected time**: 2–4 days  
**Skills**: Python, SAELens or Anthropic feature dashboard

### Intermediate ⭐⭐⭐☆☆
Reproduce the attribution vs. activation comparison from the Dallas → Austin example. Using TransformerLens and a public SAE, find a two-hop reasoning task (e.g., "The stadium where [NBA team] plays is in ___"). Identify the top features by (a) raw activation and (b) attribution (path patching or gradient × activation). Does attribution consistently recover the intermediate step (the city → state hop)?  
**Expected time**: 2–3 weeks  
**Skills**: Python, TransformerLens, SAELens, activation patching

### Advanced ⭐⭐⭐⭐☆
Replicate the feature steering experiments on an open-weight model with a publicly available SAE. Select 10 features with clear semantic content (verified by inspection). For each feature, clamp it to 5× its maximum natural activation and measure: (a) the model's text output, (b) the activation of semantically related features, (c) the model's performance on tasks that should be affected by the concept. Quantify how specific vs. diffuse the causal effect of each feature is.  
**Expected time**: 4–8 weeks  
**Skills**: Python, PyTorch, SAELens, intervention experiments

---

## Personal Notes

*[Space for your own observations and questions.]*
