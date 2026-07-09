# Chapter 7 — Activation Atlases (2019)

## Citation

Carter, S., Armstrong, Z., Schubert, L., Johnson, I., and Olah, C. "Activation Atlases." *Distill*, 2019.  
[https://distill.pub/2019/activation-atlas/](https://distill.pub/2019/activation-atlas/)

---

## Central Question

Can we produce a global map of what a neural network knows — the entire conceptual space it has organized its representations around — rather than a local view of individual neurons?

---

## Motivation

Feature visualization (Ch. 2) and circuit analysis (Ch. 5) are both *microscopic*: they examine a single neuron or a small group of neurons at a time. This gives detailed, local information but no sense of the overall structure. You can characterize every tree individually without ever seeing the forest.

The question this paper asks is the global counterpart: what is the *topology* of a network's representation space? If you could see all the concepts a layer represents, arranged by their similarity in activation space, what would you see? And could you navigate this map to understand what the network "knows"?

---

## Core Idea

> **Big Idea**: The activation space of a neural network layer has a geometry that mirrors the geometry of concepts. Similar concepts (dogs and wolves, orange and lemon, faces and ears) are close together in activation space. You can make this geometry visible by collecting activations on a large dataset, projecting them into 2D with UMAP, and using feature visualization to label each region. The result is an *atlas* — a geographic map of the model's concept space.

---

## Method

**Step 1 — Collect activations**. Pass a large set of natural images (1M images from the Places dataset) through InceptionV1 and record the activation vector at a specific layer for each image.

**Step 2 — Project to 2D**. Use UMAP (Uniform Manifold Approximation and Projection) to project the high-dimensional activation vectors to 2D while preserving the local neighborhood structure. This is dimensionality reduction: points that are close in activation space are mapped to points that are close in 2D.

**Step 3 — Visualize each point**. Each point in the 2D projection corresponds to one image from the dataset — specifically, one cropped patch, because the paper uses patches rather than full images to preserve spatial detail. The point is colored by the corresponding image patch.

**Step 4 — Aggregate into regions**. Because 1M individual points would be too dense to see, adjacent points are averaged into a grid of cells. Each cell's visualization is the average of the feature visualizations of all images in that region — a "hyperactivation" image that shows what the region is tuned for.

**Step 5 — Add attribution overlays**. To answer "what about this concept causes it to be classified as X?", the paper visualizes which features in the activation atlas are important for each output class. An "influence map" highlights the atlas regions that most increase the logit of the target class.

---

## Key Findings

**The atlas reveals a continuous concept space**. The 2D map shows clear structure: dog breeds form a cluster, architectural styles form a cluster, natural textures form a cluster. Within each cluster, sub-concepts are arranged in ways that make semantic sense — German Shepherds near Malinois, near Belgian Tervuren; ornate European architecture near elaborate Asian architecture. The network has organized concept space continuously, not categorically.

**You can find "concept paths"**. Because the space is continuous, you can find paths through the atlas that transition smoothly between concepts: from fish to marine animals to sea scenes; from faces to heads to helmets to helmets on faces. These paths reveal the network's conceptual organization.

**Spurious correlations become visible**. The influence maps reveal that some classification decisions are driven by unexpected features. The paper's most famous example: the network's "dumbbell" classifier fires partly on "muscular arm" regions — because in the training data, dumbbells appear in the arms of weightlifters. This is not visible from single-neuron analysis; it requires the global view.

**Early layers are texture-dominated; late layers are object-dominated**. The atlas for early layers shows textures, edges, and colors. The atlas for late layers shows objects, faces, and scenes. This is consistent with the layer-by-layer feature hierarchy established by feature visualization, but the atlas shows the *density* of concepts at each layer — how many distinct concepts are represented, and how spread out they are.

---

## Limitations

**Descriptive, not causal**. The atlas shows what the network represents, not how it computes. Knowing that "muscular arm" and "dumbbell" are co-located in the atlas doesn't explain the circuit responsible for this co-location. The atlas is a map of the destination, not the road.

**UMAP distorts distances**. UMAP preserves local neighborhood structure but can distort global distances. Two concepts that appear far apart in the 2D atlas may be closer in the original high-dimensional space than two concepts that appear close together. The atlas is qualitatively useful but quantitatively unreliable.

**Single layer**. Each atlas covers one layer of the network. The relationship between atlases at different layers — how concepts form, merge, and split as representations move through the network — is not addressed.

**Does not explain polysemanticity**. Many individual activation vectors correspond to regions that contain multiple concepts (because the vector is a sum of features for multiple polysemantic neurons). The atlas shows the average, which can look interpretable even when the underlying representation is polysemantic.

---

## Criticisms

The activation atlas is a beautiful visualization, but visualization is not understanding. The dumbbell/arm correlation was already discoverable from dataset analysis (look at images classified as "dumbbell" — they're full of arms). The atlas makes it *easier to see* but doesn't constitute a mechanistic explanation of why the correlation exists or how to fix it.

More broadly, the atlas occupies an intermediate level of description — less granular than circuit analysis, less global than behavioral analysis. It's not clear what decisions you can make from an atlas that you couldn't make from behavioral testing or from dataset inspection.

---

## Connection to Previous Work

Activation Atlases (2019) and Zoom In (2020) are contemporaneous and complementary. Zoom In is microscopic — it examines individual circuits. The atlas is macroscopic — it shows the global structure. Together they define two levels of analysis that the field has operated at ever since.

The atlas directly motivated the OpenAI Microscope (Ch. 4) — the idea that building and sharing a systematic catalog of what networks represent is valuable for the field. The atlas can be thought of as a dynamic, queryable version of the microscope.

---

## Lasting Impact

The activation atlas paper is widely cited for the dumbbell/arm finding, which became a canonical example of how interpretability tools can reveal spurious correlations that behavioral testing misses. More conceptually, it established that neural network representations have *geography* — a spatial structure that mirrors semantic structure — and that this geography is worth exploring.

> **Historical Note**: The activation atlas was published in Distill in 2019, before the circuits program named itself. It represents a different entry point to mechanistic interpretability — not "understand individual neurons and compose up" but "understand the global structure and drill down." The field has mostly pursued the bottom-up approach, but the top-down approach of the atlas has recently been revived in the context of sparse autoencoders (Ch. 10), where the same UMAP visualization technique is applied to SAE feature activations to reveal the geometry of the learned feature space.

---

## Open Research Questions

1. **Can atlases be built for language models?** For language models, the "images" are tokens (or token sequences) rather than pixels. An atlas of activation space at each layer of a transformer would show how concepts are organized in language space. Several groups have built such visualizations, but no systematic atlas analogous to the vision atlas exists.

2. **Can you navigate an atlas to do alignment auditing?** If a model has learned a spurious correlation between "authority" and "trustworthiness" in its representation space, would that show up in the atlas? Can atlas navigation be used to find safety-relevant features?

3. **How does the atlas change during training?** The atlas shows the final model. Tracking the atlas during training would show when and how concepts form — which might illuminate the grokking phenomenon studied in Ch. 14.

4. **Does the atlas structure predict generalization?** Models that generalize well should have clean, well-separated concept clusters. Models that overfit might have fragmented or noisy atlases. Is there a measurable relationship?

> **Open Thread**: The activation atlas shows that representations have a geography. But we don't know what determines that geography — is it the data distribution? the architecture? the training objective? the optimization algorithm? Understanding what shapes the geometry of concept space would tell us something fundamental about why neural networks learn what they learn.

---

## Project Ideas

### Beginner ⭐⭐☆☆☆
Build a small activation atlas for a pre-trained ResNet-18 on CIFAR-10 (10 classes, 60K images — tractable without GPU). Collect activations at the penultimate layer, project to 2D with UMAP, and color each point by its true class label. Does the atlas show clean class separation? Where are the ambiguous regions?  
**Expected time**: 1–2 days  
**Skills**: Python, PyTorch, UMAP (`umap-learn`)

### Intermediate ⭐⭐⭐☆☆
Reproduce the "spurious correlation" finding from the dumbbell example: find a class in ImageNet where the atlas reveals that the classification decision is driven by a contextual feature (background, co-occurring object, or texture) rather than the object itself. Verify by ablating the spurious feature (e.g., using activation patching) and measuring the effect on classification accuracy.  
**Expected time**: 2–4 weeks  
**Skills**: Python, PyTorch, activation patching

### Advanced ⭐⭐⭐⭐☆
Build an activation atlas for a GPT-2-class language model. For each token position in a large corpus, collect the residual stream activation and project to 2D. Color points by token type (noun, verb, number, named entity, etc.) or by the predicted next token. Does the activation space organize semantically? Does it change across layers? Compare with the atlas for the SAE feature activations trained on the same model (if available).  
**Expected time**: 6–10 weeks  
**Skills**: Python, PyTorch, TransformerLens, UMAP, NLP annotation tools

---

## Personal Notes

*[Space for your own observations and questions.]*
