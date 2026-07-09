# Chapter 8 — Toy Models of Superposition (2022)

## Citation

Elhage, N., Henighan, T., Joseph, N., Mao, H., Askell, A., Bai, S., Chen, A., Conerly, T., DasSarma, N., Drain, D., et al. "Toy Models of Superposition." *Anthropic*, 2022.  
[https://transformer-circuits.pub/2022/toy_model/index.html](https://transformer-circuits.pub/2022/toy_model/index.html)

---

## Central Question

Why are neurons in neural networks polysemantic — why do they respond to multiple unrelated features? And can we predict when polysemanticity will occur?

---

## Motivation

Feature visualization (Ch. 2) showed that neurons detect interpretable features. The Microscope (Ch. 4) showed that most neurons are polysemantic. Circuits (Ch. 5) could only find clean circuits for monosemantic neurons. But nobody had explained *why* polysemanticity occurs, or what determines how much of it there is.

Without an explanation, polysemanticity is just a mysterious obstacle. With an explanation, it becomes a problem you might be able to solve. This paper provides the explanation.

---

## Core Idea

> **Big Idea**: Neural networks have more "features" to represent than they have "neurons" to represent them with. Given this mismatch, the optimal solution is to use a single neuron for multiple features simultaneously — superposing them in nearly-orthogonal directions in the activation vector. Polysemanticity is not a failure of training; it is the mathematically correct solution to a storage problem.

This reconceives the entire problem. Polysemanticity is not neurons being noisy or confused. It's neurons being efficient.

---

## Method

**Setup**. The paper uses a deliberately simplified model: a small MLP with a bottleneck layer, trained on synthetic data. The data consists of $n$ features, but the bottleneck layer has $m < n$ dimensions. The model must learn to represent $n$ features in $m$ dimensions.

Each "feature" in the synthetic data is a 1-hot signal: feature $i$ is either present (with probability $p_i$) or absent. Features are sparse — most are absent most of the time. The model is trained to reconstruct the input from the bottleneck representation (an autoencoder setting).

**The key result**. When $n > m$ (more features than dimensions), the model learns to represent the extra features in superposition — encoding multiple features as directions in the $m$-dimensional space that are nearly (but not exactly) orthogonal to each other. The result is that the bottleneck activations are not aligned with the standard basis (which would be monosemantic) but are tilted at angles that allow multiple features to be decoded.

**Geometry of superposition**. The paper shows that the optimal way to store $n$ features in $m$ dimensions is through *polytope encodings*:
- For $n = m+1$: encode features as the vertices of a regular $(m)$-simplex — $m+1$ equally spaced directions in $m$ dimensions
- For larger $n$: use more complex geometric arrangements (antiprisms, irregular polytopes)

The model in experiments converges to these geometric solutions, which are the arrangements that maximize the average interference between features (given that some interference is unavoidable).

**Sparsity matters**. If features are very sparse (most are absent most of the time), the cost of interference is low — two features rarely co-occur, so representing them on the same neuron rarely causes errors. High sparsity → more superposition. If features are dense (most are active most of the time), interference is costly, and the model uses less superposition.

**Importance varies**. If some features are more important than others (higher error cost for mistakes), the model allocates dimensions to important features and uses superposition for unimportant ones. The most important $m$ features get their own dedicated dimensions; the remaining features are stored in superposition.

---

## Key Findings

**The superposition hypothesis**. Features are stored as directions in activation space. When there are more features than dimensions, the directions are not orthogonal — they overlap. This overlap is polysemanticity. Individual neurons activate for multiple features because the neuron is a projection onto the standard basis of a space that contains non-orthogonal feature directions.

**Phase transitions**. As feature importance and sparsity vary, the model undergoes sharp phase transitions between different regimes:
- Low importance / high sparsity: strong superposition, many features per neuron
- High importance / low sparsity: no superposition, one feature per neuron
- Intermediate: partial superposition, complex polytope arrangements

**Privileged vs. non-privileged bases**. In a standard MLP, the basis of the intermediate layer (the $m$ standard unit vectors) is *privileged* — it corresponds to actual neurons. But the features the model represents are in a *non-privileged* basis — the feature directions can be any combination of neuron activations. Understanding a model requires finding the features, not the neurons.

**Computational implications**. Superposition creates a problem for circuits analysis: circuits are defined in terms of neuron-to-neuron connections, but if neurons are mixtures of features, the "algorithm" a circuit implements is not legible at the neuron level. You need to work in the feature basis, not the neuron basis.

---

## Limitations

**Synthetic setting**. All experiments use synthetic data with perfectly known feature structure. Real neural networks are trained on natural data with unknown feature structure. The superposition hypothesis is an explanation for what *could* be happening; it doesn't prove that this is exactly how polysemanticity arises in real models.

**Linear reconstruction only**. The toy models use a linear bottleneck followed by ReLU. Real networks have much more complex nonlinearities, which may interact with superposition in ways the theory doesn't capture.

**Features are predefined**. In the synthetic setting, you know what the features are — they're the training signals. In real models, you don't know what the features are. The paper shows that superposition can explain polysemanticity but doesn't provide a method for recovering the features from a trained model.

---

## Criticisms

**The analogy may not transfer**. The toy model has a specific, known structure: $n$ binary features with known sparsities and importances, stored in $m$ dimensions. Real models have unknown features, continuous activations, unknown sparsities, and complex nonlinearities. Whether the theoretical analysis applies to real models is an empirical question, and this paper doesn't answer it.

**Alternative explanations exist**. Polysemanticity could arise from other causes: imperfect training, finite dataset size, or architecture choices unrelated to storage efficiency. The paper provides one explanation; it doesn't rule out others.

---

## Connection to Previous Work

This paper is the theoretical foundation for Chapters 9, 10, and 11. It explains the polysemanticity that was observed (but not explained) in Ch. 2 and Ch. 4. It predicts that sparse autoencoders — which recover the feature directions from the neuron activations — should work, which Ch. 9 then demonstrates.

---

## Lasting Impact

Toy Models of Superposition is one of the most cited papers in mechanistic interpretability. Its lasting impact is conceptual: it changed how the field thinks about polysemanticity. Before this paper, polysemanticity was an obstacle. After it, polysemanticity is an expected feature of efficient neural networks — the result of a storage optimization — and the problem becomes: how do we recover the underlying features?

> **Historical Note**: This paper was the conceptual unlock for the sparse autoencoder program. Once you understand that features are stored in non-privileged directions in activation space, the next question is obvious: can we find those directions? And the answer — train a sparse autoencoder to decompose the activations — follows naturally from the structure of the problem. Without this paper, sparse autoencoders would be a technique without a theory.

---

## Open Research Questions

1. **How many features do real models represent?** The toy model can tell you the number of features you put in. Real models were trained without a fixed feature set. Current SAE experiments suggest Claude 3 Sonnet may have on the order of millions of features — but this depends on how you define "feature," and there may be many more.

2. **When does superposition arise during training?** Does it form early (as the model learns to be efficient) or late (after the model has figured out what features to represent)? The phase transition analysis suggests it should happen abruptly.

3. **Can training be modified to prevent superposition?** If superposition is optimal given $n > m$, then preventing it requires either increasing $m$ (adding more neurons) or decreasing $n$ (reducing the number of features). Are there training objectives or architectures that force monosemanticity directly?

4. **Does superposition affect robustness?** If features are stored in overlapping directions, then inputs that activate one feature also partially activate others. This should produce systematic errors in certain input regimes. Has this been tested?

> **Open Thread**: The superposition hypothesis predicts that features are linear directions in activation space. But this is an assumption, not a derivation. What if features are nonlinear — circular manifolds, curved surfaces? The theory applies only in the linear regime. Extending it to nonlinear representations is an open problem that could substantially change the picture.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Reproduce the basic toy model experiment from the paper: train an autoencoder with a 2D bottleneck on synthetic data with 5 features (varying sparsity). Visualize the learned feature directions in 2D and verify they approximate the vertices of a pentagon (the optimal superposition arrangement for 5 features in 2D). Vary sparsity from high to low and observe the phase transition.  
**Expected time**: 1–3 days  
**Skills**: Python, PyTorch

### Intermediate ⭐⭐⭐☆☆
Extend the toy model to the "importance-weighted" case: train with 10 features where 3 features have high importance and 7 have low importance. Verify that the model allocates dedicated dimensions to the important features and uses superposition for the rest. How does the phase boundary depend on the importance ratio?  
**Expected time**: 1–2 weeks  
**Skills**: Python, PyTorch

### Advanced ⭐⭐⭐⭐☆
Test whether superposition arises naturally in a small language model trained on real text (e.g., a 1-layer transformer on a small corpus). To do this: (1) train the model, (2) train an SAE on the residual stream activations, (3) measure the overlap (cosine similarity) between pairs of SAE feature directions. If superposition exists, you should see many pairs of features with non-zero but small overlap, forming a polytope-like structure. Compare the observed geometry to the predictions of the theory.  
**Expected time**: 4–8 weeks  
**Skills**: Python, PyTorch, TransformerLens, SAE training

---

## Personal Notes

*[Space for your own observations and questions.]*
