# Chapter 14 — Progress Measures for Grokking via Mechanistic Interpretability (2023)

## Citation

Nanda, N., Chan, L., Lieberum, T., Smith, J., and Steinhardt, J. "Progress Measures for Grokking via Mechanistic Interpretability." *ICLR*, 2023.  
[https://arxiv.org/abs/2301.05217](https://arxiv.org/abs/2301.05217)

---

## Central Question

Can mechanistic interpretability explain *why* grokking happens — the mysterious phase transition where a model suddenly generalizes long after it has memorized the training data?

---

## Motivation

The previous chapters all addressed the same question: what is the model representing? This chapter asks a different question: what is the model *learning*?

*Grokking* was discovered by Power et al. (2022): when training a small transformer on modular arithmetic (compute $a + b \pmod{p}$ for random pairs $a, b$), the model first overfits the training data (achieving 100% training accuracy) and then, after many more gradient steps, suddenly achieves high test accuracy too. The generalization appears abruptly, long after training accuracy has saturated.

This is mysterious. In standard machine learning, overfitting is irreversible — once a model has memorized the training data, additional training doesn't help. Grokking contradicts this intuition.

Without mechanistic understanding, grokking is just a mysterious phenomenon. The question is: can interpretability tools reveal the mechanism, and thereby explain the phenomenon?

---

## Core Idea

> **Big Idea**: The small transformer grokking on modular arithmetic has been learned *two* different algorithms simultaneously — a memorization solution and a generalization solution. During training, the model initially relies on the memorization solution (which gets 100% training accuracy but 0% test accuracy). Over time, the generalization solution (which computes the correct answer via a Fourier-based algorithm) gradually strengthens. Grokking happens when the generalization solution becomes strong enough to dominate, at which point the model's test accuracy jumps.

Mechanistic interpretability reveals this by directly identifying both algorithms in the model's weights.

---

## Method

**Task**. Modular addition: given integers $a$ and $b$, compute $(a + b) \pmod{113}$. The model is a one-layer transformer (embedding, one attention layer, MLP, unembedding). The training set contains a random fraction of all pairs.

**Analysis approach**:

**Step 1 — Identify the algorithm**. The paper analyzes what computation the trained model performs. By examining the attention patterns, Fourier transforms of the embeddings, and weight matrices, the paper finds that the model has learned to use the Fourier algorithm: it represents $a$ and $b$ in a Fourier basis, adds the phases, and then reads out the result.

Specifically: the model embeds each number $n$ as a vector of cosines and sines: $(\cos(2\pi \omega n / p), \sin(2\pi \omega n / p))$ for a set of "key frequencies" $\omega$. The attention layer computes the sum of the two embeddings. The MLP layer maps this sum back to a number by computing the inverse Fourier transform.

This is a complete mechanistic account: the model is implementing a specific mathematical algorithm, and every weight can be understood in terms of that algorithm.

**Step 2 — Identify progress measures**. Having found the algorithm, the paper defines metrics that capture how "far along" the model is in learning it:
- *Restricted loss*: compute the model's loss using only the Fourier representation (zero out non-Fourier components). This measures how well the generalization algorithm has been learned.
- *Excluded loss*: compute the model's loss with the Fourier components removed. This measures how much the model still relies on memorization.

These measures can be tracked *throughout training*, not just at the end.

**Step 3 — Identify the mechanism of grokking**. Plotting the restricted and excluded losses during training reveals:
- The memorization solution (excluded loss-dependent) appears first
- The generalization solution (restricted loss-dependent) builds up gradually
- Grokking happens when weight decay shrinks the memorization weights enough that the generalization solution dominates

The "progress measures" — restricted and excluded loss — make the grokking transition legible before it happens. They show the model is in a "metastable" state where it relies on memorization even though it has also learned generalization.

---

## Key Findings

**The algorithm is fully mechanistic**. The model's computation can be described precisely in mathematical terms: embed as Fourier, add phases via attention, unembedding via inverse Fourier. No hand-waving. This is the most complete mechanistic characterization of a model behavior in the handbook.

**Grokking is a transition between algorithms**. The model doesn't forget memorization and learn generalization — it has both at the same time. Grokking is the transition in which one dominates the other. This reconceives grokking from a mysterious sudden transition to a predictable competition between two learned algorithms.

**Progress measures detect the transition before it happens**. The restricted loss starts improving long before grokking is visible in the test accuracy curve. This means you can predict that grokking is coming — and quantify the model's progress toward generalization — even while test accuracy is still near zero.

**Weight decay is the mechanism**. In their analysis, weight decay (L2 regularization on the weights) is the force that drives memorization weights toward zero, eventually letting the generalization solution dominate. Models without weight decay don't grok.

**The mechanism generalizes**. The paper demonstrates similar phenomena in other tasks (modular multiplication, compound modular arithmetic), suggesting the two-algorithm competition mechanism is not specific to modular addition.

---

## Limitations

**Very small model**. A one-layer transformer on a 113-element modular arithmetic task is not a representative large language model. The algorithms the model learns are specific to this simple task. Whether similar analysis is possible for real-world tasks in large models is unknown.

**Algorithm is task-specific**. The Fourier algorithm is specific to modular arithmetic. There is no general method for finding the algorithm a model uses — the paper's analysis required significant insight about the mathematical structure of the task.

**Weight decay as mechanism is specific**. The grokking explanation depends on weight decay. Different regularization schemes might produce different dynamics. The general phenomenon of late generalization might have different mechanisms in different settings.

---

## Criticisms

**Grokking may not be relevant to large models**. Large language models are typically trained until convergence on validation loss, not until late generalization on a held-out test set. The grokking phenomenon as studied here may be specific to the under-parameterized, few-shot settings used in the paper.

**The analysis is not transferable**. The reason this paper can fully characterize the algorithm is that the task has a known mathematical structure (modular arithmetic → Fourier analysis). For real-world tasks, you don't know what the "right" algorithm is in advance, so you can't define analogous progress measures.

---

## Connection to Previous Work

This paper uses the circuit analysis methods from Ch. 5 (Zoom In) and the mathematical framework from Ch. 6 (transformer circuits) to answer a question from training dynamics. It shows that mechanistic interpretability is not just a tool for understanding static model behavior — it can explain dynamic phenomena like learning trajectories.

The "two algorithms" framing also connects to the latent knowledge question in Ch. 15: just as grokking shows a model that has learned two competing algorithms, Ch. 15 asks whether models have latent knowledge (truth-tracking) that competes with their trained responses.

---

## Lasting Impact

Progress Measures for Grokking is one of the most celebrated papers in mechanistic interpretability for a specific reason: it used interpretability tools to answer a genuinely surprising scientific question. This is the template for what the field calls "mechanistic science" — using interpretability not just to describe what a model does, but to explain *why* it does it.

The paper also established grokking as a controlled setting for interpretability research: if you want to study "how does a model learn an algorithm?", grokking provides a small, clean setting where you can watch it happen.

> **Historical Note**: This paper is widely credited with turning Neel Nanda into the most influential figure in academic mechanistic interpretability (having transitioned from Anthropic to DeepMind to building the field's main open-source tools). TransformerLens — the library used for almost all academic mechanistic interpretability research — was built by Nanda and directly motivated by the kind of analysis needed for this paper.

---

## Open Research Questions

1. **Does grokking happen in large language models?** The phenomenon has been studied in small models on structured tasks. Is there an analogous phenomenon in pretraining of large models — a phase transition where the model switches from memorization-like behavior to generalization?

2. **Can progress measures be generalized?** The paper's progress measures work because the correct algorithm is known (Fourier). Can you define progress measures for tasks where the correct algorithm is unknown?

3. **What triggers grokking in other domains?** Weight decay triggers grokking in modular arithmetic. What triggers late generalization in language models? Is there an analogous regularization mechanism in RLHF fine-tuning?

4. **Can grokking be induced deliberately?** If we understand the mechanism, can we accelerate it — designing training procedures that produce generalization faster, without the long memorization phase?

> **Open Thread**: Grokking represents a model "holding two solutions at once" — memorization and generalization — and eventually transitioning between them. This is philosophically reminiscent of deceptive alignment: a model that has learned to behave one way in training and another way in deployment. Whether there is a mechanistic connection — whether the same "two algorithm" structure underlies both grokking and deceptive alignment — is a deep open question.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Reproduce the grokking phenomenon on modular addition: train a one-layer transformer on $(a + b) \pmod{p}$ for $p = 113$, with a random 40% train split. Plot training loss and test accuracy over 50,000 steps. Identify the grokking transition. Verify that the model learns the Fourier algorithm by visualizing the embedding vectors using PCA or a Fourier basis projection.  
**Expected time**: 2–4 days  
**Skills**: Python, PyTorch

### Intermediate ⭐⭐⭐☆☆
Implement the restricted and excluded loss measures from the paper. Track both measures during training and verify that: (a) restricted loss decreases before grokking, (b) excluded loss is high throughout the memorization phase and drops during/after grokking, and (c) the gap between restricted loss and excluded loss is a reliable predictor of how soon grokking will occur.  
**Expected time**: 1–2 weeks  
**Skills**: Python, PyTorch, Fourier analysis

### Advanced ⭐⭐⭐⭐☆
Extend the grokking analysis to a different modular operation (e.g., multiplication, or a function over two-element tuples that is not modular arithmetic). Does the same two-algorithm structure appear? If not, what algorithm does the model learn? Can you define analogous Fourier-style progress measures for this task?  
**Expected time**: 4–8 weeks  
**Skills**: Python, PyTorch, mathematical analysis of the learned algorithm

---

## Personal Notes

*[Space for your own observations and questions.]*
