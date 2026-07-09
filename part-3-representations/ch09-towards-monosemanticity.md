# Chapter 9 — Towards Monosemanticity (2023)

## Citation

Bricken, T., Templeton, A., Batson, J., Chen, B., Jermyn, A., Conerly, T., Turner, N., Anil, C., Denison, C., Askell, A., Lasenby, R., Wu, L., Kravec, S., Schiefer, N., Maxwell, T., Joseph, N., Tamkin, A., Nguyen, K., McLean, B., Burke, J.S., Hume, T., Carter, S., Henighan, T., and Olah, C. "Towards Monosemanticity: Decomposing Language Models With Dictionary Learning." *Anthropic Transformer Circuits Thread*, 2023.  
[https://transformer-circuits.pub/2023/monosemantic-features/index.html](https://transformer-circuits.pub/2023/monosemantic-features/index.html)

---

## Central Question

If neural networks store features in superposition (→ Ch. 8), can we recover those features by training a sparse autoencoder on the model's activations? And do the recovered features correspond to human-interpretable concepts?

---

## Motivation

Ch. 8 provided the theory: polysemanticity arises because models store more features than they have neurons, using nearly-orthogonal directions in the activation space. The theory predicts that these directions can be recovered by any method that finds sparse linear combinations of activations that explain the data.

This paper tests the prediction in practice. The method: *dictionary learning*, implemented as a sparse autoencoder (SAE). Train a separate network to take neuron activations as input and decompose them into a sum of a small number of feature directions, where each direction is human-interpretable.

If the theory is right, the recovered features should be:
1. Sparse (most are inactive most of the time)
2. Monosemantic (each corresponds to one human concept)
3. Composable (activations can be reconstructed from the feature sum)

---

## Core Idea

> **Big Idea**: A sparse autoencoder trained on the activations of a polysemantic neuron can recover the underlying monosemantic features that the neuron is mixing. The key: enforce sparsity during encoding, so each feature fires rarely but strongly, and use the reconstruction loss to ensure the features together explain the original activations. The result is a dictionary of monosemantic features that spans the same information as the polysemantic neurons.

---

## Method

**Model**. A one-layer transformer with 512 neurons in its MLP layer, trained on a subset of The Pile (a large language model training corpus). One layer was chosen for tractability: you can understand the entire computation path.

**SAE architecture**. The sparse autoencoder has:
- An *encoder*: a linear layer followed by ReLU, mapping from $d_{\text{model}}$ activations to $d_{\text{dict}}$ features. The feature count $d_{\text{dict}}$ is larger than $d_{\text{model}}$ (the paper uses $d_{\text{dict}} = 4096$ for $d_{\text{model}} = 512$).
- A *decoder*: a linear layer mapping from $d_{\text{dict}}$ features back to $d_{\text{model}}$ activations.

**Loss function**:
$$\mathcal{L} = \|x - \hat{x}\|^2 + \lambda \|f\|_1$$

where $x$ is the original activation, $\hat{x}$ is the reconstructed activation, $f$ is the feature vector, and $\lambda$ controls the sparsity penalty. The L1 penalty encourages most features to be zero (sparse activation).

**Evaluation approach**. After training, each of the 4096 features is evaluated by:
1. Collecting the 50 token sequences that most strongly activate the feature
2. Having a human labeler write a description of the concept (if any) that these examples share
3. Feeding new token sequences to the model and asking whether the feature's activation on those sequences matches the human description

---

## Key Findings

**Features are monosemantic**. Of 4096 recovered features, a large majority correspond to single, human-interpretable concepts. The paper provides many examples:
- DNA sequence features (the same feature activates in genetic context across multiple languages and formats)
- Hebrew text features
- Arabic numerals in financial contexts
- Emotional words in a specific sentiment register
- Tokens appearing in Python code comments

These are much more specific than the neurons in the original model. An MLP neuron might respond to "financial text" broadly; an SAE feature responds specifically to "stock ticker symbols in earnings reports."

**Features are multilingual**. Many features for semantic concepts activate across multiple languages — a concept-level representation that is not tied to the tokens of any specific language. This is non-trivial: the model apparently learns language-independent representations of concepts.

**Features compose into behaviors**. The paper demonstrates that specific behaviors of the model can be attributed to specific features. When a model generates a specific output, you can identify which features are active and interpret them as the "reasons" for that output.

**Polysemantic neurons decompose cleanly**. For the neurons that were clearly polysemantic in the original model, the SAE successfully finds the underlying features that the neuron was mixing. The superposition hypothesis predicts exactly this.

**Feature geometry mirrors semantic geometry**. When you plot SAE feature vectors in the decoder space, nearby features (by cosine similarity) correspond to nearby concepts. This confirms the prediction from Ch. 8 that the feature directions form a structure that mirrors conceptual relationships.

---

## Limitations

**One layer only**. The experiment uses a one-layer transformer. Real language models have tens or hundreds of layers, and the interactions between layers may introduce forms of polysemanticity that a single-layer analysis misses.

**Evaluation is informal**. Feature quality is assessed by human raters looking at examples and writing descriptions. This is subject to the same cognitive biases as feature visualization (Ch. 2) — humans may project meaningful interpretations onto random or meaningless activations.

**Completeness unknown**. The SAE recovers some features. But how many features did the model actually use? If the SAE finds 4096 features but the model uses 10000, the SAE is incomplete. The paper doesn't have a way to know how complete the recovered dictionary is.

**The sparsity-interpretability tradeoff**. Increasing the L1 penalty forces more sparsity, which tends to produce more interpretable features — but at the cost of reconstruction quality. The right balance is not principled.

---

## Criticisms

**Segerie (2024)**: Even if we successfully extract monosemantic features from a model, the theory of impact for AI safety is unclear. What do we do with these features? The paper doesn't demonstrate that feature-level understanding of a one-layer model translates to safer AI systems. The gap between "we understand the features" and "the system is safe" is large.

**Feature quality evaluation is circular**: Researchers label features based on examples that activated them. They then test whether those labels predict future activations. But if the researcher used the wrong label (or the feature is genuinely polysemantic but the examples happened to share a surface feature), the evaluation would pass anyway.

**Scaling skepticism**: The method works on a one-layer model trained on limited data. Will it work on a 70-billion parameter model trained on the internet? The paper doesn't know — that's the question Ch. 11 answers.

---

## Connection to Previous Work

This paper is the direct empirical response to Ch. 8's theoretical argument. Ch. 8 says: features exist, and they're stored in superposition, and sparse dictionary learning should recover them. This paper tests that claim on a real (if small) model and finds it works.

---

## Lasting Impact

Towards Monosemanticity established the sparse autoencoder as the central tool of modern mechanistic interpretability. The basic setup — train an SAE on model activations, interpret the resulting features — has been replicated, extended, and applied in hundreds of subsequent papers. The paper is important not because it solved the problem (one-layer model, small scale) but because it proved the concept.

> **Historical Note**: The paper's title is a research agenda as much as a paper title. "Towards Monosemanticity" is a direction, not a destination. Two years later, the field is still "towards" — the work in Ch. 11 scales to production models but still finds limitations. The direction was right; the destination is far.

---

## Open Research Questions

1. **How do you evaluate feature quality rigorously?** Human labeling is informal and potentially biased. Can explanation scoring (Ch. 12) provide a rigorous alternative? What would a gold-standard evaluation methodology look like?

2. **How many features does a model actually have?** The paper uses an SAE with $d_{\text{dict}} = 4096$ features for a 512-neuron layer. Scaling laws suggest the optimal number is much larger. But if you use too many, some features will be garbage. How do you know when you've found all the real features?

3. **Does the method work for attention heads?** The paper applies SAEs to MLP activations. Attention heads have a different computational structure. Do attention heads also exhibit superposition, and can SAEs decompose them?

4. **Can you force monosemanticity during training?** Rather than finding features after the fact, can you train a model in a way that produces monosemantic neurons from the start?

> **Open Thread**: The SAE recovers features from a polysemantic model. But the features it recovers depend on the SAE's size and the training objective. Two SAEs trained on the same model with different hyperparameters will find different sets of features. Is there a "true" set of features that a model represents, independent of the measurement apparatus? Or are features relative to the dictionary we impose?

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Train a small SAE on the activations of a pre-trained one-layer transformer (available via TransformerLens). Inspect the 20 most active features. For each, collect the top 10 activating examples (tokens in context) and write a one-sentence description of what the feature represents. Classify each feature as: (a) monosemantic and interpretable, (b) polysemantic, (c) uninterpretable.  
**Expected time**: 2–4 days  
**Skills**: Python, TransformerLens, SAE training (SAELens or custom)

### Intermediate ⭐⭐⭐☆☆
Reproduce the multilingual feature finding: train an SAE on a multilingual language model and find features that activate on the same concept across at least three different languages. Verify by checking activation on new examples in each language. How many multilingual features exist relative to monolingual features?  
**Expected time**: 2–3 weeks  
**Skills**: Python, TransformerLens, multilingual model, SAE training

### Advanced ⭐⭐⭐⭐☆
Implement a systematic feature quality evaluation: for each SAE feature, generate candidate descriptions using an LLM (the Ch. 12 approach), then test each description by asking whether it predicts feature activation on held-out examples. Compute the distribution of explanation scores. What fraction of features have a high explanation score? How does this change with SAE size, sparsity, and layer depth?  
**Expected time**: 4–8 weeks  
**Skills**: Python, TransformerLens, SAE training, API access to a capable LLM for description generation

---

## Personal Notes

*[Space for your own observations and questions.]*
