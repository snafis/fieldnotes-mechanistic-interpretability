# Chapter 3 — Activation Maximization (2014–2016)

## Citation

- Erhan, D., Bengio, Y., Courville, A., and Vincent, P. "Visualizing Higher-Layer Features of a Deep Network." *ICML Workshop*, 2009.
- Simonyan, K., Vedaldi, A., and Zisserman, A. "Deep Inside Convolutional Networks: Visualising Image Classification Models and Saliency Maps." *ICLR Workshop*, 2014.
- Mordvintsev, A., Olah, C., and Tyka, M. "Inceptionism: Going Deeper into Neural Networks." *Google Research Blog*, 2015.
- Nguyen, A., Dosovitskiy, A., Yosinski, J., Brox, T., and Clune, J. "Synthesizing the Preferred Inputs for Neurons in Neural Networks via Deep Generator Networks." *NeurIPS*, 2016.

---

## Central Question

Can we construct, rather than search for, an input that maximally activates a target neuron? And if so, does that constructed input reveal what the neuron is detecting?

---

## Motivation

By 2014, deep convolutional networks were winning image classification competitions handily, but their internal behavior was a black box. The dominant inspection technique was to find images in the dataset that maximally activated a given neuron — but this approach has a sampling problem: the training set is finite, and the neuron's true preferred input may not appear in it.

Activation maximization offers an escape from the sampling limitation: instead of searching a fixed dataset, optimize directly in input space. The idea is straightforward — treat the input image as a learnable parameter, and use gradient ascent to increase the target neuron's activation.

---

## Core Idea

> **Big Idea**: Any neuron in a differentiable network defines an implicit function over inputs. That function has a maximum, and gradient ascent can find it. The maximum-activating input is the neuron's "preferred stimulus" — the thing it is most tuned to detect.

The technique is sometimes called *activation maximization* or *feature inversion* (the latter when applied to recover the input from a layer's activations, rather than to maximize a specific neuron).

---

## Method

**Basic formulation**. Given a network $f$ with neuron $n$ at some internal layer, find:

$$x^* = \arg\max_x a_n(f(x))$$

subject to the input $x$ being "natural" (in some sense). Initialize $x$ randomly or from a real image, then iterate:

$$x \leftarrow x + \alpha \cdot \nabla_x a_n(f(x))$$

**The regularization problem**. Without constraints, the gradient ascent produces adversarial examples — inputs in high-frequency pixel noise that look nothing like photographs but activate the neuron strongly. This reveals an important fact: neurons in standard networks are sensitive to high-frequency patterns that are imperceptible to humans. The visualization without regularization shows what the neuron *can* be activated by, which is much broader than what it *is typically* activated by in practice.

**Simonyan et al. (2014)**: The first systematic application to deep networks. Used L2 regularization on the input pixels. Produced blurry, texture-like images for early layers and more structured but often uninterpretable images for later layers.

**DeepDream (Mordvintsev et al., 2015)**: Applied activation maximization not to individual neurons but to entire layers, starting from a real photograph rather than random noise. The result: the model's learned features are hallucinated onto the input image, producing the characteristic "DeepDream" style — dogs appearing in clouds, buildings sprouting eyes. DeepDream was not a scientific contribution but a cultural moment: it showed the public that neural networks had learned recognizable visual concepts, and it attracted enormous attention to interpretability research.

**Nguyen et al. (2016)**: Replaced direct pixel optimization with optimization over the latent space of a generative model (a GAN). Because the generator's output is constrained to the natural image manifold, the result is a photorealistic image that maximally activates the target neuron. This is a substantial improvement — for the first time, the visualization looks like a real photograph, which makes it much easier to interpret.

---

## Key Findings

**Texture sensitivity**: Early layers strongly prefer textured inputs — oriented edges, color blobs, frequency patterns. This is consistent with classic computer vision: early convolutions detect low-level statistics.

**Semantic sensitivity**: Later layers prefer inputs with semantic content — faces, dog ears, window frames. This is the key result: deep networks do learn semantic features, not just statistics.

**Adversarial inputs are everywhere**: Without regularization, every neuron has a nearby adversarial input that activates it far more strongly than any natural image does. This was already known from adversarial examples research (Szegedy et al., 2014) but activation maximization makes it viscerally clear.

**DeepDream revealed polysemanticity at scale**: Running DeepDream on the whole network — not targeting specific neurons — showed that the same visual patterns (animal faces, spirals, architectural details) appeared repeatedly in different contexts. These are the features the network has learned to detect, and they are consistent enough to appear recognizably across different input images.

---

## Limitations

**Adversarial artifacts**: Even with good regularization, activation-maximized images are slightly off the natural image manifold. This limits their use as a direct window into what the network "sees" in the wild.

**Layer ambiguity**: Targeting different neurons in the same model produces very different results depending on the layer. There's no principled way to decide which layer's activations are most "meaningful."

**Polysemanticity is visible but unexplained**: DeepDream shows that neurons activate for multiple concepts. But this chapter's techniques don't explain why — that explanation arrives with superposition theory (Ch. 8).

**Gradient ascent finds a local maximum**: The optimization landscape may have many local maxima, each corresponding to a different concept that activates the neuron. The visualization shows one of them, not the neuron's "true" preferred stimulus.

---

## Criticisms

Activation maximization produces inputs that are optimal from the network's perspective, not from a human interpretability perspective. The gap between these two things — what the network finds maximally activating and what a human finds interpretable — is precisely the polysemanticity problem. A neuron that detects both cat faces and car doors will produce a visualization that is either a blended average (interpretable as neither) or a single concept (showing only one face of the neuron's behavior).

---

## Connection to Previous Work

This chapter is historical background for Ch. 2. Feature Visualization (Olah et al., 2017) inherits the activation maximization approach from these papers and improves it with better regularization and a more careful scientific framing.

---

## Lasting Impact

Activation maximization established the foundational methodology that the field still uses. Every subsequent feature visualization paper — including Ch. 2, and every SAE feature visualization in Ch. 9–11 — starts from the same basic setup: optimize an input (or embedding) to maximize a target activation.

> **Historical Note**: DeepDream (2015) is probably the most culturally significant result in interpretability research history. It made neural network internals visible to a general audience, attracted enormous press coverage, and directly contributed to the public perception that neural networks "have" visual concepts. That public intuition, inflated as it is, created the conditions for serious interpretability research to be funded and staffed in the years that followed.

---

## Open Research Questions

1. **Is there a "true" preferred input for a neuron?** Gradient ascent with different initializations or regularizations finds different maxima. These could all be the "same" concept expressed differently, or they could be genuinely different concepts the neuron responds to. How would you tell the difference?

2. **How does polysemanticity affect visualization quality?** If a neuron detects multiple concepts, activation maximization will find one of them (or a blend). Is there a systematic way to find all the concepts a polysemantic neuron detects?

3. **What is the relationship between activation maximization and adversarial examples?** Both find inputs that strongly activate a target. Adversarial examples are designed to fool the classifier; activation maximization is designed to reveal the detector. Why do the same technique with different objectives produce such different-looking results?

> **Open Thread**: DeepDream showed that neural networks hallucinate consistent visual concepts across contexts — animals, spirals, faces. But it didn't tell us whether these are the concepts the network uses for classification, or artifacts of the optimization. The gap between "this pattern activates the network" and "this pattern is what the network is detecting in natural images" remains important and underexplored.

---

## Project Ideas

### Beginner ⭐☆☆☆☆
Run DeepDream on InceptionV1 using a pre-trained PyTorch model and the `lucent` library. Start from three different real photographs and visualize the hallucinated features. Which visual concepts appear most often? How much does the choice of starting image affect the result?  
**Expected time**: half a day  
**Skills**: Python, PyTorch

### Intermediate ⭐⭐⭐☆☆
Compare activation maximization (Simonyan et al. style), feature visualization with regularization (Olah et al. style), and GAN-based inversion (Nguyen et al. style) on the same set of neurons in InceptionV1. For each method, have human raters describe what concept the visualization shows (if any). Measure inter-rater agreement and the rate of "interpretable" vs. "not interpretable" ratings across methods.  
**Expected time**: 2–3 weeks  
**Skills**: Python, PyTorch, human evaluation setup

### Advanced ⭐⭐⭐⭐☆
Implement a multi-concept activation maximization: for a polysemantic neuron, find multiple distinct local maxima by running gradient ascent from many initializations and clustering the results. Compare the clusters to the neuron's actual activation profile on a large dataset. Does the clustering recover the distinct concepts the neuron responds to?  
**Expected time**: 4–8 weeks  
**Skills**: Python, PyTorch, clustering, human evaluation

---

## Personal Notes

*[Space for your own observations and questions.]*
