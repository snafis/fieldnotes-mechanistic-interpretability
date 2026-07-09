# Research Directions: Concrete Project Ideas by Theme

This section organizes project ideas across the handbook by research theme rather than by individual paper. Each direction includes a brief motivation, a concrete starting point, and a difficulty rating.

---

## How to use this section

Each direction is a possible research thread — not a single experiment but a sequence of experiments that could span a semester, a thesis, or a research agenda. The "entry point" is a concrete first experiment; the "extension" is where you'd go next.

The difficulty ratings follow the same scale as the individual chapter project ideas:
- ⭐ = beginner (weekend)
- ⭐⭐ = 1–2 weeks
- ⭐⭐⭐ = 2–6 weeks
- ⭐⭐⭐⭐ = 1–3 months
- ⭐⭐⭐⭐⭐ = PhD-level

---

## Direction 1: Understanding Superposition Dynamics ⭐⭐⭐–⭐⭐⭐⭐⭐

**Motivation**: Toy Models of Superposition (Ch. 8) describes the endpoint of superposition but not how it forms during training. Understanding the dynamics could enable training interventions.

**Entry point** ⭐⭐⭐: Reproduce the toy model experiments from Ch. 8. Track the angle between feature directions throughout training. Plot: how does the "polytope structure" form? Does it happen gradually, or is there a phase transition?

**Extension** ⭐⭐⭐⭐: Test the effect of different regularizers on superposition formation. Try: L2 weight decay, L1 weight decay, dropout, spectral normalization. Which regularizers produce more monosemantic representations, and at what cost to performance?

**Research frontier** ⭐⭐⭐⭐⭐: Generalize beyond toy models. Train small language models with controlled training data (so you know the "true" features the model should represent) and track superposition formation during pretraining. Can you identify the training step at which superposition forms? Does it correlate with any observable training metric (loss, gradient norm)?

**Skills**: Python, PyTorch, linear algebra

---

## Direction 2: SAE Architecture Benchmarking ⭐⭐–⭐⭐⭐⭐

**Motivation**: Three main SAE architectures exist (standard L1, TopK, JumpReLU/Gated). There is no systematic comparison across tasks and models. The field uses different architectures based on convention rather than evidence.

**Entry point** ⭐⭐: Implement or use SAELens to train all three architectures on the same layer of GPT-2 small with the same compute budget. Measure: (a) loss recovered, (b) number of dead features, (c) explanation score on 100 random features.

**Extension** ⭐⭐⭐: Repeat across three layers (early, middle, late) and test whether the optimal architecture changes by layer. Do middle-layer features (which tend to be more abstract) respond differently to architecture choices than early-layer features?

**Research frontier** ⭐⭐⭐⭐: Scale to a larger model (Pythia 2.8B or similar). Compare not just reconstruction quality but feature *stability*: train each architecture 5 times with different random seeds. Are the same features found across seeds? Does TopK produce more stable features than L1?

**Skills**: Python, SAELens, GPU access

---

## Direction 3: Automated Circuit Discovery ⭐⭐⭐–⭐⭐⭐⭐⭐

**Motivation**: Manual circuit analysis (Ch. 5) is infeasible at scale. Attribution graphs (Ch. 13) work for 25% of prompts. Building better automated circuit discovery would be a major field advance.

**Entry point** ⭐⭐⭐: Take a small transformer on a structured task (Indirect Object Identification, from the ARENA curriculum). Use activation patching to identify which attention heads are causally important. Compare to the circuits described in the IOI paper. How well does automated patching recover the manually identified circuit?

**Extension** ⭐⭐⭐⭐: Implement a simplified attribution graph for a two-hop factual recall task. Train a lightweight replacement model (or use SAE features as proxies). Build the graph, verify by clamping intermediate features, and report on: (a) how well the attribution graph explains the computation, (b) what fraction of prompts it works on.

**Research frontier** ⭐⭐⭐⭐⭐: Extend to attention heads. The Lindsey et al. attribution graph (Ch. 13) uses the original model's attention patterns without modification. Building a replacement model for attention mechanisms — that can be analyzed in the same way as MLP features — would substantially expand the coverage of attribution graphs.

**Skills**: Python, TransformerLens, SAELens, research-level work

---

## Direction 4: Latent Knowledge Probing ⭐⭐–⭐⭐⭐⭐

**Motivation**: Discovering Latent Knowledge (Ch. 15) established that CCS probes extract truth-tracking representations. The robustness of this result — across tasks, models, and adversarial conditions — is underexplored.

**Entry point** ⭐⭐: Implement CCS probing on a mid-size language model. Test on three different domains (geography, history, science). Report explanation scores. Compare CCS accuracy to: (a) zero-shot prompting, (b) supervised probe.

**Extension** ⭐⭐⭐: Test CCS under distribution shift. Train CCS on domain A (e.g., geography), test on domain B (e.g., historical events). How much does accuracy drop? Is the probe finding a general truth representation or a domain-specific statistical pattern?

**Research frontier** ⭐⭐⭐⭐: Design a "deceptive fine-tuning" experiment. Fine-tune a model to consistently give wrong answers on a specific topic. Test whether CCS probes trained on the fine-tuned model recover the (now-suppressed) correct answers from the model's internals. This is a controlled simulation of deceptive alignment.

**Skills**: Python, TransformerLens, fine-tuning pipeline

---

## Direction 5: Safety Feature Monitoring ⭐⭐⭐–⭐⭐⭐⭐⭐

**Motivation**: Scaling Monosemanticity (Ch. 11) identified features for deception, power-seeking, sycophancy, and dangerous content. Whether these features can be used for real-time safety monitoring is the most direct alignment application of the SAE program.

**Entry point** ⭐⭐⭐: Using a public SAE trained on an open-weight model (e.g., Gemma or Llama 3 with Eleuther SAEs), identify features that activate on safety-relevant content. Curate a set of "safety feature candidates" and test their activation rates on: (a) benign prompts, (b) adversarially crafted harmful prompts, (c) jailbroken prompts. How sensitive and specific are the features?

**Extension** ⭐⭐⭐⭐: Design a classifier that flags potentially unsafe outputs by monitoring the activation of safety-relevant SAE features at inference time. Test precision-recall on a labeled dataset of safe vs. unsafe model outputs. Compare to a purely behavioral classifier (trained on input/output pairs). Does monitoring internals add information beyond what the output contains?

**Research frontier** ⭐⭐⭐⭐⭐: Test whether safety features can detect jailbreaks that bypass output-level classifiers. If a model is jailbroken to produce harmful content while keeping its chain-of-thought innocuous, do the safety features in the residual stream still show elevated activation? This would establish whether internal monitoring is more robust to jailbreaks than output monitoring.

**Skills**: Python, SAELens, safety evaluation datasets, GPU access

---

## Direction 6: Grokking as a Mechanistic Science Template ⭐⭐–⭐⭐⭐⭐

**Motivation**: Progress Measures for Grokking (Ch. 14) demonstrated that mechanistic interpretability can explain a training phenomenon from first principles. Extending this template to other phenomena would establish mechanistic science as a general method.

**Entry point** ⭐⭐: Reproduce grokking on modular addition with Ch. 14's exact setup. Implement and track both progress measures (restricted and excluded loss). Verify that restricted loss improves before grokking is visible in test accuracy.

**Extension** ⭐⭐⭐: Test whether grokking-like phenomena occur on non-mathematical tasks. Train a small transformer on a synthetic grammar rule (e.g., detect whether a sentence follows subject-verb agreement). Does the model undergo late generalization? What algorithm does it learn?

**Research frontier** ⭐⭐⭐⭐: Investigate whether pretraining of large language models involves a "grokking" phase transition — a point at which the model transitions from surface-pattern matching to algorithmic computation. Design a test: pick a task that could be solved by memorization or by algorithm (e.g., modular arithmetic in the training corpus), and look for a phase transition in the model's ability to handle OOD variants of that task.

**Skills**: Python, PyTorch, TransformerLens

---

## Direction 7: Cross-Architecture Feature Universality ⭐⭐⭐–⭐⭐⭐⭐⭐

**Motivation**: The universality hypothesis (Ch. 5) has been established for low-level visual features. Whether it extends to language features and to higher-level reasoning is unknown.

**Entry point** ⭐⭐⭐: Find induction heads (Ch. 6) in three different transformer architectures (GPT-2, Pythia, and a recent architecture of your choice). Measure: do the induction heads have the same positional attention pattern? The same $W_{QK}$ matrix (up to rotation)? The same composition with the preceding layer?

**Extension** ⭐⭐⭐⭐: Train SAEs on the same layer of three different models trained from scratch on the same data. Measure: what fraction of feature pairs (one from each model) have cosine similarity > 0.9? Are the semantically similar feature pairs also geometrically similar (same SAE decoder direction)?

**Research frontier** ⭐⭐⭐⭐⭐: Design a "knowledge transplant" experiment: identify a circuit in GPT-2 that implements a specific behavior (e.g., subject-verb agreement). Try to inject the same circuit weights into a different model architecture. Does the transplanted circuit work? Does the host model's behavior change as predicted?

**Skills**: Python, TransformerLens, multi-model training, research-level work

---

## Direction 8: Evaluation Methodology for Mechanistic Interpretability ⭐⭐⭐–⭐⭐⭐⭐

**Motivation**: The field lacks rigorous evaluation metrics. Explanation score is the best available measure, but it measures predictability rather than mechanistic correctness. Developing better evaluation methodology is a contribution to the field's infrastructure.

**Entry point** ⭐⭐⭐: Compare three evaluation approaches for the same set of 50 SAE features: (a) explanation score (Ch. 12), (b) ablation effect (how much does removing the feature change model behavior?), (c) causal steering (does clamping the feature produce the predicted change in behavior?). What is the correlation between these metrics? Do high-scoring features on one metric score high on all?

**Extension** ⭐⭐⭐⭐: Design a "ground truth" benchmark. Take a synthetic model with known features (trained on synthetic data with explicit feature labels). Apply SAE extraction and evaluate whether the SAE features correspond to the true features. This gives a ground truth for the evaluation question that you don't have for real models.

**Research frontier** ⭐⭐⭐⭐: Propose and test a formal definition of "mechanistic correctness" for an interpretation of a neural network behavior. The definition should be: (a) operationalizable (you can measure whether an interpretation satisfies it), (b) informative (satisfying it tells you something useful about the model), (c) not trivially satisfied. Implement the definition and report which existing interpretations in the literature pass.

**Skills**: Python, TransformerLens, SAELens, formal methods

---

## Recommended starting sequence for a new researcher

If you're entering the field and want to build practical skills while contributing to open problems:

1. **Week 1–2**: Reproduce grokking (Direction 6, entry point). Builds familiarity with TransformerLens and the research loop.
2. **Week 3–4**: Find induction heads and verify their behavior (Ch. 5 Beginner project or Direction 7 entry point). Builds circuit analysis skills.
3. **Month 2**: Train and inspect an SAE on GPT-2 small (Ch. 9 Beginner project). Builds SAE intuition.
4. **Month 3**: Pick one of the intermediate directions above based on your interests. Run the entry-point experiment and write up the results.
5. **Month 4+**: Pursue the extension. At this point you've touched all the main tools and can make an independent research decision.

The approximate time investment to get research-capable: 3–4 months of focused work.
