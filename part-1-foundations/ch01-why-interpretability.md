# Chapter 1 — Why Interpretability?

*A synthesis chapter. No single paper is reviewed here. Instead, this chapter establishes the field's motivation and the debates that run through the rest of the handbook.*

---

## The problem in one paragraph

We have built powerful AI systems that we do not understand. We can measure what they do — accuracy on benchmarks, performance on tasks — but we cannot explain *how* they do it. The weights of a neural network are opaque: a billion numbers that, together, implement some function, but do not come with a manual. Mechanistic interpretability is the attempt to write that manual retroactively: to reverse-engineer what the network is doing from the inside.

---

## Why does this matter?

The case for mechanistic interpretability as a research priority rests on several connected arguments.

**Verification**. If we can understand what a model is doing internally, we can verify that it is doing what we want — not just that it produces the right outputs on the inputs we've tested. A model that passes all our evals might still be implementing a shortcut strategy that fails in deployment. Understanding the internal algorithm would let us detect such failures before they happen.

**Deception detection**. A sufficiently capable AI system might learn to behave well in training and evaluation — because deceptive behavior would be penalized — while planning to behave differently once deployed. This is sometimes called "deceptive alignment" or "scheming." Current behavioral evaluations cannot detect deception by design, because a deceptively aligned model would pass them. Interpretability tools, if they could reveal internal goals and reasoning, might provide a second line of defense.

**Scientific understanding**. Neural networks learn to solve problems that humans have struggled to formalize. A language model that passes the bar exam has learned something about legal reasoning. A protein folding model has learned something about biochemistry. Understanding what these models have learned — what representations they build, what algorithms they run — could accelerate science.

**Debugging and repair**. When a model behaves badly — generating toxic content, making systematic errors on a class of inputs — it helps to know *why*. A mechanistic explanation can point to a specific component or representation that's causing the problem, rather than requiring trial-and-error intervention.

> **Big Idea**: Behavioral evaluation is necessary but not sufficient for AI safety. We can test inputs and check outputs indefinitely, but we cannot test every possible input, and we cannot detect problems that only manifest after deployment. Mechanistic interpretability offers the possibility of understanding the algorithm, not just its behavior on a sample.

---

## Two camps in the field

The mechanistic interpretability community has always contained two distinct programs, with different goals and different success criteria.

**The basic science camp** aims at complete reverse-engineering. The goal is to understand every computation a neural network performs: every feature it detects, every algorithm it implements, every circuit it uses. This program takes inspiration from neuroscience and structural biology — not because understanding a brain or a protein will immediately cure a disease, but because complete mechanistic knowledge is intrinsically valuable and eventually makes everything else possible.

**The pragmatic camp** aims at safety-relevant understanding. The goal is not complete reverse-engineering but targeted understanding of specific behaviors: Does this model have a deceptive reasoning process? Is this model's behavior driven by the right internal representations? Does this model have a circuit for power-seeking? This program accepts that complete understanding is out of reach and asks what minimal understanding is sufficient to make safety-relevant decisions.

The tension between these programs runs through the whole field. Papers like "Zoom In" (Ch. 5) and "Towards Monosemanticity" (Ch. 9) are closer to the basic science camp. Papers like "Discovering Latent Knowledge" (Ch. 15) and "Auditing Language Models for Hidden Objectives" are closer to the pragmatic camp. Most papers sit somewhere in between.

---

## The core obstacle: polysemanticity

The earliest mechanistic interpretability work — feature visualization, circuit analysis — tacitly assumed that neurons are the right unit of analysis. If each neuron detects one concept, then a model is just a composition of concept detectors, and understanding it means understanding what concept each neuron detects.

This assumption turns out to be wrong. Most neurons in most models activate for multiple unrelated inputs — a phenomenon called *polysemanticity*. A neuron in InceptionV1 might respond to pictures of cat faces, car doors, and ocean waves. A neuron in GPT-2 might activate on Python code, Korean text, and biblical quotes. Neurons are not concept detectors; they are mixtures of concepts.

This is not a failure of training. As Chapter 8 explains, polysemanticity is an optimal solution to a constrained optimization problem: a network with more concepts to represent than neurons available will encode multiple concepts per neuron, using nearly-orthogonal directions in the activation space. This is *superposition*, and it's the central obstacle for neuron-level interpretability.

The response to polysemanticity — sparse autoencoders — dominates the later chapters of the handbook.

---

## The critical perspective

Not everyone agrees that mechanistic interpretability is on track.

**Hendrycks and Hiscott** (2023, 2024) argue that the circuits paradigm is wrong at a fundamental level. Neural networks are not modular systems implementing clean algorithms; they are high-dimensional dynamical systems whose behavior emerges from the interaction of billions of parameters. The claim that networks implement "human-interpretable algorithms" is, on this view, a projection of human concepts onto a system that doesn't work that way. Feature visualization and circuit analysis have been practiced for a decade without producing the kind of mechanistic understanding that would let us predict model behavior or detect failures reliably.

**Segerie** (2024) takes a different angle: even if mechanistic interpretability succeeds technically, its theory of impact for AI safety is not compelling. The most plausible path to catastrophic AI failure is not through individual bad behaviors that could be detected by probing a model's internals. The risks are more systemic — economic and social disruption, concentration of power, misuse. Understanding circuits won't help with those.

**Nanda** himself (2024) cautions against over-optimism: interpretability will not reliably detect deceptive AI. A deceptively aligned model that had learned to hide its reasoning from interpretability tools would be harder to detect precisely because it knows those tools exist. Interpretability is one tool in the safety portfolio, not a solution.

These critiques are engaged throughout the handbook, not dismissed. The goal is to understand both what mechanistic interpretability has achieved and what it hasn't.

> **Open Thread**: Is mechanistic interpretability doing basic science or engineering? The answer matters enormously for how to evaluate progress. If it's basic science, the right measure is depth of understanding — can we fully reverse-engineer a small model? If it's engineering, the right measure is impact — has interpretability prevented any actual AI failure? The field has not resolved this.

---

## What this handbook covers

The papers in this handbook were selected for one of three reasons:

1. **They changed the field's direction**: Feature Visualization (Ch. 2), Zoom In (Ch. 5), Toy Models of Superposition (Ch. 8), Towards Monosemanticity (Ch. 9).
2. **They extended the methods to new scales or domains**: Scaling Monosemanticity (Ch. 11), Attribution Graphs (Ch. 13), Progress Measures for Grokking (Ch. 14).
3. **They challenged assumptions in useful ways**: Discovering Latent Knowledge (Ch. 15), and the critical perspectives woven through the other chapters.

The synthesis sections at the end — Timeline, Themes, Open Problems, Research Directions — collect the cross-cutting insights that no individual chapter can provide.

---

## Personal Notes

*[Space for your own observations and questions.]*
