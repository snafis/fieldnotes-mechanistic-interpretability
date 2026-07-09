# Comparison Tables

Quick reference across all papers covered in the handbook.

---

## Master comparison

| Chapter | Paper | Model | Technique | Main contribution | Biggest limitation |
|---------|-------|-------|-----------|------------------|-------------------|
| 2 | Feature Visualization (Olah et al., 2017) | InceptionV1 | Gradient ascent + regularization | Showed individual neurons detect interpretable features | Doesn't explain computation; adversarial inputs look unnatural |
| 3 | Activation Maximization (Simonyan et al., 2014; DeepDream, 2015) | AlexNet / InceptionV1 | Gradient ascent on input | Pioneered visual inspection of learned representations | Visualizations are highly sensitive to regularization choices; don't reflect natural inputs |
| 4 | OpenAI Microscope (2021) | InceptionV1, CLIP, others | Feature visualization at scale | Systematic catalog of what neurons in standard vision models detect | Descriptive, not causal; polysemanticity apparent but unnamed |
| 5 | Zoom In: Circuits (Olah et al., 2020) | InceptionV1 | Manual circuit tracing | Named the circuits paradigm; showed three universality claims | Manually labor-intensive; does not scale |
| 6 | Circuits Thread (2020–2022) | InceptionV1, GPT-2 | Circuit analysis | Extended circuits to transformers (induction heads); mathematical framework | Still manually identified; unclear which circuits are fundamental |
| 7 | Activation Atlases (Carter et al., 2019) | InceptionV1 | UMAP + activation patching | Global map of concept space at each layer | Shows topology, not computation; doesn't explain mechanism |
| 8 | Toy Models of Superposition (Elhage et al., 2022) | Synthetic MLP | Theoretical analysis | Mathematical explanation of why polysemanticity arises | Synthetic only; doesn't tell us how to undo superposition in real models |
| 9 | Towards Monosemanticity (Bricken et al., 2023) | 1-layer transformer (512 neurons) | Sparse autoencoder (dictionary learning) | First practical decomposition of polysemantic neurons into monosemantic features | Single layer only; evaluation of feature quality is informal |
| 10 | Sparse Autoencoders (synthesis) | Various | SAE architecture variants | Consolidates the SAE methodology; covers evaluation metrics and failure modes | No single gold standard for feature quality; feature splitting/merging instability |
| 11 | Scaling Monosemanticity (Templeton et al., 2024) | Claude 3 Sonnet | SAE at 1M–34M features | First production-scale feature extraction; 82% monosemantic; causal steering | Middle layer only; 35% unexplained variance; features exist but circuits don't |
| 12 | Language Models Can Explain Neurons (Bills et al., 2023) | GPT-2 (explained by GPT-4) | Automated explanation scoring | Quantitative metric for feature interpretability; scales to full model | GPT-4 descriptions are plausible but may be confabulated; explanation score ≠ causal role |
| 13 | Attribution Graphs / Biology of LLM (Lindsey et al., 2025) | Claude 3.5 Haiku | Cross-layer transcoders | Causal multi-step computation traces; reveals metacognitive gap | Works on ~25% of prompts; computational cost high; interpretations require manual validation |
| 14 | Progress Measures for Grokking (Nanda et al., 2023) | Small transformer | Circuit analysis + probes | Full mechanistic account of a training phenomenon; mech interp as predictive science | Restricted to very small models performing well-defined tasks |
| 15 | Discovering Latent Knowledge (Burns et al., 2022) | GPT-family | Contrast-consistent search | Extracts latent beliefs independent of output behavior; alignment-relevant | CCS assumptions may not hold; probes may detect surface patterns, not genuine beliefs |
| 16 | A Global Workspace in Language Models (Gurnee, 2026) | Claude 3 / GPT-2 | Jacobian lens (J-lens); J-space projection | Identifies latent reasoning concepts before verbalization; detects hidden intent (deception, data fabrication) in J-space before output | Only captures single-token concepts; J-space is ~6–7% of activation variance; entry mechanism unknown; findings from Claude only |

---

## By technique

| Technique | Papers that use it | What it finds | Key limitation |
|-----------|-------------------|---------------|----------------|
| Gradient ascent on input | 2, 3 | Which input maximizes neuron activation | Finds adversarial input, not natural prototype |
| UMAP / dimensionality reduction | 7 | Topology of activation space | Descriptive, not causal |
| Circuit tracing (manual) | 5, 6, 14 | Algorithms implemented by groups of neurons | Does not scale |
| Sparse autoencoder | 9, 10, 11 | Monosemantic features underlying polysemantic neurons | Reconstruction quality vs. interpretability tradeoff |
| Feature steering (clamping) | 11 | Causal role of a feature in model behavior | Effects may be off-distribution; interventions may corrupt representations |
| Automated explanation scoring | 12 | Whether a natural-language description predicts neuron activation | Description generation and scoring may both have blind spots |
| Attribution / cross-layer transcoders | 13 | Multi-step computation chains | Works on minority of prompts; expensive |
| Probing classifiers | 14, 15 | Whether a representation encodes a specific concept | Probe success ≠ concept causally represented; linear probes only |

---

## By model family

| Model family | Chapters covering it |
|---|---|
| Vision (InceptionV1, AlexNet) | 2, 3, 4, 5, 6, 7 |
| Small synthetic MLP | 8 |
| 1-layer transformer | 9 |
| GPT-2 | 6, 12 |
| Small transformer (modular arithmetic) | 14 |
| GPT-family (larger) | 15 |
| Claude 3 Sonnet | 11 |
| Claude 3.5 Haiku | 13 |

---

## By primary research question

| Research question | Most relevant chapters |
|---|---|
| What does this neuron detect? | 2, 3, 4 |
| How do neurons compose into algorithms? | 5, 6 |
| What is the global structure of a model's representations? | 7 |
| Why are neurons polysemantic? | 8 |
| How can we recover monosemantic features? | 9, 10 |
| Do interpretability methods scale to large models? | 11, 12 |
| Can we trace multi-step computation? | 13 |
| Can mechanistic interpretability explain training dynamics? | 14 |
| Can mechanistic interpretability reveal latent beliefs? | 15 |

---

## Relationship map

The arrows below represent direct intellectual dependencies — cases where a paper was written explicitly to address a limitation of an earlier one.

```
Feature Visualization (Ch. 2)
  ↓ neurons are polysemantic
Toy Models of Superposition (Ch. 8)
  ↓ superposition explains polysemanticity; SAEs can undo it
Towards Monosemanticity (Ch. 9)
  ↓ works in toy model; does it scale?
Scaling Monosemanticity (Ch. 11)
  ↓ features found; but how do they compose?
Attribution Graphs (Ch. 13)

Zoom In: Circuits (Ch. 5)
  ↓ can circuits be found in LLMs?
Circuits Thread: Induction Heads (Ch. 6)
  ↓ circuits in LLMs are real; but what algorithms do they implement?
Progress Measures for Grokking (Ch. 14)

Activation Atlases (Ch. 7)
  ↓ topology of concept space; but what about computation?
Attribution Graphs (Ch. 13)

Language Models Explain Neurons (Ch. 12)
  ↓ descriptions plausible but are they faithful?
Discovering Latent Knowledge (Ch. 15)  [connects via: output may not reflect beliefs]

Discovering Latent Knowledge (Ch. 15)
  ↓ latent beliefs detectable; what about latent reasoning?
Global Workspace / J-Lens (Ch. 16)  [extends: from probing beliefs to probing in-progress deliberation]

Scaling Monosemanticity (Ch. 11)  [attribution > activation]
  ↓ which features are causally active, not just present?
Global Workspace / J-Lens (Ch. 16)  [J-space = gradient-based causal influence; no SAE training needed]
```
