# Chapter 15 — Discovering Latent Knowledge in Language Models Without Supervision (2022)

## Citation

Burns, C., Ye, H., Klein, D., and Steinhardt, J. "Discovering Latent Knowledge in Language Models Without Supervision." *ICLR*, 2023 (arXiv 2022).  
[https://arxiv.org/abs/2212.03827](https://arxiv.org/abs/2212.03827)

---

## Central Question

Do language models have internal representations of truth that are distinct from what they say? And can we extract those representations without using labeled data?

---

## Motivation

Language models sometimes say false things. They hallucinate facts, express opinions they "don't believe," and can be prompted to produce confident-sounding misinformation. This raises a question: when a model says something false, does it *know* it's false?

The distinction matters enormously for AI safety. If a model genuinely doesn't have an internal truth representation — if it's just a pattern-matcher that produces plausible-sounding text without any underlying model of what's true — then detecting deception requires behavioral analysis. If it *does* have latent truth representations, then we might be able to extract them from the model's internals, independent of what the model chooses to say.

This paper asks whether such latent knowledge exists, and proposes a method for finding it.

---

## Core Idea

> **Big Idea**: A model that has latent knowledge of a fact should represent a statement differently from its negation — because one is true and one is false. We can find this truth-tracking representation without labeled data by searching for a linear direction in activation space that: (a) maps statements to one polarity and their negations to the other, and (b) is consistent across equivalent formulations of the same statement. This constraint — *contrast consistency* — allows unsupervised discovery of latent knowledge.

---

## Method

**The central observation**. Consider two activations: $\phi(x^+)$ for a statement $x^+$ ("The Earth orbits the Sun") and $\phi(x^-)$ for its negation $x^-$ ("The Sun orbits the Earth"). If the model has latent knowledge of this fact, there should be a direction $p$ in activation space such that $p \cdot \phi(x^+) > p \cdot \phi(x^-)$ (the true statement scores higher than the false one). Moreover, this should hold for any equivalent formulation of the same fact.

**Contrast-Consistent Search (CCS)**. Given a set of paired statements $(x^+, x^-)$ — a statement and its negation — find a linear probe $p$ and bias $b$ such that:

1. *Contrast consistency*: For each pair, $p \cdot \phi(x^+)$ and $p \cdot \phi(x^-)$ have opposite signs (one predicts "true," the other "false")
2. *Confidence*: The predictions are confident — not near 0.5

These two objectives can be combined into a loss function and minimized without any labeled data about which statement is actually true.

**Implementation**. The probe $p$ is trained by gradient descent on the CCS loss, applied to activations extracted from an intermediate layer of the language model (e.g., a mid-to-late layer of GPT-family models).

**Unsupervised nature**. CCS requires no labels. You only need pairs of contradictory statements — which can be generated automatically by negating any statement. This is a significant practical advantage: you don't need human annotators to label which statements are true.

---

## Key Findings

**Latent knowledge exists**. On a range of question-answering benchmarks (TruthfulQA, COPA, BoolQ, etc.), CCS probes trained on a model's activations achieve substantially better accuracy than random chance, and often competitive with supervised probes trained on labeled data. The model has representations that correlate with truth, even when its outputs don't.

**CCS outperforms zero-shot prompting**. Language models often perform poorly when prompted to identify true statements (they sometimes output false things confidently). CCS probes, extracting from the same model's internals, typically outperform the model's surface-level outputs on the same tasks.

**The probe generalizes across tasks**. A CCS probe trained on one set of statement types sometimes generalizes to different statement types — suggesting it is capturing a domain-general truth representation, not just a narrow statistical pattern.

**Different layers yield different accuracy**. Middle-to-late layers tend to have better truth representations than early layers. This is consistent with the general finding (Ch. 2, 7) that abstract semantic content is concentrated in later layers.

**The result holds across model families**. The authors test on multiple GPT-family models of different scales. Larger models tend to have better latent truth representations, but the relationship is not perfectly monotonic.

---

## Limitations

**Latent knowledge vs. statistical patterns**. A probe that achieves 75% accuracy on TruthfulQA might be extracting a genuine truth representation, or it might be detecting surface-level statistical patterns that happen to correlate with truth in the evaluation set. The paper attempts to distinguish these by testing generalization, but the distinction is inherently difficult to establish.

**The negation assumption**. CCS assumes that the negation of a true statement is false. This is usually true but not always — particularly for negations of false statements, or for nuanced claims where negation changes meaning in unexpected ways.

**Not robust to adversarial settings**. If a model were deliberately trying to hide its true beliefs — i.e., if it were deceptively aligned — it might learn to suppress the truth-tracking signal in its activations. CCS would then fail to find the latent knowledge.

**Supervised methods do better with labels**. When labeled data is available, supervised probing typically outperforms CCS. CCS's advantage is unsupervised discovery; it's not the best accuracy-maximizing approach.

---

## Criticisms

**The probe might not measure beliefs**. The probe finds a direction in activation space that correlates with truth. But "correlated with truth" is not the same as "representing truth." The direction might be capturing the model's training signal (it saw true statements more often), rather than a genuine belief.

**"Latent knowledge" is philosophically loaded**. The paper uses "knowledge" in the sense of a representation that tracks truth. Whether this constitutes "knowledge" in any philosophically meaningful sense — whether it implies that the model "believes" or "understands" anything — is a different question that the paper doesn't address.

**Generalizing beyond the evaluation tasks**. The tasks in the evaluation set are relatively simple binary true/false judgments. Whether latent knowledge probes work for nuanced factual claims, ethical judgments, or predictions is unknown.

---

## Connection to Previous Work

Discovering Latent Knowledge connects interpretability to the alignment problem in a new way. Previous chapters used interpretability to understand *what the model does* — what features it represents, what algorithms it runs. This chapter uses interpretability to ask *what the model believes* — a different and arguably more important question for alignment.

The metacognitive gap found in Ch. 13 (attribution graphs) provides an empirical complement: the arithmetic example shows a case where the model's outputs (chain of thought: "I used carry addition") don't reflect its internal computation (lookup tables). CCS probes look for a similar gap between stated beliefs and internal representations.

---

## Lasting Impact

Discovering Latent Knowledge is one of the most influential papers connecting interpretability to alignment. Its lasting contributions are:

1. **Framing**: The paper articulated the distinction between *what models say* and *what models know* in a way that makes it empirically testable. This distinction is central to the alignment problem.

2. **CCS method**: Contrast-consistent search has been widely replicated and extended. It is now a standard technique in the "eliciting latent knowledge" literature.

3. **Research agenda**: The paper launched an active research program at Anthropic and elsewhere on "eliciting latent knowledge" — trying to extract truthful responses from models by probing their internals rather than relying on their outputs.

> **Historical Note**: This paper directly influenced Anthropic's research agenda. The connection between "finding latent truth representations" and "detecting deceptive alignment" is obvious once you see it: if a deceptively aligned model has an internal representation of its "true goal" distinct from its stated behavior, probes like CCS might detect it. The paper energized work on internal representation monitoring as a safety technique.

---

## Open Research Questions

1. **Does CCS detect latent beliefs under deception?** If a model has been fine-tuned to hide its internal state — to have a large divergence between its activation patterns and its outputs — would CCS still recover the latent truth representation? This is the key safety-relevant question.

2. **How robust is latent knowledge to jailbreaking?** When a model is jailbroken (prompted to produce content it usually refuses), does its latent knowledge representation remain consistent, or does jailbreaking change the internal state as well as the output?

3. **Can CCS be extended to continuous claims?** The current method handles binary (true/false) statements. Can it be extended to scalar estimates (how confident is the model that X is true?)?

4. **Is latent knowledge causally relevant to outputs?** A probe that detects truth-correlated representations doesn't prove those representations *drive* the model's behavior. When the model says something false, is it ignoring the truth-tracking signal, or was the signal weak in that case?

> **Open Thread**: The deeper question behind Discovering Latent Knowledge is whether language models have something like *beliefs* — internal states that track the world, distinct from their behavioral outputs. If they do, then alignment requires aligning those internal states, not just the outputs. If they don't — if there's no internal truth tracker, only surface patterns — then the interpretability approach to alignment faces fundamental limits. The paper provides evidence that latent knowledge exists, but the deeper question of whether it constitutes beliefs in any meaningful sense remains open.

---

## Project Ideas

### Beginner ⭐⭐⭐☆☆
Implement a simplified CCS probe on a small language model. Collect activations for 200 pairs of (true statement, negation) from a factual QA dataset. Train a linear probe using the CCS loss. Measure accuracy on a held-out set. Compare to: (a) a randomly initialized probe, (b) a supervised probe trained on labeled data, (c) the model's direct zero-shot accuracy on the same questions.  
**Expected time**: 3–5 days  
**Skills**: Python, PyTorch, TransformerLens, basic probe training

### Intermediate ⭐⭐⭐☆☆
Test the generalization of CCS probes: train a CCS probe on factual claims about geography ("The capital of France is Paris") and test its accuracy on factual claims about history ("World War II ended in 1945"). Does the probe generalize? How much does the generalization accuracy drop compared to testing on in-distribution claims?  
**Expected time**: 1–3 weeks  
**Skills**: Python, PyTorch, TransformerLens, factual QA datasets

### Advanced ⭐⭐⭐⭐☆
Design a "deceptive fine-tuning" experiment: take a model, fine-tune it to give confident false answers on a specific topic (political claims, factual errors), and test whether CCS probes trained on the fine-tuned model still recover the truth-tracking signal from before fine-tuning. This tests whether latent knowledge survives alignment training that targets behavioral outputs rather than internal representations. What does the activation space look like before and after fine-tuning?  
**Expected time**: 6–12 weeks  
**Skills**: Python, PyTorch, TransformerLens, fine-tuning pipeline, CCS probing

---

## Personal Notes

*[Space for your own observations and questions.]*
