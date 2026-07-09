# Chapter 6 — The Circuits Thread (2020–2022)

## Citation

This chapter covers a series of papers, not a single work:

- Cammarata, N., et al. "Curve Detectors." *Distill*, 2021. 
- Goh, G., et al. "Multimodal Neurons in Artificial Neural Networks." *Distill*, 2021.
- Elhage, N., et al. "A Mathematical Framework for Transformer Circuits." *Anthropic*, 2021.
- Olsson, C., et al. "In-Context Learning and Induction Heads." *Anthropic / Transformer Circuits Thread*, 2022.

The full thread lives at [https://transformer-circuits.pub](https://transformer-circuits.pub).

---

## Central Question

Can the circuits hypothesis — developed for vision models — be extended to transformers? And if so, what circuits does a transformer implement?

---

## Motivation

"Zoom In" (Ch. 5) established the circuits program on InceptionV1, a CNN trained on images. By 2020, the most important AI systems were not CNNs trained on images but transformers trained on text. If circuits are the right unit of analysis, the program needed to extend to transformers.

The extension is not obvious. CNNs have spatial convolutions and clear feature hierarchies. Transformers have attention, residual streams, and layer norms — a very different computational structure. The circuits thread began as an attempt to build the mathematical tools needed to analyze transformer circuits and then find examples of them.

---

## Core Idea

> **Big Idea**: Transformers, like CNNs, implement recognizable algorithms through interpretable circuits. The most important such circuit is the *induction head* — a two-layer attention mechanism that enables in-context learning. Finding and characterizing the induction head was the first concrete demonstration that circuits research could succeed in transformers.

---

## Paper 1: Curve Detectors (Cammarata et al., 2021)

*Extends the InceptionV1 analysis from Ch. 5 to a full characterization of the curve detector family.*

**What they did**. The paper provides a complete mechanistic account of how InceptionV1's curve detectors work. It identifies 3 types of neurons in layer 3b that detect curves: tangent detectors (responding to edges tangent to the curve direction), interior detectors (responding to texture inside the curve), and a composite detector that combines both.

**Key finding**: The curve detection algorithm is fully accountable. Every weight that matters can be identified and its role explained. This is the most complete circuit characterization in the early literature — a proof of concept that full reverse-engineering is possible, at least for small circuits.

**Why it matters**: It proved that "Zoom In" wasn't just an existence proof of one interpretable circuit, but the beginning of a systematic program.

---

## Paper 2: Multimodal Neurons (Goh et al., 2021)

*Discovers neurons in CLIP that respond to both images and text describing the same concept.*

**What they found**. CLIP (trained on image-text pairs) contains neurons that respond to a concept regardless of modality — a "Spider-Man" neuron that fires on images of Spider-Man, drawings of Spider-Man, and text mentioning Spider-Man. These are called "multimodal neurons" because they bridge the vision and language modalities.

**Why it matters**. Multimodal neurons suggest that the same concept can be represented in the same neuron across different input modalities. This strengthens the universality hypothesis: not only does the same circuit appear across different *architectures*, but the same neuron can represent the same concept across different *modalities*. If neurons represent concepts, and concepts are modality-independent, then representations may be more universal than we thought.

**The concerning finding**. Among the multimodal neurons found in CLIP is a neuron that responds to images of people of Middle Eastern appearance, text about terrorism, and images of Middle Eastern architecture. This is a learned spurious correlation — the model has associated a demographic with a dangerous concept, presumably because of biases in the training data. This is one of the earliest examples of using interpretability tools to find specific, safety-relevant internal representations.

---

## Paper 3: A Mathematical Framework for Transformer Circuits (Elhage et al., 2021)

*Develops the formal vocabulary needed to analyze circuits in transformers.*

**The key challenge**. Analyzing circuits in a CNN is relatively tractable because convolutions have clear spatial semantics and the feature hierarchy is explicit. Transformers are harder: attention is a dynamic, input-dependent operation; the residual stream adds all components together; and the lack of obvious spatial structure makes it hard to know where to look.

**What the paper provides**:

1. *The residual stream view*: Rather than thinking of a transformer as a sequence of layers, think of it as a *residual stream* — a single vector for each token position that accumulates information as it passes through the model. Each attention head and MLP layer reads from and writes to this stream. This framing makes the flow of information tractable.

2. *Attention head matrices*: Each attention head can be decomposed into a query matrix, key matrix, value matrix, and output matrix. The paper introduces the notation $W_{QK}^{h,l}$ (the product $W_Q W_K^T$ for head $h$ in layer $l$) as the matrix governing "what does this head attend to?" and $W_{OV}^{h,l}$ (the product $W_O W_V$) as the matrix governing "what does this head move?". This decomposition makes it much easier to reason about what an individual head is doing.

3. *Zero-layer and one-layer analysis*: The paper fully analyzes "zero-layer transformers" (just an embedding + unembedding, no attention) and "one-layer transformers" (one attention layer). These are tractable test cases. The results: zero-layer transformers do bigram statistics; one-layer transformers can implement "skip bigrams" (predict word C given that word A appeared, skipping B).

4. *Virtual weights*: Composition between attention heads can be expressed as the product of their effective weight matrices — a "virtual weight" that captures the combined operation without requiring analysis layer-by-layer. This is the key conceptual tool that makes multi-head circuit analysis possible.

**Why it matters**: The mathematical framework is the enabling technology for all subsequent transformer circuits research. Without it, you're looking at transformer weights and attention patterns without a vocabulary for describing what you see.

---

## Paper 4: In-Context Learning and Induction Heads (Olsson et al., 2022)

*The signature discovery of the transformer circuits program: the induction head.*

**What is an induction head?** An induction head is a two-layer circuit that implements a copying mechanism: if the model has seen the subsequence [A, B] earlier in the context, and it now sees [A] again, the induction head predicts that B will come next. This is "in-context learning" at its simplest: the model is learning from examples in the context window.

Formally, an induction head is a pair of attention heads (in different layers) where:
- The first head (the "previous token head") attends to the token immediately preceding each token — it "looks backward one step"
- The second head (the induction head proper) attends to positions where the current token has appeared before, having been shifted one position by the first head

Together: if the model sees [A, B, ..., A], the induction head attends to the second A, then the previous-token head shifts it back to B, and the model predicts B.

**The empirical evidence is unusually strong**. The paper doesn't just describe what induction heads do — it provides multiple independent lines of evidence:

1. *Attention patterns*: Visualizing the attention matrix shows the induction head attending to previous occurrences of the current token.
2. *Ablation*: Ablating (zeroing out) induction heads substantially impairs in-context learning ability, as measured on a synthetic task.
3. *Phase transition*: In training, induction heads form at a specific point (around 10% of training), and in-context learning ability improves suddenly at the same point. This is causal evidence: induction heads cause in-context learning.
4. *Universality*: Induction heads appear in every transformer tested, regardless of architecture or training data. They form at the same point in training. They even form in transformers with 1 layer.

**Why in-context learning?** The paper connects induction heads to the broader mystery of in-context learning — the ability of large language models to learn new tasks from examples in the prompt, without gradient updates. This was thought to be a mysterious emergent property of scale. The induction head analysis suggests a concrete circuit that implements the simplest version of this ability, and opens the question of whether more complex in-context learning is also implemented by interpretable circuits.

---

## Key Findings (across the thread)

- **Circuits exist in transformers** (and not just in CNNs): induction heads, previous token heads, and composition mechanisms are all real, identifiable circuits.

- **Universality extends to transformers**: Induction heads appear in every transformer tested, regardless of architecture.

- **Phase transitions in training are mechanistically explainable**: The sudden emergence of in-context learning ability is caused by the formation of induction heads, not by some mysterious property of scale.

- **The residual stream framework makes transformer circuits tractable**: The mathematical vocabulary developed in this paper has become standard in the field.

- **Interpretability can find bias**: The multimodal neuron finding shows that interpretability tools can discover demographic-concept associations that would be ethically concerning if they drove model behavior.

---

## Limitations

**Induction heads are simple**. The paper fully characterizes one circuit — induction heads — that implements one very simple behavior: repeat after me. The circuits underlying complex reasoning, nuanced language understanding, or domain knowledge are not addressed.

**The thread is a work in progress**. As of 2022, the transformer circuits program had fully characterized one important circuit. The field still lacks circuits explanations for most model behaviors.

**Tension with scale**. The mathematical framework and induction head analysis work well on small transformers (1–2 layers). Extending the analysis to large models (GPT-4, Claude 3) requires dealing with composition across many layers — a problem the framework describes but doesn't solve.

---

## Criticisms

**Induction heads are not in-context learning**. The induction head implements bigram-level copying: "[A, B, ..., A] → predict B." Real in-context learning — learning a new classification task from five examples — requires much more complex circuits that have not been identified. The paper is sometimes cited as explaining in-context learning when it actually explains only a small part of it.

**The virtual weights framework is a description, not an explanation**. Writing down the effective weight matrix for a composition of attention heads describes what the composition does, but doesn't explain *why* training produced this composition rather than another.

---

## Connection to Previous Work

The circuits thread directly extends Ch. 5 to transformers. The mathematical framework (Elhage et al.) is the bridge — it takes the conceptual vocabulary from Ch. 5 and makes it precise enough to apply to a different architecture. The induction head result (Olsson et al.) is the payoff: the first concrete, multiply-verified circuit in a transformer.

---

## Lasting Impact

The transformer circuits program is the most direct ancestor of the modern mechanistic interpretability field as practiced on language models. TransformerLens (Nanda et al.) was built to make the analyses in this thread reproducible, and it has become the standard tool for mechanistic interpretability in transformers. The induction head is now a standard concept — it appears in courses, tutorials, and papers as an example of what mechanistic interpretability can find.

> **Historical Note**: The shift from vision to language was not just a change of domain. It was a change in what the field was *for*. InceptionV1 is a historical curiosity — nobody deploys it. GPT-2 and its successors are among the most widely used AI systems in the world. By proving that mechanistic interpretability could operate in transformers, the circuits thread made the field relevant to the actual systems that matter for AI safety.

---

## Open Research Questions

1. **What are the circuits for complex in-context learning?** Induction heads implement bigram copying. Complex in-context learning — task adaptation from examples — requires much richer circuits. What are they?

2. **Do circuits from small models transfer to large ones?** Induction heads exist in GPT-2 and in GPT-4. But are they the same circuit, implemented with the same computational structure? Or do large models implement the same behavior through different circuits?

3. **Can circuit formation during training be controlled?** Induction heads form at a specific training phase. Can you accelerate their formation, prevent them, or make them more reliable through training interventions?

4. **What circuits implement factual knowledge retrieval?** When GPT-2 completes "The Eiffel Tower is in ___", what circuit is responsible? This question is the subject of ongoing research (the "knowledge neurons" literature) but lacks a definitive answer.

> **Open Thread**: The induction head is a complete circuit for a simple behavior. But complex model behaviors — generating coherent long-form text, reasoning through a multi-step math problem — presumably involve many interacting circuits. The field doesn't have the tools to analyze behavior that requires tracking computation across many layers and many attention heads simultaneously. Building those tools is arguably the most important open problem in mechanistic interpretability.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Find induction heads in GPT-2 small using TransformerLens. Verify three properties: (a) the attention pattern shows a diagonal stripe on repeated sequences, (b) ablating the head impairs in-context copying, (c) the head composes with a previous-token head in the layer below. Write a Jupyter notebook reproducing the key figures from the Olsson et al. paper.  
**Expected time**: 2–4 days  
**Skills**: Python, TransformerLens

### Intermediate ⭐⭐⭐☆☆
The induction head implements bigram-level in-context learning. Design a task requiring 3-gram in-context learning (predict D given [A, B, C, ..., A, B, C]). Does GPT-2 solve this? If so, what circuit implements it? Is there a "trigram induction head," and if so, how is it compositionally related to the bigram induction head?  
**Expected time**: 3–6 weeks  
**Skills**: Python, TransformerLens, some formal circuit analysis

### Advanced ⭐⭐⭐⭐⭐
Attempt to find a multimodal neuron in a vision-language model (e.g., CLIP, LLaVA, or Flamingo). Using both image inputs and text inputs, identify neurons (or attention heads) that respond to the same concept across modalities. Are these multimodal representations more or less polysemantic than unimodal representations? Can you use feature steering (Ch. 11 technique) to test the causal role of a multimodal neuron?  
**Expected time**: 3–6 months  
**Skills**: Python, PyTorch, vision-language model access, feature visualization tools

---

## Personal Notes

*[Space for your own observations and questions.]*
