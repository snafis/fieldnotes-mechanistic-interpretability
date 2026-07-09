# How to Read This Handbook

## Chapter structure

Every paper chapter follows the same template. Once you know the template, you can read any chapter in any order without getting disoriented.

```
Citation          — who wrote it, when, where
Central Question  — the one-sentence problem statement
Motivation        — why this problem matters and what gap it fills
Core Idea         — the big conceptual contribution
Method            — how the approach works
Key Findings      — the major empirical results
Limitations       — what the paper doesn't solve
Criticisms        — external pushback from the literature
Connection to Previous Work — how this chapter relates to earlier ones
Lasting Impact    — why the field still cites it
Open Research Questions — specific gaps this paper surfaces
Project Ideas     — concrete reproduction and extension projects
Personal Notes    — space for your own observations
```

## Callout blocks

Four types of callout appear throughout the handbook. Each signals something specific:

> **Big Idea** — The single most important conceptual contribution of the paper. If you read nothing else in the chapter, read this.

> **Historical Note** — How this paper changed the field's direction or opened up a new research program.

> **Open Thread** — The most important unresolved question the paper raises. A thread in the sense of a loose end waiting to be pulled.

> **Research Opportunity** — A specific gap that looks tractable and important — somewhere you could make a contribution.

## Reading paths

### Path 1: Field overview (3–4 hours)
Read the Preface, Chapter 1, and the Synthesis sections. This gives you the historical arc and the major open problems without the technical depth.

### Path 2: Core progression (8–10 hours)
Read Chapters 1, 2, 5, 8, 9, 11 in order. This traces the central line of development: feature visualization → circuits → superposition → sparse autoencoders → production-scale models.

### Path 3: Full handbook (20–30 hours)
Read every chapter sequentially. At the end of each part, pause and read the corresponding section of `synthesis/themes.md` before moving on.

### Path 4: Research project entry
Pick a chapter based on your interests. Read it, then read the corresponding `Open Research Questions` and `Project Ideas` sections. Check `synthesis/open-problems.md` for related gaps. Then go read the paper.

### Path 5: Safety-adjacent thread
Read Chapters 1, 11, 13, 15, 16 in order. This traces the line from "finding safety features in SAEs" (Ch. 11) → "tracing how reasoning produces output" (Ch. 13) → "detecting latent beliefs" (Ch. 15) → "reading latent intent before output" (Ch. 16). Each paper extends what the previous one could detect about a model's internal state.

## Using the cross-references

Chapters reference each other with `→ Ch. N` notation. These are not just "see also" links — they indicate a direct intellectual dependency. When Chapter 9 says "→ Ch. 8", it means Chapter 9 was written *in response to* the limitation identified in Chapter 8.

## On notation

The handbook avoids heavy mathematical notation. Where math is necessary, it's introduced with enough context to follow without a background in linear algebra — though that background will make it easier. For readers who want the formal treatment, each chapter cites the original paper, which has the full derivations.

## Difficulty ratings

Project ideas are rated on a five-star difficulty scale:

| Rating | What it means |
|--------|---------------|
| ⭐☆☆☆☆ | Can be done in a weekend. Requires basic PyTorch. |
| ⭐⭐☆☆☆ | 1–2 weeks. Requires TransformerLens or nnsight. |
| ⭐⭐⭐☆☆ | 2–6 weeks. Requires SAELens or custom training loops. |
| ⭐⭐⭐⭐☆ | 1–3 months. Requires significant GPU resources and domain knowledge. |
| ⭐⭐⭐⭐⭐ | PhD-level. Open research question with unclear solution path. |

## A note on the critical chapters

Some chapters include significant criticism of the methods they cover — either from the authors themselves or from external researchers. This is intentional. Mechanistic interpretability is a field with real debates about whether it is achieving its stated goals. A handbook that only presents the successes would be misleading.

The two most sustained critical perspectives are:

- **Hendrycks & Hiscott** (Chapter 2 and throughout): argue that feature visualization has not led to mechanistic understanding, and that neural networks may be better modeled as complex dynamical systems than as modular algorithms.

- **Segerie** (Chapter 9 and Synthesis): argues that even if mechanistic interpretability succeeds technically, its theory of impact for AI safety is unclear.

These criticisms are covered in the chapters where they are most relevant, and again in `synthesis/open-problems.md`.

## Personal Notes sections

Each chapter ends with a **Personal Notes** section. This is blank space — it exists for your own observations, questions, and ideas as you read. The handbook is meant to be a living document, not a passive reference.
