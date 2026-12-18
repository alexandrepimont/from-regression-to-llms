# From Regression to Language Models Constitution

The goal is one teaching notebook, `main.ipynb`, that explains how a language model works
through visuals, starting from the simplest possible idea.

## Core Principles

### I. Visual First
Every concept is shown with a plot, animation, or widget before (or instead of) heavy
text. If a section has no visual, it is not finished.

### II. One Idea Per Step
Each notebook section adds exactly one concept on top of the previous one
(line → gradient descent → neuron → XOR network → attention → next token).
A section never needs knowledge introduced later.

### III. Simplest Thing That Works
Prefer NumPy and matplotlib. Use short cells, tiny synthetic data, plain names,
and no abstractions or helper libraries beyond what a beginner can read in one go.
Torch is only added if a step truly requires it.

### IV. Runs Top to Bottom
The notebook runs with "Restart & Run All" on a CPU, in seconds, with fixed random
seeds, no downloads, and no hidden state between sections.

### V. Explain in Plain Words
Each section has a short markdown intro (the question, the idea, one formula at most)
and a one-line "what to look at" note under the visual.

## Workflow

- Work one step at a time: spec → plan → tasks → implement one section → run the
  notebook → check the visual → next step.
- No tests beyond running the notebook end to end without errors.
- Keep `requirements.txt` minimal and in sync with the imports.

## Governance

This constitution is deliberately small. When in doubt, choose the simpler option.
Amend it by editing this file and bumping the version.

**Version**: 1.0.0 | **Ratified**: 2026-12-18 | **Last Amended**: 2026-12-18
