# Mechanistic Interpretability — Hands-On Labs

Exploration notebooks to accompany the [handbook](../README.md). Each lab connects directly to one or more handbook chapters, fills a gap in the ARENA curriculum, and is designed as a research journal rather than a graded exercise.

---

## How these labs relate to ARENA

If you're following the BlueDot / ARENA chapter 1 curriculum, some topics are already covered there:
- Induction heads: **ARENA part2** (do that first, then Lab 03 extends it)
- IOI circuits: **ARENA part41**
- Grokking: **ARENA part52**
- Toy models of superposition + SAEs: **ARENA part54**
- SAEs for interpretability: **ARENA part33**

These labs fill the gaps and add a different angle. Where ARENA is course-style (exercises with expected answers), these labs are field-notebook-style: you run code, observe, form hypotheses, and write down what you find.

---

## Lab map

| Lab | Series | Handbook chapter | ARENA pre-req | GPU needed? |
|-----|--------|------------------|---------------|-------------|
| 01 — Feature Visualization | Vision | Ch. 2–3 | None | No |
| 02 — Activation Atlases | Vision | Ch. 7 | None | No |
| 03 — Induction Heads Extended | Circuits | Ch. 5–6 | part2 | No |
| 04 — Circuit Universality | Circuits | Ch. 5 | None | No |
| 05 — Superposition in Real Models | Representations | Ch. 8–9 | part54 | Recommended |
| 06 — SAE Feature Quality | Representations | Ch. 10–12 | part33 | Recommended |
| 07 — Safety Features | Frontier | Ch. 11 | part33 | Recommended |
| 08 — Explanation Scoring | Frontier | Ch. 12 | None | No |
| 09 — Latent Knowledge Probing | Alignment | Ch. 15 | None | Recommended |
| 10 — Jacobian Lens | Frontier | Ch. 16 | None | No |
| 11 — Capstone (open) | — | Any | Any | Varies |

---

## Setup

**Install dependencies** (requires [uv](https://docs.astral.sh/uv/)):

```bash
cd labs/
uv sync
```

**Launch Jupyter:**

```bash
uv run jupyter lab
```

**GPU note**: Labs 01–04 and 08 run comfortably on CPU. Labs 05–07 and 09 are much faster with a GPU (MPS on Apple Silicon works for most; CUDA for anything larger than GPT-2).

---

## How each notebook is structured

Every notebook follows the same four sections:

1. **Theory Recap** — a short prose connection back to the handbook chapter
2. **Guided Exploration** — pre-written code to run and observe; read the outputs carefully
3. **Experiments** — open-ended prompts; you write or modify code to answer a question
4. **Reflection** — questions to sit with; blank space for field notes

You don't have to complete every experiment. The goal is to have one genuine observation per lab that surprises you — something that changes how you read the handbook chapter.

---

## Suggested order

**If you're starting from scratch (no ARENA):**
01 → 02 → 04 → 08 → 09

**If you're working through ARENA in parallel:**
01 → 02 → [ARENA part2] → 03 → [ARENA part54] → 05 → [ARENA part33] → 06 → 07 → 08 → 09

**If you want the safety-adjacent thread first:**
08 → 09 → 10 → 07 → 05 → 06

---

## Capstone

After completing at least four labs, attempt the [open investigation](capstone/README.md). Pick a model behavior you're curious about and try to explain it mechanistically.
