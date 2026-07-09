# Chapter 12 — Language Models Can Explain Neurons in Language Models (2023)

## Citation

Bills, S., Cammarata, N., Mossing, D., Tillman, H., Gao, L., Goh, G., Sutskever, I., Leike, J., Wu, J., and Saunders, W. "Language Models Can Explain Neurons in Language Models." *OpenAI*, 2023.  
[https://openaipublic.blob.core.windows.net/neuron-explainer/paper/index.html](https://openaipublic.blob.core.windows.net/neuron-explainer/paper/index.html)

---

## Central Question

Can a language model (GPT-4) automatically generate natural-language descriptions of what neurons in a smaller language model (GPT-2) detect? And can those descriptions be evaluated rigorously rather than just shown to humans for subjective assessment?

---

## Motivation

Feature visualization (Ch. 2) and circuit analysis (Ch. 5, 6) are manually intensive. You can only analyze as many neurons as your team can look at by hand. If mechanistic interpretability is going to scale to large models with millions of neurons, it needs automation.

The insight: language models are very good at pattern recognition and natural language generation. If you show GPT-4 a list of text sequences that activated a GPT-2 neuron, GPT-4 can write a hypothesis about what concept the neuron is detecting. More importantly, that hypothesis can be *tested* — you can ask GPT-4 to predict which new sequences will activate the neuron, and compare to the actual activations.

This converts a qualitative human judgment ("does this description make sense?") into a quantitative score ("how well does this description predict future activations?").

---

## Core Idea

> **Big Idea**: The interpretability evaluation problem — "does this explanation of a neuron describe what the neuron actually does?" — can be formalized as a *prediction problem*. A good explanation should predict when the neuron fires. GPT-4 can generate hypotheses; those hypotheses can be tested automatically; the result is a quantitative score (the "explanation score") that measures how interpretable a neuron is.

---

## Method

**Three-step pipeline**:

**Step 1 — Generate explanation**. For a target neuron in GPT-2:
1. Sample the 20 text sequences that most strongly activate the neuron
2. Show these sequences to GPT-4 with the activation pattern highlighted (which tokens in each sequence activated the neuron most)
3. Ask GPT-4 to write a short natural-language description of the concept the neuron is detecting

Example prompt: *"You are analyzing neurons in a neural network. Below are 20 text sequences where a neuron fired. The tokens that activated the neuron are highlighted. Write a brief explanation of what concept this neuron detects."*

Example output: *"This neuron detects sports-related statistical language, especially when numbers appear in the context of athletic performance metrics or game scores."*

**Step 2 — Score explanation**. For the same neuron:
1. Sample a held-out set of text sequences (not shown to GPT-4 when generating the explanation)
2. Ask GPT-4 (acting as a simulator) to predict, for each sequence, whether the neuron would fire on each token
3. Compute the correlation between GPT-4's predictions and the actual neuron activations

This is the *explanation score* — ranging from -1 to 1, where higher means the explanation better predicts neuron behavior.

**Step 3 — Interpret the score**. An explanation score of 0.5 means that GPT-4's predictions (derived from the natural-language description) correlate 0.5 with the neuron's actual behavior. This is much weaker than perfect prediction (score = 1.0) — it's more like a loose-fit hypothesis than a mechanistic account.

**Scale**. The paper applied this pipeline to all 307,200 neurons in GPT-2 XL (though the model they focus on most is GPT-2). For each neuron: 5 minutes of GPT-4 inference (generation + simulation), producing explanation scores for the entire model.

---

## Key Findings

**The pipeline works for many neurons**. Many GPT-2 neurons have explanation scores ≥ 0.5, indicating that GPT-4's descriptions predict their behavior moderately well. These neurons are interpretable in the sense that their behavior can be partially described in natural language.

**Most neurons score lower than expected**. The median explanation score is surprisingly low — many neurons produce descriptions that are only weakly predictive of future behavior. This is consistent with polysemanticity: if a neuron detects multiple unrelated concepts, no single description will capture all of them.

**Some neurons have high explanation scores**. A subset of neurons have scores > 0.8, indicating that GPT-4's description captures most of their behavior. These are the most monosemantic neurons.

**GPT-4 generates surprisingly specific descriptions**. The descriptions are often detailed and conceptually nuanced — not just "this neuron detects numbers" but "this neuron detects numbers appearing in sports statistics contexts, especially when preceded by athlete names."

**Explanation quality varies by layer**. Neurons in later layers of GPT-2 tend to have higher explanation scores than neurons in early layers. This matches the feature visualization finding that later layers contain more semantic content.

**Coverage of the full model**. By applying the pipeline to every neuron, the paper produces the first complete "neuron atlas" for a language model — a database of natural-language descriptions for all neurons, with associated quality scores.

---

## Limitations

**The explanation score is an imperfect proxy for interpretability**. A neuron with a high explanation score has a good GPT-4 description that predicts its behavior. But GPT-4 might be confabulating a plausible-sounding description that happens to correlate with the data without actually capturing the true mechanism. Correlation is not causation: the description might succeed by exploiting statistical regularities that aren't conceptually meaningful.

**GPT-4 as both generator and evaluator**. The same model generates the explanation and evaluates it (via the simulation step). This introduces a potential circularity: GPT-4 may generate explanations that are easy for GPT-4 to evaluate, regardless of whether those explanations are truly mechanistically correct.

**Neurons, not features**. The pipeline operates on individual neurons, which are polysemantic. A high explanation score for a polysemantic neuron means GPT-4 found a description that partially captures the neuron's behavior — but the description may miss significant portions. The SAE approach (Ch. 9) addresses polysemanticity directly by working in the feature basis.

**GPT-2 is not GPT-4**. The paper analyzes GPT-2 neurons. Whether the same pipeline applied to GPT-4 or Claude would produce similarly interpretable results is unknown. (GPT-2 is far simpler and smaller.)

---

## Criticisms

**Explains but doesn't understand**. A neuron description that predicts activations tells you *what* a neuron responds to, but not *how* it produces its response or *why* it matters computationally. The explanation score is a measure of behavioral correlation, not of mechanistic understanding.

**The bar is low**. An explanation score of 0.5 means 50% correlation between GPT-4 predictions and neuron behavior. This is better than chance, but far from the precision you'd want for safety-relevant applications. If you're trying to detect whether a model is planning something dangerous, a 50% accurate description of the relevant neurons is not enough.

**Automation does not equal insight**. The paper automates the generation of neuron descriptions, but automation doesn't necessarily produce better descriptions than careful human analysis. It produces *more* descriptions, faster — but the quality at any given neuron may be lower than what a careful human analysis of the same neuron would find.

---

## Connection to Previous Work

This paper solves the evaluation problem that Ch. 9 (Towards Monosemanticity) left implicit. Ch. 9's features were evaluated by humans looking at examples — a process that doesn't scale and that is subjective. The explanation score from this paper provides a scalable, quantitative alternative.

The paper also applies to neurons rather than SAE features. This makes it directly applicable to models without SAE training — you can evaluate the interpretability of any language model's neurons without training an SAE first.

---

## Lasting Impact

The explanation score has become a standard metric in mechanistic interpretability. Every major SAE paper since 2023 uses some version of automated explanation scoring — generate a description with a capable LLM, test the description's predictive accuracy, report the score. The methodology introduced here is the foundation.

> **Historical Note**: This paper marked OpenAI's most substantial contribution to mechanistic interpretability research. It came at a time when the field was dominated by Anthropic (circuits thread, SAEs) and academic groups. The OpenAI team's contribution was methodological: not a new technique for finding features, but a new way of evaluating whether the features found are any good.

---

## Open Research Questions

1. **Can explanation scores be improved?** The pipeline uses GPT-4 for both generation and simulation. Using different models for the two steps (to reduce circularity) or using more sophisticated prompts might improve scores.

2. **What is the relationship between explanation score and causal relevance?** A neuron with a high explanation score is predictable from its description — but is it *important*? Does a high explanation score predict that ablating the neuron will have a significant effect on model behavior?

3. **Can the pipeline detect polysemanticity automatically?** A polysemantic neuron might have a low explanation score because no single description captures all its behaviors. Can we develop a "multi-description" variant that generates multiple hypotheses and tests each one separately?

4. **How does explanation quality correlate with safety relevance?** The most safety-relevant features might not be the most interpretable. Power-seeking or deceptive features might be distributed across many neurons in ways that produce low explanation scores. Does the pipeline systematically miss safety-relevant representations?

> **Open Thread**: Automated explanation scoring measures whether a description *predicts* neuron behavior. But there's a deeper question: does the description *explain* the behavior in the mechanistic sense? A description might correctly predict when a neuron fires without capturing the algorithm the neuron implements. The gap between "predictive description" and "mechanistic explanation" is the central unsolved problem of automated interpretability.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Implement a simplified version of the explanation scoring pipeline: for 20 neurons in GPT-2 (using TransformerLens), collect the top 10 activating examples for each neuron, write a description yourself (not using GPT-4), then test that description by predicting activations on a held-out set. Compare your prediction accuracy to chance. What fraction of neurons can you describe with >0.5 correlation?  
**Expected time**: 2–4 days  
**Skills**: Python, TransformerLens

### Intermediate ⭐⭐⭐☆☆
Implement the full Bills et al. pipeline for GPT-2 using a capable LLM for both generation and simulation (can use Claude or GPT-4 API). Apply to 200 randomly sampled neurons. Compute the explanation score distribution. What fraction have scores > 0.5? > 0.7? Compare the score distribution for early, middle, and late layers.  
**Expected time**: 2–3 weeks  
**Skills**: Python, TransformerLens, API access to GPT-4 or Claude

### Advanced ⭐⭐⭐⭐☆
Compare explanation scores for (a) raw neurons and (b) SAE features trained on the same model. For the same "information space" (the activations of a specific layer), does the SAE decomposition produce features with higher explanation scores than the original neurons? Measure this for at least 500 neurons and 500 SAE features, using the same evaluation protocol. Quantify the improvement (if any) from SAE decomposition.  
**Expected time**: 4–8 weeks  
**Skills**: Python, TransformerLens, SAELens, LLM API access

---

## Personal Notes

*[Space for your own observations and questions.]*
