# Preface

Mechanistic interpretability is the attempt to reverse-engineer neural networks — to understand not just what they do, but how they do it. The field asks: what computations does a neural network perform? What representations does it build? What algorithms does it implement?

This is harder than it sounds. A modern language model contains hundreds of billions of parameters, distributed across thousands of layers, trained on trillions of tokens of text. Asking "what does this network do?" is a bit like asking "what does a human brain do?" — technically answerable, but not very useful at the level of individual synapses.

The field has been developing tools and concepts for about a decade. Early work (2015–2019) focused on visualization: can we make the network show us what it's learned? Later work (2020–2022) moved to circuits: can we identify the specific pathways through which a network performs a particular computation? More recent work (2022–present) has grappled with a deeper problem — polysemanticity — and proposed a solution in the form of sparse autoencoders.

None of these advances made the previous ones obsolete. Feature visualization is still used. Circuit analysis is still practiced. The questions just got harder, the tools more sophisticated, and the models much, much larger.

---

## Why this handbook

The standard way to learn mechanistic interpretability is to read the papers in order. This works, but it leaves gaps. Individual papers don't explain why they were necessary — what gap in the previous work they fill. They don't connect their results to the broader research agenda. And they don't tell you what to do next.

This handbook tries to fill those gaps. Each chapter covers one paper, but the emphasis is on:

- **Why this paper was needed**: what limitation of previous work it addresses
- **What it actually found**: the specific empirical results, not just the abstract claims
- **What it didn't solve**: the limitations the authors acknowledge and those they don't
- **What comes next**: the research directions the paper opens up

The synthesis sections at the end collect the cross-cutting themes that individual chapters can only hint at.

---

## How to read it

Sequentially, if you're new to the field. The chapters are arranged in rough chronological order, and later chapters assume familiarity with earlier ones.

Selectively, if you're already familiar with parts of the literature. Each chapter is designed to stand alone. The synthesis sections are especially useful for getting a high-level view without reading everything.

Critically, always. Mechanistic interpretability is a young field with real debates about whether it's working. Chapter 1 sets up that tension, and it resurfaces throughout. The handbook includes both the optimistic and the skeptical perspectives, because understanding the criticisms is as important as understanding the methods.

---

## What this handbook is not

It is not a textbook on deep learning. Basic familiarity with neural networks — what a layer is, what a weight is, what backpropagation does — is assumed throughout.

It is not a tutorial on the software tools (TransformerLens, nnsight, SAELens). Those are covered briefly in context, but for hands-on implementation, the ARENA curriculum (chapter 1) is a better resource.

It is not an advocacy document. Mechanistic interpretability may or may not be the most important tool for AI safety. The handbook presents the evidence and the arguments on both sides, and leaves the conclusion to the reader.

---

## Acknowledgments

The papers covered in this handbook were written by researchers at Anthropic, OpenAI, DeepMind, and several universities. The field has benefited enormously from Distill.pub, which pioneered interactive, visual publication of neural network research. Neel Nanda's TransformerLens library made much of the empirical work tractable. The BlueDot Impact AI safety curriculum provided the initial reading roadmap.

---

*Last updated: 2026-07-09*
