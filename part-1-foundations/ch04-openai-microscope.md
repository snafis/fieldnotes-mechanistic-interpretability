# Chapter 4 — OpenAI Microscope (2021)

## Citation

Carter, S., Schubert, L., Voss, C., Cammarata, N., Goh, G., and Olah, C. "OpenAI Microscope." *OpenAI*, 2021.  
[https://microscope.openai.com](https://microscope.openai.com)

*Note: The Microscope is a tool and database, not a traditional research paper. This chapter covers both the tool and the research insights it enabled.*

---

## Central Question

Can we systematically catalog what every neuron in a set of standard vision models detects, and make this catalog publicly accessible for the research community?

---

## Motivation

Feature visualization (Ch. 2) and activation maximization (Ch. 3) had demonstrated that individual neurons in deep networks detect interpretable visual features. But every published analysis covered only a handful of neurons, selected for being interesting. There was no systematic account of what neurons in general do.

The Microscope project asked: what if you ran feature visualization on *every* neuron in a set of standard models and published the results? The hypothesis was that a complete catalog would reveal structural patterns — not just "some neurons detect dog ears" but "how many neurons detect dog ears, in what layers, and how does this vary across architectures?"

The deeper motivation was the observation that neuron visualizations often have to be generated on demand, with substantial compute. Making a precomputed database public would lower the barrier to interpretability research.

---

## Core Idea

> **Big Idea**: Interpretability research should be cumulative, not anecdotal. Rather than each paper visualizing a curated selection of interesting neurons, a public database of all neuron visualizations would let researchers build on each other's work, test systematic hypotheses, and make the field's evidence base reproducible.

---

## What the Microscope contains

At its 2021 release, the Microscope covered:

**Models**: InceptionV1, InceptionV3, InceptionV4, AlexNet, VGG19, ResNet50, and CLIP (the vision-language model trained on paired text and images). These cover a range of architectures and training objectives.

**For each neuron**:
- Feature visualization (activation-maximizing input, with transformation robustness)
- Dataset examples (images from ImageNet that most strongly activate the neuron)
- Activation distribution (how active the neuron is across a sample of images)

**Navigation features**:
- Browse by layer
- Browse by model
- Search for neurons that activate on a query image
- Compare the same spatial position across different models

---

## Key Findings

**Polysemanticity is the norm, not the exception**. Across all models, most neurons activate for multiple unrelated visual concepts. The Microscope makes this visible at scale for the first time: not "this particular neuron is polysemantic" but "polysemanticity is the default state of a neuron in a trained deep network."

**Curve detectors are universal**. The same neuron type — one detecting curves in a specific orientation — appears in InceptionV1, InceptionV3, AlexNet, VGG19, and ResNet50. This is the first systematic evidence for the "universality" hypothesis from Circuits (Ch. 5): that the same features are learned independently across architectures.

**CLIP neurons are conceptually richer**. Neurons in CLIP (trained on image-text pairs) tend to be more abstract and concept-heavy than neurons in classification networks trained purely on ImageNet labels. This makes sense: CLIP has to align images with language, which requires building more abstract representations.

**Early layers are universal; late layers are not**. The curve detectors and edge detectors in early layers are remarkably consistent across models. But high-level neurons — those detecting faces, object classes, scene types — vary considerably across architectures. This suggests that the "low-level feature vocabulary" of vision models is approximately fixed, but the higher-level organization is architecture-dependent.

**Many neurons are uninterpretable**. Even with feature visualization, a substantial fraction of neurons produce visualizations that no human reviewer can interpret. This doesn't mean those neurons aren't doing something; it may mean that what they're doing doesn't correspond to a human-nameable concept.

---

## Limitations

**The catalog is descriptive, not causal**. The Microscope tells you what neurons respond to, not whether those responses matter for the model's computation. A neuron whose visualization looks like "cat ears" might be a critical part of the cat-detection circuit, or it might be a peripheral detector that rarely influences any output.

**Visualization quality is uneven**. Feature visualization with transformation robustness is the best available technique at the time, but it still produces artifacts, and the choice of regularization affects the result (as Ch. 2 showed). The Microscope uses a fixed pipeline, which standardizes comparisons but may not show each neuron at its best.

**Language models are not covered**. The Microscope covers vision models only. Adapting the tool to language models requires addressing the discrete nature of token inputs — a problem the field is still working on.

**Static snapshot**. The database reflects models and techniques from 2021. The architecture landscape has shifted substantially since then (toward transformers and foundation models), and the Microscope hasn't been updated to reflect this.

---

## Criticisms

The Microscope catalogs polysemanticity without explaining it. A researcher who browses the database comes away with the impression that neurons are messy and multi-purpose — which is true — but doesn't get a framework for thinking about why. That framework arrives with superposition theory (Ch. 8). The Microscope is data; Toy Models of Superposition is the explanation.

---

## Connection to Previous Work

The Microscope is the product of Feature Visualization (Ch. 2) applied systematically at scale, and the first source of evidence for the universality hypothesis that Zoom In (Ch. 5) would make explicit. It connects directly to the circuits thread: Cammarata et al.'s "Curve Detectors" paper, which is covered in Ch. 6, directly analyzed neurons first identified through the Microscope.

---

## Lasting Impact

The Microscope established the norm of publicly releasing neuron analysis artifacts. More significantly, its systematic coverage of curve detectors across architectures provided the first empirical support for the universality hypothesis — the claim that the same features are learned independently by different models. This hypothesis is now one of the most important open questions in the field (are the same circuits universal? or just the low-level features?).

> **Historical Note**: The Microscope also had a pedagogical impact that's easy to underestimate. Before it existed, you had to run feature visualization yourself to see what neurons detect. After it existed, you could point a student at a URL and let them explore. This reduced the activation energy for entering the field substantially, and shaped what early-career researchers thought the field was *about* — visual, exploratory, catalog-building.

---

## Open Research Questions

1. **What fraction of neurons are interpretable?** The Microscope doesn't give a systematic count of "interpretable" vs. "uninterpretable" neurons, partly because "interpretable" is hard to define. How would you measure this, and what would a model with 90% interpretable neurons look like?

2. **Does universality extend to language models?** Low-level vision features (curve detectors, color blobs) are universal across vision architectures. Is there an analogous set of universal low-level features in language models?

3. **How does neuron interpretability change during training?** Do neurons start as polysemantic and specialize over training? Or does specialization happen in phases? The Microscope only shows the final trained model.

4. **Can uninterpretable neurons be made interpretable?** Some neurons produce visualizations that humans can't categorize. Are these neurons detecting a real concept that humans simply don't have a name for, or are they spurious detectors of training artifacts?

> **Open Thread**: The Microscope revealed polysemanticity at scale, but the field's response was to try to fix it after the fact (via SAEs). An alternative is to ask: can we train models in which polysemanticity doesn't arise? What training objectives, architectures, or regularizers would produce monosemantic neurons directly?

---

## Project Ideas

### Beginner ⭐☆☆☆☆
Browse the OpenAI Microscope (if still accessible) and catalog 50 neurons from InceptionV1. For each neuron, classify it as: (a) clearly monosemantic — one identifiable concept, (b) polysemantic — multiple unrelated concepts, (c) uninterpretable. Report the distribution and give examples from each category.  
**Expected time**: 2–3 hours  
**Skills**: None beyond web browsing; analysis can be done in a spreadsheet

### Intermediate ⭐⭐⭐☆☆
Reproduce the curve detector universality finding: train three small CNNs with different architectures on CIFAR-10, then use feature visualization to identify curve-detector neurons in each. Measure the similarity of the detected curve orientations across architectures (using angular distance in feature space). Does universality hold even at this smaller scale and simpler task?  
**Expected time**: 2–3 weeks  
**Skills**: Python, PyTorch, CNN training

### Advanced ⭐⭐⭐⭐☆
Extend the Microscope concept to a small transformer language model: build a database of all attention heads in a 6-layer GPT-2-small equivalent, with both automated explanations (Ch. 12 method) and example-based inspection. Test whether any attention head types recur across different training runs of the same architecture (analogous to curve detector universality in vision models).  
**Expected time**: 6–10 weeks  
**Skills**: Python, PyTorch, TransformerLens, GPT-2 training

---

## Personal Notes

*[Space for your own observations and questions.]*
