# Chapter 5 — Zoom In: An Introduction to Circuits (2020)

## Citation

Olah, C., Cammarata, N., Schubert, L., Goh, G., Petrov, M., and Carter, S. "Zoom In: An Introduction to Circuits." *Distill*, 2020.  
[https://distill.pub/2020/circuits/zoom-in/](https://distill.pub/2020/circuits/zoom-in/)

---

## Central Question

Are the features learned by neural networks organized into interpretable circuits? And if so, can we characterize what algorithms those circuits implement?

---

## Motivation

Feature visualization (Ch. 2) had established that individual neurons detect interpretable visual features. But knowing what each neuron detects doesn't tell you how the network computes anything. A recipe book that lists every ingredient tells you nothing about how those ingredients are combined.

The missing piece is *composition*: how do neurons connect to each other, and how does the connection pattern implement a function? If neuron A detects horizontal edges and neuron B detects vertical edges, and neuron C fires whenever both A and B fire — then C might be detecting corners. That connection from A and B to C, mediated by specific weights, is a *circuit*.

The prior work on understanding networks by looking at single neurons had hit a ceiling. This paper argues that the right unit of analysis is not the neuron but the circuit.

---

## Core Idea

> **Big Idea**: Neural networks implement algorithms through circuits — small subgraphs of neurons and weights. These circuits are human-interpretable: they implement operations recognizable from classical computer vision (edge detection, curve detection, frequency analysis). The circuits hypothesis is that you can understand a network by finding its circuits and reading off what each one does.

The paper proposes three nested claims:

**Claim 1 — Features**: Neurons in CNNs correspond to meaningful features. Early neurons detect oriented edges and color blobs. Mid-level neurons detect textures and object parts. Late neurons detect semantic concepts. This is not new (Ch. 2 established it) but is restated here as the foundation.

**Claim 2 — Circuits**: These features are connected by circuits. The weights from one neuron to another — filtered and summed across a convolutional kernel — implement a function. That function is often simple and interpretable: "fire if you see a horizontal edge above and a vertical edge to the left."

**Claim 3 — Universality**: The same circuits appear in different architectures trained on different datasets. Curve detectors appear in InceptionV1, AlexNet, VGG, and ResNet, trained independently on ImageNet and on faces. This would be surprising if circuits were arbitrary — it suggests that the circuits the models learn are in some sense *correct* solutions to the visual recognition problem.

---

## Method

The paper analyzes InceptionV1 (GoogLeNet) trained on ImageNet. The analysis is entirely manual: the authors identify neurons of interest (using feature visualization), trace their connections by examining the weight matrix, and verify that the resulting circuit explains the neuron's behavior.

**Curve detector analysis**. The paper's centerpiece case study analyzes curve-detecting neurons. A curve detector in layer 3b of InceptionV1 detects curves in a specific orientation (say, 45°). By examining the weight matrix from layer 3a to 3b, the authors find that this neuron receives positive input from:
- Neurons detecting edge segments in the curve's orientation and tangent direction
- Neurons detecting the "interior" of the curve (high-frequency texture in the inner region)

And negative input from:
- Neurons detecting edge segments in incompatible directions

The result is a circuit: "fire when you see a sequence of oriented edge segments that form a smooth curve." This is not just a description of what the neuron responds to — it's an account of how the neuron *computes* its response.

**Equivariance**. The paper demonstrates that curve detectors exist in all orientations (not just 45°), and that they are related by rotational symmetry — the weights of a 90° curve detector are the same as the weights of a 0° curve detector, rotated 90°. This is the first evidence for a strong form of universality: not just "similar circuits appear in different models" but "the circuits are related by symmetry transformations."

**High-low frequency detectors**. A second case study covers neurons that detect the boundary between high-frequency and low-frequency regions. These are important for detecting object boundaries, and they are implemented by a small circuit that computes the difference in local texture statistics.

---

## Key Findings

- **Curve detectors are fully characterized**: The paper traces the entire computation of a curve-detector neuron, from the pixel level through three intermediate layers to the final detection. This is the first complete circuit analysis of a feature in a deep network.

- **The algorithms are recognizable**: The circuits implement operations that have counterparts in classical computer vision — Gabor filters (for edge detection), difference-of-Gaussians (for frequency detection), and geometric transformations (for rotation equivariance). The network didn't invent new algorithms; it rediscovered old ones.

- **Universality holds for low-level features**: The same curve-detector circuit appears in InceptionV1, AlexNet, and a network trained purely on face images. This is the first systematic evidence that the same circuit can emerge independently in different training runs.

- **Polysemanticity is real but not universal**: Most neurons are polysemantic, but a small number are monosemantic — they detect one concept and one only. The monosemantic neurons tend to be in early layers and to be part of the core circuit structure.

---

## Limitations

**Manual and non-scalable**. The circuit analysis in this paper was done by hand by a team of experts spending months per circuit. It cannot scale to the thousands of circuits in a full network, let alone a language model.

**Incomplete coverage**. The paper analyzes a handful of circuits in InceptionV1. It does not claim to account for all of the network's computation — only for specific, carefully chosen examples.

**Selection bias**. The circuits analyzed are those that happened to be interpretable to the authors. The existence of these interpretable circuits doesn't imply that all circuits are interpretable, or that the interpretable circuits account for most of the network's behavior.

**Does not address polysemanticity**. The paper notes that most neurons are polysemantic but does not explain why, and does not propose a solution. The explanation arrives in Ch. 8.

---

## Criticisms

**The universality claim is contested**. Hendrycks and Hiscott argue that the universality finding is weaker than the paper suggests: curve detectors appear in different models because they are the solution to a common subproblem (detecting oriented curves in natural images), not because there is something fundamental about how neural networks organize their computations. The same algorithm being re-discovered doesn't mean neural networks implement *interpretable algorithms* in general.

**The interpretability is a selection artifact**. Critics note that the paper analyzes the most interpretable circuits it can find. The uninterpretable circuits (which may be the majority) are not discussed. This gives an optimistic impression of how interpretable neural networks are.

**No causal validation for most claims**. The claim that a specific circuit implements a specific algorithm is validated by: (a) feature visualization, (b) examination of the weight matrix, and (c) qualitative agreement between the circuit's predicted behavior and the neuron's actual behavior on a few examples. This is suggestive but falls short of rigorous causal testing (which would require ablation studies or activation patching).

---

## Connection to Previous Work

This paper is the direct successor to Feature Visualization (Ch. 2). It accepts Ch. 2's finding that neurons detect interpretable features, and asks what's one level up: how do features compose? It also sets up the question that drives the next two chapters: if circuits are the right unit of analysis, can we systematically find and catalog them?

---

## Lasting Impact

"Zoom In" is one of the most cited papers in mechanistic interpretability. Its impact is partly technical (the circuits framework) and partly philosophical (the idea that neural networks implement recognizable algorithms). The three claims — features, circuits, universality — have organized the field's research agenda for the four years since publication.

> **Historical Note**: "Zoom In" made mechanistic interpretability a named research area. Before it, there was feature visualization, there was circuit analysis, there was neural network interpretability — but they didn't have a common frame. After it, "mechanistic interpretability" was a thing, with a defined research program and a set of claims to test. The paper's framing was important: it promised that neural networks are not just black boxes but systems that implement recognizable computations.

---

## Open Research Questions

1. **Can circuit analysis scale?** The manual circuit analysis in this paper took months per circuit. Can the process be automated? (Ch. 6 attempts to automate parts of it; Ch. 13 takes a different approach to tracing computation.)

2. **Does universality extend beyond low-level vision?** Curve detectors are universal. Are high-level semantic features also universal? Are the same concepts represented in the same way across different language models?

3. **How do circuits compose?** Individual circuits are identified, but how do they combine to produce complex behaviors? A model that recognizes dogs presumably has a "dog" circuit composed of smaller circuits for ears, fur texture, and body shape. How is this composition organized?

4. **What fraction of a model's computation is covered by identified circuits?** The paper identifies a handful of circuits. How much of InceptionV1's total computation do they account for? How would you even measure this?

> **Open Thread**: The circuits hypothesis predicts that the same circuits should appear whenever a network is trained on similar data. If this is true, then circuit analysis of smaller, simpler models should transfer to larger, more complex ones. Testing this transfer rigorously — taking a circuit found in GPT-2 and asking whether it appears in GPT-4 — is a concrete research program that has not yet been systematically pursued.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Using the TransformerLens library, identify which attention heads in GPT-2 small behave as "induction heads" (→ Ch. 6). An induction head is an attention head that attends to the token following a previous occurrence of the current token. Find all induction heads and verify their behavior by: (a) inspecting their attention patterns on repeated sequences, and (b) ablating them and measuring the effect on in-context learning ability.  
**Expected time**: 2–3 days  
**Skills**: Python, TransformerLens

### Intermediate ⭐⭐⭐☆☆
Attempt to reproduce the curve detector circuit analysis from this paper in a small CNN trained on CIFAR-10. Does the same circuit structure appear? How does the circuit differ from the InceptionV1 version? What changes when the training data is simpler?  
**Expected time**: 3–4 weeks  
**Skills**: Python, PyTorch, feature visualization tools

### Advanced ⭐⭐⭐⭐☆
Test the universality claim for a mid-level feature: select a feature (e.g., "text detector" or "face detector") that you can identify in two different model architectures. Measure the similarity of the circuits implementing that feature across architectures using weight correlation, activation patching, or causal scrubbing. Does the circuit generalize in the strong sense (same weights, up to scale) or the weak sense (same computational pattern with different weights)?  
**Expected time**: 6–12 weeks  
**Skills**: Python, PyTorch, circuit analysis tools

---

## Personal Notes

*[Space for your own observations and questions.]*
