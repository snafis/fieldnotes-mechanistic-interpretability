# Timeline: The Evolution of Mechanistic Interpretability

This section traces the field's intellectual history — not paper by paper, but as a sequence of questions, each forcing the next.

---

## 2009–2014: The question is "what?"

**The first question**: What does a neural network learn?

Deep networks were achieving state-of-the-art results on image recognition by 2012 (AlexNet), but nobody understood why. The features they learned were opaque. The first wave of interpretability work asked the most basic question: *what does each part of the network detect?*

Activation maximization (Erhan et al., 2009; Simonyan et al., 2014) established that gradient ascent on the input could synthesize a neuron's "preferred stimulus." The technique was borrowed from computational neuroscience — where researchers did similar things to characterize the responses of biological neurons.

The core finding: deep networks learn hierarchical features. Early layers detect edges and textures; middle layers detect object parts; late layers detect whole objects and semantic categories. This was consistent with the long-running hypothesis in neuroscience that the visual cortex is hierarchically organized.

**What was left unsolved**: Knowing *what* neurons detect says nothing about *how* they compute their responses. Feature visualization is a catalog, not an explanation.

---

## 2015–2019: Making the catalog visible

**The second question**: Can we make what networks have learned accessible and reproducible?

DeepDream (2015) made feature visualization culturally visible — the haunting, distorted images of animals and faces in clouds captivated the public. Feature Visualization (Olah et al., 2017) transformed the technique into a scientific method, with principled regularization and a clear experimental framework.

Activation Atlases (Carter et al., 2019) went further: rather than individual neurons, they mapped the topology of an entire layer's activation space. The atlas revealed that concept-space has geography — similar concepts cluster together, and the spatial structure of the map mirrors the conceptual structure of the domain.

OpenAI Microscope (2021) built on these tools to create a public catalog of what neurons in standard vision models detect. This was the first time the entire neuron vocabulary of several models was systematically documented and made searchable.

**Key pattern**: Interpretability in this era was about visibility. Making the invisible visible. Turning weights into images. The tools were descriptive, not explanatory.

**Observation at the end of this era**: Many neurons are polysemantic. A single neuron activates for pictures of cat faces, car doors, and ocean waves. This was observed repeatedly but never explained. It was treated as a quirk of neural network training rather than a fundamental property.

---

## 2020: The algorithmic turn

**The third question**: Do neural networks implement recognizable algorithms, not just detect features?

Zoom In (Olah et al., 2020) introduced the circuits paradigm. The core claim: neurons don't just detect things — they compose into circuits, and circuits implement algorithms. A curve detector in layer 3 is not just a neuron that fires on curves; it is the output of a small computational graph that computes the presence of a smooth curve from oriented edge detectors.

The circuits thread extended this to transformers. The mathematical framework for transformer circuits (Elhage et al., 2021) gave researchers the vocabulary to analyze attention mechanisms. The induction head (Olsson et al., 2022) was the first complete circuit found in a transformer: a two-layer attention mechanism that implements "repeat after me" and underlies in-context learning.

**What changed**: The field shifted from describing representations (what does this neuron detect?) to describing computation (what algorithm does this circuit implement?). This was the transition from observational science to mechanistic science.

**What was left unsolved**: Circuit analysis was manually intensive. A team of expert researchers spent months analyzing one circuit. The method could not scale to large models with millions of parameters.

---

## 2022: The theoretical breakthrough

**The fourth question**: Why is polysemanticity everywhere?

Toy Models of Superposition (Elhage et al., 2022) finally answered the question that had been waiting since DeepDream: why do neurons detect multiple unrelated concepts?

The answer: because there are more concepts than neurons. If a network needs to represent $n$ features but only has $m < n$ neurons, the optimal solution is to encode multiple features per neuron using nearly-orthogonal directions in the activation space. This is *superposition*. Polysemanticity is not noise — it's optimal storage.

This reframing was decisive. Polysemanticity was no longer a quirk to route around; it was a fundamental property of efficient representation. And it came with a solution: if features are directions in activation space, then sparse dictionary learning should recover them.

**What changed**: The field had a theory for why things were hard, and the theory came with a proposed solution.

---

## 2023: The practical solution

**The fifth question**: Can we recover the underlying features from a polysemantic model?

Towards Monosemanticity (Bricken et al., 2023) answered yes — in a one-layer model. Sparse autoencoders, trained on MLP activations, recovered monosemantic features that the polysemantic neurons were mixing. The recovered features were interpretable, multilingual, and composable.

Language Models Can Explain Neurons (Bills et al., 2023) solved the evaluation problem: how do you know if a feature description is correct? By asking a language model to predict future activations based on the description, and measuring prediction accuracy. The "explanation score" became the standard metric.

Progress Measures for Grokking (Nanda et al., 2023) showed that mechanistic interpretability could do science, not just description: by fully reverse-engineering a small model's algorithm, it explained a training phenomenon (grokking) that had been mysterious. The field had its first proof of concept for "mechanistic science."

Discovering Latent Knowledge (Burns et al., 2022/2023) connected interpretability to alignment in a new way: the question was not "what does the model represent?" but "what does the model *believe*?" Latent knowledge probes extract truth-tracking representations that are distinct from what the model outputs.

**What changed**: SAEs became the dominant tool. Circuit analysis began to merge with feature analysis. The field developed quantitative evaluation metrics for the first time.

---

## 2024: The scale question answered

**The sixth question**: Does the SAE program work at production scale?

Scaling Monosemanticity (Templeton et al., 2024) answered yes. SAEs trained on Claude 3 Sonnet's residual stream extracted 1M to 34M features. 82% were monosemantic. Safety-relevant features (deception, power-seeking, sycophancy, dangerous content) were found and verified as causally active. Attribution analysis revealed that what matters for computation is not which features activate but which features *attribute* — which features causally influence the output.

**What changed**: The SAE program became the field's mainstream. The feature-to-circuit gap (we have features, but not the circuits that connect them) was now the central open problem.

---

## 2025: The circuit question at scale

**The seventh question**: Can we trace the computational pathway at production scale?

Attribution Graphs / On the Biology of a Large Language Model (Lindsey et al., 2025) attacked the circuit question using cross-layer transcoders. For specific prompts on specific tasks, the method produced interpretable graphs of the computation — showing which features causally activate which other features.

The key findings: multi-step reasoning is real, not memorized; models plan ahead for poetry despite token-level training; the model's chain-of-thought is not always faithful to its internal computation (the metacognitive gap).

**What was left unsolved**: The method works for ~25% of prompts. The other 75% remain opaque. Attention layers are not yet modeled. The interpretability of complex reasoning — multi-step, multi-hop, long-form — is not yet achievable.

---

## The pattern across eras

Each era asks a question that the previous era's tools couldn't answer:

| Era | Question | Tool | Left unsolved |
|-----|----------|------|---------------|
| 2009–2014 | What does the network detect? | Activation maximization | How does it compute? |
| 2015–2019 | Can we see what it's learned? | Feature visualization, atlases | Why polysemanticity? |
| 2020 | Does it implement algorithms? | Circuit analysis | Can it scale? |
| 2022 | Why are neurons polysemantic? | Superposition theory | Can we undo it? |
| 2023 | Can we recover features? | Sparse autoencoders, probing | Does it work at scale? |
| 2024 | Does SAE work at scale? | Scaled SAEs, feature steering | Can we trace circuits? |
| 2025 | Can we trace circuits? | Attribution graphs | Works 25% of the time |
| 2026 | Can we read latent intent? | Jacobian lens (J-space) | Entry mechanism unknown; Claude-specific |
| Future | ? | ? | ? |

---

## Where the field is going

The next open questions, in rough order of proximity:

1. **Closing the 75% gap**: Making attribution graphs work for complex, open-ended prompts
2. **Attention layers**: Extending the CLT approach to attention mechanisms, not just MLPs
3. **Circuit composition**: Understanding how circuits connect to produce complex behaviors
4. **Interpretability evaluation**: Developing gold-standard measures for whether an explanation is *mechanistically correct*
5. **Scaling to trillion-parameter models**: Whether any current technique can describe computation in the largest models
6. **Safety applications**: Using interpretability to detect deceptive alignment, monitor internal reasoning at inference, and audit internal representations for safety violations — J-space (Ch. 16) is the first practical step: reading latent intent in real time before it reaches output
7. **Training-time monosemanticity**: Whether we can build training objectives that produce interpretable representations from the start, rather than reverse-engineering them after the fact
