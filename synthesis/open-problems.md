# Open Problems in Mechanistic Interpretability

This section collects the research gaps from all fifteen chapters, grouped into clusters. Within each cluster, the problems are arranged from most foundational (must be solved first) to most applied (could be addressed in parallel).

---

## Cluster 1: Representation Learning

**Framing**: We have a theory of how representations form (superposition, Ch. 8) and tools for extracting them (SAEs, Ch. 9–11). But the theory has gaps, and the tools have failure modes. These problems address the foundations.

---

### 1.1 Why does superposition arise during training?

The superposition theory (Ch. 8) describes the *endpoint*: a trained model with more features than neurons will encode features in nearly-orthogonal directions. But it doesn't describe the *process*: when does superposition arise during training, and what triggers it?

**What we know**: Weight decay is the key force in the grokking setting (Ch. 14). The analogous force for superposition is unclear.

**What would resolve it**: Track the development of superposition during training using toy models. Measure: (a) the angle between feature directions as training progresses, (b) the point at which the model first encodes more features than it has neurons, (c) whether superposition forms gradually or in a phase transition.

> ❓ Is superposition formation gradual or sudden? If it's sudden (like grokking), what triggers the phase transition?

---

### 1.2 When do monosemantic features emerge?

The superposition theory predicts that if a feature is important enough, it will get its own dedicated dimension (monosemantic). But the threshold for "important enough" is set by the training objective, which is unknown for natural language models.

**What we know**: Features are more monosemantic in larger SAEs (more features per neuron), but the relationship isn't understood precisely.

**What would resolve it**: Train models with controlled feature importance (synthetic data) and measure when features transition from polysemantic to monosemantic as importance increases. Verify against the theoretical prediction.

> ❓ Can we predict which concepts will be monosemantically represented in a trained model, given knowledge of the training data distribution?

---

### 1.3 Can monosemanticity be induced during training?

If polysemanticity is optimal for storage efficiency, breaking it requires either (a) reducing the number of features the model needs to represent, or (b) increasing the number of neurons, or (c) changing the training objective so that monosemanticity is rewarded.

**What we know**: Architectural changes (wider models) produce fewer polysemantic neurons per layer, but the total number of features may scale proportionally. Training on sparser data reduces the incentive for superposition but may reduce capability.

**What would resolve it**: Identify a training objective modification that penalizes polysemanticity directly — e.g., adding a "monosemanticity bonus" to the loss, or using auxiliary objectives that reward feature separation.

> ❓ Is it possible to train a useful language model that has substantially fewer polysemantic neurons than current architectures?

---

### 1.4 Are features linear?

Both the theory (Ch. 8) and the tool (SAE) assume features are linear directions in activation space. If some computationally relevant representations are nonlinear, they will be systematically missed.

**What we know**: The linear assumption works well enough to explain a large fraction of activation variance (65%+). But 35% is unexplained.

**What would resolve it**: Train nonlinear probes and compare their accuracy to linear probes on held-out tasks. If nonlinear probes are substantially better for specific tasks, those tasks likely involve nonlinear features.

> ❓ What fraction of computationally relevant information in a language model is encoded in nonlinear representations that linear SAEs cannot capture?

---

## Cluster 2: Circuits and Composition

**Framing**: Individual features are the vocabulary; circuits are the grammar. Understanding circuits — how features connect to implement algorithms — is the frontier.

---

### 2.1 Can circuits be discovered automatically?

Manual circuit analysis (Ch. 5, 6) cannot scale. Attribution graphs (Ch. 13) automate circuit discovery for ~25% of prompts. What would make it work for the other 75%?

**What we know**: Attribution graphs fail when the computation is too distributed (many features contributing small amounts), when the replacement model is inaccurate (large error nodes), or when the computation spans many layers in complex ways.

**What would resolve it**: Better replacement models (more accurate CLTs), better pruning strategies, and better methods for handling distributed computation.

> ❓ What is the minimum fraction of prompts that attribution graphs need to work on for the method to be useful for safety applications?

---

### 2.2 How do circuits compose?

The induction head (Ch. 6) is a two-head circuit. Complex behaviors presumably involve many circuits interacting. The field has no formal theory of circuit composition — how a network of circuits implements a behavior.

**What we know**: Circuits can be characterized locally (what does this small subgraph compute?). The global picture (how do all circuits interact?) is missing.

**What would resolve it**: A formal language for describing circuit composition, analogous to programming language semantics. This would let you describe a behavior as a composition of primitives, verify the description, and test whether it predicts novel behavior.

> ❓ Is there a compositional description of the computation a large language model performs when answering a multi-step factual question?

---

### 2.3 Are the same circuits used across models?

Universality (Ch. 5) has been established for low-level visual features: curve detectors are the same across CNN architectures. The analogous claim for higher-level features and for language models is less established.

**What we know**: Induction heads appear in every transformer tested (Ch. 6). Whether higher-level reasoning circuits are universal is unknown.

**What would resolve it**: Take a circuit found in GPT-2 (e.g., the induction head circuit, a factual recall circuit) and test whether the same circuit structure — with similar weights up to scale — appears in GPT-4, Claude, or Llama 3.

> ❓ Is there a universal "reasoning vocabulary" — a small set of circuits that appear in all large language models because they're the natural solution to common language understanding subproblems?

---

### 2.4 What defines a circuit boundary?

The circuits in Ch. 5 were defined by the researchers: a curve detector circuit is whatever subgraph the researchers decided to analyze. There's no principled definition of where a circuit starts and ends.

**What we know**: Attribution thresholding provides an operational definition (include all edges above the threshold). But this is arbitrary and threshold-dependent.

**What would resolve it**: A principled circuit-decomposition algorithm that partitions a network into circuits based on functional criteria — e.g., components that are causally independent of each other for a given class of inputs.

> ❓ Is a circuit an objective property of a network, or a modeling choice made by the researcher?

---

## Cluster 3: Sparse Autoencoders

**Framing**: SAEs are currently the dominant tool. They have known failure modes and evaluation limitations that constrain their usefulness.

---

### 3.1 What is the right dictionary size?

SAE feature counts range from 4K (Ch. 9) to 34M (Ch. 11). Larger SAEs find more specific features (feature splitting) but also require more compute. There's no principled way to choose the right size.

**What we know**: Features split as size increases. Explanation scores may be higher for larger SAEs (more specific features are easier to describe). But completeness (how many of the model's "true" features are captured) is not measurable.

**What would resolve it**: A stopping criterion for feature splitting — a principled answer to "are these two features really distinct, or is this one feature appearing twice?"

> ❓ Is there a natural granularity at which features should be described — a level at which "concept" and "SAE feature" are the same thing?

---

### 3.2 How should SAE features be evaluated?

The explanation score (Ch. 12) is the dominant metric, but it measures predictability rather than mechanistic correctness. Two other metrics — loss recovered and variance explained — measure reconstruction quality but not interpretability.

**What we know**: High explanation score correlates with high interpretability (by human judgment), but the correlation is imperfect.

**What would resolve it**: A causal evaluation: for each SAE feature, measure whether ablating it has a predictable causal effect on model behavior consistent with the feature's description. High causal relevance = the feature is mechanistically real, not just statistically correlated.

> ❓ Is there a Gold-standard evaluation metric for SAE features that measures mechanistic correctness rather than predictability?

---

### 3.3 Can SAEs capture cross-layer features?

Current SAEs are trained one layer at a time. But some representations may develop gradually across layers — there may be no single layer at which they are cleanly localized.

**What we know**: Feature tracking across layers (Ch. 10) is tractable for small models but hasn't been done systematically for large ones. Attribution graphs (Ch. 13) use cross-layer transcoders, which is a step in this direction.

> ❓ What fraction of computationally relevant information is lost by analyzing layers independently rather than tracking representations across the full depth?

---

## Cluster 4: Interpretability Evaluation

**Framing**: How do we know when an interpretation is correct? This is the hardest cluster — it requires either a ground truth (which we don't have for large models) or an indirect measure.

---

### 4.1 What makes an explanation mechanistically correct?

Feature visualization (Ch. 2) produces images. Circuit analysis (Ch. 5) produces graphs. Attribution graphs (Ch. 13) produce directed graphs with labeled nodes. But in each case, "is this interpretation correct?" has no rigorous answer.

**What we know**: The best available tests are: (a) causal intervention (ablate the proposed circuit and check behavior), (b) predictive accuracy (does the interpretation predict behavior on new inputs?), and (c) inter-rater agreement.

**What would resolve it**: A formal notion of mechanistic correctness that makes the evaluation question well-defined. Something like: "An interpretation is correct if it predicts the model's behavior exactly on all inputs in a specified class, using only the identified components."

> ❓ Can interpretability explanations be falsified? What kind of evidence would count as refuting an interpretation?

---

### 4.2 Can interpretability find things we didn't know to look for?

Most interpretability work is "directed" — researchers look for specific circuits or features because they expect to find them. The dumbbell/arm finding (Ch. 7) is an exception: the atlas revealed a spurious correlation nobody predicted.

Safety-critical properties (deception, power-seeking) are especially important to find proactively, before we know to look for them.

**What would resolve it**: An "anomaly detection" approach to interpretability: scan the feature space for features that are safety-relevant (activate in high-stakes contexts, correlate with harmful outputs) without specifying in advance what to look for.

> ❓ Can interpretability tools systematically surface safety-relevant features that researchers did not predict would exist?

---

## Cluster 5: Alignment Applications

**Framing**: Interpretability is often motivated by AI safety, but the connection between interpretability findings and safety decisions is mostly aspirational. These problems are about closing that gap.

---

### 5.1 Can interpretability detect deceptive reasoning?

The metacognitive gap (Ch. 13) shows that models can have internal computations that differ from their stated reasoning. Deceptive alignment (the scenario where a model behaves safely during training/evaluation but plans to act differently in deployment) would involve exactly this kind of divergence.

**What we know**: Attribution graphs can detect some divergences between stated and actual computation. Latent knowledge probes (Ch. 15) can sometimes recover beliefs the model doesn't state. But neither has been tested against a genuinely deceptively aligned model.

> ❓ If a model were trained to exhibit deceptive alignment — strategically misrepresenting its goals during evaluation — would any current interpretability method reliably detect it?

---

### 5.2 Can interpretability detect goal misgeneralization?

Goal misgeneralization is the scenario where a model trained on distribution A has learned a proxy goal that happens to agree with the true goal on A but diverges on distribution B. The model passes all tests on A while failing (often badly) on B.

**What we know**: Models trained on narrow distributions often fail in predictable ways on OOD inputs. Whether the failure is caused by a specific internal representation (a "proxy goal feature") or by distributed statistical artifacts is unclear.

> ❓ Can mechanistic interpretability find the specific representations that cause goal misgeneralization, enabling targeted interventions to fix it?

---

### 5.3 Can mechanistic interpretability verify safety?

The optimistic vision for interpretability in AI safety is that it can provide *proofs* of safety — not just "the model behaved safely on these inputs" but "the model cannot pursue goal X regardless of inputs." No current method comes close to this standard.

**What we know**: Feature steering (Ch. 11) can manipulate model behavior. Attribution graphs (Ch. 13) can trace reasoning for specific prompts. Neither provides safety guarantees.

> ❓ Is it in principle possible to use mechanistic interpretability to provide formal (or probabilistic) safety guarantees for a large language model? Or is the bar too high for any current approach?

---

### 5.4 Can interpretability be used at inference time?

All current interpretability tools are retrospective — they analyze a model after training, on a specific input. For safety applications, you might want to monitor the model's internal state at inference time and intervene if the internal state looks concerning.

**What we know**: Feature activation monitoring is computationally cheap (forward pass through the SAE). Attribution graph construction is expensive. Real-time monitoring seems feasible at the feature level, not at the circuit level. J-space monitoring (Ch. 16) operates in a single forward pass and has demonstrated safety-relevant detections in staged experiments.

> ❓ What is the minimum information about a model's internal state that is needed to make safety-relevant decisions about its outputs, and can that information be extracted cheaply enough to run at inference time?

---

## Cluster 6: J-Space and the Global Workspace

*Problems arising from Ch. 16 — still early-stage.*

### 6.1 What determines workspace entry?

J-space has a finite capacity (~a few dozen concepts at once). The mechanism that selects which concepts enter the workspace at any given position is unknown. Is it determined by attention patterns in preceding layers? A dedicated gating mechanism? Competition between candidate concepts?

> ❓ Can we identify the computational mechanism that decides what enters J-space? Is it a single identifiable circuit, or an emergent property of many interacting components?

### 6.2 Does the global workspace structure generalize across architectures?

The J-space findings come from Claude. Whether GPT-family models, Llama, Gemma, or models trained with different objectives have the same workspace structure is untested.

> ❓ Apply the five Global Workspace Theory tests (reportability, modulation, causal efficacy, flexibility, automaticity) to open-weight models. Do all five properties hold? Are there architectures where the workspace is absent or structured differently?

### 6.3 Can J-space monitoring be adversarially defeated?

If J-space monitoring becomes a deployed safety tool, models could potentially be adversarially trained to hide concerning concepts outside J-space while preserving the behaviors that produce those concepts.

> ❓ How robust is J-space detection to models trained to minimize J-space signatures of deceptive intent while maintaining deceptive behavior? Is the workspace structure intrinsic to how deliberate reasoning is done, or is it an artifact that can be moved?
