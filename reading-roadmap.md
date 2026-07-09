# Reading Roadmap

This roadmap shows the papers in roughly the order you should encounter them, with the key transition between each one.

---

## The central line

```
Feature Visualization (2017)
    ↓  "Visualizing neurons is nice, but neurons don't correspond to clean concepts"
Zoom In: An Introduction to Circuits (2020)
    ↓  "Circuits are real, but circuits across what? We need global maps"
Activation Atlases (2019)
    ↓  "Atlases show the concept space, but don't explain the computation"
Toy Models of Superposition (2022)
    ↓  "We now know WHY neurons are polysemantic — but can we fix it?"
Towards Monosemanticity (2023)
    ↓  "SAEs recover monosemantic features — but only in a 1-layer model"
Scaling Monosemanticity (2024)
    ↓  "SAEs work at production scale — but we still can't trace computation"
Attribution Graphs (2025)
    ↓  "We can now trace multi-step reasoning — in ~25% of cases"
Global Workspace / J-Lens (2026)
    ↓  "We can read latent intent before output — but only for single-token concepts"
[Open frontier]
```

---

## Part I — Foundations

### Ch. 2 — Feature Visualization (Olah et al., 2017)

**What to read**: Olah et al., "Feature Visualization," Distill, 2017.  
**Why first**: Sets up the basic problem (what do neurons detect?) and the basic tool (optimization-based visualization). Everything else in the field is responding to the question this paper makes precise.  
**Key concept to lock in**: Neurons respond to *families* of inputs, not single stimuli. The visualization shows the central tendency of a neuron's preferred inputs.

---

### Ch. 3 — Activation Maximization

**What to read**: Simonyan et al., "Deep Inside Convolutional Networks," 2014; Mordvintsev et al., "Inceptionism" (DeepDream), 2015; Nguyen et al., "Synthesizing the preferred inputs for neurons," 2016.  
**Why here**: Fills in the technical backstory behind feature visualization. The optimization approach has deep roots, and its failure modes (adversarial inputs, texture bias) motivate later work.  
**Key concept to lock in**: Maximizing neuron activation via gradient ascent doesn't find "what the neuron detects" — it finds a point that happens to activate the neuron strongly, which may look nothing like natural inputs.

---

### Ch. 4 — OpenAI Microscope

**What to read**: OpenAI Microscope website and blog post, 2021.  
**Why here**: The practical outcome of feature visualization at scale. A catalog of what neurons in standard vision models actually detect. Reveals the pattern of polysemanticity at scale without explicitly naming it.  
**Key concept to lock in**: Many neurons activate for multiple unrelated concepts. This is the observation that drives the next four chapters.

---

## Part II — Circuits

### Ch. 5 — Zoom In: An Introduction to Circuits (Olah et al., 2020)

**What to read**: Olah et al., "Zoom In: An Introduction to Circuits," Distill, 2020.  
**Why here**: The paper that named the circuits paradigm and defined the core claims. Neurons form circuits; circuits implement algorithms; these algorithms are the same ones humans use (or close analogues).  
**Key concept to lock in**: The three claims — features, circuits, universality. All subsequent circuits work is either confirming, extending, or challenging one of these.

---

### Ch. 6 — The Circuits Thread

**What to read**: Several papers from transformer-circuits.pub and Distill:
- Cammarata et al., "Curve Detectors," Distill, 2021
- Goh et al., "Multimodal Neurons in Artificial Neural Networks," Distill, 2021
- Elhage et al., "A Mathematical Framework for Transformer Circuits," 2021
- Olsson et al., "In-context Learning and Induction Heads," 2022
**Why here**: The circuits program moves from vision (inception curves) to language (induction heads). The induction head paper is a turning point — it shows circuits can be studied in transformers, which opens up the LLM interpretability program.  
**Key concept to lock in**: Induction heads — a two-head circuit in transformers that implements in-context learning by copying from previous occurrences of a token.

---

### Ch. 7 — Activation Atlases (Carter et al., 2019)

**What to read**: Carter et al., "Activation Atlases," Distill, 2019.  
**Why here**: Zooms out from individual neurons to the whole concept space of a model layer. Shows the *topology* of representations rather than individual feature detectors.  
**Key concept to lock in**: The atlas is a map of the space of possible activations — a bird's-eye view of what the model "knows" at each layer. Useful for navigation but doesn't explain the computational mechanism.

---

## Part III — Representations

### Ch. 8 — Toy Models of Superposition (Elhage et al., 2022)

**What to read**: Elhage et al., "Toy Models of Superposition," Anthropic, 2022.  
**Why here**: The theoretical foundation for polysemanticity. Explains mathematically why a model with more "features" than "neurons" will store multiple features per neuron — and under what conditions.  
**Key concept to lock in**: Superposition — the model encodes more features than it has dimensions by using nearly-orthogonal directions. Individual neurons become a linear combination of features. This is why neurons are polysemantic.

---

### Ch. 9 — Towards Monosemanticity (Bricken et al., 2023)

**What to read**: Bricken et al., "Towards Monosemanticity: Decomposing Language Models with Dictionary Learning," Anthropic, 2023.  
**Why here**: The first practical application of the superposition theory. If features are a linear combination of neurons, we can recover them by dictionary learning — i.e., by training a sparse autoencoder.  
**Key concept to lock in**: Sparse autoencoders as a dictionary learning technique. The key design choice: a bottleneck encoder that enforces sparsity, combined with a reconstruction loss.

---

### Ch. 10 — Sparse Autoencoders (companion chapter)

**What to read**: This chapter is original synthesis, not a single paper. Recommended primary sources: Cunningham et al., "Sparse Autoencoders Find Highly Interpretable Features in Language Models," 2023; Wright & Sharkey, "Addressing Feature Suppression in SAEs," 2024.  
**Why here**: Consolidates the SAE literature before moving to the production-scale results in Part IV. Covers architecture variants, training details, evaluation metrics, and known failure modes.  
**Key concept to lock in**: The difference between SAE *reconstruction loss* (how well does the SAE approximate the original activations?) and *interpretability* (how well do the recovered features correspond to human concepts?). These are correlated but not the same.

---

## Part IV — Frontier Models

### Ch. 11 — Scaling Monosemanticity (Templeton et al., 2024)

**What to read**: Templeton et al., "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet," transformer-circuits.pub, 2024.  
**Why here**: The breakthrough paper. SAEs applied to a production-scale language model (Claude 3 Sonnet). Extracts 1M–34M features; 82% are monosemantic; safety-relevant features are causally active.  
**Key concept to lock in**: Feature steering as a causal test. Artificially clamping a feature to a high value and observing the downstream behavior change is evidence that the feature corresponds to a real computational intermediate.

---

### Ch. 12 — Language Models Can Explain Neurons (Bills et al., 2023)

**What to read**: Bills et al., "Language Models Can Explain Neurons in Language Models," OpenAI, 2023.  
**Why here**: An automated approach to generating and evaluating feature explanations. Uses GPT-4 to write natural-language descriptions of GPT-2 neuron behavior, then evaluates whether those descriptions predict activation on new inputs.  
**Key concept to lock in**: Explanation score — does the GPT-4-generated description of a neuron actually predict when the neuron fires? High explanation scores are a quantitative proxy for interpretability.

---

### Ch. 13 — Attribution Graphs: The Biology of a Large Language Model (Lindsey et al., 2025)

**What to read**: Lindsey et al., "On the Biology of a Large Language Model," transformer-circuits.pub, 2025.  
**Why here**: The current frontier. Uses cross-layer transcoders to build attribution graphs — directed graphs tracing how specific tokens causally influence specific output tokens. Reveals multi-step reasoning chains inside Claude 3.5 Haiku.  
**Key concept to lock in**: The metacognitive gap — when the model says it is doing one thing (carry addition) it may actually be doing something else (lookup tables). This has direct implications for chain-of-thought faithfulness.

---

## Part V — Emerging Directions

### Ch. 14 — Progress Measures for Grokking (Nanda et al., 2023)

**What to read**: Nanda et al., "Progress Measures for Grokking via Mechanistic Interpretability," ICLR 2023.  
**Why here**: A demonstration that mechanistic interpretability can do *science* — not just describe what a model does, but explain *why* a training phenomenon (grokking) occurs. The paper fully reverse-engineers a small transformer performing modular arithmetic.  
**Key concept to lock in**: Grokking as a phase transition between two different algorithms — a memorization solution and a generalization solution — and how mechanistic interpretability can detect which algorithm the model is using.

---

### Ch. 15 — Discovering Latent Knowledge (Burns et al., 2022)

**What to read**: Burns et al., "Discovering Latent Knowledge in Language Models Without Supervision," arXiv 2022.  
**Why here**: Takes a different angle — rather than understanding computations, tries to extract what the model *believes* to be true, independent of what it says. Connects interpretability to the problem of eliciting truthful behavior.  
**Key concept to lock in**: Contrast-consistent search (CCS) — the idea that a model's internal representation of a true statement is distinct from its representation of the negation, and that this consistency constraint can be used to probe for latent beliefs.

---

### Ch. 16 — A Global Workspace in Language Models (Gurnee, 2026)

**What to read**: Gurnee, W., "A Global Workspace in Language Models," Anthropic, 2026.  
**Why here**: CCS (Ch. 15) asked whether a model's *beliefs* are detectable in activations. J-lens asks whether a model's *in-progress reasoning* is detectable — what concepts is the model using right now, before it produces output? This is the most direct safety application in the handbook: detecting hidden intent before it becomes action.  
**Key concept to lock in**: The J-lens vector for token $t$ is the gradient of $P(\text{model says } t \text{ in future})$ with respect to the current residual stream. These vectors form a workspace that concentrates deliberate, multi-step reasoning while leaving automatic processing outside it.  
**Transition from Ch. 15**: CCS reveals latent *facts* the model knows but doesn't say. J-space reveals latent *concepts* the model is actively reasoning with. The former is epistemology; the latter is process monitoring.

---

## Field coverage at a glance

| What the paper is about | Chapters |
|------------------------|----------|
| What individual neurons detect | 2, 3, 4 |
| How neurons compose into algorithms | 5, 6, 7 |
| Why neurons are polysemantic | 8 |
| How to recover monosemantic features | 9, 10 |
| Features in production models | 11 |
| Automated feature explanation | 12 |
| Tracing multi-step computation | 13 |
| Using mech interp to understand training | 14 |
| Using mech interp to probe beliefs | 15 |
| Reading latent intent before output | 16 |
